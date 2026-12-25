## When to Apply vs. When to Bend — Per Principle with JS Examples

> **These are guidelines, not rigid rules.** The best engineers know when to apply each principle and when to bend it. Below is a per-principle guide with JavaScript examples for both sides.

---

### 🟢 DRY — Don't Repeat Yourself

**✅ Apply when:** You see the same logic duplicated 3+ times (Rule of Three), or a change in one place requires changes in multiple places.

```js
// ❌ DRY violation — same validation scattered across routes
// routes/users.js
if (!email || !email.includes('@')) return res.status(400).json({ error: 'Invalid email' });
// routes/orders.js
if (!email || !email.includes('@')) return res.status(400).json({ error: 'Invalid email' });
// routes/newsletter.js
if (!email || !email.includes('@')) return res.status(400).json({ error: 'Invalid email' });

// ✅ Apply DRY — extract once, use everywhere
function validateEmail(email) {
  return email && typeof email === 'string' && email.includes('@') && email.length <= 255;
}
// All routes now call: if (!validateEmail(req.body.email)) ...
```

**🔸 Bend when:** The duplicated code is coincidental — it looks the same now but will likely diverge. Forcing it into one abstraction creates a brittle coupling.

```js
// ❌ Over-DRY — two different domains forced into one function
function formatOutput(value) { // Used by BOTH reports and API responses
  if (this.context === 'report') return value.toFixed(2) + ' USD';
  if (this.context === 'api') return { amount: value, currency: 'USD' };
}
// These will diverge further → the abstraction becomes a mess of if/else

// ✅ Bend DRY — keep separate, let them diverge naturally
function formatReportCurrency(value) { return value.toFixed(2) + ' USD'; }
function formatApiResponse(value) { return { amount: value, currency: 'USD' }; }
```

**🔸 Bend when:** You only have 2 instances and the abstraction would be more complex than the duplication. Wait for the 3rd occurrence.

---

### 🟢 KISS — Keep It Simple, Stupid

**✅ Apply when:** You're designing a solution and there's a straightforward path vs. a "clever" one.

```js
// ❌ Over-complicated — unnecessary reduce, nested ternaries
const result = users.reduce((acc, u) => (
  u.active ? { ...acc, active: [...acc.active, u] } :
  u.pending ? { ...acc, pending: [...acc.pending, u] } :
  { ...acc, inactive: [...acc.inactive, u] }
), { active: [], pending: [], inactive: [] });

// ✅ Apply KISS — readable at a glance
const active = users.filter(u => u.active);
const pending = users.filter(u => u.pending);
const inactive = users.filter(u => !u.active && !u.pending);
```

**🔸 Bend when:** The domain is genuinely complex and a well-named abstraction (even if more code) makes intent clearer than inline logic.

```js
// ❌ Too simple — inlines everything, hard to understand the business rule
if (user.age >= 18 && user.verified && !user.banned && user.region === 'EU' && user.consentDate) {
  grantAccess();
}

// ✅ Bend KISS — a named function IS the simplicity, even with more lines
function isEligibleForEUAccess(user) {
  return (
    user.age >= 18 &&
    user.verified &&
    !user.banned &&
    user.region === 'EU' &&
    user.consentDate !== null
  );
}
if (isEligibleForEUAccess(user)) grantAccess();
```

**🔸 Bend when:** Performance demands it (proven by profiling). A clever algorithm may be warranted if the simple one is too slow — but always comment WHY.

---

### 🟢 YAGNI — You Aren't Gonna Need It

**✅ Apply when:** You're tempted to add features, abstractions, or config options "just in case."

```js
// ❌ YAGNI violation — building for a future that may never come
class PaymentService {
  constructor() {
    this.providers = {
      stripe: new StripeGateway(),
      paypal: new PayPalGateway(),
      crypto: new CryptoGateway(),   // Not requested, not in roadmap
      applePay: new ApplePayGateway(), // Not requested
      bankTransfer: new BankGateway(), // Not requested
    };
  }
}

// ✅ Apply YAGNI — build what's needed NOW
class PaymentService {
  constructor(provider = 'stripe') {
    this.gateway = provider === 'paypal'
      ? new PayPalGateway()
      : new StripeGateway();
  }
}
// Add more when the business actually needs them (OCP makes this easy)
```

**🔸 Bend when:** The cost of adding it later is catastrophically high (e.g., encrypting a database after launch vs. before). This is risk management, not speculation.

```js
// ✅ Bend YAGNI — encrypt PII at rest from day one
// Not because we "might need it" but because retroactively encrypting
// millions of records is a migration nightmare + regulatory risk
const user = {
  email: encrypt(req.body.email),  // Cheap to add now, painful later
  name: req.body.name,
};
```

**🔸 Bend when:** The cost of adding it now is negligible and it prevents a common class of bugs.

```js
// ✅ Bend YAGNI — adding input sanitization from day one
// It's 3 lines of code but prevents XSS across the entire app
function sanitize(input) {
  return typeof input === 'string' ? input.replace(/<[^>]*>/g, '') : input;
}
```

---

