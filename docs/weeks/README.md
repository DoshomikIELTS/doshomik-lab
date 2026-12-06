# Weeks

One folder per week — the whole programme, in order. Each folder's
`README.md` is the short version: what to do this week, right now. For the
full story behind the structure see [the roadmap](../roadmap/README.md).

**Only the current week's issues are open.** Task issues for later weeks
are intentionally closed until you reach them — see
["Why issues are closed, not deleted"](#why-issues-are-closed-not-deleted)
below. If you can't find an issue you expect, you're not meant to have it
yet.

## Finding the right issue, in order

- The three week trackers ([#11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11),
  [#12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12),
  [#13](https://github.com/DoshomikIELTS/doshomik-lab/issues/13)) are
  **pinned** to the top of the [issue list](https://github.com/DoshomikIELTS/doshomik-lab/issues),
  Week 1 first, in that order — start from the top.
- Every issue also has a **milestone** (Week 1, Week 2, Week 3, or Month 1
  once it reopens): filter the issue list to just your current week with
  `milestone:"Week 1 — Product QA"` (swap the title for your week), or pick
  it from the [Milestones tab](https://github.com/DoshomikIELTS/doshomik-lab/milestones).
- To browse the full list oldest-first, which is the same as week order,
  use [this sorted view](https://github.com/DoshomikIELTS/doshomik-lab/issues?q=is%3Aopen+sort%3Acreated-asc) —
  GitHub's default "Newest" sort shows them backwards.

Each week's folder holds everything that week needs and nothing else does
— the issue to open, what to read, what to submit — so you never have to
jump to a different top-level folder to finish it.

| Folder | Overall week | Phase | Goal | Also contains |
|---|---|---|---|---|
| [`month-0/`](month-0/README.md) | — (self-paced, before Week 1) | Prerequisites | Fill gaps in the basics | — |
| [`week-1/`](week-1/README.md) | 1 | Audit & Feedback | Product QA: explore the live site, file bug reports | — |
| [`week-2/`](week-2/README.md) | 2 | Audit & Feedback | Product QA, second batch: the rest of the site | — |
| [`week-3/`](week-3/README.md) | 3 | Audit & Feedback | System research: one real component, read-only | — |
| [`week-4/`](week-4/README.md) | 4 | Build (Month 1) | Understand & Build: design system, app shell | `learning-path.md` |
| [`week-5/`](week-5/README.md) | 5 | Build (Month 1) | Data & Security: database, sign-in, route protection | `learning-path.md` |
| [`week-6/`](week-6/README.md) | 6 | Build (Month 1) | Application Logic: API, flashcards, quiz | `learning-path.md` |
| [`week-7/`](week-7/README.md) | 7 | Build (Month 1) | Product Integration: dashboard, lessons, practice player | `learning-path.md` |
| [`templates/`](templates/) | — (used by Weeks 1–3) | Audit & Feedback | Shared copy-paste templates: bug report, product assessment, technical system assessment | — |

Each `week-4`..`week-7` folder's `learning-path.md` is the concept-first
study guide for that week specifically — what to learn before the task,
official docs worth reading, the real-system files that explain the idea,
a suggested build order, a self-check, common mistakes and stretch goals.
It used to live in a separate top-level `learning-path/` folder; it's here
now so a week's folder is the one place with everything for that week.

## Weeks 1–3: Audit & Feedback

### Week 1 — Product QA

- Read [issue #11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11) and your 10 linked sub-issues. Who tests mobile vs. desktop alternates area by area — see the issue for which one is yours this time.
- Explore [doshomikielts.com](https://doshomikielts.com) like a real learner. No code of your own yet.
- File a [bug report](templates/bug-report.md) for every genuine, reproducible issue.
- Fill in the [product assessment report](templates/product-assessment-report.md) as you go.
- End of week: keep your reports in your own repo, link them on [your board](https://doshomikielts.com/dev/board).

Full detail: [`week-1/README.md`](week-1/README.md).

### Week 2 — Product QA, second batch

- Read [issue #12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12) and your 10 linked sub-issues (viewports alternate again this week — check which one is yours per area).
- Same method, ten different areas: community, profile, settings, notifications and more.
- Watch for a bug that's actually the same root cause as something you saw in Week 1.
- End of week: reports in your own repo, linked on your board.

Full detail: [`week-2/README.md`](week-2/README.md).

### Week 3 — System research

- Read [issue #13](https://github.com/DoshomikIELTS/doshomik-lab/issues/13).
- Your lead assigns you one real component. Read-only access to the public reference repo ([`DoshomikIELTS/intro`](https://github.com/DoshomikIELTS/intro)) and the [system design handbook](../system-design/README.md) — never the real production codebase.
- Fill in the [technical system assessment](templates/technical-system-assessment.md).
- Pick one Weeks 1–2 bug in your component and investigate a root cause and a possible fix.
- End of week: report in your own repo, linked on your board. Once this is accepted, Month 1 opens.

Full detail: [`week-3/README.md`](week-3/README.md).

## Weeks 4–7: Build (Doshomik Lab, Month 1)

Opens once all three assessment weeks are accepted. Create your own copy
of this repo (see [the main README](../../README.md#how-it-works-in-one-minute))
if you haven't already, then build in it, one pull request per task.

| Week | Tasks |
|---|---|
| [`week-4/`](week-4/README.md) | [1](https://github.com/DoshomikIELTS/doshomik-lab/issues/1) Design system, [2](https://github.com/DoshomikIELTS/doshomik-lab/issues/2) App shell |
| [`week-5/`](week-5/README.md) | [3](https://github.com/DoshomikIELTS/doshomik-lab/issues/3) Database and vocabulary, [4](https://github.com/DoshomikIELTS/doshomik-lab/issues/4) Sign-in, [5](https://github.com/DoshomikIELTS/doshomik-lab/issues/5) Route protection |
| [`week-6/`](week-6/README.md) | [6](https://github.com/DoshomikIELTS/doshomik-lab/issues/6) API and services, [7](https://github.com/DoshomikIELTS/doshomik-lab/issues/7) Flashcard study, [8](https://github.com/DoshomikIELTS/doshomik-lab/issues/8) Vocabulary quiz |
| [`week-7/`](week-7/README.md) | [9](https://github.com/DoshomikIELTS/doshomik-lab/issues/9) Progress dashboard, [10](https://github.com/DoshomikIELTS/doshomik-lab/issues/10) Lessons and practice player |

What each task needs from earlier ones:

```mermaid
flowchart TD
  T1[1 Design system] --> T2[2 App shell]
  T2 --> T3[3 Database and vocabulary]
  T3 --> T4[4 Sign-in]
  T4 --> T5[5 Route protection]
  T3 --> T6[6 API and services]
  T5 --> T6
  T6 --> T7[7 Flashcard study]
  T6 --> T8[8 Vocabulary quiz]
  T7 --> T9[9 Progress dashboard]
  T8 --> T9
  T1 --> T10[10 Lessons and player]
  T5 --> T10
  T9 --> T10
```

Full detail: each week's own `learning-path.md` (linked in the table
above), and [the developer guide](../guide/README.md) for set-up,
workflow and conventions.

## Submitting

Keep your reports in your own repo (or wherever your board submission
points to) rather than posting bug counts publicly on the central
`doshomik-lab` issues — this isn't a competition, and a quiet, well
documented report is worth more than a loud one. Link your reports from
[your board](https://doshomikielts.com/dev/board) the same way you'll link
a PR and demo for every Lab task later.

## Evaluation

See [the evaluation framework](../team/evaluation.md#weeks-13-observe) for
how leads score the assessment weeks — it isn't the same rubric used for
Doshomik Lab.

## Why issues are closed, not deleted

Tasks 1–10 (Month 1) are closed right now, not missing — they open the
same week they become relevant, so the issue list only ever shows what you
should be looking at. Nothing is deleted or lost; a lead reopens each one
when its week starts. If you're curious what's coming, this page already
tells you — reading ahead is fine, starting early is not: the point of the
assessment phase is to understand the product and system before you build.
