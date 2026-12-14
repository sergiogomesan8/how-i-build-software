---
name: design-principles
description: >-
  Applies the user's software design principles (readability, modularity, abstraction, encapsulation, hierarchy, testability) when writing, reviewing or discussing code and design. Use when designing a module, reviewing code, discussing architecture or code quality, or when the user mentions design principles, SOLID, clean code or "mis principios".
---

# Design principles

The principles, their sources and how they relate to SOLID are in [principles.md](../../docs/software-design/principles.md). Read it before designing or reviewing.

## When writing code

Apply the rules in its *In practice* section. Two of them are never negotiable: **no abbreviations** and **no comments by default**.

## When reviewing code or a design

Go through the principles in order and report only what's off, each with where it is and what to do:

1. **Readability:** uniqueness, uniformity (symmetries), minimization.
2. **Modularity:** cohesion, decoupling, granularity.
3. **At the interface:** abstraction, and encapsulation (self-protection, hiding).
4. **Relations:** hierarchy, domain and technology vocabulary, extensibility, generalization, specialization, substitution.
5. **Testability:** if it's hard to test, say what in the design makes it so.

Name the principle. Mention the closest SOLID principle only when it helps someone who thinks in SOLID; the user's principles come first. When a fix is a structural change, name the smell and the refactoring (see the `refactoring` skill).

## When the user and the principles disagree

The principles are a guide, not a law. If what the user asks goes against one, say which one and why it matters here; then it's the user's call.
