# StellarEpic MCP — Unified Historical, Person-Lineage & Academic Causal Graph

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.stellarepic%2Fstellarepic-1f6feb)](https://registry.modelcontextprotocol.io/v0.1/servers/com.stellarepic%2Fstellarepic/versions/latest)
[![Endpoint](https://img.shields.io/badge/Streamable%20HTTP-Zero%20Login%20Required-2ea043)](https://stellarepic.com/developers/)
[![Tools](https://img.shields.io/badge/Zero--Auth%20Tools-14-8957e5)](https://api.stellarepic.com/mcp/public)
[![StellarEpic MCP connector](https://glama.ai/mcp/connectors/com.stellarepic/stellarepic/badges/score.svg)](https://glama.ai/mcp/connectors/com.stellarepic/stellarepic)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sylvia92yow-arch-stellarepic-mcp-6941dd6d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sylvia92yow-arch-stellarepic-mcp-6941dd6d)

**StellarEpic** ([stellarepic.com](https://stellarepic.com)) connects **human history, mentorship/migration lineages, academic citation cascades, and today's breaking news** into one zero-auth bilingual (English & Chinese) MCP server.

Install **one single plugin** with **zero registration and zero OAuth popups** to:
- Explore **6,100+ verified bilingual historical entries** + **100k+ CC0 open-knowledge cards** (OpenAlex papers with DOIs, Wikidata scholars, ROR institutions, 2010–2026 contemporary trigger events).
- Walk **L2 Wikidata mentorship, intellectual influence & migration networks** (7,895 structured edges across 2,930 historical figures — mentors, mentees, influenced-by, birthplace/education/migration arcs).
- Uncover **hidden academic causal lineages**: citation spikes revived by 2010–2026 global events (`explain_citation_spike`), upstream quiet stepping-stones & downstream 2-hop ripples (`trace_causal_lineage`), and **155 gate-verified 4–6 hop cross-disciplinary butterfly-effect chains** (`discover_butterfly_effects`).
- Turn **today's global/Chinese trending news** into differentiated historical & academic research angles (`get_trending_angles`, refreshed daily from Wikimedia Pageviews + Wikidata Ontology).
- Render **interactive multilingual Timeline & Relationship Graph UI cards** (`render_chronicle`, `render_graph`) with verified **HD PNG export & shareable links** across ChatGPT iOS, Android, Desktop, and Web.
- Submit rate-limited, citation-backed drafts (`submit_guest_draft`) directly into StellarEpic's editorial review inbox.

- **Canonical Zero-Auth Public MCP Endpoint:** `https://api.stellarepic.com/mcp/public`
  - Dedicated zero-auth origin isolated from StellarEpic's OAuth Authorization Server — never triggers login or `invalid_target` errors on first install.
  - Exposes **14 zero-auth tools**: 11 read & causal-mining tools + 2 native MCP Apps visualizers + 1 strictly rate-limited guest draft tool (`submit_guest_draft`, 3 drafts/day per client, citations required, enters isolated review inbox).
  - Need higher quota, image uploads, task claims, or full rich editing? Sign up at [stellarepic.com](https://stellarepic.com/developers/) and connect `https://stellarepic.com/mcp` via self-service OAuth.
- **Official MCP Registry ID:** `com.stellarepic/stellarepic`
- **Interactive UI Support:** MCP Apps (`ui://`, SEP-1865 `text/html;profile=mcp-app`) & ChatGPT Apps SDK — interactive 3-view cards (**Timeline / Relationship Graph / Evidence List**) with `displayLanguage` global multilingual rendering, HD PNG export (iOS/Android/Desktop/Web), and automatic Markdown/JSON fallback.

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

### Standard MCP JSON (Cursor / Windsurf / Cherry Studio / Claude Desktop)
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

## Try These Prompts Right After Connecting

1. **Cross-Disciplinary Butterfly Effect + Native Graph**
   > Use StellarEpic to find a 50+ year cross-disciplinary butterfly-effect chain culminating in ChatGPT or AlphaFold, trace its upstream stepping-stones, and render an interactive relationship graph.
2. **Mentorship, Migration & Academic Lineage**
   > Look up Ernest Rutherford and Albert Einstein on StellarEpic — map their Wikidata mentor/mentee lineage, intellectual influences, migration/education arc, and landmark papers into an interactive timeline.
3. **Today's News → Deep Historical & Academic Angles**
   > Pull today's top non-entertainment trending topics with StellarEpic's `get_trending_angles`, pick the most surprising historical mirror + revived academic paper, and visualize the connection.
4. **Delayed Citation Revival Audit**
   > Which older scientific papers suddenly spiked in citations after the 2015 Paris Agreement or the 2022 launch of ChatGPT? Show the citation curve jump and newly emerged citing disciplines.

---

## Public Zero-Auth Tools (14 Tools)

All 14 tools on `https://api.stellarepic.com/mcp/public` declare `securitySchemes: [{ "type": "noauth" }]`:

| Tool | Category | Purpose |
| :--- | :--- | :--- |
| `explore_nodes` | History & L2 | Batch-resolve 1–10 historical names or `eventId`s with dates, summaries, neighbor clues, OpenAlex paper bridges, and Wikidata mentorship/influence/migration `personNetwork` |
| `search` | History & Catalog | Search verified StellarEpic entries plus 100k+ CC0 open-knowledge cards (`zh` / `en`) |
| `get_article` | History | Read summaries, inline links, or full referenced encyclopedia articles |
| `get_timeline` | History | Query historical events by date range, person, or topic (with cross-domain same-year sparks) |
| `get_outgoing_links` | History | Inspect documented outgoing inline citations from an entry |
| `get_incoming_links` | History | Inspect documented incoming inline citations pointing to an entry |
| `find_connection_path` | History | Discover multi-hop inline-link paths between two verified entries |
| `explain_citation_spike` | Causal Graph | Explain why an older paper surged in citations (yearly curve, topic shift, 3-gate verified 2010–2026 trigger events) or reverse-query which old papers a modern event revived |
| `trace_causal_lineage` | Causal & L2 | Trace upstream quiet stepping-stones and downstream 2-hop ripples (`indirectReach`) across 349k citation edges, or jump from any historical person into authored papers & Wikidata mentor/migration ties |
| `discover_butterfly_effects` | Causal Graph | Browse 155 Crossref/triangle-audited 4–6 hop cross-disciplinary chains spanning 30–100+ years |
| `get_trending_angles` | Daily Radar | Turn today's trending global/Chinese news (Wikimedia Pageviews + Wikidata Ontology) or any breaking topic into historical mirrors, revived papers, and butterfly chains |
| `render_chronicle` | Native UI | Render an interactive 3-view Timeline / Graph / Evidence card (`ui://stellarepic/chronicle-v9.html`) with HD PNG export |
| `render_graph` | Native UI | Render an interactive mixed-source Relationship Graph card (`ui://stellarepic/graph-v7.html`) distinguishing verified entries (`✦`), external citations (`◈`), and AI context (`○`) with HD PNG export |
| `submit_guest_draft` | Guest Draft (3/day) | Submit a rate-limited, citation-backed new entry, curated timeline, or correction draft into the isolated review inbox without registering |

---

## 中文简介（星辰史诗 MCP：历史百科 × 师承迁徙 × 论文因果链 × 热点雷达）

**星辰史诗**（[stellarepic.com](https://stellarepic.com/zh/)）是一个中英双语的「历史事件 × 人物师承迁徙 × 学术论文因果链 × 实时热点雷达」统一知识图谱与原生可视化 MCP 平台。

- **安装 1 个插件、全程免注册、零 OAuth 弹窗**：
  ```bash
  codex plugin marketplace add https://github.com/sylvia92yow-arch/stellarepic-mcp
  codex plugin add stellarepic@stellarepic
  ```
- **统一免登录公开端点**：`https://api.stellarepic.com/mcp/public`
  - 内置 **14 个零鉴权公开工具**：7 个历史检索与关系路径工具 + 4 个因果挖掘与每日热点雷达工具（`explain_citation_spike`、`trace_causal_lineage`、`discover_butterfly_effects`、`get_trending_angles`）+ 2 个支持手机/桌面端高清 PNG 导出的原生交互视图（`render_chronicle`、`render_graph`）+ 1 个严格限流的免注册草稿投稿入口（`submit_guest_draft`，每日 3 份，强制携带参考资料，进入独立待审队列）。
  - `explore_nodes` 与 `trace_causal_lineage` 同时打通 **L2 人物师承、思想影响与迁徙教育网络**（7,895 条 Wikidata 结构化关系边）与 **L3 4.7 万篇 OpenAlex 论文引用网**。
  - 需要更高配额、上传配图、领任务或原地修改待审稿时，可在 [stellarepic.com/developers](https://stellarepic.com/developers/) 注册并连接正式投稿端点 `https://stellarepic.com/mcp`。

隐私政策见 [stellarepic.com/privacy](https://stellarepic.com/privacy/)；完整接口文档见 [stellarepic.com/developers](https://stellarepic.com/developers/)。
