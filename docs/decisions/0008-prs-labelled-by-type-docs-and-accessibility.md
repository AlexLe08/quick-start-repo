# 0008: PRs labelled by type, docs and accessibility

Status: Accepted · 2026-12-22

## Context

`pr-title.yml`'s `label` job labelled a PR from its title for the release
notes (`.github/release.yml`): `feat` as enhancement, `fix` as bug, and a
`!` as breaking. Every other type got no label, so documentation, CI and
dependency PRs couldn't be told apart in the PR list, and nothing marked
a PR that changes how a UI works with a keyboard or assistive technology.

The owner asked for PRs to be labelled for sorting in
shrimp-fried-this-rice (2026-12-22), with `deep-read` and the triage
labels left to the owner, and for the same labelling to come with this
template. There, agents label each PR by hand as they open it
(shrimp-fried-this-rice #255, whose `AGENTS.md` has the rule).

| Option                                                                                | Cost                                                                                    |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **The type labels from the title by the workflow, the judgement labels by the agent** | Two places set labels; the workflow must not take off a label an agent added            |
| Every label by the agent, as in shrimp-fried-this-rice                                | A human's PR, or an agent that forgets, goes unlabelled; the release notes depend on it |
| Every label by the workflow                                                           | It can't tell from the title whether a PR changes the docs or accessibility             |

## Decision

The `label` job also labels `docs` as documentation, `deps` as
dependencies and `ci` as ci, creating a label the repository lacks. An
agent adds documentation to a PR of another type that changes
`AGENTS.md`, a decision record or a plan, and accessibility to one that
changes how a UI works with a keyboard or assistive technology.
`deep-read`, the `agent:*` labels and the triage labels stay the owner's.

**Why:** I consider docs and ci related PRs just as important to be able to sort and filter for as the other labels. docs can be helpful for history tracking purposes regarding decisions made for design and system architecture. A label for ci can also be helpful for similar reasons for tracking ci implementations and when things change.

## Consequences

- PRs can be filtered by kind on GitHub, and the release notes keep
  sorting by the same labels.
- The job never takes documentation off, so it stays on a PR retitled
  from `docs:` to another type; someone takes it off by hand.
- `accessibility` isn't created by the job, so a new repository creates
  it once with the other labels (`docs/github-setup.md`).
- Agents decide documentation and accessibility, so a PR can go without
  one when an agent misjudges it; the reviewer doesn't check labels.
- Revisit when: the labels' kinds stop matching how the owner sorts PRs;
  agents leave accessibility or documentation off often enough to
  mislead; or the release notes need another category.
