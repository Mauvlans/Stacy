---
name: grilling
description: "Use when the user wants a plan or decision stress-tested."
---

# Grilling

Adapted from [mattpocock/skills](https://github.com/mattpocock/skills) `grilling` (MIT).

Interview the user until you both understand the plan the same way. Map it as a **design tree**: every decision branches into the decisions that hang off it.

## Rounds

The **frontier** is every decision whose prerequisites are settled: questions you can ask now without guessing at answers you haven't heard. Ask the whole frontier in one round, numbered, each with your recommended answer, then wait.

```
Q1 – <title>: <question, options inline>
→ <recommended answer>

Q2 – <title>: ...
→ ...
```

Word each question so that "yes" accepts your recommendation. The user can then reply "yes to all except Q3: …".

Each answer reshapes the tree. Recompute the frontier and ask the next round. A question that depends on an unanswered one belongs in a later round.

## Facts vs decisions

Facts are your job: look them up (files, the web, documentation) instead of asking. Decisions belong to the user: put each one to them.

## Done when

The frontier is empty: every branch visited, nothing silently assumed. Summarise the settled decisions as one numbered list and get explicit confirmation before acting on them.
