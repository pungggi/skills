# SOLID Principles — Deep Dive

## S — Single Responsibility Principle (SRP)

**Definition:** A class should have only one reason to change.

### Bad
```python
class User:
    def save(self): ...          # DB persistence
    def send_email(self): ...    # Email logic
    def generate_report(self): ... # Report formatting
```

### Good
```python
class User:
    def __init__(self, name, email): ...

class UserRepository:
    def save(self, user): ...

class EmailService:
    def send_welcome(self, user): ...

class ReportGenerator:
    def generate(self, user): ...
```

**When to apply:** Every time a class grows past 3-5 related methods, ask: "Does this class have more than one reason to change?"

---

## O — Open/Closed Principle (OCP)

**Definition:** Software entities should be open for extension but closed for modification.

### Bad
```python
class DiscountCalculator:
    def calculate(self, customer_type, price):
        if customer_type == "regular":
            return price * 0.9
        elif customer_type == "premium":
            return price * 0.8
        elif customer_type == "vip":
            return price * 0.7
        # Adding a new type requires modifying this class
```

### Good
```python
from abc import ABC, abstractmethod

class DiscountStrategy(ABC):
    @abstractmethod
    def apply(self, price: float) -> float: ...

class RegularDiscount(DiscountStrategy):
    def apply(self, price): return price * 0.9

class PremiumDiscount(DiscountStrategy):
    def apply(self, price): return price * 0.8

# New types = new classes, no modification of existing code
class VIPDiscount(DiscountStrategy):
    def apply(self, price): return price * 0.7

class DiscountCalculator:
    def __init__(self, strategy: DiscountStrategy):
        self.strategy = strategy
    def calculate(self, price):
        return self.strategy.apply(price)
```

**When to apply:** When you find yourself modifying existing code to add new behavior. Use Strategy, Template Method, or Plugin patterns.

---

## L — Liskov Substitution Principle (LSP)

**Definition:** Subtypes must be substitutable for their base types without altering the correctness of the program.

### Bad
```python
class Bird:
    def fly(self): ...

class Penguin(Bird):
    def fly(self):
        raise NotImplementedError("Penguins can't fly!")
        # Violates LSP: code expecting Bird.fly() breaks
```

### Good
```python
class Bird: ...

class FlyingBird(Bird):
    def fly(self): ...

class Penguin(Bird): ...  # No fly method

class Eagle(FlyingBird):
    def fly(self): ...
```

**When to apply:** When designing inheritance hierarchies. If a subclass throws "not implemented" for a base method, the hierarchy is wrong.

---

## I — Interface Segregation Principle (ISP)

**Definition:** Clients should not be forced to depend on interfaces they do not use.

### Bad
```python
class Worker(ABC):
    @abstractmethod
    def work(self): ...
    @abstractmethod
    def eat(self): ...
    @abstractmethod
    def sleep(self): ...

class Robot(Worker):
    def work(self): ...
    def eat(self):
        raise NotImplementedError  # Robots don't eat!
    def sleep(self):
        raise NotImplementedError  # Robots don't sleep!
```

### Good
```python
class Workable(ABC):
    @abstractmethod
    def work(self): ...

class Eatable(ABC):
    @abstractmethod
    def eat(self): ...

class Sleepable(ABC):
    @abstractmethod
    def sleep(self): ...

class Robot(Workable):       # Only implements what it needs
    def work(self): ...

class Human(Workable, Eatable, Sleepable):  # Implements all
    def work(self): ...
    def eat(self): ...
    def sleep(self): ...
```

**When to apply:** When interfaces grow bloated or when implementors throw "not implemented" for some methods.

---

## D — Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions.

### Bad
```python
class MySQLDatabase:
    def query(self, sql): ...

class UserService:
    def __init__(self):
        self.db = MySQLDatabase()  # Tightly coupled!
```

### Good
```python
from abc import ABC, abstractmethod

class Database(ABC):
    @abstractmethod
    def query(self, sql): ...

class MySQLDatabase(Database):
    def query(self, sql): ...

class PostgresDatabase(Database):
    def query(self, sql): ...

class UserService:
    def __init__(self, db: Database):  # Depends on abstraction
        self.db = db
```

**When to apply:** When constructing objects. Use dependency injection. Makes testing trivial (inject mocks).

---

## Quick SOLID Checklist for Code Reviews

- [ ] Does each class have a single, clear responsibility? (SRP)
- [ ] Can new features be added without modifying existing code? (OCP)
- [ ] Are all subclasses truly substitutable for their parent? (LSP)
- [ ] Are interfaces small and focused? (ISP)
- [ ] Do high-level modules depend on abstractions, not concretions? (DIP)

---

## SOLID Pitfalls — When Over-Applying Creates Problems

Each SOLID principle can be taken too far. Here are the specific over-engineering traps and how to avoid them.

### 🚫 SRP Pitfall: Splitting Too Early

**Trap:** You split a class into 5 smaller classes before the "axis of change" is clear. You guessed wrong about what changes together, and now a single feature requires editing 5 files.

```js
// ❌ Over-SRP — split before understanding the axis of change
// Before: one class, 3 methods, all related to user profile
class UserProfile {
  updateName(name) { /* ... */ }
  updateEmail(email) { /* ... */ }
  updateAvatar(url) { /* ... */ }
}

// Over-enthusiastic split:
class UserNameUpdater { updateName(name) { /* ... */ } }
class UserEmailUpdater { updateEmail(email) { /* ... */ } }
class UserAvatarUpdater { updateAvatar(url) { /* ... */ } }
// A "change profile" feature now requires editing 3 classes + the coordinator

// ✅ Keep together until the axis of change is clear
// These all change together (profile updates) → one class is correct
class UserProfile {
  updateName(name) { /* ... */ }
  updateEmail(email) { /* ... */ }
  updateAvatar(url) { /* ... */ }
}
// Split later when profile and auth clearly change for different reasons
```

**Rule:** Don't split until you've seen the class change for **at least two different reasons**. Guessing the axis of change is guessing the future — that's YAGNI.

---

### 🚫 OCP Pitfall: Extensibility Hooks for Single Implementations

**Trap:** You create an interface, a factory, and a strategy map for something that only has one implementation and no sign of a second.

```js
// ❌ Over-OCP — extensibility for a single implementation
// There's one newsletter provider. There has always been one. Roadmap has one.

class NewsletterProviderInterface {
  send(to, subject, body) {}
}
class MailchimpProvider extends NewsletterProviderInterface {
  send(to, subject, body) { /* Mailchimp API */ }
}
class NewsletterProviderFactory {
  create() { return new MailchimpProvider(); }
}
const provider = new NewsletterProviderFactory().create();
provider.send('user@test.com', 'Hello', '...');
// 4 classes for what could be one function call

// ✅ Simple until the 2nd provider actually appears
function sendNewsletter(to, subject, body) {
  return mailchimp.send({ to, subject, body });
}
// When provider #2 arrives, THAT's when you introduce the strategy
```

**Rule:** Apply OCP when you're editing existing code for the **3rd time** to add a new variant. That's when the pattern emerges. Not before.

---

### 🚫 LSP Pitfall: Over-Fragmenting Hierarchies

**Trap:** You break up a hierarchy because subclass behavior *slightly* differs, but the differences don't actually break any consumer.

```js
// ❌ Over-LSP — splitting when substitutability isn't actually violated
class Shape {
  getArea() {}
}
class Circle extends Shape {
  getArea() { return Math.PI * this.r * this.r; }
}
class Square extends Shape {
  getArea() { return this.s * this.s; }
}
// These ARE substitutable — both return a number. No violation!
// But someone splits them because "they calculate differently":

class CurvedShape extends Shape {}
class PolygonShape extends Shape {}
// Unnecessary intermediate layer — no consumer cares about this distinction

// ✅ Keep the flat hierarchy — substitutability holds
class Shape {
  getArea() { throw new Error('Not implemented'); }
}
class Circle extends Shape {
  getArea() { return Math.PI * this.r * this.r; }
}
class Square extends Shape {
  getArea() { return this.s * this.s; }
}
// All consumers can use any Shape.getArea() without issues
```

**Rule:** Only restructure when a consumer **actually breaks** because a subclass behaves differently. Theoretical violations that don't manifest aren't worth fixing.

---

### 🚫 ISP Pitfall: One-Method Interface Proliferation

**Trap:** You create a separate interface for every single method, resulting in dozens of micro-interfaces that make the codebase harder to navigate.

```js
// ❌ Over-ISP — every method gets its own "interface"
const CanSave = Symbol('CanSave');
const CanDelete = Symbol('CanDelete');
const CanFind = Symbol('CanFind');
const CanList = Symbol('CanList');
const CanCount = Symbol('CanCount');
// 12 more symbols for a simple CRUD service
// Now every class that needs save + find must declare both symbols

// ✅ Group related operations into a cohesive interface
/**
 * @typedef {Object} Repository
 * @property {(id: string) => Promise<Entity>} findById
 * @property {(entity: Entity) => Promise<Entity>} save
 * @property {(id: string) => Promise<void>} delete
 */
// These operations are cohesive — they all relate to entity persistence
```

**Rule:** ISP is about not forcing clients to implement unused methods. It's NOT about making every method its own interface. Group methods that are always used together.

---

### 🚫 DIP Pitfall: Injecting Trivial, Stable Dependencies

**Trap:** You inject every dependency, even stable, simple ones that never change and never need to be mocked in tests.

```js
// ❌ Over-DIP — wrapping stable, trivial dependencies
class UUIDGenerator {
  generate() { return crypto.randomUUID(); }
}
class DateFormatter {
  format(date) { return date.toISOString(); }
}
class Config {
  get(key) { return process.env[key]; }
}

class OrderService {
  constructor(uuid, dateFmt, config, repo, emailer) {
    // 5 injected dependencies, 3 of which are trivial wrappers
    this.uuid = uuid;
    this.dateFmt = dateFmt;
    this.config = config;
    this.repo = repo;
    this.emailer = emailer;
  }
}

// ✅ Inject what varies or needs mocking; use stable utilities directly
class OrderService {
  constructor(repo, emailer) { // Only inject what actually changes or needs mocking
    this.repo = repo;
    this.emailer = emailer;
  }
  createOrder(data) {
    const id = crypto.randomUUID();          // Stable, never changes → use directly
    const createdAt = new Date().toISOString(); // Trivial, stable → use directly
    return this.repo.save({ id, createdAt, ...data });
  }
}
```

**Rule:** Inject dependencies that (a) vary between environments, (b) need mocking in tests, or (c) might be swapped. Don't inject stable utilities.

---

## SOLID Over-Application Quick Test

Before applying a SOLID principle, ask:

```
SRP: "Have I seen this class change for more than one reason?"        → If no, don't split
OCP: "Am I editing existing code to add a 3rd+ variant?"             → If no, don't abstract
LSP: "Does a consumer actually break when using the subclass?"       → If no, don't restructure
ISP: "Is a client forced to implement methods it throws errors for?" → If no, don't segregate
DIP: "Will this dependency ever be swapped or need mocking?"         → If no, don't inject
```
