# Learning path

A week-by-week study plan for rebuilding Doshomik IELTS. Each task issue says
**what** to build. This path says **what to learn first**, in what order,
where to read about it, and how to check you have understood it.

| Week | Path | Tasks |
|---|---|---|
| 0 | [Prerequisites](week-0-prerequisites.md) | Before Task 1 |
| 1 | [Foundations: design system and app shell](week-1-foundations.md) | 1, 2 |
| 2 | [Data and auth](week-2-data-and-auth.md) | 3, 4, 5 |
| 3 | [Learning engine](week-3-learning-engine.md) | 6, 7, 8 |
| 4 | [Progress and content](week-4-progress-and-content.md) | 9, 10 |

## How each task section is laid out

| Part | Use it to |
|---|---|
| **Learn first** | Study these concepts, in this order, before writing code |
| **Read** | Official docs worth your time (skip the rest) |
| **In the real system** | The production files and the [system design chapter](../system-design/README.md) that explain the same idea |
| **Build order** | A suggested order of small commits |
| **Self-check** | Questions a reviewer may ask. Answer them out loud before you submit |
| **Common mistakes** | What earlier students got wrong |
| **Stretch** | Optional extras if you finish early. Never required for acceptance |

## How to study

1. **Concept before code.** Spend the first hour of a task on "Learn first".
   Write down, in your own words, what each concept is for.
2. **Read the real system second.** Open the files listed in the issue. Find
   the one idea that matters (a token, a hook, a state machine). Close the tab.
3. **Build in thin slices.** Get the smallest version working end to end,
   deploy it, then add details. A working ugly version beats a beautiful
   half version.
4. **Test the logic, check the UI.** Pure functions get unit tests. Screens
   get checked by hand on a phone, with the keyboard and in dark mode.
5. **Explain it.** Fill in "What I learned" in the PR template. If you cannot
   explain a line, rewrite it until you can.

## Dependency map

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

## Free resources used throughout

| Topic | Resource |
|---|---|
| Web basics | [MDN Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development) |
| JavaScript | [javascript.info](https://javascript.info/) |
| TypeScript | [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) |
| React | [react.dev Learn](https://react.dev/learn) |
| Next.js | [Next.js docs (App Router)](https://nextjs.org/docs/app) and the [Next.js Learn course](https://nextjs.org/learn) |
| Tailwind v4 | [tailwindcss.com/docs](https://tailwindcss.com/docs) |
| Prisma | [Prisma docs](https://www.prisma.io/docs) |
| PostgreSQL | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) |
| Better Auth | [better-auth.com/docs](https://www.better-auth.com/docs) |
| Zod | [zod.dev](https://zod.dev/) |
| Vitest | [vitest.dev/guide](https://vitest.dev/guide/) |
| Accessibility | [web.dev Learn Accessibility](https://web.dev/learn/accessibility) and [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) |
| Security | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) |
| Git | [Pro Git book](https://git-scm.com/book/en/v2) |
