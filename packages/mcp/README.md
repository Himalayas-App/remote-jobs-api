# @himalayas/mcp

A local stdio bridge to the hosted [Himalayas MCP server](https://himalayas.app/mcp), for AI apps that can only start local MCP servers. Your app starts it as a local process, and it forwards every call to `https://mcp.himalayas.app/mcp`: search remote jobs, salaries and companies, track applications, and post jobs. Nothing runs offline.

**If your app supports remote MCP servers, use the URL directly instead:** `https://mcp.himalayas.app/mcp`. Setup for Claude, ChatGPT, Cursor, VS Code and others is in the [MCP docs](https://himalayas.app/docs/remote-jobs-mcp), or run `npx @himalayas/cli mcp`.

## Use

```json
{
  "mcpServers": {
    "himalayas": {
      "command": "npx",
      "args": ["-y", "@himalayas/mcp"]
    }
  }
}
```

The hosted server defines the available tools and search options. See the [job search reference](https://himalayas.app/docs/remote-jobs-mcp#how-do-i-search-for-remote-jobs) for filters and parameter names.

Public tools work straight away. The first time you use a tool that needs a Himalayas account, a browser window opens to sign in. Needs Node.js 20.18.1 or later.

Under the hood this runs [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) against the Himalayas server. Set `HIMALAYAS_MCP_URL` to point it elsewhere.

MIT licensed.
