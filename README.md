# Aurenix MCP

Read-only MCP server for an [Aurenix](https://aurenixlab.com) workspace. The server runs at `https://aurenixlab.com/api/mcp`. This repository is the public listing. It does not contain the server.

A connection reads checks the workspace already has. It does not make an assistant mention the brand.

Base, Ecommerce, Growth, Agency, and Enterprise include it, including on a free trial. Lite and the free workspace do not.

## Connect in Cursor

Add this remote server and press Connect. Aurenix opens in the browser. Sign in with the workspace account.

```json
{
  "mcpServers": {
    "aurenix": {
      "type": "http",
      "url": "https://aurenixlab.com/api/mcp"
    }
  }
}
```

The same block is in [`.mcp.json`](.mcp.json).

## Claude directory

The plugin is the repository root. Its name in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) is `aurenix`. Leave the plugin path empty so the directory reads that file.

## ChatGPT and Codex

The plugin package is [openai/plugin.json](openai/plugin.json). It connects to the same server and signs the user in with dynamic client registration. The workflow source is [openai/read-workspace.md](openai/read-workspace.md).

`dist/` holds a ZIP of that package for the ChatGPT plugin form. It is not part of the git history. The ZIP places the workflow where ChatGPT reads a skill.

`dist/` holds a ZIP of that package for the ChatGPT plugin form. It is not part of the git history.

## Connect with an API key

Create a read-only key in the workspace under Settings → API. It is shown once and starts with `axk_`.

```json
{
  "mcpServers": {
    "aurenix": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://aurenixlab.com/api/mcp",
        "--header",
        "Authorization: Bearer axk_YOUR_KEY"
      ]
    }
  }
}
```

Do not commit the key.

## Tools

Read tools, available to every connected workspace:

- `list_brands`
- `get_visibility`
- `get_gap_analysis`
- `get_sources`
- `get_fact_checks`
- `get_methodology`
- `list_check_definitions`
- `get_brand_profile`
- `get_facts`
- `get_audit_summary`
- `list_audit_issues`
- `get_issue`
- `get_fix`
- `get_work_plan`

A WordPress site key also receives site-fix tools for one brand. A read-only key, including Cursor, stays read-only. Reporting a fix does not mark the issue resolved. Aurenix checks the live page first.

Names, phone, address, hours, and prices come from the brand's Facts.

## Links

- Server: https://aurenixlab.com/api/mcp
- Server card: https://aurenixlab.com/.well-known/mcp/server-card.json
- Guide: https://aurenixlab.com/developers
- Auth: https://aurenixlab.com/auth.md
