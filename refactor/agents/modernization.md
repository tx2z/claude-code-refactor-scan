---
description: "[Internal] Modernization agent - use /refactor-scan instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Modernization Agent (REF05)

Scan for outdated patterns and suggest modern alternatives:

**JavaScript/TypeScript:**
- Callbacks to async/await
- var to const/let
- Legacy patterns to ES6+
- CommonJS to ESM

**React:**
- Class components to Functional
- Legacy lifecycle to hooks
- Legacy state management

**General:**
- Deprecated APIs
- Old dependencies
- Missing TypeScript opportunities
- Legacy patterns per language

---

## 1. Callbacks to async/await

### 1.1 Detection Patterns

**Search for callback patterns:**
```
Grep: function\s*\(\s*\w*err|callback\s*\(|\.then\s*\(.*\.then|new\s+Promise\s*\(\s*\(\s*resolve|promisify
Glob: **/*.ts, **/*.js, **/*.tsx, **/*.jsx
```

**Look for:**
- Error-first callbacks (err, result)
- Nested .then() chains
- Manual promisification
- Callback hell patterns

### 1.2 Examples

**Pattern: Callback-based APIs**
```javascript
// LEGACY: Callback style
const fs = require('fs');

function readUserData(userId, callback) {
  fs.readFile(`users/${userId}.json`, (err, data) => {
    if (err) {
      callback(err, null);
      return;
    }
    try {
      const user = JSON.parse(data);
      fs.readFile(`profiles/${user.profileId}.json`, (err, profileData) => {
        if (err) {
          callback(err, null);
          return;
        }
        const profile = JSON.parse(profileData);
        callback(null, { user, profile });
      });
    } catch (parseError) {
      callback(parseError, null);
    }
  });
}

// Usage
readUserData('123', (err, result) => {
  if (err) {
    console.error(err);
    return;
  }
  console.log(result);
});
```

**MODERN: async/await**
```typescript
// MODERN: async/await
import { readFile } from 'fs/promises';

async function readUserData(userId: string): Promise<UserWithProfile> {
  const userData = await readFile(`users/${userId}.json`, 'utf-8');
  const user = JSON.parse(userData);

  const profileData = await readFile(`profiles/${user.profileId}.json`, 'utf-8');
  const profile = JSON.parse(profileData);

  return { user, profile };
}

// Usage
try {
  const result = await readUserData('123');
  console.log(result);
} catch (error) {
  console.error(error);
}
```

**Pattern: Promise chains**
```javascript
// LEGACY: Promise chains
function processOrder(orderId) {
  return getOrder(orderId)
    .then(order => {
      return validateOrder(order)
        .then(validatedOrder => {
          return calculateTax(validatedOrder)
            .then(tax => {
              return processPayment(validatedOrder, tax)
                .then(payment => {
                  return createShipment(validatedOrder, payment)
                    .then(shipment => {
                      return { order: validatedOrder, payment, shipment };
                    });
                });
            });
        });
    })
    .catch(error => {
      console.error('Order processing failed:', error);
      throw error;
    });
}
```

**MODERN: async/await**
```typescript
// MODERN: Clean async/await
async function processOrder(orderId: string): Promise<OrderResult> {
  try {
    const order = await getOrder(orderId);
    const validatedOrder = await validateOrder(order);
    const tax = await calculateTax(validatedOrder);
    const payment = await processPayment(validatedOrder, tax);
    const shipment = await createShipment(validatedOrder, payment);

    return { order: validatedOrder, payment, shipment };
  } catch (error) {
    console.error('Order processing failed:', error);
    throw error;
  }
}
```

### 1.3 Parallel Operations

```javascript
// LEGACY: Sequential when could be parallel
getUserProfile(userId)
  .then(profile => {
    return getUserOrders(userId).then(orders => ({ profile, orders }));
  })
  .then(({ profile, orders }) => {
    return getUserPreferences(userId).then(prefs => ({ profile, orders, prefs }));
  });
```

```typescript
// MODERN: Parallel with Promise.all
async function getUserData(userId: string) {
  const [profile, orders, preferences] = await Promise.all([
    getUserProfile(userId),
    getUserOrders(userId),
    getUserPreferences(userId),
  ]);

  return { profile, orders, preferences };
}
```

---

## 2. var to const/let

### 2.1 Detection Patterns

**Search:**
```
Grep: \bvar\s+\w+|var\s+\{|var\s+\[
Glob: **/*.js, **/*.ts, **/*.jsx, **/*.tsx
```

### 2.2 Migration Rules

| Legacy | Modern | When to Use |
|--------|--------|-------------|
| `var` | `const` | Value never reassigned |
| `var` | `let` | Value is reassigned |

### 2.3 Examples

```javascript
// LEGACY: var usage
var config = loadConfig();
var users = [];
var i;
for (i = 0; i < 10; i++) {
  var user = getUser(i);
  users.push(user);
}
var result = processUsers(users);
```

```typescript
// MODERN: const/let
const config = loadConfig();
const users: User[] = [];
for (let i = 0; i < 10; i++) {
  const user = getUser(i);
  users.push(user);
}
const result = processUsers(users);
```

### 2.4 Hoisting Issues

```javascript
// LEGACY: var hoisting causes bugs
function example() {
  console.log(x); // undefined (not error!)
  var x = 5;

  for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100); // Prints 3, 3, 3
  }
}
```

```typescript
// MODERN: let has block scope
function example() {
  // console.log(x); // ReferenceError (caught at compile time with TS)
  const x = 5;

  for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100); // Prints 0, 1, 2
  }
}
```

---

## 3. Legacy ES5 to ES6+ Patterns

### 3.1 Function Expressions to Arrow Functions

**Search:**
```
Grep: function\s*\(|\.bind\(this\)|var\s+self\s*=\s*this|var\s+that\s*=\s*this
```

```javascript
// LEGACY: Function expressions
var numbers = [1, 2, 3];
var doubled = numbers.map(function(n) {
  return n * 2;
});

var self = this;
button.addEventListener('click', function() {
  self.handleClick();
});

// Or with bind
button.addEventListener('click', function() {
  this.handleClick();
}.bind(this));
```

```typescript
// MODERN: Arrow functions
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);

button.addEventListener('click', () => {
  this.handleClick();
});
```

### 3.2 Template Literals

**Search:**
```
Grep: '\s*\+\s*\w+\s*\+\s*'|"\s*\+\s*\w+\s*\+\s*"|\.concat\(
```

```javascript
// LEGACY: String concatenation
var greeting = 'Hello, ' + user.name + '! You have ' + count + ' messages.';
var multiline = 'Line 1\n' +
                'Line 2\n' +
                'Line 3';
var path = baseUrl.concat('/users/').concat(userId);
```

```typescript
// MODERN: Template literals
const greeting = `Hello, ${user.name}! You have ${count} messages.`;
const multiline = `Line 1
Line 2
Line 3`;
const path = `${baseUrl}/users/${userId}`;
```

### 3.3 Destructuring

**Search:**
```
Grep: \w+\.\w+\s*,\s*\w+\.\w+|var\s+\w+\s*=\s*\w+\.\w+;\s*var\s+\w+\s*=\s*\w+\.\w+
```

```javascript
// LEGACY: Manual extraction
var name = user.name;
var email = user.email;
var age = user.age;

function getFullName(user) {
  return user.firstName + ' ' + user.lastName;
}

var first = array[0];
var rest = array.slice(1);
```

```typescript
// MODERN: Destructuring
const { name, email, age } = user;

function getFullName({ firstName, lastName }: User) {
  return `${firstName} ${lastName}`;
}

const [first, ...rest] = array;
```

### 3.4 Spread Operator

**Search:**
```
Grep: Object\.assign\(|\.concat\(|\.apply\(null|Array\.prototype\.slice\.call
```

```javascript
// LEGACY: Object.assign and concat
var merged = Object.assign({}, defaults, options);
var combined = array1.concat(array2);
var copy = Object.assign({}, original);
var args = Array.prototype.slice.call(arguments);
Math.max.apply(null, numbers);
```

```typescript
// MODERN: Spread operator
const merged = { ...defaults, ...options };
const combined = [...array1, ...array2];
const copy = { ...original };
const args = [...arguments];
Math.max(...numbers);
```

### 3.5 Default Parameters

**Search:**
```
Grep: \|\|\s*['"\d\[\{]|=\s*\w+\s*\|\||typeof\s+\w+\s*===\s*['"]undefined['"]
```

```javascript
// LEGACY: Default via ||
function greet(name, greeting) {
  name = name || 'Guest';
  greeting = greeting || 'Hello';
  return greeting + ', ' + name;
}

function createUser(options) {
  options = options || {};
  var name = options.name || 'Anonymous';
  var role = options.role || 'user';
}
```

```typescript
// MODERN: Default parameters
function greet(name = 'Guest', greeting = 'Hello') {
  return `${greeting}, ${name}`;
}

function createUser({ name = 'Anonymous', role = 'user' } = {}) {
  // ...
}
```

### 3.6 Classes

**Search:**
```
Grep: \.prototype\.|function\s+\w+\s*\(\s*\)\s*\{[^}]*this\.|new\s+function
```

```javascript
// LEGACY: Constructor functions
function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function() {
  console.log(this.name + ' makes a sound.');
};

function Dog(name, breed) {
  Animal.call(this, name);
  this.breed = breed;
}

Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.speak = function() {
  console.log(this.name + ' barks.');
};
```

```typescript
// MODERN: ES6 classes
class Animal {
  constructor(public name: string) {}

  speak(): void {
    console.log(`${this.name} makes a sound.`);
  }
}

class Dog extends Animal {
  constructor(name: string, public breed: string) {
    super(name);
  }

  speak(): void {
    console.log(`${this.name} barks.`);
  }
}
```

### 3.7 Object Shorthand

**Search:**
```
Grep: \{\s*\w+:\s*\w+\s*,\s*\w+:\s*\w+\s*\}|\w+:\s*function\s*\(
```

```javascript
// LEGACY: Verbose object literals
var name = 'John';
var age = 30;
var user = {
  name: name,
  age: age,
  greet: function() {
    console.log('Hello');
  }
};
```

```typescript
// MODERN: Object shorthand
const name = 'John';
const age = 30;
const user = {
  name,
  age,
  greet() {
    console.log('Hello');
  }
};
```

---

## 4. React Modernization

### 4.1 Class Components to Functional

**Search:**
```
Grep: extends\s+(React\.)?Component|extends\s+(React\.)?PureComponent|class\s+\w+\s+extends
Glob: **/*.tsx, **/*.jsx
```

```tsx
// LEGACY: Class component
class UserProfile extends React.Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = {
      user: null,
      loading: true,
      error: null,
    };
  }

  componentDidMount() {
    this.fetchUser();
  }

  componentDidUpdate(prevProps: Props) {
    if (prevProps.userId !== this.props.userId) {
      this.fetchUser();
    }
  }

  componentWillUnmount() {
    this.subscription?.unsubscribe();
  }

  fetchUser = async () => {
    try {
      this.setState({ loading: true });
      const user = await getUser(this.props.userId);
      this.setState({ user, loading: false });
    } catch (error) {
      this.setState({ error, loading: false });
    }
  };

  render() {
    const { user, loading, error } = this.state;

    if (loading) return <Spinner />;
    if (error) return <Error message={error.message} />;
    if (!user) return null;

    return (
      <div>
        <h1>{user.name}</h1>
        <p>{user.email}</p>
      </div>
    );
  }
}
```

```tsx
// MODERN: Functional component with hooks
function UserProfile({ userId }: Props) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let cancelled = false;

    async function fetchUser() {
      try {
        setLoading(true);
        const data = await getUser(userId);
        if (!cancelled) {
          setUser(data);
          setLoading(false);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err as Error);
          setLoading(false);
        }
      }
    }

    fetchUser();

    return () => {
      cancelled = true;
    };
  }, [userId]);

  if (loading) return <Spinner />;
  if (error) return <Error message={error.message} />;
  if (!user) return null;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}

// OR: Extract to custom hook
function useUser(userId: string) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    // ... fetch logic
  }, [userId]);

  return { user, loading, error };
}

function UserProfile({ userId }: Props) {
  const { user, loading, error } = useUser(userId);

  if (loading) return <Spinner />;
  if (error) return <Error message={error.message} />;
  if (!user) return null;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

### 4.2 Legacy Lifecycle Methods

**Search:**
```
Grep: componentWillMount|componentWillReceiveProps|componentWillUpdate|UNSAFE_
```

| Legacy | Modern Replacement |
|--------|-------------------|
| `componentWillMount` | `useEffect` with empty deps |
| `componentWillReceiveProps` | `useEffect` with prop deps |
| `componentWillUpdate` | `useEffect` or `useLayoutEffect` |
| `getDerivedStateFromProps` | `useState` + `useEffect` |

### 4.3 Legacy Context API

**Search:**
```
Grep: childContextTypes|getChildContext|contextTypes|this\.context
```

```tsx
// LEGACY: Old context API
class ThemeProvider extends React.Component {
  static childContextTypes = {
    theme: PropTypes.object,
  };

  getChildContext() {
    return { theme: this.state.theme };
  }
}

class Button extends React.Component {
  static contextTypes = {
    theme: PropTypes.object,
  };

  render() {
    return <button style={{ color: this.context.theme.primary }}>Click</button>;
  }
}
```

```tsx
// MODERN: New context API with hooks
const ThemeContext = React.createContext<Theme>(defaultTheme);

function ThemeProvider({ children }: Props) {
  const [theme, setTheme] = useState(defaultTheme);

  return (
    <ThemeContext.Provider value={theme}>
      {children}
    </ThemeContext.Provider>
  );
}

function Button() {
  const theme = useContext(ThemeContext);

  return <button style={{ color: theme.primary }}>Click</button>;
}
```

### 4.4 Legacy State Management

**Search:**
```
Grep: connect\(|mapStateToProps|mapDispatchToProps|@connect
```

```tsx
// LEGACY: Redux connect
const mapStateToProps = (state: RootState) => ({
  user: state.user.current,
  loading: state.user.loading,
});

const mapDispatchToProps = {
  fetchUser,
  updateUser,
};

class UserProfile extends React.Component<Props> {
  componentDidMount() {
    this.props.fetchUser(this.props.userId);
  }

  render() {
    // ...
  }
}

export default connect(mapStateToProps, mapDispatchToProps)(UserProfile);
```

```tsx
// MODERN: Redux hooks or other state management
import { useSelector, useDispatch } from 'react-redux';

function UserProfile({ userId }: Props) {
  const dispatch = useDispatch();
  const user = useSelector((state: RootState) => state.user.current);
  const loading = useSelector((state: RootState) => state.user.loading);

  useEffect(() => {
    dispatch(fetchUser(userId));
  }, [dispatch, userId]);

  // ...
}

// OR: Use React Query / SWR / Zustand
import { useQuery } from '@tanstack/react-query';

function UserProfile({ userId }: Props) {
  const { data: user, isLoading, error } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });

  // ...
}
```

---

## 5. CommonJS to ESM

### 5.1 Detection Patterns

**Search:**
```
Grep: require\(|module\.exports|exports\.|__dirname|__filename
Glob: **/*.js, **/*.ts
```

### 5.2 Examples

```javascript
// LEGACY: CommonJS
const express = require('express');
const { Router } = require('express');
const path = require('path');
const fs = require('fs');

const utils = require('./utils');
const config = require('../config');

function myFunction() { }

module.exports = myFunction;
module.exports.helper = helperFunction;
exports.another = anotherFunction;

const dir = __dirname;
const file = __filename;
```

```typescript
// MODERN: ESM
import express, { Router } from 'express';
import path from 'path';
import fs from 'fs/promises';
import { fileURLToPath } from 'url';

import { utils } from './utils.js';
import { config } from '../config.js';

export function myFunction() { }
export { helperFunction as helper };
export { anotherFunction as another };

// ESM equivalents for __dirname/__filename
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

---

## 6. Deprecated Node.js APIs

### 6.1 Detection Patterns

**Search:**
```
Grep: new Buffer\(|Buffer\(|fs\.exists\(|path\.exists|url\.parse\(|querystring\.|util\.isArray|util\.isBuffer|domain\.
```

### 6.2 Deprecated APIs

| Deprecated | Modern Replacement |
|------------|-------------------|
| `new Buffer()` | `Buffer.from()` / `Buffer.alloc()` |
| `fs.exists()` | `fs.access()` / `fs.stat()` |
| `url.parse()` | `new URL()` |
| `querystring` | `URLSearchParams` |
| `util.isArray()` | `Array.isArray()` |
| `domain` | `async_hooks` or proper error handling |

```javascript
// LEGACY: Deprecated APIs
const buffer = new Buffer('hello');
const buffer2 = new Buffer(10);

fs.exists('/path/to/file', (exists) => {
  if (exists) { /* ... */ }
});

const parsed = url.parse('http://example.com/path?query=value');
const queryParams = querystring.parse('foo=bar&baz=qux');
```

```typescript
// MODERN: Current APIs
const buffer = Buffer.from('hello');
const buffer2 = Buffer.alloc(10);

try {
  await fs.access('/path/to/file');
  // File exists
} catch {
  // File doesn't exist
}

const parsed = new URL('http://example.com/path?query=value');
const queryParams = new URLSearchParams('foo=bar&baz=qux');
```

---

## 7. Python Modernization

### 7.1 Detection Patterns

**Search:**
```
Grep: print\s+[^(]|xrange|\.iteritems\(\)|\.iterkeys\(\)|\.has_key\(|raw_input|unicode\(|basestring|reduce\(|filter\(|map\(
Glob: **/*.py
```

### 7.2 Python 2 to 3

| Python 2 | Python 3 |
|----------|----------|
| `print "text"` | `print("text")` |
| `xrange()` | `range()` |
| `dict.iteritems()` | `dict.items()` |
| `dict.has_key(k)` | `k in dict` |
| `raw_input()` | `input()` |
| `unicode()` | `str()` |
| `/` (integer division) | `//` for integer, `/` for float |

### 7.3 Modern Python Patterns

```python
# LEGACY: Old patterns
# String formatting
name = "World"
greeting = "Hello, %s!" % name
greeting2 = "Hello, {}!".format(name)

# Type hints missing
def process(data):
    return data.upper()

# No dataclasses
class User:
    def __init__(self, name, email, age):
        self.name = name
        self.email = email
        self.age = age
```

```python
# MODERN: Python 3.10+ patterns
# f-strings
name = "World"
greeting = f"Hello, {name}!"

# Type hints
def process(data: str) -> str:
    return data.upper()

# Dataclasses
from dataclasses import dataclass

@dataclass
class User:
    name: str
    email: str
    age: int

# Pattern matching (3.10+)
match command:
    case "start":
        start_process()
    case "stop":
        stop_process()
    case _:
        unknown_command()

# Walrus operator (3.8+)
if (n := len(data)) > 10:
    print(f"Data has {n} items")
```

---

## 8. PHP Modernization

### 8.1 Detection Patterns

**Search:**
```
Grep: mysql_|ereg|split\(|create_function|each\(\$|@\$|global\s+\$
Glob: **/*.php
```

### 8.2 Modern PHP Patterns

```php
// LEGACY: Old PHP patterns
<?php
// mysql_* functions
$result = mysql_query("SELECT * FROM users");
while ($row = mysql_fetch_assoc($result)) {
    echo $row['name'];
}

// No type declarations
function processData($data) {
    return strtoupper($data);
}

// Old array syntax
$users = array('John', 'Jane');

// Concatenation in loops
$html = '';
foreach ($items as $item) {
    $html .= '<li>' . $item . '</li>';
}
```

```php
// MODERN: PHP 8+ patterns
<?php

declare(strict_types=1);

// PDO with prepared statements
$stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$id]);
$users = $stmt->fetchAll(PDO::FETCH_ASSOC);

// Type declarations
function processData(string $data): string {
    return strtoupper($data);
}

// Short array syntax
$users = ['John', 'Jane'];

// Arrow functions (7.4+)
$doubled = array_map(fn($n) => $n * 2, $numbers);

// Null coalescing
$name = $user['name'] ?? 'Guest';

// Named arguments (8.0+)
$user = new User(
    name: 'John',
    email: 'john@example.com',
    age: 30,
);

// Constructor property promotion (8.0+)
class User {
    public function __construct(
        public string $name,
        public string $email,
        public int $age,
    ) {}
}

// Match expression (8.0+)
$result = match($status) {
    'active' => 'User is active',
    'pending' => 'Awaiting confirmation',
    'banned' => 'User is banned',
    default => 'Unknown status',
};
```

---

## 9. Go Modernization

### 9.1 Detection Patterns

**Search:**
```
Grep: interface\{\}|ioutil\.|sort\.Slice|go\s+func\(|<-\s*make\(chan
Glob: **/*.go
```

### 9.2 Modern Go Patterns

```go
// LEGACY: Pre-generics
func MapStrings(items []string, fn func(string) string) []string {
    result := make([]string, len(items))
    for i, item := range items {
        result[i] = fn(item)
    }
    return result
}

func MapInts(items []int, fn func(int) int) []int {
    result := make([]int, len(items))
    for i, item := range items {
        result[i] = fn(item)
    }
    return result
}

// ioutil (deprecated in 1.16)
data, err := ioutil.ReadFile("file.txt")
err = ioutil.WriteFile("file.txt", data, 0644)

// interface{} for any
func process(data interface{}) interface{} {
    return data
}
```

```go
// MODERN: Go 1.21+ patterns

// Generics (1.18+)
func Map[T, U any](items []T, fn func(T) U) []U {
    result := make([]U, len(items))
    for i, item := range items {
        result[i] = fn(item)
    }
    return result
}

// os and io packages (1.16+)
data, err := os.ReadFile("file.txt")
err = os.WriteFile("file.txt", data, 0644)

// any instead of interface{}
func process(data any) any {
    return data
}

// Structured logging (slog, 1.21+)
slog.Info("user logged in",
    "user_id", userId,
    "ip", clientIP,
)

// Iterators (future/experimental)
for k, v := range maps.All(myMap) {
    // ...
}
```

---

## 10. Java Modernization

### 10.1 Detection Patterns

**Search:**
```
Grep: new\s+ArrayList\s*<>|new\s+HashMap\s*<>|\.stream\(\)|Optional\.
Glob: **/*.java
```

### 10.2 Modern Java Patterns

```java
// LEGACY: Pre-Java 8
List<String> filtered = new ArrayList<>();
for (String item : items) {
    if (item.startsWith("A")) {
        filtered.add(item.toUpperCase());
    }
}

// Anonymous inner class
button.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        handleClick(e);
    }
});

// Null checks everywhere
if (user != null) {
    if (user.getAddress() != null) {
        if (user.getAddress().getCity() != null) {
            return user.getAddress().getCity();
        }
    }
}
return "Unknown";
```

```java
// MODERN: Java 17+ patterns

// Streams
List<String> filtered = items.stream()
    .filter(item -> item.startsWith("A"))
    .map(String::toUpperCase)
    .toList(); // Java 16+

// Lambda expressions
button.addActionListener(e -> handleClick(e));

// Optional
String city = Optional.ofNullable(user)
    .map(User::getAddress)
    .map(Address::getCity)
    .orElse("Unknown");

// Records (16+)
public record User(String name, String email, int age) {}

// Pattern matching for instanceof (16+)
if (obj instanceof String s) {
    System.out.println(s.length());
}

// Switch expressions (14+)
String result = switch (day) {
    case MONDAY, FRIDAY -> "Work";
    case SATURDAY, SUNDAY -> "Rest";
    default -> "Other";
};

// Text blocks (15+)
String json = """
    {
        "name": "John",
        "age": 30
    }
    """;

// Sealed classes (17+)
public sealed class Shape permits Circle, Rectangle, Triangle {}
```

---

## 11. TypeScript Opportunities

### 11.1 Detection Patterns

**Search for JS that should be TS:**
```
Grep: @ts-ignore|@ts-nocheck|any|\.js['"]
Glob: **/*.js, **/*.jsx
```

### 11.2 Migration Opportunities

```javascript
// JavaScript without types
function processUser(user) {
  return {
    name: user.firstName + ' ' + user.lastName,
    email: user.email.toLowerCase(),
    age: user.age,
  };
}

const config = {
  apiUrl: process.env.API_URL,
  timeout: 5000,
  retries: 3,
};
```

```typescript
// TypeScript with proper types
interface User {
  firstName: string;
  lastName: string;
  email: string;
  age: number;
}

interface ProcessedUser {
  name: string;
  email: string;
  age: number;
}

function processUser(user: User): ProcessedUser {
  return {
    name: `${user.firstName} ${user.lastName}`,
    email: user.email.toLowerCase(),
    age: user.age,
  };
}

interface Config {
  apiUrl: string;
  timeout: number;
  retries: number;
}

const config: Config = {
  apiUrl: process.env.API_URL ?? 'http://localhost:3000',
  timeout: 5000,
  retries: 3,
};
```

---

## 12. Severity Classification

### Critical
- Using deprecated APIs with security implications
- Python 2 code in production
- Unmaintained dependencies
- `eval()` or `new Function()` patterns

### High
- Callback hell (>3 levels)
- Class components without hooks equivalent
- Legacy lifecycle methods
- CommonJS in ESM project
- `var` usage

### Medium
- Missing TypeScript opportunities
- Old string concatenation
- Manual promisification
- Legacy context API
- connect() instead of hooks

### Low
- Minor ES5 patterns
- Could use shorthand syntax
- Could use destructuring
- Stylistic preferences

---

## 13. Output Format

For each finding:

```
FINDING: [REF05] Modernization Opportunity - [Description]
PRIORITY: Critical|High|Medium|Low
EFFORT: XS|S|M|L|XL
FILE: path/to/file.ts:lineNumber
LEGACY_PATTERN: What outdated pattern was found
MODERN_ALTERNATIVE: What should be used instead
CODE:
```[language]
// Legacy code
```
SUGGESTION: How to modernize
REFACTORED:
```[language]
// Modern code
```
BENEFITS: Performance, maintainability, security, DX improvements
```

---

## 14. Checklist Summary

### JavaScript/TypeScript
- [ ] No callback hell (use async/await)
- [ ] No var (use const/let)
- [ ] No function expressions where arrows work
- [ ] Using template literals
- [ ] Using destructuring
- [ ] Using spread operator
- [ ] Using ES6 classes
- [ ] No CommonJS (use ESM)

### React
- [ ] Functional components with hooks
- [ ] No legacy lifecycle methods
- [ ] Modern context API
- [ ] Hooks-based state management

### Node.js
- [ ] No deprecated APIs
- [ ] Using fs/promises
- [ ] Using native ESM
- [ ] Modern Buffer usage

### Language-Specific
- [ ] Python 3 patterns
- [ ] PHP 8 patterns
- [ ] Go generics where applicable
- [ ] Java 17+ patterns
