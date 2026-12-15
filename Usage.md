This page describes what the ch-flow canvas shows and how to work with it. Connections and display options are set in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File) or with [environment variables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Environment-Variables).

## Canvas

Pick a configuration in the dropdown in the top-left corner to load its tables. Scroll to zoom (between 10% and 100%) and drag the background to pan. The control panel in the bottom-left corner has the following buttons:

 - Zoom in, zoom out and fit the whole graph into view.
 - Toggle interactivity. When it is locked, tables cannot be dragged or selected.
 - Export the graph to `PDF` or `SVG`, depending on `exportConfig.format`.

The browser's own right-click menu is turned off everywhere except in text fields, so that the right-click menu of a table can be used.

## Reading the graph

Every table, view and materialized view is a node, and an arrow points from a source to the table that is filled from it.

 - A table that stores data has a black header. Views, materialized views and other tables without their own data have a dark grey one.
 - The arrow in the header collapses or expands the list of columns.
 - The footer shows the engine. When the table has a sorting, partition, primary or sampling key, or engine arguments, the arrow in its footer shows them as rows. Engine arguments may be shortened, see `engineArgumentsStyle`.
 - A materialized view shows its query or its `CREATE` statement, depending on `materializedViewsConfig.renderMode`.
 - A refreshable materialized view has an icon in the footer. Hover over it to see the refresh schedule, or the views it depends on.
 - Joined tables, dictionary lookups and `Distributed` links are drawn according to `joinEdgeStyle` and `distributedEdgeStyle`.
 - A materialized view created without `TO` stores its data in a hidden inner table, named `.inner_id.<view uuid>` (or `.inner.<view name>` in databases with the `Ordinary` engine). The inner table is shown as a regular table, and an arrow leads to it from the view. Select from the view itself in queries, not from the inner table.

## Search

Press `Ctrl+F` (`Cmd+F` on macOS) to search table and column names. Matching tables are highlighted and the others are faded. A table whose matching columns are hidden by a collapsed column list says how many columns match.

 - `Enter` and `Shift+Enter` step to the next and the previous match, lineage by lineage, and center the canvas on it.
 - `Esc` clears the table selection. With nothing selected, it closes the search.

Stats nodes are never matched by the search. They are faded for as long as the search is open.

## Selection

Click a table to select it. Hold `Shift` and click tables to select several of them, or hold `Shift` and drag over the canvas to select an area. Selected tables are drawn with a blue frame and can be dragged together. `Esc` clears the selection.

## Table stats

Right-click a table and choose `Show stats` to see its numbers in a temporary node placed next to the table. The node is joined to the table by a faint line, can be dragged anywhere, and is closed with the cross in its header. Deleting the table from the canvas closes its stats node too.

The entry is offered only for tables that can have stats: tables that store data and report their row count (for example those of the `MergeTree` family) and refreshable materialized views. Plain views and materialized views with `TO` hold no data themselves, so look at the table they write to. Dictionaries, `Distributed`, `Kafka`, `File`, `URL` and `PostgreSQL` tables have none either.

The numbers are read when the node is opened and are not updated afterwards. Choose `Show stats` on the same table again to reload them into the same node. While they are loading the node shows a spinner, and if they cannot be loaded it says why. Reading them takes read-only queries to `system.tables` and `system.parts`, and to `system.view_refreshes` for materialized views, limited to the target databases of the configuration.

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

The export button saves the whole graph, not just the visible part, in the format set by `exportConfig.format`. The result looks like the canvas without the interface:

 - Open stats nodes are included as they are. Times stay in UTC, since hover text is not part of the export.
 - Buttons, the control panel, the search box, the selection frame and search highlighting are left out.
 - Hover text such as shortened engine arguments is not exported. See `engineArgumentsStyle` for ways to keep that information.

Close the stats nodes you do not want before exporting.
