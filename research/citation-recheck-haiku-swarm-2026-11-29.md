# Citation re-check of the guides, 2026-11-29 (Haiku swarm, Sonnet lead)

A read-only check that each cited page or research file still says what `docs/token-use.md`, `docs/repo-layout.md`
and `README.md` claim. It is a record: do not edit it. A later check goes in a new dated file.

## How it ran

- 12 Claude Haiku 5.5 agents on the lean child instance, one per section of the guides: seven for `docs/token-use.md`,
  four for `docs/repo-layout.md`, one for `README.md`. Each opened the cited pages (web) and `research/` files, with at
  most 15 citations each.
- One Claude Sonnet 5.5 lead re-opened the guide line and the source for every claim that was not "OK", and marked it
  CONFIRMED, PARTLY or WRONG. Only claims the lead CONFIRMED were applied to the guides, in the same pull request.
- The lead reported "17 of 41" grouped non-OK Haiku claims as overturned (WRONG: the guide was fine), but its own list
  holds 16, and one of those (33 of 184) was later found to rest on a source the lead could not open (below). So 15 of
  41 stand as overturned.
- arxiv.org returned 403 to the lead, so the wording of arXiv 2611.29916, 2601.20404 and 2611.13709 rests on the Haiku
  agents' reads of the abstracts and on the earlier research files. After the lead finished, the main thread fetched
  the 2611.29916 abstract itself (see the proposals).

## Confirmed and applied

| Guide | What was wrong | Source | Change made |
|---|---|---|---|
| README.md:73, docs/token-use.md:48 | "Auto-compact after" said to be empty, present tense | docs/token-use.md "What was applied" (set to 300000 on 2026-11-24) | Past tense, with the date it was set |
| docs/token-use.md:299 | "about 20,600 fewer tokens" with no note that the same guide later corrects it | docs/token-use.md:326-328 (about 9,300 after setting 3) | Says it was measured before setting 3, about 9,300 since |
| docs/repo-layout.md:89 | Deny rules "do not stop a shell command from opening the file" (overstated) | code.claude.com/docs/en/large-codebases: Bash file commands (cat, head, grep, find) are covered when the denied path is an argument; subprocesses are not; a recursive grep or find over a parent folder still lists denied files | Reworded to say exactly that |
| docs/token-use.md:381 | Neon cache hit "stayed 90–94% up through 15 minutes" | research/multi-provider-token-use-2026-11-27.md: 1–2 min 90.1%, 2–5 min 84.5%, 5–15 min 91.6% | 84–94%, with the 2–5 minute figure |
| docs/token-use.md:358 | Grok "25 turns … 88.5%" mixes two windows | research/multi-provider-token-use-2026-11-27.md: 25 turns in 7 days; 88.5% over 36 turns all-time | Each figure names its window |
| docs/token-use.md:356, 373; README.md:112 | Compact "around 200,000–250,000" read as documented | The Antigravity compact page gives no threshold | Labelled as our choice (default) |
| docs/repo-layout.md:32 | Claude Code listed as reading `AGENTS.md`, cited to agents.md | agents.md's tool list has no Claude Code; Claude Code needs the `@AGENTS.md` import (next bullet) | Claude Code moved to "through the import below" |
| docs/repo-layout.md:22 | "runs were about 29% faster" | arXiv 2601.20404: median runtime −28.64% | "took about 29% less time" |
| docs/repo-layout.md:312 | Expo template `AGENTS.md` "(43 lines)" | The raw file in expo/expo is 41 lines on 2026-11-29 (it may have changed) | "41 lines on 2026-11-29" |
| docs/repo-layout.md:245, 298 | Next.js 531 lines in one place, 532 in another | research files say 531 and 532 | "about 530 lines" in both |
| docs/repo-layout.md:238 | "Do not add a warning beside it" read as the paper's finding | arXiv 2611.09802 tested stale, corrected and removed lines only | Labelled opinion; the paper did not test warnings |
| docs/token-use.md:267 | Mid-thread edit "$1.26 vs $0.026" with no model | platform.claude.com optimizing-for-cost page: Fable 5.1 $1.26 / $0.026; Opus 5.5 $0.50 / $0.020 | Both models named, page linked, checked date |
| README.md:98 | 8.9% → 1.5% credited to the 3-round cap alone | claude.dev/blog/solving-code-review-at-anthropic: the cap was one of four convergence changes, with diff-only re-review | Names the diff-only re-review too |
| docs/token-use.md:204 | "25,000 to 30,000 tokens lighter" with no label | research/token-use-sources-neon-round3.md:607 is the researcher's arithmetic | Labelled the researcher's estimate |
| docs/token-use.md:203 | Quote cut mid-sentence with no ellipsis | research/token-use-sources-neon-round3.md:117 | Ellipsis added |

## Partly right: proposals, not applied

These need the owner's call or a source the repo does not hold.

- **"Measured here" figures with no saved record.** The lean-trial figures (71,194 / 50,579 tokens, $0.36 / $0.22),
  setting 3 (60,436 / 51,673), lean vs full (51,673 / 42,374), 139 of 337 sessions, 25 compactions (17 by hand, 8
  automatic) and their medians, 9% and 5.3%, the one-hour cache-write replay (75.6M of 76M, $709 / $636, 117
  requests), the plugin token table, "Fable a little over half the cost", the headline 31M / 24M / $2,700, and most of
  the 70,000-token start breakdown. They come from the owner's transcripts and are not wrong, but no file in
  `research/` holds them. Proposal: one sentence under "Researched on" saying so, or save the counts as a research
  record the next time they are measured.
- docs/token-use.md:39-40, plan limits count cached content at a reduced rate, "(documented)": backed by
  support.claude.com usage-limit best practices (research/token-use-sources-neon.md:64), not by the costs page. Add
  that link.
- docs/token-use.md:299-301, "about 16,000 fewer written", "2 to 4% of the week", "smaller than compacting earlier":
  unlabelled. Label as estimate and opinion.
- docs/token-use.md:374 and :198 use the label "source" (read from source code), which is not in `AGENTS.md`'s list.
  Either add "source" to the list or relabel.
- docs/token-use.md:380, the cache cliff blamed on CLI builds 1.5.11–1.5.12: the X research ties those versions to a
  session-id bug in the same post. Soften the attribution.
- docs/token-use.md:357, Codex "28,564 → 24,727": 28,564 is a median start, 28,441 is the last session before.
  Proposal: "28,441 → 24,727 (median start before: 28,564)".
- docs/repo-layout.md:116, nested `AGENTS.md` "documented for … the Devin CLI": Devin appears in the research only as
  a tests-folder example. Drop it or open Devin's page.
- The memory note-taker "about 1,900 requests" (docs/token-use.md, habits) and "~980" (docs/token-use.md:405) count
  different things (Haiku requests against tool calls). Say what each counts.
- README.md:5, "researched on 2026-11-24", while the README includes 2026-11-27 and 2026-11-28 work.
- Habit 6, "a parent at 400,000 tokens pays that on every wake": an example, unlabelled.
- docs/repo-layout.md:278, dependency rules "stayed broken": the arXiv 2611.29916 abstract (fetched by the main thread
  on 2026-11-29) says "nearly all stayed broken". The research file (repo-layout-sources-neon-round3.md:101) agrees with
  the guide. Proposal: "nearly all stayed broken". Not applied, because the lead did not confirm it.
- Lead question, answered: docs/repo-layout.md:34-36 (Claude Code reads `AGENTS.md` by itself only when no `CLAUDE.md`
  exists). The main thread opened code.claude.com/docs/en/memory on 2026-11-29, and it backs the line. It does not
  clash with the edit at :32, which says Claude Code reads `AGENTS.md` through the import in this setup.

## Unchecked Haiku claims

The lead did not open these, so they are neither confirmed nor overturned: the ADR "see table" line; the kellegous and
JetBrains wording; the microcompact label; the label on "No published before/after on X"; `merge.renameLimit`; the
label on OpenAI's ~100-line figure; habit 1's "500 to 900 requests" and "~100k" (unlabelled, and they need the owner's
transcripts or a "default" label); "both researchers found nothing" (research/token-use-sources-neon.md:213); and the
paraphrase of `~/.claude/CLAUDE.md` at docs/token-use.md:229.

## Overturned (the guide was right)

Agent-tool subagents get a smaller prompt (code.claude.com/docs/en/sub-agents); the workflow 5-second hold and child
results appending to the parent (code.claude.com prompt-caching page); the setting 4 effort numbers (optimizing page);
`/doctor prompt-audit` 9% (claude.dev/blog/what-a-task-costs-on-opus-5-5, one 44-ticket benchmark); "under 1%" of reads
(31M ÷ 4.3B ≈ 0.7%); the Haz date; the reset note; the five CLAUDE.md pointers; the Nx label; the claudeLean 2× cache
write; 31 files / 14 modules, the 3-hour 89-file change, and "never both in one unverifiable diff" (all in
research/repo-layout-x-grok.md); "four accounts" (research/repo-layout-x-grok-round2.md:97).
