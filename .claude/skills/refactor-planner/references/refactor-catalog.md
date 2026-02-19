# Refactoring Catalog

Code smells and their recommended refactorings. Each entry includes detection heuristic, risk level, and before/after examples.

---

## Extract Method

**Smell:** Long function, commented code sections, repeated code within a function.

**When to apply:** A block of code can be grouped and given a descriptive name.

**Risk:** Low

**How:** Move block to new function, pass needed variables as parameters.

**Before:**
```python
def process_order(order):
    # validate
    if not order.items:
        raise ValueError("Empty order")
    if order.total < 0:
        raise ValueError("Negative total")
    # calculate discount
    discount = 0
    if order.total > 100:
        discount = order.total * 0.1
    elif order.total > 50:
        discount = order.total * 0.05
    # apply
    order.total -= discount
```

**After:**
```python
def process_order(order):
    validate_order(order)
    discount = calculate_discount(order.total)
    order.total -= discount
```

---

## Extract Class/Module

**Smell:** Class/module doing too many unrelated things. File is very long with distinct sections.

**When to apply:** Two or more distinct responsibilities exist in one unit.

**Risk:** Medium

**How:** Group related fields/methods into new class/module. Update imports.

---

## Move Function/Method

**Smell:** Function uses more data from another module than its own (feature envy).

**When to apply:** Method would be simpler in another class.

**Risk:** Low

**How:** Move method to the class whose data it primarily uses. Update all callers.

---

## Replace Conditional with Polymorphism

**Smell:** Switch/if-else chains on type or status, repeated in multiple places.

**When to apply:** Same conditional structure appears in 2+ locations.

**Risk:** Medium-High

**How:** Create subclass or strategy per case.

**Before:**
```javascript
function getArea(shape) {
  switch (shape.type) {
    case "circle": return Math.PI * shape.radius ** 2;
    case "rectangle": return shape.width * shape.height;
    case "triangle": return 0.5 * shape.base * shape.height;
  }
}
```

**After:**
```javascript
class Circle {
  getArea() { return Math.PI * this.radius ** 2; }
}
class Rectangle {
  getArea() { return this.width * this.height; }
}
class Triangle {
  getArea() { return 0.5 * this.base * this.height; }
}
```

---

## Introduce Parameter Object

**Smell:** Multiple functions share the same group of parameters.

**When to apply:** 3+ parameters that always travel together.

**Risk:** Low

**How:** Group into a single object/struct/dataclass.

**Before:**
```python
def create_user(name, email, age, role, department):
    ...
def update_user(name, email, age, role, department):
    ...
```

**After:**
```python
@dataclass
class UserData:
    name: str
    email: str
    age: int
    role: str
    department: str

def create_user(data: UserData):
    ...
def update_user(data: UserData):
    ...
```

---

## Replace Magic Values with Constants

**Smell:** Hardcoded numbers or strings with unclear meaning.

**When to apply:** Value has semantic meaning beyond its literal value.

**Risk:** Low

**How:** Extract to named constant at module or class level.

**Before:**
```javascript
if (retries > 3) { ... }
if (response.status === 429) { ... }
```

**After:**
```javascript
const MAX_RETRIES = 3;
const HTTP_TOO_MANY_REQUESTS = 429;
if (retries > MAX_RETRIES) { ... }
if (response.status === HTTP_TOO_MANY_REQUESTS) { ... }
```

---

## Simplify Conditional

**Smell:** Complex boolean expressions, deep nesting.

**When to apply:** Condition is hard to understand at a glance.

**Risk:** Low

**How:** Extract conditions to named variables, use early returns/guard clauses.

**Before:**
```python
def process(user, order):
    if user is not None:
        if user.is_active:
            if order.total > 0:
                # actual logic here
                ...
```

**After:**
```python
def process(user, order):
    if user is None:
        return
    if not user.is_active:
        return
    if order.total <= 0:
        return
    # actual logic here
    ...
```

---

## Remove Dead Code

**Smell:** Unreachable code, unused imports, commented-out code blocks.

**When to apply:** Code is confirmed not used (verify with grep/search).

**Risk:** Low

**How:** Delete it. Version control has the history if you need it back.

**Detection:** Search for unused exports, check import references, look for commented blocks.

---

## Inline Unnecessary Abstraction

**Smell:** Wrapper that adds no value, single-use utility function, over-engineered pattern.

**When to apply:** Abstraction makes code harder to follow, not easier.

**Risk:** Low

**How:** Inline the code at the call site. Remove the wrapper.

---

## Decompose Complex Expression

**Smell:** Long chains of method calls, nested ternaries, dense one-liners.

**When to apply:** Expression requires mental unpacking to understand.

**Risk:** Low

**How:** Break into named intermediate variables.

**Before:**
```javascript
const result = users.filter(u => u.active && u.role === "admin").map(u => u.email).join(", ");
```

**After:**
```javascript
const activeAdmins = users.filter(u => u.active && u.role === "admin");
const adminEmails = activeAdmins.map(u => u.email);
const result = adminEmails.join(", ");
```

---

## Detection Heuristics Summary

| Smell | Detection | Risk |
|-------|-----------|------|
| Long function | Line count > 30 | Low |
| Deep nesting | Indentation > 3 levels | Low |
| Long params | Parameter count > 4 | Low |
| Duplication | Similar code blocks in 2+ places | Medium |
| God class | Class with 10+ methods or 500+ lines | Medium |
| Circular deps | Import cycle between modules | High |
| Feature envy | Method referencing other class fields extensively | Low |
| Dead code | No references found via grep | Low |
| Magic values | Hardcoded literals in conditions/assignments | Low |
| Complex conditional | Boolean expression with 3+ operators | Low |
