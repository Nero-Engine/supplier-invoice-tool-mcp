# Installing Supplier Invoice Tool (Nero Labs, test mode) (remote MCP server, no install needed)

Supplier Invoice Tool (Nero Labs, test mode) is a hosted remote MCP server. There is nothing to download, build or run, and no API key.

Add this to the MCP settings file (in Cline: MCP Servers, Configure, then cline_mcp_settings.json):

```json
{
  "mcpServers": {
    "supplier-invoice-tool": {
      "type": "streamableHttp",
      "url": "https://supplier-invoice-tool.nerolabs.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. The server's tools appear straight away. To check it works, ask the assistant to list the server's tools.

Docs: https://supplier-invoice-tool.nerolabs.workers.dev/docs
