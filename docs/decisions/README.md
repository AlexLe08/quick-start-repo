# Decision records

One short file per decision that shapes the project or how it's worked on,
numbered in order: what was decided, the context it was decided in, and
what follows from it. They record why things are the way they are, so a
later change can tell a deliberate choice from an accident.

- A new record copies [`0000-template.md`](0000-template.md) as the next
  number, and goes in the PR that acts on the decision (or its own, if
  nothing changes yet).
- A record isn't rewritten once accepted. To change a decision, write a
  new record and set the old one's status to `Superseded by NNNN`, or
  `superseded in part by NNNN (what changed)` when the rest still stands.
- A record the owner hasn't decided yet has the status
  `Proposed · date`. It can be edited or withdrawn until the owner writes
  the Why and sets it to `Accepted · date`; until then it isn't in force.
- The **Why** is the owner's. Agents draft Context and Consequences from
  the history and leave the Why as `TODO(Alex)`.

The records below came with the
[quick-start-repo](https://github.com/AlexLe08/quick-start-repo) template;
they hold for this project until a new record supersedes one.

| Record                                                      | Decision                                                                                                                                                                                                                                                        | Status                                                                                                                         |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [0001](0001-small-prs-squash-only.md)                       | Small PRs to `main`, squash-merged, titled in Conventional Commits                                                                                                                                                                                              | Accepted · 2026-11-26; superseded in part by 0005 (agents' branch names)                                                       |
| [0002](0002-agents-md-for-ai-instructions.md)               | AI instructions live in `AGENTS.md`; `CLAUDE.md` only points to it                                                                                                                                                                                              | Accepted · 2026-11-26                                                                                                          |
| [0003](0003-agent-roles-in-agents-md.md)                    | Agent roles live in `AGENTS.md`; tool files and skills only point to them                                                                                                                                                                                       | Accepted · 2026-11-26                                                                                                          |
| [0004](0004-who-merges-is-per-project.md)                   | Who merges is set per project, the owner by default                                                                                                                                                                                                             | Accepted · 2026-11-26                                                                                                          |
| [0005](0005-agent-handoff-through-status-file.md)           | Agents hand off through `docs/status.md`, on branches named for the agent                                                                                                                                                                                       | Accepted · 2026-12-08                                                                                                          |
| [0006](0006-working-habits.md)                              | Four working habits in `AGENTS.md`, with the Workload and Toolset repos lines; a Threat model section and Revisit when line in records                                                                                                                          | Accepted · 2026-12-15; superseded in part by 0007 (a deep read marked with a label, not a comment; up to 10 deep reads a week) |
| [0007](0007-deep-reads-drawn-from-candidates.md)            | A deep read is marked with a `deep-read` label, no comment needed; up to 10 a week, drawn from the candidates (PRs over 600 lines or habit 2 changes), habit 2's first; unlabelled ones are listed in the weekly report; a plan with more than 10 says so first | Accepted · 2026-12-22                                                                                                          |
| [0008](0008-prs-labelled-by-type-docs-and-accessibility.md) | PRs labelled by type from the title (`docs`, `deps` and `ci` too), and by the agent for documentation and accessibility; `deep-read` and triage labels the owner's                                                                                              | Accepted · 2026-12-22                                                                                                          |
| [0009](0009-file-comments-then-review-on-the-open-pr.md)    | Once a PR is open, the agent posts a comment on each changed file (what changed and why), then the reviewer reviews the open PR, checking the comments against the code and replying only to one that misstates it; its report still goes to the main session   | Accepted · 2026-12-27                                                                                                          |
| [0010](0010-reviewer-model-by-risk.md)                      | The reviewer runs on a cheaper model (Sonnet), on the strongest (Opus) for a deep-read candidate, skips `scripts/check.sh` on a Markdown-only diff CI has passed, and the PR's Review section names the model                                                   | Accepted · 2026-12-27                                                                                                          |
| [0011](0011-threat-model-of-the-label-job.md)               | Threat model of 0008's `label` job: the title only through `env:` and a `[[ =~ ]]` match, forks skipped and read-only, write limited to issues and PRs, the third-party action pinned in the read-only `pr-title` job; and when to revisit                      | Proposed · 2026-12-28                                                                                                          |
