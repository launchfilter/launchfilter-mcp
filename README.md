# LaunchFilter MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-launchfilter-launchfilter-mcp-ed0b8d93/badge.svg)](https://www.tensorblock.co/mcp/servers/github-launchfilter-launchfilter-mcp-ed0b8d93)

> **Free Dataset:** Download the [Top 50 Clean No-Badge Directories CSV](./top-50-clean-no-badge-directories.csv) (sorted by DR, no login). Need all 327 clean channels in Claude/Cursor? Get the [$79 one-time MCP key](https://launchfilter.com/pricing), or book the [$199 Done-For-You 72h Sprint](https://launchfilter.com/pricing) (60–100 submissions).

Stateless Model Context Protocol (MCP) server for querying 766 audited startup directories and 56 non-directory product ecosystems.

Use it inside Claude Desktop, Claude Code, Cursor, or any MCP-compatible client to filter out dead directories, template clone farms, and mandatory badge traps before you launch.

- Interactive 2026 Audit Report: https://launchfilter.com/reports/directory-audit-2026
- Free Directory Trap Checker: https://launchfilter.com/tools/directory-checker
- Remote MCP Endpoint: `https://mcp.launchfilter.com/mcp`

## Why this exists

Most "top 100 startup directory" spreadsheets are outdated. In our 2026 audit of 766 unique launch channels:

- **185 sites (24.2%)** belong to 31 shared-template clone networks.
- **159 of 672 tracked sites (23.7%)** lost at least 55% of their organic search traffic between May and October 2026.
- **285 sites (37.2%)** enforce a mandatory footer badge or reciprocal backlink (212 require a badge, 249 require a backlink).
- **295 channels (38.5%)** pass as a verified clean, no-badge pool (89 with DR 40+, 131 dofollow).

Alongside traditional directories, v2.0 covers **56 non-directory ecosystems** (including 24+ newly audited free, no-badge marketplaces):

1. **Developer & Cloud Marketplaces:** GitHub Marketplace, Stripe App Marketplace, Vercel Marketplace, Supabase Partners, Slack App Directory, Notion Integrations, Figma Community, Raycast Store, VS Code Marketplace, Linear Integrations, Canva Apps.
2. **Automation & Browser Stores:** Zapier, n8n, Obsidian Community Plugins, WordPress Plugins, Discord App Directory, Microsoft Edge Add-ons, Firefox Add-ons, Chrome Web Store.
3. **AI & MCP Ecosystems:** ChatGPT GPT Store / Apps, Claude Connectors, Official MCP Registry, Awesome MCP Servers, Glama, MCP.so, Cursor Directory, Rakazo, MCPMarket, OpenTools.

## Available tools (4 stateless tools)

| Tool | What it does |
|---|---|
| `list_sites` | Filter the 766 audited channels by DR, link rel (`dofollow`/`nofollow`), pricing (`free`/`freemium`/`paid`), badge/backlink policy, clone cluster exclusion, and category. |
| `get_channel_playbook` | Return exact submission URL, HTTP status, pricing notes, approval time, and badge/backlink rules for a specific host. |
| `create_submission_plan` | Generate a prioritized, deduplicated launch plan tailored to a product type and budget, excluding the 185 clone-network sites and 285 badge/backlink traps. |
| `whoami` | Check server health, endpoint version, and dataset metadata. |

## Quick setup

### Claude Desktop / Cursor / Windsurf

Add this to your MCP config file:

```json
{
  "mcpServers": {
    "launchfilter": {
      "url": "https://mcp.launchfilter.com/mcp"
    }
  }
}
```

### Example prompts

- "Use launchfilter to list 15 free, no-badge, dofollow channels with DR >= 40 that are not part of a clone network."
- "Use launchfilter to get the submission playbook for github.com, vercel.com, and glama.ai."
- "Use launchfilter to create a zero-budget launch plan for an open-source developer CLI."

## Free web tools (no login required)

- **Directory Audit Report (2026):** https://launchfilter.com/reports/directory-audit-2026
- **Directory Trap Checker:** https://launchfilter.com/tools/directory-checker (one-click examples: `startupbuffer.com`, `trustiner.com`, `stackshare.io`)

## Corrections and data updates

If you maintain a directory or marketplace listed in LaunchFilter and want to report an outdated field (for example, removed badge requirement or updated submission URL), open an issue in this repository with the domain and evidence URL.

## License

MIT
