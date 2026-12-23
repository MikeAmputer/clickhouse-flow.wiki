The sandbox shows what your data flow does to data. It opens the lineage of a table as a set of empty copies in ClickHouse. You put rows into any of them, the real queries of your materialized views process them, and you see the result at every step. Your own tables are only read, and only when you ask to copy rows from them.

It is off by default, because it needs a database where ch-flow may create and drop tables.

## Access

> [!WARNING]
> ch-flow has no login. While the sandbox is enabled, anyone who can open ch-flow can create tables in the sandbox database, insert into them, and see rows copied from the tables of the configured databases. Enable it only where that is acceptable, or put a [login](https://github.com/MikeAmputer/clickhouse-flow/wiki/Authentication) in front of ch-flow.

To keep real rows out of sandboxes, set `allowRealData` to `false` in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#sandboxconfig), or `CHF_SANDBOX_ALLOW_REAL_DATA`. The sandbox then never reads rows of your tables, and `Import` is disabled. Rows can still be typed in, pasted and generated.

## Setting it up

Create a database for it, on the same server as your data or on another one. It can also be one of the databases that ch-flow shows: sandbox tables have their own name prefix and never appear on the canvas, in comparisons or in MCP results. A separate database with its own user is safer, because that user then has no rights on your tables.

```sql
CREATE DATABASE ch_flow_sandbox;
CREATE USER ch_flow_sandbox IDENTIFIED BY 'change-me';

GRANT SELECT, INSERT, ALTER UPDATE, ALTER DELETE, TRUNCATE,
    CREATE TABLE, DROP TABLE, CREATE DICTIONARY, DROP DICTIONARY,
    dictGet, SYSTEM VIEWS
    ON ch_flow_sandbox.* TO ch_flow_sandbox;
GRANT SYSTEM RELOAD DICTIONARY ON *.* TO ch_flow_sandbox;
GRANT SELECT ON system.merge_tree_settings TO ch_flow_sandbox;
```

ClickHouse grants `SYSTEM RELOAD DICTIONARY` only for the whole server. Some older versions, such as 24.10, also need `SYSTEM VIEWS` `ON *.*` to run refreshable views. If a right is missing, the panel names it.

To copy real rows into a sandbox, the user of the [database configuration](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs) you are viewing needs `SELECT` on the tables to copy from:

```sql
GRANT SELECT ON my_db.* TO ch_flow;
```

That user reads the rows, so its row policies apply. ch-flow streams them to the sandbox connection without storing them, so the sandbox user needs no rights on your tables, even when the sandbox is on another server. You get any rows up to the number you ask for, in no guaranteed order, so they are not necessarily the latest ones.

Without copying, the users of your `databaseConfigs` need no new rights.

Then enable it with environment variables:

```bash
docker run -p 3000:3000 \
  -e CHF_DB_URL=http://clickhouse:8123 \
  -e CHF_DB_USERNAME=developer \
  -e CHF_DB_PASSWORD=developer \
  -e CHF_DB_NAME=my_db \
  -e CHF_SANDBOX_ENABLED=true \
  -e CHF_SANDBOX_DB_URL=http://clickhouse:8123 \
  -e CHF_SANDBOX_DB_USERNAME=ch_flow_sandbox \
  -e CHF_SANDBOX_DB_PASSWORD=change-me \
  -e CHF_SANDBOX_DB_NAME=ch_flow_sandbox \
  mikeamputer/ch-flow:latest
```

Or in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#sandboxconfig):

```json
"sandboxConfig": {
  "enabled": true,
  "connectionSettings": {
    "url": "http://clickhouse:8123",
    "username": "ch_flow_sandbox",
    "password": "change-me"
  },
  "database": "ch_flow_sandbox",
  "lifetimeMinutes": 120
}
```

## ClickHouse settings

ClickHouse creates some tables only when a setting allows it, and does not store that setting in the definition of the table. For example, a `LowCardinality(UInt64)` column needs `allow_suspicious_low_cardinality_types`. ch-flow does not turn such settings on by itself. When a table is not created, the panel shows the error of ClickHouse, which usually names the setting. Add it to `clickhouseSettings` in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#sandboxconfig):

```json
"clickhouseSettings": {
  "allow_suspicious_low_cardinality_types": 1
}
```

or to an environment variable, as a JSON object: `CHF_SANDBOX_CLICKHOUSE_SETTINGS={"allow_suspicious_low_cardinality_types": 1}`.

These settings are sent with every statement on the sandbox connection, and only there. The connections of your `databaseConfigs` don't get them. A setting that the server does not know makes every statement fail.

They also apply to the materialized views that an insert runs, so a setting that changes results, such as `join_use_nulls`, can make the sandbox behave differently from production. They do not reach what ClickHouse runs by itself: refreshes of refreshable views and loads of dictionaries.

ch-flow sends these settings itself, because its own statements depend on them. A value in `clickhouseSettings` replaces them:

| Setting | Sent with | Why |
| --- | --- | --- |
| `flatten_nested = 0` | `CREATE` | Keeps `Nested` columns as they are in the original table |
| `async_insert = 0` | Inserts | The rows are there when the panel reads the table again |
| `date_time_input_format = 'best_effort'` | Inserts | Accepts dates such as `2026-12-01T10:00:00Z` |
| `input_format_null_as_default = 0` | Inserts | The text `NULL` in a `String` column stays text, and `Paste` reports a null in a column that cannot be null instead of storing the default |
| `insert_allow_materialized_columns = 1` | `Import`, and `Save` when it fills virtual columns that a copy keeps as real ones, such as `_timestamp` of `Kafka` or `_shard_num` of `Distributed` | Fills columns that ClickHouse does not let you insert into otherwise |
| `output_format_json_quote_denormals = 1` | `Copy` | Without it `inf` and `nan` are written as null |
| `output_format_json_quote_64bit_integers = 0`, `output_format_json_named_tuples_as_objects = 1`, `output_format_json_map_as_array_of_tuples = 0`, `date_time_output_format = 'simple'` | `Copy` | Writes the rows so that `Paste` reads the same values, whatever the profile of the user says |
| `max_query_size` | Deleting rows, and `Copy` of selected rows | Fits the list of selected rows |
| `mutations_sync = 1` | Deleting rows with `ALTER TABLE ... DELETE`, used when ClickHouse refuses `DELETE FROM` because a `MATERIALIZED` column reads tuple elements in a lambda, such as `arrayMap(item -> item.name, items)` | The rows are gone when the panel reads the table again |
| `check_table_dependencies = 0` | `DROP` | Removes a sandbox whose tables and dictionaries depend on each other |
| `send_progress_in_http_headers = 1`, `http_headers_progress_interval_ms` | Every statement | Keeps a long statement from running into the [timeout](#timeout) while it makes progress. The interval is half of the timeout, but at most 110 seconds |

Copied `MergeTree` tables, and those that replace external, `Memory` and `Log` tables, also get `enable_block_number_column = 1` and `enable_block_offset_column = 1`, where the server has them, so that the panel can delete and copy single rows.

Copies of tables with projections keep them and also get `lightweight_mutation_projection_mode = 'rebuild'`, because ClickHouse otherwise refuses to delete rows from them. When the server does not have this setting, single rows of such a table cannot be deleted, or copied to the clipboard.

## Memory and Log tables

ClickHouse cannot delete the exact rows you select from a `Memory`, `Log`, `TinyLog` or `StripeLog` table. Copies of these tables keep their engine, so `Delete` is disabled for their saved rows, and `Clear` removes all of them. `Copy` takes only the whole table for the same reason. The panel may also show their rows in another order than they were added.

To delete single rows, let the sandbox create these copies as `MergeTree` tables: set `replaceMemoryTables` or `replaceLogTables` to `true` in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#sandboxconfig), or `CHF_SANDBOX_REPLACE_MEMORY_TABLES` or `CHF_SANDBOX_REPLACE_LOG_TABLES`. The panel warns about such a copy. Views read the same rows either way, but a `Memory` table with `max_rows_to_keep` or `max_bytes_to_keep` then keeps all rows in the sandbox. The options have no effect when the server does not have the two settings above, because `MergeTree` cannot delete single rows without them.

## Opening a sandbox

Right-click a table and choose `Open in sandbox`. The canvas keeps only the lineage of that table, and a panel opens below it. Search, selection and export cover only these tables meanwhile. Close the sandbox with the cross next to its name to get the whole graph back as it was.

What is copied depends on whether a table is connected to others on the canvas:

| | Copied as it is | Replaced by a local table, with a warning | Left out |
| --- | --- | --- | --- |
| Connected to others | Tables, views, materialized and refreshable views, dictionaries that load from this server, tables with the `Dictionary` engine, `Buffer` tables, which [pass their rows on at once](#buffer-tables) | `Distributed` tables, by the copy of their local table. `Kafka`, `PostgreSQL`, `File`, `URL` and other external tables, by an empty `MergeTree` table. Dictionaries that load from another server or outside ClickHouse, by a dictionary that loads from an empty table. `Memory` and `Log` tables, by an empty `MergeTree` table, [if configured](#memory-and-log-tables) | `LiveView` and `WindowView` tables |
| On their own | Tables that keep rows of their own, such as `MergeTree`, `Memory`, `Log`, `Set` and `Join` tables, to see how rows fit into them and what their `MATERIALIZED` columns compute | `Memory` and `Log` tables, if configured | External tables, `Distributed` and `Buffer` tables, dictionaries, views and `Null` tables |

For every engine on its own, see [Table Engines](https://github.com/MikeAmputer/clickhouse-flow/wiki/Table-Engines).

The tables that are left out stay on the canvas, faded, and `Open in sandbox` is grayed out for them.

A replaced external table never reads from or writes to the outside system. Its panel shows both engines, such as `Kafka → MergeTree`, and a warning that says what it does in production and what it does here instead:

 - An external table that views read is empty. Put rows into it, and the views read them instead of the real ones.
 - An external table that views write to keeps the rows they wrote, so you can see what would be sent.
 - A `Distributed` table shows the rows of the copy of its local table, and reads and writes go there. There are no shards, and its materialized views are attached to that copy, so they also run when rows go into the local table directly.
 - When views read `_shard_num` from a `Distributed` table, the copy of its local table gets a column with that name. It is 0 unless you fill it. In production it is also 0 in materialized views that run on inserts, while other views read the real number of the shard. `Import` fills it only when ch-flow has not loaded the local table, because then it reads the `Distributed` table itself.
 - A `Merge` table is empty too, and its copy does not follow the tables that it reads. When views read `_table` or `_database` from it, the copy gets columns with these names. `Import` fills them with the real names, and you can type them in.

ClickHouse 26.11 and newer reserve the names `_table` and `_database` in `MergeTree` tables, so the copy of a `Merge` table does not get these columns there. Views then read names from the sandbox, such as `chflow_sandbox_..._table_my_db:orders`, and the panel warns about it. To get the columns, set `allow_reserved_column_names` to `1` in [`clickhouseSettings`](#clickhouse-settings). Views that read `_table` or `_database` from any other copy also get names from the sandbox, with a warning.

What happens to a `Buffer` table is described [below](#buffer-tables).

Copies change in smaller ways too: `Replicated*` engines become plain ones, and table TTLs and storage policies are removed. The panel says so in a note.

A table or view that cannot be created is faded as well. Click it to see why. The rest of the sandbox still works.

### Buffer tables

In production a `Buffer` table keeps rows in memory and writes them into its target later, when one of its limits is reached. In the sandbox it is a `Buffer` table too, but it writes into the copy of the target and passes every row on at once. You see right away what the target and the views that read it make of the rows, and the panel warns about the difference.

 - A `Buffer` table is empty once it has passed its rows on, but it still shows rows. As in production, reading it also returns the rows of its target. Delete and clear them there.
 - As in production, a materialized view on the `Buffer` table runs when rows are inserted into it and gets only those rows. One on the target runs when the rows arrive there.
 - When ch-flow has not loaded the target, or the `Buffer` table has none, a `MergeTree` table that keeps the rows takes its place, with a warning.

## Working with rows

Click a table on the canvas to show its rows in the panel.

A value that is too long for its column is cut off. Hover over it to see it in full, or drag the edge of the column name to make the column wider. A double-click on that edge fits the longest value. In a table with `Array`, `Map`, `Tuple` or `Nested` columns, the arrow at the start of a row shows their items under each column, with a line for every item. The columns widen to fit them, up to a limit: drag the edge to see more. The fields inside those items can be resized by their edges too, and a width applies to that field in every row.

 - `Row` adds an empty row. Type into its cells, then choose `Save` to insert all new rows at once, or `Cancel` to discard them. A cell left blank takes the default of its column, which is null for a `Nullable` column without a `DEFAULT`. Grey italic `default`, `NULL` and `empty` mark cells without text, while the word `NULL` typed into a text column is text. Where a cell can be empty in several ways, the arrows in it switch between them. Choose the value of an `Enum` from its list.
 - To fill an `Array`, `Map`, `Tuple` or `Nested` column of a new row, click its cell and add items with `Item` below the row. You can also type the whole value into the cell, such as `['a','b']`.
 - `Copy` puts the selected rows on the clipboard, or the whole table when no rows are selected, in the [`JSONCompactEachRowWithNamesAndTypes`](https://clickhouse.com/docs/interfaces/formats/JSONCompactEachRowWithNamesAndTypes) format of ClickHouse, up to the [row limit](#row-limit). Selected rows keep the order they are shown in, while the whole table comes in no guaranteed order. Rows that are not saved yet are not copied, and `Copy` is disabled while the panel shows no saved rows. Computed columns (`MATERIALIZED`, `ALIAS`, `EPHEMERAL`) and `AggregateFunction` columns are left out, and so are virtual columns that a copy keeps as real ones, such as `_timestamp` of `Kafka` or `_shard_num` of `Distributed`. Rows can be selected for copying in the same tables where they can be deleted one by one. Elsewhere, as in `Memory` tables, views and dictionaries, only the whole table can be copied, so `Copy` is disabled until you deselect the rows with `Esc`. It is also disabled for selected rows while `Merged` is on. A copy of the whole table is the same with and without `Merged`.
 - `Paste`, or `Ctrl+V` in the table, inserts rows from the clipboard right away, in the same format. When the browser doesn't let the button read the clipboard, as over plain HTTP on a host other than `localhost`, it asks you to paste the text into a box. The format is: a line with column names, a line with types, then one row per line. The types must match the table. Missing columns take their defaults, and columns that cannot be filled are skipped. Rows that are not saved yet stay as they are.

   ```json
   ["id", "name"]
   ["UInt64", "Nullable(String)"]
   [1, "one"]
   [2, null]
   ```

   Views process pasted rows as they do saved ones. A row that ClickHouse cannot read, such as one with `null` in a column that is not `Nullable`, means that nothing is inserted. The columns that `Copy` leaves out are not filled by `Paste` either, so an `AggregateFunction` column gets its default, an empty state. Engines such as `ReplacingMergeTree` and `AggregatingMergeTree` can merge pasted rows as they are inserted, so the table may show fewer rows than were pasted.
 - `Generate` adds rows with fake values, chosen by the name and type of each column. Columns such as `customer_id` get small numbers, so that joins find matches.
 - `Import` copies real rows into the sandbox, up to the [row limit](#row-limit), and saves them right away. `From source table` fills this table with rows of the real one. It can be [turned off](#access).
 - `Duplicate` copies the selected rows into new ones, and `Delete` removes them. Click a row to select it, with `Ctrl` or `Shift` for several. `Esc` clears the selection, and leaves the cell you are typing in without discarding its text.
 - `Clear` empties this table, this table and everything after it, or the whole sandbox.
 - `Merged` shows the rows as they will be after ClickHouse merges them (`FINAL`), for engines such as `ReplacingMergeTree` and `SummingMergeTree`.

A materialized view keeps no rows of its own, so the panel shows no rows for it. It names the table the view writes into, with a button to show that table, and `Definition` shows its `CREATE` statement, as it is in the source database. A plain view shows its rows, which ClickHouse computes when you select it.

A refreshable view does not run on its schedule in the sandbox. Choose `Refresh` to run it, then look at its target table.

ClickHouse cannot insert into a dictionary: it loads its rows from its source. When that source is a table on the same server, or a query on such tables, the sandbox copies them and the dictionary loads from the copies. Put rows into the source table, and select the dictionary to see what it loaded. In the sandbox a dictionary reloads right after every change, while in production it waits for its `LIFETIME`. When its source is on another server or outside ClickHouse, the dictionary loads from an empty table with its own columns instead, and you put rows into the dictionary in the panel.

Three things work as they always do in ClickHouse:

 - A materialized view processes rows only when they are inserted. Deleting them later does not change what it has already written, and saved rows cannot be edited.
 - A refreshable view without `APPEND` replaces all rows of its target at once, without inserting them, so materialized views that read that table do not run on its result. The panel warns about such views.
 - When a view fails, the inserted rows stay in the table, but no view receives them. The panel names the view and the reason.

## Row limit

The sandbox is for checking how rows flow through your views, not for large volumes of data. It has a hard limit, `maxRows` in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#sandboxconfig) or `CHF_SANDBOX_MAX_ROWS`, 1000 by default.

 - A table or view shows at most that many rows. When there are more, the panel says so. A table whose rows can be deleted one by one shows the oldest ones, so rows added past the limit are not shown, except possibly with `Merged`. Elsewhere ClickHouse does not guarantee which rows are returned.
 - `Generate` and `Import` add at most that many rows at a time, and at most that many rows can be waiting to be saved. `Generate` and `Duplicate` add only the rows that fit, and say so. `Copy` takes at most that many rows, and `Paste` inserts the first ones and says how many it dropped.

The limit applies to each action, not to the size of a table: saving or copying again adds more rows, and views can write more rows than they read.

## Lifetime

A sandbox is removed when you close it, close the browser tab or switch to another database. If that fails, for example because the browser crashed, it is removed after it has not been used for `lifetimeMinutes`, 120 by default. Anything you do in the panel starts that time again.

## Timeout

ch-flow waits 30 seconds for ClickHouse, and then the panel says that the server did not respond in time. To wait longer, for example because a view is slow, set `requestTimeoutSeconds` in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#sandboxconfig) or `CHF_SANDBOX_REQUEST_TIMEOUT_SECONDS`. The same timeout applies when `Import` reads the real tables.

 - The time starts again whenever ClickHouse reports progress, so a statement can take longer in total. ClickHouse reports it only between blocks of rows, and a few rows are usually one block, so a single slow view can use up the whole time.
 - ClickHouse does not stop an insert when ch-flow stops waiting. Its rows can still appear, so choose `Reload` before you save, paste or import them again.

## Limits

 - Sharding is not simulated. A view that reads a `Distributed` table and one that reads its local table both process every inserted row.
 - The sandbox connection must always reach the same server, so don't point it at a load balancer that spreads requests over several.
 - One `Save` or `Paste` can send up to 5 MB of rows. `Import` has no size limit, only the [row limit](#row-limit).
 - ClickHouse refuses to insert rows of more than 100 partitions at once, so `Import` can fail for a large table partitioned by day, and may leave part of the rows in the copy. To copy such a table, add `"max_partitions_per_insert_block": 0` to [`clickhouseSettings`](#clickhouse-settings). This also lifts the limit for `Save` and `Paste`, unlike in your real tables.
 - Rows cannot be copied from `Kafka` and other queues, because reading them consumes the messages.
 - Binary data in a `String` or `FixedString` column is shown with replacement characters, so such a row cannot be duplicated, or copied to the clipboard, exactly. `Import` copies it as it is.
 - A `Dynamic` column finds out the type of a typed or pasted value itself, so `42` becomes a number, and a copied `Decimal` or `UUID` may come back as another type.
 - The word `NULL` as text in a column that can be null changes the format of the whole `Save`, and so does an explicit `NULL` in a `Dynamic` column with a `DEFAULT`. In such a `Save`, a tuple, a map or an array of arrays in a `Dynamic` column is stored as text if it contains escaped characters, such as `\'`. ClickHouse 26.3 and older can also change text with tabs or backslashes in a `Dynamic` column, and store an explicit `NULL` as empty text in a `Dynamic` or `Variant` column with a `DEFAULT`. To avoid this, save rows with such values separately from rows with the word `NULL`. That does not help with an explicit `NULL` in a `Dynamic` column.
 - Columns with an `AggregateFunction` type show their final value and cannot be typed in. `Import` copies them as they are.
 - Rows of `Set`, `Join` and `Null` tables cannot be deleted one by one, and neither can those of `Memory` and `Log` tables, [unless they are replaced](#memory-and-log-tables). Use `Clear`.
 - On older ClickHouse servers, single rows of `MergeTree` tables, or only of those with projections, cannot be deleted either. `Delete` is disabled and says so on hover.
 - A dictionary with an `UPDATE_FIELD` loads all rows of its source on every reload, not only the changed ones.
 - Views with parameters cannot be shown.
 - A view is not created when it uses a table function such as `url()`, or a table that ch-flow does not connect to it. That includes `Join` tables read only through `joinGet`.
 - A materialized view is not created when ch-flow has not loaded the table it writes into.
 - A materialized view is not created when the rows it writes would come back to it again and again. This can happen when `Distributed` tables are replaced by their local tables, or when a `Buffer` table writes into a table that feeds it. The panel warns about it.
 - Dictionaries need a password in the sandbox connection, so they are not created when it logs in with a [client certificate only](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#mtls-with-certificate-authentication).
 - If the sandbox server is older than the one with your data, it may not accept some definitions.
