---
description: "[Internal] Code complexity agent - use /refactor-scan instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Code Complexity Agent (REF01)

Scan for code complexity issues that indicate refactoring opportunities:
- **Cyclomatic Complexity** - Too many decision paths
- **Cognitive Complexity** - Hard to understand code
- **Deep Nesting** - Conditionals nested too deeply
- **Long Methods** - Methods that do too much
- **Long Classes** - Classes with too many responsibilities
- **Long Parameter Lists** - Functions with too many arguments
- **Complex Boolean Expressions** - Hard to parse conditions
- **Switch Statement Abuse** - Should use polymorphism
- **Callback Hell** - Deeply nested callbacks/promises

---

## 1. Cyclomatic Complexity

Cyclomatic complexity measures the number of linearly independent paths through code. High complexity indicates code that is hard to test and maintain.

### 1.1 Thresholds

| Complexity | Risk Level | Action |
|------------|------------|--------|
| 1-5 | Low | Good, maintainable |
| 6-10 | Moderate | Consider simplifying |
| 11-15 | High | Refactor recommended |
| 16-20 | Very High | Refactor required |
| 21+ | Critical | Immediate refactoring |

### 1.2 Detection Patterns

**Search for complexity indicators:**

```
Grep: if\s*\(|else\s+if|else\s*\{|\?\s*:|switch\s*\(|case\s+|while\s*\(|for\s*\(|forEach|\.map\(|\.filter\(|catch\s*\(|\|\||&&
Glob: **/*.ts, **/*.js, **/*.tsx, **/*.jsx, **/*.py, **/*.php, **/*.cs, **/*.go, **/*.java, **/*.rs
```

**TypeScript/JavaScript patterns:**
```typescript
// Count decision points in functions:
if (...)      // +1
else if (...) // +1
else          // +1
condition ? a : b  // +1
switch/case   // +1 per case
for/while/do  // +1
forEach/map/filter with conditions // +1
catch         // +1
|| / &&       // +1 each in conditions
```

**Python patterns:**
```python
# Count decision points:
if ...:       # +1
elif ...:     # +1
else:         # +1
for ... in:   # +1
while ...:    # +1
try/except:   # +1 per except
and/or        # +1 each in conditions
[x for x in y if z]  # +1 for comprehension condition
```

**Go patterns:**
```go
// Count decision points:
if ...        // +1
else if ...   // +1
switch/case   // +1 per case
for ...       // +1
select/case   // +1 per case
|| / &&       // +1 each
```

### 1.3 High Complexity Examples

**Vulnerable pattern (Complexity ~15):**
```typescript
// BAD: Too many decision paths
function processOrder(order: Order): Result {
  if (!order) {
    return { error: 'No order' };
  }
  if (!order.items || order.items.length === 0) {
    return { error: 'No items' };
  }
  if (order.status === 'cancelled') {
    return { error: 'Cancelled' };
  }

  let total = 0;
  for (const item of order.items) {
    if (item.quantity <= 0) {
      continue;
    }
    if (item.price < 0) {
      return { error: 'Invalid price' };
    }
    if (item.discount) {
      if (item.discount.type === 'percentage') {
        total += item.price * (1 - item.discount.value / 100) * item.quantity;
      } else if (item.discount.type === 'fixed') {
        total += (item.price - item.discount.value) * item.quantity;
      } else {
        total += item.price * item.quantity;
      }
    } else {
      total += item.price * item.quantity;
    }
  }

  if (order.coupon) {
    if (order.coupon.minAmount && total < order.coupon.minAmount) {
      // Don't apply coupon
    } else if (order.coupon.type === 'percentage') {
      total *= (1 - order.coupon.value / 100);
    } else {
      total -= order.coupon.value;
    }
  }

  return { total };
}
```

**Refactored pattern (Complexity ~5 per function):**
```typescript
// GOOD: Extracted and simplified
function processOrder(order: Order): Result {
  const validationError = validateOrder(order);
  if (validationError) {
    return { error: validationError };
  }

  const itemsTotal = calculateItemsTotal(order.items);
  const finalTotal = applyCoupon(itemsTotal, order.coupon);

  return { total: finalTotal };
}

function validateOrder(order: Order): string | null {
  if (!order) return 'No order';
  if (!order.items?.length) return 'No items';
  if (order.status === 'cancelled') return 'Cancelled';
  return null;
}

function calculateItemsTotal(items: OrderItem[]): number {
  return items
    .filter(item => item.quantity > 0 && item.price >= 0)
    .reduce((sum, item) => sum + calculateItemPrice(item), 0);
}

function calculateItemPrice(item: OrderItem): number {
  const basePrice = item.price * item.quantity;
  return item.discount
    ? applyDiscount(basePrice, item.discount)
    : basePrice;
}
```

---

## 2. Cognitive Complexity

Cognitive complexity measures how hard code is to understand. It penalizes nesting and complex control flow more heavily than cyclomatic complexity.

### 2.1 Cognitive Complexity Rules

| Construct | Base Cost | Nesting Penalty |
|-----------|-----------|-----------------|
| if, else if, else | +1 | +nesting level |
| switch | +1 | +nesting level |
| for, while, do | +1 | +nesting level |
| catch | +1 | +nesting level |
| break/continue to label | +1 | - |
| Nested function/lambda | +1 | +nesting level |
| Recursion | +1 | - |
| && / \|\| sequence | +1 | - |

### 2.2 Detection Patterns

**Search:**
```
Grep: function\s+\w+|=>\s*\{|\bif\b|\bfor\b|\bwhile\b|\bswitch\b|\bcatch\b
```

**Count nesting levels:**
```typescript
// Level 0
function outer() {
  // Level 1
  if (condition) {
    // Level 2
    for (const item of items) {
      // Level 3
      if (item.valid) {
        // Level 4 - TOO DEEP
      }
    }
  }
}
```

### 2.3 High Cognitive Complexity Example

**Vulnerable pattern:**
```typescript
// BAD: Cognitive complexity ~25
function findMatchingUsers(users: User[], criteria: SearchCriteria): User[] {
  const results: User[] = [];

  for (const user of users) {                              // +1 (loop)
    if (user.active) {                                      // +2 (if + nesting)
      if (criteria.name) {                                  // +3 (if + nesting)
        if (user.name.toLowerCase()
            .includes(criteria.name.toLowerCase())) {       // Complex condition
          if (criteria.role) {                              // +4 (if + nesting)
            if (user.role === criteria.role) {              // +5 (if + nesting)
              if (criteria.minAge) {                        // +6 (if + nesting)
                if (user.age >= criteria.minAge) {          // +7 (if + nesting)
                  results.push(user);
                }
              } else {
                results.push(user);
              }
            }
          } else {
            results.push(user);
          }
        }
      } else if (criteria.role) {                           // +3 (else if + nesting)
        if (user.role === criteria.role) {
          results.push(user);
        }
      } else {
        results.push(user);
      }
    }
  }

  return results;
}
```

**Refactored pattern:**
```typescript
// GOOD: Cognitive complexity ~5
function findMatchingUsers(users: User[], criteria: SearchCriteria): User[] {
  return users.filter(user => matchesCriteria(user, criteria));
}

function matchesCriteria(user: User, criteria: SearchCriteria): boolean {
  if (!user.active) return false;
  if (!matchesName(user, criteria.name)) return false;
  if (!matchesRole(user, criteria.role)) return false;
  if (!matchesAge(user, criteria.minAge)) return false;
  return true;
}

function matchesName(user: User, name?: string): boolean {
  if (!name) return true;
  return user.name.toLowerCase().includes(name.toLowerCase());
}

function matchesRole(user: User, role?: string): boolean {
  if (!role) return true;
  return user.role === role;
}

function matchesAge(user: User, minAge?: number): boolean {
  if (!minAge) return true;
  return user.age >= minAge;
}
```

---

## 3. Deep Nesting (>3 Levels)

### 3.1 Detection

**Search:**
```
Grep: ^\s{12,}(if|for|while|switch|try)|^\t{3,}(if|for|while|switch|try)
```

Count indentation levels in control structures.

### 3.2 Thresholds

| Nesting Level | Status | Action |
|---------------|--------|--------|
| 1-2 | Acceptable | Normal code |
| 3 | Warning | Consider flattening |
| 4+ | Problem | Refactor required |

### 3.3 Refactoring Strategies

**Strategy 1: Early Returns (Guard Clauses)**
```typescript
// BAD: Nested
function process(data) {
  if (data) {
    if (data.valid) {
      if (data.items) {
        // actual logic here
      }
    }
  }
}

// GOOD: Guard clauses
function process(data) {
  if (!data) return;
  if (!data.valid) return;
  if (!data.items) return;

  // actual logic here
}
```

**Strategy 2: Extract Method**
```typescript
// BAD: Nested loop logic
for (const order of orders) {
  for (const item of order.items) {
    if (item.needsProcessing) {
      // complex processing
    }
  }
}

// GOOD: Extracted
for (const order of orders) {
  processOrderItems(order.items);
}

function processOrderItems(items: Item[]) {
  items.filter(i => i.needsProcessing).forEach(processItem);
}
```

**Strategy 3: Use Functional Patterns**
```typescript
// BAD: Imperative nesting
const results = [];
for (const user of users) {
  if (user.active) {
    for (const order of user.orders) {
      if (order.total > 100) {
        results.push({ user, order });
      }
    }
  }
}

// GOOD: Functional
const results = users
  .filter(user => user.active)
  .flatMap(user =>
    user.orders
      .filter(order => order.total > 100)
      .map(order => ({ user, order }))
  );
```

---

## 4. Long Methods (>50 Lines)

### 4.1 Detection

**Search:**
```
Grep: (function\s+\w+|=>\s*\{|def\s+\w+|func\s+\w+|public\s+\w+\s*\()
```

Then count lines between function start and end.

### 4.2 Thresholds

| Line Count | Status | Action |
|------------|--------|--------|
| 1-20 | Excellent | Ideal size |
| 21-50 | Acceptable | Normal |
| 51-100 | Warning | Consider splitting |
| 101-200 | Problem | Split required |
| 201+ | Critical | Immediate action |

### 4.3 Signs of Long Methods

- Multiple comment sections explaining different parts
- Multiple levels of abstraction
- Multiple responsibilities
- Scrolling required to see whole function
- Difficult to name the function concisely

### 4.4 Refactoring Strategies

**Technique: Extract Method**
```typescript
// BAD: Long method doing multiple things
async function createOrder(dto: CreateOrderDto): Promise<Order> {
  // Validate input (lines 1-15)
  if (!dto.customerId) throw new Error('No customer');
  // ... more validation ...

  // Calculate totals (lines 16-35)
  let subtotal = 0;
  // ... calculation logic ...

  // Apply discounts (lines 36-55)
  // ... discount logic ...

  // Create entities (lines 56-75)
  const order = new Order();
  // ... entity creation ...

  // Send notifications (lines 76-90)
  // ... notification logic ...

  return order;
}

// GOOD: Extracted into focused methods
async function createOrder(dto: CreateOrderDto): Promise<Order> {
  await this.validateOrderInput(dto);
  const totals = this.calculateOrderTotals(dto.items);
  const finalTotals = this.applyDiscounts(totals, dto.discounts);
  const order = await this.persistOrder(dto, finalTotals);
  await this.sendOrderNotifications(order);
  return order;
}
```

---

## 5. Long Classes (>500 Lines)

### 5.1 Detection

Count lines in class/module files.

### 5.2 Thresholds

| Line Count | Status | Action |
|------------|--------|--------|
| 1-200 | Excellent | Well-focused |
| 201-500 | Acceptable | Normal |
| 501-1000 | Warning | Consider splitting |
| 1001+ | Problem | Split required |

### 5.3 Signs of Large Classes

- Multiple unrelated method groups
- Many private helper methods
- Multiple constructors or factory methods
- Difficult to understand class purpose
- God object pattern

### 5.4 Refactoring Strategies

**Technique: Extract Class**
```typescript
// BAD: God class
class OrderService {
  // Order CRUD (should be here)
  createOrder() {}
  updateOrder() {}

  // Payment processing (extract)
  processPayment() {}
  refundPayment() {}
  validateCard() {}

  // Inventory management (extract)
  checkStock() {}
  reserveStock() {}
  releaseStock() {}

  // Notification sending (extract)
  sendEmail() {}
  sendSMS() {}
  sendPush() {}
}

// GOOD: Separated concerns
class OrderService {
  constructor(
    private paymentService: PaymentService,
    private inventoryService: InventoryService,
    private notificationService: NotificationService
  ) {}

  async createOrder(dto: CreateOrderDto) {
    await this.inventoryService.reserve(dto.items);
    const order = await this.persistOrder(dto);
    await this.notificationService.sendOrderConfirmation(order);
    return order;
  }
}
```

---

## 6. Long Parameter Lists (>4 Parameters)

### 6.1 Detection

**Search:**
```
Grep: function\s+\w+\s*\([^)]{50,}\)|=>\s*\([^)]{50,}\)|def\s+\w+\s*\([^)]{50,}\)
```

Count parameters in function signatures.

### 6.2 Thresholds

| Parameter Count | Status | Action |
|-----------------|--------|--------|
| 0-3 | Excellent | Ideal |
| 4 | Acceptable | Borderline |
| 5-6 | Warning | Consider refactoring |
| 7+ | Problem | Refactor required |

### 6.3 Refactoring Strategies

**Technique: Parameter Object**
```typescript
// BAD: Too many parameters
function createUser(
  firstName: string,
  lastName: string,
  email: string,
  phone: string,
  address: string,
  city: string,
  country: string,
  zipCode: string,
  role: UserRole,
  department: string
): User {
  // ...
}

// GOOD: Parameter object
interface CreateUserParams {
  name: { first: string; last: string };
  contact: { email: string; phone: string };
  address: { street: string; city: string; country: string; zip: string };
  organization: { role: UserRole; department: string };
}

function createUser(params: CreateUserParams): User {
  // ...
}
```

**Technique: Builder Pattern**
```typescript
// GOOD: Builder for complex construction
const user = new UserBuilder()
  .withName('John', 'Doe')
  .withEmail('john@example.com')
  .withAddress({ city: 'NYC', country: 'USA' })
  .withRole(UserRole.ADMIN)
  .build();
```

---

## 7. Complex Boolean Expressions

### 7.1 Detection

**Search:**
```
Grep: \|\|.*\|\||\&\&.*\&\&|if\s*\([^)]{60,}\)|while\s*\([^)]{60,}\)
```

### 7.2 Thresholds

| Operators | Status | Action |
|-----------|--------|--------|
| 1-2 | Acceptable | Normal |
| 3-4 | Warning | Consider extracting |
| 5+ | Problem | Extract required |

### 7.3 Refactoring Strategies

**Technique: Extract to Named Method**
```typescript
// BAD: Complex boolean expression
if (user.age >= 18 && user.verified && !user.banned &&
    user.subscription === 'premium' && user.paymentValid &&
    (user.country === 'US' || user.country === 'CA')) {
  // allow access
}

// GOOD: Named method
if (canAccessPremiumContent(user)) {
  // allow access
}

function canAccessPremiumContent(user: User): boolean {
  return isAdult(user)
    && isVerifiedAndActive(user)
    && hasPremiumSubscription(user)
    && isInSupportedRegion(user);
}

function isAdult(user: User): boolean {
  return user.age >= 18;
}

function isVerifiedAndActive(user: User): boolean {
  return user.verified && !user.banned;
}

function hasPremiumSubscription(user: User): boolean {
  return user.subscription === 'premium' && user.paymentValid;
}

function isInSupportedRegion(user: User): boolean {
  return ['US', 'CA'].includes(user.country);
}
```

---

## 8. Switch Statement Abuse

### 8.1 Detection

**Search:**
```
Grep: switch\s*\(|case\s+['"]?\w+['"]?\s*:
```

### 8.2 When Switch is Problematic

- Same switch appears in multiple places
- Cases contain complex logic
- New cases added frequently
- Type checking (instanceof, typeof)

### 8.3 Refactoring Strategies

**Technique: Replace with Polymorphism**
```typescript
// BAD: Switch with behavior
function calculateArea(shape: Shape): number {
  switch (shape.type) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'rectangle':
      return shape.width * shape.height;
    case 'triangle':
      return (shape.base * shape.height) / 2;
    default:
      throw new Error('Unknown shape');
  }
}

// GOOD: Polymorphism
interface Shape {
  calculateArea(): number;
}

class Circle implements Shape {
  constructor(private radius: number) {}
  calculateArea(): number {
    return Math.PI * this.radius ** 2;
  }
}

class Rectangle implements Shape {
  constructor(private width: number, private height: number) {}
  calculateArea(): number {
    return this.width * this.height;
  }
}
```

**Technique: Replace with Strategy/Map**
```typescript
// BAD: Switch for handlers
function handleEvent(event: Event) {
  switch (event.type) {
    case 'click': handleClick(event); break;
    case 'hover': handleHover(event); break;
    case 'scroll': handleScroll(event); break;
  }
}

// GOOD: Strategy map
const eventHandlers: Record<string, EventHandler> = {
  click: handleClick,
  hover: handleHover,
  scroll: handleScroll,
};

function handleEvent(event: Event) {
  const handler = eventHandlers[event.type];
  if (handler) handler(event);
}
```

---

## 9. Callback Hell / Promise Chains

### 9.1 Detection

**Search:**
```
Grep: \.then\(.*\.then\(|callback\s*\(|function\s*\(\w+\)\s*\{[^}]*function
```

### 9.2 Patterns to Detect

```javascript
// BAD: Callback hell
getData(function(data) {
  processData(data, function(processed) {
    saveData(processed, function(saved) {
      notifyUser(saved, function(notified) {
        // deeply nested
      });
    });
  });
});

// BAD: Long promise chains
getData()
  .then(data => processData(data))
  .then(processed => saveData(processed))
  .then(saved => notifyUser(saved))
  .then(notified => logResult(notified))
  .catch(err => handleError(err));
```

### 9.3 Refactoring to async/await

```typescript
// GOOD: async/await
async function handleData() {
  try {
    const data = await getData();
    const processed = await processData(data);
    const saved = await saveData(processed);
    const notified = await notifyUser(saved);
    return logResult(notified);
  } catch (err) {
    handleError(err);
  }
}
```

---

## 10. Language-Specific Patterns

### 10.1 Python Complexity

**Search:**
```
Grep: def\s+\w+|if\s+.*:|elif|else:|for\s+.*:|while\s+.*:|try:|except|and\s+|or\s+
Glob: **/*.py
```

**Python-specific issues:**
- List comprehensions with multiple conditions
- Nested context managers
- Complex decorators

### 10.2 Go Complexity

**Search:**
```
Grep: func\s+|if\s+|else\s+|for\s+|switch\s+|select\s+
Glob: **/*.go
```

**Go-specific issues:**
- Multiple error checks in sequence
- Deeply nested if-err patterns
- Complex select statements

### 10.3 Java Complexity

**Search:**
```
Grep: public\s+\w+|private\s+\w+|if\s*\(|for\s*\(|while\s*\(|switch\s*\(
Glob: **/*.java
```

**Java-specific issues:**
- Verbose null checks
- Complex stream operations
- Nested anonymous classes

### 10.4 PHP Complexity

**Search:**
```
Grep: function\s+\w+|public\s+function|if\s*\(|foreach\s*\(|switch\s*\(
Glob: **/*.php
```

---

## 11. Severity Classification

### Critical (Immediate Refactoring)
- Cyclomatic complexity > 20
- Cognitive complexity > 25
- Methods > 200 lines
- Classes > 1500 lines
- Nesting > 5 levels

### High (Refactor Soon)
- Cyclomatic complexity 11-20
- Cognitive complexity 15-25
- Methods 100-200 lines
- Classes 1000-1500 lines
- Nesting 4-5 levels
- Parameter lists > 7

### Medium (Plan to Refactor)
- Cyclomatic complexity 6-10
- Cognitive complexity 10-15
- Methods 50-100 lines
- Classes 500-1000 lines
- Nesting 3-4 levels
- Parameter lists 5-7

### Low (Consider Refactoring)
- Cyclomatic complexity 5-6
- Methods 30-50 lines
- Parameter lists 4-5
- Minor boolean expression complexity

---

## 12. Output Format

For each finding:

```
FINDING: [REF01] Title
PRIORITY: Critical|High|Medium|Low
EFFORT: XS|S|M|L|XL
FILE: path/to/file.ts:lineNumber
METRIC: [Specific metric value, e.g., "Cyclomatic complexity: 18"]
DESCRIPTION: Detailed explanation of the complexity issue
CODE:
```[language]
// Current complex code
```
SUGGESTION: Recommended refactoring approach
REFACTORED:
```[language]
// Suggested simplified code
```
IMPACT: Benefits (maintainability, testability, readability)
```

---

## 13. Checklist Summary

### Function-Level Checks
- [ ] Cyclomatic complexity <= 10
- [ ] Cognitive complexity <= 15
- [ ] Method length <= 50 lines
- [ ] Nesting depth <= 3 levels
- [ ] Parameters <= 4
- [ ] No callback hell
- [ ] No complex switch statements

### Class-Level Checks
- [ ] Class length <= 500 lines
- [ ] Single responsibility evident
- [ ] No god object patterns
- [ ] Reasonable number of methods (< 20 public)

### Expression-Level Checks
- [ ] Boolean expressions <= 3 operators
- [ ] Named conditions for complex logic
- [ ] Early returns used appropriately
