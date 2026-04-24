---
name: scout-cowork
description: "Portable research intelligence for Claude Cowork — WHAT / SO WHAT / NOW WHAT analysis on URLs, named targets, or uploaded documents. No local dependencies. 3 modes: interactive (URLs), target (named subject), briefing (from attached/uploaded context)."
when_to_use: "In Cowork when user pastes links, dumps tabs, asks to scout/research something, or wants a briefing from documents they've uploaded. Use this INSTEAD of /scout in Cowork — /scout relies on local filesystem and binaries that aren't available there."
model: sonnet
effort: high
allowed-tools:
  - Read
  - Write
  - Edit
  - WebFetch
  - WebSearch
  - Agent
hide-from-slash-command-tool: "false"
triggers:
  - "scout cowork"
  - "research this"
  - "check this out"
  - "check these out"
  - "what is this"
  - "what are these"
  - "tab dump"
  - "triage my tabs"
  - "briefing for"
---

# Scout Cowork — Portable Research Intelligence

The Cowork-optimized twin of `/scout`. Same WHAT / SO WHAT / NOW WHAT philosophy, but stripped of every dependency that only exists on Gustaf's laptop (antenna collectors, Grove/KB writes, OSINT binaries, signal graph, browser_scout, yt-dlp, gh CLI).

**What this means in practice:**
- Input is what the user gives you right now: URLs, a named target, or pasted/uploaded content
- Research happens via WebFetch + WebSearch + parallel subagents
- Persistence is via the Claude Project's memory/files, not the local filesystem
- No OSINT tool runs — but you CAN perform "open OSINT" via web search (corporate filings, patents, archives) since those are web-native

**Input:** `$ARGUMENTS` — one or more URLs, a named target, or no arguments (prompts user for what to research)

---

## Mode Detection

| Invocation | Mode | File to Load |
|---|---|---|
| `/scout-cowork <URLs>` | Interactive — analyze provided URLs | `modes/interactive.md` |
| `/scout-cowork <target>` (name, not a URL) | Target — web-research a named subject | `modes/target.md` |
| `/scout-cowork briefing <subject>` | Briefing — synthesize from uploaded docs + web | `modes/briefing.md` |
| `/scout-cowork` (no args) | Prompt user: URLs, target name, or briefing? | inline |

**Modifier flags** (interactive mode):
- `refresh` — re-fetch all URLs (no meaningful cache in Cowork, mostly a no-op but kept for parity)
- `deep` — promote ALL URLs to Phase 2 regardless of signal
- `quick` — skip Phase 2, synthesize from Phase 1 only

---

## Execution Workflow

1. **Load the methodology layer first.** Invoke `/research-methodology` (or read `~/.claude/skills/research-methodology/SKILL.md`) — its 4-axis corroboration, longitudinal source scoring, and 7-item bias checklist apply to every output below.
2. Parse invocation to determine mode
3. Load the mode file and follow it exactly
4. Apply the Core Philosophy below to every output
5. Before Phase 2 output, read `instructions/analysis-prompt.md` for the output template
6. After delivering output, run the methodology self-audit + check `eval/checklist.md`

---

## File Map

| Need | Load |
|---|---|
| Analyze specific URLs | `modes/interactive.md` |
| Research a named target | `modes/target.md` |
| Briefing from uploaded context | `modes/briefing.md` |
| Output format template | `instructions/analysis-prompt.md` |
| Quality checks | `eval/checklist.md` |

---

## Core Philosophy

The user is NOT asking "what do these links say?" They're asking: **"I found these things. What's the play?"**

Three layers, always:
1. **WHAT** — Per-source analysis
2. **SO WHAT** — Cross-source synthesis
3. **NOW WHAT** — Strategic action proposals

Never deliver layer 1 without layers 2 and 3. That's just a search engine.

---

## Differences From `/scout` (local)

| Scout (local) | Scout-Cowork |
|---|---|
| Antenna collectors run local Python | ❌ removed — no `/scout-cowork` with no args except interactive prompt |
| OSINT via subfinder/nuclei/maigret/shodan binaries | ⚠️ replaced with **web-native OSINT**: SEC/EDGAR, Companies House, crt.sh (web-fetchable), Wayback, GitHub search |
| Grove/KB/Mycorrhiza Supabase writes | ❌ removed — output lives in the conversation; user can save to Project files |
| BrowserScout (Playwright) | ❌ removed — rely on WebFetch |
| yt-dlp + whisper-cli for video | ❌ removed — note video presence, but transcription needs local tools |
| `gh` CLI for GitHub data | ⚠️ replaced with WebFetch against `github.com` + `api.github.com` public endpoints |
| signal_classifier + signal_graph + RBI events | ❌ removed — no persistent signal accumulation in Cowork session |
| `claude --print` briefing | ⚠️ replaced with in-session synthesis from uploaded docs |
| Local memory files at `~/.claude/projects/*/memory/` | ⚠️ replaced with Claude Project memory / conversation context |

---

## When to Use This vs `/scout-local`

- **scout-cowork:** You're in Cowork. You have URLs or a target. You want analysis NOW.
- **scout-local:** You're on your laptop. You want antenna collection, OSINT tool runs against a domain, Supabase-backed briefings, or status/health checks. These need local binaries and filesystem.
- **Original `/scout`:** Kept for backwards compat until both twins prove themselves. Use on laptop if you want the full end-to-end local pipeline.
