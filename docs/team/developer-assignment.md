# Running this with 2–3 developers

Don't hand out ten separate tasks on day one and let everyone disappear into
their own repo. Start with shared ground, then let people spread out.

## Weeks 1–2 (assessment phase): split product QA, then rotate component ownership

Week 1 (product QA) can be done by everyone against the same live site —
there's no need to split it, since different people will naturally notice
different things. Where it helps is giving each developer a different lens
to look through, so their findings don't overlap:

| Developer | Week 1 focus | Week 2 focus |
|---|---|---|
| Developer A | Functional QA and user journeys | Frontend architecture |
| Developer B | Responsive UI/UX and usability | Backend/API architecture |
| Developer C (if joining) | Cross-browser testing and performance | An assigned feature/module's architecture |

For Week 2, assign one real system component per developer (see
[system research](../assessment/week-2-system-research.md)) so each has
individual evidence of their ability to read unfamiliar code — then rotate
or assign a second component if time allows. Hold one joint discussion at
the end of each week where everyone presents their findings
(`#weekly-showcase`): this is how they also learn from each other's areas,
not just their own.

## Month 1, Phase 1 (Tasks 1–2): shared ownership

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
