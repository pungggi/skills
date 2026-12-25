# Design Patterns — Quick Reference Catalog

Patterns grouped by purpose with JS/TS examples and links to the SOLID/GRASP principles they serve. Use as lookup, not as a checklist to apply all at once.

> **Principle:** A design pattern should emerge from solving a real problem, not be forced into code. If you're looking for places to use patterns, you're doing it backwards. (YAGNI + KISS)

---

## Creational Patterns

### Factory Method
**Purpose:** Create objects without specifying exact class.  
**Serves:** OCP (new types = new factories), SRP (creation logic isolated)  
**When to use:** When the exact type isn't known at compile time, or creation logic is complex.

```js
// ✅ Factory Method — create notifications without knowing the concrete type
function createNotification(channel) {
  const factories = {
    email: (msg) => ({ type: 'email', to: msg.to, subject: msg.subject, body: msg.body }),
    sms:   (msg) => ({ type: 'sms', to: msg.phone, text: msg.body.substring(0, 160) }),
    push:  (msg) => ({ type: 'push', userId: msg.userId, title: msg.subject, body: msg.body }),
  };
  const factory = factories[channel];
  if (!factory) throw new Error(`Unknown channel: ${channel}`);
  return factory;
}
const notification = createNotification('email')({ to: 'user@test.com', subject: 'Hi', body: 'Hello' });
```

### Abstract Factory
**Purpose:** Create families of related objects.  
**Serves:** OCP, DIP (depend on factory abstraction)  
**When to use:** When you need consistent object families (e.g., UI themes, cross-platform components).

```js
// ✅ Abstract Factory — consistent UI component families
const lightTheme = {
  button: (label) => ({ label, bgColor: '#E5E7EB', textColor: '#111827', borderColor: '#D1D5DB' }),
  card:   (title, content) => ({ title, content, bgColor: '#FFFFFF', shadow: '0 1px 3px rgba(0,0,0,0.1)' }),
  input:  (placeholder) => ({ placeholder, bgColor: '#FFFFFF', borderColor: '#D1D5DB', focusColor: '#3B82F6' }),
};
const darkTheme = {
  button: (label) => ({ label, bgColor: '#374151', textColor: '#F9FAFB', borderColor: '#4B5563' }),
  card:   (title, content) => ({ title, content, bgColor: '#1F2937', shadow: '0 1px 3px rgba(0,0,0,0.5)' }),
  input:  (placeholder) => ({ placeholder, bgColor: '#1F2937', borderColor: '#4B5563', focusColor: '#60A5FA' }),
};

function buildUI(themeFactory) {
  return {
    submitBtn: themeFactory.button('Submit'),
    loginCard: themeFactory.card('Login', 'Enter your credentials'),
    emailInput: themeFactory.input('Email address'),
  };
}
const lightUI = buildUI(lightTheme);
const darkUI = buildUI(darkTheme);
```

### Builder
**Purpose:** Step-by-step object construction with many optional parameters.  
**Serves:** SRP (construction logic isolated from the object)  
**When to use:** When objects have many optional parameters or complex construction.

```js
// ✅ Builder — readable, optional, step-by-step construction
class QueryBuilder {
  #table = '';
  #conditions = [];
  #orderBy = '';
  #limit = 0;

  select(table) { this.#table = table; return this; }
  where(condition) { this.#conditions.push(condition); return this; }
  orderBy(field, dir = 'ASC') { this.#orderBy = `${field} ${dir}`; return this; }
  limit(n) { this.#limit = n; return this; }

  build() {
    let sql = `SELECT * FROM ${this.#table}`;
    if (this.#conditions.length) sql += ` WHERE ${this.#conditions.join(' AND ')}`;
    if (this.#orderBy) sql += ` ORDER BY ${this.#orderBy}`;
    if (this.#limit) sql += ` LIMIT ${this.#limit}`;
    return sql;
  }
}

const query = new QueryBuilder()
  .select('users')
  .where("age > 18")
  .where("region = 'EU'")
  .orderBy('name')
  .limit(50)
  .build();
// SELECT * FROM users WHERE age > 18 AND region = 'EU' ORDER BY name ASC LIMIT 50
```

---

## Structural Patterns

### Adapter
**Purpose:** Make incompatible interfaces work together.  
**Serves:** OCP (extend without modifying), GRASP Protected Variations  
**When to use:** Integrating third-party or legacy code that doesn't match your interface.

```js
// ✅ Adapter — normalize different payment provider APIs behind one interface
// Your app expects: { charge(amount, currency, customerId) → { transactionId, status } }

// Stripe returns: { id, status: 'succeeded', amount, currency }
const stripeAdapter = {
  charge: async (amount, currency, customerId) => {
    const result = await stripe.charges.create({ amount, currency, customer: customerId });
    return { transactionId: result.id, status: result.status === 'succeeded' ? 'success' : 'failed' };
  },
};

// PayPal returns: { sale_id, state: 'completed', amount: { total, currency } }
const paypalAdapter = {
  charge: async (amount, currency, customerId) => {
    const result = await paypal.payment.create({ /* ... */ });
    return { transactionId: result.sale_id, status: result.state === 'completed' ? 'success' : 'failed' };
  },
};

// Your code doesn't care which provider is used
class PaymentService {
  constructor(provider) { this.provider = provider; } // Any adapter
  async processPayment(amount, currency, customerId) {
    return this.provider.charge(amount, currency, customerId);
  }
}
```

### Decorator
**Purpose:** Add behavior without modifying the original.  
**Serves:** OCP (extend without modifying), SRP (each decorator has one responsibility)  
**When to use:** Adding cross-cutting concerns (logging, caching, retry) without changing business logic.

```js
// ✅ Decorator — layer behaviors onto a core service
class UserService {
  async getUser(id) {
    return db.findUser(id);
  }
}

function withCache(service, ttlMs = 60000) {
  const cache = new Map();
  return {
    ...service,
    async getUser(id) {
      const cached = cache.get(id);
      if (cached && Date.now() - cached.timestamp < ttlMs) return cached.data;
      const data = await service.getUser(id);
      cache.set(id, { data, timestamp: Date.now() });
      return data;
    },
  };
}

function withLogging(service, logger = console) {
  return {
    ...service,
    async getUser(id) {
      logger.log(`[UserService] Fetching user ${id}`);
      const start = Date.now();
      try {
        const result = await service.getUser(id);
        logger.log(`[UserService] Fetched user ${id} in ${Date.now() - start}ms`);
        return result;
      } catch (err) {
        logger.error(`[UserService] Failed to fetch user ${id}:`, err);
        throw err;
      }
    },
  };
}

function withRetry(service, maxRetries = 3) {
  return {
    ...service,
    async getUser(id) {
      for (let attempt = 1; attempt <= maxRetries; attempt++) {
        try { return await service.getUser(id); }
        catch (err) { if (attempt === maxRetries) throw err; }
      }
    },
  };
}

// Compose decorators — order matters
const service = withRetry(withLogging(withCache(new UserService())), 30000);
// getUser is now cached, logged, and retries on failure — UserService unchanged
```

### Facade
**Purpose:** Simplified interface to a complex subsystem.  
**Serves:** GRASP Controller (coordinating), Low Coupling  
**When to use:** Providing a clean API over messy internals.

```js
// ✅ Facade — hide the complexity of order processing behind one call
class OrderFacade {
  constructor({ inventory, payment, shipping, notification, pricing }) {
    this.inventory = inventory;
    this.payment = payment;
    this.shipping = shipping;
    this.notification = notification;
    this.pricing = pricing;
  }

  async placeOrder(customerId, items) {
    // Complex workflow hidden behind a simple interface
    const pricing = await this.pricing.calculate(items, customerId);
    await this.inventory.reserve(items);
    const payment = await this.payment.charge(pricing.total, customerId);
    const shipment = await this.shipping.createShipment(items, customerId);
    await this.notification.sendConfirmation(customerId, { pricing, shipment });
    return { orderId: payment.transactionId, total: pricing.total, trackingNumber: shipment.tracking };
  }
}

// Consumer code is simple
const order = await orderFacade.placeOrder('cust-123', [{ sku: 'ABC', qty: 2 }]);
```

### Proxy
**Purpose:** Stand-in for another object to control access.  
**Serves:** GRASP Indirection  
**When to use:** Lazy loading, access control, caching.

```js
// ✅ Proxy — lazy-loaded image
class ImageProxy {
  #filename;
  #realImage = null;

  constructor(filename) { this.#filename = filename; }

  render() {
    if (!this.#realImage) {
      console.log(`Loading ${this.#filename}...`); // Expensive operation happens once
      this.#realImage = new RealImage(this.#filename);
    }
    this.#realImage.render();
  }
}

const image = new ImageProxy('hero.png');
image.render(); // Loads + renders
image.render(); // Only renders (already loaded)
```

---

## Behavioral Patterns

### Strategy
**Purpose:** Swap algorithms at runtime.  
**Serves:** OCP, GRASP Polymorphism, GRASP Protected Variations  
**When to use:** Multiple algorithms for the same task.

```js
// ✅ Strategy — interchangeable shipping calculators
const shippingStrategies = {
  standard: (order) => ({ cost: order.weight * 0.5 + 5, days: '5-7' }),
  express:  (order) => ({ cost: order.weight * 1.0 + 15, days: '2-3' }),
  overnight: (order) => ({ cost: order.weight * 2.0 + 30, days: '1' }),
  free:     (order) => ({ cost: 0, days: '5-7' }), // Promotional strategy
};

function calculateShipping(order, strategyName) {
  const strategy = shippingStrategies[strategyName];
  if (!strategy) throw new Error(`Unknown strategy: ${strategyName}`);
  return strategy(order);
}
// Adding a new strategy = one entry, nothing else changes
```

### Observer
**Purpose:** Notify dependents of state changes.  
**Serves:** GRASP Low Coupling (publisher doesn't know subscribers), GRASP Indirection  
**When to use:** Event systems, reactive updates, pub/sub.

```js
// ✅ Observer — decoupled event system
class EventBus {
  #listeners = new Map();

  on(event, listener) {
    if (!this.#listeners.has(event)) this.#listeners.set(event, []);
    this.#listeners.get(event).push(listener);
    return () => this.off(event, listener); // Return unsubscribe function
  }

  off(event, listener) {
    const listeners = this.#listeners.get(event) || [];
    this.#listeners.set(event, listeners.filter(l => l !== listener));
  }

  emit(event, data) {
    for (const listener of this.#listeners.get(event) || []) {
      listener(data); // Async: listener(data).catch(err => console.error(err))
    }
  }
}

// Usage — publisher doesn't know who's listening
const bus = new EventBus();
const unsubscribe = bus.on('user.registered', (user) => sendWelcomeEmail(user));
bus.on('user.registered', (user) => analytics.track('signup', user));

bus.emit('user.registered', { id: 1, email: 'test@test.com' });
unsubscribe(); // Stop receiving events
```

### Command
**Purpose:** Encapsulate requests as objects.  
**Serves:** SRP (each command is isolated), GRASP Controller  
**When to use:** Undo/redo, job queues, macro recording.

```js
// ✅ Command — undoable text editor operations
class TextEditor {
  #content = '';
  #history = [];
  #undone = [];

  execute(command) {
    this.#content = command.execute(this.#content);
    this.#history.push(command);
    this.#undone = []; // Clear redo stack on new command
    return this.#content;
  }

  undo() {
    const command = this.#history.pop();
    if (!command) return this.#content;
    this.#content = command.undo(this.#content);
    this.#undone.push(command);
    return this.#content;
  }

  redo() {
    const command = this.#undone.pop();
    if (!command) return this.#content;
    this.#content = command.execute(this.#content);
    this.#history.push(command);
    return this.#content;
  }
}

const addText = (text) => ({
  execute: (content) => content + text,
  undo: (content) => content.slice(0, -text.length),
});

const editor = new TextEditor();
editor.execute(addText('Hello ')); // 'Hello '
editor.execute(addText('World'));  // 'Hello World'
editor.undo();                      // 'Hello '
editor.redo();                      // 'Hello World'
```

### State
**Purpose:** Change behavior based on internal state.  
**Serves:** SRP (state logic isolated), GRASP Polymorphism  
**When to use:** State machines, workflow engines, order/document lifecycles.

```js
// ✅ State — order lifecycle
const OrderStates = {
  Pending: {
    pay: (order) => { order.state = OrderStates.Paid; order.paidAt = new Date(); },
    cancel: (order) => { order.state = OrderStates.Cancelled; order.cancelledAt = new Date(); },
    ship: () => { throw new Error('Cannot ship a pending order — must be paid first'); },
  },
  Paid: {
    pay: () => { throw new Error('Order already paid'); },
    cancel: (order) => { order.state = OrderStates.Cancelled; issueRefund(order); },
    ship: (order) => { order.state = OrderStates.Shipped; order.shippedAt = new Date(); },
  },
  Shipped: {
    pay: () => { throw new Error('Order already paid'); },
    cancel: () => { throw new Error('Cannot cancel a shipped order'); },
    ship: () => { throw new Error('Order already shipped'); },
  },
  Cancelled: {
    pay: () => { throw new Error('Cannot pay a cancelled order'); },
    cancel: () => { throw new Error('Order already cancelled'); },
    ship: () => { throw new Error('Cannot ship a cancelled order'); },
  },
};

class Order {
  constructor() { this.state = OrderStates.Pending; }
  pay() { this.state.pay(this); }
  cancel() { this.state.cancel(this); }
  ship() { this.state.ship(this); }
}
```

### Chain of Responsibility
**Purpose:** Pass request along a handler chain.  
**Serves:** GRASP Low Coupling (each handler is independent)  
**When to use:** Middleware, event bubbling, logging pipelines, validation chains.

```js
// ✅ Chain of Responsibility — Express-style middleware
function createPipeline(...handlers) {
  return (request) => {
    let index = 0;
    const next = (req) => {
      if (index >= handlers.length) return req;
      const handler = handlers[index++];
      return handler(req, next);
    };
    return next(request);
  };
}

const authenticate = (req, next) => {
  if (!req.token) throw new Error('Unauthorized');
  req.user = decodeToken(req.token);
  return next(req);
};

const authorize = (req, next) => {
  if (!req.user.roles.includes('admin')) throw new Error('Forbidden');
  return next(req);
};

const validate = (req, next) => {
  if (!req.body.name) throw new Error('Name required');
  return next(req);
};

const handle = (req, next) => {
  return { status: 201, data: createUser(req.body) };
};

const pipeline = createPipeline(authenticate, authorize, validate, handle);
const result = pipeline({ token: 'valid-token', body: { name: 'Alice' } });
```

---

## Architecture Patterns

### Repository
**Purpose:** Abstract data access layer.  
**Serves:** DIP (depend on abstraction), GRASP Pure Fabrication  
**When to use:** Any app with data persistence.

```js
// ✅ Repository — data access behind a clean interface
class UserRepository {
  #db;
  constructor(db) { this.#db = db; }

  async findById(id) { return this.#db.query('SELECT * FROM users WHERE id = ?', [id]); }
  async findByEmail(email) { return this.#db.query('SELECT * FROM users WHERE email = ?', [email]); }
  async save(user) { return this.#db.query('INSERT INTO users SET ?', [user]); }
  async update(id, data) { return this.#db.query('UPDATE users SET ? WHERE id = ?', [data, id]); }
  async delete(id) { return this.#db.query('DELETE FROM users WHERE id = ?', [id]); }
}
```

### Unit of Work
**Purpose:** Track changes and commit atomically.  
**Serves:** SRP (transaction management isolated)  
**When to use:** Transactional data operations.

```js
// ✅ Unit of Work — batch operations with atomic commit
class UnitOfWork {
  #operations = [];

  register(operation) { this.#operations.push(operation); }

  async commit() {
    const results = [];
    const connection = await pool.getConnection();
    try {
      await connection.beginTransaction();
      for (const op of this.#operations) {
        results.push(await op(connection));
      }
      await connection.commit();
      this.#operations = [];
      return results;
    } catch (err) {
      await connection.rollback();
      throw err;
    } finally {
      connection.release();
    }
  }
}

// Usage — all operations succeed or all fail
const uow = new UnitOfWork();
uow.register((conn) => conn.query('UPDATE accounts SET balance = balance - ? WHERE id = ?', [100, fromId]));
uow.register((conn) => conn.query('UPDATE accounts SET balance = balance + ? WHERE id = ?', [100, toId]));
uow.register((conn) => conn.query('INSERT INTO transfers SET ?', { from: fromId, to: toId, amount: 100 }));
await uow.commit(); // Atomic — all or nothing
```

---

## Anti-Patterns to Avoid

| Anti-Pattern | Smell | Fix | Principle Violated |
|-------------|-------|-----|--------------------|
| **God Object** | One class does everything | SRP — split into focused classes | SRP, High Cohesion |
| **Spaghetti Code** | Tangled, hard-to-follow flow | Refactor into clear functions/modules | SLAP, KISS |
| **Golden Hammer** | Using favorite pattern for everything | Match pattern to problem, not vice versa | YAGNI, KISS |
| **Premature Optimization** | Optimizing without profiling | Profile first, optimize bottlenecks only | YAGNI |
| **Copy-Paste Programming** | Duplicate code everywhere | DRY — extract shared logic | DRY |
| **Magic Numbers** | Unexplained constants | Named constants with clear intent | KISS, Readability |
| **Singleton Overuse** | Global state everywhere | Use dependency injection instead | DIP, Low Coupling |
| **Base Class Bloat** | Inheritance hierarchy keeps growing | Prefer composition (CoI) | LSP, SRP |
| **Callback Hell** | Deeply nested callbacks | Use async/await, Promises | KISS, SLAP |
| **Premature Abstraction** | Interface for a single implementation | Wait for the 2nd use case (Rule of Three) | YAGNI, OCP |

## Selection Guide

```
What's your problem?
├─ Creating objects with complex config → Builder
├─ Creating families of related objects → Abstract Factory
├─ Creating objects without knowing the type → Factory Method
├─ Incompatible interfaces → Adapter
├─ Adding behavior without modifying original → Decorator
├─ Simplifying a complex subsystem → Facade
├─ Lazy loading / access control → Proxy
├─ Swapping algorithms → Strategy
├─ Need to notify → Observer
├─ Undo/redo operations → Command
├─ State-dependent behavior → State
├─ Request pipeline → Chain of Responsibility
├─ Data access abstraction → Repository
├─ Atomic transactions → Unit of Work
└─ Not sure yet → Start simple (KISS), add patterns when the need emerges (YAGNI)
```

## Pattern ↔ Principle Quick Map

| Pattern | Primary SOLID Principle | Primary GRASP Principle |
|---------|------------------------|------------------------|
| Strategy | OCP | Polymorphism, Protected Variations |
| Observer | — | Low Coupling, Indirection |
| Command | SRP | Controller |
| Decorator | OCP, SRP | Protected Variations |
| Adapter | OCP | Indirection, Protected Variations |
| Facade | — | Controller, Low Coupling |
| Factory Method | OCP, DIP | Creator |
| Builder | SRP | Pure Fabrication |
| Repository | DIP | Pure Fabrication |
| Proxy | — | Indirection |
| State | SRP | Polymorphism |
| Chain of Responsibility | — | Low Coupling |
| Unit of Work | SRP | Controller |
