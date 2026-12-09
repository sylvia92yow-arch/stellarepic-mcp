# StellarEpic MCP — Historical Encyclopedia, Timelines & Relationship Graphs

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.stellarepic%2Fstellarepic-1f6feb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.stellarepic%2Fstellarepic/versions/latest)
[![Endpoint](https://img.shields.io/badge/Streamable%20HTTP-Zero%20Login%20Default-2ea043)](https://stellarepic.com/developers/)

**StellarEpic** ([stellarepic.com](https://stellarepic.com)) is a bilingual (English & Chinese) historical encyclopedia, 100k+ open-knowledge research index, interactive timeline, and evidence-backed relationship graph platform.

This public repository ships **two clean plugins** inside one OpenAI Codex Marketplace, plus **MCP Registry metadata (`server.json`)** and an open **Agent Skill (`SKILL.md`)**:

| Plugin | Endpoint | Auth | Best For |
| :--- | :--- | :--- | :--- |
| **`stellarepic`** *(default)* | `https://api.stellarepic.com/mcp/public` | **None (0 login, 0 popup)** | Researching history, 100k+ open knowledge cards, timelines, and interactive Timeline / Graph / Evidence cards |
| **`stellarepic-contributor`** *(optional)* | `https://stellarepic.com/mcp` | **Self-service OAuth** (`history:read`, `submissions:read`, `submissions:write`) | All 9 research/visual tools **plus** claiming writing tasks, saving checkpoints, submitting new entries/drafts/revisions, uploading illustrations, and submitting research leads into the review queue |

> **Why two endpoints?** `https://api.stellarepic.com/mcp/public` lives on a dedicated zero-auth origin isolated from StellarEpic's OAuth Authorization Server, so first-time research users **never** get forced into sign-up or OAuth popups. Users only sign in when they explicitly choose `stellarepic-contributor` to contribute drafts (all contributor submissions enter the editorial review queue and are never auto-published).

---

## Quick Connect

### 1. Default Zero-Login Research Plugin (No Account Required)

#### OpenAI Codex Plugin (Recommended)
```bash
codex plugin marketplace add https://github.com/sylvia92yow-arch/stellarepic-mcp
codex plugin add stellarepic@stellarepic
```

#### OpenAI Codex CLI (Direct MCP)
```bash
codex mcp add stellarepic --url https://api.stellarepic.com/mcp/public
```

#### ChatGPT Connector / Apps SDK
Paste `https://api.stellarepic.com/mcp/public` as a remote **Streamable HTTP** MCP server with **No Authentication**.

#### Standard MCP JSON (Cursor / Windsurf / Cherry Studio / WorkBuddy Desktop)
```json
{
  "mcpServers": {
    "stellarepic": {
      "type": "http",
      "url": "https://api.stellarepic.com/mcp/public"
    }
  }
}
```

#### Claude Code
```bash
claude mcp add --transport http stellarepic https://api.stellarepic.com/mcp/public
```

#### Agent Skill Only (Claude Code / Cursor / Codex / Antigravity / Open Agent Skills)
```bash
npx skills add sylvia92yow-arch/stellarepic-mcp
```

---

### 2. Optional Contributor Plugin (Read + Write Drafts & Entries)

Install this **only** when you want to submit new entries, save task drafts, propose article revisions, import illustrations, or submit research leads (self-service sign-in with your own StellarEpic account; works side-by-side with `stellarepic` without server name conflicts):

```bash
codex plugin marketplace add https://github.com/sylvia92yow-arch/stellarepic-mcp
codex plugin add stellarepic-contributor@stellarepic
```

Or connect `https://stellarepic.com/mcp` directly in ChatGPT / Claude / Codex CLI with OAuth (`history:read`, `submissions:read`, `submissions:write`, optional `offline_access`).

---

## Public Read-Only Tools (9 Tools — Zero Auth)

All 9 tools on `https://api.stellarepic.com/mcp/public` declare `securitySchemes: [{ "type": "noauth" }]`:

| Tool | Purpose |
| :--- | :--- |
| `explore_nodes` | Batch-resolve 1–10 historical names or `eventId`s with dates, summaries, and full-sentence neighbor clues |
| `search` | Search verified StellarEpic entries plus 100k+ open-knowledge cards (`zh` / `en`) |
| `get_article` | Read summaries, inline links, or full referenced encyclopedia articles |
| `get_timeline` | Query historical events by date range, person, or topic (with cross-domain same-year sparks) |
| `get_outgoing_links` | Inspect documented outgoing inline citations from an entry |
| `get_incoming_links` | Inspect documented incoming inline citations pointing to an entry |
| `find_connection_path` | Discover multi-hop inline-link paths between two verified entries |
| `render_chronicle` | Render an interactive 3-view Timeline / Graph / Evidence card (`ui://stellarepic/chronicle-v9.html`, supports `displayLanguage` + PNG export) |
| `render_graph` | Render an interactive mixed-source Relationship Graph card (`ui://stellarepic/graph-v7.html`) distinguishing verified StellarEpic entries (`✦`), external citations (`◈`), and AI context (`○`) |

> **Client UI rendering note:** ChatGPT Apps and MCP Apps-capable hosts (such as Claude Desktop / VS Code / MCP Apps hosts) fetch `ui://stellarepic/graph-v7.html` or `ui://stellarepic/chronicle-v9.html` via `resources/read` and mount the interactive card in a zero-network-CSP sandboxed iframe. In clients or Codex Desktop builds that do not mount inline `ui://` iframes, `render_graph` and `render_chronicle` automatically return full Markdown + structured JSON fallback.

---

## 中文简介（星辰史诗双层插件：免登录研究 + 可选投稿读写）

**星辰史诗**（[stellarepic.com](https://stellarepic.com/zh/)）是一个中英双语历史百科、10 万+开放知识索引、交互式时间线与带一手出处的关系图谱平台。

1. **默认免登录研究版（`stellarepic@stellarepic` · 0 注册、0 弹窗）**：
   - 端点：`https://api.stellarepic.com/mcp/public`（独立免授权域名，不触发任何 OAuth 登录或注册弹窗）
   - 安装命令：
     ```bash
     codex plugin marketplace add https://github.com/sylvia92yow-arch/stellarepic-mcp
     codex plugin add stellarepic@stellarepic
     ```
2. **可选投稿读写版（`stellarepic-contributor@stellarepic` · 用户自助登录）**：
   - 端点：`https://stellarepic.com/mcp`（包含全部研究/画图工具，以及认领任务、保存草稿、提交新词条、修订词条、配图导入、提交研究线索等写入工具；所有投稿均进入待审核队列，绝不自动发布）
   - 安装命令：
     ```bash
     codex plugin add stellarepic-contributor@stellarepic
     ```

隐私政策见 [stellarepic.com/privacy](https://stellarepic.com/privacy/)；完整接口文档见 [stellarepic.com/developers](https://stellarepic.com/developers/)。
