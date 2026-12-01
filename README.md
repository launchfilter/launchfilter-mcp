# LaunchFilter MCP: Remote MCP Server for Startup Directory Submissions

![Remote MCP: Streamable HTTP](https://img.shields.io/badge/Remote_MCP-Streamable_HTTP-4f46e5) ![Verified Directories: 895](https://img.shields.io/badge/Verified_Directories-895-10b981) [![License: MIT](https://img.shields.io/badge/License-MIT-64748b)](./LICENSE) ![Website: launchfilter.com](https://img.shields.io/badge/Website-launchfilter.com-1e1b4b)

Connect Claude Code, Cursor, Claude Desktop, Windsurf, or Codex CLI to **895 verified SaaS and AI startup directories** over one remote Streamable HTTP endpoint (`https://launchfilter.com/mcp`, protocol `2025-06-18`). Filter by Domain Rating, `dofollow` link attribute, pricing, and badge rules, then run human-confirmed directory submissions from your own browser.

[Quick Start](#how-to-connect-launchfilter-remote-mcp-in-1-minute) · [Tool Reference](#available-mcp-tools-21-tools-across-4-groups) · [Start with LaunchFilter](https://launchfilter.com/start)

---

## What is LaunchFilter MCP?

LaunchFilter MCP (`https://launchfilter.com/mcp`) is a remote Streamable HTTP Model Context Protocol server for startup directory submissions and SEO backlink workflows. It lets AI coding and desktop agents query 895 verified SaaS and AI directories, filter targets by Domain Rating, `dofollow` status, and free-tier availability, queue submissions, and log verifiable outcomes from your own browser session.

Built as a remote MCP server for SEO and indie launches, LaunchFilter replaces stale spreadsheets with a live startup directories database MCP that your agent can read directly:

- **Zero-copy OAuth**: The first unauthenticated call returns `401` and opens browser approval automatically: no API key pasting required.
- **Human-in-the-loop safety**: LaunchFilter never stores passwords or bypasses CAPTCHAs; you confirm every form before clicking Submit.
- **Live verified data**: Every site carries 77 audited fields separating `dofollow`, `nofollow`, `mixed`, `unverified`, and badge requirements.

---

## Plans

- **Free**: create a product at [launchfilter.com/start](https://launchfilter.com/start) and submit to 10 directories without a card.
- **Lifetime**: pay **$79 once** (regular $99) and unlock all 895 audited directories, every future directory addition, and unlimited MCP submissions. No subscription, no renewal.

---

## How to Connect LaunchFilter Remote MCP in 1 Minute

To connect any MCP client to LaunchFilter, point it at the single remote endpoint `https://launchfilter.com/mcp`, which serves JSON-RPC 2.0 over `POST` using Streamable HTTP (`2025-06-18`) with no local server, repository clone, or Node.js runtime required.

### Claude Code (CLI)

Use this command to submit a startup to directories with Claude Code:

```bash
claude mcp add --transport http launchfilter https://launchfilter.com/mcp
```

### Claude Desktop

Open **Settings → Connectors → Add custom connector** and enter `https://launchfilter.com/mcp`. If you configure Claude Desktop via JSON, add:

```json
{
  "mcpServers": {
    "launchfilter": {
      "type": "http",
      "url": "https://launchfilter.com/mcp"
    }
  }
}
```

### Cursor

Add LaunchFilter as a Cursor MCP server for SaaS launch workflows in `.cursor/mcp.json` or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "launchfilter": {
      "url": "https://launchfilter.com/mcp"
    }
  }
}
```

### Codex CLI

Register the Codex CLI directory submission MCP with one command:

```bash
codex mcp add launchfilter --url https://launchfilter.com/mcp
```

Or add the server block directly to `~/.codex/config.toml`:

```toml
[mcp_servers.launchfilter]
url = "https://launchfilter.com/mcp"
```

### Windsurf (Generic Remote HTTP MCP Config)

Add the generic Streamable HTTP configuration to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "launchfilter": {
      "serverUrl": "https://launchfilter.com/mcp"
    }
  }
}
```

Pure terminal agents such as Claude Code and Codex CLI need local browser control to fill web forms. Pair them with `cua-driver` in your desktop session, or read the [full 12-client MCP setup guide](https://launchfilter.com/docs/connect-your-agent) for client-specific instructions and troubleshooting.

---

## Available MCP Tools (21 Tools Across 4 Groups)

LaunchFilter MCP (`launchfilter-mcp` `0.1.0`) exposes 21 tools across four groups covering product profiles, catalog filtering and queueing, claim-leased submission reporting, and scheduled submission plans. Together they give an automated directory submission AI agent a complete, auditable submit-and-verify loop.

| Tool Group | Count | Tools | Purpose |
|---|---:|---|---|
| **Account & Products** | 5 | `whoami`, `list_products`, `get_product`, `create_product`, `update_product` | Check signed-in account, active plan, open claims, and structured product profiles used to prefill directory forms. |
| **Catalog & Queue** | 4 | `list_sites`, `queue_site`, `list_due`, `get_channel_playbook` | Search the 895-site catalog by DR, link type, fee, and badge rules; queue targets and read site-specific playbooks. |
| **Lease & Submission Reporting** | 8 | `claim`, `release_claim`, `renew_claim`, `resume_claim`, `report_result`, `report_channel_intel`, `report_submission`, `sync_status` | Lock one directory at a time, handle pauses or retries, record `submitted`/`listed`/`blocked`/`rejected` outcomes, and verify live listings later. |
| **Scheduled Submission Plans** | 4 | `create_submission_plan`, `set_submission_plan_schedule`, `run_submission_plan`, `confirm_submission_plan_candidates` | Build recurring launch batches, set cadence, confirm candidate sites, and execute paced directory runs. |

### Typical 4-Step Agent Workflow

1. Call `whoami` to verify authentication, plan status, and any open claims or waiting items.
2. Call `list_sites` to filter matching targets, then `queue_site` to add selected directories to your product queue.
3. Call `claim` to lock one queued site, fill the submission form in your local browser, and confirm before clicking Submit.
4. Call `report_result` right after submission, then run `sync_status` later to verify whether `submitted` entries have turned `listed`.

---

## Verified Startup Directory Dataset Snapshot (895 Sites)

Every metric below comes directly from LaunchFilter's audited 895-site master catalog and public `/api/lf-stats` endpoint rather than scraped third-party lists. Whether you need a free dofollow startup directories MCP filter or a no badge startup directories list, every field is explicitly labeled so agents never confuse unverified entries with confirmed links.

| Metric | Verified Value | Audit Scope & Notes |
|---|---:|---|
| **Total verified sites** | **895** | `849` directories, `21` launch platforms, `9` marketplaces, `7` community forums, `5` integration marketplaces, `4` data platforms; `77` fields per site. |
| **Sites with a public submission form** | **852** | `43` audited sites expose a form that could not be reached during the audit and are never counted as verified submittable. |
| **Free submission paths (Free + Freemium)** | **651** | `151` completely free + `500` freemium with a free tier (`211` paid-only, `33` unknown). See [free startup directories](https://launchfilter.com/lists/free-startup-directories). |
| **Verified `dofollow` sites** | **543 (71.4%)** | `71.4%` of the `761` sites with a resolved dofollow/nofollow verdict; separately tracks `218` `nofollow`, `48` `mixed`, and `86` `unverified` (never counted as `dofollow`). |
| **No badge required** | **535** | Explicitly audited `badge_required = no` (`212` sites explicitly require a badge, `300` carry a conditional backlink ask). |
| **Measured Domain Rating (DR)** | **883** | `98.7%` DR coverage across the verified catalog. |
| **Public web forms / Median review time** | **852 / 5 days** | `852` sites expose a public form; median review is `5` days (`28` days P75). |

You can inspect every filter and site attribute interactively before connecting an agent: [browse the 895 verified directories](https://launchfilter.com/directories) directly in your browser.

---

## Frequently Asked Questions

### Does LaunchFilter MCP require pasting an API key?

LaunchFilter MCP does not require pasting an API key: it uses a Streamable HTTP MCP server OAuth flow by default. The first unauthenticated request receives `401` with `WWW-Authenticate: Bearer` discovery metadata and opens browser approval, keeping tokens out of shell history and config files. For non-OAuth scripts, you can issue up to 3 revocable Bearer keys per account.

### Can the AI agent submit automatically without my approval or bypass CAPTCHAs?

The AI agent cannot submit automatically without your approval or bypass CAPTCHAs: LaunchFilter MCP is built as a human-in-the-loop AI directory submission tool. It never stores passwords or submits behind your back. Your agent handles catalog filtering, queue leasing, form prefill, and status logging, while login walls, payment gates, CAPTCHAs, and the final Submit click stay under your direct confirmation.

### How is LaunchFilter MCP different from manual submission agencies?

LaunchFilter MCP gives you full data transparency and local browser execution instead of opaque agency spreadsheets. Manual agencies often bundle dead or `nofollow` sites without proof, whereas this MCP server for backlinks exposes 895 sites' audited DR, `rel`, fee, and badge fields and logs every outcome in a verifiable submission ledger. Compare [Product Hunt alternatives](https://launchfilter.com/compare/product-hunt-alternatives) alongside directory runs.

### Why do I get HTTP 405 on GET /mcp?

Receiving `HTTP 405` on `GET /mcp` is expected behavior for LaunchFilter's remote endpoint. The URL `https://launchfilter.com/mcp` implements Streamable HTTP and only accepts `POST` JSON-RPC 2.0 requests (`initialize`, `tools/list`, `tools/call`, `notifications/initialized`, `ping`). It does not expose a standalone `GET` Server-Sent Events stream, and `OPTIONS`, `PUT`, `DELETE`, and `HEAD` also return `405`.

### Can I browse the verified directory list before connecting MCP?

You can browse all 895 verified directories anonymously before connecting an MCP client. Open `launchfilter.com/directories` to filter live listings by Domain Rating, `dofollow` status, pricing, and badge rules, review curated free and `dofollow` lists, or start a quick product profile at `launchfilter.com/start` before wiring Claude, Cursor, Windsurf, or Codex to the remote endpoint.

---

## Resources & Documentation

All LaunchFilter MCP documentation, live directory filters, and onboarding flows are publicly accessible with no local install required.

- [Start with LaunchFilter](https://launchfilter.com/start): Create a product profile and start submitting SaaS to directories via MCP.
- [Connect Your Agent documentation](https://launchfilter.com/docs/connect-your-agent): Exact setup configs for 12 MCP clients, Cua Driver browser control, and error troubleshooting.
- [MIT License](./LICENSE): Open-source metadata and documentation license for this repository.
