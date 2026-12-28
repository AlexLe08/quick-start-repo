# 0010: The reviewer on a cheaper model, the strongest for deep-read candidates

Status: Accepted · 2026-12-27

## Context

The reviewer ran on the model of the session that started it
(`model: inherit` in `.claude/agents/reviewer.md`). Since
[0009](0009-file-comments-then-review-on-the-open-pr.md) it reviews
every PR once it opens, so it's the main token cost of a PR's review.
In shrimp-fried-this-rice, its runs on Opus on 2026-12-26 used about
45k, 52k and 68k tokens (its #280 and #282, and this repo's #8). Most of
a run is fixed: reading `AGENTS.md`, the records it needs, the diff, and
`scripts/check.sh`'s summary.

shrimp-fried-this-rice settled this in its decision 0045
(AlexLe08/shrimp-fried-this-rice#283, accepted 2026-12-27), and the
owner asked for the same here, so projects made from the template start
with it. The template already defines the PRs that need the closest
look: a deep-read candidate is a PR over about 600 lines of production
code or one habit 2 covers (`AGENTS.md`, Working habits, habit 1;
[decision 0007](0007-deep-reads-drawn-from-candidates.md)).

| Option                                                                                                                             | Cost                                                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **A cheaper model by default, the strongest for a deep-read candidate; no `check.sh` rerun on a Markdown-only diff CI has passed** | A subtler bug in a routine PR is likelier to slip past; the agent must judge "candidate" before the review |
| The session's model for every review (as before)                                                                                   | The most thorough on Opus, and the most tokens on PRs that don't need it                                   |
| The cheapest model (Haiku) for docs-only PRs too                                                                                   | Cheaper still, but too weak to check comments against code or records against rules                        |
| Skip the reviewer on docs-only PRs                                                                                                 | Saves a run; loses the check that the comments and records match                                           |

## Decision

`.claude/agents/reviewer.md` sets `model: sonnet`. For a deep-read
candidate, the main session asks for Opus instead (`model: opus` in
Claude Code's Agent tool, which takes precedence over the agent's file).
A PR the cheaper review marks a candidate unexpectedly is reviewed again
on the stronger model. Another tool does the same with its own cheaper
and stronger models.

The reviewer skips `scripts/check.sh` only when the diff changes only
Markdown that no test or check reads and every CI check passed on the
PR's head; otherwise it runs it, since CI may be pending or not have run
(a stacked PR's base isn't `main`), or a test may read a Markdown file.

The PR body's Review section names the model that reviewed, so the
cheaper model's reviews can be compared with the stronger one's over
time. `AGENTS.md` (Workflow, Review, and the Reviewer role), the PR
template, the `open-pr` skill and the reviewer's file say so.

**Why:** As I gradually start to implement a multi agent workflow, I need to balance my token usage so I don't hit my weekly limits frequently. One of the first steps towards this is utilizing different cheaper models to handle less complex tasks, rather than having Opus for every task, and having Sonnet on code reviews make a great sample to observe the quality compared to Opus.

## Consequences

- A review costs less in most PRs; a deep-read candidate still gets the
  strongest model, and the owner's deep reads draw from the same
  candidates, so the riskiest PRs get both.
- The main session judges "candidate" before the review, from habit 1's
  definition. A wrong judgement is caught only when the cheaper review
  marks the PR a candidate itself, which costs a second run.
- Each PR's Review section says which model reviewed it. A bug a deep
  read or a later fix finds in a PR the cheaper model reviewed is then
  traceable, and is the evidence the first Revisit trigger needs.
- `model: sonnet` names a Claude model family; Claude Code resolves it
  to the current Sonnet. Other tools read `AGENTS.md`'s rule, not the
  reviewer's file, and pick their own models.
- Projects already made from the template keep `model: inherit` until
  their owner copies this by hand.
- Revisit when: a bug ships in a PR the cheaper model reviewed that the
  stronger one would likely have caught; a cheaper model's reviews match
  the stronger one's on candidates too; the models' prices or names
  change; or another tool's models become the main reviewer.
