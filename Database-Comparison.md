This page describes how to compare the schemas of two databases in ch-flow, for example dev and prod, or a database before and after a migration. For the canvas itself, see [Usage](https://github.com/MikeAmputer/clickhouse-flow/wiki/Usage).

Only schemas are compared: tables, views, materialized views and dictionaries, their definitions and the dependencies between them. Data is not read or compared.

## Starting a comparison

Each side of a comparison is a configuration from the dropdown, so both databases have to be configured first, see [Config File](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs). They can be on different servers.

1. Pick the first database in the dropdown in the top-left corner.
1. Click `Add to comparison` next to it. The button is shown when there is more than one configuration.
1. Pick the second database in `Compare with`. The comparison starts right away.

The first database is the base and the second one is the target. Differences are described as the way from the first to the second: a table that exists only in the second database is `added`, and one that exists only in the first is `removed`. To read it the other way around, click `Flip databases` between the two dropdowns.

Click `Cancel comparison` to return to the first database alone.

## Reading the result

Both databases are drawn as one graph. A table that differs has a colored label above its header:

| Color | Status | Meaning |
| --- | --- | --- |
| Green | `added` | The table exists only in the second database. |
| Red | `removed` | The table exists only in the first database. |
| Blue | `changed` | The table exists in both and its definition differs. The label lists what changed, for example `changed: columns, TTL`. |
| Grey | `environment only` | The definitions differ only in values that usually depend on the deployment, see [Environment only differences](#environment-only-differences). |

Tables without differences have no label. They are faded, as are tables with environment only differences.

Arrows are colored the same way: green for a dependency that exists only in the second database, red for one that exists only in the first, and blue for one that exists in both but changed its kind, for example from a source to a join.

## What counts as a change

| In the label | What changed | Where to see it |
| --- | --- | --- |
| `columns` | A column was added or removed, or its type, default kind or default expression changed. | On the column, see [Columns](#columns). |
| `column order` | The columns that exist in both databases are in a different order. | In the diff. Moved columns are not marked on their own. |
| `engine` | The engine or its arguments. | An `ENGINE` row in the expanded footer when its description changed, and the diff. |
| `sorting key`, `primary key`, `partition key`, `sampling key` | The corresponding key. | The row of that key in the expanded footer, as `old → new`, and the diff. |
| `TTL` | The TTL of the table. | In the diff. |
| `query` | The `SELECT` of a view or materialized view. | In the diff. |
| `definition` | Anything else in the `CREATE` statement, such as settings, indexes, projections, a column codec or column TTL, or the `TO` target of a materialized view. | In the diff. |
| `comments` | The comment of the table, or of a column that exists in both databases. | In the diff. |

Formatting differences are ignored.

## Columns

A column that differs has a colored stripe on its left edge:

 - An added column has a green stripe.
 - A removed column has a red stripe and is crossed out.
 - A changed column has a blue stripe. A new type is shown as `UInt32 → UInt64`. When the default value or expression changed, the type is underlined, and hovering over it shows the old and the new one.

In a `Nested` or `Enum` column, the fields or values that differ are marked the same way, and the column starts expanded. See [Nested and Enum columns](https://github.com/MikeAmputer/clickhouse-flow/wiki/Usage#nested-and-enum-columns).

 - A field with a new type is shown as `UInt32 → UInt64`. When only the order of the fields changed, the column stays collapsed, and hovering over its type says so.
 - An `Enum` value with a new number is shown as `5 → 8`, and a renamed one as `'packed' → 'prepared'`. A value counts as renamed when its number stays the same.
 - A very short `Enum` change is shown in full instead, such as `Enum8('a' = 1) → Enum8('a' = 1, 'b' = 2)`.
 - When a column changes to or from a `Nested` or a long `Enum`, such as `Enum8(…) → String`, hovering over the type shows the full definition.

## Stepping through the differences

The bar under the dropdowns counts the tables in each status, for example `2 added`, `2 removed`, `12 changed`. Click a count to focus on those tables: they are outlined, the other tables are faded and the canvas moves to the first one.

 - Click the same count again, or use the up and down arrows next to the position (`1 / 12`), to go through the tables one by one. They are visited lineage by lineage, in the same order as search matches.
 - Click another count to switch to it.
 - Click the cross or press `Esc` to show everything again. With tables selected, the first `Esc` clears the selection.

`Ctrl+F` (`Cmd+F` on macOS) searches the compared graph as usual, and replaces the focus on a count.

## Comparing definitions

Click the label of a table (`view diff`) to open its `CREATE` statements side by side, the first database on the left and the second on the right, with the changed lines and words highlighted. For an added or removed table, one side is empty. Close it with the cross or `Esc`.

## How tables are matched

Tables are matched by name. A renamed table is shown as one removed and one added table, and the same goes for a renamed column. The hidden inner table of a materialized view created without `TO` is matched by the name of its view, so it does not matter that its UUID differs.

When each configuration has a single target database, the names of the two databases do not have to match: `analytics_dev` can be compared with `analytics_prod`. In the diff the database name is left out, or shown as `{db}`. Configurations with several target databases can be compared only when they target databases with the same names.

## Environment only differences

A table is marked `environment only` when nothing but the following differs:

 - The user in `DEFINER`. On a materialized view, also whether `DEFINER = <user> SQL SECURITY DEFINER` is there at all, since it is the default and ClickHouse does not always store it.
 - The cluster name of a `Distributed` table
 - The broker list and the consumer group of a `Kafka` table
 - The address, user, password and virtual host of a `RabbitMQ` table
 - The servers, user, password, token, credentials file and queue group of a `NATS` table
 - The address, database, user and password of a `PostgreSQL` or `MySQL` table
 - The scheme and host of a `URL` table. The path is compared.
 - The scheme and host, access key and secret of an `S3` table, or the name of its named collection. The path is compared, so a bucket name counts as a change when it is part of the path, as in `http://minio:9000/bucket/file.csv`. Having keys on one side and `NOSIGN` on the other is a change too.
 - The host, port, user and password of a dictionary source, and its database when the source is not ClickHouse

If anything else differs as well, the table is `changed`.

Replication is not treated as an environment difference: `ReplicatedMergeTree` compared with `MergeTree` is an engine change.

## Good to know

 - Display options such as join handling, edge styles and engine argument style are the same as for a single database, see [`stylingConfig`](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#stylingconfig).
 - Table stats are not available while comparing. Cancel the comparison to open them.
 - A comparison can be exported to `PDF` or `SVG` like any graph. Labels and colors are included.
