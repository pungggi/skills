---
name: implementation-best-practices-architecture
description: "Modern architecture patterns (modular monolith, microservices, serverless, micro-frontends, API-first) and Convention over Configuration guidance. Use when designing system architecture, service boundaries, or team conventions."
license: MIT
---

# Implementation Best Practices — Architecture & Conventions

> Source: split from `implementation-best-practices` (author: claudekit, version 2.0.0, license: MIT; not found in upstream `mattpocock/skills`, maintained in this fork of `mattpocock/skills`).

## References

- [references/architecture-patterns.md](references/architecture-patterns.md) — read when choosing or reviewing modern system architecture patterns and trade-offs.

## CoC — Convention over Configuration: Deeper Guidance

Conventions eliminate decisions. When everyone follows the same patterns, code becomes predictable and onboarding is faster.

### What Teams Should Standardize

| Category | Convention Example | Why It Matters |
|----------|-------------------|----------------|
| **Project structure** | `src/{modules,shared,config}` | Predictable file locations |
| **File naming** | `kebab-case` for files, `PascalCase` for classes | Consistent navigation |
| **Error handling** | Always throw typed errors, never raw strings | Consistent error responses |
| **Logging** | Structured JSON logs with correlation IDs | Searchable in production |
| **Commit messages** | Conventional Commits (`feat:`, `fix:`, `refactor:`) | Automated changelogs |
| **API responses** | `{ data, error, meta }` envelope | Consistent consumer code |
| **Environment config** | `.env` + validation schema (zod/joi) | Fail-fast on missing config |
| **Testing structure** | `__tests__/` or `*.test.js` co-located | Easy to find tests |
| **PR etiquette** | Max 400 lines, linked issue, screenshot for UI | Faster reviews |
| **Branch naming** | `feat/ISSUE-123-short-description` | Traceable to backlog |

### When to Configure Instead of Convent
- When the convention genuinely doesn't fit the use case (don't force it)
- When the team is cross-functional and conventions from one domain conflict with another
- When working in a brownfield project with existing patterns (consistency > perfection)

---

