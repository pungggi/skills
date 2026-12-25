# Naming Conventions — Quick Reference

Good names make code self-documenting. A well-named variable/function often eliminates the need for comments.

## General Principles

| Principle | Rule | Example |
|-----------|------|---------|
| **Reveal Intent** | Name should explain WHY, not WHAT | `daysSinceLastLogin` not `d1` |
| **Avoid Disinformation** | Don't name things misleadingly | Don't call a List a "AccountGroup" |
| **Make Meaningful Distinctions** | Don't add noise words | `Product` not `ProductInfo` or `ProductData` |
| **Use Pronounceable Names** | Humans read code aloud | `customerAge` not `custAge` or `x1` |
| **Use Searchable Names** | Easy to find with grep/IDE | `MAX_RETRY_ATTEMPTS` not `7` |
| **Avoid Encodings** | No type prefixes (Hungarian) | `firstName` not `strFirstName` |

## Variables

### ✅ Good
```python
elapsed_time_in_days
days_since_creation
file_size_in_bytes
is_authenticated
has_permission
max_retry_attempts
```

### ❌ Bad
```python
d               # What is d?
data            # What data?
info            # Vague
temp            # Temporary... what?
flag            # Flag for what?
x1, x2, x3     # Meaningless
theThing        # Noise word "the"
```

### Booleans
```
✅ is_active, has_permission, can_edit, should_retry, was_deleted
❌ active, permission, edit, retry, deleted, status
```

## Functions / Methods

### Naming Patterns
| Pattern | Format | Example |
|---------|--------|---------|
| Command | `verbNoun()` | `deleteUser()`, `sendEmail()` |
| Query | `getNoun()` / `isCondition()` | `getUserById()`, `isValid()` |
| Event handler | `onEvent()` / `handleEvent()` | `onClick()`, `handleError()` |
| Factory | `createNoun()` | `createConnection()` |
| Assertion | `assertCondition()` | `assertNotNull()` |

### ✅ Good
```python
def find_user_by_email(email: str) -> User:
def calculate_total_price(items: list) -> float:
def is_valid_email(email: str) -> bool:
def send_welcome_email(user: User) -> None:
```

### ❌ Bad
```python
def process(data):           # Process what?
def handle(x):               # Handle what?
def do_stuff():              # What stuff?
def calc(a, b):              # Calculate what from what?
def user():                  # Get? Set? Check? Create?
```

## Classes / Types

### ✅ Good — Nouns that describe what the class IS
```python
class UserRepository:        # Not UserMgr, UserData, UserInfo
class PaymentProcessor:      # Not PaymentProc, PmtProc
class EmailValidator:
class ShoppingCart:
```

### ❌ Bad
```python
class Manager:               # Manager of what?
class Helper:                # Helper for what?
class Util:                  # Catch-all → god class
class Data:                  # What data?
class Thing:                 # Vague
```

## Constants

```python
# ✅ UPPER_SNAKE_CASE — clearly signals "this is a constant"
MAX_LOGIN_ATTEMPTS = 5
DEFAULT_TIMEOUT_SECONDS = 30
API_BASE_URL = "https://api.example.com"

# ❌ Magic numbers scattered in code
if attempts > 5: ...
timeout = 30
fetch("https://api.example.com" + path)
```

## Enums

```python
# ✅ PascalCase for enum type, UPPER for values (or PascalCase depending on language)
class OrderStatus(Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"
```

## Databases

| Element | Convention | Example |
|---------|-----------|---------|
| Table | snake_case, plural | `users`, `order_items` |
| Column | snake_case | `first_name`, `created_at` |
| Primary key | `id` or `table_name_id` | `id`, `user_id` |
| Foreign key | `referenced_table_id` | `user_id`, `order_id` |
| Join table | `table1_table2` | `users_roles` |
| Boolean | `is_` or `has_` prefix | `is_active`, `has_verified_email` |
| Timestamp | `verb_at` | `created_at`, `updated_at`, `deleted_at` |

## Files & Directories

| Element | Convention | Example |
|---------|-----------|---------|
| Source files | kebab-case or PascalCase | `user-repository.ts` or `UserRepository.ts` |
| Test files | source name + `.test` or `.spec` | `user-repository.test.ts` |
| Config files | dot prefix for hidden | `.env`, `.eslintrc` |
| Directories | kebab-case | `api-handlers/`, `user-management/` |

## Language-Specific Quick Guide

| Language | Variables | Functions | Classes | Constants |
|----------|-----------|-----------|---------|-----------|
| Python | `snake_case` | `snake_case` | `PascalCase` | `UPPER_SNAKE` |
| JavaScript/TS | `camelCase` | `camelCase` | `PascalCase` | `UPPER_SNAKE` |
| Java | `camelCase` | `camelCase` | `PascalCase` | `UPPER_SNAKE` |
| C# | `camelCase` | `PascalCase` | `PascalCase` | `PascalCase` |
| Go | `camelCase` | `PascalCase` (exported) | `PascalCase` | `camelCase` |
| Rust | `snake_case` | `snake_case` | `PascalCase` | `UPPER_SNAKE` |
| SQL | `snake_case` | `snake_case` | — | `UPPER_SNAKE` |

## The Renaming Test

> If you rename a variable/function/class and the code becomes harder to understand, the original name was wrong. If renaming makes it clearer, the original name was wrong. If renaming doesn't change readability, both names are equally good (or bad).
