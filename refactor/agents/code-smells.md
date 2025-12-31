---
description: "[Internal] Code smells agent - use /refactor-scan instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Code Smells Agent (REF04)

Scan for Martin Fowler's classic code smells and other anti-patterns:

**Bloaters:**
- Long Method, Large Class, Primitive Obsession, Long Parameter List, Data Clumps

**Object-Orientation Abusers:**
- Switch Statements, Parallel Inheritance, Refused Bequest, Alternative Classes with Different Interfaces

**Change Preventers:**
- Divergent Change, Shotgun Surgery, Parallel Inheritance Hierarchies

**Dispensables:**
- Lazy Class, Data Class, Dead Code, Speculative Generality, Duplicate Code

**Couplers:**
- Feature Envy, Inappropriate Intimacy, Message Chains, Middle Man

---

## 1. Feature Envy

A method uses more features of another class than its own.

### 1.1 Detection Patterns

**Search:**
```
Grep: \.\w+\.\w+\.\w+|this\.\w+\s*=|other\.\w+|\.get\w+\(\)\.get\w+\(\)
Glob: **/*.ts, **/*.js, **/*.py, **/*.java, **/*.cs
```

**Look for:**
- Methods that access many properties of another object
- Long chains of getters on foreign objects
- More references to other class than to `this`

### 1.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Feature Envy - method envies Order's data
class OrderPrinter {
  printOrder(order: Order): string {
    const customer = order.getCustomer();
    const items = order.getItems();
    const shipping = order.getShippingAddress();

    let output = `Customer: ${customer.getName()}\n`;
    output += `Email: ${customer.getEmail()}\n`;
    output += `Ship to: ${shipping.getStreet()}, ${shipping.getCity()}, ${shipping.getZip()}\n`;
    output += `Items:\n`;

    for (const item of items) {
      output += `  - ${item.getProduct().getName()}: $${item.getPrice()} x ${item.getQuantity()}\n`;
    }

    output += `Subtotal: $${order.getSubtotal()}\n`;
    output += `Tax: $${order.getTax()}\n`;
    output += `Shipping: $${order.getShippingCost()}\n`;
    output += `Total: $${order.getTotal()}\n`;

    return output;
  }
}
```

**Refactored:**
```typescript
// GOOD: Move method to the class whose data it uses
class Order {
  print(): string {
    return [
      this.customer.formatForPrint(),
      `Ship to: ${this.shippingAddress.format()}`,
      'Items:',
      ...this.items.map(item => `  - ${item.format()}`),
      `Subtotal: $${this.subtotal}`,
      `Tax: $${this.tax}`,
      `Shipping: $${this.shippingCost}`,
      `Total: $${this.total}`,
    ].join('\n');
  }
}

class Customer {
  formatForPrint(): string {
    return `Customer: ${this.name}\nEmail: ${this.email}`;
  }
}

class Address {
  format(): string {
    return `${this.street}, ${this.city}, ${this.zip}`;
  }
}

class OrderItem {
  format(): string {
    return `${this.product.name}: $${this.price} x ${this.quantity}`;
  }
}
```

### 1.3 Detection Heuristics

Count references to:
- `this.property` vs `other.property`
- `this.method()` vs `other.method()`

If ratio of foreign references > 2:1, likely Feature Envy.

---

## 2. Data Clumps

Groups of data that appear together in multiple places.

### 2.1 Detection Patterns

**Search:**
```
Grep: \(\s*\w+:\s*\w+,\s*\w+:\s*\w+,\s*\w+:\s*\w+|firstName.*lastName.*email|street.*city.*zip|latitude.*longitude|startDate.*endDate
```

**Look for:**
- Same group of parameters in multiple methods
- Same fields appearing together in multiple classes
- Primitives that are always used together

### 2.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Data clump - address fields always together
class Customer {
  street: string;
  city: string;
  state: string;
  zipCode: string;
  country: string;
}

class Company {
  street: string;
  city: string;
  state: string;
  zipCode: string;
  country: string;
}

class Order {
  shippingStreet: string;
  shippingCity: string;
  shippingState: string;
  shippingZipCode: string;
  shippingCountry: string;
  billingStreet: string;
  billingCity: string;
  billingState: string;
  billingZipCode: string;
  billingCountry: string;
}

function formatAddress(street: string, city: string, state: string, zip: string, country: string): string {
  return `${street}, ${city}, ${state} ${zip}, ${country}`;
}

function calculateShipping(street: string, city: string, state: string, zip: string, country: string): number {
  // Uses all address fields
}
```

**Refactored:**
```typescript
// GOOD: Extract Address class
class Address {
  constructor(
    public street: string,
    public city: string,
    public state: string,
    public zipCode: string,
    public country: string
  ) {}

  format(): string {
    return `${this.street}, ${this.city}, ${this.state} ${this.zipCode}, ${this.country}`;
  }
}

class Customer {
  address: Address;
}

class Company {
  address: Address;
}

class Order {
  shippingAddress: Address;
  billingAddress: Address;
}

function calculateShipping(address: Address): number {
  // Cleaner API
}
```

### 2.3 Common Data Clumps

| Clump | Extract To |
|-------|------------|
| firstName, lastName | Name |
| street, city, state, zip | Address |
| latitude, longitude | Coordinates/GeoPoint |
| startDate, endDate | DateRange |
| min, max | Range |
| width, height | Dimensions |
| x, y, z | Point3D/Vector |
| host, port | Endpoint |
| username, password | Credentials |

---

## 3. Primitive Obsession

Using primitives instead of small objects for simple tasks.

### 3.1 Detection Patterns

**Search:**
```
Grep: :\s*string\s*[;=]|:\s*number\s*[;=]|:\s*int\s*[;=]|String\s+\w+\s*[;=]
```

**Look for:**
- Strings used for formatted values (phone, email, currency)
- Numbers with units (money, distance, temperature)
- Validation logic scattered for primitive values
- Type checking strings (if type === 'admin')

### 3.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Primitive obsession
class Product {
  price: number;  // Dollars? Cents? What currency?
  weight: number; // Pounds? Kilograms?
  sku: string;    // Any format validation?
}

class User {
  email: string;      // Validation scattered everywhere
  phone: string;      // Format varies
  role: string;       // Should be enum
  status: string;     // Should be enum
}

function calculateTotal(items: { price: number }[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}

// Validation scattered
function isValidEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

// Format scattered
function formatPhone(phone: string): string {
  return phone.replace(/(\d{3})(\d{3})(\d{4})/, '($1) $2-$3');
}
```

**Refactored:**
```typescript
// GOOD: Value objects
class Money {
  constructor(
    private readonly cents: number,
    private readonly currency: Currency = Currency.USD
  ) {
    if (cents < 0) throw new Error('Money cannot be negative');
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot add different currencies');
    }
    return new Money(this.cents + other.cents, this.currency);
  }

  format(): string {
    return `${this.currency.symbol}${(this.cents / 100).toFixed(2)}`;
  }
}

class Email {
  private static readonly PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  private constructor(private readonly value: string) {}

  static create(value: string): Email {
    if (!Email.PATTERN.test(value)) {
      throw new Error('Invalid email format');
    }
    return new Email(value.toLowerCase());
  }

  toString(): string {
    return this.value;
  }

  getDomain(): string {
    return this.value.split('@')[1];
  }
}

class PhoneNumber {
  private constructor(private readonly digits: string) {}

  static create(input: string): PhoneNumber {
    const digits = input.replace(/\D/g, '');
    if (digits.length !== 10) {
      throw new Error('Phone must be 10 digits');
    }
    return new PhoneNumber(digits);
  }

  format(): string {
    return `(${this.digits.slice(0, 3)}) ${this.digits.slice(3, 6)}-${this.digits.slice(6)}`;
  }
}

enum UserRole {
  ADMIN = 'admin',
  USER = 'user',
  GUEST = 'guest',
}

enum UserStatus {
  ACTIVE = 'active',
  INACTIVE = 'inactive',
  SUSPENDED = 'suspended',
}

class User {
  email: Email;
  phone: PhoneNumber;
  role: UserRole;
  status: UserStatus;
}
```

---

## 4. Refused Bequest

Subclass doesn't use inherited methods/properties.

### 4.1 Detection Patterns

**Search:**
```
Grep: extends\s+\w+|@Override|override|super\.|throw\s+new\s+\w*NotSupported
```

**Look for:**
- Empty overridden methods
- Overridden methods that throw "not supported"
- Subclasses that don't use parent methods
- Inheritance for code reuse only (not IS-A relationship)

### 4.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Stack doesn't want all Vector methods
class Stack<T> extends Vector<T> {
  push(item: T): void {
    this.add(item);
  }

  pop(): T {
    return this.remove(this.size() - 1);
  }

  // Inherited but shouldn't be available:
  // - add(index, item)
  // - remove(index)
  // - get(index)
  // All break stack semantics!
}

// BAD: Rectangle/Square problem
class Rectangle {
  constructor(protected width: number, protected height: number) {}

  setWidth(width: number): void {
    this.width = width;
  }

  setHeight(height: number): void {
    this.height = height;
  }

  area(): number {
    return this.width * this.height;
  }
}

class Square extends Rectangle {
  setWidth(width: number): void {
    this.width = width;
    this.height = width; // Violates Liskov Substitution!
  }

  setHeight(height: number): void {
    this.width = height;
    this.height = height; // Violates Liskov Substitution!
  }
}
```

**Refactored:**
```typescript
// GOOD: Composition instead of inheritance
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }
}

// GOOD: Separate hierarchy or interface
interface Shape {
  area(): number;
}

class Rectangle implements Shape {
  constructor(private width: number, private height: number) {}

  area(): number {
    return this.width * this.height;
  }
}

class Square implements Shape {
  constructor(private side: number) {}

  area(): number {
    return this.side * this.side;
  }
}
```

---

## 5. Inappropriate Intimacy

Classes that know too much about each other's internals.

### 5.1 Detection Patterns

**Search:**
```
Grep: \.\w+\.\w+\.\w+|private.*friend|internal|_\w+\.|protected\s+\w+
```

**Look for:**
- Classes accessing each other's private/internal members
- Bidirectional associations
- Subclasses knowing too much about parent implementation
- Breaking encapsulation

### 5.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Classes are too intimate
class Order {
  customer: Customer;

  getCustomerName(): string {
    // Reaching into Customer's internal structure
    return this.customer._firstName + ' ' + this.customer._lastName;
  }

  getCustomerEmail(): string {
    return this.customer._email;
  }

  updateCustomerAddress(address: Address): void {
    // Modifying another class's state directly
    this.customer._address = address;
    this.customer._addressUpdatedAt = new Date();
  }
}

class Customer {
  _firstName: string;
  _lastName: string;
  _email: string;
  _address: Address;
  _addressUpdatedAt: Date;
  _orders: Order[] = [];

  addOrder(order: Order): void {
    this._orders.push(order);
    // Customer knows Order internals
    order._status = 'pending';
    order._customerId = this._id;
  }
}
```

**Refactored:**
```typescript
// GOOD: Proper encapsulation
class Order {
  private customer: Customer;

  getCustomerName(): string {
    return this.customer.getFullName();
  }

  getCustomerEmail(): string {
    return this.customer.getEmail();
  }
}

class Customer {
  private firstName: string;
  private lastName: string;
  private email: string;
  private address: Address;

  getFullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }

  getEmail(): string {
    return this.email;
  }

  updateAddress(address: Address): void {
    this.address = address;
    this.addressUpdatedAt = new Date();
  }

  addOrder(order: Order): void {
    // Order creation handled by OrderService
    // Customer doesn't manipulate Order internals
  }
}
```

---

## 6. Message Chains

Long chains of method calls (a.getB().getC().getD()).

### 6.1 Detection Patterns

**Search:**
```
Grep: \.\w+\(\)\.\w+\(\)\.\w+\(\)|\.\w+\.\w+\.\w+\.\w+|get\w+\(\)\.get\w+\(\)\.get\w+\(\)
```

**Look for:**
- Three or more chained method calls
- Navigating through object graph
- Law of Demeter violations

### 6.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Message chain
const managerName = employee
  .getDepartment()
  .getManager()
  .getContactInfo()
  .getEmail()
  .split('@')[0];

// BAD: Deep property access
const street = order.customer.shippingAddress.street;

// BAD: Optional chaining doesn't fix the smell
const phone = user?.profile?.contact?.phone?.primary;
```

**Refactored:**
```typescript
// GOOD: Hide the delegation
class Employee {
  getManagerEmail(): string {
    return this.department.getManagerEmail();
  }
}

class Department {
  getManagerEmail(): string {
    return this.manager.getEmail();
  }
}

// Usage
const managerEmail = employee.getManagerEmail();

// GOOD: Provide direct access
class Order {
  getShippingStreet(): string {
    return this.shippingAddress.street;
  }
}

// OR: Create proper method
class User {
  getPrimaryPhone(): string | undefined {
    return this.profile?.getPrimaryPhone();
  }
}
```

---

## 7. Middle Man

Class that mostly delegates to another class.

### 7.1 Detection Patterns

**Search:**
```
Grep: return\s+this\.\w+\.\w+\(|return\s+delegate\.|this\.\w+\.\w+\(.*\)
```

**Look for:**
- Methods that only call another object's method
- Wrapper classes with no added value
- Excessive delegation

### 7.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Middle Man - Person just delegates everything
class Person {
  private department: Department;

  getDepartmentName(): string {
    return this.department.getName();
  }

  getDepartmentManager(): Manager {
    return this.department.getManager();
  }

  getDepartmentBudget(): number {
    return this.department.getBudget();
  }

  getDepartmentEmployeeCount(): number {
    return this.department.getEmployeeCount();
  }
  // Every method just delegates!
}
```

**Refactored:**
```typescript
// GOOD: Remove middle man, expose department
class Person {
  readonly department: Department;

  constructor(department: Department) {
    this.department = department;
  }

  // Only keep methods that add value
  isInSameDepartment(other: Person): boolean {
    return this.department === other.department;
  }
}

// Usage - access department directly
const managerName = person.department.getManager().name;
```

### 7.3 When Middle Man is OK

- Adding security/permission checks
- Adding logging/metrics
- Adding caching
- Adapting interfaces

---

## 8. Speculative Generality

Code created "just in case" but never used.

### 8.1 Detection Patterns

**Search:**
```
Grep: TODO.*future|YAGNI|unused|@deprecated|\/\/.*later|abstract\s+class.*\{[^}]*\}
```

**Look for:**
- Abstract classes with single implementation
- Unused parameters "for future use"
- Hook methods that are never overridden
- Interfaces with single implementation

### 8.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Speculative generality
abstract class AbstractNotificationSender {
  abstract send(notification: Notification): Promise<void>;
  abstract retry(notification: Notification): Promise<void>;
  abstract batch(notifications: Notification[]): Promise<void>;
  abstract schedule(notification: Notification, date: Date): Promise<void>;

  // Hook methods never overridden
  protected beforeSend(notification: Notification): void {}
  protected afterSend(notification: Notification): void {}
  protected onError(error: Error): void {}
}

// Only one implementation exists
class EmailNotificationSender extends AbstractNotificationSender {
  send(notification: Notification): Promise<void> {
    // implementation
  }

  retry(notification: Notification): Promise<void> {
    throw new Error('Not implemented'); // Never used!
  }

  batch(notifications: Notification[]): Promise<void> {
    throw new Error('Not implemented'); // Never used!
  }

  schedule(notification: Notification, date: Date): Promise<void> {
    throw new Error('Not implemented'); // Never used!
  }
}

// Unused parameter
function processOrder(order: Order, options?: ProcessOptions, futureFlag?: boolean): void {
  // futureFlag is never used
  if (options?.validate) {
    // ...
  }
}
```

**Refactored:**
```typescript
// GOOD: Only what's needed
class EmailNotificationSender {
  async send(notification: Notification): Promise<void> {
    // implementation
  }
}

// Add features when actually needed
function processOrder(order: Order, options?: ProcessOptions): void {
  if (options?.validate) {
    // ...
  }
}
```

---

## 9. Dead Code

Code that is never executed.

### 9.1 Detection Patterns

**Search:**
```
Grep: return;[^}]|\bif\s*\(\s*false\s*\)|\/\/\s*(TODO|FIXME|DEPRECATED|UNUSED)|unreachable
```

**Look for:**
- Unreachable code after return/throw
- Conditions that are always true/false
- Unused variables, functions, classes
- Commented-out code
- Deprecated methods still in codebase

### 9.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Dead code examples
function processData(data: Data): Result {
  if (!data) {
    throw new Error('No data');
  }

  // Dead code after unconditional return
  if (data.type === 'special') {
    return handleSpecial(data);
    console.log('Processed special'); // Never executed
  }

  // Commented out code
  // const oldResult = legacyProcess(data);
  // if (oldResult) {
  //   return oldResult;
  // }

  // Unused variable
  const unusedConfig = loadConfig();

  // Condition always false
  if (false) {
    debugMode();
  }

  // Feature flag check for removed feature
  if (featureFlags.oldFeature) {
    // This feature was removed 6 months ago
    oldFeatureCode();
  }

  return process(data);
}

// Unused function
function deprecatedHelper(): void {
  // No one calls this anymore
}
```

**Refactored:**
```typescript
// GOOD: Clean code
function processData(data: Data): Result {
  if (!data) {
    throw new Error('No data');
  }

  if (data.type === 'special') {
    return handleSpecial(data);
  }

  return process(data);
}
```

---

## 10. Lazy Class

Class that doesn't do enough to justify its existence.

### 10.1 Detection Patterns

**Search:**
```
Grep: class\s+\w+\s*\{[^}]{0,100}\}|class\s+\w+.*\{
```

**Look for:**
- Classes with only one or two simple methods
- Classes with only getters/setters
- Classes created for "future expansion"
- Wrapper classes with no added behavior

### 10.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Lazy class - does too little
class DateRange {
  constructor(public start: Date, public end: Date) {}
}

// No methods, just data!
const range = new DateRange(startDate, endDate);
// Logic scattered elsewhere:
const days = Math.floor((range.end.getTime() - range.start.getTime()) / 86400000);
const overlaps = range.start < other.end && range.end > other.start;
```

**Refactored:**
```typescript
// GOOD: Class with behavior or inline the data
// Option 1: Add behavior
class DateRange {
  constructor(public readonly start: Date, public readonly end: Date) {
    if (start > end) throw new Error('Invalid range');
  }

  getDays(): number {
    return Math.floor((this.end.getTime() - this.start.getTime()) / 86400000);
  }

  contains(date: Date): boolean {
    return date >= this.start && date <= this.end;
  }

  overlaps(other: DateRange): boolean {
    return this.start < other.end && this.end > other.start;
  }

  intersection(other: DateRange): DateRange | null {
    if (!this.overlaps(other)) return null;
    return new DateRange(
      new Date(Math.max(this.start.getTime(), other.start.getTime())),
      new Date(Math.min(this.end.getTime(), other.end.getTime()))
    );
  }
}

// Option 2: Inline if truly simple
interface DateRange {
  start: Date;
  end: Date;
}
// Use as plain object with utility functions
```

---

## 11. Divergent Change

One class changed for many different reasons.

### 11.1 Detection Patterns

**Look for in git history:**
- Same class modified in many unrelated commits
- Class touched by multiple features
- Different parts of class changed independently

**Search:**
```
Grep: class\s+\w+Service|class\s+\w+Manager|class\s+\w+Handler
```

**Look for:**
- God classes
- Classes with unrelated method groups
- Mixed concerns (data access + business logic + formatting)

### 11.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Divergent change - changed for many reasons
class ReportService {
  // Database access
  getReportData(reportId: string): ReportData {
    return this.db.query('SELECT * FROM reports WHERE id = ?', [reportId]);
  }

  // Business logic
  calculateMetrics(data: ReportData): Metrics {
    // Complex calculations
  }

  // Formatting - HTML
  formatAsHtml(report: Report): string {
    return `<html><body>${report.content}</body></html>`;
  }

  // Formatting - PDF
  formatAsPdf(report: Report): Buffer {
    // PDF generation
  }

  // Formatting - CSV
  formatAsCsv(report: Report): string {
    // CSV generation
  }

  // Email sending
  emailReport(report: Report, recipients: string[]): void {
    // Send email
  }

  // Scheduling
  scheduleReport(reportId: string, cron: string): void {
    // Schedule job
  }
}
```

**Refactored:**
```typescript
// GOOD: Single responsibility
class ReportRepository {
  findById(reportId: string): ReportData {
    return this.db.query('SELECT * FROM reports WHERE id = ?', [reportId]);
  }
}

class ReportCalculator {
  calculateMetrics(data: ReportData): Metrics {
    // Complex calculations
  }
}

interface ReportFormatter {
  format(report: Report): string | Buffer;
}

class HtmlReportFormatter implements ReportFormatter {
  format(report: Report): string {
    return `<html><body>${report.content}</body></html>`;
  }
}

class PdfReportFormatter implements ReportFormatter {
  format(report: Report): Buffer {
    // PDF generation
  }
}

class CsvReportFormatter implements ReportFormatter {
  format(report: Report): string {
    // CSV generation
  }
}

class ReportEmailer {
  send(report: Report, recipients: string[]): void {
    // Send email
  }
}

class ReportScheduler {
  schedule(reportId: string, cron: string): void {
    // Schedule job
  }
}
```

---

## 12. Shotgun Surgery

One change requires many small changes in many classes.

### 12.1 Detection Patterns

**Look for in git history:**
- Changes that always touch multiple files
- Related changes scattered across codebase
- Adding a field requires changes in 5+ places

**Search:**
```
Grep: TODO.*update.*all|sync.*with|keep.*in.*sync|also.*update
```

**Look for:**
- Same concept in multiple places
- Parallel class hierarchies
- Copy-paste with modifications
- Missing abstractions

### 12.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Adding a new user field requires changes everywhere

// 1. Entity
class User {
  firstName: string;
  lastName: string;
  email: string;
  // ADD: phone: string
}

// 2. Create DTO
class CreateUserDto {
  firstName: string;
  lastName: string;
  email: string;
  // ADD: phone: string
}

// 3. Update DTO
class UpdateUserDto {
  firstName?: string;
  lastName?: string;
  email?: string;
  // ADD: phone?: string
}

// 4. Response DTO
class UserResponseDto {
  firstName: string;
  lastName: string;
  email: string;
  // ADD: phone: string
}

// 5. Mapper
class UserMapper {
  toEntity(dto: CreateUserDto): User {
    return {
      firstName: dto.firstName,
      lastName: dto.lastName,
      email: dto.email,
      // ADD: phone: dto.phone
    };
  }

  toResponse(user: User): UserResponseDto {
    return {
      firstName: user.firstName,
      lastName: user.lastName,
      email: user.email,
      // ADD: phone: user.phone
    };
  }
}

// 6. Validation
// 7. Tests
// 8. Documentation
// 9. Frontend form
// ...
```

**Refactored:**
```typescript
// GOOD: Reduce duplication, use mapped types
class User {
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
}

// DTOs derived from entity
type CreateUserDto = Omit<User, 'id' | 'createdAt'>;
type UpdateUserDto = Partial<CreateUserDto>;
type UserResponseDto = Omit<User, 'password'>;

// Generic mapper
function mapFields<T, K extends keyof T>(
  source: T,
  fields: K[]
): Pick<T, K> {
  return fields.reduce((acc, field) => {
    acc[field] = source[field];
    return acc;
  }, {} as Pick<T, K>);
}
```

---

## 13. Parallel Inheritance Hierarchies

Creating a subclass requires creating another subclass.

### 13.1 Detection Patterns

**Search:**
```
Grep: class\s+\w+Handler|class\s+\w+Factory|class\s+\w+Validator|class\s+\w+Mapper
```

**Look for:**
- Similar class names with different suffixes
- One-to-one relationship between hierarchies
- Adding a type requires multiple classes

### 13.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Parallel hierarchies
// Entity hierarchy
abstract class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}
class Bird extends Animal {}

// Sound hierarchy (parallel!)
abstract class AnimalSound {}
class DogSound extends AnimalSound {}
class CatSound extends AnimalSound {}
class BirdSound extends AnimalSound {}

// Food hierarchy (parallel!)
abstract class AnimalFood {}
class DogFood extends AnimalFood {}
class CatFood extends AnimalFood {}
class BirdFood extends AnimalFood {}
```

**Refactored:**
```typescript
// GOOD: Combine into single hierarchy
abstract class Animal {
  abstract makeSound(): string;
  abstract getFood(): Food;
}

class Dog extends Animal {
  makeSound(): string { return 'Woof!'; }
  getFood(): Food { return new MeatFood(); }
}

class Cat extends Animal {
  makeSound(): string { return 'Meow!'; }
  getFood(): Food { return new FishFood(); }
}

// OR use composition
class Animal {
  constructor(
    private soundBehavior: SoundBehavior,
    private foodPreference: FoodPreference
  ) {}

  makeSound(): string {
    return this.soundBehavior.produce();
  }

  getFood(): Food {
    return this.foodPreference.getFood();
  }
}
```

---

## 14. Severity Classification

### Critical
- God class (Divergent Change > 5 concerns)
- Feature Envy with security implications
- Message chains exposing internals
- Dead code in critical paths

### High
- Feature Envy (>10 foreign references)
- Data Clumps (>4 related fields in >3 places)
- Shotgun Surgery (>5 files per change)
- Inappropriate Intimacy with private access

### Medium
- Primitive Obsession (validation scattered)
- Message Chains (>3 levels)
- Middle Man (>50% delegation)
- Refused Bequest (>30% unused inherited)
- Lazy Class (< 3 meaningful methods)

### Low
- Speculative Generality (unused abstractions)
- Dead Code (commented code, unused variables)
- Minor Data Clumps (2-3 places)
- Parallel Inheritance (small hierarchies)

---

## 15. Output Format

For each finding:

```
FINDING: [REF04] Code Smell - [Smell Name]
PRIORITY: Critical|High|Medium|Low
EFFORT: XS|S|M|L|XL
FILE: path/to/file.ts:lineNumber
SMELL_TYPE: FeatureEnvy|DataClump|PrimitiveObsession|...
DESCRIPTION: What the smell indicates
INDICATORS: Specific metrics or patterns found
CODE:
```[language]
// Smelly code
```
SUGGESTION: Recommended refactoring
REFACTORED:
```[language]
// Clean code
```
IMPACT: Maintainability, testability, extensibility benefits
```

---

## 16. Checklist Summary

### Bloaters
- [ ] No methods > 50 lines
- [ ] No classes > 500 lines
- [ ] No parameter lists > 4
- [ ] Primitives have value objects where appropriate
- [ ] Data clumps extracted to classes

### OO Abusers
- [ ] Switch statements use polymorphism
- [ ] Inheritance represents IS-A relationships
- [ ] Subclasses use parent functionality

### Change Preventers
- [ ] Classes have single responsibility
- [ ] Changes are localized
- [ ] No parallel hierarchies

### Dispensables
- [ ] No dead code
- [ ] No speculative abstractions
- [ ] Classes justify their existence
- [ ] No duplicate code

### Couplers
- [ ] Methods use own class data primarily
- [ ] No intimate knowledge of other classes
- [ ] No long message chains
- [ ] Delegation adds value
