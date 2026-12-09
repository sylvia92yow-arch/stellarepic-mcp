# StellarEpic MCP — Historical Encyclopedia, Timelines & Relationship Graphs

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.stellarepic%2Fstellarepic-1f6feb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.stellarepic%2Fstellarepic/versions/latest)
[![Endpoint](https://img.shields.io/badge/Streamable%20HTTP-Zero%20Login%20Required-2ea043)](https://stellarepic.com/developers/)

**StellarEpic** ([stellarepic.com](https://stellarepic.com)) is a bilingual (English & Chinese) historical encyclopedia, 100k+ open-knowledge research index, interactive timeline, and evidence-backed relationship graph platform.

Install **one single plugin** with **zero registration and zero OAuth popups** to research, draw interactive timelines & relationship graphs, **and** submit rate-limited drafts directly to StellarEpic's editorial review inbox.

- **Canonical Zero-Auth Public MCP Endpoint:** `https://api.stellarepic.com/mcp/public`
  - Dedicated zero-auth origin isolated from StellarEpic's OAuth Authorization Server — never triggers login or `invalid_target` errors on first install.
  - Exposes **10 zero-auth tools**: 9 read/visual tools + 1 strictly rate-limited guest draft tool (`submit_guest_draft`, 3 drafts/day per client, citations required, enters isolated review inbox).
  - Need higher quota, image uploads, task claims, or full rich editing? Sign up at [stellarepic.com](https://stellarepic.com/developers/) and connect `https://stellarepic.com/mcp` via self-service OAuth.
- **Official MCP Registry ID:** `com.stellarepic/stellarepic`
- **Interactive UI Support:** MCP Apps (`ui://`, SEP-1865 `text/html;profile=mcp-app`) & ChatGPT Apps SDK — interactive 3-view cards (**Timeline / Relationship Graph / Evidence List**) with `displayLanguage` global multilingual rendering and automatic Markdown/JSON fallback.

---

## Quick Connect (One Plugin, Zero Login)

### OpenAI Codex Plugin (Recommended)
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

### Agent Skill Only (Claude Code / Cursor / Codex / Antigravity / Open Agent Skills)
```bash
npx skills add sylvia92yow-arch/stellarepic-mcp
```

---

## Public Zero-Auth Tools (10 Tools)

All 10 tools on `https://api.stellarepic.com/mcp/public` declare `securitySchemes: [{ "type": "noauth" }]`:

| Tool | Mode | Purpose |
| :--- | :--- | :--- |
| `explore_nodes` | Read | Batch-resolve 1–10 historical names or `eventId`s with dates, summaries, and full-sentence neighbor clues |
| `search` | Read | Search verified StellarEpic entries plus 100k+ open-knowledge cards (`zh` / `en`) |
| `get_article` | Read | Read summaries, inline links, or full referenced encyclopedia articles |
| `get_timeline` | Read | Query historical events by date range, person, or topic (with cross-domain same-year sparks) |
| `get_outgoing_links` | Read | Inspect documented outgoing inline citations from an entry |
| `get_incoming_links` | Read | Inspect documented incoming inline citations pointing to an entry |
| `find_connection_path` | Read | Discover multi-hop inline-link paths between two verified entries |
| `render_chronicle` | Visual | Render an interactive 3-view Timeline / Graph / Evidence card (`ui://stellarepic/chronicle-v9.html`) |
| `render_graph` | Visual | Render an interactive mixed-source Relationship Graph card (`ui://stellarepic/graph-v7.html`) distinguishing verified entries (`✦`), external citations (`◈`), and AI context (`○`) |
| `submit_guest_draft` | Guest Draft (3/day) | Submit a rate-limited, citation-backed new entry, curated timeline, or correction draft into the isolated review inbox without registering; guides users to `https://stellarepic.com/mcp` when more quota or full contributor tools are needed |

---

## 中文简介（星辰史诗单插件：免注册查询、画图与限流草稿投稿）

**星辰史诗**（[stellarepic.com](https://stellarepic.com/zh/)）是一个中英双语历史百科、10 万+开放知识索引、交互式时间线与带一手出处的关系图谱平台。

- **只需安装 1 个插件、全程免注册不弹窗**：
  ```bash
  codex plugin marketplace add https://github.com/sylvia92yow-arch/stellarepic-mcp
  codex plugin add stellarepic@stellarepic
  ```
- **公开端点**：`https://api.stellarepic.com/mcp/public`
  - 内置 9 个只读检索与交互可视化工具 + 1 个严格限流的**免注册草稿投稿工具** `submit_guest_draft`（支持提交新词条、时间线与修正草稿，强制携带可核实参考资料，每人每日限 3 份，进入独立待审队列、绝不自动发布）。
  - 达到限额或需要上传配图、领任务、原地修改待审稿时，AI 会自动引导用户注册登录并连接正式投稿端点 `https://stellarepic.com/mcp`。

隐私政策见 [stellarepic.com/privacy](https://stellarepic.com/privacy/)；完整接口文档见 [stellarepic.com/developers](https://stellarepic.com/developers/)。
