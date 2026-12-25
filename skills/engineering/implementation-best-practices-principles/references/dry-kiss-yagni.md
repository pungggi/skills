# DRY, KISS, YAGNI — Deep Dive with Examples

---

## DRY — Don't Repeat Yourself

**Origin:** *The Pragmatic Programmer* (Andy Hunt & Dave Thomas, 1999)

**Core idea:** Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

### What counts as a "repetition"

| Type | Example | Fix |
|------|---------|-----|
| Duplicated logic | Same validation in 5 endpoints | Extract to shared validator function |
| Duplicated data | Customer address in 3 tables | Normalize into one table |
| Duplicated config | Same API URL in 10 files | Centralize in config/env |
| Duplicated tests | Same setup code in every test | Extract test fixtures/helpers |

### Bad (WET — Write Everything Twice)
```javascript
// userRoutes.js
app.post('/users', (req, res) => {
    if (!req.body.email || !req.body.email.includes('@')) {
        return res.status(400).json({ error: 'Invalid email' });
    }
    // ...
});

// orderRoutes.js
app.post('/orders', (req, res) => {
    if (!req.body.email || !req.body.email.includes('@')) {
        return res.status(400).json({ error: 'Invalid email' });
    }
    // ...
});
```

### Good (DRY)
```javascript
// validators.js
function validateEmail(email) {
    return email && email.includes('@');
}

// userRoutes.js
app.post('/users', (req, res) => {
    if (!validateEmail(req.body.email)) {
        return res.status(400).json({ error: 'Invalid email' });
    }
});
```

### When NOT to apply DRY
- When merging unrelated concepts that happen to look similar (coincidental duplication)
- When the abstraction would be more complex than the duplication
- When duplication is minimal (2 instances) and likely won't grow → premature abstraction violates YAGNI

**Rule of thumb:** Apply DRY on the **third** occurrence (Rule of Three).

---

## KISS — Keep It Simple, Stupid

**Origin:** US Navy (1960), popularized in software engineering.

**Core idea:** Simplicity should be a key design goal. Complexity should be avoided whenever possible.

### Signs of Over-Complexity
- A function that needs a comment block explaining how it works
- Deep nesting (>3 levels)
- Too many design patterns in one module
- "Clever" code that requires deep knowledge to understand
- Abstract factories for abstract factories

### Bad (Over-Engineered)
```python
class UserValidatorFactory:
    def create_validator(self, type):
        if type == "email":
            return EmailValidatorComposite([
                RegexValidator(EMAIL_REGEX),
                DomainValidator(DNSResolver()),
                LengthValidator(max=255)
            ])
```

### Good (Simple)
```python
def is_valid_email(email: str) -> bool:
    return "@" in email and len(email) <= 255 and email.count("@") == 1
```

### KISS Decision Framework
```
Is the simple solution sufficient?
  ├─ Yes → Use it
  └─ No → Add ONLY the complexity needed for the requirement
           └─ Is there a simpler way to meet the requirement?
                ├─ Yes → Use that instead
                └─ No → Proceed, but document WHY the complexity is needed
```

---

## YAGNI — You Aren't Gonna Need It

**Origin:** Extreme Programming (XP), Ron Jeffries

**Core idea:** Never implement functionality until it is actually required.

### Common YAGNI Violations
| Violation | Example | Why It's Bad |
|-----------|---------|--------------|
| Speculative features | "Let's add multi-language support now, we might need it" | Wasted effort, dead code, maintenance burden |
| Premature optimization | "Let's cache everything for when we have 10M users" | Complexity without proven need |
| Over-abstracted frameworks | "Let's build a plugin system" for a single use case | Wrong abstractions are worse than no abstractions |
| Future-proofing data models | 20 unused columns "for later" | Confusing schema, migration headaches |

### YAGNI Decision Framework
```
Is this needed NOW (current sprint/iteration)?
  ├─ Yes → Build it (but keep it simple — KISS)
  └─ No → Is it needed within the NEXT sprint?
            ├─ Yes → Design for it (but don't implement yet)
            └─ No → Don't build it. Don't design for it.
                     Add a comment in the backlog if you want.
```

### Bad
```python
class PaymentProcessor:
    """Supports: credit card, paypal, crypto, bank transfer,
    apple pay, google pay, venmo, wire transfer..."""
    def process(self, method, amount):
        if method == "credit_card": ...
        elif method == "paypal": ...
        elif method == "crypto": ...    # Nobody uses this yet
        elif method == "bank": ...      # Not integrated
        elif method == "apple_pay": ... # Not integrated
        # 5 more unimplemented methods...
```

### Good
```python
class PaymentProcessor:
    """Currently supports: credit card, paypal"""
    def process(self, method, amount):
        if method == "credit_card": ...
        elif method == "paypal": ...
        else:
            raise ValueError(f"Unsupported payment method: {method}")
```

> **When you actually need crypto payments**, add it. The interface should make that easy (OCP), but don't implement it until it's needed (YAGNI).

---

## How DRY, KISS, YAGNI Work Together

```
Start with YAGNI (build only what's needed)
        │
        ▼
Apply KISS (build it as simply as possible)
        │
        ▼
As code grows, apply DRY (extract repeated logic)
        │
        ▼
   ┌────┴────┐
   │ Review  │ ← Did DRY add complexity? → KISS check
   │ & Loop  │ ← Did DRY build "just in case"? → YAGNI check
   └─────────┘
```

### Tension Points

| DRY vs YAGNI | "Should I abstract this?" |
|---|---|
| 2 instances of similar code | Leave it (YAGNI wins) |
| 3+ instances | Abstract it (DRY wins) |
| Similar but may diverge | Keep separate (YAGNI wins) |

| KISS vs DRY | "Is this abstraction too complex?" |
|---|---|
| Simple duplication | Keep it duplicated (KISS wins) |
| Complex duplication | Abstract it (DRY wins) |
| Abstraction harder than duplication | Keep duplicated (KISS wins) |
