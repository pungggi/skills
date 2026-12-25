# Code Smells — Detection Checklist

Code smells are symptoms of deeper design problems. Spot them early to prevent technical debt.

## Method-Level Smells

| Smell | Description | Fix |
|-------|-------------|-----|
| **Long Method** | >20 lines, hard to understand | Extract method (SLAP), break into smaller functions |
| **Long Parameter List** | >3-4 parameters | Use parameter object/builder, introduce named args |
| **Nested Conditionals** | >2-3 levels of if/else | Guard clauses, early returns, strategy pattern |
| **Magic Numbers** | Unexplained constants | Extract to named constants |
| **Dead Code** | Unreachable or unused code | Delete it |
| **Commented-Out Code** | Old code left as comments | Delete it — version control remembers |
| **Feature Envy** | Method uses another class more than its own | Move method to the class it's envious of |
| **Temporary Field** | Instance variable only used sometimes | Extract to separate class or pass as parameter |

## Class-Level Smells

| Smell | Description | Fix |
|-------|-------------|-----|
| **God Class** | Does too much (>10 methods, >500 lines) | SRP — split into focused classes |
| **Data Class** | Only has fields/getters/setters, no behavior | Move related behavior into the class |
| **Refused Bequest** | Subclass ignores inherited methods | LSP — restructure hierarchy or use composition |
| **Inappropriate Intimacy** | Two classes access each other's internals | Encapsulate, reduce coupling |
| **Divergent Change** | Class changes for many different reasons | SRP — split by reason to change |
| **Shotgun Surgery** | One change requires editing many classes | Combine related logic, reduce coupling |
| **Middle Man** | Class just delegates to another | Remove the middleman, call directly |
| **Parallel Inheritance** | Creating a subclass in one hierarchy forces another | Merge hierarchies or use composition |

## Architecture-Level Smells

| Smell | Description | Fix |
|-------|-------------|-----|
| **Circular Dependencies** | A→B→C→A | Dependency injection, interface extraction, event bus |
| **Tight Coupling** | Changes cascade across modules | DIP — depend on abstractions |
| **Low Cohesion** | Module has unrelated responsibilities | SRP — split module |
| **Scattered Logic** | One concern spread across many files | Consolidate (e.g., cross-cutting concerns → aspects/middleware) |
| **Hard-Coded Dependencies** | `new ConcreteClass()` everywhere | Dependency injection |
| **Copy-Paste Architecture** | Same structure duplicated | DRY — shared libraries/modules |

## Comment Smells

| Smell | Description | Fix |
|-------|-------------|-----|
| **Comments explaining WHAT** | Code should be self-explanatory | Rename variables/methods to convey meaning |
| **Comments explaining WHY not in VCS** | Decision rationale lost | Use commit messages, ADRs (Architecture Decision Records) |
| **TODO accumulation** | Too many unresolved TODOs | Track in issue tracker, set deadlines |
| **Commented-out code** | "Might need this later" | Delete — git remembers |

## Detection Heuristics

### The "If I Had To Change This" Test
Pick any feature and ask: "How many files would I need to touch?"
- **1-2 files** → Good cohesion
- **3-5 files** → Acceptable
- **6+ files** → Shotgun surgery smell → refactor

### The "Explain It To A Newbie" Test
Try explaining a function to a junior developer.
- **Easy to explain** → Good
- **Requires a whiteboard** → Too complex → refactor
- **"Well, it depends on..."** → Too many conditions → simplify

### The Naming Test
Read a class/method name aloud.
- **Name matches behavior** → Good
- **Name has "And" or "Or"** → Multiple responsibilities (SRP violation)
- **Name has "Manager", "Handler", "Util"** → Likely a god object or catch-all

## Smell Priority (Fix Order)

1. 🔴 **Critical:** Dead code, security issues, hard-coded secrets
2. 🟠 **High:** God classes, long methods, circular dependencies
3. 🟡 **Medium:** DRY violations, feature envy, magic numbers
4. 🟢 **Low:** Minor naming, comment smells, middle men

> Don't try to fix all smells at once. Apply the **Boy Scout Rule**: fix one smell per touch-point.
