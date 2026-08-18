Connect your AI assistant to the HiPEAC research network.

**Server URL:** `https://mcp.hipeac.net`

The server uses the **Streamable HTTP transport only** (no legacy SSE). Any MCP-compliant client can connect to the URL above.

## OpenClaw

OpenClaw is one of the easiest ways to connect the HiPEAC MCP server. Open your OpenClaw configuration and add the server under `mcp.servers` ([reference](https://docs.openclaw.ai/gateway/configuration-reference#mcp)):

```json
{
  ...
  "mcp": {
      "sessionIdleTtlMs": 600000,
      "servers": {
          ...
          "hipeac": {
              "url": "https://mcp.hipeac.net",
              "transport": "streamable-http"
          },
          ...
      }
  },
  ...
}
```

## Mistral Vibe

Mistral Vibe (formerly Le Chat) supports MCP servers for all users, including those on the free tier.

Add HiPEAC as a custom connector in [Vibe](https://chat.mistral.ai/) with `https://mcp.hipeac.net` as the server URL. Mistral has been restructuring connector management since the Vibe rebrand, so follow [Mistral's own connector docs](https://docs.mistral.ai/studio/connectors) for the current setup steps rather than a menu path that may drift.

## Claude.ai

Claude supports MCP servers for all users, but only 1 custom connector on the free tier.

On [Claude.ai](https://claude.ai/customize), navigate to `Customize > Connectors > Add custom connector`. Enter the following details:

- Name: HiPEAC
- Remote MCP server URL: `https://mcp.hipeac.net`

## ChatGPT

You can enable MCP servers on ChatGPT if you have a Pro, Plus, Business, Enterprise, or Education account. Follow the [OpenAI documentation](https://platform.openai.com/docs/guides/developer-mode) for instructions. Use the following parameter when setting up your custom connector:

- The server URL is `https://mcp.hipeac.net`.

HiPEAC's MCP server also works with OpenAI's Responses API when building autonomous agents.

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

Use `https://mcp.hipeac.net` as server URL and `http` as protocol, following your agent/client instructions.
