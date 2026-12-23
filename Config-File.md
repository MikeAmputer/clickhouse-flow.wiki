To override the default configuration, you can mount your own `config.json` into the container using a Docker volume:

```bash
docker run -p 3000:3000 -v $(pwd)/config.json:/app/config/config.json mikeamputer/ch-flow:latest
```

Partial config is acceptable: `exportConfig`, `canvasConfig`, `stylingConfig`, `mcpConfig`, `sandboxConfig`, or any of their keys can be omitted to use the default values. Entries of `databaseConfigs` have no defaults, so describe each one in full.

Values in the file are case-sensitive and are not validated. If the file is not valid JSON, it is ignored: the error is logged and default values are used.

Settings can also be provided or overridden with [environment variables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Environment-Variables).

## Example

```json
{
  "databaseConfigs": [
    {
      "name": "flow_test",
      "config": {
        "connectionSettings": {
          "url": "http://clickhouse:8123",
          "username": "developer",
          "password": "developer"
        },
        "targetDatabases": ["flow_test"],
        "presentationDatabase": "flow_test"
      }
    },
    {
      "name": "staging",
      "config": {
        "connectionSettings": {
          "url": "https://clickhouse.staging.internal:8443",
          "username": "ch_flow",
          "tls": {
            "certPath": "/app/certs/client.crt",
            "keyPath": "/app/certs/client.key"
          }
        },
        "targetDatabases": ["my_db", "my_db_analytics"],
        "presentationDatabase": "my_db"
      }
    }
  ],
  "exportConfig": {
    "padding": 20
  },
  "canvasConfig": {
    "snapToGrid": true,
    "gridSize": 15,
    "backgroundColor": "#e0e0dc",
    "autoFitView": true
  },
  "stylingConfig": {
    "joinEdgeStyle": "DASHED",
    "distributedEdgeStyle": "DOTTED",
    "engineArgumentsStyle": "SHORTEN_LONG",
    "materializedViewStyle": "AS_SELECT"
  },
  "mcpConfig": {
    "enabled": false,
    "token": "change-me"
  },
  "sandboxConfig": {
    "enabled": false,
    "connectionSettings": {
      "url": "http://clickhouse:8123",
      "username": "ch_flow_sandbox",
      "password": "change-me"
    },
    "database": "ch_flow_sandbox",
    "lifetimeMinutes": 120,
    "requestTimeoutSeconds": 30,
    "allowRealData": true,
    "maxRows": 1000,
    "replaceLogTables": false,
    "replaceMemoryTables": false,
    "clickhouseSettings": {
      "allow_suspicious_low_cardinality_types": 1
    }
  }
}
```

The connection `url` is resolved from inside the ch-flow container, where `localhost` refers to the container itself. Use a name reachable from the container, such as the ClickHouse service name in Docker Compose (`clickhouse` in this example), or `host.docker.internal` to reach ClickHouse on the host machine with Docker Desktop.

For [`https://` connections](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#tls), [private certificate authorities](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#tls-with-a-custom-ca) and [client certificates](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#mutual-tls-mtls), see Secure Connections.

## Overview

### databaseConfigs

An array of configurations for database connections.

An entry is skipped, and an error is written to the server log, if `name`, `url` or `targetDatabases` is missing or empty, if `username` is an empty string, or if `tls` is invalid (see below). `password` may be empty. When several entries have the same `name`, only the first valid one is kept.

Parts of the file with the wrong type, such as a `null` entry or a `databaseConfigs` that is not an array, are also ignored with an error in the server log. This applies to the other sections too, which then use their defaults.

 - `name`: A unique logical name used to identify the config. This value will appear in the database selection dropdown.
 - `config`
   - `connectionSettings`: How to connect to ClickHouse. See [Secure Connections](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#choosing-a-mode) for examples of each connection mode.
     - `url`: URL of the ClickHouse HTTP interface, starting with `http://` or `https://`.
     - `username`: Optional. If omitted, the `default` user is used.
     - `password`: Optional. Omit it or leave it empty for a user without a password, or to log in with a client certificate.
     - `tls`: Optional. A client certificate for servers that require mutual TLS. Leave it out if the server doesn't require one. It has two keys, which are set together and require an `https://` `url`:
       - `certPath`: Path to the client certificate, in PEM format.
       - `keyPath`: Path to the private key of the certificate, in PEM format and without a passphrase.

       With a `password`, the certificate is used only to establish the connection. Without one, the certificate is also used to log in. A `tls` object with both paths empty or omitted is the same as no `tls`.
   - `targetDatabases`: An array of database names (each ClickHouse database is effectively a schema) to include in the flow chart.
   - `presentationDatabase`: Optional. The main database of the flow chart. Its tables are shown without the `database.` name prefix, while tables from other target databases keep it. If omitted, all tables are shown with the prefix.

### exportConfig

 - `padding`: Padding (in pixels) around the exported content. Default: `20`.

### canvasConfig

 - `snapToGrid`: Enables or disables snapping elements to a grid. Default: `true`.
 - `gridSize`: Size of the snapping grid in pixels. Default: `15`.
 - `backgroundColor`: Hex color for canvas background. Default: `"#e0e0dc"`.
 - `autoFitView`: Fit view of flow chart on database selection. Default: `true`.

### stylingConfig

How tables and edges are drawn, for all databases and comparisons.

 - `joinEdgeStyle`: Determines whether joined tables (including comma joins) and lookups (`dictGet`, `dictHas`, `dictIsIn` and `IN table`) are treated as an additional data source, and how their edges are drawn, both on the canvas and in exports. Default: `"DASHED"`. Tables selected `FROM` inside a subquery, including a joined one, are data sources regardless of this setting, and their edges are drawn as solid lines. Possible values:
   - `NONE` — Joined tables and lookups add no edges.
   - `COMMON` — Edges from joined tables and lookups look like any other edge.
   - `DASHED` — Edges from joined tables and lookups are drawn as dashed lines.
 - `distributedEdgeStyle`: Determines how a `Distributed` table is linked to its local table. The link has no arrow, and is drawn only when the local table is in one of the target databases. A `Distributed` table is placed directly under its local table. Default: `"DOTTED"`. Possible values:
   - `NONE` — No link.
   - `COMMON` — A solid line.
   - `DASHED` — A dashed line.
   - `DOTTED` — A dotted line.
 - `engineArgumentsStyle`: Determines how the arguments in the parentheses of a table engine are shown, such as those of `Distributed(...)`. `SETTINGS` are not arguments and are not affected. Default: `"SHORTEN_LONG"`. Possible values:
   - `SHORTEN_LONG` — Arguments are replaced with `…`, which shows them on hover, when there are more than two of them, and for any arguments of `Replicated*`, `URL`, `File` and `S3` engines.
   - `SHORTEN_ALL` — All arguments are replaced with `…`, which shows them on hover.
   - `FULL` — Arguments are written out after the engine name, however wide that makes the table.
   - `ROWS` — Only the engine name is shown. The arguments are listed in an `ENGINE ARGUMENTS` row of the expandable engine details.

   Hover text is not part of PDF and SVG exports. Use `FULL` to include the arguments in them, or `ROWS` and expand the details before exporting.
 - `materializedViewStyle`: Determines how a materialized view is displayed. Default: `"AS_SELECT"`. Possible values:
   - `ROWS` — Display materialized view output as regular table rows stated in DDL (legacy behavior).
   - `AS_SELECT` — Display the materialized view using its SELECT query.
   - `CREATE_COMMAND` — Display the full CREATE statement.

### mcpConfig

An endpoint that lets AI agents read the schema, data lineage and table stats of the configured databases. See [MCP Server](https://github.com/MikeAmputer/clickhouse-flow/wiki/MCP-Server) for what it exposes and how to connect a client.

 - `enabled`: Serves the endpoint at `/mcp`. Default: `false`.
 - `token`: Optional. When set, clients must send it as `Authorization: Bearer <token>`. An empty token makes the endpoint refuse all requests; leave the field out to allow access without one.

### sandboxConfig

A database where ch-flow may create empty copies of a lineage, to run test data through it. See [Sandbox](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox) for how it works and [which rights it needs](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#setting-it-up).

 - `enabled`: Offers `Open in sandbox` in the context menu of tables. Default: `false`.
 - `connectionSettings`: How to connect to the sandbox database, with the same keys as in [`databaseConfigs`](#databaseconfigs). `username` is required here.
 - `database`: Name of the database for sandbox tables. It must exist already: ch-flow creates and drops only tables, views and dictionaries in it.
 - `lifetimeMinutes`: A sandbox is removed when it has not been used for this many minutes. Default: `120`.
 - `requestTimeoutSeconds`: How long ch-flow waits for ClickHouse without a response, a whole number of seconds ([see Timeout](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#timeout)). Default: `30`.
 - `allowRealData`: Lets users copy rows of real tables into a sandbox. When it is `false`, ch-flow refuses to, and `Import` is disabled. Default: `true`.
 - `maxRows`: The most rows that the sandbox shows, generates, pastes, saves or copies at once ([see Row limit](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#row-limit)). Default: `1000`.
 - `replaceLogTables`: Create copies of `Log`, `TinyLog` and `StripeLog` tables as `MergeTree`, so that single rows can be deleted. See [Memory and Log tables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#memory-and-log-tables). Default: `false`.
 - `replaceMemoryTables`: The same for `Memory` tables. Default: `false`.
 - `clickhouseSettings`: [ClickHouse settings](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#clickhouse-settings) to send with every statement on the sandbox connection, such as those that allow types your tables use. Default: `{}`.

If `url`, `username` or `database` is missing, or another value is invalid, the sandbox stays off and an error is written to the server log.

## Upgrading from 0.x

Version 1.0 moves all display settings to [`stylingConfig`](#stylingconfig), where they apply to every database, and removes the settings that were deprecated. The old names are ignored without an error, so rename them when you upgrade:

| Before 1.0 | Since 1.0 |
|------------|-----------|
| `joinEdgeStyle` of a database | `stylingConfig.joinEdgeStyle` |
| `respectJoins` of a database | `stylingConfig.joinEdgeStyle`: `"COMMON"` for `true`, `"NONE"` for `false` |
| `distributedEdgeStyle` of a database | `stylingConfig.distributedEdgeStyle` |
| `engineArgumentsStyle` of a database | `stylingConfig.engineArgumentsStyle` |
| `materializedViewsConfig.renderMode` | `stylingConfig.materializedViewStyle` |
| `exportConfig.format` | Removed, it had no effect |

The values of the moved settings are the same. For the variables, see [Environment Variables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Environment-Variables#upgrading-from-0x).
