# Running this with 2–3 developers

Don't hand out ten separate tasks on day one and let everyone disappear into
their own repo. Start with shared ground, then let people spread out.

## Phase 1 (Tasks 1–2): shared ownership

Give every developer the same two tasks, each building their own
implementation independently:

| Developer | Initial ownership |
|---|---|
| Developer A | Tasks 1–2: own implementation |
| Developer B | Tasks 1–2: own implementation |
| Developer C (if joining) | Tasks 1–2: own implementation |

They can research and discuss together, but each one implements and
explains their own PR. This gives you a direct, same-task comparison of how
each developer works before anyone has specialised, and it gives the
developers a shared reference point when they start reviewing each other.

## After Phase 1: individual pace

Once Tasks 1–2 are submitted, let developers progress through Tasks 3–10
individually, at their own pace. Task N still unlocks only after Task N−1 is
submitted (see [the roadmap](../roadmap/README.md)), but developers do not
need to stay in lockstep with each other.

For the backend-heavy tasks (4–6), rotate who reviews whom, so developers
get practice reading code that isn't their own — a skill they will need
constantly once they're in the production codebase.

## Don't turn this into a race

Do not let developers compete to finish first. Judge engineering quality,
independence, communication, learning speed and reliability — see
[the evaluation framework](evaluation.md). A developer who finishes six
tasks with careful, well-tested, well-explained work is doing better than
one who rushes through all ten.
