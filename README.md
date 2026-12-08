# SSMS MCP Server

**Give AI coding agents safe, governed access to Microsoft SQL Server.**

SSMS MCP is a [Model Context Protocol](https://modelcontextprotocol.io) server written in Python. It lets agentic AI IDEs and other MCP clients inspect schemas, read data, run stored procedures and make controlled data changes in SQL Server, all through validated, parameterized tools instead of free-form SQL.

> Example prompts: *"List the stored procedures in the data management DB"*, *"Show the schema for App.Questionnaire"*, *"Run App.GetQuestionnaire with id 42"*

---

## Why

Agents are good at writing SQL, but giving them a raw database connection is risky. This server sits between the agent and SQL Server and enforces guardrails on every call:

| Guardrail | How it works |
| --- | --- |
| **DDL and admin commands blocked** | `DROP`, `TRUNCATE`, `ALTER`, `CREATE`, `GRANT`, `REVOKE`, `BACKUP`, `RESTORE`, `SHUTDOWN`, `KILL`, `xp_` / `sp_` calls, `OPENROWSET` and `BULK` are rejected before execution |
| **Keyword allow-list** | Queries must start with an allowed statement (`SELECT`, `WITH`, `INSERT`, `UPDATE`, `DELETE`, `EXEC`) |
| **Injection pattern checks** | SQL comments (`--`, `/* */`), `UNION … SELECT`, dynamic `EXEC(...)`, `sp_executesql` and `xp_cmdshell` are refused |
| **Row limits** | `SELECT` queries are automatically capped with `TOP` |
| **Parameterized execution** | Values are passed as pyodbc parameters, never string-interpolated |
| **Safe updates and deletes** | `UPDATE` / `DELETE` require a `WHERE` clause, and deletes also need an explicit `confirm_delete: true` |
| **Validated identifiers** | Table, procedure and `WHERE` inputs are checked for injection patterns |
| **Secrets in env only** | Credentials live in `.env`, never in code or prompts |

## Tools

| Tool | Purpose |
| --- | --- |
| `execute_query` | Run a validated, row-limited query |
| `get_schema` | Database-level schema overview |
| `get_tables` | List tables |
| `get_table_schema` | Columns, types, keys and indexes for a table |
| `get_stored_procedures` | List stored procedures |
| `get_procedure_info` | Parameters and definition of a procedure |
| `execute_procedure` | Run a procedure with input and output parameters |
| `get_triggers` | List triggers |
| `insert_data` | Parameterized insert |
| `update_data` | Parameterized update (WHERE required) |
| `delete_data` | Parameterized delete (WHERE and confirmation required) |

It also exposes **MCP resources** for tables, views, stored procedures and triggers, so agents can browse metadata without running queries.

## Architecture

```
MCP client (agentic AI IDE)
        │  stdio (MCP)
        ▼
SSMS MCP Server ── tools/      validation + guardrails
        │          resources/  metadata browsing
        ▼
database/  (pyodbc, one connection per database)
        ▼
SQL Server  ── Master DB
            └─ Data Management DB
```

```
mcp-server/
├── main.py                 # entry point
├── mcp_config.json         # sample MCP client config
├── setup_cursor.py         # registers the server with an IDE's MCP settings
├── requirements.txt
└── src/
    ├── config/             # settings + env.example
    └── server/
        ├── ssms_mcp_server.py
        ├── database/       # connection layer (master / data management)
        ├── tools/          # query, CRUD, schema, stored procedure tools
        └── resources/      # tables, views, procedures, triggers
```

## Quick start

**Requirements:** Python 3.8+, [Microsoft ODBC Driver 17 for SQL Server](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server), and access to a SQL Server instance.

```bash
git clone https://github.com/UDAY-CHAITANYA-G/SSMS-MCP.git
cd SSMS-MCP/mcp-server
pip install -r requirements.txt
cp src/config/env.example .env      # then edit .env
python main.py
```

Minimal `.env` (leave user and password empty to use Windows Authentication):

```
master_db_server=localhost
master_db_name=MasterDB
data_mgmt_db_server=localhost
data_mgmt_db_name=DataManagementDB
```

### Connect it to your MCP client

Add the server to your client's MCP config (see `mcp-server/mcp_config.json`):

```json
{
  "mcpServers": {
    "ssms-mcp": {
      "command": "python",
      "args": ["main.py"],
      "cwd": "<path-to>/SSMS-MCP/mcp-server",
      "env": { "PYTHONPATH": "." }
    }
  }
}
```

Restart the client and the tools appear automatically.

## Troubleshooting

- **No tools listed:** restart the MCP server from your client, or run `python -u main.py` to see startup errors.
- **Connection errors:** check the ODBC driver version and the server and database names in `.env`.
- **A query is rejected:** the guardrails blocked it. Check the log message for the keyword or pattern.

Full guide: [`mcp-server/docs/SSMS_MCP_COMPLETE_GUIDE.md`](mcp-server/docs/SSMS_MCP_COMPLETE_GUIDE.md)

## Tech stack

Python · MCP SDK · pyodbc · pydantic · python-dotenv · Microsoft SQL Server

## Contributing

Issues and pull requests are welcome. Please describe the use case and include a test for any new tool.

## License

MIT, see [LICENSE](LICENSE).
