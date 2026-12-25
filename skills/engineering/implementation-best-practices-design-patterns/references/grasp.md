# GRASP — General Responsibility Assignment Software Patterns

GRASP provides **9 principles** for deciding which class or object should carry which responsibility. Unlike SOLID (which focuses on class design), GRASP focuses on **responsibility assignment** — who does what in an object-oriented system.

**Origin:** Craig Larman, *Applying UML and Patterns* (1997)

---

## Quick Reference

| Principle | Core Question | SOLID Link |
|-----------|--------------|------------|
| **Information Expert** | Who has the data needed to fulfill this responsibility? | SRP |
| **Creator** | Who should create this object? | SRP, DIP |
| **Controller** | Who coordinates this use case? | SRP |
| **Low Coupling** | How do we minimize dependencies between classes? | DIP, ISP |
| **High Cohesion** | How do we keep classes focused? | SRP |
| **Polymorphism** | How do we handle type-specific behavior without conditionals? | OCP, LSP |
| **Pure Fabrication** | What if no domain object fits the responsibility? | SRP |
| **Indirection** | How do we decouple two components? | DIP, LoD |
| **Protected Variations** | How do we protect against variation and instability? | OCP, DIP |

---

## 1. Information Expert

**Principle:** Assign a responsibility to the class that has the information needed to fulfill it.

**The question:** "Who knows the data needed to do this?"

### JS/TS Example

```js
// ❌ Violation — OrderItem asks Order for data it already has
class Order {
  constructor(items) { this.items = items; }
  getItemTotal(item) {   // Order shouldn't calculate an item's total
    return item.price * item.quantity;
  }
}
const total = order.getItemTotal(someItem); // Awkward — why does Order know item math?

// ✅ Information Expert — Item has its own price and quantity
class OrderItem {
  constructor(product, quantity) {
    this.product = product;
    this.quantity = quantity;
  }
  getTotal() { return this.product.price * this.quantity; } // Item is the expert
}
class Order {
  constructor(items) { this.items = items; }
  getTotal() { return this.items.reduce((sum, item) => sum + item.getTotal(), 0); }
}
```

**When to apply:** Default choice. Always ask "who has the data?" before assigning a method.

**When to bend:** When the responsibility requires data from multiple objects. Then use a **Controller** or **Pure Fabrication** instead.

---

## 2. Creator

**Principle:** Assign class B the responsibility of creating instance of A if one of these is true:
- B aggregates A
- B contains A
- B records A
- B closely uses A
- B has the initializing data for A

**The question:** "Who should create this object?"

### JS/TS Example

```js
// ❌ Violation — some external service creates objects it shouldn't know about
class OrderService {
  createOrder(items) {
    const order = new Order();           // Service manually constructs Order
    order.items = items.map(item =>
      new OrderItem(item.product, item.qty)  // Service manually constructs OrderItems
    );
    order.status = new OrderStatus('pending'); // Service manually constructs Status
    return order;
  }
}

// ✅ Creator — Order creates its own items (it aggregates them)
class Order {
  constructor() { this.items = []; this.status = new OrderStatus('pending'); }

  addItem(product, quantity) {
    this.items.push(new OrderItem(product, quantity)); // Order is the Creator
  }

  // Factory method pattern — Order decides how items are created
  static fromCart(cart) {
    const order = new Order();
    for (const entry of cart.entries) {
      order.addItem(entry.product, entry.quantity);
    }
    return order;
  }
}
// Usage: const order = Order.fromCart(shoppingCart);
```

**When to apply:** When creating objects. Let the parent/aggregate create its children.

**When to bend:** When creation logic is complex or requires dependency injection — use a **Factory** or **Builder** instead (Pure Fabrication).

---

## 3. Controller

**Principle:** Assign the responsibility of coordinating a use case to a dedicated controller object. It shouldn't do the work itself — it delegates.

**The question:** "Who coordinates this use case?"

### JS/TS Example

```js
// ❌ Violation — UI handler contains business logic
app.post('/checkout', async (req, res) => {
  const cart = await cartRepo.get(req.body.cartId);
  const user = await userRepo.get(req.userId);
  // All business logic inline...
  if (cart.items.length === 0) return res.status(400).json({ error: 'Cart is empty' });
  const total = cart.items.reduce((s, i) => s + i.price * i.qty, 0);
  const charge = await stripe.charges.create({ amount: total, source: user.paymentMethod });
  const order = new Order(cart.items, user.id);
  await orderRepo.save(order);
  await emailService.send(user.email, 'Order confirmed');
  res.json({ orderId: order.id });
});

// ✅ Controller — thin handler delegates to a use-case controller
// checkout.controller.js (thin adapter — just HTTP ↔ domain translation)
app.post('/checkout', async (req, res) => {
  try {
    const result = await checkoutUseCase.execute({
      cartId: req.body.cartId,
      userId: req.userId,
    });
    res.status(201).json(result);
  } catch (err) {
    res.status(err.statusCode || 500).json({ error: err.message });
  }
});

// checkout.usecase.js (use case controller — coordinates, doesn't implement)
class CheckoutUseCase {
  constructor({ cartRepo, userRepo, orderRepo, paymentService, emailService }) {
    this.cartRepo = cartRepo;
    this.userRepo = userRepo;
    this.orderRepo = orderRepo;
    this.paymentService = paymentService;
    this.emailService = emailService;
  }

  async execute({ cartId, userId }) {
    const cart = await this.cartRepo.get(cartId);
    const user = await this.userRepo.get(userId);
    cart.validateNotEmpty();         // Domain logic in domain objects
    const charge = await this.paymentService.charge(cart.getTotal(), user.paymentMethod);
    const order = Order.fromCart(cart, userId);
    await this.orderRepo.save(order);
    await this.emailService.sendConfirmation(user.email, order);
    return { orderId: order.id, total: order.getTotal() };
  }
}
```

**When to apply:** For every use case / user story. One controller per use case.

**When to bend:** For simple CRUD where the controller would just pass through to a repository. A thin route handler is fine.

---

## 4. Low Coupling

**Principle:** Minimize the dependencies between classes. Changes in one class should minimally impact others.

**The question:** "How do I reduce the impact of change?"

### JS/TS Example

```js
// ❌ High coupling — direct imports of concrete implementations
class NotificationService {
  constructor() {
    this.emailSender = new SendGridClient(process.env.SENDGRID_KEY);
    this.smsSender = new TwilioClient(process.env.TWILIO_SID);
    this.pushSender = new FirebasePushClient(process.env.FIREBASE_KEY);
  }
  // If SendGrid → Mailgun migration, must edit this class
  // If adding a new channel, must edit this class
}

// ✅ Low coupling — depend on abstractions (interfaces in TS)
// channels.js — each channel is independently replaceable
class EmailChannel {
  constructor(provider) { this.provider = provider; } // Any provider: SendGrid, Mailgun, SES
  async send(to, message) { return this.provider.send({ to, ...message }); }
}

class NotificationService {
  constructor(channels) { this.channels = channels; }
  // Doesn't know or care about specific implementations
  async notify(user, message) {
    for (const channel of user.preferredChannels) {
      await this.channels[channel].send(user.contact[channel], message);
    }
  }
}
// Wiring happens at composition root, not inside classes
const notifier = new NotificationService({
  email: new EmailChannel(sendGridProvider),
  sms: new SmsChannel(twilioProvider),
  push: new PushChannel(firebaseProvider),
});
```

**When to apply:** Always. Low coupling is a universal goal. Use dependency injection, interfaces, and events.

**When to bend:** When the coupling is stable (e.g., depending on a standard library or a mature framework). Don't abstract things that never change.

---

## 5. High Cohesion

**Principle:** Keep classes focused on a single, related set of responsibilities. All methods should work toward the same purpose.

**The question:** "Does everything in this class belong together?"

### JS/TS Example

```js
// ❌ Low cohesion — User class does user data + auth + reporting + notifications
class UserManager {
  createUser(data) { /* ... */ }
  authenticate(email, password) { /* ... */ }
  generateUserReport(userId) { /* ... */ }
  sendPasswordReset(email) { /* ... */ }
  updateProfile(userId, data) { /* ... */ }
  validateToken(token) { /* ... */ }
  exportUsersCSV() { /* ... */ }
}

// ✅ High cohesion — each class has a focused, related set of methods
class UserRepository {
  create(data) { /* ... */ }
  findById(id) { /* ... */ }
  update(id, data) { /* ... */ }
  // All methods: CRUD on user data
}

class AuthService {
  authenticate(email, password) { /* ... */ }
  validateToken(token) { /* ... */ }
  sendPasswordReset(email) { /* ... */ }
  // All methods: authentication and authorization
}

class UserReportService {
  generateUserReport(userId) { /* ... */ }
  exportUsersCSV() { /* ... */ }
  // All methods: user reporting
}
```

**When to apply:** Always. High cohesion is the other side of Low Coupling — they reinforce each other.

**When to bend:** Same as SRP — don't over-split small, focused scripts.

---

## 6. Polymorphism

**Principle:** Handle type-specific behavior through polymorphism (method overriding, strategy pattern) instead of conditional logic (if/else, switch).

**The question:** "How do I handle different types without conditionals?"

### JS/TS Example

```js
// ❌ Conditional logic — must edit when adding new types
function calculateShipping(order) {
  switch (order.shippingMethod) {
    case 'standard': return order.weight * 0.5 + 5;
    case 'express': return order.weight * 1.0 + 15;
    case 'overnight': return order.weight * 2.0 + 30;
    case 'international': return order.weight * 3.0 + 50 + order.customsFee;
    // Every new shipping method requires editing this function (violates OCP)
  }
}

// ✅ Polymorphism — each type handles its own calculation
const shippingStrategies = {
  standard: (order) => order.weight * 0.5 + 5,
  express: (order) => order.weight * 1.0 + 15,
  overnight: (order) => order.weight * 2.0 + 30,
  international: (order) => order.weight * 3.0 + 50 + order.customsFee,
};

function calculateShipping(order) {
  const strategy = shippingStrategies[order.shippingMethod];
  if (!strategy) throw new Error(`Unknown shipping method: ${order.shippingMethod}`);
  return strategy(order);
}
// Adding 'drone' = one new entry, no edits to existing code
```

**When to apply:** Whenever you see a switch/if-else that branches on type.

**When to bend:** When there are only 1-2 branches and they're unlikely to grow. A simple if/else is simpler than a strategy map for 2 options.

---

## 7. Pure Fabrication

**Principle:** When no domain object naturally fits a responsibility, create a class that doesn't represent a domain concept — purely to achieve high cohesion and low coupling.

**The question:** "No domain object should own this responsibility. Who does?"

### JS/TS Example

```js
// ❌ Forcing domain objects to handle technical concerns
class User {
  constructor(name, email) { this.name = name; this.email = email; }
  // ❌ User shouldn't know about database persistence
  async save() {
    await db.query('INSERT INTO users (name, email) VALUES (?, ?)', [this.name, this.email]);
  }
  // ❌ User shouldn't know about CSV formatting
  toCSV() { return `${this.name},${this.email}`; }
  // ❌ User shouldn't know about JSON:API formatting
  toJSONAPI() { return { type: 'users', attributes: { name: this.name, email: this.email } }; }
}

// ✅ Pure Fabrication — create non-domain classes for technical concerns
class User {
  constructor(name, email) { this.name = name; this.email = email; }
  // Clean domain object — no technical baggage
}

class UserRepository {
  // Pure fabrication — not a domain concept, but achieves SRP + Low Coupling
  async save(user) { await db.query('INSERT INTO users ...', [user.name, user.email]); }
  async findById(id) { /* ... */ }
}

class UserCSVExporter {
  // Pure fabrication — not a domain concept
  export(users) { return users.map(u => `${u.name},${u.email}`).join('\n'); }
}

class UserJSONAPISerializer {
  // Pure fabrication — not a domain concept
  serialize(user) { return { type: 'users', attributes: { name: user.name, email: user.email } }; }
}
```

**When to apply:** Repositories, serializers, exporters, validators, mappers — all pure fabrications. They don't represent domain concepts but keep domain objects clean.

**When to bend:** Don't create a pure fabrication for a single method used once. Keep it inline until the need arises.

---

## 8. Indirection

**Principle:** Decouple two components by introducing an intermediary. The intermediary handles the communication, so neither component knows about the other.

**The question:** "How do I decouple A from B?"

### JS/TS Example

```js
// ❌ Direct coupling — Order knows about EmailService and AnalyticsService
class Order {
  complete() {
    this.status = 'completed';
    emailService.sendConfirmation(this);      // Direct dependency
    analyticsService.trackPurchase(this);     // Direct dependency
    inventoryService.updateStock(this.items); // Direct dependency
  }
}

// ✅ Indirection — use an event bus as intermediary
class Order {
  complete(eventBus) {
    this.status = 'completed';
    eventBus.publish('order.completed', { orderId: this.id, items: this.items });
    // Order doesn't know who's listening → fully decoupled
  }
}

// Each service subscribes independently
eventBus.subscribe('order.completed', async (event) => {
  await emailService.sendConfirmation(event.orderId);
});
eventBus.subscribe('order.completed', async (event) => {
  await analyticsService.trackPurchase(event.orderId);
});
eventBus.subscribe('order.completed', async (event) => {
  await inventoryService.updateStock(event.items);
});
```

**Common Indirection Patterns:**

| Pattern | Intermediary | Decouples |
|---------|-------------|-----------|
| Event Bus | Message broker / in-process bus | Publisher ↔ Subscriber |
| Adapter | Wrapper class | Your code ↔ Third-party library |
| Facade | Simplified interface | Client ↔ Complex subsystem |
| Proxy | Stand-in object | Client ↔ Real object |
| Dependency Injection | IoC container / constructor params | High-level ↔ Low-level modules |

**When to apply:** When two components need to communicate but shouldn't know about each other.

**When to bend:** When there's only one consumer and the relationship is stable. Indirection adds complexity — don't add it speculatively.

---

## 9. Protected Variations

**Principle:** Identify points of predicted variation or instability. Protect the rest of the system from those variations by defining stable interfaces around them.

**The question:** "What's likely to change, and how do I shield the rest of the system?"

> **This is the unifying principle.** OCP, DIP, Strategy Pattern, and Adapter Pattern are all specific techniques for achieving Protected Variations.

### JS/TS Example

```js
// ❌ Unprotected — every variation ripples through the codebase
class TaxCalculator {
  calculate(amount, country) {
    // What happens when we add 5 more countries? Or regions within countries?
    if (country === 'US') return amount * 0.07;
    if (country === 'DE') return amount * 0.19;
    if (country === 'UK') return amount * 0.20;
    return 0;
  }
}

// ✅ Protected Variations — isolate the unstable part behind a stable interface
// The interface is STABLE — it won't change even as tax rules evolve
class TaxCalculator {
  constructor(taxRateProvider) {
    this.taxRateProvider = taxRateProvider; // The variation is protected
  }
  calculate(amount, region) {
    const rate = this.taxRateProvider.getRate(region);
    return amount * rate;
  }
}

// The UNSTABLE part (tax rates) is isolated — changes don't ripple
const staticTaxProvider = {
  getRate(region) {
    const rates = { US: 0.07, DE: 0.19, UK: 0.20 };
    return rates[region] ?? 0;
  }
};

// Later: swap to API-based provider — TaxCalculator doesn't change at all
const apiTaxProvider = {
  async getRate(region) {
    const response = await fetch(`/api/tax-rates/${region}`);
    return response.json().rate;
  }
};

// Even later: add caching, fallbacks — all outside TaxCalculator
const cachedTaxProvider = {
  cache: new Map(),
  async getRate(region) {
    if (this.cache.has(region)) return this.cache.get(region);
    const rate = await apiTaxProvider.getRate(region);
    this.cache.set(region, rate);
    return rate;
  }
};
```

**How Protected Variations Unifies Other Principles:**

| Principle | How It Serves Protected Variations |
|-----------|-----------------------------------|
| **OCP** | Protects against new variants by allowing extension without modification |
| **DIP** | Protects against implementation changes by depending on abstractions |
| **Strategy Pattern** | Protects against algorithm changes by swapping strategies |
| **Adapter Pattern** | Protects against third-party API changes by wrapping them |
| **Interface Segregation** | Protects clients from changes in interfaces they don't use |
| **Event-Driven** | Protects publishers from changes in consumer requirements |

**When to apply:** When you can identify a likely axis of change (tax rules, payment providers, notification channels). Protect it with an interface.

**When to bend:** When you can't predict the variation. Don't protect everything — protect what you have reason to believe will change. Over-protection is over-engineering (YAGNI).

---

## GRASP ↔ SOLID Quick Mapping

| GRASP | SOLID Equivalent | Relationship |
|-------|-----------------|--------------|
| Information Expert | SRP | Expert naturally has one responsibility |
| Creator | SRP + DIP | Creation is a responsibility; decouple with factories |
| Controller | SRP | Use case coordination is one responsibility |
| Low Coupling | DIP + ISP | Both aim to minimize dependency surface |
| High Cohesion | SRP | Both aim for focused, single-purpose classes |
| Polymorphism | OCP + LSP | Type-specific behavior without conditionals |
| Pure Fabrication | SRP | Fabrication exists because domain objects should stay pure |
| Indirection | DIP + LoD | Both create intermediaries to decouple |
| Protected Variations | OCP + DIP | **The meta-principle** — both OCP and DIP are techniques for PV |
