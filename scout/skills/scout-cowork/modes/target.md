# Scout-Cowork — Target Mode

**Triggered by:** `/scout-cowork <target>` where `<target>` is a person, company, topic, or product (not a URL).

Web-research a named subject using WebSearch + parallel subagents. This is the Cowork replacement for `/scout-agent` (which requires local state + overnight loops).

---

## Difference from Local `/scout-agent`

| Local scout-agent | Scout-cowork target |
|---|---|
| Runs overnight in background | Runs in-session (~2-5 min) |
| Writes to `~/Projects/omni/scout/targets/` | Output lives in the conversation |
| Uses RBI queue + state manager | Stateless |
| Deduplicates against prior runs | No dedup (one-shot) |
| 4+ specialized subagents over hours | 3-5 parallel subagents in minutes |

For a deeper overnight target run, use `/scout-local target <name>` on your laptop.

---

## Execution

### Step 1: Clarify the target type

Before searching, categorize:
- **Person** — founder, researcher, author, public figure
- **Company / org** — startup, foundation, NGO, institution
- **Product / tool** — software, framework, platform
- **Topic / concept** — technology, trend, movement

If ambiguous ("scout-cowork Anthropic" — the company or the research topic?), ask the user which angle they want.

### Step 2: Dispatch parallel research subagents

Use `Agent` with `subagent_type: "general-purpose"`, max 5 parallel, each with a focused brief.

**For a company target:**

| Agent | Brief | Sources |
|---|---|---|
| 1. Corporate | "Find corporate structure, funding, leadership, size." | Crunchbase, LinkedIn public, SEC EDGAR, Companies House |
| 2. Product | "What do they make/sell? Recent launches, pricing, stack." | Their website, ProductHunt, changelog, GitHub |
| 3. Public discourse | "What are people saying? Controversies, praise, comparisons." | HN, Reddit, X, blogs, reviews |
| 4. Technical | "Engineering culture, open source, technical depth." | GitHub orgs, tech blogs, job postings |
| 5. Ecosystem | "Competitors, partners, integrations, adjacent players." | Comparison sites, ecosystem maps |

**For a person:**

| Agent | Brief |
|---|---|
| 1. Biography | Background, roles, trajectory (LinkedIn, personal site, Wikipedia) |
| 2. Public output | Papers, blogs, talks, code, interviews |
| 3. Network | Who they work with, collaborators, affiliations |
| 4. Current focus | What they're building/writing/saying NOW (last 90 days) |

**For a topic:**

| Agent | Brief |
|---|---|
| 1. Definition | What it is, how it's used, where it came from |
| 2. State of the art | Current leaders, recent breakthroughs |
| 3. Criticism | Failure modes, contrarian takes, limitations |
| 4. Adjacent | Related topics, precursors, successors |

### Step 3: Parallel agent outputs

Each agent returns structured JSON:

```json
{
  "brief_area": "corporate|product|discourse|technical|ecosystem",
  "key_findings": [
    {
      "claim": "<specific, factual>",
      "source_url": "<url>",
      "confidence": "high|medium|low",
      "date_observed": "<date if available>"
    }
  ],
  "top_sources": [{"url": "...", "why": "..."}],
  "unique_angle": "<the ONE thing this brief found that others wouldn't>"
}
```

### Step 4: Synthesis (YOU — not a subagent)

Merge all brief outputs into a single target dossier. Apply the Phase 4 synthesis discipline from interactive mode:
- What's the big picture?
- Contradictions between sources — which is credible?
- What's MISSING that would complete the picture?
- Timing signals — what's shifting?

### Step 5: Dossier output format

```markdown
# Target Dossier: [Name]

*Generated: [ISO date] — Cowork in-session target run*
*Sources: [N] URLs across [M] research briefs*

## Snapshot
- **Type:** [person | company | product | topic]
- **One-line:** [a single sentence that captures the target]
- **Why it matters:** [relevance to user's context, if known]

## Key Findings
[5-10 bullets — specific claims with source confidence]

## Patterns & Tensions
[Cross-brief synthesis — contradictions, convergences, gaps]

## Action Surface
[What can the user DO with this dossier?
 - Reach out to X because Y
 - Track milestone Z (expected by date)
 - Avoid ambush: [thing to know before engaging]
 - Compete/partner signals: ...]

## Follow-up Questions
[3-5 questions this dossier did NOT answer — for a deeper run]

## Full Source List
[Numbered URLs with one-line annotations]
```

### Step 6: Handoff option

End with:
```
📎 Want this dossier as a /scout-local deeper run overnight?
  I'll produce a handoff JSON for you to paste into the laptop session.
```

---

## Quality Standards

- Every key finding has a source URL. No unsourced claims.
- Confidence labels are honest — if you can't verify, say low
- Surface disagreements between sources explicitly
- Under 1500 words for the dossier (excluding source list)
- If the target is ambiguous or nearly unknown, say so — don't manufacture depth
