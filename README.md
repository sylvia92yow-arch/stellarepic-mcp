# StellarEpic MCP — Historical Encyclopedia, Timelines & Relationship Graphs

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.stellarepic%2Fstellarepic-1f6feb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.stellarepic%2Fstellarepic/versions/latest)
[![Endpoint](https://img.shields.io/badge/Streamable%20HTTP-No%20Auth%20Required-2ea043)](https://stellarepic.com/developers/)

**StellarEpic** ([stellarepic.com](https://stellarepic.com)) is a bilingual (English & Chinese) historical encyclopedia, 100k+ open-knowledge research index, interactive timeline, and evidence-backed relationship graph platform.

This public repository packages the **OpenAI Codex Plugin & Marketplace**, **MCP Registry metadata (`server.json`)**, and open **Agent Skill (`SKILL.md`)** wired to StellarEpic's **dedicated zero-auth public MCP endpoint**.

- **Canonical Zero-Auth Public MCP Endpoint (No Login / No OAuth / No API Key):** `https://api.stellarepic.com/mcp/public`
  - Dedicated public origin isolated from StellarEpic's OAuth Authorization Server so Codex, ChatGPT, and RFC 8414/9728 clients never trigger spurious OAuth login prompts.
  - `https://stellarepic.com/mcp/public` remains live as a backward-compatible alias for legacy clients.
- **Official MCP Registry ID:** `com.stellarepic/stellarepic`
- **Interactive UI Support:** MCP Apps (`ui://`, SEP-1865 `text/html;profile=mcp-app`) & ChatGPT Apps SDK — renders interactive 3-view cards (**Timeline / Relationship Graph / Evidence List**) with multilingual display (`displayLanguage`, including CJK, European scripts, and Arabic RTL) and automatic structured plain-text fallback on non-UI hosts.

---

## Quick Connect (Zero Login)

### OpenAI Codex Plugin (Marketplace + Bundled Zero-Auth MCP + Skill)
```bash
codex plugin marketplace add https://github.com/sylvia92yow-arch/stellarepic-mcp
codex plugin add stellarepic@stellarepic
```

### OpenAI Codex CLI (Direct MCP)
```bash
codex mcp add stellarepic --url https://api.stellarepic.com/mcp/public
```

### ChatGPT Connector / Apps SDK
Paste `https://api.stellarepic.com/mcp/public` as a remote **Streamable HTTP** MCP server with **No Authentication**.

### Standard MCP JSON (Cursor / Windsurf / Cherry Studio / WorkBuddy Desktop)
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

### Claude Code
```bash
claude mcp add --transport http stellarepic https://api.stellarepic.com/mcp/public
```

### Tencent WorkBuddy / CodeBuddy CLI
```bash
codebuddy mcp add-json --scope user stellarepic '{"type":"http","url":"https://api.stellarepic.com/mcp/public"}'
```

### Agent Skill Only (Claude Code / Cursor / Codex / Antigravity / Open Agent Skills)
```bash
npx skills add sylvia92yow-arch/stellarepic-mcp
```

---

## Public Read-Only Tools (9 Tools)

All 9 tools on `https://api.stellarepic.com/mcp/public` declare `securitySchemes: [{ "type": "noauth" }]`, are strictly read-only, and require no account:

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

## 中文简介（星辰史诗公开 MCP 与 Codex 插件）

**星辰史诗**（[stellarepic.com](https://stellarepic.com/zh/)）是一个中英双语历史百科、10 万+开放知识索引、交互式时间线与带一手出处的关系图谱平台。

- **推荐免登录公开只读端点（Streamable HTTP）**：`https://api.stellarepic.com/mcp/public`（独立免授权域名，无需账号、无需 API Key，不触发 OAuth 授权弹窗）
- **Codex 一键安装插件**：
  ```bash
  codex plugin marketplace add https://github.com/sylvia92yow-arch/stellarepic-mcp
  codex plugin add stellarepic@stellarepic
  ```
- **交互卡片**：同时支持 MCP Apps（SEP-1865 `text/html;profile=mcp-app`）与 ChatGPT Apps SDK，支持时间线 / 关系图谱 / 证据清单三视图切换、全球多语言展示（`displayLanguage`，含 RTL 与多语种自适应排版）及不支持 UI 宿主时的纯文本自动回退。
- **隐私与安全**：本端点为纯只读历史资料检索，不读取本地文件，不收集用户私有数据。账号投稿等写入操作严格隔离在 OAuth 保护端点 `https://stellarepic.com/mcp`。隐私政策见 [stellarepic.com/privacy](https://stellarepic.com/privacy/)。
