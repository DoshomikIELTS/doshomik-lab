# Doshomik Lab

The Month 1 onboarding repo for the **Doshomik dev team program**
([doshomikielts.com/dev](https://doshomikielts.com/dev)).

In Month 1 you rebuild a small version of Doshomik IELTS from scratch, your
own "Doshomik Lab". You get ten tasks, one pull request each, and every task
ships as a live demo on Vercel. By the end you have built every core layer of
the real platform yourself, and you are ready to work in the production
codebase.

- **The tasks:** the ten [issues in this repo](../../issues) (Task 1 to Task 10)
- **Where you are going:** [the roadmap](docs/roadmap/README.md) (Month 0 → Month 3) and [skills by level](docs/roadmap/skills.md)
- **What to learn for each task:** [the learning path](docs/learning-path/README.md), week by week
- **How the real system is built:** [the system design handbook](docs/system-design/README.md)
- **How to work:** [the developer guide](docs/guide/README.md)
- **Everything in one place:** [docs index](docs/README.md) and [glossary](docs/glossary.md)
- **The real system, for reference:** [DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro)
- **Your board, submissions and reviews:** [doshomikielts.com/dev/board](https://doshomikielts.com/dev/board)

## The ten tasks

| # | Week | Task | You build |
|---|---|---|---|
| 1 | 1 | Design system | Next.js 15 lab with the Doshomik tokens, fonts and flash-free dark mode |
| 2 | 1 | App shell | Navbar that turns into a pill, mobile tab bar, footer and public pages |
| 3 | 2 | Database and vocabulary | Prisma schema, idempotent seed and the vocabulary pages |
| 4 | 2 | Sign-in | Better Auth social sign-in with learner rows created on sign-up |
| 5 | 2 | Route protection | Four-class route model, middleware and your first test suite |
| 6 | 3 | API and services | Study session and event APIs, word progress state machine, rate limits |
| 7 | 3 | Flashcard study | Flip, rate, keyboard shortcuts, swipe and haptics |
| 8 | 3 | Vocabulary quiz | Multiple choice with smart distractors and fuzzy typed answers |
| 9 | 4 | Progress dashboard | XP, streaks, spaced repetition and words due for review |
| 10 | 4 | Lessons and practice player | Markdown lesson renderer, exam-style player and your architecture write-up |

## How it works, in one minute

1. Click **Use this template**, then **Create a new repository** under your own
   GitHub account. Name it `doshomik-lab`. This copy is yours.
2. Import it into [Vercel](https://vercel.com/new) once, so every push gets a deploy.
3. For each task: branch, build, open **one pull request into your own `main`**,
   and get a Vercel preview.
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
- One task per pull request. Keep each PR small enough to review.
- Never commit secrets. `.env` stays local; Vercel gets its own env vars.
- Ask in the team channel when you are stuck for more than an hour.

Questions about the program go to the leads on [the team page](https://doshomikielts.com/dev/team).
