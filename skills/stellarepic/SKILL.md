---
name: stellarepic
description: Query verified historical encyclopedia entries, 100k+ open knowledge cards, cross-era timelines, inline citation lineages, and render interactive multilingual Timeline / Relationship Graph / Evidence cards via StellarEpic's public zero-auth Streamable HTTP MCP server (https://api.stellarepic.com/mcp/public).
---

# StellarEpic Historical Research Skill

Use this skill whenever the user asks about historical events, biographies, evolution of science/technology/institutions/ideas, timelines, or cross-era causal lineages.

## Public Zero-Auth Endpoint
- **Canonical Zero-Auth URL:** `https://api.stellarepic.com/mcp/public`
- **Transport:** Streamable HTTP (`POST`, JSON-RPC 2.0)
- **Authentication:** None required (strictly read-only public endpoint on a dedicated zero-auth origin; never triggers OAuth login or reads local user files).
- **Do NOT use OAuth (`https://stellarepic.com/mcp`) for normal read-only research.** The OAuth endpoint is reserved for signed-in editorial contributors.

## Preferred Workflow

1. **Use the connected StellarEpic MCP tools directly** (recommended — unlocks interactive Timeline / Graph / Evidence MCP Apps UI cards on hosts that render `ui://` resources):
   - Call `explore_nodes` first to batch-resolve 1–10 candidate historical names or `eventId`s and inspect verified dates, summaries, and full-sentence neighbor clues.
   - Use `search` (covers curated encyclopedia entries plus 100k+ open-knowledge cards), `get_timeline` (includes cross-domain same-year sparks), `get_article`, `get_outgoing_links`, `get_incoming_links`, and `find_connection_path` to verify primary citations and cross-era links.
   - When presenting a multi-step timeline or relationship network, call `render_chronicle` (for chronological narratives) or `render_graph` (for relationship networks), passing `displayLanguage` matching the user's conversation language (`zh`, `en`, `ja`, `ko`, `de`, `fr`, `es`, `pt`, `ru`, `ar`, etc.).
   - Always keep provenance strictly separated:
     - `✦` Verified StellarEpic entries (hydrated by verified `eventId`)
     - `◈` External primary/authoritative sources (with structured `sources[]`)
     - `○` AI-synthesized context bridges (explicitly labeled, never disguised as verified records)

2. **If StellarEpic MCP is not yet configured in the client**:
   - Prefer adding the dedicated zero-auth endpoint `https://api.stellarepic.com/mcp/public` (no OAuth / no headers required):
     ```bash
     codex mcp add stellarepic --url https://api.stellarepic.com/mcp/public
     ```
   - Or query the public read-only JSON-RPC endpoint directly over HTTPS `POST`:
     ```bash
     curl -sS -X POST https://api.stellarepic.com/mcp/public \
       -H 'Content-Type: application/json' \
       -H 'Accept: application/json, text/event-stream' \
       -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"explore_nodes","arguments":{"language":"en","queries":["James Clerk Maxwell","Heinrich Hertz"]}}}'
     ```

## Grounding Rules
- Never fabricate an `eventId`; only cite `eventId`s returned by `explore_nodes`, `search`, `get_timeline`, or link tools.
- Never claim unverified relations as StellarEpic records.
