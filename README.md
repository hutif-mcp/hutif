# Hutif

Hutif turns a data source into a hosted MCP server, without code. Connect a spreadsheet, a Google Sheet, a database or a REST API, and Hutif gives you an MCP URL to add to Claude, ChatGPT, Gemini, Cursor or any other MCP client. Then you ask questions about your data in a normal chat.

- Website: https://hutif.com
- Docs: https://hutif.com/docs/what-is-hutif
- Official MCP Registry: `com.hutif/hutif`

> This repository has no source code. Hutif is a hosted service, and this repo holds its description, the registry entry ([server.json](server.json)) and client configuration examples.

## Supported sources

| Source | What you provide |
|---|---|
| CSV and Excel files | Upload a .csv, .xlsx or .xlsm file (up to 10 MB). The first row of each sheet is the header. |
| Google Sheets | Sign in with Google and pick a spreadsheet. Read live, nothing is copied. |
| Databases | PostgreSQL, SQL Server or MySQL connection details. |
| REST APIs | An OpenAPI 3 or Swagger 2.0 spec (JSON or YAML), or just a base URL. |

## Tools

The tools depend on the source type.

**Databases**
- `list_tables`: tables, columns, primary and foreign keys, approximate row counts
- `get_schema`: the same detail for one table
- `query_rows`: paginated reads, up to 200 rows per page
- `update_rows`, `add_rows`, `delete_rows`: only if write access is turned on
- `execute_sql`: only if raw SQL is turned on separately

**Files and Google Sheets**
- `list_sheets`, `get_schema`, `query_rows`
- `update_rows`, `add_rows`, `delete_rows`: only if write access is turned on

**APIs**
- With an OpenAPI spec: one tool per operation you select
- Without a spec: `call_api(method, path, query, body)`
- GET requests always work. POST, PUT, PATCH and DELETE need write access.

Full list: https://hutif.com/docs/available-tools

## Security

- Every source is read-only until you turn on write access for it. Until then, the tools that change data are hidden from the assistant.
- Database passwords and API keys are encrypted at rest and decrypted only in memory when Hutif opens the connection. They are never sent to the AI and no tool returns them.
- Google Sheets uses Google sign-in, and Hutif can open only the files you pick.
- Updates and deletes need a `where` condition, so a single call can't change a whole table.
- API calls are pinned to the host you configured. Private and internal addresses are blocked.
- Values from the AI are passed to SQL as parameters, and table and column names are checked against the real schema. Queries stop after 60 seconds.
- Request logs keep metadata (tool, time, IP address, success or error), not the data returned.

More: https://hutif.com/docs/how-hutif-protects-your-data

## Connect

1. Create a free account at https://hutif.com and add a source.
2. Copy the MCP URL Hutif shows for it. It looks like `https://hutif.com/mcp/<server_id>`.
3. Add that URL to your client.

The transport is Streamable HTTP. Each source has its own URL, so you can add several sources to the same client.

### Claude

Customize > Connectors > Add custom connector, then paste the URL. Works on claude.ai, Claude Desktop and the mobile apps. Step by step: https://hutif.com/docs/add-mcp-server-to-claude

### ChatGPT

On chatgpt.com, open Plugins > Add custom MCP server and paste the URL. Step by step: https://hutif.com/docs/add-mcp-server-to-chatgpt

### Gemini

On gemini.google.com, open Settings > Connectors > + Custom and paste the URL. Step by step: https://hutif.com/docs/add-mcp-server-to-gemini

### Claude Code

```bash
claude mcp add --transport http hutif https://hutif.com/mcp/<server_id>
```

### Cursor

`~/.cursor/mcp.json` or `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "hutif": {
      "url": "https://hutif.com/mcp/<server_id>"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "hutif": {
      "type": "http",
      "url": "https://hutif.com/mcp/<server_id>"
    }
  }
}
```

More examples, including request headers, are in [examples/](examples/).

## Authentication

By default, anyone with a source's URL can use it. You can secure each source separately:

- **OAuth sign-in**: the client sends you to Hutif to approve access. Works with Claude and ChatGPT with no client setup.
- **Request headers**: up to 4 fixed header and value pairs, such as an API key, that every request must send.

Details: https://hutif.com/docs/authenticating-your-mcp-server

## Plans

Free, Pro, Business and Enterprise plans, with different limits on sources and monthly requests: https://hutif.com/docs/plans-and-pricing

## Support

Questions and feedback: hello@hutif.com
