# 0007: The week's deep reads are drawn from the reviewer's candidates

Status: Proposed · 2026-12-21

## Context

[0006](0006-working-habits.md) set two rules about deep reads that
nothing links:

- Habit 1's Workload line: the owner deep-reads 1–2 PRs a week, and a
  deep read is one that leaves a comment or review on GitHub.
- Habit 4: a PR over about 600 lines of production code says why, and
  the reviewer marks it for the owner's deep read.

Neither says which PRs the weekly deep reads come from, or what happens
to a marked PR that isn't read. Nor does anything say what else makes a
PR a deep-read candidate, though reviewers also mark them for other
reasons.

The weekly status report for 2026-12-14 to 12-20 (Eastern) found the gap
in shrimp-fried-this-rice. The reviewer marked 17 of the owner's merged
PRs there as deep-read candidates: #219, #220, #224, #225, #228, #232,
#233, #235, #237, #238, #239, #240, #241, #242, #243, #244 and #245.

- Seven were over 600 lines of production code: #228, #232, #235, #240,
  #241, #242 and #243, at 632 to 989. (#209, 812, merged on 2026-12-14,
  before 0037 adopted the cap there, and wasn't marked.)
- Nine of the other ten were marked for habit 2's areas: outside input,
  Content-Security-Policy, rate limits and a development dashboard
  reachable from the internet (#219, #220, #224, #225, #233, #237,
  #238, #239, #244). #240 was marked both for its size and for how a
  secret shown once reaches the browser.
- #245 was marked for neither reason: it was marked because the bot
  now refuses to start on schema drift.

The owner deep-read one of them, #241, with a review comment on the
`unknown` types and a line comment on a body limit. That is within the
Workload's 1–2, but 16 candidates merged with no read and nothing
recording that they hadn't been read. Several were habit 2 changes
(#225, #238, #239, #240, #244), which are the ones a deep read is most
for. #232's body says the reviewer marked it "on the letter of the
rule" and that a read "can reasonably be skipped", which no rule allows
or forbids.

This adds to 0006 and leaves it standing.

## Decision

A deep-read candidate is a PR over about 600 lines of production code
(habit 4) or a change habit 2 covers, and the reviewer marks nothing
else as one. The week's deep reads are drawn from the candidates: habit
2's first, each group largest first. A candidate may merge without a
deep read, and the weekly status report lists the ones that did. A plan
whose PRs would give the week more than the Workload line's 2
candidates says so before the work starts, so the owner can cut thinner
or choose which to read.

**Why:** TODO(Alex)

## Consequences

- The deep-read budget stays 1–2 a week, and a candidate is never
  blocked from merging: the rule only says which PRs to spend the reads
  on, and makes the unread ones visible in the report.
- Habit 2's candidates come first, so a week with many security-relevant
  changes leaves the large but presentational ones (CSS, layout) unread.
  That is the intended trade.
- Reasons beyond these two (a startup check, as in #245) no longer make
  a candidate. The reviewer can still raise them as findings.
- The planner flags a week heavy in candidates before building. It
  can't enforce anything: the owner may still go ahead. A plan sees only
  its own PRs, so a week can still go over through several smaller
  plans or ad-hoc PRs.
- The weekly status report is a scheduled task outside this repository.
  It lists unread candidates only if its prompt asks it to; nothing here
  makes it.
- "Unread" relies on a deep read leaving a trace on GitHub (0006). A
  read done locally, without a comment or review, still counts as
  unread.
- The rule doesn't say how many unread candidates are too many; the
  report shows the count and the owner judges it.
- Revisit when: unread candidates outnumber deep reads by three to one
  two weeks running; a habit 2 candidate causes an incident after
  merging unread; or the owner changes the Workload line's deep reads.
