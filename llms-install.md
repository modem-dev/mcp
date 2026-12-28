# Installing the Modem MCP server (for AI agents)

Modem is a **hosted remote MCP server**. There is nothing to clone, build, or run locally.

## Configuration

Add a remote MCP server with these values:

- **URL**: `https://mcp.modem.dev/mcp`
- **Transport**: Streamable HTTP
- **Authentication**: OAuth (the server supports Dynamic Client Registration; no API key or pre-shared client credentials are needed)

Example (Cline / generic `mcpServers` shape):

```json
{
    "mcpServers": {
        "modem": {
            "url": "https://mcp.modem.dev/mcp",
            "type": "streamableHttp"
        }
    }
}
```

## After configuration

1. The client opens a browser window for OAuth on first connection.
2. The user signs in with their Modem account, selects an organization, and approves the requested permissions (`data:read` for read-only tools, `agent:invoke` for agent runs, workspace writes, and automation changes).
3. Tools appear according to the approved scopes. Questions about the organization's data go through the Modem Agent (`modem_agent_invoke`); if it is missing from the tool list, the token lacks `agent:invoke` — re-authorize and approve both permissions for the full tool set. The current tool list is at https://modem.ai/docs/api/mcp-tools.

## Requirements

- A Modem account (https://modem.dev) with access to the organization to connect. A user with no account yet can have a coding agent set Modem up first from a terminal: https://modem.ai/docs/agent-setup.md
- An MCP client that supports remote Streamable HTTP servers with OAuth

Full documentation: https://modem.ai/docs/api/modem-mcp-server
