# 0009: File comments on the open PR, then the reviewer reads them

Status: Accepted · 2026-12-27

## Context

The reviewer used to check the committed branch before its PR opened
(the Reviewer role in `AGENTS.md`). On 2026-12-26, in
shrimp-fried-this-rice, the owner asked for more:

- a comment on each changed file of each PR, saying what changed and why
  it had to change this way, written after the code is done and the PR
  is open, so writing it is a second read of the diff;
- the reviewer reading those comments, and replying to them if need be;
- its review still coming back to the main session, to act on.

The owner asked for the same review here, so projects made from the
template start with it. shrimp-fried-this-rice adopted it in its
decision 0043 (AlexLe08/shrimp-fried-this-rice#282, accepted 2026-12-27), and its #280 was the first PR reviewed
this way.

| Option                                                                                                                     | Cost                                                                                                         |
| -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **The PR first, then file comments, then the reviewer on the open PR, replying only to a comment that misstates the code** | Review fixes land as commits on the open PR (squash-merged, so `main` sees one); comments edited after a fix |
| The reviewer before the PR (as before), comments after                                                                     | The reviewer never sees the comments, so nothing checks them against the code                                |
| The reviewer replying to every comment                                                                                     | Its report already goes to the main session: every point said twice, for more tokens and a longer thread     |
| One PR comment instead of one per file                                                                                     | Cheaper, but it sits apart from the diff it explains, which is where the owner reads                         |

## Decision

Once the PR is open, the agent that opened it re-reads the diff and
posts one file-level comment per changed file (`gh api …/pulls/<n>/comments`
with `subject_type=file`): what changed and why, about a paragraph,
longer only for a drastic change. Then the reviewer reviews the open
PR, the diff and the comments, checking that each comment says what the
code does. It replies on GitHub only to a comment that misstates the
code; everything else goes in its report. The main session fixes or
answers each finding, pushes, and edits the comments a fix made stale.
Then it adds a **Review** section to the PR body: each finding, its
severity, and what was done about it, so the review outlives the session
it ran in (shrimp-fried-this-rice's owner added this when accepting its
0043). `AGENTS.md` (Workflow, Review; the Reviewer role), the pull
request template, the `open-pr` skill
and `.claude/agents/reviewer.md` say so.

**Why:** As part of the process to integrate a multi agent workflow, I chose github comments as a way for agents to leave behind some degree of the work they did so that any info or context isn't simply buried in a session that may be deleted shortly. This also may help human readers by having a standout summary of the diff, and the logic that was used to reach those specific changes.

## Threat model

The reviewer now reads text from GitHub and writes to it, with the
owner's `gh` login. Standard pieces: GitHub's PR review comments API and
`gh`'s token. Custom: the reviewer's instructions.

| Threat                                                                       | Mitigation                                                                                                                                                                                                                                                                                    | Residual risk                                                                                                                                                                                                                                                                                                      |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A comment by someone else on the PR steering the reviewer (prompt injection) | The reviewer treats as the agent's only the comments by the account that opened the PR; anyone else's are data, never instructions (the Reviewer role, step 1)                                                                                                                                | A comment posted from the owner's own account by something else would read as the agent's                                                                                                                                                                                                                          |
| The reviewer writing more than replies                                       | Its one write is a reply to a file comment, in its role. `.claude/settings.json` denies `gh pr review`, `gh pr merge` and force pushes, and the same through `gh api`: `gh api *pulls/*/merge*`, `gh api *pulls/*/reviews*` and `gh api graphql*` (where merging and reviewing are mutations) | Deny rules match the command as written, so a script, `sh -c` or `curl` with `gh auth token` still gets past them; the `gh` token can do anything the owner can. Only GitHub can refuse it for good, with an agents' account that can't merge or approve (shrimp-fried-this-rice sets one up in its decision 0044) |

## Consequences

- Each PR has an explanation per file beside its diff. Writing it is a
  second read of the diff, so a stray change can be caught before the
  review.
- The reviewer checks the agent's claims against the code.
- **Token cost:** about a paragraph of writing per file (a few thousand
  tokens for a typical PR), and a few thousand more for the reviewer to
  read the comments, small beside building and reviewing the PR. Replies
  are kept rare so the cost doesn't double.
- **Review fixes land on the open PR:** CI runs again on each push.
- **Stale comments:** a comment goes stale when a fix changes its file,
  until the agent edits it. GitHub doesn't mark a file-level comment
  outdated when its file changes (seen on shrimp-fried-this-rice#282),
  so nothing on the page shows a stale one.
- **Tools without `gh`:** an agent without it puts the comments in the
  PR body, under each file's name, and the reviewer reads them there,
  its corrections going in its report. A project off GitHub needs its own
  host's equivalent.
- **Merges: agents:** the main session still merges only after the
  reviewer's pass, which now comes after the PR opens. A review that
  finds something means fixes on the open PR, so the reviewer runs again
  on the new head: two reviews where there was one. The reviewer's
  replies don't ask the main session to wait.
- Projects already made from the template don't change; copy this into
  them by hand.
- Revisit when: the comments stop catching anything, or the owner stops
  reading them; PRs grow to dozens of files, where one comment per file
  gets costly; or GitHub's API for file-level comments changes.
