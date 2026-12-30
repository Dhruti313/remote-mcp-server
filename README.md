# Expense Tracker Remote Host MCP Server

This FastMCP server exposes expense tracking tools over HTTP.

## Run

From the project directory:

```powershell
uv sync
uv run expense-tracker-remote-host-mcp-server
```

Or activate the existing virtual environment:

```powershell
.venv\Scripts\Activate.ps1
expense-tracker-remote-host-mcp-server
```

The server listens on `http://127.0.0.1:8000/mcp`.