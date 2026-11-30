# Project Ledger — decisions, findings, retired framings

**This is the single register.** If you want to know what was decided, what is open, or what has
already been settled and must not be re-litigated, it is here. Newest first.

**Read this before proposing anything that sounds new.** A large fraction of the entries below are
questions that were already asked and answered — sometimes answered wrongly first, then corrected.
Re-opening one costs more than reading it.

This file is an instance of the **Lore** pattern (git commit messages as a structured knowledge
protocol for AI coding agents — arXiv:2603.15566). The commit trailer is the atomic unit of
institutional knowledge; this file is the pre-digested read surface over those trailers.

---

## How to use this file

**Finding things.** Grep it. Every entry is one greppable block; the terms you would naturally
search for appear in the entry bodies deliberately.

```bash
grep -A4 '^## F-'       LEDGER.md   # all findings
grep -A4 '· OPEN ·'     LEDGER.md   # everything still open
grep -A4 '· retired ·'  LEDGER.md   # do not re-propose these
grep -B1 -A4 '<topic>'  LEDGER.md   # everything about one topic
```

**Three levels of a decision.** A decision is captured at up to three levels, each for a different
reader, and the levels must agree:

| Level | Where | Reader | What it holds |
|---|---|---|---|
| 1. Fact | **this file**, via the `Decision:` trailer of the commit that enacted it | future sessions, the injected digest | one sentence, status, evidence pointer |
| 2. Reasoning | the **body of the commit** that carried the trailer, and **`DECISIONS.md`** when it needs more room — append-only, every section dated | you, collaborators | what was decided (quoting level 1), why — the numbers and the `F-`/`D-` ids, what was rejected and why, where it lives, what validation is still pending |
| 3. Audience | *only if this repo has an audience surface* — a deck script, a paper, the README's claims. `.claude/ledger.conf` names it under `AUDIENCE_SURFACE=` | that audience | the current state. Updated **on request**; nothing rebuilds it automatically, and it never rewrites history |

The order is fixed: the trailer goes on the commit → the post-commit hook writes level 1 → `ledger-sync.sh`
appends the dated fact to level 2's log → a human writes the reasoning above it. Level 3 moves only when
you ask for it.

A decision that exists at level 1 only is a verdict with no argument behind it. A decision that exists at
level 2 only is invisible to every future session. Both are incomplete.

**Level 2 is append-only and keeps its history.** A superseded decision is never deleted and never
edited: it gains a `**Superseded by:** <section / ledger id> · <date>` line, and the section that
replaces it opens with `**Supersedes:** …`. The corrections *are* the record.

**Entry format.** The header line is machine-parsed — keep it exact.

```
## <ID> · <STATUS> · <type> · <area|-> · <date>
<one or two lines of what and why>
→ <file:line evidence> · <pointer or closes-with>
```

| Field | Values |
|---|---|
| `ID` | `D-` decision · `F-` finding · `A-` action · `R-` retired framing · `N-` note/thought, then 7 hex: a content hash of the entry text (`F-3fa9c1e`), so the same entry gets the same id on every clone and branch — never a counter. Older sequential ids (`F-014`) stay valid and are never renumbered. |
| `STATUS` | `OPEN` (something to resolve) · `CLOSED` (resolved; for a decision: settled and in force) · `SUPERSEDED` (replaced — see its `⤳` line) · `STANDING` (a settled fact, a retired framing, a note) |
| `type` | `decision` · `finding` · `action` · `retired` · `note` · `thought` |
| `area` | a short workstream / component tag, or `-` if it belongs to none |
| `date` | `YYYY-MM-DD`, optionally suffixed `(recorded)`, `(from <sha>)` or `(backfilled)` |

**Date honesty.** A date is only ever one of:
- **bare** — the entry was written on that date, live.
- **`(recorded)`** — transcribed from a doc that already carried that date.
- **`(from <sha>)`** — recovered via `git log -S`, i.e. the commit that introduced the claim.
- **`(backfilled)`** — reconstructed with no better evidence; treat the date as approximate.

Never write an undecorated date onto a backfilled entry. Inventing a tidy history is the exact
failure this file exists to prevent.

**Nothing is ever deleted.** Status changes; git holds the history.

---

## How entries get here

Three capture paths, all cheap:

1. **Commit trailers.** Every commit carries one (the `commit-msg` gate checks);
   `.claude/hooks/ledger-sync.sh` reads `git log` and records any it has not seen. Vocabulary:
   ```
   Decision:   <one line>              a settled choice               -> D-…, CLOSED (in force)
   Finding:    <one line>              a settled fact / result        -> F-…, STANDING
   Opens:      <one line>              an open problem or question    -> F-…, OPEN
   Fixed:      <one line>              found and resolved right here  -> F-…, CLOSED
   Action:     <one line>              a to-do                        -> A-…, OPEN
   Closes:     F-3fa9c1e               resolves an open item or a finding -> CLOSED (a decision,
                                       retired framing or note: Supersedes: it instead)
   Retires:    <the framing>           an approach that is now dead   -> R-…, STANDING
   Supersedes: D-8b1e0d2               with a Decision: — marks the old one SUPERSEDED
   Refs:       F-3fa9c1e, D-004        relates this commit to existing entries (backlink)
   Due:        2026-10-15              modifier: a date the open item must be resolved by
   Owner:      sam                     modifier: who holds it
   Area:       hiring                  modifier: the workstream (default: the directory touched)
   Pin:        yes                     modifier: keep it in the session digest while in force
   Date:       2026-09-14              modifier: decided earlier -> `(recorded <commit date>)`
   ```
   Modifiers and Lore trailers (`Rejected:`, `Directive:`, `Constraint:`) belong to the entry
   trailer directly above them and are recorded into its body.
   **A decision that changes no file** — a direction, a priority, a call made in a meeting — is an
   empty commit: `git commit --allow-empty --only -m "decide: <subject>" -m "Decision: <one line>"`.
   It is dated, attributed, and in the log like any other.
   `.githooks/commit-msg` **rejects** a commit whose last paragraph carries none of these. The
   explicit opt-out is `Ledger: none — <reason, 3+ words>`; the escape hatch is
   `git commit --no-verify`. Merges, reverts, `fixup!`/`squash!`, `[bot]` authors and
   `EXEMPT_SUBJECTS` are exempt. `.githooks/post-commit` then syncs and commits this file itself.
2. **Checkpoint proposals.** At the end of a work chunk Claude says *"recording these: …"*; you
   approve, edit or decline.
3. **"note that …"** in chat → appended immediately as a `note` or `thought`. A thought is typed as
   a thought so it is visibly not a decision.

A digest of `OPEN` items and recent decisions is injected automatically at session start and after
compaction by `.claude/hooks/digest.sh` — so a cold session already knows this, without searching.

**Machines and branches.** Trailer-born entries are re-derived from git history on every clone
(from `SYNC_FROM` in `.claude/ledger.conf`) — there is no per-machine bookmark, so every clone
derives the same entries. Two branches or two machines inserting entries at once are merged
entry-wise by `.claude/hooks/ledger-merge.py` (`.gitattributes: merge=ledger`): no conflict,
`CLOSED` beats `OPEN`, and nothing is dropped. **Never delete an entry** — the next sync would
restore a trailer-born one. Mark it `SUPERSEDED` instead.

---

# Entries

<!-- newest first; ledger-sync.sh inserts directly below this marker -->
<!-- ENTRIES_START -->

## F-fcb25ef · CLOSED · finding · - · 2026-11-30
the capture log rounded timestamps up, so a record committed just after a message could read as before the session began
→ commit b3963a8

## D-6c15baf · CLOSED · decision · - · 2026-11-30
review findings on the capture nudge are fixed unless the failure needs a rare race or a session more than 2000 commits old — the cost of locking exceeds a duplicate line in a per-clone log
→ commit 81438dc

## F-803d37e · CLOSED · finding · - · 2026-11-30
a resumed session kept its old audit, and uncountable messages left a live session looking ended
→ commit 81438dc

## F-bb014eb · CLOSED · finding · - · 2026-11-26
the capture report's audit skipped sessions with transcripts over 5 MB, the longest and most decision-heavy ones, because it shared the digest's size cap
→ commit 2240c58

## D-2ec0a01 · CLOSED · decision · - · 2026-11-26
template v12 ships the capture nudge in measure mode; it is switched to nudge only at a tidy, from the report's numbers
→ commit 568ca77

## D-812807d · CLOSED · decision · docs/superpowers · 2026-11-24
the capture nudge is implemented natively in this session as seven test-first tasks, one commit each, all in _ledger_parse.py beside the recall code, and is not pushed until the owner says so
→ commit 32740d1

## D-a9e7ae1 · CLOSED · decision · docs/superpowers · 2026-11-24
capture is a message-scoring hook plus a lazy post-session transcript audit, both silent and measuring by default; the nudge is switched on at tidy only when sessions with decision-like exchanges mostly had no record commit
→ commit 9926f74
↔ 32740d1 docs: implementation plan for the capture nudge, approved
↔ 1552874 feat: capture scoring — cue lexicon, settings, countable messages
↔ 7e696ef feat: the capture hook, silent by default (template v12)
↔ 3f001c2 feat: capture coverage — did a record commit follow
↔ d457562 feat: capture audit — read ended sessions for what the message hook misses
↔ 2dfeea9 feat: the tidy report says how often decisions went unrecorded
↔ 91dfe11 feat: the next session's digest says when decisions slipped past
↔ 568ca77 chore: template v12 — the capture nudge, measuring
↔ 2240c58 fix: the tidy's capture audit reads long sessions

## D-a6a9756 · CLOSED · decision · docs/superpowers · 2026-11-24
the post-session audit runs from the digest and from tidy over ended sessions, not from a SessionEnd hook, which cannot show anything and does not run when a terminal is killed
· Rejected: a model judging every turn | a model call per prompt, and it hands the judgment to the layer that is supposed to be missing these
→ commit 9926f74

## F-af3aa2a · CLOSED · finding · tests · 2026-11-18
tidy-report row check was a timing-dependent CI failure on ubuntu (SIGPIPE under pipefail once the v11 report outgrew one grep buffer)
→ commit d514003

## D-2f36a87 · CLOSED · decision · - · 2026-11-02
the tidy report prints each entry as a full plain sentence with its id last, shipped as template v11 so repos pick it up by upgrading
→ commit b6917e8

## D-956a8be · CLOSED · decision · commands · 2026-11-02
a tidy batch is written in plain standalone sentences with the id in the last column, not id-first truncated lines
→ commit 471e16a

## F-3be6eb2 · CLOSED · finding · commands · 2026-11-02
tidy-report's row layout (_ledger_parse.py, tidy_report) still prints id first and truncates the text; it should print a full plain sentence first and the id last (template change, tests, version bump, upgrade of installed repos)
→ commit 471e16a
✓ closed by b6917e8 feat: the tidy report is written in plain words, ids last (template v11)

## D-37e051c · CLOSED · decision · - · 2026-10-02
the public write-up is docs/why-i-built-it.md, in Ben's own words and linked from the README; the launch posts (LinkedIn, Show HN, r/ClaudeAI, the Claude Developers Discord, X, a note to the Lore author) link to it and are kept outside the repository
· Rejected: publishing the long "what broke" field report | its content is already in the README, the changelog, the Lore comparison and the evidence report
→ commit 51501b0

## F-ad106de · CLOSED · finding · - · 2026-10-02
the v9 sync wrote a superseded decision's back-link into the first section that merely mentioned its id, so another decision's section read as replaced
→ commit 2342ec5

## D-1c2adde · CLOSED · decision · - · 2026-10-02
when the sync applies a Supersedes: to a decision, it appends a written-once **Superseded by:** back-link to the section that records that decision — one that quotes its ledger line, has its id in the heading or a Decided label, or pairs the id with its sha — never to a section that only mentions the id; the tidy report lists superseded decisions whose recording section has none
· Rejected: matching a section by the id anywhere in its text | in a real record 12 of 16 id-only matches were mentions inside other decisions' sections
· Rejected: writing on a weak match and leaving the tidy to catch mistakes | the line is auto-committed into an append-only record, so a wrong one stands as a false statement until someone notices
→ commit 2342ec5

## D-86bdfd2 · SUPERSEDED · decision · - · 2026-10-01
when the sync applies a Supersedes: to a decision, it appends a "**Superseded by:** <successor> (<date>, <sha>) — <its text>" back-link to that decision's prose section in the decisions record (found by id token or quoted ledger line, written once), and the tidy report lists superseded decisions whose section has none
→ commit 90690bf
⤳ superseded by D-1c2adde in 2342ec5 fix: a back-link only lands in the section that records the decision (template v10)

## F-a133988 · CLOSED · finding · - · 2026-10-01
templates/ledger.conf carried template stamp 6, so the skill reported shipping v6 and repos at v6 or v7 were never offered the v7/v8 upgrade
→ commit 90690bf

## D-e7010bd · CLOSED · decision · - · 2026-09-30
the licence's copyright holder is Ben Efron
→ commit 6411ffd

## D-17260e7 · CLOSED · decision · evidence · 2026-09-29
the commit gate logs every refusal for a re-proposed retired or rejected approach or a restated entry, and each tidy reports the count with the dead ends recall surfaced and Claude cited
→ commit c65edec

## F-ed5dba4 · STANDING · finding · evidence · 2026-09-29
in four repositories to 2026-09-29, git history shows no re-litigation: two unlinked near-duplicate pairs among about 700 entries (neither a re-discovery), no decision revised back, no reopened entry, no revert
→ commit c65edec

## D-17ae6df · CLOSED · decision · - · 2026-09-29
template v7 ships as release v7.0.0: UTF-8 on every platform, and the evidence report
→ commit 0dddc25

## F-a53793f · STANDING · finding · - · 2026-09-29
across four repositories on 2026-09-29, 705 entries, 168 items closed by commits (56 after a week or more open), 161 Supersedes/Refs trailers and 394 files citing entry ids; first tidies cut open lists 85 to 5, 19 to 5, 17 to 0 and 41 to 24
→ commit 53b3576

## D-4a63728 · CLOSED · decision · platform · 2026-09-29
every hook reads git output, stdin and stdout as UTF-8 on every platform, whatever the system code page
→ commit 72aed6b

## F-f55e38a · CLOSED · finding · platform · 2026-09-29
on Windows the merge driver and the sync decoded git output with the system code page and wrote mojibake into the ledger, which also split one entry into two ids
→ commit 72aed6b

## D-afe8b13 · CLOSED · decision · - · 2026-09-24
template v6 ships as release v6.0.0: the Windows fixes (hooks through bash, upgrade commits that keep the executable bit, LF writes)
→ commit 67879bb
↔ 0dddc25 docs(changelog): v7

## D-8db1c00 · CLOSED · decision · platform · 2026-09-24
every ledger hook runs through bash, never by its executable bit, and every file the tool writes uses Unix line endings on every platform
→ commit e5fe0dd
↔ 72aed6b fix: UTF-8 on every platform — no more mojibake in a ledger merged on Windows

## F-10dae2b · CLOSED · finding · platform · 2026-09-24
hook scripts committed from a Windows checkout lost their executable bit, and on macOS and Linux clones the shim, the settings hooks and the digest skipped them silently, so there was no commit gate, sync or recall
→ commit e5fe0dd

## F-8d550a5 · CLOSED · finding · platform · 2026-09-24
on Windows the merge driver and the sync wrote the ledger with CRLF line endings, so the next sync on another platform rewrote every line
→ commit e5fe0dd

## F-4063b5f · STANDING · finding · platform · 2026-09-24
the two repositories worked from a Windows lab PC ran the v1 digest and sync through September, and on 2026-09-24 the v5 upgrade, a merge through the ledger merge driver and the post-commit sync
→ commit e5fe0dd

## D-216a12f · CLOSED · decision · - · 2026-09-24
template v5 ships as release v5.0.0: prompt-time recall calibrated at tidy, ledger search, and Closes: by entry type
→ commit 4de35d5

## F-143f5b9 · CLOSED · finding · - · 2026-09-24
a Closes: that skipped the gate was reported by the sync on every later commit; it now leaves a · not closed by line on the entry and is reported once
→ commit c9bb852

## F-3e7890b · CLOSED · finding · - · 2026-09-24
the tidy report re-raised, at every tidy, a finding put back to STANDING by hand after a close, and any entry a tidy had kept
→ commit c9bb852

## D-7269818 · CLOSED · decision · - · 2026-09-24
a Closes: trailer resolves an open item or a finding, including one recorded as a fact; a decision, a retired framing or a note is never closed — the gate refuses it and points to Supersedes: or Refs:
· Rejected: Closes: flips every STANDING entry to CLOSED | closing a retired framing would drop it from the do-not-re-propose list without the Decision + Supersedes that D-be290b3 requires
· Rejected: the gate refuses Closes: on any STANDING entry | a fixed problem recorded as Finding: would have no honest path; Supersedes says replaced, not resolved
→ commit d1d6187
↔ c9bb852 fix: a refused Closes: is reported once; the tidy leaves a re-opened finding alone
↔ 4de35d5 docs(changelog): v5

## D-add0c44 · CLOSED · decision · recall · 2026-09-24
each message the user types is matched against the whole ledger, and up to three entries the session digest did not show are put in front of Claude when they score at least RECALL_MIN (2.0)
→ commit 58f67cc
↔ 9bcbadc docs(decisions): the sha of D-add0c44
↔ 4de35d5 docs(changelog): v5
↔ 53b3576 docs: evidence of the ledger at work in four repositories
↔ c65edec feat: count the re-proposals the ledger catches; the evidence report's assessment

## D-f4db0bf · CLOSED · decision · recall · 2026-09-24
the recall threshold is recalibrated at /ledger-tidy from whether recalled ids were cited, in steps of 0.25 between 1.5 and 3.5 once 30 recalls are logged, and the change is committed to ledger.conf
→ commit 58f67cc

## F-e4cc657 · STANDING · finding · recall · 2026-09-24
replayed on 167 real messages, recall at RECALL_MIN 2.0 fired on 13% of them and a blind judge rated 81% of what it showed relevant; long pasted reports produced most of the noise
· Rejected: a plan-time ledger check on ExitPlanMode | in 19 real plans every strong hit was already cited by the plan
→ commit 58f67cc

## F-e118b73 · CLOSED · finding · recall · 2026-09-24
a Closes: trailer on a STANDING finding adds a closed line but leaves the entry STANDING, so the digest keeps showing a fact the user closed
→ commit 58f67cc
✓ closed by d1d6187 fix: Closes: closes a STANDING finding, never a decision, retired framing or note

## D-14aa29c · CLOSED · decision · cli · 2026-09-24
`ledger search <words>` ranks every ledger entry, including retired and superseded ones, by BM25 over its text and annotations
→ commit f082dda

## D-a188554 · CLOSED · decision · - · 2026-09-23
the commit gate's rejection message shows three examples and the opt-out and says Claude normally writes them; the full vocabulary lives at the top of the ledger
→ commit ce6e809

## F-651f5ce · STANDING · finding · - · 2026-09-23
vhs 0.12 silently writes no GIF or MP4 with ffmpeg 9; its frame output works, and ffmpeg assembles the GIF from those frames
→ commit ce6e809

## D-c7d8c48 · CLOSED · decision · - · 2026-09-23
the README leads with the workflow the user sees (Claude proposes one-line records and writes them into its commits; the user approves) and keeps the vocabulary and internals as reference
→ commit aaa8b3c

## D-0300a8f · CLOSED · decision · - · 2026-09-23
each commit's Directive/Constraint/Rejected trailers become Claude Code path rules in a gitignored .claude/rules/ledger/, regenerated at session start and after each commit
→ commit aaa8b3c

## F-0ec7cdf · STANDING · finding · - · 2026-09-23
Claude Code loads path-scoped rules from a gitignored .claude/rules/ subdirectory when it reads a matching file (checked with a headless run)
→ commit aaa8b3c

## D-b33dc3f · CLOSED · decision · - · 2026-09-23
.claude/hooks/ledger is the query side for any agent or person: context, directives, constraints, rejected, open, decisions, retired, stale, validate
→ commit aaa8b3c

## D-be290b3 · CLOSED · decision · - · 2026-09-23
the commit gate refuses a Decision that re-adopts a rejected alternative or a retired framing unless the commit supersedes it
· Rejected: an interactive commit builder like the paper's lore commit | Claude writes the message, and /ledger-note covers records without code
· Rejected: requiring the subject line to state intent, as Lore does | it clashes with Conventional Commits, which most repos already follow
→ commit aaa8b3c
↔ d1d6187 fix: Closes: closes a STANDING finding, never a decision, retired framing or note

## F-4e76afb · CLOSED · finding · bin · 2026-09-23
/ledger-status left v1-v2 repos out of the 'Behind template' list and padded it with blank lines
→ commit 18747db

## D-30f0af3 · CLOSED · decision · - · 2026-09-23
the session digest reports ledger records not shared or not seen (unpushed, not pulled, other branches and worktrees, other machines), from local refs only, never the network
→ commit 566a218

## D-dd97495 · CLOSED · decision · - · 2026-09-23
each machine writes its own status file into the private index, so machine names never enter a repository and two machines never conflict on it
→ commit 566a218

## D-245a95d · CLOSED · decision · - · 2026-09-23
branch and machine state is a precondition on a tidy (merge or pull first), not a trigger for one
· Directive: the skill never pushes, pulls or merges on its own when it reports unshared records; it offers
→ commit 566a218

## D-3d57516 · CLOSED · decision · - · 2026-09-23
the commit gate rejects a new entry that reads like a live one unless the commit Refs: or Supersedes: it; a Tidy: commit is exempt
→ commit b089e4f

## D-0e09e0e · CLOSED · decision · - · 2026-09-23
an open item mirroring another register's item is proposed for closing only when every item it cites is closed there
→ commit b089e4f

## F-b801e74 · CLOSED · finding · - · 2026-09-23
an open list over the digest cap re-triggered "tidy due" immediately after a tidy that had just reviewed it
→ commit b089e4f

## F-4e56fa1 · CLOSED · finding · - · 2026-09-23
the stale-rule check flagged rules that cite a closed finding on purpose, as a settled do-not-re-raise warning
→ commit fb3c9e8

## F-c4d9d50 · CLOSED · finding · - · 2026-09-23
in a git worktree every commit was a silent no-op for the ledger (GIT_DIR exported to hooks made the repo root resolve to .claude/hooks)
→ commit fc9d6cc

## D-ff761da · CLOSED · decision · - · 2026-09-23
post-merge only reports what a merge brought in; the next commit records it, because git still holds the merge state while post-merge runs
→ commit fc9d6cc

## D-0c2f6ea · CLOSED · decision · - · 2026-09-23
EXTERNAL_IDS names id prefixes of another register; the gate accepts them without a ledger entry and the sync keeps them as a pointer on the entry
→ commit fc9d6cc

## D-d55748a · CLOSED · decision · - · 2026-09-23
a tidy is suggested when the volume of work since the last Tidy: commit (entries + 3 x merges + commits / 5) passes TIDY_VOLUME over TIDY_MIN_DAYS days, or three times it in any span
→ commit 0025af7

## D-b8771f2 · CLOSED · decision · - · 2026-09-23
a tidy never deletes an entry; it compresses what is live, and there is no archive file
· Rejected: an archive file for dead entries | the sync's dedup, grep and the merge driver would all have to read two files
→ commit 0025af7

## D-f72c287 · CLOSED · decision · - · 2026-09-23
new entries are inserted by date, above the first entry dated on or before them; existing order is never rewritten
→ commit 0025af7

## D-4ceef34 · CLOSED · decision · - · 2026-09-23
Supersedes: <old> by <new> folds a duplicate into the entry that survives it
→ commit 0025af7

## F-266bd4e · CLOSED · finding · - · 2026-09-23
every session start rewrote a dashboard block's timestamp, so the index got a commit each time
→ commit 0025af7

## F-82b00ec · STANDING · finding · - · 2026-09-23
about half of a research repo's 79 decisions were not about code (method, paper scope, slides, documentation) and were captured because they travelled with committed docs
→ commit 0025af7

## F-a9eadb5 · CLOSED · finding · - · 2026-09-23
the sync appended table rows into a decisions log kept as dotted lines
→ commit 8d1b1f8

## F-03d4225 · CLOSED · finding · - · 2026-09-23
install.sh --upgrade committed whatever the user already had staged along with the upgrade
→ commit 977a250

## D-a7ab56f · CLOSED · decision · - · 2026-09-23
entry ids are content hashes of the entry text; legacy sequential ids stay valid and are never renumbered
· Rejected: re-keying colliding sequential ids at merge time | a Closes: written on the branch then points at the wrong entry
→ commit 9d9fbe4

## D-fdde1b7 · CLOSED · decision · - · 2026-09-23
the ledger is re-derived from git log since a committed SYNC_FROM floor on every run; there is no per-machine sync state
· Rejected: a gitignored per-machine bookmark | two clones of one repo derive different ledgers
→ commit 9d9fbe4

## D-74f6221 · CLOSED · decision · - · 2026-09-23
LEDGER.md and the DECISIONS.md log merge entry-wise through a git merge driver (merge=ledger), never textually
→ commit 9d9fbe4

## D-38e1459 · CLOSED · decision · - · 2026-09-23
the commit gate is a git commit-msg hook that calls the sync's own trailer reader, so the gate and the sync cannot disagree
→ commit 9d9fbe4

## D-3c1386a · CLOSED · decision · - · 2026-09-23
Finding: records a settled fact (STANDING); only Opens: and Action: create open items
→ commit 9d9fbe4
↔ d1d6187 fix: Closes: closes a STANDING finding, never a decision, retired framing or note

## D-6452a38 · CLOSED · decision · - · 2026-09-23
committed git hooks are activated as per-clone shims in the hooks dir that keep existing hooks; core.hooksPath is never set
→ commit 9d9fbe4

## D-6741609 · CLOSED · decision · - · 2026-09-23
reading the ledger never writes the working tree; only the post-commit hook writes it, and it commits what it writes
→ commit 9d9fbe4

## D-9e6cd0d · CLOSED · decision · - · 2026-09-23
headless sessions (claude -p, SDK scripts) get no digest and run no sync
→ commit 9d9fbe4

## D-0700721 · CLOSED · decision · - · 2026-09-23
a decision with no file change is recorded as an empty commit carrying the trailer, made when the decision is approved
→ commit 9d9fbe4

## D-a927d9e · CLOSED · decision · - · 2026-09-23
the tool ships as a plain skill cloned into ~/.claude/skills/living-ledger, not as a plugin
· Rejected: a Claude Code plugin | its install path changes with every version and its commands are namespaced
→ commit 9d9fbe4

## D-3a1441e · CLOSED · decision · - · 2026-09-23
the tool repository holds no user data; each user's cross-repo index is their own private repository
→ commit 9d9fbe4

## R-1f02f23 · STANDING · retired · - · 2026-09-23
a PreToolUse Bash hook as the commit gate — it sees only Claude's commits and has to parse shell to find the message
→ commit 9d9fbe4

## R-d027735 · STANDING · retired · - · 2026-09-23
core.hooksPath=.githooks to activate the committed git hooks — it switches off every hook in .git/hooks, Git LFS included
→ commit 9d9fbe4

## R-f047556 · STANDING · retired · - · 2026-09-23
sequential max+1 entry ids
→ commit 9d9fbe4

## F-5eb5445 · OPEN · finding · - · 2026-09-23
capture still needs a commit — a decision nobody states in a session never reaches the ledger
→ commit 9d9fbe4
· tidied 2026-11-18: kept — still true; the skill's trigger phrases and the global empty-commit rule reduce it but nothing enforces it
↔ 9926f74 docs: design for the capture nudge, approved
↔ 568ca77 chore: template v12 — the capture nudge, measuring
