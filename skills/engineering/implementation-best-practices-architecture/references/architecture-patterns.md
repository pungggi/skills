# Modern Architecture Patterns (2024–2025)

System-level guidance for choosing the right architecture. Not every project needs microservices — often the simplest architecture that works is the best one.

## Architecture Decision Framework

```
What's your context?
│
├─ Single team, single domain, <50k users
│  └─ → Modular Monolith (or even plain monolith)
│
├─ Multiple teams, clear domain boundaries, independent scaling needs
│  └─ → Microservices
│
├─ Event-driven workflows, async processing, data pipelines
│  └─ → Event-Driven Architecture
│
├─ Sporadic traffic, pay-per-use, simple request-response
│  └─ → Serverless / FaaS
│
├─ Multiple frontend teams, independent UI deployment
│  └─ → Micro-Frontends
│
└─ Public API, multiple consumers, contract-first teams
   └─ → API-First Design
```

---

## 1. Modular Monolith

**What:** A single deployed application with strict internal module boundaries. Each module has its own domain, data, and public API. Modules communicate through well-defined interfaces — not by reaching into each other's internals.

**When to use:**
- Single team or small number of teams (2–5)
- Clear domain boundaries exist but deployment complexity isn't justified
- You want the simplicity of one deployment with the structure of microservices
- Starting a new project — you can always extract modules into services later

**When NOT to use:**
- You have 10+ independent teams that need to deploy independently
- Different modules have radically different scaling requirements
- You can't enforce module boundaries in your codebase (no discipline)

### JS/TS Example

```js
// ❌ Flat monolith — everything imports everything
// src/models/user.js
const { sendEmail } = require('../utils/email');
const { generateInvoice } = require('../billing/invoice');
const { updateDashboard } = require('../analytics/dashboard');
// Tightly coupled → changes cascade across modules

// ✅ Modular monolith — strict boundaries
// src/modules/user/user.service.js
class UserService {
  // Dependencies injected, not imported from other modules
  constructor({ eventBus, userRepo }) {
    this.eventBus = eventBus;
    this.userRepo = userRepo;
  }

  async register(email, name) {
    const user = await this.userRepo.create({ email, name });
    // Communicate via events, not direct calls
    this.eventBus.publish('user.registered', { userId: user.id, email });
    return user;
  }
}

// src/modules/billing/billing.service.js
class BillingService {
  constructor({ eventBus, billingRepo }) {
    // Subscribe to events from other modules
    eventBus.subscribe('user.registered', (event) => {
      this.createFreeTierAccount(event.userId);
    });
  }
}

// src/modules/analytics/analytics.service.js
class AnalyticsService {
  constructor({ eventBus }) {
    eventBus.subscribe('user.registered', (event) => {
      this.trackSignup(event.userId);
    });
  }
}
```

### Module Boundary Rules

```
✅ Allowed within a module:
  - Import anything inside the same module
  - Import from a shared kernel (common types, utilities)

❌ Forbidden across modules:
  - Direct import of another module's internal classes/functions
  - Direct database queries to another module's tables
  - Sharing the same ORM model between modules

✅ Allowed across modules:
  - Public API (explicitly exported interface)
  - Event bus (async, decoupled communication)
  - Shared kernel (read-only common types)
```

---

## 2. Event-Driven Architecture

**What:** Components communicate by producing and consuming events. No direct calls — just "something happened" messages on a bus or queue.

**When to use:**
- Async workflows (order placed → payment → shipping → notification)
- Loose coupling between services is critical
- You need audit trails or replay capability
- Data pipelines, real-time processing, CQRS

**When NOT to use:**
- Simple CRUD with synchronous requirements
- Small team that doesn't need the complexity
- When consistency must be immediate (eventual consistency adds latency)

### JS/TS Example

```js
// ❌ Synchronous chain — cascading failures, tight coupling
async function placeOrder(order) {
  await db.saveOrder(order);                    // If DB fails, everything fails
  await paymentService.charge(order);           // If payment is slow, user waits
  await inventoryService.reserve(order.items);  // If inventory is down, order stuck
  await emailService.sendConfirmation(order);   // If email fails, order lost?
  await analyticsService.trackPurchase(order);  // Why is analytics blocking checkout?
}

// ✅ Event-driven — resilient, decoupled, each service handles its own
const EventBus = {
  handlers: new Map(),
  publish(event, data) {
    const handlers = this.handlers.get(event) || [];
    handlers.forEach(handler => handler(data).catch(err =>
      console.error(`Handler failed for ${event}:`, err)
    ));
  },
  subscribe(event, handler) {
    if (!this.handlers.has(event)) this.handlers.set(event, []);
    this.handlers.get(event).push(handler);
  }
};

// Order service only cares about saving the order
async function placeOrder(order) {
  const saved = await db.saveOrder(order);
  EventBus.publish('order.placed', saved);
  return { status: 'pending', orderId: saved.id };
}

// Each service subscribes independently
EventBus.subscribe('order.placed', (order) => paymentService.charge(order));
EventBus.subscribe('order.paid', (order) => inventoryService.reserve(order.items));
EventBus.subscribe('order.paid', (order) => emailService.sendConfirmation(order));
EventBus.subscribe('order.placed', (order) => analyticsService.trackPurchase(order));
// Adding a new reaction = subscribing a new handler, no changes to order service
```

### Event-Driven Trade-offs

| Benefit | Cost |
|---------|------|
| Loose coupling | Harder to trace flow (event chain debugging) |
| Resilience (one service down doesn't block others) | Eventual consistency (users may see stale data) |
| Easy to add new reactions | Need event versioning strategy |
| Natural audit trail | Need idempotent handlers (events may deliver twice) |
| Independent scaling | Infrastructure complexity (Kafka, RabbitMQ, SQS) |

---

## 3. Serverless / Functions as a Service (FaaS)

**What:** You write functions, the cloud provider runs them. No servers to manage. Pay per invocation.

**When to use:**
- Sporadic or unpredictable traffic
- Event-triggered processing (file uploads, webhooks, scheduled jobs)
- Simple request-response APIs with low latency requirements
- Prototyping and MVPs (fast time to market)

**When NOT to use:**
- Long-running processes (most FaaS have 15-min limits)
- Steady high traffic (reserved instances are cheaper)
- Stateful applications that need persistent connections
- Tight latency requirements (cold starts add 100ms–5s)

### JS/TS Example — AWS Lambda

```js
// ❌ Treating serverless like a traditional server
let dbConnection = null; // Global state? Cold starts will hurt
function handler(event) {
  if (!dbConnection) dbConnection = createConnection(); // Slow first request
  // 500ms cold start + 200ms connection = 700ms wasted
  return dbConnection.query('SELECT ...');
}

// ✅ Serverless-native patterns
// 1. Keep functions small, focused, stateless
export const handler = async (event) => {
  const { orderId } = event.pathParameters;
  const order = await getOrder(orderId); // Use connection pooling (RDS Proxy)
  return { statusCode: 200, body: JSON.stringify(order) };
};

// 2. Use cold start mitigation
import { DynamoDBClient, GetItemCommand } from '@aws-sdk/client-dynamodb';
// SDK imports happen outside handler → reused across warm invocations
const dynamo = new DynamoDBClient({});

export const handler = async (event) => {
  const { orderId } = event.pathParameters;
  const result = await dynamo.send(new GetItemCommand({
    TableName: process.env.TABLE_NAME,
    Key: { id: { S: orderId } },
  }));
  return { statusCode: 200, body: JSON.stringify(result.Item) };
};

// 3. Chain functions with Step Functions for complex workflows
// Don't build a monolith inside a Lambda
```

### Serverless Best Practices

| Practice | Why |
|----------|-----|
| **Keep functions small** | Faster cold starts, easier to debug |
| **Use connection pooling** | Don't open a new DB connection per invocation |
| **Initialize outside handler** | SDK clients, config → reused across warm calls |
| **Idempotent handlers** | Cloud providers may invoke more than once |
| **Use Step Functions for workflows** | Don't build state machines inside a function |
| **Monitor cold starts** | Use provisioned concurrency for latency-sensitive paths |
| **Separate warm paths** | Keep frequently-hit functions lean (fewer dependencies = faster cold start) |

---

## 4. Micro-Frontends

**What:** Extend microservices philosophy to the frontend. Each team owns a vertical slice — backend + frontend — and deploys independently.

**When to use:**
- 3+ frontend teams working on the same product
- Different parts of the UI have different release cycles
- You need technology diversity across teams (React + Vue + vanilla)
- Independent deployment is a business requirement

**When NOT to use:**
- Single frontend team (overhead dominates)
- Small-to-medium application
- Users won't benefit from independent deployments

### JS/TS Example — Module Federation (Webpack 5)

```js
// ❌ Monolithic frontend — every team blocks every release
// mega-app/
//   src/
//     checkout/    ← Team A
//     catalog/     ← Team B
//     profile/     ← Team C
//   package.json   ← One version of React. All teams must agree.
//   deploy.sh      ← One deployment. Any team's bug blocks all teams.

// ✅ Micro-frontends with Module Federation
// app-shell/ (host) — thin shell that loads remote modules
// webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        checkout: 'checkout@http://cdn.example.com/checkout/remoteEntry.js',
        catalog: 'catalog@http://cdn.example.com/catalog/remoteEntry.js',
        profile: 'profile@http://cdn.example.com/profile/remoteEntry.js',
      },
      shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
    }),
  ],
};

// app-shell/src/App.js
const Checkout = React.lazy(() => import('checkout/Checkout'));
const Catalog = React.lazy(() => import('catalog/Catalog'));
const Profile = React.lazy(() => import('profile/Profile'));

function App() {
  return (
    <Router>
      <Route path="/checkout" element={<Suspense fallback="Loading..."><Checkout /></Suspense>} />
      <Route path="/catalog" element={<Suspense fallback="Loading..."><Catalog /></Suspense>} />
      <Route path="/profile" element={<Suspense fallback="Loading..."><Profile /></Suspense>} />
    </Router>
  );
}
// Each micro-frontend is built, deployed, and cached independently
```

### Micro-Frontend Rules

| Rule | Why |
|------|-----|
| **Shared dependencies must be singleton** | Avoid loading React twice |
| **Each team owns their route** | No cross-team UI coupling |
| **Communicate via custom events or shared state** | Don't import from other micro-frontends |
| **Design system for visual consistency** | Shared component library, not shared code |
| **Independent CI/CD per micro-frontend** | That's the whole point |

---

## 5. API-First Design

**What:** Define the API contract (OpenAPI/GraphQL schema) before writing implementation. The contract is the source of truth — not the code.

**When to use:**
- Public APIs or APIs consumed by multiple teams
- Frontend and backend teams work in parallel
- You need mock servers for development
- Contract testing between services

**When NOT to use:**
- Internal prototypes that won't be shared
- Single-developer projects where the overhead isn't justified

### JS/TS Example — OpenAPI Contract-First

```yaml
# openapi.yaml — written BEFORE any code
openapi: 3.0.3
info:
  title: User Service
  version: 1.0.0
paths:
  /users:
    post:
      summary: Create a user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, name]
              properties:
                email:
                  type: string
                  format: email
                name:
                  type: string
                  minLength: 1
                  maxLength: 100
      responses:
        '201':
          description: User created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          description: Validation error
        '409':
          description: Email already exists
```

```js
// ✅ Generate types and validators from the contract
// npm run generate  →  auto-generates TypeScript types + Express validators

// src/routes/users.js — implementation matches the contract exactly
import { validateCreateUser } from './generated/validators.js';

app.post('/users', validateCreateUser, async (req, res) => {
  // req.body is already validated against the OpenAPI schema
  const user = await userService.create(req.body);
  res.status(201).json(user); // Response shape matches the contract
});
```

### API-First Workflow

```
1. Write OpenAPI spec (or GraphQL schema)   ← Team agreement
2. Generate types, validators, mocks         ← Automation
3. Frontend builds against mock server       ← Parallel work
4. Backend implements against the contract   ← No guesswork
5. Contract tests verify compliance          ← CI/CD gate
6. API versioning from day one               ← Evolution safety
```

### API-First Best Practices

| Practice | Why |
|----------|-----|
| **Write the spec before code** | Forces design thinking before implementation |
| **Generate types from spec** | Eliminates frontend/backend type mismatches |
| **Use mock servers in development** | Frontend doesn't wait for backend |
| **Run contract tests in CI** | Catch breaking changes before deployment |
| **Version your API** | `/v1/`, `/v2/` — never break existing consumers |
| **Document error responses** | Consumers need to handle errors gracefully |

---

## Architecture Comparison Matrix

| Attribute | Modular Monolith | Microservices | Event-Driven | Serverless | Micro-Frontends |
|-----------|-----------------|---------------|--------------|------------|-----------------|
| **Complexity** | Low | High | High | Medium | High |
| **Team size** | 1–3 teams | 5+ teams | 3+ teams | Any | 3+ frontend teams |
| **Deployment** | Single unit | Independent services | Independent services | Per function | Independent UIs |
| **Scaling** | Vertical | Horizontal per service | Per consumer | Automatic | N/A (CDN) |
| **Consistency** | Strong | Eventual (often) | Eventual | Strong (per fn) | Eventual (UI) |
| **Operational cost** | Low | High (orchestration) | High (message brokers) | Pay per use | Medium (CDN + infra) |
| **Best starting point** | ✅ Yes | ❌ Usually premature | ❌ Usually premature | ✅ For event processing | ❌ Usually premature |

> **Rule of thumb:** Start with a modular monolith. Extract services only when you have a clear, measurable reason (independent scaling, team autonomy, deployment velocity). Moving from monolith to microservices is easier than moving from microservices to monolith.

---

## Further Reading

- [Modular Monolith primer](https://www.kamilgrzybek.com/blog/modular-monolith-primary-architecture)
- [Event-Driven Architecture patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/category/messaging)
- [Serverless Best Practices (AWS)](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Module Federation docs](https://module-federation.github.io/)
- [OpenAPI Specification](https://swagger.io/specification/)
