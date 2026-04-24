# Scout-Cowork Output Quality Checklist

Run mentally before finalizing output.

## Structure
- [ ] All three layers present: WHAT (per-link cards) → SO WHAT (synthesis) → NOW WHAT (action plan)
- [ ] Phase 1 quick scan table shown before deep dives
- [ ] Phase 2 cards numbered sequentially
- [ ] Synthesis contains at least one sentence referencing 2+ links by number
- [ ] Action plan uses the 3-tier format: DO NOW / STUDY / SKIP

## Content discipline
- [ ] NO banned words in action plan: "consider", "explore", "look into", "keep an eye on", "might be worth"
- [ ] DO NOW action is a concrete command, URL, or doc — not a description
- [ ] Per-link cards ≤ 4 lines
- [ ] Total output under 800 words (excluding handoff JSON)
- [ ] REPLACE/EXTEND/COMPETE stated for at least one context item

## Cowork-specific
- [ ] No reference to local paths (`~/Projects/`, `~/.claude/logs/`)
- [ ] No assumption of local binaries (yt-dlp, gh, nuclei, whisper)
- [ ] No call to local Python modules (`signal_classifier`, `OsintCollector`, `UnifiedFindings`)
- [ ] Persistence prompt at end offers handoff to /scout-local, not direct KB writes
- [ ] Video URLs noted as "metadata only — no transcription available here"

## Honest signaling
- [ ] If all links low-signal, said so directly — no manufactured insight
- [ ] Contradictions between sources surfaced explicitly
- [ ] Hype labeled as hype with specific reason
- [ ] Novelty claims honest — if we can't verify novelty (no KB lookup in Cowork), label as "new to this conversation"
