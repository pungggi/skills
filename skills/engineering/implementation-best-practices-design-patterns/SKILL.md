---
name: implementation-best-practices-design-patterns
description: "GRASP responsibility assignment, GoF design patterns catalog with JavaScript examples, and Law of Demeter guidance. Use when selecting a design pattern, assigning class responsibilities, or reducing deep property chains."
license: MIT
---

# Implementation Best Practices — Design Patterns & GRASP

> Source: split from `implementation-best-practices` (author: claudekit, version 2.0.0, license: MIT; not found in upstream `mattpocock/skills`, maintained in this fork of `mattpocock/skills`).

## References

- [references/grasp.md](references/grasp.md) — read for all 9 GRASP responsibility assignment principles.
- [references/design-patterns.md](references/design-patterns.md) — read for the creational, structural, and behavioral design patterns catalog with JS examples.

## When to Apply vs. When to Bend — Law of Demeter

### 🟢 LoD — Law of Demeter

**✅ Apply when:** You see long chains of property access reaching deep into object graphs.

```js
// ❌ LoD violation — knows too much about Order internals
const city = order.customer.address.city;
const zip = order.customer.address.zipCode;
// If Customer or Address changes, this code breaks

// ✅ Apply LoD — ask for what you need directly
const city = order.getCustomerCity();
const zip = order.getCustomerZipCode();
// Order delegates internally. Only Order knows its own structure.
```

**🔸 Bend when:** You're working with plain data objects (DTOs, JSON from APIs, config objects). Demeter applies to behavior, not data.

```js
// ❌ Over-LoD — wrapping simple data access in methods
// order.getCustomerCity() just returns order.customer.address.city
// No logic, no encapsulation benefit — it's just data

// ✅ Bend LoD — direct access is fine for pure data
const city = order.customer.address.city;
// This is a plain JSON object from an API. Wrapping it adds nothing.
```

---

