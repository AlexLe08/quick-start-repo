# NNNN: <decision in a few words>

Status: Accepted · YYYY-MM-DD

## Context

What was true when the decision was made: the problem, the constraints,
the options on the table. Facts, with PR numbers or commits.

## Decision

What was decided, in a sentence or two.

**Why:** the owner's reasoning, in the owner's words.

## Threat model

Only for a decision that touches authentication or authorization,
cryptography, secrets, an endpoint reachable from the internet, or input
from outside the project (`AGENTS.md`, Working habits); delete this
section otherwise. The assets, the actors and trust boundaries, which
standard tools carry it and which pieces are custom, then a table:

| Threat | Mitigation | Residual risk |
| ------ | ---------- | ------------- |
| …      | …          | …             |

## Consequences

What follows from it, good and bad: what it makes easier, what it costs,
what it rules out. Its limits: what it can't do or how far it scales
(for example, in-memory state means one process only).

- Revisit when: the concrete events that would reopen this decision.
