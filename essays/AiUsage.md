---
layout: essay
type: essay
title: "The usage of AI in ICS 314 and my experience"
# All dates must be YYYY-MM-DD format!
date: 2026-12-15
published: True
labels:
  - AI
  - Answers
---

## Intro

### I. Introduction:


Artificial Intelligence has become increasingly popular over the past few years. Many people use AI to find information, generate ideas, and help with everyday tasks. Tools such as ChatGPT allow users to ask questions and receive answers within seconds. Throughout ICS 314, I have mainly used ChatGPT as a resource when I needed help understanding assignments or needed help with solving coding problems (mainly with my bad code).

## II. Personal Experience with AI:

1. Experience quizzes e.g. E18
-   I used Chat in some quizzes to help explain why some of my logic for the experience quiz does not work.
1. Quizzes
-  
Essays
Final project
Learning a concept / tutorial
Answering a question in class or in Discord
Asking or answering a smart-question
Coding example e.g. “give an example of using Underscore .pluck”
Explaining code
Writing code
Documenting code
Quality assurance e.g. “What’s wrong with this code <code here>” or “Fix the ESLint errors in <code here>”
Other uses in ICS 314 not listed
## Patterns in Action

One pattern used in our project is the **Singleton pattern**. We use a variation of this pattern to reuse a `PrismaClient` instance during development, preventing unnecessary instances from being created.

Our project also uses the **Adapter pattern** through `PrismaPg`, which allows Prisma to communicate with PostgreSQL without requiring us to implement the underlying database communication ourselves.

Another example is the **Provider pattern**. We use NextAuth's `SessionProvider` to make authentication information accessible throughout our application without manually passing session data between components.

## Reinventing the Wheel

Working on this project helped me realize how often design patterns appear in everyday programming, even when we do not recognize them. They help make our code more organized, reusable, and maintainable.

Just as Manoa Bathroom Finder helps students avoid wandering around campus, design patterns help developers avoid wandering through unnecessary complexity in their code.