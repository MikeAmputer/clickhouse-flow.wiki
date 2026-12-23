## General Configuration

| Variable            | Type    | Description                              | Default                    |
|---------------------|---------|------------------------------------------|----------------------------|
| `CHF_CONFIG_PATH`   | string  | Path to the config JSON file             | `/app/config/config.json`  |
| `CHF_CACHE_CONFIG`  | boolean | Enable or disable config caching         | `true`                     |

---

## Database Configuration

These values define a database configuration that is added to the beginning of the `databaseConfigs` array in `config.json` at runtime. For a more complex or multiple DB configurations, use [configuration file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs).

| Variable             | Type    | Description                                  |
|----------------------|---------|----------------------------------------------|
| `CHF_DB_URL`         | string  | Full database connection URL                 |
| `CHF_DB_USERNAME`    | string  | Database username                            |
| `CHF_DB_PASSWORD`    | string  | Optional database password (defaults to an empty string) |
| `CHF_DB_NAME`        | string  | Name of the database                         |
| `CHF_DB_CONFIG_NAME` | string  | Optional name used to identify this database configuration (defaults to `CHF_DB_NAME` if not set) |
| `CHF_DB_TLS_CERT_PATH` | string | Optional path to a client certificate in PEM format, for mutual TLS ([see TLS section](#tls)) |
| `CHF_DB_TLS_KEY_PATH` | string | Optional path to the private key of the client certificate, in PEM format and without a passphrase |

`CHF_DB_URL`, `CHF_DB_USERNAME`, and `CHF_DB_NAME` are all required: if any of them is missing, no database configuration is added. If only some of them are set, the server log names the missing ones.

`CHF_DB_TLS_CERT_PATH` and `CHF_DB_TLS_KEY_PATH` are set together, or not at all. Empty values are the same as unset ones. If only one of them is set, or if they are used with a `CHF_DB_URL` that doesn't start with `https://`, the database configuration is skipped and an error is written to the server log.

The resulting configuration uses `CHF_DB_NAME` as both the only target database and the presentation database.

An entry in `config.json` with the same name is replaced by this configuration.

---

## TLS

To connect over TLS, use an `https://` URL in `CHF_DB_URL`. Depending on the server, the following may be needed as well:

| Variable | Needed when |
|----------|-------------|
| `NODE_EXTRA_CA_CERTS` | The server certificate is [self-signed or signed by a private CA](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#tls-with-a-custom-ca). A standard Node.js variable with the path to the CA certificate in PEM format. It applies to all connections, including those from `config.json` |
| `CHF_DB_TLS_CERT_PATH` and `CHF_DB_TLS_KEY_PATH` | The server [requires a client certificate (mutual TLS)](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#mutual-tls-mtls). Without `CHF_DB_PASSWORD`, the certificate is also used to log in |

See Secure Connections for [all modes](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#choosing-a-mode), setup instructions and [troubleshooting](https://github.com/MikeAmputer/clickhouse-flow/wiki/Secure-Connections#troubleshooting).

---

## Export Settings

Each value provided will override the corresponding key in the `exportConfig` section of `config.json` at runtime.

| Variable            | Type   | Description                            | Allowed Values      |
|---------------------|--------|----------------------------------------|---------------------|
| `CHF_EXPORT_PADDING`| number | Padding (in pixels) applied on export  | Non-negative integer|

---

## Canvas Settings

Each value provided will override the corresponding key in the `canvasConfig` section of `config.json` at runtime.

| Variable                       | Type    | Description                                         | Notes / Example          |
|--------------------------------|---------|-----------------------------------------------------|--------------------------|
| `CHF_CANVAS_SNAP_TO_GRID`      | boolean | Snap canvas elements to a grid                      |                          |
| `CHF_CANVAS_GRID_SIZE`         | number  | Grid size in pixels                                 | Positive integer         |
| `CHF_CANVAS_BACKGROUND_COLOR`  | string  | Hex color for canvas background (`#rrggbb` format)  | e.g. `#ffffff`           |
| `CHF_CANVAS_AUTO_FIT_VIEW`     | boolean | Fit view of flow chart on database selection        |                          |

---

## Styling Settings

Each value provided will override the corresponding key in the `stylingConfig` section of `config.json` at runtime. See the [config section](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#stylingconfig) for what the values mean.

| Variable                              | Type | Description                                                        | Allowed Values |
|---------------------------------------|------|--------------------------------------------------------------------|----------------|
| `CHF_STYLING_JOIN_EDGE_STYLE`         | enum | How edges from joined tables and lookups are drawn                 | `NONE`, `COMMON`, `DASHED` (default) |
| `CHF_STYLING_DISTRIBUTED_EDGE_STYLE`  | enum | How a `Distributed` table is linked to its local table             | `NONE`, `COMMON`, `DASHED`, `DOTTED` (default) |
| `CHF_STYLING_ENGINE_ARGUMENTS_STYLE`  | enum | How the arguments of a table engine are shown                      | `SHORTEN_LONG` (default), `SHORTEN_ALL`, `FULL`, `ROWS` |
| `CHF_STYLING_MATERIALIZED_VIEW_STYLE` | enum | How a materialized view is displayed                               | `ROWS`, `AS_SELECT` (default), `CREATE_COMMAND` |

---

## MCP Settings

Each value provided will override the corresponding key in the `mcpConfig` section of `config.json` at runtime.

| Variable          | Type    | Description                                                                 | Default |
|-------------------|---------|-----------------------------------------------------------------------------|---------|
| `CHF_MCP_ENABLED` | boolean | Serve an MCP endpoint for AI agents at `/mcp` ([see MCP Server](https://github.com/MikeAmputer/clickhouse-flow/wiki/MCP-Server)) | `false` |
| `CHF_MCP_TOKEN`   | string  | Optional token that clients must send as `Authorization: Bearer <token>`    | not set |

---

## Sandbox Settings

Each value provided will override the corresponding key in the `sandboxConfig` section of `config.json` at runtime.

| Variable                        | Type    | Description                                                                 | Default |
|---------------------------------|---------|-----------------------------------------------------------------------------|---------|
| `CHF_SANDBOX_ENABLED`           | boolean | Let users run test data through copies of their tables ([see Sandbox](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox)) | `false` |
| `CHF_SANDBOX_DB_URL`            | string  | Full connection URL of the sandbox database                                 | not set |
| `CHF_SANDBOX_DB_USERNAME`       | string  | Username, with [rights to create and drop tables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#setting-it-up) | not set |
| `CHF_SANDBOX_DB_PASSWORD`       | string  | Optional password                                                           | empty   |
| `CHF_SANDBOX_DB_NAME`           | string  | Name of an existing database for sandbox tables                             | not set |
| `CHF_SANDBOX_DB_TLS_CERT_PATH`  | string  | Optional path to a client certificate in PEM format, for mutual TLS         | not set |
| `CHF_SANDBOX_DB_TLS_KEY_PATH`   | string  | Optional path to the private key of the client certificate, in PEM format and without a passphrase | not set |
| `CHF_SANDBOX_LIFETIME_MINUTES`  | number  | A sandbox is removed when it has not been used for this many minutes        | `120`   |
| `CHF_SANDBOX_REQUEST_TIMEOUT_SECONDS` | number | How long ch-flow waits for ClickHouse without a response, in whole seconds ([see Timeout](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#timeout)) | `30` |
| `CHF_SANDBOX_ALLOW_REAL_DATA`   | boolean | Let users copy rows of real tables into a sandbox ([see Access](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#access)) | `true` |
| `CHF_SANDBOX_MAX_ROWS`          | number  | The most rows that the sandbox shows, generates, pastes, saves or copies at once ([see Row limit](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#row-limit)) | `1000`  |
| `CHF_SANDBOX_REPLACE_LOG_TABLES` | boolean | Create copies of `Log`, `TinyLog` and `StripeLog` tables as `MergeTree`, so that single rows can be deleted ([see Memory and Log tables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#memory-and-log-tables)) | `false` |
| `CHF_SANDBOX_REPLACE_MEMORY_TABLES` | boolean | The same for `Memory` tables | `false` |
| `CHF_SANDBOX_CLICKHOUSE_SETTINGS` | JSON object | [ClickHouse settings](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#clickhouse-settings) to send with every statement on the sandbox connection, such as `{"allow_suspicious_low_cardinality_types": 1}` | `{}` |

---

## Upgrading from 0.x

Version 1.0 renames the variables of display settings, which now apply to all databases and not only to the one from `CHF_DB_*`. The old names are ignored without an error:

| Before 1.0 | Since 1.0 |
|------------|-----------|
| `CHF_DB_JOIN_EDGE_STYLE` | `CHF_STYLING_JOIN_EDGE_STYLE` |
| `CHF_DB_DISTRIBUTED_EDGE_STYLE` | `CHF_STYLING_DISTRIBUTED_EDGE_STYLE` |
| `CHF_DB_ENGINE_ARGUMENTS_STYLE` | `CHF_STYLING_ENGINE_ARGUMENTS_STYLE` |
| `CHF_MAT_VIEWS_RENDER_MODE` | `CHF_STYLING_MATERIALIZED_VIEW_STYLE` |
| `CHF_EXPORT_FORMAT` | Removed, it had no effect |

---

For those who want to dive deeper, you can find the [current environment variable schema in `env.ts`](https://github.com/MikeAmputer/clickhouse-flow/blob/master/app/config/env.ts).
