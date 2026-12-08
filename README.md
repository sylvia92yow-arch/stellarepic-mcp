# StellarEpic MCP — Historical Encyclopedia, Timelines & Relationship Graphs

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.stellarepic%2Fstellarepic-1f6feb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.stellarepic%2Fstellarepic/versions/latest)
[![Endpoint](https://img.shields.io/badge/Streamable%20HTTP-No%20Auth%20Required-2ea043)](https://stellarepic.com/developers/)

**StellarEpic** ([stellarepic.com](https://stellarepic.com)) is a bilingual (English & Chinese) historical encyclopedia, interactive timeline, and evidence-backed relationship graph platform.

This public repository provides the **zero-auth, read-only public MCP connection guide**, **MCP Registry metadata (`server.json`)**, and an open **Agent Skill (`SKILL.md`)** for AI assistants and agents.

- **Public MCP Endpoint (Streamable HTTP, No Login / No API Key):** `https://stellarepic.com/mcp/public`
- **Official MCP Registry ID:** `com.stellarepic/stellarepic`
- **Interactive UI Support:** MCP Apps (`ui://`, SEP-1865) & ChatGPT Apps SDK — renders interactive 3-view cards (**Timeline / Relationship Graph / Evidence List**) with multilingual display (`displayLanguage`, including CJK, European scripts, and Arabic RTL) and automatic plain-text fallback for non-UI clients.

---

## Quick Connect (Zero Login)

### Standard MCP JSON (Cursor / Windsurf / Cherry Studio / WorkBuddy Desktop)
```json
{
  "mcpServers": {
    "stellarepic": {
      "type": "http",
      "url": "https://stellarepic.com/mcp/public"
    }
  }
}
```

### Claude Code
```bash
claude mcp add --transport http stellarepic https://stellarepic.com/mcp/public
```

### Tencent WorkBuddy / CodeBuddy CLI
```bash
codebuddy mcp add-json --scope user stellarepic '{"type":"http","url":"https://stellarepic.com/mcp/public"}'
```

### Agent Skill (Claude Code / Cursor / Codex / Antigravity / Open Agent Skills)
```bash
npx skills add sylvia92yow-arch/stellarepic-mcp
```

### ChatGPT / Claude / Custom Connector
Paste `https://stellarepic.com/mcp/public` as a remote **Streamable HTTP** MCP server with **No Authentication**.

---

## Public Read-Only Tools (9 Tools)

All 9 tools on `https://stellarepic.com/mcp/public` are strictly read-only and require no account:

| Tool | Purpose |
| :--- | :--- |
| `explore_nodes` | Batch-resolve 1–10 historical names or `eventId`s with dates, summaries, and full-sentence neighbor clues |
| `search` | Search verified StellarEpic metadata, aliases, and full-text articles (`zh` / `en`) |
| `get_article` | Read summaries, inline links, or full referenced encyclopedia articles |
| `get_timeline` | Query historical events by date range, person, or topic |
| `get_outgoing_links` | Inspect documented outgoing inline citations from an entry |
| `get_incoming_links` | Inspect documented incoming inline citations pointing to an entry |
| `find_connection_path` | Discover multi-hop inline-link paths between two verified entries |
| `render_chronicle` | Render an interactive 3-view Timeline / Graph / Evidence card (supports `displayLanguage` in any language + PNG export) |
| `render_graph` | Render an interactive mixed-source Relationship Graph card distinguishing verified StellarEpic entries (`✦`), external citations (`◈`), and AI context (`○`) |

---

## 中文简介（星辰史诗公开 MCP）

**星辰史诗**（[stellarepic.com](https://stellarepic.com/zh/)）是一个中英双语历史百科、交互式时间线与带一手出处的关系图谱平台。

- **免登录公开只读端点（Streamable HTTP）**：`https://stellarepic.com/mcp/public`（无需账号、无需 API Key）
- **交互卡片**：同时支持 MCP Apps（SEP-1865）与 ChatGPT Apps，支持时间线 / 关系图谱 / 证据清单三视图切换、全球多语言展示（`displayLanguage`，含 RTL 与多语种自适应排版）及不支持 UI 时的纯文本自动回退。
- **隐私与安全**：本端点为纯只读历史资料检索，不读取本地文件，不收集用户私有数据。隐私政策见 [stellarepic.com/privacy](https://stellarepic.com/privacy/)。
