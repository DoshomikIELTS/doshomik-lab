# Doshomik Lab docs

Everything a new student developer needs to rebuild Doshomik IELTS in Month 1
and to understand the real system well enough to work on it in Month 2.

## Start here

Read these in order on your first day:

1. [The program README](../README.md): what Month 1 is (Observe, then Build) and how tasks are submitted
2. [Weekly instructions](weekly-instructions.md): what to do this week, one page, no digging
3. [The roadmap](roadmap/README.md): where you are going, week by week, and after Month 1
4. [The assessment phase](assessment/README.md): your first weeks, before you write any of your own code
5. [The learning path](learning-path/README.md): what to learn before and during each Lab task
6. [The developer guide](guide/README.md): set-up, workflow, conventions and definition of done

Then skim the [system design handbook](system-design/README.md) once. You do
not need to understand all of it on day one. Come back to the chapter that
matches your current task.

## Map of this folder

| Folder | What it is | When to read it |
|---|---|---|
| [`weekly-instructions.md`](weekly-instructions.md) | What to do this week, one page, every week in order | Every week, as your first read |
| [`roadmap/`](roadmap/README.md) | The Month 0 → Month 3 plan, week-by-week milestones and the skills you need for each level | Day one, then at the start of every week |
| [`assessment/`](assessment/README.md) | Weeks 1–3: the Observe phase — two weeks of product QA, then system research, before Doshomik Lab | Before Task 1, in your program's first weeks |
| [`learning-path/`](learning-path/README.md) | Week-by-week study plan: concepts, reading order, self-checks and common mistakes for every task | Before you start each Lab task |
| [`system-design/`](system-design/README.md) | How Doshomik IELTS is built: layers, data model, auth, request lifecycle, learning engine, content, deployment, decisions | While building, and before Task 10's architecture write-up |
| [`guide/`](guide/README.md) | How to work: set-up, branches, PRs, conventions | Whenever you open a PR |
| [`team/`](team/README.md) | For leads: communication, developer assignment and the evaluation framework | Before inviting developers, and every week after |
| [`glossary.md`](glossary.md) | Words used across the program and the codebase | When a word is unfamiliar |

## How the pieces fit

```mermaid
flowchart LR
  R[Roadmap<br/>where am I going?] --> O[Assessment<br/>Observe the real product and system]
  O --> L[Learning path<br/>what do I learn this week?]
  L --> T[Task issue<br/>what do I build?]
  T --> S[System design<br/>how does the real system do it?]
  S --> P[Your PR<br/>your own version]
  P --> B[Board review<br/>doshomikielts.com/dev/board]
  B -->|accepted| L
```

## The one rule

Read the real system ([DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro))
to understand an idea, then close the tab and write your own version. These
docs explain designs and contracts on purpose, not finished code.
