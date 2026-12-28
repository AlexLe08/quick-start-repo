# 0011: Threat model of the PR title workflow's label job

Status: Proposed · 2026-12-28

## Context

[0008](0008-prs-labelled-by-type-docs-and-accessibility.md) (#7, merged
2026-12-22) widened `.github/workflows/pr-title.yml`'s `label` job. The
job already held `issues: write` and `pull-requests: write` (to create
the `breaking` label and set labels; 0ec91d1). #7 (681ebd9) made it label
`docs`, `deps` and `ci` PRs too, create any type label missing after
`gh label list`, never take `documentation` off, and run one at a time
per PR (a `concurrency` group). Every project made from the template
copies the workflow.

[0006](0006-working-habits.md)'s habit 2 asks a change touching secrets
or input from outside the project to link a record with a filled
**Threat model**. The `label` job holds a token that can write this
repository's issues and PRs, and feeds the PR title, which whoever opens
the PR writes, into a shell script; the `pr-title` job beside it runs a
third-party action. 0008 has no Threat model. The weekly status report
for 2026-12-21 to 12-28 found the gap. Accepted records aren't rewritten
(`README.md` here), so this is a companion to 0008, as
shrimp-fried-this-rice's 0040 is to its 0033. shrimp-fried-this-rice's
copy of the workflow already has a threat model, in its decision 0041
(AlexLe08/shrimp-fried-this-rice#257); this one is adapted from it and
checked against this repository's files.

What the workflow does, from `pr-title.yml` as merged in #7:

- It runs on `pull_request` (opened, reopened, edited, synchronize),
  never `pull_request_target`. Top-level permissions are
  `contents: read`.
- `pr-title` (a required check in `.github/rulesets/main.json`) runs
  `amannn/action-semantic-pull-request`, pinned to a commit SHA, with
  `pull-requests: read`.
- `label` (not required) runs only when the PR's head repository is this
  one and the actor isn't Dependabot, with `issues: write` and
  `pull-requests: write`. Its one step is a shell script using the
  runner's `gh`; the title reaches it as `TITLE` through `env:`.

## Decision

The `label` job stays as 0008 has it. Its token, the title it reads and
the action beside it are treated as the threat model below has them. No
code changes.

**Why:** This is simply enforcing the standard of including threat models to decision docs. Regarding the threat model itself, all points are acceptable for projects starting out with this repository as a template.

## Threat model

**Assets:** the repository's issues, PRs and labels (what the `label`
job's token can write); the release notes, which `.github/release.yml`
sorts by those labels; and the `pr-title` required check.

**Actors and trust boundaries:** anyone who can open a PR. Someone with
write access already can do what the token can; the boundary that
matters is a fork's PR, whose author has no write access. GitHub gives a
`pull_request` run from a fork a read-only token and no secrets.

**Standard pieces:** GitHub's `GITHUB_TOKEN` with per-job permissions,
the `pull_request` trigger's fork handling, `gh` from the runner image,
and commit-SHA pinning. **Custom:** the `label` job's shell script (the
title pattern and the add, create and remove logic) and its `if:`.

| Threat                                                 | Mitigation                                                                                                                                                                                                                                                                          | Residual risk                                                                                                                                                                                                                                 |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A crafted PR title running commands in the `label` job | The title reaches the script only through `env:` as `TITLE`, and is only matched by `[[ =~ ]]`; the captured type is `[a-z]+` and goes only to a `case`. `zizmor` (`security.yml`) runs on every PR and flags `${{ }}` in `run:`, but isn't a required check (`rulesets/main.json`) | A future edit that interpolates the title, or passes it to `eval` or a command; review is the gate, with zizmor's result as a warning                                                                                                         |
| A fork's PR using the write token                      | `pull_request` gives forks a read-only token, and the job's `if:` skips any PR whose head isn't this repository                                                                                                                                                                     | None beyond GitHub's own token handling                                                                                                                                                                                                       |
| The write token doing more than labelling              | Write is limited to issues and PRs in this repository, in this one job; `contents` stays read                                                                                                                                                                                       | The token could edit or comment on any issue or PR here while the job runs; the script calls only `gh label list` and `create`, `gh pr view` and `gh pr edit --add-label` or `--remove-label`                                                 |
| A compromised third-party action                       | `amannn/action-semantic-pull-request` is pinned to a commit SHA and runs in `pr-title`, with `pull-requests: read` only; the `label` job uses no third-party action                                                                                                                 | A bad pinned commit could fail or pass the required check wrongly. Nothing bumps the pin in this repository (no root `.github/dependabot.yml`), so it ages until someone moves it; projects get a Dependabot file from `languages/` that does |
| Labels forged to mislead the release notes             | Only the type labels are set by the job, from the title; a retitle relabels                                                                                                                                                                                                         | Anyone with write access can still label by hand, and `documentation` is never removed by the job (0008)                                                                                                                                      |

## Consequences

- The workflow's risk is written down once, here, and copied with the
  template; a project that changes its copy owns that change's threat
  model.
- Limits: the model covers this workflow only, as of #7. It relies on
  GitHub's fork token rules and on review to keep the title out of
  `${{ }}`; nothing tests the script itself. The action's pin isn't
  watched by Dependabot here.
- Revisit when: the workflow moves to `pull_request_target` or gains a
  secret; the `label` job adds a third-party action or a new permission;
  the title or another PR field is used beyond the `[[ =~ ]]` match; or
  a root `.github/dependabot.yml` starts watching this repository's
  actions.
