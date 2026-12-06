# Week 1: Product exploration & QA

A black-box assessment. Use [doshomikielts.com](https://doshomikielts.com)
as a learner would, without looking at its source code yet (that's Week 2).
Your job is to understand the product and find real problems, not to hit a
quota of bugs.

## Assignments

| Assignment | What you investigate |
|---|---|
| Product exploration | The website, its navigation and the user journey end to end |
| Functional testing | Every available feature, looking for unexpected behaviour |
| UI/UX assessment | Inconsistent layouts, confusing interactions, responsive issues |
| Bug investigation | Reproducible functional bugs |
| Cross-device testing | Desktop, tablet and mobile |
| Research | Possible solutions to the problems you found |

Work through these roughly in order: you can't meaningfully bug-hunt a
product you haven't explored, and you can't research a fix for a problem
you haven't clearly reproduced.

## What to submit

Two things, kept separate on purpose — they test different skills.

### 1. Bug reports

One per genuine, reproducible issue, using
[the bug report template](templates/bug-report.md). Do not invent bugs to
fill a quota: one well-documented real issue is worth more than ten
superficial observations, and a module that's genuinely solid is a valid
finding too.

### 2. Product assessment report

Everything that isn't a reproducible bug but is still worth flagging, using
[the product assessment template](templates/product-assessment-report.md):
usability problems, accessibility problems, performance concerns, missing
feedback or loading states, inconsistent experiences, and feature ideas.
This half of the assignment is what tells a reviewer whether you're
thinking about the product, not just testing for crashes.

## Review questions

- Pick your best bug report. Walk through exactly how you confirmed it was
  reproducible, and how you ruled out it being expected behaviour.
- What's the difference between something you'd file as a bug and
  something you'd file as a product improvement? Give one example of each.
- What did you test on mobile that you wouldn't have thought to test on
  desktop alone?

## Submission

Follow [the assessment phase's submission guidance](README.md#submitting):
reports live in your own repo, linked from your board.
