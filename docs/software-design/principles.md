# Software design principles

> Code is written for humans.

The goals are **readability** and **maintainability**. Every other principle serves those two.

## Where they come from

My principles bring together three sources:

1. **SOLID** (Robert C. Martin): the most widely known design principles.
2. **Luis Fernández Muñoz**, my professor at the Universidad Politécnica de Madrid. His principles are the backbone of mine, and their original Spanish names appear in brackets.
3. **My own practice**, which adds Kent Beck's rule of symmetry and treats testability as a first-class concern.

The key idea: **SOLID describes goals; these principles describe the structural properties that reach them.** "A class should have one reason to change" says what to aim for. Cohesion and decoupling say what the code looks like when it gets there.

## The principles

### Readability (Legibilidad)

Maximum understandability in every aspect.

- **Uniqueness (Unicidad).** One concept, one representation. No duplicated logic or intent.
- **Uniformity (Uniformidad).** A minimal set of criteria, applied everywhere: consistent names, structures and patterns. Normalize symmetries (Kent Beck): things that are the same look the same, and things that are different look different.
- **Minimization (Minimización).** The minimal necessary extension. No dead code, no redundant comments, no speculative generality. If it can't be justified now, it goes.

### Modularity (Modularidad)

Separate modules for each concern, connected through their interfaces.

**Inside each module:**

- **Cohesion (Cohesión).** Its collaborators are closely related by a single concern.
- **Decoupling (Desacoplamiento).** It depends on a small set of collaborator interfaces.
- **Granularity (Granularidad).** It is small in every dimension: function length, class size, file size.

**At its interface (encapsulation):**

- **Abstraction (Abstracción).** The interface offers only the behaviour that's essential to use it.
- **Self-protection (Autoprotección).** It guards against misuse at its boundary: guard clauses, validation, pattern matching.
- **Hiding (Ocultación).** Every implementation detail that isn't essential to use it stays hidden.

**Between modules:**

- **Hierarchy (Jerarquización).** Modules and classes are organized in hierarchies that make the system easier to understand.
- **Domain (Dominio).** Names and structures reflect the vocabulary of the business (analysis).
- **Technology (Tecnología).** Names and structures reflect the vocabulary of the technology (design).
- **Extensibility (Extensibilidad).** New behaviour comes with new code, modifying existing code as little as possible.
- **Generalization (Generalización).** General modules own what's common to a concern; inheritance expresses *is-a* relationships.
- **Specialization (Especialización).** Each compatible module owns exactly one alternative of a concern; polymorphism lets each one answer the same message its own way.
- **Substitution (Sustitución).** Any module can be replaced by a compatible one without changing how the system behaves.

### Testability (Testabilidad)

A quality attribute essential to maintainability.

- Every module can be tested in isolation, automatically.
- Expected behaviour can be verified without depending on implementation details.
- A change can't silently break existing behaviour.
- **Hard to test means badly designed.** Testability problems reveal design problems.

### Maintainability (Mantenibilidad)

Not a separate principle: it's what emerges when all the others are in place.

## SOLID and my principles

| SOLID | Goal | Principles that reach it |
|---|---|---|
| **S**ingle responsibility | One reason to change | Cohesion + Decoupling |
| **O**pen/closed | Extend without modifying | Extensibility |
| **L**iskov substitution | Safe substitution | Substitution |
| **I**nterface segregation | Focused interfaces | Hierarchy + Specialization |
| **D**ependency inversion | Depend on abstractions | Abstraction + Hierarchy |

## In practice

The rules I apply every time I write or review code:

1. **Name things after domain concepts**, not technical roles: `OrderCalculator`, not `Manager`.
2. **No abbreviations.** Full words in identifiers, fields, keys, API contracts, columns and tests: `latitude`, not `lat`. Only well-established acronyms (`id`, `url`, `json`, `api`) or names imposed by something I can't change.
3. **One level of abstraction per function.** If high and low level mix, split them.
4. **Small functions.** If it doesn't fit on one screen, it probably does too much.
5. **Guard clauses at the top.** Fail fast, return early, avoid nesting.
6. **Inject dependencies**, don't create them. Depend on abstractions.
7. **Symmetry in structure.** Parallel concepts look parallel.
8. **No comments by default.** Names, small functions and tests carry the meaning; a test name and its failure message can carry the why. A comment only when the code can't say something essential, such as a non-obvious external constraint, or for a known shortcut marked `TODO:`.
9. **Tests are first-class code.** If something is hard to test, fix the design.

## Clean Code, as context

Robert C. Martin's *Clean Code* gives practical heuristics that support these principles: meaningful names (Readability, Domain), small functions (Granularity), one level of abstraction (Abstraction), no comments that repeat the code (Minimization), guard clauses (Self-protection), tests as first-class citizens (Testability). It's a useful reference, but it isn't their foundation.

## Sources

- Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices* (Prentice Hall, 2002), for SOLID.
- Robert C. Martin, *Clean Code* (Prentice Hall, 2008).
- Luis Fernández Muñoz, software design courses at the Universidad Politécnica de Madrid.
- Kent Beck, *Tidy First?* (O'Reilly, 2023), for normalizing symmetries.
