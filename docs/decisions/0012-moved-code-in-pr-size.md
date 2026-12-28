# 0012: Code moved word for word doesn't count toward a PR's size

Status: Proposed · 2026-12-28

## Context

[0006](0006-working-habits.md)'s habit 4 caps a PR at about 600 changed
lines of production code, leaving out tests, docs, lockfiles, generated
files and fixtures, and [0007](0007-deep-reads-drawn-from-candidates.md)
makes a PR over 600 a deep-read candidate. Neither says how code that
only moves between files counts. Git counts a move twice: once removed,
once added.

shrimp-fried-this-rice counted it in full. Its refactor plan
(`docs/plans/refactor-after-ffxiv-page.md`, AlexLe08/shrimp-fried-this-rice#261)
says "Moved lines count towards decision 0037's 600, so each split is
its own PR" and "Moved code counts twice, once removed and once added".
In the week of 2026-12-21 to 12-28 that gave:

- The dashboard's routes moved out of `app.ts` in five PRs on Dec 25–26
  (the plan's 2.6a to 2.6e), planned as word-for-word moves:
  [#273](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/273),
  [#274](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/274),
  [#275](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/275),
  [#276](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/276) and
  [#277](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/277).
  #275 and #276 each moved part of the same `dashboard/minecraftRoutes.ts`,
  merged about an hour apart. Each restarted the bot, so each was a
  deploy the owner approved, for no change anyone could see.
- Two of the week's seven `deep-read` labels went to moves:
  [#277](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/277)
  (1,086 counted lines, about 1,040 of them a move counted twice; the
  plan estimated 940), a candidate for its size and because it re-homed
  the tier guards of 16 `ROUTE_ACCESS` entries; and
  [#278](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/278)
  (1,130 counted, planned as "about 450 lines, all moved"), a candidate
  by size alone (its reviewer: "a low-value deep read"). The plan's
  next split, 2.10 (`LodestoneSection.tsx`, "about 700 lines, nearly all
  moved", with each form given its own component), is mostly a move and
  is marked a candidate in advance by size.
- None of #273 to #278 moved its code in a commit of its own: each
  move came with substitutions in the same commit (`requireAdmin`,
  `afresh`, `RouteDeps`, the route order). The plan asked for the move
  in one commit and the edits in another (its "Moves are word for
  word" rule), but the PRs didn't do that, so under this record they
  would still count in full.
- Two PRs their reviewers marked candidates for risk went without a
  label: [#257](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/257)
  (a write token, a third-party action and the PR title as input) and
  [#265](https://github.com/AlexLe08/shrimp-fried-this-rice/pull/265)
  (a migration on production's `bot.db`).

The weekly status report for those dates found it. The options:

| Option                                                                           | Cost                                                                                           |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **A word-for-word move in its own commit doesn't count; the edits around it do** | The reviewer has to confirm each such commit is a move; a move with edits in it counts in full |
| A move counts once (its added side only)                                         | Still splits large moves into several PRs and makes them candidates by size                    |
| Count everything, as now                                                         | The week above: one change cut into several deploys, and deep reads spent on moves             |
| Leave the count alone and let the reviewer waive a move's candidacy              | The plan still has to cut the move into PRs to stay under 600                                  |

## Decision

Code moved word for word, in a commit of its own, doesn't count toward
habit 4's 600 or habit 1's candidates by size; the edits around it do.
A move of code habit 2 covers is still a habit 2 change. The reviewer
checks that each such commit is a move with
`git show --color=always --color-moved=dimmed-zebra <sha>` (moved lines
carry the dim code `\e[2m`; without `--color=always`, output that isn't
a terminal has no colour). `AGENTS.md` (habits 1 and 4, and the
Reviewer's Working habits check) says so. Once accepted, this supersedes
0006 in part (how habit 4 counts lines), and so 0007's candidates by
size; 0006 is left as it is until then, as a proposed record isn't in
force.

**Why:** This decision is one to improve myself as a senior engineer. The rule of 600 changes is broad and needs refinement to best narrow what should really count and what should not. Moves contributing to deep reads resulted in tedium for a change that was meant to be minor refactor changes. This is a ruleset likely to continue being polished over the course of project work, and for now small gradual changes will be made to see how much this affects and improves the workflow.

## Consequences

- A file split can ship as one PR, one deploy, with one review; deep
  reads by size go to code that changed.
- The benefit needs plans to move code in one commit and make the
  substitutions in the next; this week's PRs didn't, so for them it
  would have changed nothing. It depends on the move being in its own
  commit. PRs are squash-merged
  (0001), so the check happens on the branch, before the merge;
  afterwards only the PR's commits show it.
- Limits: `--color-moved` marks blocks of at least 20 alphanumeric
  characters by default, so a short moved line shows as an edit and
  counts. A move with an edit in it (a renamed import, a changed
  signature) counts in full; the edit goes in the next commit. Nothing
  measures it automatically here; the reviewer reads the coloured diff.
- A move of a guard or a route table (`ROUTE_ACCESS`, say) can still be a
  habit 2 change, and is judged as one, not by its size.
- shrimp-fried-this-rice copies the habits in its decision 0037 and
  counts lines with `scripts/pr-size.sh`; both would need the same change
  in a PR of their own there.
- Revisit when: a moved block hides an edit that a review misses; the
  owner wants moves counted again; or a project gets a size script that
  can leave moves out by itself.
