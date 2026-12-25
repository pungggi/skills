# Testing Best Practices

## Test Pyramid

```
        ╱  E2E  ╲           Few, slow, brittle
       ╱──────────╲         Tests the full user flow
      ╱ Integration ╲       Moderate number
     ╱────────────────╲     Tests module interactions
    ╱   Unit Tests      ╲   Many, fast, reliable
   ╱──────────────────────╲ Tests individual functions/classes
```

**Ratio guideline:** 70% unit / 20% integration / 10% E2E

## Unit Testing

### What Makes a Good Unit Test
- **Fast** — Runs in milliseconds
- **Isolated** — No dependencies on external systems (PIT principle)
- **Repeatable** — Same result every time
- **Self-validating** — Pass or fail, no manual checking
- **Timely** — Written at or before the code (TDD)

### Test Structure: Arrange-Act-Assert (AAA)
```python
def test_discount_applied_to_premium_customer():
    # Arrange
    customer = Customer(type="premium")
    order = Order(total=100)
    calculator = DiscountCalculator()

    # Act
    final_price = calculator.calculate(customer, order)

    # Assert
    assert final_price == 80
```

### Naming Conventions
```
test_[unit]_[scenario]_[expected_result]

Examples:
test_calculateDiscount_premiumCustomer_returns20PercentOff
test_validateEmail_invalidFormat_returnsFalse
test_saveUser_duplicateEmail_throwsConflictError
```

### What to Test
| ✅ Test This | ❌ Don't Test This |
|-------------|-------------------|
| Business logic | Framework internals |
| Edge cases | Language built-ins |
| Error handling | Third-party library behavior |
| State transitions | Simple getters/setters |
| Validation rules | UI styling |
| Boundary values | Configuration loading (unless custom) |

## Test Doubles (Mocking)

| Type | Purpose | When |
|------|---------|------|
| **Stub** | Returns predefined values | When you need specific responses |
| **Mock** | Verifies interactions | When behavior matters more than return value |
| **Spy** | Records interactions | When you need to verify after execution |
| **Fake** | Working but simplified implementation | In-memory database, fake file system |

### Mocking Best Practices
```python
# BAD: Over-mocked — tests implementation details
def test_process(mocker):
    mock_validator = mocker.Mock()
    mock_validator.validate.return_value = True
    mock_db = mocker.Mock()
    mock_db.save.return_value = 1
    mock_logger = mocker.Mock()
    # Testing that mocks were called, not actual behavior

# GOOD: Minimal mocking — only external dependencies
def test_order_creates_with_valid_data():
    db = InMemoryOrderDB()           # Fake, not mock
    service = OrderService(db=db)     # Only mock what's truly external
    result = service.create(valid_order)
    assert result.id is not None
    assert db.find(result.id).status == "created"
```

## Test-Driven Development (TDD)

### Red → Green → Refactor Cycle
```
1. 🔴 RED:    Write a failing test
2. 🟢 GREEN:  Write minimum code to pass
3. 🔵 REFACTOR: Clean up while keeping tests green
4. Repeat
```

### TDD Laws (Uncle Bob)
1. **Never** write production code except to make a failing test pass
2. **Don't** write more of a test than sufficient to fail
3. **Don't** write more production code than sufficient to pass

### When TDD Shines
- New features with clear requirements
- Bug fixes (write test that reproduces bug first)
- Complex business logic
- APIs and public interfaces

### When TDD Is Overkill
- Quick prototypes / spikes
- UI layout / styling
- Trivial CRUD operations
- Exploratory code

## Integration Testing

### Best Practices
- Use **real databases** (in-memory or test containers) over mocks
- **Clean state** before each test or test suite
- Test **contracts** between modules
- Use **builders** for complex test data

### Test Containers Pattern
```python
@pytest.fixture
def db():
    container = PostgresContainer("postgres:15")
    container.start()
    db = Database(container.get_connection_url())
    yield db
    container.stop()
```

## E2E Testing

### Best Practices
- Test **critical user journeys**, not every path
- Use **page objects** to abstract UI interactions
- Run against **real environment** (staging)
- Keep tests **independent** — no order dependencies
- Use **unique test data** per run

## Coverage Guidelines

| Coverage Type | Target | Notes |
|--------------|--------|-------|
| Line coverage | 80%+ | Good baseline |
| Branch coverage | 70%+ | More meaningful than line coverage |
| Critical path | 100% | Payment, auth, data integrity |

> **Coverage is a measure of what's tested, not of test quality.** 100% coverage with bad tests = zero value.

## TDD Challenges and Trade-offs

TDD is powerful but not universal. Here are the real-world objections and how to handle them.

### "TDD slows me down during prototyping"

**Valid concern:** Writing tests first adds ~15-30% time upfront for exploratory code that may be thrown away.

**Resolution:**
- **Spikes** (throwaway exploration): Skip TDD entirely. Timebox it (1-2 days). Don't commit spike code to production.
- **Prototypes meant to evolve:** Write characterization tests for stable interfaces, not for internals.
- **Production features:** Always TDD. The upfront cost pays back in regression safety.

```js
// ✅ For a spike — just explore, no tests
// spike/explore-algorithm.js (don't merge this)
function experimentalSort(data) {
  // Trying something wild — tests would constrain exploration
  return data.reduce(/* ... */, []);
}

// ✅ For production — TDD from the start
// src/sort.test.js
import { sortByPriority } from './sort.js';

test('sortByPriority sorts by priority ascending', () => {
  const items = [{ name: 'C', priority: 3 }, { name: 'A', priority: 1 }, { name: 'B', priority: 2 }];
  const result = sortByPriority(items);
  expect(result.map(i => i.name)).toEqual(['A', 'B', 'C']);
});

test('sortByPriority handles empty array', () => {
  expect(sortByPriority([])).toEqual([]);
});

test('sortByPriority handles equal priorities (stable sort)', () => {
  const items = [{ name: 'B', priority: 1 }, { name: 'A', priority: 1 }];
  expect(sortByPriority(items).map(i => i.name)).toEqual(['B', 'A']);
});
```

### "TDD doesn't work well for UI/layouts"

**Valid concern:** Pixel-perfect tests are brittle. Testing "does this look right" is hard.

**Resolution:**
- **Don't test visual layout with unit tests.** Use visual regression tools (Chromatic, Percy) for that.
- **DO test UI logic:** rendering conditions, state changes, event handlers, accessibility.

```js
// ❌ Brittle — testing CSS values
test('button has blue background', () => {
  const { container } = render(<Button />);
  expect(container.firstChild).toHaveStyle('background-color: #3B82F6');
});

// ✅ Test behavior, not styling
test('submit button is disabled when form is invalid', () => {
  render(<Form />);
  expect(screen.getByRole('button', { name: /submit/i })).toBeDisabled();
});

test('submit button becomes enabled when all fields are valid', async () => {
  render(<Form />);
  await userEvent.type(screen.getByLabelText(/email/i), 'test@example.com');
  await userEvent.type(screen.getByLabelText(/name/i), 'John');
  expect(screen.getByRole('button', { name: /submit/i })).toBeEnabled();
});

// ✅ Test accessibility
test('error message is announced to screen readers', async () => {
  render(<Form />);
  await userEvent.click(screen.getByRole('button', { name: /submit/i }));
  expect(screen.getByRole('alert')).toHaveTextContent(/email is required/i);
});
```

### "Mock-heavy tests become fragile"

**Valid concern:** Over-mocked tests break when implementation details change, even when behavior is correct. Tests become a straightjacket, not a safety net.

**Resolution:** Use the **Mocking Spectrum** — prefer the lightest touch that works.

```
Lightest ←――――――――――――――――――――――――――――――――→ Heaviest
 No mock → Fake → Stub → Spy → Mock

 Always prefer left over right when possible.
```

```js
// ❌ Fragile — over-mocked, tests implementation details
test('user service creates user', () => {
  const mockValidator = { validate: jest.fn().mockReturnValue(true) };
  const mockRepo = { save: jest.fn().mockResolvedValue({ id: 1 }) };
  const mockEventBus = { publish: jest.fn() };
  const mockLogger = { log: jest.fn() };

  const service = new UserService(mockValidator, mockRepo, mockEventBus, mockLogger);
  await service.create({ email: 'test@test.com', name: 'Test' });

  expect(mockValidator.validate).toHaveBeenCalledWith({ email: 'test@test.com', name: 'Test' });
  expect(mockRepo.save).toHaveBeenCalledWith({ email: 'test@test.com', name: 'Test' });
  expect(mockEventBus.publish).toHaveBeenCalledWith('user.created', { id: 1 });
  expect(mockLogger.log).toHaveBeenCalledWith('User created: 1');
  // If we add caching, this test breaks even though behavior is identical
});

// ✅ Resilient — uses fake, tests behavior not implementation
const InMemoryUserRepo = {
  users: new Map(),
  async save(user) { const saved = { ...user, id: this.users.size + 1 }; this.users.set(saved.id, saved); return saved; },
  async findById(id) { return this.users.get(id); },
};

test('user service creates a retrievable user', async () => {
  const repo = { ...InMemoryUserRepo, users: new Map() }; // Fresh fake per test
  const service = new UserService(repo);

  const created = await service.create({ email: 'test@test.com', name: 'Test' });

  // Test behavior: what the service DOES, not how it does it
  expect(created.id).toBeDefined();
  expect(created.email).toBe('test@test.com');
  const found = await repo.findById(created.id);
  expect(found.name).toBe('Test');
});
// This test survives implementation changes (caching, logging, events) as long as behavior is correct
```

### "Tests become second-class citizens over time"

**Valid concern:** Tests rot. They're not reviewed as carefully, they accumulate tech debt, and eventually the team stops trusting them.

**Resolution:** Apply the same standards to test code as production code.

| Symptom | Cause | Fix |
|---------|-------|-----|
| Tests are unreadable | Copy-pasted setup, no structure | Extract test builders, use AAA pattern |
| Tests are slow | Real I/O, network calls | Use fakes, in-memory databases |
| Tests are flaky | Timing, shared state, external services | Isolate (PIT), mock external services |
| Tests never fail | Testing trivial things | Remove useless tests, add edge case tests |
| Tests are fragile | Over-mocked internals | Test through public interface, use fakes |
| No one updates tests | Tests aren't in the definition of done | CI must pass; test changes are in the same PR |

```js
// ✅ Apply Boy Scout Rule to tests too
// Before (rotting test):
test('it works', () => {
  const r = svc.doThing({ a: 1, b: 2, c: 3, d: 4, e: 5 });
  expect(r).toBeTruthy();
});

// After (BSR cleanup):
test('calculateTotal returns sum of all item prices', () => {
  const items = [
    { name: 'Book', price: 20 },
    { name: 'Pen', price: 5 },
  ];
  const result = orderService.calculateTotal(items);
  expect(result).toBe(25);
});
```

### When to Adapt or Skip TDD

| Scenario | TDD Approach | Why |
|----------|-------------|-----|
| New feature, clear spec | **Full TDD** (red→green→refactor) | Maximum safety |
| Bug fix | **Test-first** (write failing test reproducing bug, then fix) | Prevents regression |
| Spike / exploration | **No TDD** | Code may be thrown away |
| UI layout / styling | **No unit TDD** (use visual regression tools) | Unit tests are the wrong tool |
| Complex refactoring | **Characterization tests first** (capture current behavior) | Safety net before changing code |
| Legacy code, no tests | **Pinch point tests** (test at module boundary) | Don't try to unit-test internals first |
| Simple CRUD | **Integration test + a few unit tests** | Full TDD is overkill |
| Data pipeline / ETL | **Integration + snapshot tests** | Test data transformations end-to-end |

---

## Anti-Patterns to Avoid

| Anti-Pattern | Why It's Bad | Fix |
|-------------|--------------|-----|
| **Flaky tests** | Non-deterministic, erode trust | Fix root cause, never ignore |
| **Test interdependence** | One failure cascades | PIT — isolate every test |
| **Testing private methods** | Couples tests to implementation | Test through public interface |
| **Assertion roulette** | Multiple asserts, unclear which failed | One assertion per test or descriptive messages |
| **Happy path only** | Misses bugs in error handling | Test edge cases, errors, boundaries |
| **Sleep/wait in tests** | Timing-dependent, slow | Use polling, events, or callbacks |
