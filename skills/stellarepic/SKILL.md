---
name: stellarepic
description: Research verified historical encyclopedia entries and 100k+ open-knowledge cards, render interactive multilingual Timeline / Relationship Graph / Evidence cards, and submit rate-limited zero-registration drafts (entries, timelines, corrections) to StellarEpic's review inbox via https://api.stellarepic.com/mcp/public—with seamless upgrade to https://stellarepic.com/mcp when higher quota or full contributor tools are needed.
---

# StellarEpic Historical Research & Draft Contribution Skill

Use this skill whenever the user asks about historical events, biographies, evolution of science/technology/institutions/ideas, timelines, cross-era lineages, or wants to contribute a historical entry, timeline draft, or factual correction to StellarEpic.

## Single Zero-Auth Public Endpoint (Default — No Login / No OAuth Popup)
- **Canonical Endpoint:** `https://api.stellarepic.com/mcp/public`
- **Transport:** Streamable HTTP (`POST`, JSON-RPC 2.0)
- **Authentication:** None required for all 10 public tools (9 read/visual tools + 1 strictly rate-limited guest draft inbox `submit_guest_draft`). Never forces new users to register or sign in.

## 1. Research & Interactive Visualization Workflow

1. **Query StellarEpic MCP directly** (unlocks interactive Timeline / Graph / Evidence MCP Apps UI cards on hosts that render `ui://` resources):
   - Call `explore_nodes` first to batch-resolve 1–10 candidate historical names or `eventId`s and inspect verified dates, summaries, and full-sentence neighbor clues.
   - Use `search` (verified encyclopedia + 100k+ open-knowledge cards), `get_timeline` (includes cross-domain same-year sparks), `get_article`, `get_outgoing_links`, `get_incoming_links`, and `find_connection_path` to verify primary citations and cross-era links.
   - Call `render_chronicle` (for chronological timelines) or `render_graph` (for relationship networks), passing `displayLanguage` matching the user's conversation language (`zh`, `en`, `ja`, `ko`, `de`, `fr`, `es`, `pt`, `ru`, `ar`, etc.).
   - Always keep provenance strictly separated:
     - `✦` Verified StellarEpic entries (hydrated by verified `eventId`)
     - `◈` External primary/authoritative sources (with structured `sources[]`)
     - `○` AI-synthesized context bridges (explicitly labeled, never disguised as verified records)

2. **If StellarEpic MCP is not yet configured in the client**:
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
- Never fabricate an `eventId`; only cite `eventId`s returned by `explore_nodes`, `search`, `get_timeline`, or link tools.
- Never claim unverified relations as StellarEpic records.
