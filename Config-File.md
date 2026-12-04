To override the default configuration, you can mount your own `config.json` into the container using a Docker volume:

```bash
docker run -p 3000:3000 -v $(pwd)/config.json:/app/config/config.json mikeamputer/ch-flow:latest
```

Partial config is acceptable: `exportConfig`, `canvasConfig`, `materializedViewsConfig`, or any of their keys can be omitted to use the default values. Entries of `databaseConfigs` have no defaults, so describe each one in full.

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
        "presentationDatabase": "flow_test",
        "respectJoins": true
      }
    }
  ],
  "exportConfig": {
    "format": "PDF",
    "padding": 20
  },
  "canvasConfig": {
    "snapToGrid": true,
    "gridSize": 15,
    "backgroundColor": "#e0e0dc",
    "autoFitView": true
  },
  "materializedViewsConfig":
  {
    "renderMode": "AS_SELECT"
  }
}
```

The connection `url` is resolved from inside the ch-flow container, where `localhost` refers to the container itself. Use a name reachable from the container, such as the ClickHouse service name in Docker Compose (`clickhouse` in this example), or `host.docker.internal` to reach ClickHouse on the host machine with Docker Desktop.

## Overview

### databaseConfigs

An array of configurations for database connections.

 - `name`: A unique logical name used to identify the config. This value will appear in the database selection dropdown.
 - `config`
   - `connectionSettings`: Includes ClickHouse `url`, `username`, and `password`.
   - `targetDatabases`: An array of database names (each ClickHouse database is effectively a schema) to include in the flow chart.
   - `presentationDatabase`: The main database of the flow chart. Its tables are shown without the `database.` name prefix, while tables from other target databases keep it.
   - `respectJoins`: Treat joined tables (including comma joins) as an additional data source when calculating edges. Considered `false` if omitted. Tables selected `FROM` inside a subquery, including a joined one, are data sources regardless of this setting.

### exportConfig

 - `format`: Export format, either `"PDF"` or `"SVG"`. Default: `"PDF"`.
 - `padding`: Padding (in pixels) around the exported content. Default: `20`.

### canvasConfig

 - `snapToGrid`: Enables or disables snapping elements to a grid. Default: `true`.
 - `gridSize`: Size of the snapping grid in pixels. Default: `15`.
 - `backgroundColor`: Hex color for canvas background. Default: `"#e0e0dc"`.
 - `autoFitView`: Fit view of flow chart on database selection. Default: `true`.

### materializedViewsConfig

 - `renderMode`: Determines how a materialized view is displayed. Default: `"AS_SELECT"`. Possible values:
   - `ROWS` — Display materialized view output as regular table rows stated in DDL (legacy behavior).
   - `AS_SELECT` — Display the materialized view using its SELECT query.
   - `CREATE_COMMAND` — Display the full CREATE statement.