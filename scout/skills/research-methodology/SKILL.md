---
name: research-methodology
description: "Portable research discipline — validation-first workflow, 4-axis corroboration (time/location/actor/action), longitudinal source credibility, bias self-checklist. The methodology layer that scout/scout-cowork/scout-local implement. Loads when ANY research skill is active to inject the discipline; standalone when you want to apply the discipline manually to a claim or document."
when_to_use: "(1) Inside any research skill — load this and apply its checks before delivering output. (2) Standalone when verifying a single claim, vetting a source, reconstructing a timeline, or auditing a research output for bias. (3) When asked 'how confident are we' or 'how was this verified'."
model: sonnet
effort: high
allowed-tools:
  - Read
  - Write
  - Edit
hide-from-slash-command-tool: "false"
triggers:
  - "research methodology"
  - "verify this claim"
  - "how confident"
  - "source credibility"
  - "validate this"
  - "corroborate"
  - "bias check on"
---

# Research Methodology — The Portable Discipline

This is the **portable layer** under all research skills (scout, scout-cowork, scout-local, scout-agent, deep-research, last30days, kb). The methodology survives when specific tools rot. When this skill is invoked alongside another research skill, apply these checks. When invoked alone, run them against the input the user gives you.

**Provenance:** synthesized from Maltego's *7 Practical OSINT Lessons from the Ukraine War* (2026), Bellingcat methods, structured-analytic-techniques literature, and Gustaf's existing Scout signal classifier. Cited inline below.

---

## Core Principle: Validation-Centric, Not Collection-Centric

> *"The advantage lies not in access to social media, but in the ability to structure, validate, and fuse it into a coherent intelligence picture."* — Maltego whitepaper, p3

**The shift:** treat all incoming content as **unverified by default**. The deliverable is not "what did the sources say" but "what survives validation." Pure collection without validation is search, not research.

**What this means in practice:**
- Default confidence for any new claim: LOW until corroborated
- Originality check: is this the *first* report or a recycled/manipulated reshare?
- Distinguish what a source *says* from what it *demonstrates*
- A finding is not a conclusion — it's an input that must pass validation

---

## The 4-Axis Corroboration Discipline

Every claim of substance decomposes into 4 independently verifiable axes. A claim is *defensible* only when ≥2 axes corroborate, *high-confidence* when 3-4 axes corroborate.

| Axis | What you verify | Methods |
|---|---|---|
| **Time** (chronolocation) | When did this happen? | Timestamps in metadata, sun/shadow analysis in images, news cross-reference, Wayback snapshots, posting timestamps across platforms |
| **Location** (geolocation) | Where did this happen? | Visual landmarks, satellite cross-reference, GPS in metadata, language/signage, infrastructure clues |
| **Actor** | Who did/said this? | Account history, prior posts, network position, voice/face match, named-entity resolution against known registries |
| **Action** | What actually occurred? | Multi-source agreement on the act itself, equipment/object identification, before/after comparison |

**Rule:** if you can corroborate only 1 axis, the claim is **single-source** — surface that explicitly. Don't smuggle single-source claims into synthesis as if they were established.

**Output format for a corroborated claim:**
```
CLAIM: <statement>
  Time:     [✓ corroborated by sources A,B] | [○ single-source C] | [✗ unverified]
  Location: [✓ ... ] | ...
  Actor:    [✓ ... ] | ...
  Action:   [✓ ... ] | ...
  → Confidence: HIGH (4/4) | DEFENSIBLE (2-3/4) | SINGLE-SOURCE (1/4) | UNVERIFIED (0/4)
```

---

## Longitudinal Source Credibility

A source isn't credible or not — it has a **track record**. Score sources over time, not per-finding.

**Per-source rolling scores (3 dimensions):**

| Dimension | What you measure | Update trigger |
|---|---|---|
| **Originality** | First-report rate vs. reshare rate | Each time source is cited, mark whether they originated or reshared |
| **Timeliness** | Median lag from real event → source posting | Compare source post-time to ground-truth time |
| **Accuracy** | Hit rate on retrospectively verified claims | When a claim resolves (true/false/partial), update source(s) |

**Practical wiring:** these scores live in `feedback.json` (already in scout) and in any KB the user maintains. Don't trust a source on a *new* claim more than their longitudinal score warrants.

**Trust drift signals:**
- Sudden change in posting cadence → may indicate account compromise or coordinated activity
- Topic drift outside source's prior beat → lower transferability of credibility
- Cross-source agreement clusters → may indicate coordination, not independent confirmation

---

## The Bias Self-Checklist

> *"Intelligence failures are rarely caused by a lack of data, but rather by how humans process overwhelming, complex, and contested data environments."* — Maltego whitepaper, p12

Run this **before delivering any synthesis**. Numbered so the user can challenge specific items.

### 1. Survivorship bias
Am I overweighting visible/shareable evidence and missing what doesn't get posted?
- Example from PDF: FPV drone strikes are clip-friendly, artillery damage isn't. Analysts overweight drones.
- **Application to Gustaf's work:** funded grants are visible; rejections aren't. Wins are tweeted, failures aren't. Adjust.

### 2. Selection / coverage bias
Where is the data thick vs. thin? Urban vs. rural, English vs. local-language, popular accounts vs. obscure ones.
- The story may be in the *gap*. Name what's missing.

### 3. Coordinated amplification ≠ independent confirmation
Multiple sources saying the same thing might mean (a) it's true, or (b) they're amplifying one origin.
- Trace back to first-source. If 10 sources cite 1, you have 1 source not 10.

### 4. Recency bias
Am I weighting the latest finding too heavily because it's fresh, vs. older findings that may carry more signal?

### 5. Confirmation bias
What would *disconfirm* my emerging conclusion? Did I look for that as hard as I looked for confirmation?

### 6. Framing manipulation
Has the source selectively cropped/decontextualized authentic content? (Successful strikes shown, failures omitted; clips without time/location markers.) Selective truth is still manipulation.

### 7. Strategic narrative
Who *benefits* from this framing being accepted? If the answer is one party, treat the framing itself as an adversarial input.

**Output format:** at the end of any synthesis, include a 2-line bias note:
```
🧭 Bias check: [items I considered] | [items I'm flagging as live concerns]
```

---

## Provenance Discipline

Findings without provenance are unfalsifiable. Every claim must trace to source.

**Minimum provenance fields per finding:**
- `source_url` — the URL or identifier of origin
- `source_mode` — how it was retrieved (osint/corporate/academic/web/handoff)
- `captured_at` — UTC timestamp of capture
- `claim_axis` — which axis (time/location/actor/action) this finding speaks to
- `confidence` — your assigned confidence after validation
- `corroborators` — list of other findings that corroborate (empty = single-source)
- `originality` — first-report | reshare | derived (your judgment)

**For evidentiary work** (client diligence, war-crime documentation, regulated): also preserve the original HTML/screenshot/hash. Tools like Hunchly do this; absent that, save raw content + a SHA256.

These fields map onto the existing `OsintFinding` dataclass in `~/Projects/omni/scout/collectors/osint_collector.py` — extend it with `claim_axis`, `corroborators`, `originality` if you want full discipline.

---

## Activity-Based Intelligence (ABI) Pattern

Organize findings around **patterns of activity**, not around individual sources or objects.

**Why:** sources rot. Objects move. Patterns persist longer and reveal more.

**Pattern primitives:**
- *Movement* — flow of people/funds/messages between nodes over time
- *Cadence* — regular vs. irregular timing of activity
- *Convergence* — multiple actors clustering around a topic/place/time
- *Divergence* — usual co-actors separating
- *Anomaly* — break from established cadence

**Application:** when scout produces a synthesis, ask "what *pattern* connects these findings, not just what *topic*?" The pattern is the durable insight.

---

## Triage Workflow (incoming content)

When N pieces of content arrive (URLs, articles, posts), sort them through this triage before deep analysis:

```
Step 1: Originality gate
  Is this a first-report or a reshare?
  Reshare → mark [DERIVED], demote unless it adds new analysis
  First-report → continue

Step 2: Source-credibility gate
  Look up source's longitudinal score
  Below threshold → mark [LOW-CRED], require 2+ corroborators before acting
  Above → continue

Step 3: 4-axis decomposition
  Decompose claim into time/location/actor/action
  For each axis: do we have it explicit, or is it ambiguous?
  Flag ambiguous axes as gaps

Step 4: Cross-source corroboration
  For each axis with a claim: search for independent corroboration
  Apply the "trace to first-source" rule — citation chain ≠ independent

Step 5: Bias check
  Run the 7-item checklist
  Flag concerns inline, don't bury

Step 6: Confidence label & provenance write
  Assign HIGH/DEFENSIBLE/SINGLE-SOURCE/UNVERIFIED
  Persist with full provenance fields
```

---

## How Other Skills Reference This

These skills should load this methodology when active:

| Skill | Where the methodology applies |
|---|---|
| `/scout` interactive mode | Phase 1 originality gate; Phase 2 4-axis decomposition; Phase 4 bias check; Phase 5 confidence labels |
| `/scout-cowork` interactive | Same — replace OSINT-binary phase with web-native equivalents |
| `/scout-local antenna` | Pre-deep-dive triage uses originality gate + source-credibility gate |
| `/scout-agent` overnight | Apply ABI pattern detection to synthesis; bias check before write |
| `/deep-research` | 4-axis corroboration before synthesis agent gets the brief |
| `/heartwood` | Bias self-checklist becomes part of the adversarial rubric |
| `/honest-take` | Confirmation bias + strategic narrative checks are mandatory |
| `/fact-check` | 4-axis decomposition is the verification core |

A research skill is *complete* only when it implements at least: originality gate, ≥2-axis corroboration, bias check, provenance write. If a skill skips any of these, name the gap explicitly to the user.

---

## Anti-Patterns (don't do these)

- **Citation-chain laundering.** N sources citing 1 source ≠ N independent confirmations. Trace upstream.
- **Confidence inflation.** "Multiple sources confirm" when only one is original. Use first-source-count, not total-source-count.
- **Single-axis confidence.** Asserting HIGH confidence on a claim only verified along one axis (e.g., we know the place but not the time). Require ≥2 axes.
- **Survivorship-blind synthesis.** Drawing conclusions from visible cases without naming the invisible failure population.
- **Tool-biased framing.** Letting the tools you happen to have decide the question. (E.g., overweighting Twitter signals because Twitter is easy to fetch.)
- **Sudden source promotion.** Trusting a source on a new claim more than their longitudinal score allows.
- **Output without bias note.** Every synthesis needs the 2-line bias check at the end. No exceptions.

---

## Self-Audit (run before delivering any research output)

```
☐ Did I distinguish first-report from reshare for each citation?
☐ Did I trace each claim to its first-source rather than just citing intermediaries?
☐ For each load-bearing claim, do I have ≥2 axes corroborated?
☐ Did I run the 7-item bias checklist?
☐ Did I include the 🧭 bias note in the output?
☐ Did I write provenance fields (source_url, captured_at, claim_axis, confidence, corroborators, originality)?
☐ Did I name what's MISSING (gaps in coverage, axes without corroboration)?
☐ Did I label confidence honestly (HIGH/DEFENSIBLE/SINGLE-SOURCE/UNVERIFIED)?
```

If any box is unchecked, fix before delivery — or surface the unchecked box to the user and let them decide.
