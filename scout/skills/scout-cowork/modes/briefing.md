# Scout-Cowork — Briefing Mode

**Triggered by:** `/scout-cowork briefing <subject>`

Synthesize an executive intelligence briefing from documents the user has **uploaded or attached in the conversation**, optionally enriched with fresh web research.

---

## Difference from Local `/scout briefing`

| Local scout briefing | Scout-cowork briefing |
|---|---|
| Reads Supabase `ops_knowledge_bank` | Reads uploaded docs + conversation context |
| Reads Grove markdown files | Reads Claude Project files (if attached) |
| Uses `ClientBriefing` Python class | Pure reasoning in-session |
| Requires `scout-config.yaml` target slug | Takes any subject name |
| `claude --print` LLM call (~$0.30-0.50) | In-session (already paid for) |

---

## Execution

### Step 1: Confirm input sources

Ask the user explicitly:
```
For the briefing on [subject], what should I use as sources?
  1. Only documents you've uploaded to this conversation / project
  2. Above + targeted web research (adds ~2-3 min)
  3. Only fresh web research (no uploaded sources)
```

Default to option 2 if they don't specify.

### Step 2: Ingest uploaded sources (if any)

Read every file the user has attached. Build a source list:
```
Sources loaded:
  - [filename] ([N] words) — [inferred topic]
  - [filename] ([N] words) — [inferred topic]
Total: [M] documents, [K] words
```

If nothing attached but option 1 or 2 was chosen, notify the user and fall back to fresh research.

### Step 3: Extract findings from uploaded sources

For each document, pull out:
- Claims (factual statements relevant to the subject)
- Quantities (numbers, dates, thresholds)
- Names (people, organizations)
- Events (deadlines, launches, changes)
- Signals (hints of things shifting — "may", "expected", "planning to")

Tag each finding with: `[source: filename, page/section]`.

### Step 4 (optional): Fresh web enrichment

If option 2 or 3, dispatch 2-4 parallel subagents to search for:
- **Recent news** (last 90 days) on the subject
- **Official filings / announcements** if applicable
- **Competitor / counter-positioning** — what are adjacent players doing?
- **Controversy / criticism** — what's the counter-narrative?

Each subagent returns sourced findings with URLs.

### Step 5: Synthesize the briefing

Follow this structure (adapted from the local briefing format):

```markdown
# Intelligence Brief: [Subject]

*Generated: [ISO date] — Cowork session*
*Sources: [N] documents + [M] web sources*
*Data freshness: uploaded docs from [earliest] to [latest]; web sources through [date]*

## Executive Summary

[3-5 bullets — the most actionable things the reader needs to know.
 Each bullet is a finding, not a topic.
 Bad: "Funding landscape is shifting."
 Good: "Foundation X opened a €5M round 2026-04-10, deadline June 30."]

## Key Signals

[5-10 signals, ordered by confidence × relevance.
 Format: `[0.95] <signal sentence> — [source]`
 0.95 = high confidence, 0.60 = directional, 0.40 = speculative]

## Trend Analysis

[2-4 paragraphs. What's MOVING in this space?
 Cite specific signals by number.
 State one non-obvious insight — something a reader couldn't get from
 any single source.]

## Contradictions & Uncertainties

[Where do sources disagree? Which is more credible and why?
 What's MISSING that a reader would need to act?]

## Action Items

- [Concrete action], Why: [reason], Source: [signal #]
- [Concrete action], ...

## Source Manifest

### Uploaded documents
- [filename] — [one-line description]

### Web sources
- [URL] — [one-line description]
```

### Step 6: Save prompt

End with:
```
📎 Save this briefing?
  1. Copy to a Claude Project file
  2. Export as markdown (I'll print the full text below the action plan)
  3. Handoff to /scout-local for Supabase storage on your laptop
```

---

## Quality Standards

- NO findings without a source tag. If something is your inference, label it `[inferred from: X, Y]`.
- Executive summary bullets must each be directly actionable or directly-informing-a-decision
- Under 1500 words total (excluding source manifest)
- If uploaded sources are thin, SAY SO — don't manufacture depth from 2 documents
- Trend analysis must reference at least 3 signals by number
