# Software design principles

> Code is written for humans.

The goals are **readability** and **maintainability**. Every other principle serves those two.

## Where they come from

1. **Luis Fernández Muñoz**, my professor at the Universidad Politécnica de Madrid. His principles are the backbone of mine, and their original Spanish names appear in brackets.
2. **My own practice**, which adds Kent Beck's rule of symmetry and treats testability as a first-class concern.

SOLID is not one of the sources. It's the vocabulary most people know, so I keep [a mapping to it](#solid-as-a-reference) to explain these principles to someone who thinks in SOLID. But it falls short of them. Kent Beck's rules of simple design aren't a source either, but they're much closer to mine, so I keep [a mapping to them](#becks-rules-of-simple-design) too.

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

**At its interface, for decoupling:**

- **Abstraction (Abstracción).** The interface offers only the behaviour that's essential to use it.
- **Encapsulation (Encapsulamiento):**
  - **Self-protection (Autoprotección).** It guards against misuse at its boundary: guard clauses, validation, pattern matching.
  - **Hiding (Ocultación).** Every implementation detail that isn't essential to use it stays hidden.

**Between modules, for cohesion:**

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

## SOLID as a reference

| SOLID | Closest principles |
|---|---|
| **S**ingle responsibility | Cohesion + Decoupling |
| **O**pen/closed | Extensibility |
| **L**iskov substitution | Substitution |
| **I**nterface segregation | Abstraction + Hierarchy |
| **D**ependency inversion | Abstraction + Hierarchy |

Where it falls short:

- **It says nothing about readability.** Uniqueness, uniformity and minimization, the principles that make code easy to read, have no counterpart in SOLID.
- **It says nothing about testability**, or about domain and technology vocabulary.
- **It describes goals, not structure.** "One reason to change" says what to aim for, not what the code looks like when it gets there; cohesion and decoupling do.
- **It's centred on classes and inheritance.** These principles apply to any module, in any paradigm.

## Beck's rules of simple design

Kent Beck's four rules of simple design, in priority order ([Fowler, 2015](#sources)), map almost one to one onto my principles:

| Rule | Closest principles |
|---|---|
| **Passes the tests** | Testability |
| **Reveals intention** | Readability |
| **No duplication** | Uniqueness |
| **Fewest elements** | Minimization |

- **Passing the tests comes first.** The order of the next two matters little: they refine each other.
- **Fewest elements is [YAGNI](yagni.md) in code**: nothing the other three rules don't need.
- **They cover what SOLID misses**, readability and testability, but say little about modularity and encapsulation, which SOLID does cover.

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

- Luis Fernández Muñoz, software design courses at the Universidad Politécnica de Madrid.
- Kent Beck, *Tidy First?* (O'Reilly, 2023), for normalizing symmetries.
- Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices* (Prentice Hall, 2002), for SOLID, as a reference.
- Martin Fowler, [*BeckDesignRules*](https://martinfowler.com/bliki/BeckDesignRules.html) (martinfowler.com, 2015), for Beck's rules of simple design, as a reference.
- Robert C. Martin, *Clean Code* (Prentice Hall, 2008).
