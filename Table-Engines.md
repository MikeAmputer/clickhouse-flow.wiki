This page lists the table engines of ClickHouse, what ch-flow does with each of them, and how that was tested.

Every table appears on the canvas, whatever its engine, with arrows to and from the views that write into it and read it. Some engines also refer to another table, such as `Distributed` and `Buffer`. The remarks say which of these links ch-flow draws.

[Table stats](https://github.com/MikeAmputer/clickhouse-flow/wiki/Usage#table-stats) are available for tables with `MergeTree` engines, `Log`, `StripeLog`, `Set` and `Join`, and for refreshable materialized views.

## How to read the tables

**In the sandbox** says what takes the place of the table in the [sandbox](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox): a copy with the same engine, or an empty `MergeTree` table with a warning in the panel.

**In a comparison** says how well differences are recognized in a [comparison](https://github.com/MikeAmputer/clickhouse-flow/wiki/Database-Comparison):

| In a comparison | Meaning |
| --- | --- |
| Full | Differences in the definition are found, and connection details, such as the host and the user, are [environment only](https://github.com/MikeAmputer/clickhouse-flow/wiki/Database-Comparison#environment-only-differences). |
| Basic | Differences are found as well, but another host, user or key also marks the table as `changed`. Other exceptions are in the remarks. |

ClickHouse hides passwords and tokens, so a difference in them is never found.

**Tested** says how far the engine was tested on ClickHouse 26.11, with one materialized view that writes into the table and one that reads it:

| Tested | Meaning |
| --- | --- |
| Rows | The table held rows. They passed through its copy in the sandbox, and `Import` copied the real ones. |
| Definition | The table was created, but the system behind it was not running. The canvas, the comparison and the sandbox work. `Import` was not tried with real rows. |
| Partly | See the remark. |

## MergeTree engines

| Engine | In the sandbox | In a comparison | Tested | Remarks |
| --- | --- | --- | --- | --- |
| `MergeTree`, `ReplacingMergeTree`, `SummingMergeTree`, `AggregatingMergeTree`, `CoalescingMergeTree`, `CollapsingMergeTree`, `VersionedCollapsingMergeTree` | Same engine | Full | Rows | |
| `GraphiteMergeTree` | Same engine | Full | Rows | The sandbox server needs the same rollup section in its configuration. |
| `Replicated*` versions of all these engines | Same engine, not replicated | Full | Rows | A replicated table compared with one that is not is a change. |
| `Shared*` versions | Same engine, not shared | Full | Partly | They exist only in ClickHouse Cloud. Only covered by automated tests, not tried on a server. |

## Memory, Log and special engines

| Engine | In the sandbox | In a comparison | Tested | Remarks |
| --- | --- | --- | --- | --- |
| `Memory`, `Log`, `TinyLog`, `StripeLog` | Same engine, or `MergeTree` [if configured](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#memory-and-log-tables) | Full | Rows | Single rows can be deleted only from a `MergeTree` copy. |
| `Null` | Same engine | Full | Rows | Keeps no rows, so there is nothing to show or import. The views that read it get the rows you add. |
| `Set` | Same engine | Full | Rows | ClickHouse cannot read rows from it, so the panel shows none and `Import` cannot copy them. |
| `Join` | Same engine | Full | Rows | A view that reads it only through `joinGet` is not created in the sandbox. |
| `Buffer` | Same engine, passes rows on at once | Full | Rows | Linked to its target. See [Buffer tables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#buffer-tables). |
| `Distributed` | The copy of its local table | Full | Rows | Linked to its local table. Sharding is not simulated. |
| `Dictionary` | Same engine | Full | Rows | Linked to its dictionary. |
| `Merge` | `MergeTree` | Full | Rows | Not linked to the tables it reads. |
| `Alias` | `MergeTree` | Basic | Rows | Not linked to its target. Rows written into the copy do not reach the copy of the target. When the two compared databases have different names, the name in the target counts as a change. |
| `Remote`, `RemoteSecure` | `MergeTree` | Basic | Definition | ClickHouse reports them as `Distributed`, so the canvas shows that name. Not linked to the remote table. |
| `EmbeddedRocksDB`, `KeeperMap` | `MergeTree` | Full | Rows | In production a new row replaces the one with the same key. The copy keeps both. Another Keeper path of a `KeeperMap` table is a change. |
| `GenerateRandom`, `FuzzJSON`, `FuzzQuery` | `MergeTree` | Full | Rows | The copy generates nothing. Fill it yourself, or let `Import` copy generated rows. |
| `Executable`, `ExecutablePool` | `MergeTree` | Full | Definition | The copy does not run the script. |
| `TimeSeries` | Cannot be opened | Basic | Partly | Its inner tables appear as separate tables without links to it. The inner tables are always shown as added and removed in a comparison, because their names differ. |
| `QueryRunner` | `MergeTree` | Full | Partly | Tested only on the canvas and in a comparison, without views. By design, the copy keeps the queries instead of running them. |

## Views

| Engine | In the sandbox | In a comparison | Tested | Remarks |
| --- | --- | --- | --- | --- |
| `View`, `MaterializedView` | Same view, reading and writing the copies | Full | Rows | Includes refreshable materialized views. See the [limits](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#limits) of the sandbox. |
| `LiveView` | Left out | Full | Partly | Linked to the table it reads. Tested on ClickHouse 24.1, because 26.11 no longer has it. |
| `WindowView` | Left out | Basic | Partly | Linked to the table it reads. Tested on ClickHouse 24.1, because 26.11 no longer has it. The inner tables are always shown as added and removed in a comparison, because their names differ. |

## Queues

Reading a queue takes messages away from other readers, so ch-flow never reads one, and `Import` is disabled for them.

| Engine | In the sandbox | In a comparison | Tested | Remarks |
| --- | --- | --- | --- | --- |
| `Kafka` | `MergeTree` | Full | Definition | Also tested with a running broker. |
| `RabbitMQ`, `NATS` | `MergeTree` | Full | Definition | |
| `FileLog` | `MergeTree` | Full | Definition | Another path is a change. |
| `S3Queue`, `AzureQueue` | `MergeTree` | Basic | Definition | |

## Files and object storage

A comparison treats another path as a change.

| Engine | In the sandbox | In a comparison | Tested | Remarks |
| --- | --- | --- | --- | --- |
| `File`, `URL` | `MergeTree` | Full | Rows | |
| `S3` | `MergeTree` | Full | Definition | |
| `GCS`, `OSS`, `COSN` | `MergeTree` | Basic | Definition | ClickHouse reports them as `S3`, so the canvas shows that name when it shortens the arguments. |
| `AzureBlobStorage` | `MergeTree` | Basic | Definition | ClickHouse reports it as `Azure`, and the canvas shows that name. |
| `HDFS`, `Hive`, `Hudi` | `MergeTree` | Basic | Definition | |
| `IcebergLocal`, `DeltaLakeLocal` | `MergeTree` | Full | Rows | |
| `PaimonLocal` | `MergeTree` | Full | Definition | Tested only with a view that writes into the table: ClickHouse does not create one that reads it while the storage is unavailable. |
| `Iceberg`, `IcebergS3`, `IcebergAzure`, `IcebergHDFS`, `DeltaLake`, `DeltaLakeS3`, `DeltaLakeAzure`, `Paimon`, `PaimonS3`, `PaimonAzure`, `PaimonHDFS` | `MergeTree` | Basic | Definition | Tested only with a view that writes into the table: ClickHouse does not create one that reads it while the storage is unavailable. |

## Databases and services

| Engine | In the sandbox | In a comparison | Tested | Remarks |
| --- | --- | --- | --- | --- |
| `PostgreSQL` | `MergeTree` | Full | Rows | |
| `MySQL` | `MergeTree` | Full | Definition | |
| `SQLite` | `MergeTree` | Full | Definition | Another path to the database file is a change. |
| `MongoDB`, `ArrowFlight`, `BigQuery`, `YTsaurus` | `MergeTree` | Basic | Definition | |
| `ODBC`, `JDBC` | `MergeTree` | Basic | Definition | ClickHouse hides the connection string, so a difference in it is never found. |
| `Redis` | `MergeTree` | Basic | Definition | In production a new row replaces the one with the same key. The copy keeps both. |
| `MaterializedPostgreSQL` | `MergeTree` | Basic | Definition | Tested only with a view that writes into the table. |
| `Elasticsearch` | `MergeTree` | Basic | Not tested | |

A table of an engine that is not listed here is treated like an external one: it appears on the canvas, a `MergeTree` table takes its place in the sandbox, and its support in a comparison is basic. If something looks wrong, please [open an issue](https://github.com/MikeAmputer/clickhouse-flow/issues).
