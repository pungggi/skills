# Refactoring Techniques — Quick Reference

Refactoring changes code structure without changing behavior. Always have tests before refactoring.

## Method-Level Refactorings

### Extract Method
**When:** A method is too long or has identifiable blocks.
```
Before:
  function printReport(data) {
      // format header
      // format body
      // format footer
      // print
  }

After:
  function printReport(data) {
      const header = formatHeader(data);
      const body = formatBody(data);
      const footer = formatFooter(data);
      print(header + body + footer);
  }
```

### Replace Temp with Query
**When:** A temporary variable holds the result of an expression used once.
```
Before:  let basePrice = quantity * price; return basePrice > 1000;
After:   return quantity * price > 1000;
```

### Replace Parameter with Method Call
**When:** The caller can get the parameter value itself.
```
Before:  process(getDiscount(), getPrice());
After:   process();  // method calls getDiscount() and getPrice() internally
```

### Decompose Conditional
**When:** Complex if/else conditions.
```
Before:
  if (date.before(SUMMER_START) || date.after(SUMMER_END)) {
      charge = quantity * winterRate + winterFee;
  } else {
      charge = quantity * summerRate;
  }

After:
  if (isWinter(date)) {
      charge = winterCharge(quantity);
  } else {
      charge = summerCharge(quantity);
  }
```

### Replace Nested Conditional with Guard Clauses
**When:** Deep nesting, especially with special-case handling.
```
Before:
  function getPayment() {
      if (isEmployed) {
          if (hasSalary) {
              return salary;
          } else {
              return 0;
          }
      } else {
          return 0;
      }
  }

After:
  function getPayment() {
      if (!isEmployed) return 0;
      if (!hasSalary) return 0;
      return salary;
  }
```

## Class-Level Refactorings

### Extract Class
**When:** One class does two people's jobs (SRP violation).
```
Before:  Person { name, officePhone, officeAreaCode, officeNumber }
After:   Person { name, office: PhoneNumber }
         PhoneNumber { areaCode, number }
```

### Move Method / Move Field
**When:** A method/field is used more by another class (Feature Envy).
- Move it to the class that uses it most.

### Inline Class
**When:** A class has become too small/residual after refactoring.
- Merge into the class that uses it.

### Hide Delegate
**When:** Client reaches through intermediate object (`a.getB().getC()`).
```
Before:  manager.department.head
After:   manager.getDepartmentHead()  // delegate hidden
```

## Data-Level Refactorings

### Encapsulate Field
```
Before:  public string name;
After:   private string _name; public string getName(); public void setName(string);
```

### Replace Magic Number with Named Constant
```
Before:  if (status == 3)
After:   if (status == STATUS_CANCELLED)
```

### Replace Array/Object with Data Class
```
Before:  data[0], data[1], data[2]
After:   data.name, data.age, data.email
```

## Simplification Refactorings

### Replace Method with Method Object
**When:** A method is so complex it needs its own state.
- Create a class for the method, local variables become fields.

### Substitute Algorithm
**When:** You find a clearer/simpler algorithm.
```
Before:  Complex nested loops to find a person
After:   people.find(p => p.id === id)
```

### Collapse Hierarchy
**When:** Subclass and superclass are nearly identical.
- Merge them.

## Refactoring Safety Checklist

1. ✅ **Tests exist** and are passing (green)
2. ✅ **Tests cover the code** you're refactoring
3. ✅ **One refactoring at a time** — don't mix changes
4. ✅ **Run tests after each** refactoring step
5. ✅ **Commit frequently** — easy to rollback
6. ❌ Never refactor while **adding features** in the same commit
7. ❌ Never refactor without **version control**

## Refactoring Workflow

```
1. Identify smell (code-smells.md)
2. Write tests if missing (testing.md)
3. Run tests → GREEN
4. Apply ONE refactoring technique
5. Run tests → must still be GREEN
6. Commit with message: "refactor: <technique> in <module>"
7. Repeat from 1
```
