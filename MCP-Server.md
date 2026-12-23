ch-flow can serve an [MCP](https://modelcontextprotocol.io) endpoint, which lets AI agents read the schema, data lineage and table stats of your databases. For example, you can ask an agent where the data in a table comes from, what would break if you renamed a column, or how prod differs from dev.

The endpoint is read-only and never returns table rows.

## Enabling the endpoint

It is off by default. Enable it with an environment variable:

```bash
docker run -p 3000:3000 \
  -e CHF_DB_URL=http://clickhouse:8123 \
  -e CHF_DB_USERNAME=developer \
  -e CHF_DB_PASSWORD=developer \
  -e CHF_DB_NAME=my_db \
  -e CHF_MCP_ENABLED=true \
  -e CHF_MCP_TOKEN=change-me \
  mikeamputer/ch-flow:latest
```

Or in the [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#mcpconfig):

```json
"mcpConfig": {
  "enabled": true,
  "token": "change-me"
}
```

It is served at `/mcp` over Streamable HTTP, on the same port as the app.

## Access

 - The token is optional. When it is set, clients must send it as `Authorization: Bearer <token>`. Without it, anyone who can reach ch-flow can read the definitions of all tables in the target databases. If it is set but empty, for example by an unset variable in a compose file, the endpoint refuses all requests with `503`.
 - Requests with an `Origin` header are rejected, so the endpoint cannot be called from a web page.
 - If ch-flow runs behind a login, see [MCP behind a login](https://github.com/MikeAmputer/clickhouse-flow/wiki/Authentication#mcp-behind-a-login).

## Tools

 - `list_databases`: the configured connections and the databases each one covers.
 - `list_tables`: tables, views and dictionaries with their engines, optionally filtered by engine. Can include sizes and refresh state, sort by rows or size, or keep only objects that refer to something that no longer exists. The internal storage tables of materialized views are left out.
 - `search`: find tables, views and dictionaries by name, by column name, by a field of a `Nested` column or by a value of an `Enum` column. Part of a name is enough. A column can also be written with its table, such as `orders.status`, and the table with exactly that name comes first.
 - `find_usages`: find the definitions that mention a column or table name or an `Enum` value, with the matching lines. For example, everything to check before renaming a column. Unlike `search`, it also looks inside the queries of views, and matches whole words only. A line that belongs to a column definition lists that column in `columns`.
 - `get_table`: definition, columns and direct dependencies of a table.
 - `get_lineage`: upstream and downstream tables, transitively. Includes `Distributed` and `Buffer` tables and `DEPENDS ON` between refreshable materialized views. A view that is only waited for through `DEPENDS ON` is listed upstream, but its sources are not. Large results are paged. Each side has `cyclic`, which is `true` when a table in the result is on a cycle, such as a `Distributed` table and a view that reads it, or a dictionary and the view that fills its source table. `cycles` then lists each group of tables that feed each other. The start table of such a cycle is not repeated in `tables`, but the edges that lead back to it are listed.
 - `get_table_stats`: rows, size, parts and last modification of a table. For a materialized view, also the size of the table that holds its data (the table behind it, if the view writes through a `Distributed` or a `Buffer` table), and for a refreshable one its refresh state. For a failed refresh it returns the error code and name, but not the message, which can contain values from your tables. The numbers come from the server the connection points at, so on a cluster they don't include other shards.
 - `compare`: what differs between the schemas of two connections, and, for a single object, its column changes and both definitions. It finds the same differences as [Database Comparison](https://github.com/MikeAmputer/clickhouse-flow/wiki/Database-Comparison).

If a definition refers to a table that doesn't exist, or to one in a database outside the target databases, `get_table` and `get_lineage` list it under `unresolvedReferences`.

Display settings don't affect the results. For example, joins and `Distributed` links are included regardless of `joinEdgeStyle` and `distributedEdgeStyle`.

Lineage is inferred from the `CREATE` statements of objects in the target databases, and is per table rather than per column. It can miss dependencies, and doesn't see application queries or dashboards, so an empty result is not proof that a table is unused.

### Nested and Enum columns

 - A field of a `Nested` column is named by its path, such as `orders.items.sku`, whether ClickHouse stores the column whole or flattened. Definitions usually mention a field without its full path, so `find_usages` looks for the last part and says so in `searchedFor`.
 - When `search` finds a column by its `Enum` values, the matching ones are listed in `matchedValues`. Tables found only that way come last.
 - A column and a value can be searched together: `status paid` finds the value `paid` of a `status` column. The column can have its table in front here too: `orders.status paid`.
 - To find the usages of one exact `Enum` value, put it in quotes: `'shipped'` leaves out `'shipped late'`.
 - `compare` returns the old and the new type of a changed column in full. It doesn't mark single fields or values like the canvas does, so the agent works out from the two types what was added, removed or renamed.

## What you can ask

You don't need to name the tools, the agent picks them. Some examples, with what it typically calls:

**Finding your way around**

| Ask | Tools |
|---|---|
| What's in the `analytics` database? | `list_tables` |
| Which tables have a `user_id` column? | `search` |
| Where do we store `sku`, including inside `Nested` columns? | `search` |
| Which columns can have the status `shipped`? | `search` |
| What values can `orders.status` have? | `search` or `get_table` |
| Which columns are enums? | `find_usages` for `Enum8` and `Enum16` |
| Which materialized views write to `daily_revenue`? | `get_table` |
| Explain how the orders pipeline works, from raw events to the reports. | `get_lineage`, then `get_table` for the views |

**Before changing something**

| Ask | Tools |
|---|---|
| What would break if I renamed `events.user_agent`? | `find_usages` |
| We want to rename the status `shipped`. Which views use it in their query? | `find_usages` |
| What would break if I renamed the `sku` field in the `items` column of `orders`? | `find_usages`, then `get_lineage` to leave out unrelated tables with a `sku` |
| Is it safe to drop `events_local`? | `get_lineage`, `find_usages` |
| I want to change the type of `orders.amount`. Which tables and views do I need to touch? | `find_usages`, `get_lineage`, `get_table` |

**Debugging**

| Ask | Tools |
|---|---|
| Where does the data in `daily_revenue` come from? | `get_lineage` |
| `daily_revenue` looks stale. Why? | `get_lineage`, `get_table_stats` |
| Are any refreshable materialized views failing? | `list_tables` with stats |
| Is anything still pointing at tables we dropped? | `list_tables` with broken references |
| Someone dropped `events_v1`. What referenced it? | `find_usages` |
| Does the data of `orders` end up back in `orders`? | `get_lineage` |

**Size and cleanup**

| Ask | Tools |
|---|---|
| What are our 10 biggest tables? | `list_tables` sorted by size |
| How much data does `daily_revenue_mv` hold? | `get_table_stats` |
| Which tables look unused? | `list_tables`, `get_lineage`, `get_table_stats`. Treat the answer as candidates: ch-flow doesn't see application queries or dashboards. |

**Migrations and releases**

These need both environments configured as connections, for example `prod` and `dev`.

| Ask | Tools |
|---|---|
| How does prod differ from dev? | `compare` |
| Write the migration that brings prod in line with dev. | `compare`, then `compare` for each changed object |
| Did everything from this release make it to prod? | `compare` |
| Which `Enum` values were added, removed or renamed in dev? | `compare`, then `compare` for each object with changed columns |
| Can `orders.status` already be `refunded` in prod? | `search` |
| Which tables differ only in hosts or credentials? | `compare` |

**While writing code**

An agent working in your repository can combine ch-flow with your code, for example:

 - Write a materialized view that counts signups per day from our events table.
 - Check that the column types in `models/order.ts` match the `orders` table.
 - Check that the `OrderStatus` enum in our code has the same values as `orders.status`.
 - This PR drops `events.legacy_flag`. Does anything in the database still use it?

## Connecting a client

Any MCP client that supports Streamable HTTP can connect. It needs:

 - URL: `http://localhost:3000/mcp`, with the host and port of your ch-flow instance
 - Header, only if a token is set: `Authorization: Bearer <token>`

Examples for some popular clients are below. They read the token from a `CHF_MCP_TOKEN` environment variable on the client machine, so it doesn't end up in a committed file. If no token is set, leave out the header.

**Claude Code**: `.mcp.json` in the project root

```json
{
  "mcpServers": {
    "ch-flow": {
      "type": "http",
      "url": "http://localhost:3000/mcp",
      "headers": { "Authorization": "Bearer ${CHF_MCP_TOKEN}" }
    }
  }
}
```

Or, if you have the Claude Code CLI installed, add it with a single command, replacing `<token>` with your token:

```bash
claude mcp add --transport http ch-flow http://localhost:3000/mcp --header "Authorization: Bearer <token>"
```

The token is only required if one is set in the ch-flow config (`mcpConfig.token` or `CHF_MCP_TOKEN`). Otherwise, leave out `--header`:

```bash
claude mcp add --transport http ch-flow http://localhost:3000/mcp
```

**Codex**: `~/.codex/config.toml`

```toml
[mcp_servers.ch-flow]
url = "http://localhost:3000/mcp"
bearer_token_env_var = "CHF_MCP_TOKEN"
```

Without a token, leave out `bearer_token_env_var`.

**Cursor**: `.cursor/mcp.json` in the project root, or `~/.cursor/mcp.json` for all projects

```json
{
  "mcpServers": {
    "ch-flow": {
      "url": "http://localhost:3000/mcp",
      "headers": { "Authorization": "Bearer ${env:CHF_MCP_TOKEN}" }
    }
  }
}
```

**VS Code (GitHub Copilot)**: `.mcp.json` in the workspace root, or `~/.copilot/mcp-config.json` for all workspaces

```json
{
  "mcpServers": {
    "ch-flow": {
      "type": "http",
      "url": "http://localhost:3000/mcp",
      "tools": ["*"],
      "headers": { "Authorization": "Bearer ${CHF_MCP_TOKEN}" }
    }
  }
}
```

The client connects to ch-flow itself, so ch-flow must be reachable from where the client runs. Cloud-hosted agents can't reach a `localhost` address on your machine.
