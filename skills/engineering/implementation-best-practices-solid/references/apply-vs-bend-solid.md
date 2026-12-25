# SOLID — When to Apply vs. When to Bend

### 🟢 SRP — Single Responsibility Principle

**✅ Apply when:** A class/function has more than one reason to change.

```js
// ❌ SRP violation — user data + email + DB + reporting all in one
class User {
  constructor(name, email) { this.name = name; this.email = email; }
  save() { db.query('INSERT INTO users ...', [this.name, this.email]); }
  sendWelcomeEmail() { emailService.send(this.email, 'Welcome!'); }
  generateReport() { return `Report for ${this.name}`; }
}

// ✅ Apply SRP — one responsibility each
class User {
  constructor(name, email) { this.name = name; this.email = email; }
}
class UserRepository {
  save(user) { db.query('INSERT INTO users ...', [user.name, user.email]); }
}
class WelcomeEmailService {
  send(user) { emailService.send(user.email, 'Welcome!'); }
}
```

**🔸 Bend when:** Splitting would create more boilerplate than value. Small scripts, one-off utilities, or simple CRUD don't need 5 classes.

```js
// ❌ Over-SRP — splitting a simple Express handler into 4 files
// validateUser.js, transformUser.js, saveUser.js, formatResponse.js
// Each file is 3 lines. The indirection costs more than the simplicity.

// ✅ Bend SRP — keep it together for simple cases
app.post('/users', (req, res) => {
  const { name, email } = req.body;
  if (!name || !email) return res.status(400).json({ error: 'Missing fields' });
  const user = db.createUser({ name, email });
  res.status(201).json(user);
});
```

---

### 🟢 OCP — Open/Closed Principle

**✅ Apply when:** You find yourself modifying existing code every time a new variant is added.

```js
// ❌ OCP violation — must edit this switch for every new type
function calculateDiscount(type, price) {
  switch (type) {
    case 'regular': return price * 0.9;
    case 'premium': return price * 0.8;
    case 'vip': return price * 0.7;
    // every new tier requires editing this function
  }
}

// ✅ Apply OCP — new tiers = new objects, no edits to existing code
const discountStrategies = {
  regular: (price) => price * 0.9,
  premium: (price) => price * 0.8,
  vip: (price) => price * 0.7,
  // adding 'employee' is ONE new line, nothing else changes
};
function calculateDiscount(type, price) {
  const strategy = discountStrategies[type];
  if (!strategy) throw new Error(`Unknown type: ${type}`);
  return strategy(price);
}
```

**🔸 Bend when:** You only have 1-2 variants and there's no indication more are coming. An abstraction for a single case is over-engineering.

```js
// ❌ Over-OCP — strategy pattern for a single implementation
const discountStrategies = {
  regular: (price) => price * 0.9, // This is the ONLY strategy. Ever.
};

// ✅ Bend OCP — simple is fine when there's one variant
function calculateDiscount(price) {
  return price * 0.9;
}
```

---

### 🟢 LSP — Liskov Substitution Principle

**✅ Apply when:** You have an inheritance hierarchy and subclasses override behavior in incompatible ways.

```js
// ❌ LSP violation — Penguin breaks the Bird contract
class Bird {
  fly() { return 'flying'; }
  layEggs() { return 'laying eggs'; }
}
class Penguin extends Bird {
  fly() { throw new Error("Penguins can't fly!"); }
  // Code expecting Bird.fly() to work will crash
}

// ✅ Apply LSP — restructure so substitutability holds
class Bird {
  layEggs() { return 'laying eggs'; }
}
class FlyingBird extends Bird {
  fly() { return 'flying'; }
}
class Penguin extends Bird {
  swim() { return 'swimming'; }  // No fly method — no broken contract
}
class Eagle extends FlyingBird {
  fly() { return 'soaring'; }    // Substitutable for FlyingBird
}
```

**🔸 Bend when:** You're working with legacy code or a framework that forces a hierarchy you can't change. Compensate with clear documentation and runtime checks.

```js
// ✅ Bend LSP — pragmatic handling when you can't restructure
// (legacy framework requires extending base class)
class LegacyReport {
  export() { return 'PDF'; }
}
class CsvOnlyReport extends LegacyReport {
  export() {
    console.warn('CsvOnlyReport only supports CSV. PDF export not available.');
    return 'CSV';
  }
}
```

---

### 🟢 ISP — Interface Segregation Principle

**✅ Apply when:** Clients are forced to implement methods they don't use.

```js
// ❌ ISP violation — fat interface
class WorkerInterface {
  work() {}
  eat() {}
  sleep() {}
}
class Robot extends WorkerInterface {
  work() { return 'working'; }
  eat() { throw new Error("Robots don't eat"); }  // Forced to implement
  sleep() { throw new Error("Robots don't sleep"); }
}

// ✅ Apply ISP — small, focused interfaces
// workable.js
const Workable = { work() {} };
// eatable.js
const Eatable = { eat() {} };
// Robot only implements what it needs
const Robot = { work() { return 'working'; } };
// Human implements all
const Human = { ...Workable, ...Eatable, work() { return 'working'; }, eat() { return 'eating'; } };
```

**🔸 Bend when:** You're in a language without formal interfaces (like JS) and the "interface" is just a convention. Don't create 10 tiny files for 10 methods.

```js
// ❌ Over-ISP in JS — creating interface objects for every method
const CanWork = Symbol('CanWork');
const CanEat = Symbol('CanEat');
const CanSleep = Symbol('CanSleep');
const CanTakeBreak = Symbol('CanTakeBreak');
// ... 15 more symbols for a simple app

// ✅ Bend ISP — use TypeScript interfaces or JSDoc for contract, keep JS simple
// @ts-check
/**
 * @typedef {Object} Worker
 * @property {() => string} work
 */
/** @type {Worker} */
const robot = { work: () => 'working' };
```

---

### 🟢 DIP — Dependency Inversion Principle

**✅ Apply when:** High-level modules directly create or depend on low-level implementations.

```js
// ❌ DIP violation — UserService tightly coupled to MySQL
class UserService {
  constructor() {
    this.db = new MySQLDatabase();  // Can't swap, can't test without MySQL
  }
  getUser(id) { return this.db.query(`SELECT * FROM users WHERE id = ${id}`); }
}

// ✅ Apply DIP — depend on abstraction, inject dependency
class UserService {
  /**
   * @param {{ query: (sql: string) => any }} db — any object with a query method
   */
  constructor(db) {
    this.db = db;  // Could be MySQL, Postgres, or a mock in tests
  }
  getUser(id) { return this.db.query('SELECT * FROM users WHERE id = ?', [id]); }
}
// Production: new UserService(new MySQLDatabase())
// Tests:    new UserService({ query: jest.fn().mockResolvedValue({ id: 1 }) })
```

**🔸 Bend when:** The dependency is stable, simple, and unlikely to change. Don't wrap `console.log` or `Math.random` in an interface unless you have a concrete reason.

```js
// ❌ Over-DIP — abstracting a stable, simple dependency
class Logger {
  constructor(logFn) { this.log = logFn; }  // Wrapping console.log?!
}
const logger = new Logger((msg) => console.log(msg));
logger.log('hello'); // Why???

// ✅ Bend DIP — use console.log directly when it's sufficient
// If you later need to swap it out, THAT'S when you introduce an abstraction
console.log('hello');
```

---

