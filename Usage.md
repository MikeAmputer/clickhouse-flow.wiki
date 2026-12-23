This page describes what the ch-flow canvas shows and how to work with it. Connections and display options are set in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File) or with [environment variables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Environment-Variables).

## Canvas

Pick a configuration in the dropdown in the top-left corner to load its tables. Scroll to zoom (between 10% and 100%) and drag the background to pan.

Right-clicking the canvas opens the ch-flow [context menu](#context-menu) instead of the browser's one. It is where the whole graph is exported, the view is fitted and the layout is locked.

## Reading the graph

Every table, view and materialized view is a node, and an arrow points from a source to the table that is filled from it.

 - A table that stores data has a black header. Views, materialized views and other tables without their own data have a dark grey one.
 - The arrow in the header collapses or expands the list of columns.
 - `Nested` and long `Enum` types are shortened and can be expanded, see [Nested and Enum columns](#nested-and-enum-columns).
 - The footer shows the engine. When the table has a sorting, partition, primary or sampling key, or engine arguments, the arrow in its footer shows them as rows. Engine arguments may be shortened, see [`engineArgumentsStyle`](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs).
 - A table with projections has a `PROJECTIONS` row below those. The arrow in that row lists their names, and the arrow next to a name shows the query of that projection.
 - A materialized view shows its query or its `CREATE` statement, depending on [`materializedViewsConfig.renderMode`](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#materializedviewsconfig).
 - A refreshable materialized view has an icon in the footer. Hover over it to see the refresh schedule, or the views it depends on.
 - Joined tables, dictionary lookups and `Distributed` links are drawn according to [`joinEdgeStyle`](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs) and [`distributedEdgeStyle`](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs).
 - A materialized view created without `TO` stores its data in a hidden inner table, named `.inner_id.<view uuid>` (or `.inner.<view name>` in databases with the `Ordinary` engine). The inner table is shown as a regular table, and an arrow leads to it from the view. Select from the view itself in queries, not from the inner table.

## Nested and Enum columns

A `Nested` or a long `Enum` column is shown with a shortened type, such as `Nested(…)` or `Enum8(…)`. Hover over the type to read it in full. The arrow next to it expands the column into rows:

 - A `Nested` column has a row for each field, with its name and type. A field that is a `Nested` or a long `Enum` itself has its own arrow, at any depth.
 - An `Enum` column has a row for each value, with its name and number.

An `Enum` type of up to 40 characters, such as `Enum8('new' = 1, 'paid' = 2)`, is shown in full. An `Enum` inside `Array` or `Nullable` is shortened the same way. `Tuple` and `Map` types are always shown in full, even when they contain an `Enum`.

By default ClickHouse flattens a `Nested` column into a separate array column for each field, such as `orders.id` and `orders.price`, and that is how they are shown. A `Nested` stays one column when the table was created with `flatten_nested = 0`. A `Nested` inside a flattened one is not flattened further, so it is shown as `Array(Nested(…))` and can be expanded.

Expanding a column does not move the tables around it, so a long one can cover the table below.

## Comparing databases

With more than one configuration available, you can compare the schemas of two of them, for example dev and prod. Load the first one, click `Add to comparison` next to the dropdown and pick the second one in `Compare with`. Both are drawn as one graph, with added, removed and changed tables, columns and arrows marked.

See Database Comparison for how to [read the result](https://github.com/MikeAmputer/clickhouse-flow/wiki/Database-Comparison#reading-the-result), [step through the differences](https://github.com/MikeAmputer/clickhouse-flow/wiki/Database-Comparison#stepping-through-the-differences) and [compare table definitions](https://github.com/MikeAmputer/clickhouse-flow/wiki/Database-Comparison#comparing-definitions).

## Sandbox

When it is enabled, right-click a table and choose `Open in sandbox` to run test data through its lineage. ch-flow creates empty copies of the tables and views, you insert rows, and you see what every view makes of them. See [Sandbox](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox) for how to set it up and use it.

## Search

Press `Ctrl+F` (`Cmd+F` on macOS) to search table and column names, fields of `Nested` columns and values of `Enum` columns. Matching tables are highlighted and the others are faded. A table whose matching columns are hidden by a collapsed column list says how many columns match, and a collapsed `Nested` or `Enum` column says how many of its fields or values match.

 - `Enter` and `Shift+Enter` step to the next and the previous match, lineage by lineage, and center the canvas on it.
 - `Esc` clears the table selection. With nothing selected, it closes the search.

Stats nodes are never matched by the search. They are faded for as long as the search is open.

## Arranging arrows

Tables can be dragged, and so can both ends of an arrow. Arrows are locked at first: right-click the canvas and choose `Nothing` under `Lock`. Then hover over an arrow to see a blue dot at each end, and drag a dot along the border of its table to change the order of the arrows, or around a corner to move the end to another side. When you release it, all ends on that side are spread evenly again.

The new order stays when you move tables, and is included in the [export](#export). Like the positions of the tables, it is lost when the page is reloaded or another configuration is picked. Links of `Distributed` tables can be arranged in the same way, but the line to a stats node cannot. To protect the result from accidental changes, lock the arrows again, or the whole layout, see `Lock` in the [context menu](#context-menu).

## Selection

Click a table to select it. Hold `Shift`, or `Ctrl` (`Cmd` on macOS), and click tables to select several of them. Hold `Shift` and drag over the canvas to select an area. Press `Ctrl+A` (`Cmd+A` on macOS) to select every node on the canvas, stats nodes included. It does nothing while a text field such as the search box has focus. Selected tables are drawn with a blue frame and can be dragged together. `Esc` clears the selection. The selection is what the `selected` entries of the [context menu](#context-menu) work on.

## Context menu

Right-click the canvas to open a menu. Its entries depend on where you click and on what is selected. An entry that does not apply is left out, and an entry that applies but has nothing to work on is grayed out. Right-clicking does not change the selection.

| Where you click | Entries |
| --- | --- |
| Background | `Export as`, `Fit view`, `Lock` |
| Background, something selected | `Export as`, `Export selected as`, `Fit view`, `Lock` |
| Table | `Show stats`, `Open in sandbox` |
| Table that is selected | `Show stats`, `Open in sandbox`, `Export selected as` |
| Table that is selected together with other nodes | `Show stats`, `Show stats for selected`, `Open in sandbox`, `Export selected as` |
| Stats node | `Reload stats`, `Close` |
| Stats node that is the only selected node | `Reload stats`, `Export selected as`, `Close` |
| Stats node that is selected together with other stats nodes | `Reload selected`, `Export selected as`, `Close selected` |
| Stats node that is selected together with a table | `Show stats for selected`, `Reload selected`, `Export selected as`, `Close selected` |

The entries for the selection are offered only when the node you click is part of it. Right-click a node outside the selection and you get the entries for that node alone. The selection counts every selected node, stats nodes included. A table inside a multi-selection can be right-clicked like any other. A stats node is a node like a table, not the background, so it never offers `Export as`.

 - `Show stats` opens the stats of the table under the cursor, see [Table stats](#table-stats).
 - `Show stats for selected` opens the stats of every selected table that can have them. It is grayed out when none of them can, and left out when only stats nodes are selected.
 - `Reload stats` reads the numbers of a stats node again, and `Close` closes it, like the cross in its header. They act on the stats node you clicked, when it is not selected or is the only selected node.
 - `Reload selected` and `Close selected` do the same for every selected stats node. They replace the two entries above when the stats node you clicked is selected together with other nodes. Selected tables are left alone.
 - `Open in sandbox` opens the lineage of the table you clicked in the [sandbox](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox). It is left out when the sandbox is off, already open, or while comparing databases, and grayed out for tables that [cannot be copied](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#opening-a-sandbox).
 - `Export as` saves the whole graph, and `Export selected as` saves only the selected nodes. Both open a list of formats, `PDF` and `SVG`, when you click them or rest the pointer on them for a moment, see [Export](#export). The whole graph is exported from the background, so a click on a table offers only the selected export, and only when that table is selected.
 - `Fit view` fits the whole graph into view.
 - `Lock` protects the layout from accidental changes. It opens a list in which the current choice has a check mark:
   - `Nothing` lets you change everything.
   - `Edges` stops edges, the arrows between tables, from being selected or deleted, and their ends from being dragged. Tables can still be selected and dragged, and their edges follow them. This is the default, and it is set again when the page is reloaded or another configuration is picked.
   - `Everything` also stops tables and stats nodes from being dragged or deleted. They can still be selected, for example to export only a part of the graph, and right-clicking them still works.

## Table stats

Right-click a table and choose `Show stats` to see its numbers in a temporary node placed next to the table. To open them for several tables at once, select the tables and choose `Show stats for selected`. The node is joined to the table by a faint line, can be dragged anywhere, and is closed with the cross in its header. Deleting the table from the canvas closes its stats node too.

The entries are enabled only for tables that can have stats: tables that store data and report their row count (for example those of the `MergeTree` family) and refreshable materialized views. Plain views and materialized views with `TO` hold no data themselves, so look at the table they write to. For such tables `Show stats` is grayed out. Dictionaries, `Distributed`, `Buffer`, `Kafka`, `File`, `URL` and `PostgreSQL` tables have none either.

The numbers are read when the node is opened and are not updated afterwards. Choose `Show stats` on the same table again, or `Reload stats` on the stats node, to reload them into the same node. While they are loading the node shows a spinner, and if they cannot be loaded it says why. Reading them takes read-only queries to `system.tables` and `system.parts`, and to `system.view_refreshes` for materialized views, limited to the target databases of the configuration.

### Tables with data

A row is left out when its value is not available.

| Stat | Meaning |
| --- | --- |
| `rows` | Number of rows in the table. |
| `on disk` | Compressed size of the data in active parts. Tables without parts report the size ClickHouse gives for the table. |
| `uncompressed` | Size of the same data before compression. |
| `ratio` | `uncompressed` divided by `on disk`. Left out when nothing is stored on disk. |
| `active parts` | Number of active data parts. |
| `partitions` | Number of partitions that have active parts. |
| `last modified` | The latest modification time among the active parts. |

`on disk` counts the files of every part, such as indexes and marks, but `uncompressed` counts only column data. For a very small table with a few parts the fixed per-part files weigh more than the data, so `on disk` can be larger than `uncompressed` and `ratio` can be below `1x`. On real tables the ratio is usually well above it.

### Refreshable materialized views

These views hold no data themselves. Their stats describe the refresh, as reported by `system.view_refreshes`:

| Stat | Meaning |
| --- | --- |
| `status` | The state ClickHouse reports, for example `Scheduled` or `WaitingForDependencies`. |
| `last success` | When the last successful refresh finished. |
| `duration` | How long that refresh took. |
| `next refresh` | When the next refresh is scheduled. Left out when none is scheduled, for example while a view waits for its dependencies. |
| `rows read` | Rows read by the refresh. |
| `rows written` | Rows written by the refresh. |
| `retries` | Number of retries of the current refresh. Shown only when it is not zero. |
| `last error` | The error of the last failed refresh, shortened. Hover over it to read the full text. Shown only when there is one. |

### Time zone

All times are shown in UTC and marked as such, so that they read the same wherever the server and the browser are. Hover over a time to see the same moment in the time zone of your browser, for example `2026-12-15 15:35:28 GMT+7`.

## Export

Right-click the background and choose `Export as` to save the whole graph, not just the visible part, as `PDF` or `SVG`. The format is picked each time. While an export is running, the bottom-left corner shows a spinner. `Export selected as` saves only the selected nodes and the arrows between them, cropped to their bounds, also in the format you pick. Arrows that lead to a node outside the selection are left out. The result looks like the canvas without the interface:

 - Open stats nodes are included as they are. Times stay in UTC, since hover text is not part of the export.
 - Buttons, the search box, the selection frame and search highlighting are left out.
 - `Nested` and `Enum` columns are exported as they are on the canvas, expanded or collapsed. Expand the ones you want to keep in full.
 - Projections are exported as they are on the canvas. With the `PROJECTIONS` row open all their names are included, but only the queries you have opened.
 - Hover text such as shortened engine arguments is not exported. See [`engineArgumentsStyle`](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs) for ways to keep that information.

Close the stats nodes you do not want before exporting the whole graph. For a selected export, leave them out of the selection.
