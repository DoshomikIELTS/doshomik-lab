# Doshomik Lab docs

Everything a new student developer needs for the ~7 weeks before
production access (Weeks 1–3 Audit & Feedback, Weeks 4–7 build your own
Lab) and to understand the real system well enough to work on it after.

## Start here

Read these in order on your first day, then come back to **1** every
single day after that:

1. [Weeks](weeks/README.md) — one folder per week, everything that week needs, what to do right now. This is your daily entry point. Each Lab week's folder has its own `learning-path.md` for what to study before that task.
2. [The program README](../README.md) — the whole shape of the programme, in one page.
3. [The roadmap](roadmap/README.md) — the big picture: stages, levels, weekly rhythm, what comes after Week 7.
4. [The developer guide](guide/README.md) — set-up, workflow, conventions, definition of done, how to study.

Then skim the [system design handbook](system-design/README.md) once. You
do not need to understand all of it on day one. Come back to the chapter
that matches your current task.

## Map of this folder

**For every developer:**

| Folder | What it is | When to read it |
|---|---|---|
| [`weeks/`](weeks/README.md) | One folder per week (`month-0`, `week-1`..`week-7`) — the exact issue, what to read, what to submit, this week. Lab weeks (`week-4`..`week-7`) each include their own `learning-path.md`: concepts, reading order, self-checks and common mistakes for that week | Every day — this is the one you keep open |
| [`roadmap/`](roadmap/README.md) | The big picture: stages Month 0 → Month 3, levels, weekly rhythm, what happens after Week 7 | Day one, then whenever you want the overview |
| [`system-design/`](system-design/README.md) | How Doshomik IELTS is built: layers, data model, auth, request lifecycle, learning engine, content, deployment, decisions | While building, and before Task 10's architecture write-up |
| [`guide/`](guide/README.md) | How to work: set-up, branches, PRs, conventions, how to study | Whenever you open a PR |
| [`glossary.md`](glossary.md) | Words used across the program and the codebase | When a word is unfamiliar |

**For program leads** — not needed to do the work, only to run the program:

| Folder | What it is |
|---|---|
| [`team/`](team/README.md) | Communication structure, how to split work across 2–3 developers, the evaluation framework, the day-one announcement, and the component-learning template for Month 2 |

## How the pieces fit

```mermaid
flowchart LR
  W[Weeks<br/>what do I do right now?] --> T[Issue<br/>what do I build or investigate?]
  T --> L[Learning path / system design<br/>what do I need to know first?]
  L --> P[Your PR or report<br/>your own version]
  P --> B[Board review<br/>doshomikielts.com/dev/board]
  B -->|accepted| W
  R[Roadmap<br/>where is this all going?] -.-> W
```

## The one rule

Read the real system ([DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro))
to understand an idea, then close the tab and write your own version. These
docs explain designs and contracts on purpose, not finished code.
