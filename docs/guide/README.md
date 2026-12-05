# Developer guide

Everything you need to finish the ten Doshomik Lab tasks. Read it once before
Task 1 and come back when you get stuck.

For what to study before each task, see the [learning path](../learning-path/README.md).
For how the real system works, see the [system design handbook](../system-design/README.md).

## 1. Set up

You need:

- Node.js 20 or 22 and npm
- Git and a GitHub account
- PostgreSQL 16 for Tasks 3 to 10, either installed locally or a free cloud
  database (Neon or Supabase). Use a cloud database for your Vercel deploy.
- A Vercel account (free) linked to your GitHub

Create your copy:

1. On this repo, click **Use this template → Create a new repository**.
   Owner: your account. Name: `doshomik-lab`. Public.
2. Clone it and keep this guide open in another tab.
3. Task 1 creates the Next.js app inside your copy. From then on, every task
   is a branch and a pull request.

## 2. The stack

The same stack as the real platform, so what you learn carries over:

| Layer | Choice |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript (strict) |
| Styling | Tailwind CSS v4 plus CSS custom properties (design tokens) |
| Database | PostgreSQL with Prisma 6 |
| Auth | Better Auth 1.x (social sign-in) |
| Validation | Zod |
| Tests | Vitest |
| Hosting | Vercel |

Do not add other libraries (state managers, UI kits, animation libraries)
unless a task says so. Ask a lead first if you think you need one.

## 3. Workflow for every task

```bash
git switch main && git pull
git switch -c task-03-database        # one branch per task
# ...build...
npm run lint && npm test && npm run build
git push -u origin task-03-database
```

Then:

1. Open a pull request **into your own `main`**. The PR template asks for
   what you built, how you tested it and screenshots (mobile and desktop).
2. Wait for the Vercel preview, then check it on your phone.
3. Submit on [your board](https://doshomikielts.com/dev/board): repo link, PR
   link and the `https://<something>.vercel.app` demo link. A video walkthrough
   (2 minutes max) is optional but helps reviewers.
4. Answer review comments with new commits on the same branch, then resubmit.
5. Merge once the task is accepted, or once a program reviewer approves the
   pull request on GitHub. If you have clicked **Connect GitHub** on your board,
   an approved and merged pull request clears the task automatically (the board
   checks GitHub when it loads, or click **Check GitHub now**). Use one pull
   request per task, opened from your own GitHub account into your own repo.

## 4. Conventions (same as production)

**Folders.** Keep layers apart:

```text
src/app/        pages and API routes (thin: parse input, call a service, return)
src/components/ UI only, no database calls
src/services/   business logic and database access
src/lib/        pure helpers (no I/O), easy to unit test
src/hooks/      client state for interactive screens
src/tests/      Vitest tests
```

**Commits.** `type: short description`, for example `feat: add flashcard swipe`,
`fix: keep dark mode on reload`, `test: cover route classification`.

**Code.**

- TypeScript strict. No `any`, `@ts-ignore` or `@ts-expect-error`.
- Validate every API input with Zod. Never trust the client.
- No inline styles. Use tokens and Tailwind classes.
- Mobile first: design at 360px wide, then scale up.
- Accessible: real buttons and links, labels on inputs, visible focus,
  keyboard support, contrast that passes WCAG AA in both themes.

**Definition of done** for every task:

- [ ] The acceptance criteria in the issue are met
- [ ] `npm run lint`, `npm test` and `npm run build` pass
- [ ] The Vercel demo works on a phone and in dark mode
- [ ] New logic has tests
- [ ] The PR description is filled in

## 5. Learn from the real system

The production code is public at
[DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro). Each task
lists the files to read. Read them to understand the idea, then close the tab
and write your own version. Your lab should be smaller and simpler, which is
fine. Reviewers check that you understand your code, not that it matches ours.

## 6. Getting help

- Stuck for an hour: ask in the team channel with what you tried.
- A task is unclear: comment on its issue in this repo.
- Review feedback you disagree with: reply on your PR and explain why.
