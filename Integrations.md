The HiPEAC MCP server is available at `https://mcp.hipeac.net` using the Streamable HTTP transport **only** (no legacy SSE support). Any MCP-compliant client can connect to this URL.

## Claude Desktop

Add this to your Claude Desktop configuration (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "HiPEAC": {
      "url": "https://mcp.hipeac.net"
    }
  }
}
```

## Visual Studio Code

Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and select **MCP: Open User Configuration**, then add:

```json
{
  "servers": {
    "HiPEAC": {
      "type": "http",
      "url": "https://mcp.hipeac.net/"
    }
  }
}
```

## ChatGPT / Other MCP Clients

Point your client to `https://mcp.hipeac.net` — configuration varies by client but the URL is always the same.
