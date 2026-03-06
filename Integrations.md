Connect your AI assistant to the HiPEAC research network.

**Server URL:** `https://mcp.hipeac.net`

The server uses the **Streamable HTTP transport only** (no legacy SSE). Any MCP-compliant client can connect to the URL above.

## Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (create it if it does not exist) and add:

```json
{
  "mcpServers": {
    "HiPEAC": {
      "url": "https://mcp.hipeac.net"
    }
  }
}
```

Restart Claude Desktop and the HiPEAC tools will appear automatically.

## Visual Studio Code

Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`), run **MCP: Open User Configuration**, and add:

```json
{
  "servers": {
    "HiPEAC": {
      "type": "http",
      "url": "https://mcp.hipeac.net"
    }
  }
}
```

Alternatively, add the same block to a `.vscode/mcp.json` file in your workspace to share the configuration with your team.

## Other MCP clients

Point your client to `https://mcp.hipeac.net`. Configuration syntax varies by client but the URL is always the same. Refer to your client's documentation for how to add a Streamable HTTP MCP server.
