# 0006: Four working habits, written into `AGENTS.md`

Status: Accepted · 2026-12-15; superseded in part by [0007](0007-deep-reads-drawn-from-candidates.md) (a deep read marked with a label, not a comment; up to 10 deep reads a week)

## Context

Since 2026-12-07 a weekly status report grades the owner's week against
four habits: limit active projects, model threats before building with
standard tools, write down a design's limits, and size PRs by what can
ship. The report reads the limits from a Workload line in this
repository's `AGENTS.md` and leaves out repos on a Toolset repos line,
but neither line, nor the habits, were written anywhere: the report used
its own defaults (one focus repo a week plus at most one side repo, about
8 merged PRs a day, 1–2 PRs deep-read by the owner).

The first report, for 2026-12-07 to 2026-12-14, found where those
defaults were unclear when applied:

- **Active repos.** shrimp-fried-this-rice was the focus (59 of the
  owner's PRs merged). job-huntinator had one (#21). the-portfolio-site
  (#120) and wol-character-panel (#81, #83) had only docs PRs, two of
  them the same agent-handoff rule copied from this repository's #4 on
  one afternoon (with shrimp-fried-this-rice #159). Counted as written,
  that is three side repos; nothing said whether copying a toolset
  change into a project makes it active.
- **Daily PRs.** shrimp-fried-this-rice alone merged 9, 9, 7, 10, 8, 8
  and 7 of the owner's PRs on 2026-12-07 to 12-13 (Eastern), plus a
  Dependabot PR (#130) on 12-09; nothing said whether bots' PRs count.
- **Threat models.** Six decision records accepted that week cover
  authorization, member data or outside input (0024, 0025, 0027 to 0029,
  0031, 0032 in shrimp-fried-this-rice); none has a threat model, and
  this template had no section for one.
- **Limits.** Of shrimp-fried-this-rice's records 0024 to 0032, only
  0026, 0031 and 0032 say when to revisit them; the template asked for
  "what would make it worth revisiting" only in passing.
- **PR size.** The median shrimp-fried-this-rice PR changed 567 lines;
  20 of 59 changed over 1,000 and 12 fell in 200–400. Some of that is
  tests (about half of #172) or recorded fixtures (#199, 4,851 lines,
  mostly real responses), which nothing said whether to count. Several
  changes were split into halves that ship together (#203 and #202,
  #205 and #204, #207 and #206).
  Split by kind, the 43 shrimp-fried-this-rice PRs from 2026-12-08 to
  12-14 that changed code were 47% code, 45% tests and 8% Markdown; the
  median changed 411 lines of code, and 40 of 43 changed 600 or fewer.

It sizes decision [0001](0001-small-prs-squash-only.md)'s "small PRs,
one change each" and leaves 0001 standing.

## Decision

The four habits go into `AGENTS.md` as a Working habits section, with a
Workload line and a Toolset repos line the report reads, and the
clarifications above settled: toolset copies, Dependabot and PRs from
the weekly report's feedback don't make a repo active or count toward a
day, job-huntinator joins the toolset repos, a PR's size counts production code only (at most about
600 lines; tests, docs, fixtures and lockfiles don't count), a
deep read shows on GitHub. The record template gains a Threat model
section and a Revisit when line, and the reviewer checks both.

**Why:** As part of an ongoing feedback loop I set for myself with assistance from Claude, this proposal is the result of evaluating my workweek and striving to improve myself as a senior engineer by helping enforce senior habits I may be missing from my workflow. Some of the numbers and decisions are based on findings from my Discord bot repo's development workflow. For example, agents review long diffs well, and counting tests and docs line changes would penalize well-tested work. The threat models were also absent from the work process, resulting in a few security gaps in my projects found by threat models drafted for 0034 - 0036 of the weekly report's work.

Limiting active projects and enforcing this behavior should also keep me on track with the quality of my projects. Ideally I should be focusing on one active project, though due to my current situation, I believe some repos need to be excluded from counting against this count. Tool related repos such as this, the job scraping repo, or other repos meant to assist in my employment efforts directly or tooling to be potentially used in future projects fall under this category. Currently I am set to limit myself to one active project and around eight PRs so that I can deep read the PRs as well. PRs opened as a result of feedback from the weekly scheduled tasks (such as this) should also not count against me as it would cut into my limit very easily as I reflect and refine myself each week.

## Consequences

- Projects made from the template inherit the habits; existing projects
  pick them up only when their `AGENTS.md` is updated to match. Each
  project gets its own copy of the Workload and Toolset repos lines; the
  weekly report reads quick-start-repo's, so a project shouldn't change
  its copy.
- The Workload numbers are this record's defaults, not measured limits:
  the first week ran above the daily count on three of seven days. If
  the owner wants different numbers, the Workload line is the one place
  to change them.
- The size cap is for the owner's review and each deploy, not for a
  reviewer agent, which reads long diffs: counting only production code
  keeps well-tested PRs from looking bigger than thinly tested ones.
- A deep read has to leave a trace on GitHub (a comment or review) to be
  counted; reading without one goes unseen by the report.
- A Threat model section before the first code PR adds a step to every
  security-relevant feature, and the reviewer's pass grows with it.
- Revisit when: the owner changes the Workload numbers twice, a week's
  report can't classify a repo or a PR with these rules, or the reviewer
  can't tell from a diff whether habit 2 applies.
