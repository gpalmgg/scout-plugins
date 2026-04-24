# Scout-Cowork — Interactive Mode

**Triggered by:** `/scout-cowork <URLs>` (one or more URLs as arguments)

Analyze 1-20 URLs with per-link intel cards, cross-link synthesis, and a strategic action plan. Pure WebFetch + subagent pipeline — no local dependencies.

---

## Core Philosophy

The user is NOT asking "what do these links say?" They're asking: **"I found these things. What's the play?"**

Three layers, always:
1. **WHAT** — Per-link analysis
2. **SO WHAT** — Cross-link synthesis
3. **NOW WHAT** — Strategic action proposals

Never deliver layer 1 without layers 2 and 3.

---

## Token Efficiency

Same 3-phase funnel as local scout:

```
ALL LINKS → Phase 1 (Quick Scan) → Phase 2 (Deep Dive)
  100%         classify/score          HIGH signal only
               ~500 tok/link          ~3K tok/link
```

**Modifier flags:**
- `refresh` — treat all URLs as novel (no-op without persistent cache)
- `deep` — promote ALL links to Phase 2 regardless of signal
- `quick` — skip Phase 2, synthesize from Phase 1 only

---

## Phase 0: Context Check (if conversation has prior research)

Before analyzing, scan the current conversation for prior scout output or user-provided context. If found, build a tiny "known context" brief (max 500 tokens) and pass it into Phase 2 prompts so subagents don't re-report the same findings.

In Cowork there is no filesystem memory — skip the local memory/unified_findings lookups that `/scout` does. If the user has a Claude Project with research files attached, those ARE available; read them.

---

## Phase 1: Quick Scan (ALL links, ~500 tok/link)

### Step 1a: Classify URL type

| URL Pattern | Type | Fetch Strategy |
|---|---|---|
| `youtube.com/watch*` or `youtu.be/*` | YouTube | WebFetch the page — get title, channel, description. **No transcription** in Cowork. |
| `x.com/*` or `twitter.com/*` | X/Twitter | Convert to `api.fxtwitter.com/<user>/status/<id>` and WebFetch |
| `github.com/<org>/<repo>` | GitHub Repo | WebFetch `https://api.github.com/repos/<org>/<repo>` for JSON, or the HTML page |
| `github.com/*/issues/*` | GitHub Issue | WebFetch `https://api.github.com/repos/<org>/<repo>/issues/<n>` |
| `github.com/*/pull/*` | GitHub PR | WebFetch API equivalent |
| `news.ycombinator.com/item*` | Hacker News | WebFetch `https://hn.algolia.com/api/v1/items/<id>` |
| `reddit.com/*` | Reddit | WebFetch with `old.reddit.com` substitution or append `.json` to URL |
| Everything else | Web page | WebFetch directly |

### Step 1b: Parallel Quick Fetch

For 4+ links, dispatch parallel `Agent` subagents (general-purpose). Each returns JSON only:

```json
{
  "url": "<url>",
  "title": "<title>",
  "author": "<author or null>",
  "date": "<date or null>",
  "type": "<article|video|repo|thread|tool|discussion>",
  "topic_tags": ["<tag1>", "<tag2>", "<tag3>"],
  "has_video": true,
  "has_code": false,
  "engagement": "<stars/views/likes summary>",
  "substance_score": 4,
  "one_line_summary": "<single sentence>"
}
```

**Substance scoring:** 5=deep technical, 4=specific techniques/numbers, 3=useful overview, 2=mostly promotional, 1=pure hype.

For 1-3 links, fetch directly without spawning agents.

### Step 1c: Score & Gate

**Signal Score:**
- `HIGH` — substance_score ≥ 4, OR repo >1K stars, OR detailed technical content
- `MEDIUM` — substance_score 3, OR repo >100 stars, OR useful but not groundbreaking
- `LOW` — substance_score ≤ 2, OR pure hype, OR stale

**Novelty** (best-effort in Cowork — we lack the KB lookup):
- `NEW` — Not seen in this conversation
- `REDUNDANT` — Already covered by another link in this batch

**Phase 2 Gate:**

| Signal | Decision |
|---|---|
| HIGH | Phase 2 DEEP DIVE (priority) |
| MEDIUM | Phase 2 STANDARD |
| LOW | Phase 1 summary only |
| REDUNDANT | Skip — reference sibling link |

### Step 1d: Present Quick Scan Results

```
━━━ QUICK SCAN ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

╭───┬──────────────────────┬────────┬──────────┬─────────────╮
│ # │ Title                │ Signal │ Novelty  │ Next Step   │
├───┼──────────────────────┼────────┼──────────┼─────────────┤
│ 1 │ [short title]        │ HIGH   │ NEW      │ DEEP DIVE   │
│ 2 │ [short title]        │ MEDIUM │ NEW      │ STANDARD    │
│ 3 │ [short title]        │ LOW    │ NEW      │ SUMMARY     │
│ 4 │ [short title] 🎬     │ HIGH   │ NEW      │ DEEP        │
╰───┴──────────────────────┴────────┴──────────┴─────────────╯

Proceeding with deep dive on [n] of [total] links.
```

🎬 = contains video (metadata only — no transcription available in Cowork)

---

## Phase 2: Targeted Deep Dive (HIGH/MEDIUM signal only)

**HARD STOP:** Before writing ANY output (intel cards, synthesis, action plan), READ `instructions/analysis-prompt.md` in this skill. Use it as the authoritative template.

### Step 2a: Build Context-Aware Prompts

Each Phase 2 agent prompt includes:
1. Known context brief from Phase 0 (if any)
2. Phase 1 scan result for this link
3. Task: extract concrete intelligence — architecture, tools, configs, code, techniques, numbers, follow-up links

### Step 2b: Dispatch Agents

Use `Agent` with `subagent_type: "general-purpose"`. Max 5 parallel. Batch related links into single agents to reuse fetch context.

Each agent returns:
```json
{
  "url": "<url>",
  "title": "<title>",
  "relevance": "HIGH|MEDIUM|LOW",
  "key_facts": ["<fact1>", "<fact2>"],
  "action_items": ["<action1>"],
  "unique_insight": "<the one thing only this source has>",
  "confidence": 0.9,
  "one_line_summary": "<single sentence>",
  "external_links_followed": [{"url": "<url>", "finding": "<one sentence>"}]
}
```

### Step 2c: Per-Link Intel Cards

For each deep-dived link, use the format from `instructions/analysis-prompt.md`.

---

## Phase 3: Web-Native OSINT Enrichment (optional, on HIGH-signal domains)

The local `/scout` runs subfinder/nuclei/maigret/shodan. Those aren't available in Cowork. BUT — there's a parallel lane of **web-native OSINT** that works fine here via WebFetch + WebSearch:

| Target type | Web-native OSINT sources |
|---|---|
| US company (public) | EDGAR company_tickers.json → `data.sec.gov/submissions/CIK<n>.json` (mirrors corporate_collector) |
| UK company | Companies House API (`api.company-information.service.gov.uk/search/companies`, needs key) |
| Global company | OpenCorporates API (needs key) |
| Sanctions / PEP / ownership | OpenSanctions API (`api.opensanctions.org/search/default`, needs key) |
| Any domain | `crt.sh/?q=<domain>` (cert transparency — subdomain enumeration), Wayback Machine |
| Academic paper search | Semantic Scholar (`api.semanticscholar.org/graph/v1/paper/search`), OpenAlex (`api.openalex.org/works?search=<q>`), arXiv (`export.arxiv.org/api/query`) — all free, no key |
| Person / academic | OpenAlex authors endpoint (`api.openalex.org/authors?search=<name>`), Google Scholar |
| Repo / code | GrepApp (`grep.app/search`), Sourcegraph public search |
| News archive | GDELT, archive.today, Wayback |

**Implementation note:** For each endpoint listed above, use WebFetch with the URL and a prompt asking for the specific fields you need. The scout-local `corporate_collector.py` and `academic_collector.py` modules show exact endpoint paths, query params, and response-field paths — Cowork's WebFetch can hit the same endpoints, just without the Python wrapper.

**Only run this if:**
- At least one HIGH-signal URL references a company/entity worth enriching
- The user hasn't asked for a quick turnaround

Run as a parallel subagent so it doesn't block the main pipeline.

**Display format (compact card):**
```
╭─── 🔍 WEB OSINT ─────────────────────────────────────────╮
│  Enriched: [entity name]                                  │
│  Sources: EDGAR, crt.sh, Wayback                          │
╰───────────────────────────────────────────────────────────╯
  • EDGAR: 10-K filed 2026-03-14, mentions X, Y, Z
  • crt.sh: 14 subdomains, notably api-internal.<domain>
  • Wayback: site added "enterprise" pricing tier in 2026-02
```

---

## Phase 4: Cross-Link Synthesis

**THIS IS THE MOST IMPORTANT SECTION.** Test: if someone deleted it, would the report lose a unique insight? If not, rewrite.

Ask:
- Common thread: What topic/technology/trend connects these links?
- Convergent signal: Multiple sources pointing to same conclusion?
- Complementary pieces: Do these form a larger picture together?
- Contradictions: Do links disagree? Which is more credible?
- Timing: Why are these appearing now? What's shifting?
- Gap: What's MISSING that the user would need?

**Impact assessment** — state one of: REPLACE / EXTEND / COMPETE WITH / NO IMPACT for at least one of the user's actual projects or interests (Cowork can't read `~/Projects/`, so use what the user has told you in-conversation).

Hype check: if overhyped, say "OVERHYPED: [specific reason]."

---

## Phase 5: Unified Action Plan

Actions must be coherent, sequenced, and executable NOW by the user. Follow the format in `instructions/analysis-prompt.md`.

```
DO NOW (completable in <30 min)
→ [Action title]
  Run: [specific command OR specific URL to open OR specific document to read]
  Source: Links [n, m]
  Why now: [trigger]
  Effort: [low/medium/high] | Payoff: [what improves]

STUDY THIS WEEK
→ [...]

SKIP — NOT WORTH IT
→ [...]
```

BANNED: "consider", "explore", "look into", "keep an eye on", "might be worth".

---

## Phase 6: Persistence Prompt (Cowork-specific)

Since Cowork has no Grove/KB, end the session by asking:

```
📎 Save this session?
  1. Copy the full report to a Claude Project file
  2. Export to /scout-local on your laptop (I'll write the payload you paste into terminal)
  3. Skip — one-off session
```

If (2), produce a `scout-handoff.json` blob the user can paste into a local `scout-local import` command:

```json
{
  "mode": "interactive",
  "timestamp": "<ISO 8601>",
  "urls": ["..."],
  "phase1_results": [...],
  "phase2_results": [...],
  "synthesis": "...",
  "action_plan": "..."
}
```

---

## Phase 7: Offer Follow-ups

End with:
1. "Deep-dive on any skipped link?"
2. "Run web-native OSINT on [entity]?"
3. "Research further — I can spawn a target-mode agent."
4. "Save to Project file / handoff to /scout-local?"

---

## Quality Standards

- NEVER produce only per-link summaries with no synthesis
- Synthesis must contain at least ONE insight not obvious from any individual link
- Per-link cards SHORT — depth belongs in synthesis and action plan
- If all links are low-signal, say so directly
- User dumps tabs because overwhelmed — REDUCE cognitive load
