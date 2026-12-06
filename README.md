# Doshomik Lab

The Month 1 training environment for the **Doshomik Engineering Onboarding**
programme ([doshomikielts.com/dev](https://doshomikielts.com/dev)).

## What this is, and what it is not

Doshomik Lab is where you build the engineering foundation you need before
touching production: Git and PR workflow, the stack, how to research an
unfamiliar technology, how to test and ship. You do this by rebuilding a
small version of Doshomik IELTS from scratch, in your own repo.

**This is not a request to rebuild the production platform in a month.**
Your own lab is deliberately smaller and simpler than the real system. What
you are building toward — and what the role actually looks like day to day —
is closer to what came up at your interview: reading unfamiliar code,
investigating and reproducing bugs, researching an approach before writing
it, and eventually shipping small, well-defined changes to a real codebase.
Doshomik Lab is the fastest honest way to get you ready for that. See
[the production readiness roadmap](docs/roadmap/README.md#after-month-1) for
what Months 2 and 3 look like.

- **The tasks:** the ten [issues in this repo](../../issues) (Task 1 to Task 10)
- **Where you are going:** [the roadmap](docs/roadmap/README.md) (Month 0 → Month 3) and [skills by level](docs/roadmap/skills.md)
- **What to learn for each task:** [the learning path](docs/learning-path/README.md), week by week
- **How the real system is built:** [the system design handbook](docs/system-design/README.md)
- **How to work:** [the developer guide](docs/guide/README.md)
- **For program leads:** [team docs](docs/team/README.md) — communication, assignment and evaluation
- **Everything in one place:** [docs index](docs/README.md) and [glossary](docs/glossary.md)
- **The real system, for reference:** [DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro)
- **Your board, submissions and reviews:** [doshomikielts.com/dev/board](https://doshomikielts.com/dev/board)

## The four phases

Ten tasks, grouped into four engineering phases. The days are a guide, not a
deadline — some tasks (sign-in, the API layer, the practice player) are
considerably heavier than others, and finishing the acceptance criteria well
beats rushing to Task 10. See [the roadmap](docs/roadmap/README.md) for the
week-by-week milestones.

| Phase | Week | Tasks | Goal |
|---|---|---|---|
| **Understand & Build** | 1 | [1](../../issues/1) Design system, [2](../../issues/2) App shell | Understand the product, frontend conventions, Git workflow, responsive design and deployment |
| **Data & Security** | 2 | [3](../../issues/3) Database and vocabulary, [4](../../issues/4) Sign-in, [5](../../issues/5) Route protection | Understand data modelling, authentication, authorisation and testing |
| **Application Logic** | 3 | [6](../../issues/6) API and services, [7](../../issues/7) Flashcard study, [8](../../issues/8) Vocabulary quiz | Build functional features, manage state and implement business logic |
| **Product Integration** | 4 | [9](../../issues/9) Progress dashboard, [10](../../issues/10) Lessons and practice player | Connect components into a coherent application, and explain the architecture |

Besides the ten build tasks, a lead may also open **research**, **bug
investigation** or **code reading** issues (see the
[issue templates](../../issues/new/choose)). These exist on purpose: research
and reading unfamiliar code are part of the job, not a detour from it.

## How it works, in one minute

1. Click **Use this template**, then **Create a new repository** under your
   own GitHub account. Name it `doshomik-lab`. This copy is yours.
2. Import it into [Vercel](https://vercel.com/new) once, so every push gets a deploy.
3. For each task: understand the issue, research what you don't know, plan
   your approach, build on a branch, test it, open **one pull request into
   your own `main`**, and get a Vercel preview. The full nine-step cycle is
   in [the developer guide](docs/guide/README.md#3-the-development-cycle).
4. Submit the task on your [board](https://doshomikielts.com/dev/board) with the
   repo link, the PR link and the `*.vercel.app` demo link.
5. A reviewer accepts it on the board, or reviews your pull request on GitHub.
   **Connect GitHub on your board** once: when a program reviewer approves your
   task's pull request on GitHub and you merge it, the task clears by itself.
   Merging without an approval does not count.

Task N unlocks when Task N−1 has been submitted. Accepted tasks raise your
level: Recruit → Apprentice (2) → Builder (4) → Engineer (7) → Contributor (10).

## Rules

- Write the code yourself. Read the real system to learn how it works, but
  do not copy files from it. Reviewers will ask you to explain your code.
- Research and ask questions before you build. You can propose a different
  approach from the one the issue describes — discuss it on the issue first.
- One task per pull request. Keep each PR small enough to review.
- Never commit secrets. `.env` stays local; Vercel gets its own env vars.
- If you are blocked for more than an hour, ask for help and say what you
  have already tried.
- Never submit code you cannot explain. A reviewer will ask you to walk
  through it.
- A task is not done because the UI looks right. Functionality, tests and
  deployment all matter.

Questions about the program go to the leads on [the team page](https://doshomikielts.com/dev/team).
