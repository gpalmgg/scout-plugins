# scout-plugins

Research intelligence plugins for **Claude Cowork** and **Claude Code**.

This marketplace currently ships one plugin: **`scout`** — a portable, validation-first research toolkit that runs anywhere Claude does.

---

## What's in this marketplace

### `scout` — Portable research intelligence

Two skills bundled together:

| Skill | Purpose |
|---|---|
| **`scout-cowork`** | URL analysis, named-target research, and briefings from uploaded documents. WebFetch + parallel subagents only — no local dependencies. Three modes: `interactive` (paste URLs), `target` (research a named subject), `briefing` (synthesize from attached docs + web). |
| **`research-methodology`** | The portable discipline layer. Validation-first workflow. 4-axis corroboration (time/location/actor/action). Longitudinal source credibility. 7-item bias self-checklist (survivorship, selection, coordinated amplification, recency, confirmation, framing manipulation, strategic narrative). Activity-Based Intelligence patterns. Provenance fields. Loaded by other research skills; usable standalone. |

**Philosophy:**
- The user is NOT asking "what do these links say?" — they're asking "what's the play?"
- Three layers, always: WHAT (per-source) → SO WHAT (synthesis) → NOW WHAT (action plan)
- Synthesis must contain at least one insight that no individual source contains
- All claims trace to source. No unsourced assertions.
- Confidence labels are honest (HIGH / DEFENSIBLE / SINGLE-SOURCE / UNVERIFIED)

---

## Install

### In Claude Cowork (desktop / web)

1. Open Cowork → **Customize** → **Plugins**
2. **Add marketplace** → paste: `gpalmgg/scout-plugins`
3. Browse → **scout** → **Add plugin**

### In Claude Code (CLI)

```bash
claude plugin marketplace add gpalmgg/scout-plugins
claude plugin install scout@scout-plugins
```

---

## Usage

After install, the skills fire on triggers in any conversation:

```
/scout-cowork https://example.com/article  https://github.com/foo/bar
/scout-cowork Anthropic
/scout-cowork briefing kiron-digital

/research-methodology              # apply the discipline to whatever you're working on
verify this claim: ...             # also fires research-methodology
how confident are we about X?      # ditto
```

Or paste several URLs into a Cowork chat — `scout-cowork` will offer to triage them.

---

## What's NOT in this plugin (stays on the laptop)

`scout` (Cowork-friendly half) doesn't include:

- Antenna collectors (RSS / X / GitHub trending) — needs local Python
- OSINT binaries (subfinder, nuclei, maigret, theharvester, shodan)
- Grove / Knowledge Bank / Mycorrhiza persistence (Supabase-backed)
- Source-health tracking, autoloop triggers
- Status mode, briefings against historical KB

Those live in the laptop-only `scout-local` skill (not in this plugin) — they need a real filesystem, Python imports from `~/Projects/omni/scout/`, and a connected Supabase MCP.

A handoff JSON format (`scout-handoff.json`) lets you do research in Cowork, then import into the laptop's accumulation layer via `/scout-local import <handoff.json>`.

---

## Web-native OSINT lane

`scout-cowork` Phase 3 includes a web-native OSINT enrichment table. WebFetch hits these endpoints directly — no local binaries, no API key gymnastics:

| Target type | Sources |
|---|---|
| US public companies | EDGAR (`data.sec.gov`) |
| Any domain | crt.sh (cert transparency for subdomain enum), Wayback Machine |
| Academic | Semantic Scholar, OpenAlex, arXiv (all free, no key) |
| Code | GrepApp, Sourcegraph public search |
| News / archive | GDELT, archive.today |

Sources requiring API keys (Companies House, OpenCorporates, OpenSanctions) are documented but not wired by default — set the env var if you want them.

---

## Provenance & methodology

The `research-methodology` skill draws from:

- Maltego, *7 Practical OSINT Lessons from the Ukraine War* (2026) — the validation-first / 4-axis / bias-checklist framing
- Bellingcat investigative methods (geolocation, chronolocation, equipment ID)
- Structured analytic techniques literature (the bias checklist)
- Hand-built work from Gustaf's existing Scout signal classifier

Every claim made in the research-methodology skill traces to one of those upstream sources or to documented internal practice.

---

## Roadmap (deliberately small)

This marketplace is intentionally narrow. Every additional plugin must pass the portability test ("if Claude / current tools disappeared in 3 months, what survives?"):

- `scout-cowork` interactive — ✅ shipped
- `scout-cowork` target — ✅ shipped
- `scout-cowork` briefing — ✅ shipped
- `research-methodology` — ✅ shipped
- More collectors (corporate, academic) — live in `scout-local` (laptop), not packaged here yet
- Domain-specific lanes (legal, financial, geospatial, hiring) — added only when a real client engagement justifies it

Counter-pressure to feature creep: see the portability filter in the upstream consultancy.

---

## License

MIT — see `LICENSE`.

## Contributing / Issues

This is primarily a personal toolkit. Issues and PRs welcome but not actively solicited.

— Gustaf Palm · [@_gmpalm](https://x.com/_gmpalm) · gustaf@islands-of-coherence.com
