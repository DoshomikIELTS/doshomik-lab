# The assessment phase: Observe

Three weeks, before Month 1 — [Doshomik Lab](../../README.md) — begins. You
investigate the **real** Doshomik IELTS, as a user and then as an
engineer, without changing its source code.

This is the "Observe" stage of the programme's **Observe → Build →
Contribute** progression: understand the product and the system you're
about to rebuild a small version of, so that Doshomik Lab reads as "now
build the thing you just investigated" instead of a list of instructions to
follow blindly.

| Week | Doc | Deliverable |
|---|---|---|
| 1 | [Product exploration & QA](week-1-product-qa.md) ([issue #11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11), 20 sub-issues) | A product assessment report and bug reports |
| 2 | [Product QA, second batch](week-2-product-qa.md) ([issue #12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12), 20 sub-issues) | A product assessment report and bug reports, covering the other half of the site |
| 3 | [System research](week-3-system-research.md) ([issue #13](https://github.com/DoshomikIELTS/doshomik-lab/issues/13)) | A technical system assessment and an implementation proposal |

Weeks 1–2 are split by **viewport**, not by area: with 2 developers,
Developer A owns every Mobile-view issue across both weeks (20 total),
Developer B owns every Desktop-view issue (20 total) — see
[developer assignment](../team/developer-assignment.md). Nobody owns both
views of the same area, so a bug has to be independently confirmed by
someone else before it's assumed to be viewport-specific.

Month 1 — [Doshomik Lab](../../README.md) — starts right after Week 3,
and runs its own full 4 weeks.

## Why no code changes yet

You don't have write access to the real production repository, and you
shouldn't need it this week. The point of Observe is investigation and
judgment: can you tell a real defect from expected behaviour, trace a
problem to its cause, and explain a system you didn't build? Those are
different skills from writing code, and they're worth assessing on their
own before Doshomik Lab asks you to build anything.

## Templates

Copy these into your own `doshomik-lab` repo (for example under
`reports/`) and fill them in as you go — not all at once at the end of the
week:

- [`templates/bug-report.md`](templates/bug-report.md)
- [`templates/product-assessment-report.md`](templates/product-assessment-report.md)
- [`templates/technical-system-assessment.md`](templates/technical-system-assessment.md)

## Submitting

Keep your reports in your own repo (or wherever your board submission
points to) rather than posting bug counts publicly on the central
`doshomik-lab` issues — this isn't a competition, and a quiet, well
documented report is worth more than a loud one. Link your reports from
[your board](https://doshomikielts.com/dev/board) the same way you'll link a
PR and demo for every Lab task later.

## Evaluation

See [the evaluation framework](../team/evaluation.md#weeks-13-observe) for
how leads score this phase — it isn't the same rubric used for Doshomik Lab.
