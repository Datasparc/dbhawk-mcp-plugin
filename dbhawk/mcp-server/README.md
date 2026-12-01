# @dbhawk/mcp

MCP server for [DBHawk](https://www.datasparc.com). It gives an AI assistant (Claude, VS Code, Cursor, or any MCP client) access to the databases you already use in DBHawk: list your datasources, browse schemas, tables and columns, run queries, and use DBHawk AI text-to-SQL.

All of DBHawk's access control and column masking apply. What the assistant may do is set by your DBHawk administrator through the **MCP tier** of your user groups: the default tier is read-only, higher tiers can allow data or schema changes. A change always goes through the separate `execute_statement` tool, which MCP clients confirm with you before running it, and DBHawk can additionally hold it until you approve it.

## Requirements

- Node.js 18 or later
- A DBHawk server with the MCP API enabled
- An MCP API token: DBHawk → User Profile → API Token (your user needs `ACCESS_TO_DATA`)

## Configuration

| Variable | Required | Description |
|---|---|---|
| `DBHAWK_BASE_URL` | yes | Your DBHawk URL, e.g. `https://dbhawk.example.com` (no trailing `/api`) |
| `DBHAWK_TOKEN` | no | Your personal MCP token (`dbh_…`). Leave it out to sign in to DBHawk through the browser on first use (DBHawk 7.0.1+) |
| `DBHAWK_DEFAULT_DATASOURCE` | no | Datasource to use when a request doesn't name one |
| `DBHAWK_RETRY_DELAYS_MS` | no | Waits before retrying a call that got no HTTP response, comma separated (default `1000,3000,8000`; empty = no retries) |

A call that gets no HTTP response at all (connection reset or refused, DBHawk restarting) is retried after those
waits when it cannot change anything: reads, `run_query`, `explain_plan`, the AI tools, `format_sql`.
`execute_statement` and `kill_session` are retried only when the connection was never made; otherwise the error says
the statement may have run, so it is checked instead of sent twice. The error names the network cause (for example
`fetch failed (ECONNRESET: read ECONNRESET)`).

Every request also tells DBHawk which agent is calling, for its API log: `X-MCP-Client` (the MCP client's
`name/version` from the MCP handshake, e.g. `claude-code/2.1.4`) and `X-MCP-Session` (a random id per server
process). The token stays what identifies you; the client name is only a label.

## Setup

### Claude Code

```bash
claude mcp add dbhawk \
  -e DBHAWK_BASE_URL=https://dbhawk.example.com \
  -e DBHAWK_TOKEN=dbh_your_token \
  -- npx -y @dbhawk/mcp
```

### Claude Desktop and other MCP clients

Add this to your client's MCP configuration (for Claude Desktop, `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "dbhawk": {
      "command": "npx",
      "args": ["-y", "@dbhawk/mcp"],
      "env": {
        "DBHAWK_BASE_URL": "https://dbhawk.example.com",
        "DBHAWK_TOKEN": "dbh_your_token"
      }
    }
  }
}
```

Claude Desktop users can also install the one-click extension from the [releases page](https://github.com/Datasparc/dbhawk-mcp-plugin/releases).

## Tools

| Tool | What it does |
|---|---|
| `list_datasources` | Datasources assigned to you |
| `get_datasource` | Capabilities of one datasource |
| `list_catalogs` | Catalogs/databases (MSSQL, Snowflake) |
| `list_schemas` | Schemas of a datasource |
| `list_objects` | Tables, views and other objects in a schema |
| `list_columns` | Columns of a table or view |
| `get_permissions` | Your MCP tier: allowed operations, row cap, what needs confirmation |
| `run_query` | Run a read-only query (row-capped); changes are always refused here |
| `explain_plan` | Execution plan of a statement (Oracle, SQL Server, PostgreSQL, MySQL ...), without running it |
| `list_sessions` | Active database sessions, if your MCP tier allows it |
| `kill_session` | End one database session, if your MCP tier allows it (asks you first) |
| `execute_statement` | Run a data or schema change, if your MCP tier allows it |
| `text_to_sql` | DBHawk AI: turn a question into SQL |
| `optimize_sql` | DBHawk AI: suggestions to speed up a query |
| `format_sql` | Pretty-print a SQL statement |
| `list_jobs` / `get_job` | Your scheduled jobs, and one job in full |
| `list_job_executions` | Latest runs of a job and the end of their logs - why did it fail? |
| `explain_cron` | Check and describe a cron expression |
| `create_job` / `update_job` | Schedule an export of ONE statement into your File Manager, or change one (asks you first) |
| `pause_job` / `resume_job` / `delete_job` | Stop, restart or remove one of your jobs (resume and delete ask you first) |
| `run_job` / `interrupt_job` | Run a job now, or stop a running one (asks you first) |
| `mongo_find` / `mongo_aggregate` / `mongo_count` | MongoDB: read documents with a native filter or aggregation pipeline |
| `mongo_collection_schema` | MongoDB: the fields of a collection and their types, from a sample |
| `mongo_collection_indexes` / `mongo_stats` | MongoDB: indexes (Atlas Search included) and storage statistics |
| `mongo_explain` | MongoDB: how a find or pipeline runs - which index, or a whole-collection scan |

## More

Full documentation and troubleshooting: [github.com/Datasparc/dbhawk-mcp-plugin](https://github.com/Datasparc/dbhawk-mcp-plugin)
