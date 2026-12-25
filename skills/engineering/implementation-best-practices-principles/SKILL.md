---
name: implementation-best-practices-principles
description: "Core software engineering principles: DRY, KISS, YAGNI, conflict resolution, priority stack, and quick reference. Use when writing, reviewing, or refactoring code, balancing competing principles, or asking about clean-code fundamentals."
license: MIT
---

> Source: split from `implementation-best-practices` (author: claudekit, version 2.0.0, license: MIT; not found in upstream `mattpocock/skills`, maintained in this fork of `mattpocock/skills`).

References for this skill:
- [references/dry-kiss-yagni.md](references/dry-kiss-yagni.md) — read for deep-dive DRY, KISS, and YAGNI guidance and examples.
- [references/apply-vs-bend-dry-kiss-yagni.md](references/apply-vs-bend-dry-kiss-yagni.md) — read for JavaScript apply-vs-bend examples for DRY, KISS, and YAGNI.

# Implementation Best Practices

Comprehensive reference for software engineering principles and best practices. Use these as guardrails when writing, reviewing, or refactoring code.

## When to Use

- Writing new code or features
- Refactoring existing code
- Code reviews and quality audits
- Architecture and system design
- Mentoring or explaining coding standards
- User asks about clean code, design principles, or best practices

## Quick Reference: Principles

| Principle | Acronym | One-Liner |
|-----------|---------|-----------|
| Don't Repeat Yourself | DRY | Every piece of knowledge has a single, unambiguous representation |
| Keep It Simple, Stupid | KISS | Simplicity is the ultimate sophistication |
| You Aren't Gonna Need It | YAGNI | Don't build it until you need it |
| Single Responsibility | SRP | One class/function = one reason to change |
| Open/Closed | OCP | Extend, don't modify |
| Liskov Substitution | LSP | Subtypes must be substitutable for base types |
| Interface Segregation | ISP | Small, focused interfaces |
| Dependency Inversion | DIP | Depend on abstractions, not concretions |
| Law of Demeter | LoD | Only talk to immediate neighbors |
| Single Level of Abstraction | SLAP | Don't mix abstraction levels in one function |
| Prefer Isolated Tests | PIT | Tests must be independent |
| Boy Scout Rule | BSR | Leave code better than you found it |
| Composition over Inheritance | CoI | Build with small parts, not deep hierarchies |
| Convention over Configuration | CoC | Sensible defaults beat explicit config |
| Information Expert | GRASP-IE | Assign responsibility to the class that has the data |
| Creator | GRASP-C | Who creates an object? The one that aggregates/contains it |
| Controller | GRASP-Ctrl | One object coordinates a use case |
| Low Coupling | GRASP-LC | Minimize dependencies between classes |
| High Cohesion | GRASP-HC | Keep classes focused on a single purpose |
| Polymorphism | GRASP-P | Handle type behavior without conditionals |
| Pure Fabrication | GRASP-PF | Non-domain class for technical concerns (repo, serializer) |
| Indirection | GRASP-I | Decouple via intermediary (event bus, adapter, proxy) |
| Protected Variations | GRASP-PV | Shield the system from unstable variation points |

## How to Apply These Principles

### Before Writing Code
1. **KISS** — Start with the simplest solution that could work
2. **YAGNI** — Build only what's needed right now
3. **SRP** — Identify responsibilities; one per class/function
4. **GRASP-IE** — Ask "who has the data?" when assigning responsibilities

### While Writing Code
5. **DRY** — Extract duplicated logic into reusable units
6. **SLAP** — Keep functions at a single level of abstraction
7. **OCP** — Design for extension (use interfaces, strategy pattern)
8. **DIP** — Inject dependencies via interfaces/abstractions
9. **GRASP-LC / GRASP-HC** — Keep coupling low, cohesion high

### While Designing Architecture
10. **SOLID** — Apply all five principles across your modules
11. **GRASP** — Use Creator, Controller, Protected Variations for responsibility assignment
12. **LoD** — Minimize the knowledge objects have about each other
13. **CoI** — Prefer composition; avoid deep inheritance trees
14. **ISP** — Define narrow, purpose-specific interfaces

### While Testing
15. **PIT** — Isolate tests; no interdependencies
16. **TDD** — Red → Green → Refactor cycle (see testing.md for when to adapt)

### While Maintaining Code
17. **BSR** — Small incremental improvements always (see detailed guidance below)
18. **CoC** — Follow established conventions (see detailed guidance below)

## Sub-topic Routing

| Topic | Reference File |
|-------|----------------|
| SOLID deep-dive + pitfalls | [references/solid.md](references/solid.md) |
| DRY, KISS, YAGNI with examples | [references/dry-kiss-yagni.md](references/dry-kiss-yagni.md) |
| GRASP (9 principles, full guide) | [references/grasp.md](references/grasp.md) |
| Design patterns catalog (JS examples) | [references/design-patterns.md](references/design-patterns.md) |
| Code smell checklist | [references/code-smells.md](references/code-smells.md) |
| Refactoring techniques | [references/refactoring.md](references/refactoring.md) |
| Testing best practices + TDD challenges | [references/testing.md](references/testing.md) |
| Naming conventions | [references/naming.md](references/naming.md) |
| Modern architecture patterns | [references/architecture-patterns.md](references/architecture-patterns.md) |


## Split Skill Family

Original sub-topics from `implementation-best-practices` now live in these sibling skills:

- `implementation-best-practices-principles` — overview, DRY/KISS/YAGNI, conflict resolution, priority stack, further reading
- `implementation-best-practices-solid` — SRP, OCP, LSP, ISP, DIP (`solid.md`, apply-vs-bend JS examples)
- `implementation-best-practices-design-patterns` — GRASP, GoF design patterns, Law of Demeter (`grasp.md`, `design-patterns.md`)
- `implementation-best-practices-architecture` — modern architecture patterns, Convention over Configuration (`architecture-patterns.md`)
- `implementation-best-practices-refactoring` — refactoring techniques, code smells, Boy Scout Rule, SLAP (`refactoring.md`, `code-smells.md`)
- `implementation-best-practices-testing` — testing best practices, PIT, TDD (`testing.md`)
- `implementation-best-practices-naming` — naming conventions (`naming.md`)

## Conflict Resolution — When Principles Clash

Principles often pull in opposite directions. Here's how to resolve the most common conflicts:

| Conflict | Resolution | Reasoning |
|----------|------------|------------|
| **DRY vs YAGNI** | YAGNI wins for ≤2 instances, DRY wins for 3+ | Wait for Rule of Three before abstracting |
| **DRY vs KISS** | KISS wins when the abstraction is harder than the duplication | Don't DRY yourself into complexity |
| **KISS vs OCP** | KISS wins when there's only 1-2 variants | Don't abstract for a single case |
| **SRP vs KISS** | SRP wins as code grows; KISS wins for small scripts | Don't split a 10-line handler into 5 files |
| **YAGNI vs OCP** | YAGNI wins until you actually need to extend | Build the extension point when the 2nd variant arrives |
| **LoD vs Simplicity** | LoD for behavior objects; skip for data objects (DTOs, JSON) | Demeter is about behavior encapsulation, not data access |
| **ISP vs KISS** | KISS wins in JS — use TS interfaces or JSDoc instead of creating many files | JS doesn't have formal interfaces; don't simulate them poorly |

### Universal Priority Stack

When in doubt, prioritize in this order:

```
1. 🏆 CORRECTNESS    — Does it work? Is it bug-free?
2. 📖 READABILITY    — Can the next developer understand it?
3. ✨ SIMPLICITY     — Is it as simple as possible? (KISS)
4. 🔧 MAINTAINABILITY — Can it evolve without pain? (DRY, SOLID)
5. ⚡ PERFORMANCE    — Only optimize when measured (YAGNI)
```

> **Rule of thumb:** If following a principle makes the code HARDER to understand, you're applying it wrong. Principles serve readability, not the other way around.

---

## Further Reading

Curated resources for deeper exploration. Principles are best understood through multiple framings — each resource below offers a different perspective.

### Foundational Books
- **Clean Code** — Robert C. Martin (Uncle Bob). The canonical reference for code-level principles.
- **The Pragmatic Programmer** — Andy Hunt & Dave Thomas. Where DRY originated. Holistic view of software craft.
- **Design Patterns: Elements of Reusable OO Software** — GoF (Gang of Four). The original patterns catalog.
- **Refactoring** — Martin Fowler. The definitive guide to improving code structure safely.
- **Applying UML and Patterns** — Craig Larman. Where GRASP originated.

### Online Resources
- [SOLID, DRY, KISS, YAGNI — Engineering Principles (mohitkhare.me)](https://mohitkhare.me/blog/solid-dry-kiss-yagni/) — Practical guide with examples
- [Engineering with SOLID, DRY, KISS, YAGNI, and GRASP (idatamax.com)](https://idatamax.com/blog/engineering-with-solid-dry-kiss-yagni-and-grasp) — SOLID as "forces pulling design toward sustainability"
- [Software Design Principles (workat.tech)](https://workat.tech/machine-coding/tutorial/software-design-principles-dry-yagni-eytrxfhz1fla) — Clean, concise reference
- [Demystifying Software Development Principles (Level Up Coding)](https://levelup.gitconnected.com/demystifying-software-development-principles-dry-kiss-yagni-solid-grasp-and-lod-8606113c0313) — Covers GRASP + LoD alongside SOLID
- [DRY, KISS & YAGNI Guide (Boldare)](https://www.boldare.com/blog/kiss-yagni-dry-principles) — Business perspective on when principles matter

### Modern Architecture
- [Modular Monolith primer (Kamil Grzybek)](https://www.kamilgrzybek.com/blog/modular-monolith-primary-architecture) — The case for structured monoliths
- [Martin Fowler: Microservices](https://martinfowler.com/articles/microservices.html) — When and why to adopt microservices
- [AWS Serverless Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) — Lambda-specific patterns
- [Module Federation docs](https://module-federation.github.io/) — Micro-frontends with Webpack 5
- [OpenAPI Specification](https://swagger.io/specification/) — API-First design reference

### Mindset
> "SOLID principles are not rigid rules — they are **forces pulling design toward sustainability**. The art is knowing which force to apply and when to let go." — [idatamax.com](https://idatamax.com/blog/engineering-with-solid-dry-kiss-yagni-and-grasp)
>
> "Any fool can write code that a computer can understand. Good programmers write code that **humans** can understand." — Martin Fowler
