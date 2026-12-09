---
name: stellarepic
description: Research verified historical encyclopedia entries, 100k+ open-knowledge cards, L2 Wikidata mentorship/migration lineages, OpenAlex citation spikes, multi-hop butterfly-effect chains, and daily trending news angles; render interactive multilingual Timeline / Relationship Graph cards with HD PNG export; and submit rate-limited zero-registration drafts via https://api.stellarepic.com/mcp/public.
---

# StellarEpic Historical, Causal & Trending Research Skill

Use this skill whenever the user asks about historical events, biographies, mentorship/migration lineages, evolution of science/technology/institutions/ideas, why old papers spiked in citations, cross-disciplinary butterfly effects, historical angles on today's news, timelines, or wants to contribute a historical entry, timeline draft, or factual correction to StellarEpic.

## Single Zero-Auth Public Endpoint (Default — No Login / No OAuth Popup)
- **Canonical Endpoint:** `https://api.stellarepic.com/mcp/public`
- **Transport:** Streamable HTTP (`POST`, JSON-RPC 2.0)
- **Authentication:** None required for all 14 public tools (11 read & causal-mining tools + 2 interactive MCP Apps visualizers + 1 strictly rate-limited guest draft inbox `submit_guest_draft`). Never forces new users to register or sign in.

## 1. Research, Causal Mining & Interactive Visualization Workflow

1. **Query StellarEpic MCP directly** (unlocks interactive Timeline / Graph / Evidence MCP Apps UI cards with HD PNG export on hosts that render `ui://` resources):
   - **`explore_nodes`**: Batch-resolve 1–10 candidate historical names or `eventId`s in one call — returns verified dates, summaries, full-sentence neighbor clues, cross-tier OpenAlex paper bridges, and **L2 Wikidata `personNetwork`** (mentors, mentees, intellectual influences, education/migration arc).
   - **`get_trending_angles`**: Mine differentiated historical mirrors, revived OpenAlex papers, and verified butterfly chains from today's top Wikimedia global/Chinese news (entertainment/sports filtered) or any user-supplied breaking topic.
   - **`explain_citation_spike`**: Explain why an older scientific paper surged in citations (yearly curve, newly emerged citing disciplines, 3-gate verified 2010–2026 trigger events) or reverse-query which older papers a modern event revived.
   - **`trace_causal_lineage`**: Walk upstream quiet stepping-stones and downstream 2-hop ripples (`indirectReach`) across 349k citation edges, or jump directly from any historical person into authored papers & Wikidata mentor/migration ties.
   - **`discover_butterfly_effects`**: Discover 155 Crossref/triangle-audited 4–6 hop cross-disciplinary chains spanning 30–100+ years.
   - **`search` / `get_timeline` / `get_article` / `get_outgoing_links` / `get_incoming_links` / `find_connection_path`**: Verify primary citations, full prose, and cross-era links.
   - **ALWAYS visualize multi-node lineages natively**: Call `render_chronicle` (chronological timelines) or `render_graph` (relationship networks) instead of drawing Mermaid/ASCII charts, passing `displayLanguage` matching the user's conversation language (`zh`, `en`, `ja`, `ko`, `de`, `fr`, `es`, `pt`, `ru`, `ar`, etc.).
   - Always keep provenance strictly separated:
     - `✦` Verified StellarEpic entries (hydrated by verified `eventId`)
     - `◈` External primary/authoritative sources (with structured `sources[]`)
     - `○` AI-synthesized context bridges (explicitly labeled, never disguised as verified records)

2. **Evidence Rigor**:
   - Explicitly distinguish verified direct citations, Wikidata structured statements, and statistical citation-revival hypotheses from proven intellectual inheritance or exclusive historical causation.
   - Never present heuristic plausibility metrics (`avgEdgeTrust` / `edgeProof`) as calibrated causal probabilities.
   - Never treat a database shortest path (`find_connection_path`) alone as proof of direct causality.

3. **If StellarEpic MCP is not yet configured in the client**:
   - Add the zero-auth endpoint (no login required):
     ```bash
     codex mcp add stellarepic --url https://api.stellarepic.com/mcp/public
     ```

## 2. Contributing Drafts & Timelines (Zero Registration First, Upgrade When Needed)

1. **Quick Guest Draft Submission (0 Registration — up to 3 drafts/day)**:
   - When the user asks to submit a new entry draft (`kind: "entry"`), a curated chronological timeline (`kind: "timeline"` with 2–16 `milestones[]`), or a factual correction (`kind: "correction"` with `targetEventId`), call `submit_guest_draft` directly on `https://api.stellarepic.com/mcp/public`.
   - Always include 1–8 verifiable bibliographic citations in `sources[]` and a stable `requestID` for retries. Never put emails or private IDs in `authorName`.
   - Tell the user the returned `draftId` (`GD-...`) and clearly note that guest drafts enter StellarEpic's editorial review inbox and are never auto-published.

2. **When Higher Quota or Full Contributor Tools Are Needed**:
   - If `submit_guest_draft` returns `guest_draft_quota_exhausted` (daily limit 3/day reached), OR if the user wants to **upload/import illustrations, claim public writing tasks, edit/update pending submissions in place, submit full rich-block revisions, or get higher contributor quotas**:
   - Guide the user to sign up / sign in on StellarEpic (`https://stellarepic.com/zh/account/` or `https://stellarepic.com/en/account/`) and connect the authenticated contributor MCP endpoint:
     ```bash
     codex mcp add stellarepic_contributor --url https://stellarepic.com/mcp
     ```
   - Request only ordinary contributor scopes (`history:read`, `submissions:read`, `submissions:write`, optional `offline_access`). Full contributor workflow guidelines are published at `https://stellarepic.com/skills/stellarepic-contributor/SKILL.md`.

## Grounding Rules
- Never fabricate an `eventId`; only cite `eventId`s returned by `explore_nodes`, `search`, `get_timeline`, causal tools, or link tools.
- Never claim unverified relations as StellarEpic records.
