---
layout: essay
type: essay
title: "The usage of AI in ICS 314 and my experience"
# All dates must be YYYY-MM-DD format!
date: 2026-12-15
published: True
labels:
  - Questions
  - Answers
---

# Design Patterns: Finding the Right Solution

Finding a bathroom on campus is much easier when you have a map. Similarly, solving programming problems is easier when you have established solutions to follow. While developing our final project, Manoa Bathroom Finder, I learned how design patterns help simplify software development.

## A Blueprint for Better Code

Design patterns are reusable solutions to commonly occurring software design problems. Rather than providing exact code, they provide a blueprint for organizing software. They are generally divided into three categories: creational, structural, and behavioral patterns. Each helps developers solve different problems without starting from scratch.

## Patterns in Action

One pattern used in our project is the **Singleton pattern**. We use a variation of this pattern to reuse a `PrismaClient` instance during development, preventing unnecessary instances from being created.

Our project also uses the **Adapter pattern** through `PrismaPg`, which allows Prisma to communicate with PostgreSQL without requiring us to implement the underlying database communication ourselves.

Another example is the **Provider pattern**. We use NextAuth's `SessionProvider` to make authentication information accessible throughout our application without manually passing session data between components.

## Reinventing the Wheel

Working on this project helped me realize how often design patterns appear in everyday programming, even when we do not recognize them. They help make our code more organized, reusable, and maintainable.

Just as Manoa Bathroom Finder helps students avoid wandering around campus, design patterns help developers avoid wandering through unnecessary complexity in their code.