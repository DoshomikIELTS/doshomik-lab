# Roadmap

Where a student developer goes, from the first day to shipping in the
production codebase.

```mermaid
flowchart LR
  M0[Month 0<br/>Prerequisites] --> A[Assessment phase<br/>Weeks 1-3<br/>Observe]
  A --> M1[Month 1<br/>Doshomik Lab, 10 tasks<br/>Build]
  M1 --> M2[Month 2<br/>Production codebase<br/>guided issues · Contribute]
  M2 --> M3[Month 3<br/>Own a feature<br/>end to end]
  M3 --> C[Core team]
```

The whole programme is one progression: **Observe → Build → Contribute.**
The assessment phase and Month 1 are the first two stages; Months 2–3 are
the third. Onboarding (assessment phase + Month 1) runs 6–7 weeks in total,
not 4 — Month 2 starts once Month 1 is actually done, not on a fixed
calendar date.

| Stage | Goal | You finish with | Level |
|---|---|---|---|
| Month 0 (self-paced) | Fill gaps in the basics | The [prerequisite checklist](../learning-path/week-0-prerequisites.md) ticked | Recruit |
| Assessment phase (Weeks 1–3 — Observe) | Understand the real product and one real system component before touching code | Two product assessments with bug reports, and a technical system assessment — see [the assessment phase](../assessment/README.md) | Recruit |
| Month 1 (4 weeks — Build) | Rebuild every core layer of Doshomik IELTS in your own lab | 10 accepted tasks, a live Vercel lab, your own `docs/ARCHITECTURE.md` | Recruit → Contributor |
| Month 2 (Contribute, supervised) | Work in the real codebase with a mentor | 3–5 merged production PRs (fixes, tests, small features) | Contributor |
| Month 3 (Contribute, owned) | Own one feature from design to deploy | A feature doc in `docs/features/`, the feature live on doshomikielts.com | Contributor → core team |

## Assessment phase (Weeks 1–3): Observe

Before anyone opens Task 1, two weeks of product QA against the live site,
then a week of system research with read-only repo access — see
[the assessment phase](../assessment/README.md) for the full assignments
and deliverable templates.

| Week | Focus | Deliverable | Guide |
|---|---|---|---|
| 1 | Product QA on the live site, 20 issues split by viewport | A product assessment report and bug reports | [Week 1](../assessment/week-1-product-qa.md) |
| 2 | Product QA, second batch, another 20 issues | A product assessment report and bug reports | [Week 2](../assessment/week-2-product-qa.md) |
| 3 | System research on one assigned component | A technical system assessment and an implementation proposal | [Week 3](../assessment/week-3-system-research.md) |

See [developer assignment](../team/developer-assignment.md) for how
Weeks 1–2's 40 issues split between 2 developers by viewport, and how
Week 3's components get assigned.

## Month 1 (4 weeks): Build (Doshomik Lab)

Once the assessment phase is done, the ten Lab tasks, over a full month.

```mermaid
flowchart LR
  subgraph W1[Week 1 · Understand & Build]
    T1[1 Design system] --> T2[2 App shell]
  end
  subgraph W2[Week 2 · Data & Security]
    T3[3 Database and vocabulary] --> T4[4 Sign-in] --> T5[5 Route protection]
  end
  subgraph W3[Week 3 · Application Logic]
    T6[6 API and services] --> T7[7 Flashcard study] --> T8[8 Vocabulary quiz]
  end
  subgraph W4[Week 4 · Product Integration]
    T9[9 Progress dashboard] --> T10[10 Lessons and player]
  end
  T2 --> T3
  T5 --> T6
  T8 --> T9
```

| Week | Phase | Tasks | Milestone at the end of the week | Learning path |
|---|---|---|---|---|
| 1 | Understand & Build | 1, 2 | A themed, accessible, responsive shell live on Vercel | [Week 1](../learning-path/week-1-foundations.md) |
| 2 | Data & Security | 3, 4, 5 | Real data from Postgres, Google sign-in, protected routes, first test suite | [Week 2](../learning-path/week-2-data-and-auth.md) |
| 3 | Application Logic | 6, 7, 8 | A learner can study a set with flashcards and a quiz, and progress is saved | [Week 3](../learning-path/week-3-learning-engine.md) |
| 4 | Product Integration | 9, 10 | Dashboard with XP, streaks and reviews; lessons and an exam player; architecture write-up | [Week 4](../learning-path/week-4-progress-and-content.md) |

The days are a guide, not a deadline. Week 2 and Week 3 are the heaviest. If
you fall behind, finish the acceptance criteria first and leave stretch
goals for later. These are weekly learning targets, not ten equally sized
tasks — sign-in, the API layer and the practice player are considerably
more demanding than the others, so working at different speeds across a
team is expected, not a problem to fix. See
[developer assignment](../team/developer-assignment.md) for how to run this
across 2–3 developers.

### Levels

Accepted tasks raise your level on the [board](https://doshomikielts.com/dev/board):

| Level | Accepted tasks | What it means |
|---|---|---|
| Recruit | 0 | You have joined and set up your lab |
| Apprentice | 2 | You can build a themed, accessible UI |
| Builder | 4 | You can connect a UI to a database and sign users in |
| Engineer | 7 | You can design APIs, business rules and interactive study screens |
| Contributor | 10 | You understand the whole system and get access to the production codebase |

Task N unlocks once Task N−1 has been submitted, so you can start the next
task while a review is pending. Fix review comments before you go two tasks
ahead.

### Observe weekly rhythm

| Day | Do |
|---|---|
| Monday | Read the week's assessment assignment. For Weeks 1–2, start testing your assigned viewport against the live site; for Week 3, read your assigned component's entry point files. |
| Tuesday – Thursday | Test, investigate and take notes daily. Log bugs and observations as you find them, not all at once at the end. Ask in the team channel after one hour of being stuck. |
| Friday | Finish the report (bug reports, or the technical system assessment), present findings in the weekly discussion, submit on the board. |
| Weekend | Read one [system design chapter](../system-design/README.md) relevant to your assigned area. |

### Lab weekly rhythm

| Day | Do |
|---|---|
| Monday | Read the week's learning path and the task issue. Read the real system files listed in the issue. Write a short plan in a draft PR. |
| Tuesday – Thursday | Build in small commits. Test as you go. Ask in the team channel after one hour of being stuck. |
| Friday | Run `lint`, `test` and `build`, check the preview on a phone and in dark mode, fill in the PR template, submit on the board. |
| Weekend | Review one other student's PR if you are a reviewer; otherwise read one [system design chapter](../system-design/README.md). |

## After Month 1

### Month 2: production codebase

When you reach Contributor, a lead gives you access to the production
repository and a first issue. Expect:

- Issues labelled `good first issue`, then `help wanted`, picked with your mentor
- The production workflow: `development` branch → CI → PR to `master` → deploy (see the real `AGENTS.md`)
- A required `development_log.md` entry on every push
- Reviews from a lead on every PR; you also start reviewing lab PRs

Good first areas, in rising difficulty:

1. Tests for an untested pure helper in `src/lib/`
2. Accessibility fixes found with Lighthouse or a screen reader
3. A content import (a vocabulary set, a grammar lesson)
4. A small feature behind an existing page (a filter, an empty state)
5. A new API route plus service plus tests

### Month 3: own a feature

You pick (or are given) one feature from the product roadmap and own it:

1. Write a short design doc in `docs/features/<feature>.md` (purpose, architecture, database changes, API contract, risks)
2. Get it reviewed by a lead before writing code
3. Build it in small PRs, with tests and a migration if needed
4. Ship it to production and watch it for a week
5. Present it to the team in 10 minutes

### Where the product is going

The real platform is a modular monolith that grows module by module. Areas
where student developers will be needed after Month 1:

| Area | Examples |
|---|---|
| IELTS modules | Reading and listening question engines, writing submissions, speaking practice with Dot |
| Learning engine | Better spaced repetition, adaptive study plans, readiness score |
| Community | Posts, friends, public profiles, notifications |
| Platform | Performance on low-end Android phones, observability, Redis-backed rate limiting, background jobs |
| AI | Writing and speaking feedback (feedback only, never official band scores) |

## More

- [Skills by level](skills.md): the checklist of what you should be able to do at each level
- [Learning path](../learning-path/README.md)
- [System design handbook](../system-design/README.md)
