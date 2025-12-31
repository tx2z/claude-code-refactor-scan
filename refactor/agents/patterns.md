---
description: "[Internal] Design patterns agent - use /refactor-scan instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Design Patterns Agent (REF03)

Scan for opportunities to apply design patterns and detect anti-patterns:
- **Factory Pattern** - Object creation logic
- **Strategy Pattern** - Algorithm variations
- **Observer Pattern** - Event-driven communication
- **Decorator Pattern** - Dynamic behavior addition
- **Builder Pattern** - Complex object construction
- **Repository Pattern** - Data access abstraction
- **Facade Pattern** - Simplified interface
- **Singleton Misuse** - Anti-pattern detection
- **Adapter Pattern** - Interface compatibility
- **Command Pattern** - Action encapsulation

---

## 1. Factory Pattern Opportunities

### 1.1 When to Apply

Apply Factory pattern when:
- Object creation involves complex logic
- Type of object determined at runtime
- Multiple similar objects with different configurations
- Object creation scattered across codebase

### 1.2 Detection Patterns

**Search for object creation patterns:**
```
Grep: new\s+\w+\(|switch.*new|if.*new\s+\w+|case.*:\s*return\s+new
Glob: **/*.ts, **/*.js, **/*.py, **/*.java, **/*.cs, **/*.go
```

**Look for:**
- Multiple `new` statements for related types
- Type checking before instantiation
- Object creation in switch/if statements
- Repeated construction logic

### 1.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Object creation with type checking
function createNotification(type: string, message: string): Notification {
  if (type === 'email') {
    const notification = new EmailNotification();
    notification.setMessage(message);
    notification.setFrom('noreply@app.com');
    notification.setSMTPConfig(config.smtp);
    return notification;
  } else if (type === 'sms') {
    const notification = new SMSNotification();
    notification.setMessage(message);
    notification.setPhoneConfig(config.twilio);
    return notification;
  } else if (type === 'push') {
    const notification = new PushNotification();
    notification.setMessage(message);
    notification.setFirebaseConfig(config.firebase);
    return notification;
  }
  throw new Error('Unknown notification type');
}

// Used in multiple places
const notification = createNotification('email', 'Hello');
```

**Refactored with Factory:**
```typescript
// GOOD: Factory pattern
interface NotificationFactory {
  create(message: string): Notification;
}

class EmailNotificationFactory implements NotificationFactory {
  constructor(private config: SMTPConfig) {}

  create(message: string): EmailNotification {
    const notification = new EmailNotification();
    notification.setMessage(message);
    notification.setFrom('noreply@app.com');
    notification.setSMTPConfig(this.config);
    return notification;
  }
}

class SMSNotificationFactory implements NotificationFactory {
  constructor(private config: TwilioConfig) {}

  create(message: string): SMSNotification {
    const notification = new SMSNotification();
    notification.setMessage(message);
    notification.setPhoneConfig(this.config);
    return notification;
  }
}

// Registry
class NotificationFactoryRegistry {
  private factories = new Map<string, NotificationFactory>();

  register(type: string, factory: NotificationFactory): void {
    this.factories.set(type, factory);
  }

  getFactory(type: string): NotificationFactory {
    const factory = this.factories.get(type);
    if (!factory) throw new Error(`Unknown notification type: ${type}`);
    return factory;
  }
}

// Usage
const notification = registry.getFactory('email').create('Hello');
```

### 1.4 Abstract Factory Example

```typescript
// When you need families of related objects
interface UIFactory {
  createButton(): Button;
  createCheckbox(): Checkbox;
  createTextfield(): Textfield;
}

class MaterialUIFactory implements UIFactory {
  createButton(): MaterialButton { return new MaterialButton(); }
  createCheckbox(): MaterialCheckbox { return new MaterialCheckbox(); }
  createTextfield(): MaterialTextfield { return new MaterialTextfield(); }
}

class BootstrapUIFactory implements UIFactory {
  createButton(): BootstrapButton { return new BootstrapButton(); }
  createCheckbox(): BootstrapCheckbox { return new BootstrapCheckbox(); }
  createTextfield(): BootstrapTextfield { return new BootstrapTextfield(); }
}
```

---

## 2. Strategy Pattern Opportunities

### 2.1 When to Apply

Apply Strategy pattern when:
- Multiple algorithms for same task
- Algorithm selection at runtime
- Algorithms change independently
- Switch statements on type/mode

### 2.2 Detection Patterns

**Search:**
```
Grep: switch\s*\(.*type|switch\s*\(.*mode|if\s*\(.*===.*\)\s*\{|else\s+if\s*\(.*===
```

**Look for:**
- Switch on type/mode/strategy string
- If-else chains selecting behavior
- Same method with different implementations per type
- Algorithm parameters passed as strings

### 2.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Algorithm selection via switch
class PricingService {
  calculatePrice(product: Product, pricingType: string): number {
    switch (pricingType) {
      case 'regular':
        return product.basePrice;
      case 'bulk':
        if (product.quantity >= 100) {
          return product.basePrice * 0.8;
        } else if (product.quantity >= 50) {
          return product.basePrice * 0.9;
        }
        return product.basePrice;
      case 'premium':
        return product.basePrice * 1.2 + product.premiumFee;
      case 'seasonal':
        const seasonMultiplier = this.getSeasonMultiplier();
        return product.basePrice * seasonMultiplier;
      case 'clearance':
        return product.basePrice * 0.5;
      default:
        throw new Error('Unknown pricing type');
    }
  }
}
```

**Refactored with Strategy:**
```typescript
// GOOD: Strategy pattern
interface PricingStrategy {
  calculate(product: Product): number;
}

class RegularPricingStrategy implements PricingStrategy {
  calculate(product: Product): number {
    return product.basePrice;
  }
}

class BulkPricingStrategy implements PricingStrategy {
  calculate(product: Product): number {
    if (product.quantity >= 100) return product.basePrice * 0.8;
    if (product.quantity >= 50) return product.basePrice * 0.9;
    return product.basePrice;
  }
}

class PremiumPricingStrategy implements PricingStrategy {
  calculate(product: Product): number {
    return product.basePrice * 1.2 + product.premiumFee;
  }
}

class SeasonalPricingStrategy implements PricingStrategy {
  constructor(private seasonService: SeasonService) {}

  calculate(product: Product): number {
    return product.basePrice * this.seasonService.getMultiplier();
  }
}

class ClearancePricingStrategy implements PricingStrategy {
  calculate(product: Product): number {
    return product.basePrice * 0.5;
  }
}

// Usage with dependency injection
class PricingService {
  constructor(private strategy: PricingStrategy) {}

  calculatePrice(product: Product): number {
    return this.strategy.calculate(product);
  }

  setStrategy(strategy: PricingStrategy): void {
    this.strategy = strategy;
  }
}
```

### 2.4 Strategy with Registry

```typescript
// For dynamic strategy selection
class PricingStrategyRegistry {
  private strategies = new Map<string, PricingStrategy>();

  register(name: string, strategy: PricingStrategy): void {
    this.strategies.set(name, strategy);
  }

  get(name: string): PricingStrategy {
    const strategy = this.strategies.get(name);
    if (!strategy) throw new Error(`Unknown pricing strategy: ${name}`);
    return strategy;
  }
}

// Configuration-driven
const registry = new PricingStrategyRegistry();
registry.register('regular', new RegularPricingStrategy());
registry.register('bulk', new BulkPricingStrategy());
registry.register('premium', new PremiumPricingStrategy());
```

---

## 3. Observer Pattern Opportunities

### 3.1 When to Apply

Apply Observer pattern when:
- One-to-many dependency between objects
- State changes need to notify multiple objects
- Loose coupling between components
- Event-driven architecture

### 3.2 Detection Patterns

**Search:**
```
Grep: \.notify|\.emit\(|addEventListener|\.subscribe|eventEmitter|on\w+Changed|callback.*\[\]|listeners
```

**Look for:**
- Direct method calls for notifications
- Tight coupling between notifier and listeners
- Hard-coded list of callbacks
- Scattered event handling

### 3.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Tight coupling for notifications
class OrderService {
  constructor(
    private emailService: EmailService,
    private inventoryService: InventoryService,
    private analyticsService: AnalyticsService,
    private loyaltyService: LoyaltyService,
    private notificationService: NotificationService
  ) {}

  async createOrder(order: Order): Promise<Order> {
    const savedOrder = await this.orderRepo.save(order);

    // Direct calls to all dependent services
    await this.emailService.sendOrderConfirmation(savedOrder);
    await this.inventoryService.updateStock(savedOrder.items);
    await this.analyticsService.trackOrder(savedOrder);
    await this.loyaltyService.addPoints(savedOrder.customerId, savedOrder.total);
    await this.notificationService.sendPush(savedOrder.customerId, 'Order placed!');

    return savedOrder;
  }
}
```

**Refactored with Observer:**
```typescript
// GOOD: Observer pattern with events
interface OrderEventHandler {
  handle(event: OrderCreatedEvent): Promise<void>;
}

class OrderCreatedEvent {
  constructor(public readonly order: Order) {}
}

class EventBus {
  private handlers = new Map<string, OrderEventHandler[]>();

  subscribe(eventType: string, handler: OrderEventHandler): void {
    const existing = this.handlers.get(eventType) || [];
    this.handlers.set(eventType, [...existing, handler]);
  }

  async publish(eventType: string, event: any): Promise<void> {
    const handlers = this.handlers.get(eventType) || [];
    await Promise.all(handlers.map(h => h.handle(event)));
  }
}

// Handlers (decoupled)
class SendOrderConfirmationHandler implements OrderEventHandler {
  constructor(private emailService: EmailService) {}

  async handle(event: OrderCreatedEvent): Promise<void> {
    await this.emailService.sendOrderConfirmation(event.order);
  }
}

class UpdateInventoryHandler implements OrderEventHandler {
  constructor(private inventoryService: InventoryService) {}

  async handle(event: OrderCreatedEvent): Promise<void> {
    await this.inventoryService.updateStock(event.order.items);
  }
}

// OrderService (simplified)
class OrderService {
  constructor(private eventBus: EventBus) {}

  async createOrder(order: Order): Promise<Order> {
    const savedOrder = await this.orderRepo.save(order);
    await this.eventBus.publish('order.created', new OrderCreatedEvent(savedOrder));
    return savedOrder;
  }
}
```

---

## 4. Decorator Pattern Opportunities

### 4.1 When to Apply

Apply Decorator pattern when:
- Add behavior dynamically without subclassing
- Extend functionality of specific instances
- Compose behaviors flexibly
- Avoid class explosion from combinations

### 4.2 Detection Patterns

**Search:**
```
Grep: extends.*\{|implements.*\{|wrapper|delegate|wrap\(
```

**Look for:**
- Many subclasses adding small features
- Feature combination through inheritance
- Optional behaviors added via flags
- Wrapper classes that add functionality

### 4.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Class explosion for combinations
class Coffee {
  cost(): number { return 2.00; }
}

class CoffeeWithMilk extends Coffee {
  cost(): number { return super.cost() + 0.50; }
}

class CoffeeWithMilkAndSugar extends CoffeeWithMilk {
  cost(): number { return super.cost() + 0.20; }
}

class CoffeeWithMilkAndSugarAndWhip extends CoffeeWithMilkAndSugar {
  cost(): number { return super.cost() + 0.70; }
}
// ... explosion of combinations
```

**Refactored with Decorator:**
```typescript
// GOOD: Decorator pattern
interface Beverage {
  cost(): number;
  description(): string;
}

class Coffee implements Beverage {
  cost(): number { return 2.00; }
  description(): string { return 'Coffee'; }
}

abstract class BeverageDecorator implements Beverage {
  constructor(protected beverage: Beverage) {}
  abstract cost(): number;
  abstract description(): string;
}

class MilkDecorator extends BeverageDecorator {
  cost(): number { return this.beverage.cost() + 0.50; }
  description(): string { return `${this.beverage.description()}, Milk`; }
}

class SugarDecorator extends BeverageDecorator {
  cost(): number { return this.beverage.cost() + 0.20; }
  description(): string { return `${this.beverage.description()}, Sugar`; }
}

class WhipDecorator extends BeverageDecorator {
  cost(): number { return this.beverage.cost() + 0.70; }
  description(): string { return `${this.beverage.description()}, Whip`; }
}

// Usage - compose as needed
const order = new WhipDecorator(
  new SugarDecorator(
    new MilkDecorator(
      new Coffee()
    )
  )
);
console.log(order.description()); // "Coffee, Milk, Sugar, Whip"
console.log(order.cost()); // 3.40
```

### 4.4 TypeScript Decorators

```typescript
// Using TypeScript decorators for cross-cutting concerns
function LogExecution(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = async function(...args: any[]) {
    console.log(`Calling ${key} with`, args);
    const result = await original.apply(this, args);
    console.log(`${key} returned`, result);
    return result;
  };
  return descriptor;
}

function CacheResult(ttl: number) {
  return function(target: any, key: string, descriptor: PropertyDescriptor) {
    const original = descriptor.value;
    const cache = new Map<string, { value: any; expiry: number }>();

    descriptor.value = async function(...args: any[]) {
      const cacheKey = JSON.stringify(args);
      const cached = cache.get(cacheKey);

      if (cached && cached.expiry > Date.now()) {
        return cached.value;
      }

      const result = await original.apply(this, args);
      cache.set(cacheKey, { value: result, expiry: Date.now() + ttl });
      return result;
    };
    return descriptor;
  };
}

class UserService {
  @LogExecution
  @CacheResult(60000)
  async getUser(id: string): Promise<User> {
    return this.repo.findById(id);
  }
}
```

---

## 5. Builder Pattern Opportunities

### 5.1 When to Apply

Apply Builder pattern when:
- Complex object construction
- Many optional parameters
- Step-by-step object creation
- Immutable objects with many fields

### 5.2 Detection Patterns

**Search:**
```
Grep: new\s+\w+\([^)]{80,}\)|constructor\([^)]{80,}\)|setters\s*=|\.set\w+\(
```

**Look for:**
- Constructors with many parameters
- Objects with many setters called in sequence
- Optional parameters with defaults
- Complex configuration objects

### 5.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Constructor with many parameters
class HttpRequest {
  constructor(
    url: string,
    method: string,
    headers: Record<string, string>,
    body: any,
    timeout: number,
    retries: number,
    auth: AuthConfig | null,
    cache: CacheConfig | null,
    followRedirects: boolean,
    validateSSL: boolean,
    proxy: ProxyConfig | null,
    maxContentLength: number
  ) {
    // ...
  }
}

// Usage is confusing
const request = new HttpRequest(
  'https://api.example.com',
  'POST',
  { 'Content-Type': 'application/json' },
  { data: 'value' },
  5000,
  3,
  null,
  null,
  true,
  true,
  null,
  10000000
);
```

**Refactored with Builder:**
```typescript
// GOOD: Builder pattern
class HttpRequestBuilder {
  private url: string = '';
  private method: string = 'GET';
  private headers: Record<string, string> = {};
  private body: any = null;
  private timeout: number = 30000;
  private retries: number = 0;
  private auth: AuthConfig | null = null;
  private cache: CacheConfig | null = null;
  private followRedirects: boolean = true;
  private validateSSL: boolean = true;
  private proxy: ProxyConfig | null = null;
  private maxContentLength: number = Infinity;

  setUrl(url: string): this {
    this.url = url;
    return this;
  }

  setMethod(method: string): this {
    this.method = method;
    return this;
  }

  setHeaders(headers: Record<string, string>): this {
    this.headers = { ...this.headers, ...headers };
    return this;
  }

  setBody(body: any): this {
    this.body = body;
    return this;
  }

  setTimeout(timeout: number): this {
    this.timeout = timeout;
    return this;
  }

  setRetries(retries: number): this {
    this.retries = retries;
    return this;
  }

  withAuth(auth: AuthConfig): this {
    this.auth = auth;
    return this;
  }

  withCache(cache: CacheConfig): this {
    this.cache = cache;
    return this;
  }

  withProxy(proxy: ProxyConfig): this {
    this.proxy = proxy;
    return this;
  }

  noSSLValidation(): this {
    this.validateSSL = false;
    return this;
  }

  noRedirects(): this {
    this.followRedirects = false;
    return this;
  }

  build(): HttpRequest {
    if (!this.url) throw new Error('URL is required');
    return new HttpRequest(this);
  }
}

// Usage is clear
const request = new HttpRequestBuilder()
  .setUrl('https://api.example.com')
  .setMethod('POST')
  .setHeaders({ 'Content-Type': 'application/json' })
  .setBody({ data: 'value' })
  .setTimeout(5000)
  .setRetries(3)
  .build();
```

---

## 6. Repository Pattern Opportunities

### 6.1 When to Apply

Apply Repository pattern when:
- Data access scattered in services
- Direct database queries in business logic
- Testing requires database mocking
- Multiple data sources

### 6.2 Detection Patterns

**Search:**
```
Grep: \.query\(|\.find\(|\.save\(|\.delete\(|SELECT\s+|INSERT\s+|UPDATE\s+|DELETE\s+
Glob: **/*.service.ts, **/*.controller.ts, **/*.ts
```

**Look for:**
- SQL/query strings in services
- ORM methods called directly in business logic
- Database operations without abstraction
- Hard to test data access

### 6.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Data access in service
class OrderService {
  constructor(private db: Database) {}

  async getOrdersForCustomer(customerId: string): Promise<Order[]> {
    const results = await this.db.query(
      `SELECT o.*, oi.* FROM orders o
       JOIN order_items oi ON o.id = oi.order_id
       WHERE o.customer_id = $1
       ORDER BY o.created_at DESC`,
      [customerId]
    );
    return this.mapToOrders(results);
  }

  async createOrder(order: CreateOrderDto): Promise<Order> {
    const client = await this.db.getClient();
    try {
      await client.query('BEGIN');
      const orderResult = await client.query(
        'INSERT INTO orders (customer_id, total) VALUES ($1, $2) RETURNING *',
        [order.customerId, order.total]
      );
      // ... more SQL
      await client.query('COMMIT');
    } catch (e) {
      await client.query('ROLLBACK');
      throw e;
    }
  }
}
```

**Refactored with Repository:**
```typescript
// GOOD: Repository pattern
interface OrderRepository {
  findByCustomerId(customerId: string): Promise<Order[]>;
  findById(id: string): Promise<Order | null>;
  save(order: Order): Promise<Order>;
  delete(id: string): Promise<void>;
}

class PostgresOrderRepository implements OrderRepository {
  constructor(private db: Database) {}

  async findByCustomerId(customerId: string): Promise<Order[]> {
    const results = await this.db.query(
      `SELECT o.*, oi.* FROM orders o
       JOIN order_items oi ON o.id = oi.order_id
       WHERE o.customer_id = $1
       ORDER BY o.created_at DESC`,
      [customerId]
    );
    return this.mapToOrders(results);
  }

  async save(order: Order): Promise<Order> {
    // Implementation details hidden
  }
}

// Service is clean
class OrderService {
  constructor(private orderRepo: OrderRepository) {}

  async getOrdersForCustomer(customerId: string): Promise<Order[]> {
    return this.orderRepo.findByCustomerId(customerId);
  }

  async createOrder(dto: CreateOrderDto): Promise<Order> {
    const order = Order.create(dto);
    return this.orderRepo.save(order);
  }
}

// Easy to test with mock
class MockOrderRepository implements OrderRepository {
  private orders: Order[] = [];

  async findByCustomerId(customerId: string): Promise<Order[]> {
    return this.orders.filter(o => o.customerId === customerId);
  }

  async save(order: Order): Promise<Order> {
    this.orders.push(order);
    return order;
  }
}
```

---

## 7. Facade Pattern Opportunities

### 7.1 When to Apply

Apply Facade pattern when:
- Complex subsystem needs simple interface
- Many dependencies for common operations
- Client code interacts with multiple services
- Reduce coupling to subsystem details

### 7.2 Detection Patterns

**Search:**
```
Grep: constructor\([^)]{100,}\)|inject.*inject.*inject|@Inject|private\s+\w+Service.*private\s+\w+Service
```

**Look for:**
- Controllers with many service dependencies
- Complex orchestration logic repeated
- Clients needing to understand subsystem

### 7.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Controller knows too much
@Controller('checkout')
class CheckoutController {
  constructor(
    private cartService: CartService,
    private inventoryService: InventoryService,
    private paymentService: PaymentService,
    private shippingService: ShippingService,
    private taxService: TaxService,
    private discountService: DiscountService,
    private emailService: EmailService,
    private analyticsService: AnalyticsService
  ) {}

  @Post()
  async checkout(@Body() dto: CheckoutDto) {
    const cart = await this.cartService.getCart(dto.cartId);
    await this.inventoryService.reserveItems(cart.items);
    const tax = await this.taxService.calculate(cart, dto.address);
    const discount = await this.discountService.apply(cart, dto.coupon);
    const shipping = await this.shippingService.calculate(cart, dto.address);
    const total = cart.subtotal + tax + shipping - discount;
    const payment = await this.paymentService.charge(dto.payment, total);
    const shipment = await this.shippingService.createShipment(cart, dto.address);
    await this.emailService.sendConfirmation(dto.email, payment, shipment);
    await this.analyticsService.trackPurchase(cart, payment);
    return { orderId: payment.orderId, shipmentId: shipment.id };
  }
}
```

**Refactored with Facade:**
```typescript
// GOOD: Facade pattern
class CheckoutFacade {
  constructor(
    private cartService: CartService,
    private inventoryService: InventoryService,
    private paymentService: PaymentService,
    private shippingService: ShippingService,
    private taxService: TaxService,
    private discountService: DiscountService,
    private emailService: EmailService,
    private analyticsService: AnalyticsService
  ) {}

  async processCheckout(dto: CheckoutDto): Promise<CheckoutResult> {
    const cart = await this.prepareCart(dto);
    const totals = await this.calculateTotals(cart, dto);
    const payment = await this.processPayment(dto.payment, totals.total);
    const shipment = await this.createShipment(cart, dto.address);
    await this.sendNotifications(dto, payment, shipment);
    await this.trackAnalytics(cart, payment);

    return { orderId: payment.orderId, shipmentId: shipment.id };
  }

  private async prepareCart(dto: CheckoutDto): Promise<Cart> {
    const cart = await this.cartService.getCart(dto.cartId);
    await this.inventoryService.reserveItems(cart.items);
    return cart;
  }

  private async calculateTotals(cart: Cart, dto: CheckoutDto): Promise<Totals> {
    const [tax, discount, shipping] = await Promise.all([
      this.taxService.calculate(cart, dto.address),
      this.discountService.apply(cart, dto.coupon),
      this.shippingService.calculate(cart, dto.address),
    ]);
    return { tax, discount, shipping, total: cart.subtotal + tax + shipping - discount };
  }

  // ... other private methods
}

// Controller is simple
@Controller('checkout')
class CheckoutController {
  constructor(private checkoutFacade: CheckoutFacade) {}

  @Post()
  async checkout(@Body() dto: CheckoutDto) {
    return this.checkoutFacade.processCheckout(dto);
  }
}
```

---

## 8. Singleton Misuse Detection

### 8.1 When Singleton is Problematic

- Global mutable state
- Hidden dependencies
- Difficult to test
- Tight coupling

### 8.2 Detection Patterns

**Search:**
```
Grep: static\s+instance|getInstance\(\)|private\s+static|Singleton|\.instance\s*=
```

**Look for:**
- Static getInstance methods
- Private static instance fields
- Global state access
- Static methods accessing instance state

### 8.3 Anti-Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Classic singleton with problems
class ConfigurationManager {
  private static instance: ConfigurationManager;
  private config: Record<string, any> = {};

  private constructor() {
    this.loadConfig();
  }

  static getInstance(): ConfigurationManager {
    if (!ConfigurationManager.instance) {
      ConfigurationManager.instance = new ConfigurationManager();
    }
    return ConfigurationManager.instance;
  }

  get(key: string): any {
    return this.config[key];
  }

  set(key: string, value: any): void {
    this.config[key] = value; // Global mutable state!
  }
}

// Usage scattered everywhere
const dbHost = ConfigurationManager.getInstance().get('DB_HOST');
```

**Refactored with DI:**
```typescript
// GOOD: Dependency injection
interface ConfigService {
  get<T>(key: string): T;
}

class EnvironmentConfigService implements ConfigService {
  private config: Record<string, any>;

  constructor(envPath?: string) {
    this.config = this.loadConfig(envPath);
  }

  get<T>(key: string): T {
    return this.config[key];
  }
}

// Register as singleton in DI container (immutable after construction)
@Module({
  providers: [
    {
      provide: 'ConfigService',
      useFactory: () => new EnvironmentConfigService(),
    },
  ],
  exports: ['ConfigService'],
})
class ConfigModule {}

// Inject where needed
class DatabaseService {
  constructor(@Inject('ConfigService') private config: ConfigService) {}

  connect() {
    const host = this.config.get<string>('DB_HOST');
    // ...
  }
}
```

---

## 9. Command Pattern Opportunities

### 9.1 When to Apply

Apply Command pattern when:
- Operations need to be queued
- Operations need to be undoable
- Operations need to be logged
- Decouple invoker from action

### 9.2 Detection Patterns

**Search:**
```
Grep: execute|undo|redo|action|command|dispatch|handle
```

**Look for:**
- Direct method calls that could be queued
- Operations that could be undone
- Audit logging requirements
- Complex transaction rollback

### 9.3 Pattern Indicators

**Vulnerable pattern:**
```typescript
// BAD: Direct operations without history
class DocumentEditor {
  private content: string = '';

  insertText(position: number, text: string): void {
    this.content =
      this.content.slice(0, position) + text + this.content.slice(position);
  }

  deleteText(start: number, end: number): void {
    this.content = this.content.slice(0, start) + this.content.slice(end);
  }

  // No undo capability!
}
```

**Refactored with Command:**
```typescript
// GOOD: Command pattern with undo
interface Command {
  execute(): void;
  undo(): void;
}

class InsertTextCommand implements Command {
  constructor(
    private editor: DocumentEditor,
    private position: number,
    private text: string
  ) {}

  execute(): void {
    this.editor.insertTextAt(this.position, this.text);
  }

  undo(): void {
    this.editor.deleteTextRange(this.position, this.position + this.text.length);
  }
}

class DeleteTextCommand implements Command {
  private deletedText: string = '';

  constructor(
    private editor: DocumentEditor,
    private start: number,
    private end: number
  ) {}

  execute(): void {
    this.deletedText = this.editor.getTextRange(this.start, this.end);
    this.editor.deleteTextRange(this.start, this.end);
  }

  undo(): void {
    this.editor.insertTextAt(this.start, this.deletedText);
  }
}

class CommandHistory {
  private history: Command[] = [];
  private position: number = -1;

  execute(command: Command): void {
    // Remove any commands after current position (for redo)
    this.history = this.history.slice(0, this.position + 1);
    command.execute();
    this.history.push(command);
    this.position++;
  }

  undo(): void {
    if (this.position >= 0) {
      this.history[this.position].undo();
      this.position--;
    }
  }

  redo(): void {
    if (this.position < this.history.length - 1) {
      this.position++;
      this.history[this.position].execute();
    }
  }
}
```

---

## 10. Language-Specific Patterns

### 10.1 Python Patterns

**Search:**
```
Glob: **/*.py
Grep: class\s+\w+|def\s+\w+|@\w+|__init__|__new__
```

**Python-specific opportunities:**
- Mixin classes for behavior composition
- Context managers for resource handling
- Decorators for cross-cutting concerns
- ABC for interfaces

### 10.2 Go Patterns

**Search:**
```
Glob: **/*.go
Grep: interface\s+\w+|struct\s+\w+|func\s+\(\w+
```

**Go-specific opportunities:**
- Interface segregation
- Functional options pattern
- Middleware chains

### 10.3 Java Patterns

**Search:**
```
Glob: **/*.java
Grep: interface\s+\w+|abstract\s+class|implements|extends
```

### 10.4 PHP Patterns

**Search:**
```
Glob: **/*.php
Grep: interface\s+\w+|abstract\s+class|implements|extends|trait\s+\w+
```

---

## 11. Severity Classification

### Critical
- Singleton with global mutable state
- God object needing Facade
- Missing Repository pattern in data-heavy code
- Massive switch statements (>10 cases)

### High
- Clear Strategy pattern opportunity (>5 if-else for type)
- Factory pattern needed (object creation in >3 places)
- Observer needed for tight coupling
- Missing Builder for complex construction

### Medium
- Decorator opportunity for behavior composition
- Command pattern for undo/history
- Adapter needed for interface compatibility
- Facade for subsystem simplification

### Low
- Minor pattern opportunities
- Optional pattern improvements
- Design preferences

---

## 12. Output Format

For each finding:

```
FINDING: [REF03] Pattern Opportunity - [Pattern Name]
PRIORITY: Critical|High|Medium|Low
EFFORT: XS|S|M|L|XL
FILE: path/to/file.ts:lineNumber
PATTERN_TYPE: Factory|Strategy|Observer|Decorator|Builder|Repository|Facade|Command
DESCRIPTION: Why this pattern would help
CURRENT_ISSUES: Problems with current approach
CODE:
```[language]
// Current problematic code
```
SUGGESTION: How to apply the pattern
REFACTORED:
```[language]
// Code with pattern applied
```
BENEFITS: Testability, maintainability, extensibility improvements
```

---

## 13. Checklist Summary

### Creation Patterns
- [ ] Complex creation logic uses Factory
- [ ] Many constructor params uses Builder
- [ ] No problematic Singletons

### Behavioral Patterns
- [ ] Algorithm variations use Strategy
- [ ] Type switches replaced with polymorphism
- [ ] Events use Observer/EventBus
- [ ] Undoable operations use Command

### Structural Patterns
- [ ] Behavior composition uses Decorator
- [ ] Data access uses Repository
- [ ] Complex subsystems use Facade
- [ ] Interface adaptation uses Adapter
