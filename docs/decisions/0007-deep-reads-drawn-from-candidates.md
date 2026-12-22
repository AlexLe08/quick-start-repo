# 0007: Deep-read candidates defined, and a deep read marked with a label

Status: Accepted · 2026-12-22

## Context

[0006](0006-working-habits.md) left two things about deep reads
unsettled: what counts as a candidate, and how a deep read is recorded.
Its rules:

- Habit 1's Workload line: the owner deep-reads 1–2 PRs a week.
- 0006's definition: a deep read leaves a comment or review on GitHub,
  and one without that trace goes unseen by the weekly status report.
- Habit 4: a PR over about 600 lines of production code says why, and
  the reviewer marks it for the owner's deep read.

Nothing said what else makes a PR a deep-read candidate, though
reviewers also mark them for other reasons. Nor did anything say which
candidates the weekly deep reads come from.

The weekly status report for 2026-12-14 to 12-20 (Eastern) checked this
against shrimp-fried-this-rice. The reviewer marked 17 of the owner's
merged PRs there as deep-read candidates: #219, #220, #224, #225, #228,
#232, #233, #235, #237, #238, #239, #240, #241, #242, #243, #244 and
#245.

- Seven were over 600 lines of production code: #228, #232, #235, #240,
  #241, #242 and #243, at 632 to 989. (#209, 812, merged on 2026-12-14,
  before 0037 adopted the cap there, and wasn't marked.)
- Nine of the other ten were marked for habit 2's areas: outside input,
  Content-Security-Policy, rate limits and a development dashboard
  reachable from the internet (#219, #220, #224, #225, #233, #237,
  #238, #239, #244). #240 was marked both for its size and for how a
  secret shown once reaches the browser.
- #245 was marked for neither reason, but because the bot now refuses
  to start on schema drift.

Only #241 carried a trace: a review comment on the `unknown` types and
a line comment on a body limit. The report therefore counted one deep
read and 16 candidates merged unread. On 2026-12-22 the owner said he
had deep-read every marked PR, and hadn't thought a comment was needed
as proof. So the trace rule made the report wrong about what he had
done.

The same week also shows the Workload line's 1–2 deep reads a week is
far below what the owner did: 17.

## Decision

A deep read needs no comment or review. The owner marks one by adding
the `deep-read` label to the PR, and the weekly status report counts
the labelled PRs. This supersedes the part of 0006 that required a
comment or review.

A deep-read candidate is a PR over about 600 lines of production code
(habit 4) or a change habit 2 covers, and the reviewer marks nothing
else as one. The week's deep reads are drawn from the candidates: habit
2's first, each group largest first. A candidate may merge without a
deep read, and the weekly status report lists the candidates with no
`deep-read` label. The Workload line's deep reads go from 1–2 to up to 10 a week,
and a plan whose PRs would give the week more than 10 candidates says
so before the work starts, so the owner can cut thinner or choose which
to read.

**Why:** I read every PR flagged for a deep read this week, but the report counted one, because I only commented when I had feedback. A comment written just to prove I read something is busywork, and it waters down the comments that carry real feedback. A label takes one click, even after merging, so the report can reflect what I actually did. Security-sensitive PRs still come first when I can't read everything, and I'm raising the weekly deep-read number to match how I actually work.

## Consequences

- Marking a deep read takes one click and adds no text to the PR. The
  label is the owner's own word, though: it shows that he says he read
  the PR, not what he found, as a comment would.
- The label works after the merge too, so a read done later still
  counts in that week's report if it is added before the report runs.
- Each repository needs a `deep-read` label. Labels aren't copied from
  a template, so `docs/github-setup.md` lists the command to create it
  with the other labels; existing repositories (none has it yet) need it
  created by hand.
- The weekly status report is a scheduled task outside this repository.
  It counts the label only because its prompt asks it to.
- Reasons beyond size and habit 2 (a startup check, as in #245) no
  longer make a candidate; the reviewer can still raise them as
  findings.
- Habit 2's candidates come first, so a week with many security-relevant
  changes leaves the large but presentational ones (CSS, layout) for
  last.
- The planner flags a week heavy in candidates before building. It
  can't enforce anything: the owner may still go ahead. A plan sees only
  its own PRs, so a week can still go over through several smaller
  plans or ad-hoc PRs.
- Up to 10 deep reads a week is still below the 17 the owner did this
  week, so a week like this one would trigger the planner's warning.
  Past 10, the order (habit 2's first, then the largest) says which to
  read.
- Revisit when: the owner changes the Workload line's deep reads; the
  label is forgotten often enough that the report's count misleads; or
  a habit 2 candidate causes an incident after merging without a deep
  read.
