# Week 2: System research

Week 1 told you whether a developer can use and evaluate the product. Week 2
tells you whether they can think like a software engineer. You get
**read-only** access to [`DoshomikIELTS/intro`](https://github.com/DoshomikIELTS/intro)
and the [system design handbook](../system-design/README.md), and connect
what you observed on the live site to how it's actually built.

## Assignment A: component exploration

Each developer is assigned one component — examples, not an assumption
about exactly how the real codebase is organised:

- Authentication and user management
- The vocabulary and learning features
- A mock-test or practice-player interface
- The user dashboard and progress tracking

Your lead will tell you which one, and point you at where it lives in the
real repo.

## Assignment B: architecture investigation

Document, for your assigned component:

1. What does this component do?
2. Where does its frontend implementation live?
3. How does it communicate with the backend?
4. What data does it consume or modify?
5. What are its dependencies?
6. What happens when something goes wrong?
7. What tests currently cover it?
8. What could be improved?

## Assignment C: technical research

Take one or two genuine issues from your Week 1 bug reports that touch this
component (or the closest component you can find one for) and investigate
possible solutions:

- A root-cause hypothesis
- The relevant source-code locations
- Possible solutions, with their advantages and disadvantages
- A recommended approach
- A testing strategy

You don't necessarily need to implement the fix yet — this assignment is
about diagnosis and judgment, Doshomik Lab (and later, production work) is
where you'll practise shipping the fix.

## Deliverable

[The technical system assessment template](templates/technical-system-assessment.md),
filled in for your assigned component.

**One important distinction:** Week 1 alone only tests black-box product
QA. This week is what actually tells a reviewer whether you understand a
real system — don't skip straight to "recommendations" without reading the
actual code.

## Review questions

- Walk a reviewer through your component's data flow for one concrete
  action, from the user's click to wherever the data ends up.
- What would break elsewhere if your component's main dependency changed
  its contract (its inputs, outputs or behaviour)?
- For your Assignment C issue: why do you believe your root-cause
  hypothesis is correct, and what would prove you wrong?

## Submission

Follow [the assessment phase's submission guidance](README.md#submitting):
reports live in your own repo, linked from your board.
