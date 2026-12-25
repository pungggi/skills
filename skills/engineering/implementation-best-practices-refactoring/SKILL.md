---
name: implementation-best-practices-refactoring
description: "Safe refactoring techniques, code smell detection checklist, Boy Scout Rule workflow, and SLAP guidance. Use when cleaning up legacy code, spotting code smells, simplifying nested functions, or making small incremental improvements."
license: MIT
---

# Implementation Best Practices — Refactoring & Code Quality

> Source: split from `implementation-best-practices` (author: claudekit, version 2.0.0, license: MIT; not found in upstream `mattpocock/skills`, maintained in this fork of `mattpocock/skills`).

## References

- [references/refactoring.md](references/refactoring.md) — read for structured refactoring techniques and workflows.
- [references/code-smells.md](references/code-smells.md) — read for the code smell detection checklist before refactoring.

## BSR — Boy Scout Rule: Deeper Guidance

The rule is simple but the practice requires judgment.

### What "Leave It Better" Looks Like in Practice

| Touch Point | Minimal BSR Improvement | Example |
|-------------|------------------------|--------|
| Fixing a bug | Rename a confusing variable nearby | `o.t` → `order.type` |
| Adding a feature | Extract a magic number into a constant | `0.9` → `DISCOUNT_RATE` |
| Reading code to understand it | Add a missing JSDoc or type annotation | Add `@param` to an unclear function |
| Code review feedback | Simplify a nested conditional | Replace nested if with guard clause |
| Updating a dependency | Fix a deprecation warning nearby | Replace `moment()` with native `Date` |

### What NOT to Do (BSR Anti-Patterns)
- Don't refactor code you didn't touch — it creates noisy diffs and merge conflicts
- Don't change code style in a bug fix PR — keep style changes in dedicated PRs
- Don't rewrite a function when a rename suffices
- Don't add tests for code you didn't change (separate PR)

### BSR Workflow
```
1. You touch code for reason X (bug fix, feature, review)
2. Look at the 10 lines around your change
3. Is there ONE small thing you can improve?
   ├─ Yes → Improve it (rename, extract constant, add guard clause)
   └─ No → Move on. Don't force it.
4. Run tests → still green
5. Commit your change + the small improvement together
```

---


## When to Apply vs. When to Bend — SLAP & BSR

### 🟢 SLAP — Single Level of Abstraction

**✅ Apply when:** A function mixes high-level business logic with low-level implementation details.

```js
// ❌ SLAP violation — mixes business logic with HTTP and DB details
async function handleSignup(req, res) {
  const { email, password } = req.body;                   // HTTP detail
  if (!email.includes('@')) return res.status(400).json(); // HTTP detail
  const hash = await bcrypt.hash(password, 10);            // Crypto detail
  await db.query('INSERT INTO users ...', [email, hash]);  // DB detail
  await sendEmail(email, 'Welcome!');                      // Email detail
  const token = jwt.sign({ email }, SECRET, { expiresIn: '1d' }); // Auth detail
  res.json({ token });                                     // HTTP detail
}

// ✅ Apply SLAP — each function at one level
async function handleSignup(req, res) {
  const result = await registerUser(req.body);
  res.status(result.status).json(result.data);
}
async function registerUser({ email, password }) {
  validateSignupInput(email, password);
  const hashedPassword = await hashPassword(password);
  const user = await createUser(email, hashedPassword);
  await sendWelcomeEmail(email);
  return { token: generateToken(user) };
}
```

**🔸 Bend when:** The function is short and the mixing doesn't hurt readability.

```js
// ✅ Bend SLAP — this is fine, it's 4 lines and crystal clear
function getFullName(user) {
  return `${user.firstName} ${user.lastName}`.trim();
  // Mixes data access + string manipulation + trim
  // But splitting into 3 functions would be absurd
}
```

---

### 🟢 BSR — Boy Scout Rule

**✅ Apply when:** You're touching code for any reason — fix one small thing nearby.

```js
// You came to fix a bug in this function:
function processOrder(o) {
  if (o.t === 'A') return o.p * 0.9;  // Bug: o.t should be o.type
  if (o.t === 'B') return o.p * 0.8;
}

// ✅ Apply BSR — fix the bug AND improve what's around it
function processOrder(order) {
  const DISCOUNT_RATES = { regular: 0.9, premium: 0.8 };
  const rate = DISCOUNT_RATES[order.type];
  if (!rate) throw new Error(`Unknown order type: ${order.type}`);
  return order.price * rate;
}
```

**🔸 Bend when:** You're in a hotfix / critical production issue. Fix the bug, get out. Come back to clean up later.

```js
// ✅ Bend BSR — production is down. Fix the typo and ship it.
function processOrder(o) {
  if (o.type === 'A') return o.price * 0.9;  // Fixed typo, renamed nothing
  if (o.type === 'B') return o.price * 0.8;  // TODO: refactor later (create ticket)
}
```

---

