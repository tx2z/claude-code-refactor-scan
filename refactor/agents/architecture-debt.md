---
description: "[Internal] Architecture debt agent - use /refactor-scan instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Architecture Debt Agent (REF06)

Scan for architectural issues and technical debt:
- **Circular Dependencies** - Modules depending on each other
- **God Objects/Classes** - Classes doing too much
- **Anemic Domain Models** - Data without behavior
- **Layer Violations** - Skipping architectural layers
- **Missing Abstractions** - No interfaces for dependencies
- **Tight Coupling** - Hard dependencies on implementations
- **Hard-to-Test Code** - Untestable designs
- **Missing Dependency Injection** - Direct instantiation

---

## 1. Circular Dependencies

Modules or packages that depend on each other, creating cycles.

### 1.1 Detection Patterns

**Search for import cycles:**
```
Grep: import.*from\s+['"]\.\.?/|require\s*\(\s*['"]\.\.?/|from\s+\.\w+\s+import
Glob: **/*.ts, **/*.js, **/*.py, **/*.go
```

**Analysis steps:**
1. Build import graph
2. Detect cycles using DFS
3. Report all cycles found

### 1.2 Common Cycle Patterns

**Pattern: Direct Cycle**
```
A imports B
B imports A
```

**Pattern: Indirect Cycle**
```
A imports B
B imports C
C imports A
```

**Pattern: Barrel File Cycles**
```typescript
// index.ts (barrel file)
export * from './moduleA';
export * from './moduleB';

// moduleA.ts
import { something } from './index'; // Cycle through barrel!
```

### 1.3 Examples

**Vulnerable pattern:**
```typescript
// user.service.ts
import { OrderService } from './order.service';

export class UserService {
  constructor(private orderService: OrderService) {}

  async getUserWithOrders(userId: string) {
    const user = await this.findById(userId);
    const orders = await this.orderService.findByUserId(userId);
    return { ...user, orders };
  }
}

// order.service.ts
import { UserService } from './user.service'; // CYCLE!

export class OrderService {
  constructor(private userService: UserService) {}

  async getOrderWithUser(orderId: string) {
    const order = await this.findById(orderId);
    const user = await this.userService.findById(order.userId);
    return { ...order, user };
  }
}
```

**Refactored:**
```typescript
// Option 1: Extract shared functionality
// user-order.service.ts
export class UserOrderService {
  constructor(
    private userRepo: UserRepository,
    private orderRepo: OrderRepository
  ) {}

  async getUserWithOrders(userId: string) {
    const [user, orders] = await Promise.all([
      this.userRepo.findById(userId),
      this.orderRepo.findByUserId(userId),
    ]);
    return { ...user, orders };
  }

  async getOrderWithUser(orderId: string) {
    const order = await this.orderRepo.findById(orderId);
    const user = await this.userRepo.findById(order.userId);
    return { ...order, user };
  }
}

// Option 2: Use events/mediator
// user.service.ts
export class UserService {
  async getUserWithOrders(userId: string) {
    const user = await this.findById(userId);
    // Let OrderService handle order fetching via event or direct repo call
    return user;
  }
}

// Option 3: Dependency inversion
// user.service.ts
interface OrderFetcher {
  findByUserId(userId: string): Promise<Order[]>;
}

export class UserService {
  constructor(private orderFetcher: OrderFetcher) {}
  // No direct dependency on OrderService
}
```

### 1.4 Cycle Resolution Strategies

| Strategy | When to Use |
|----------|-------------|
| Extract shared code | Both modules use common functionality |
| Dependency Inversion | Introduce interface to break dependency |
| Event-based communication | Loose coupling needed |
| Merge modules | Modules are too closely related |
| Move functionality | One module should own the logic |

---

## 2. God Objects/Classes

Classes that know too much or do too much.

### 2.1 Detection Patterns

**Search for large classes:**
```
Grep: class\s+\w+|export\s+class|public\s+class
```

**Metrics to check:**
- Lines of code > 500
- Methods > 20
- Dependencies > 10
- Responsibilities > 1

### 2.2 God Object Indicators

- "Manager", "Controller", "Processor", "Handler", "Util" in name
- Many unrelated methods
- Many dependencies
- Changed for multiple reasons
- Hard to name concisely

### 2.3 Examples

**Vulnerable pattern:**
```typescript
// GOD CLASS: Does everything user-related
export class UserManager {
  // 20+ dependencies
  constructor(
    private db: Database,
    private cache: Cache,
    private emailService: EmailService,
    private smsService: SMSService,
    private pushService: PushService,
    private paymentService: PaymentService,
    private analyticsService: AnalyticsService,
    private auditService: AuditService,
    private fileService: FileService,
    private config: Config,
    // ... more
  ) {}

  // User CRUD
  createUser(data: CreateUserDto): Promise<User> { /* ... */ }
  updateUser(id: string, data: UpdateUserDto): Promise<User> { /* ... */ }
  deleteUser(id: string): Promise<void> { /* ... */ }
  findUserById(id: string): Promise<User> { /* ... */ }
  findAllUsers(query: QueryDto): Promise<User[]> { /* ... */ }

  // Authentication
  login(credentials: LoginDto): Promise<Token> { /* ... */ }
  logout(userId: string): Promise<void> { /* ... */ }
  refreshToken(token: string): Promise<Token> { /* ... */ }
  resetPassword(email: string): Promise<void> { /* ... */ }
  verifyEmail(token: string): Promise<void> { /* ... */ }

  // Profile management
  updateProfile(userId: string, profile: ProfileDto): Promise<Profile> { /* ... */ }
  uploadAvatar(userId: string, file: File): Promise<string> { /* ... */ }
  updatePreferences(userId: string, prefs: PreferencesDto): Promise<void> { /* ... */ }

  // Notifications
  sendWelcomeEmail(user: User): Promise<void> { /* ... */ }
  sendPasswordResetEmail(user: User): Promise<void> { /* ... */ }
  sendNotification(userId: string, notification: NotificationDto): Promise<void> { /* ... */ }

  // Payment
  addPaymentMethod(userId: string, method: PaymentMethodDto): Promise<void> { /* ... */ }
  processSubscription(userId: string): Promise<void> { /* ... */ }
  cancelSubscription(userId: string): Promise<void> { /* ... */ }

  // Analytics
  trackUserActivity(userId: string, activity: ActivityDto): Promise<void> { /* ... */ }
  getUserAnalytics(userId: string): Promise<Analytics> { /* ... */ }

  // ... 50+ more methods
}
```

**Refactored:**
```typescript
// GOOD: Separated concerns

// User CRUD only
export class UserService {
  constructor(private userRepo: UserRepository) {}

  create(data: CreateUserDto): Promise<User> { /* ... */ }
  update(id: string, data: UpdateUserDto): Promise<User> { /* ... */ }
  delete(id: string): Promise<void> { /* ... */ }
  findById(id: string): Promise<User> { /* ... */ }
  findAll(query: QueryDto): Promise<User[]> { /* ... */ }
}

// Authentication only
export class AuthService {
  constructor(
    private userService: UserService,
    private tokenService: TokenService,
    private passwordService: PasswordService
  ) {}

  login(credentials: LoginDto): Promise<Token> { /* ... */ }
  logout(userId: string): Promise<void> { /* ... */ }
  refreshToken(token: string): Promise<Token> { /* ... */ }
}

// Profile management only
export class ProfileService {
  constructor(
    private profileRepo: ProfileRepository,
    private fileService: FileService
  ) {}

  update(userId: string, profile: ProfileDto): Promise<Profile> { /* ... */ }
  uploadAvatar(userId: string, file: File): Promise<string> { /* ... */ }
}

// Notifications only
export class NotificationService {
  constructor(
    private emailService: EmailService,
    private smsService: SMSService,
    private pushService: PushService
  ) {}

  sendWelcome(user: User): Promise<void> { /* ... */ }
  sendPasswordReset(user: User): Promise<void> { /* ... */ }
}

// Subscriptions only
export class SubscriptionService {
  constructor(private paymentService: PaymentService) {}

  process(userId: string): Promise<void> { /* ... */ }
  cancel(userId: string): Promise<void> { /* ... */ }
}
```

---

## 3. Anemic Domain Models

Domain objects that are just data containers without behavior.

### 3.1 Detection Patterns

**Search:**
```
Grep: class\s+\w+\s*\{[^}]*\}|interface\s+\w+\s*\{|get\s+\w+\(\)|set\s+\w+\(
```

**Look for:**
- Classes with only getters/setters
- No methods besides accessors
- All logic in services
- Transaction Script pattern

### 3.2 Examples

**Vulnerable pattern:**
```typescript
// ANEMIC: Just data, no behavior
class Order {
  id: string;
  items: OrderItem[];
  status: OrderStatus;
  total: number;
  customerId: string;
  createdAt: Date;
}

// All logic in service
class OrderService {
  calculateTotal(order: Order): number {
    return order.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  }

  canBeCancelled(order: Order): boolean {
    return order.status === OrderStatus.PENDING
      && new Date().getTime() - order.createdAt.getTime() < 3600000;
  }

  cancel(order: Order): void {
    if (!this.canBeCancelled(order)) {
      throw new Error('Cannot cancel order');
    }
    order.status = OrderStatus.CANCELLED;
  }

  addItem(order: Order, item: OrderItem): void {
    order.items.push(item);
    order.total = this.calculateTotal(order);
  }

  removeItem(order: Order, itemId: string): void {
    order.items = order.items.filter(i => i.id !== itemId);
    order.total = this.calculateTotal(order);
  }
}
```

**Refactored:**
```typescript
// RICH DOMAIN MODEL: Behavior with data
class Order {
  private _items: OrderItem[] = [];
  private _status: OrderStatus = OrderStatus.PENDING;

  constructor(
    public readonly id: string,
    public readonly customerId: string,
    public readonly createdAt: Date = new Date()
  ) {}

  get items(): readonly OrderItem[] {
    return this._items;
  }

  get status(): OrderStatus {
    return this._status;
  }

  get total(): number {
    return this._items.reduce(
      (sum, item) => sum + item.price * item.quantity,
      0
    );
  }

  addItem(product: Product, quantity: number): void {
    this.assertModifiable();
    const existing = this._items.find(i => i.productId === product.id);
    if (existing) {
      existing.increaseQuantity(quantity);
    } else {
      this._items.push(new OrderItem(product, quantity));
    }
  }

  removeItem(productId: string): void {
    this.assertModifiable();
    this._items = this._items.filter(i => i.productId !== productId);
  }

  cancel(): void {
    if (!this.canBeCancelled()) {
      throw new OrderCancellationError('Cannot cancel order');
    }
    this._status = OrderStatus.CANCELLED;
    this.recordEvent(new OrderCancelledEvent(this));
  }

  private canBeCancelled(): boolean {
    return this._status === OrderStatus.PENDING
      && this.ageInHours() < 1;
  }

  private ageInHours(): number {
    return (Date.now() - this.createdAt.getTime()) / 3600000;
  }

  private assertModifiable(): void {
    if (this._status !== OrderStatus.PENDING) {
      throw new OrderModificationError('Order cannot be modified');
    }
  }
}

// Service is thin - orchestration only
class OrderService {
  constructor(
    private orderRepo: OrderRepository,
    private productRepo: ProductRepository,
    private eventBus: EventBus
  ) {}

  async addItemToOrder(orderId: string, productId: string, qty: number): Promise<void> {
    const order = await this.orderRepo.findById(orderId);
    const product = await this.productRepo.findById(productId);

    order.addItem(product, qty); // Domain logic in entity

    await this.orderRepo.save(order);
  }

  async cancelOrder(orderId: string): Promise<void> {
    const order = await this.orderRepo.findById(orderId);
    order.cancel(); // Domain logic in entity
    await this.orderRepo.save(order);
    await this.eventBus.publish(order.popEvents());
  }
}
```

---

## 4. Layer Violations

Skipping architectural layers or wrong direction of dependencies.

### 4.1 Detection Patterns

**For Clean Architecture / Hexagonal:**
```
Domain should NOT import from:
- Infrastructure
- Application
- Frameworks

Application should NOT import from:
- Infrastructure
- Frameworks (except DI)

Infrastructure CAN import from:
- Domain
- Application
```

**Search:**
```
Grep: import.*infrastructure|import.*database|import.*http|import.*express|import.*prisma
Glob: **/domain/**/*.ts, **/entities/**/*.ts, **/core/**/*.ts
```

### 4.2 Examples

**Vulnerable pattern:**
```typescript
// domain/entities/user.entity.ts
// BAD: Domain imports from infrastructure!
import { PrismaClient } from '@prisma/client';
import { sendEmail } from '../../infrastructure/email/sendgrid';

export class User {
  constructor(private prisma: PrismaClient) {}

  async save(): Promise<void> {
    await this.prisma.user.upsert({...});
    await sendEmail(this.email, 'Welcome!');
  }
}
```

**Refactored:**
```typescript
// domain/entities/user.entity.ts
// GOOD: Domain has no external dependencies
export class User {
  constructor(
    public readonly id: UserId,
    public readonly email: Email,
    public name: string
  ) {}

  changeName(newName: string): void {
    if (newName.length < 2) {
      throw new DomainError('Name too short');
    }
    this.name = newName;
  }
}

// domain/repositories/user.repository.ts
// GOOD: Port (interface) in domain
export interface UserRepository {
  save(user: User): Promise<void>;
  findById(id: UserId): Promise<User | null>;
}

// infrastructure/persistence/prisma-user.repository.ts
// GOOD: Adapter in infrastructure
import { PrismaClient } from '@prisma/client';
import { UserRepository } from '../../domain/repositories/user.repository';
import { User } from '../../domain/entities/user.entity';

export class PrismaUserRepository implements UserRepository {
  constructor(private prisma: PrismaClient) {}

  async save(user: User): Promise<void> {
    await this.prisma.user.upsert({
      where: { id: user.id.value },
      create: { id: user.id.value, email: user.email.value, name: user.name },
      update: { email: user.email.value, name: user.name },
    });
  }
}
```

### 4.3 Layer Dependency Rules

```
┌─────────────────────────────────────────────┐
│           Presentation Layer                 │
│    (Controllers, Views, CLI handlers)        │
│                    ↓                         │
├─────────────────────────────────────────────┤
│           Application Layer                  │
│    (Use Cases, Application Services)         │
│                    ↓                         │
├─────────────────────────────────────────────┤
│             Domain Layer                     │
│    (Entities, Value Objects, Domain Services)│
│              ↑ (no deps)                     │
├─────────────────────────────────────────────┤
│          Infrastructure Layer                │
│    (DB, APIs, File System, Email)            │
│         (implements domain ports)            │
└─────────────────────────────────────────────┘
```

---

## 5. Missing Abstractions

Code depending on implementations instead of abstractions.

### 5.1 Detection Patterns

**Search:**
```
Grep: new\s+\w+Service|new\s+\w+Repository|new\s+\w+Client|private\s+\w+:\s+\w+(Service|Repository|Client)(?!\s+interface)
```

**Look for:**
- Direct instantiation of services
- Concrete class dependencies
- No interfaces for external services
- Hard to mock in tests

### 5.2 Examples

**Vulnerable pattern:**
```typescript
// BAD: Depends on concrete implementations
export class OrderService {
  private emailClient = new SendGridClient(process.env.SENDGRID_KEY);
  private paymentProcessor = new StripeProcessor(process.env.STRIPE_KEY);
  private database = new PostgresDatabase(process.env.DATABASE_URL);

  async createOrder(dto: CreateOrderDto): Promise<Order> {
    const order = await this.database.orders.create(dto);
    await this.paymentProcessor.charge(dto.amount);
    await this.emailClient.send(dto.email, 'Order confirmed');
    return order;
  }
}

// Testing is difficult - must mock globals or use real services
```

**Refactored:**
```typescript
// GOOD: Depends on abstractions
interface EmailSender {
  send(to: string, subject: string, body: string): Promise<void>;
}

interface PaymentProcessor {
  charge(amount: Money, source: PaymentSource): Promise<PaymentResult>;
}

interface OrderRepository {
  create(data: CreateOrderData): Promise<Order>;
  findById(id: string): Promise<Order | null>;
}

export class OrderService {
  constructor(
    private readonly emailSender: EmailSender,
    private readonly paymentProcessor: PaymentProcessor,
    private readonly orderRepository: OrderRepository
  ) {}

  async createOrder(dto: CreateOrderDto): Promise<Order> {
    const order = await this.orderRepository.create(dto);
    await this.paymentProcessor.charge(dto.amount, dto.paymentSource);
    await this.emailSender.send(dto.email, 'Order confirmed', order.summary);
    return order;
  }
}

// Easy to test with mocks
describe('OrderService', () => {
  it('should create order and send email', async () => {
    const mockEmailSender = { send: jest.fn() };
    const mockPaymentProcessor = { charge: jest.fn().mockResolvedValue({ success: true }) };
    const mockOrderRepo = { create: jest.fn().mockResolvedValue(mockOrder) };

    const service = new OrderService(mockEmailSender, mockPaymentProcessor, mockOrderRepo);
    await service.createOrder(dto);

    expect(mockEmailSender.send).toHaveBeenCalled();
  });
});
```

---

## 6. Tight Coupling

Components that are too dependent on each other.

### 6.1 Detection Patterns

**Search:**
```
Grep: import\s+\{[^}]{100,}\}|from\s+['"][^'"]+['"];\s*import|constructor\([^)]{200,}\)
```

**Coupling indicators:**
- Many imports from same module
- Long constructor parameter lists
- Changes ripple across many files
- Can't test in isolation

### 6.2 Examples

**Vulnerable pattern:**
```typescript
// TIGHT COUPLING: Direct dependency on everything
import { Database } from '../database/postgres';
import { Cache } from '../cache/redis';
import { Logger } from '../logging/winston';
import { Metrics } from '../metrics/prometheus';
import { Config } from '../config';
import { UserValidator } from '../validators/user.validator';
import { EmailTemplate } from '../templates/email.template';
import { AuditLog } from '../audit/audit-log';
import { RateLimiter } from '../security/rate-limiter';

export class UserService {
  private db = new Database();
  private cache = new Cache();
  private logger = new Logger();
  private metrics = new Metrics();
  private config = new Config();
  private validator = new UserValidator();
  private emailTemplate = new EmailTemplate();
  private auditLog = new AuditLog();
  private rateLimiter = new RateLimiter();

  // Tightly coupled to 9 concrete implementations!
}
```

**Refactored:**
```typescript
// LOOSE COUPLING: Dependency injection with interfaces

// Interfaces define contracts
interface UserRepository {
  save(user: User): Promise<void>;
  findById(id: string): Promise<User | null>;
}

interface NotificationService {
  notifyUserCreated(user: User): Promise<void>;
}

// Service depends on abstractions
export class UserService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly notificationService: NotificationService
  ) {}

  async createUser(data: CreateUserData): Promise<User> {
    const user = User.create(data);
    await this.userRepository.save(user);
    await this.notificationService.notifyUserCreated(user);
    return user;
  }
}

// Cross-cutting concerns handled by decorators/middleware
@Logged()
@Cached({ ttl: 300 })
@RateLimited({ requests: 100, window: 60 })
async createUser(data: CreateUserData): Promise<User> {
  // Clean business logic only
}
```

### 6.3 Coupling Metrics

| Metric | Threshold | Action |
|--------|-----------|--------|
| Afferent Coupling (Ca) | > 20 | Too many dependents |
| Efferent Coupling (Ce) | > 10 | Depends on too much |
| Instability (Ce/(Ca+Ce)) | ~0.5 | Balance needed |

---

## 7. Hard-to-Test Code

Code designs that make testing difficult or impossible.

### 7.1 Detection Patterns

**Search:**
```
Grep: new\s+Date\(\)|Date\.now\(\)|Math\.random\(\)|process\.env\.|global\.|window\.|document\.|localStorage\.|fetch\(
```

**Testing obstacles:**
- Static method calls
- Direct instantiation
- Global state access
- Hardcoded external calls
- Singletons

### 7.2 Examples

**Vulnerable pattern:**
```typescript
// HARD TO TEST: Many testing obstacles
export class ReportGenerator {
  generate(): Report {
    // Hardcoded current date
    const date = new Date();

    // Direct database access
    const data = Database.getInstance().query('SELECT * FROM reports');

    // Random ID generation
    const reportId = `RPT-${Math.random().toString(36).substr(2, 9)}`;

    // Direct file system access
    const template = fs.readFileSync('./templates/report.html', 'utf-8');

    // Hardcoded external API call
    const rates = await fetch('https://api.rates.com/latest').then(r => r.json());

    // Global state access
    const userPrefs = globalThis.userPreferences;

    return new Report(reportId, date, data, rates, userPrefs);
  }
}
```

**Refactored:**
```typescript
// TESTABLE: All dependencies injectable
interface Clock {
  now(): Date;
}

interface IdGenerator {
  generate(): string;
}

interface ReportRepository {
  findAll(): Promise<ReportData[]>;
}

interface RatesService {
  getLatest(): Promise<ExchangeRates>;
}

interface TemplateLoader {
  load(name: string): Promise<string>;
}

interface UserPreferences {
  getForCurrentUser(): Promise<Preferences>;
}

export class ReportGenerator {
  constructor(
    private readonly clock: Clock,
    private readonly idGenerator: IdGenerator,
    private readonly reportRepository: ReportRepository,
    private readonly ratesService: RatesService,
    private readonly templateLoader: TemplateLoader,
    private readonly userPreferences: UserPreferences
  ) {}

  async generate(): Promise<Report> {
    const [data, rates, template, prefs] = await Promise.all([
      this.reportRepository.findAll(),
      this.ratesService.getLatest(),
      this.templateLoader.load('report'),
      this.userPreferences.getForCurrentUser(),
    ]);

    return new Report(
      this.idGenerator.generate(),
      this.clock.now(),
      data,
      rates,
      prefs
    );
  }
}

// Easy to test with mocks
describe('ReportGenerator', () => {
  it('generates report with current date', async () => {
    const fixedDate = new Date('2024-01-15');
    const mockClock = { now: () => fixedDate };
    const mockIdGenerator = { generate: () => 'RPT-12345' };
    // ... other mocks

    const generator = new ReportGenerator(
      mockClock,
      mockIdGenerator,
      mockReportRepo,
      mockRatesService,
      mockTemplateLoader,
      mockUserPrefs
    );

    const report = await generator.generate();

    expect(report.date).toEqual(fixedDate);
    expect(report.id).toBe('RPT-12345');
  });
});
```

---

## 8. Missing Dependency Injection

Direct instantiation instead of dependency injection.

### 8.1 Detection Patterns

**Search:**
```
Grep: new\s+\w+(Service|Repository|Client|Handler|Processor|Manager|Factory)\s*\(|=\s+new\s+\w+\([^)]*\)
```

**Look for:**
- `new ServiceName()` in business code
- Factory methods that hardcode dependencies
- Static instance access

### 8.2 Examples

**Vulnerable pattern:**
```typescript
// NO DI: Hardcoded instantiation
export class OrderController {
  private orderService: OrderService;
  private paymentService: PaymentService;
  private emailService: EmailService;

  constructor() {
    // Direct instantiation - can't inject mocks
    this.orderService = new OrderService(
      new OrderRepository(new Database()),
      new InventoryService(new InventoryRepository(new Database())),
      new PricingService(new PricingRepository(new Database()))
    );
    this.paymentService = new PaymentService(
      new StripeClient(process.env.STRIPE_KEY)
    );
    this.emailService = new EmailService(
      new SendGridClient(process.env.SENDGRID_KEY)
    );
  }

  async createOrder(req: Request, res: Response): Promise<void> {
    // Uses hardcoded services
    const order = await this.orderService.create(req.body);
    await this.paymentService.charge(order.total);
    await this.emailService.sendConfirmation(order);
    res.json(order);
  }
}
```

**Refactored:**
```typescript
// WITH DI: All dependencies injected
@Controller('orders')
export class OrderController {
  constructor(
    private readonly orderService: OrderService,
    private readonly paymentService: PaymentService,
    private readonly emailService: EmailService
  ) {}

  @Post()
  async createOrder(@Body() dto: CreateOrderDto): Promise<Order> {
    const order = await this.orderService.create(dto);
    await this.paymentService.charge(order.total);
    await this.emailService.sendConfirmation(order);
    return order;
  }
}

// Module wires up dependencies
@Module({
  providers: [
    OrderService,
    PaymentService,
    EmailService,
    {
      provide: 'OrderRepository',
      useClass: PrismaOrderRepository,
    },
    {
      provide: 'PaymentClient',
      useFactory: (config: ConfigService) =>
        new StripeClient(config.get('STRIPE_KEY')),
      inject: [ConfigService],
    },
  ],
  controllers: [OrderController],
})
export class OrderModule {}
```

### 8.3 DI Container Benefits

| Aspect | Without DI | With DI |
|--------|------------|---------|
| Testing | Difficult, needs mocks | Easy, inject test doubles |
| Configuration | Hardcoded | Configurable per environment |
| Replacement | Code changes | Configuration changes |
| Lifetime management | Manual | Container handles |
| Cross-cutting | Manual wiring | Decorators/interceptors |

---

## 9. Cross-Cutting Concerns Scattered

Logging, caching, security checks scattered throughout code.

### 9.1 Detection Patterns

**Search:**
```
Grep: logger\.\w+|console\.log|\.log\(|cache\.get|cache\.set|@Auth|checkAuth|validateToken
```

**Look for:**
- Logging in every method
- Cache logic in business code
- Auth checks in controllers
- Error handling everywhere

### 9.2 Examples

**Vulnerable pattern:**
```typescript
// SCATTERED: Cross-cutting concerns everywhere
export class ProductService {
  async getProduct(id: string): Promise<Product> {
    // Logging
    this.logger.info(`Getting product ${id}`);

    // Caching check
    const cached = await this.cache.get(`product:${id}`);
    if (cached) {
      this.logger.debug(`Cache hit for product ${id}`);
      return cached;
    }

    // Auth check
    if (!this.authContext.hasPermission('product:read')) {
      this.logger.warn(`Unauthorized access attempt for product ${id}`);
      throw new UnauthorizedException();
    }

    // Actual business logic
    const product = await this.productRepo.findById(id);
    if (!product) {
      this.logger.warn(`Product ${id} not found`);
      throw new NotFoundException();
    }

    // Caching set
    await this.cache.set(`product:${id}`, product, 300);

    // Metrics
    this.metrics.increment('product.fetched');

    this.logger.info(`Product ${id} retrieved successfully`);
    return product;
  }
}
```

**Refactored:**
```typescript
// CENTRALIZED: Cross-cutting concerns in decorators/middleware
export class ProductService {
  @Logged()
  @Cached({ key: (id) => `product:${id}`, ttl: 300 })
  @RequirePermission('product:read')
  @Metered('product.fetched')
  async getProduct(id: string): Promise<Product> {
    // Pure business logic only
    const product = await this.productRepo.findById(id);
    if (!product) {
      throw new NotFoundException(`Product ${id} not found`);
    }
    return product;
  }
}

// Decorator implementations
function Logged() {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    const original = descriptor.value;
    descriptor.value = async function (...args: any[]) {
      const logger = this.logger || console;
      logger.info(`${key} called with`, args);
      try {
        const result = await original.apply(this, args);
        logger.info(`${key} completed successfully`);
        return result;
      } catch (error) {
        logger.error(`${key} failed`, error);
        throw error;
      }
    };
    return descriptor;
  };
}

function Cached(options: CacheOptions) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    const original = descriptor.value;
    descriptor.value = async function (...args: any[]) {
      const cacheKey = options.key(...args);
      const cached = await this.cache.get(cacheKey);
      if (cached) return cached;

      const result = await original.apply(this, args);
      await this.cache.set(cacheKey, result, options.ttl);
      return result;
    };
    return descriptor;
  };
}
```

---

## 10. Severity Classification

### Critical
- Circular dependencies causing build failures
- Layer violations in domain (imports infrastructure)
- God classes > 1000 lines, > 30 methods
- Completely anemic domain (100% logic in services)

### High
- Indirect circular dependencies
- Missing repository abstractions
- Hard-to-test external calls (fetch, Date.now)
- Tight coupling (> 10 direct dependencies)

### Medium
- Cross-cutting concerns scattered
- Missing DI for some services
- Partial anemic models
- Minor layer violations

### Low
- Could benefit from more abstractions
- Some hardcoded instantiation
- Minor coupling issues

---

## 11. Output Format

For each finding:

```
FINDING: [REF06] Architecture Debt - [Issue Type]
PRIORITY: Critical|High|Medium|Low
EFFORT: XS|S|M|L|XL
FILE: path/to/file.ts:lineNumber
DEBT_TYPE: CircularDependency|GodClass|AnemicModel|LayerViolation|MissingAbstraction|TightCoupling|UntestableCode|MissingDI
DESCRIPTION: What the architectural issue is
CURRENT_STATE: How the code currently works
AFFECTED_FILES: List of files involved
CODE:
```[language]
// Problematic code
```
SUGGESTION: How to resolve the debt
REFACTORED:
```[language]
// Improved architecture
```
IMPACT: Testability, maintainability, scalability benefits
MIGRATION_STEPS:
1. First step
2. Second step
3. ...
```

---

## 12. Checklist Summary

### Dependency Management
- [ ] No circular dependencies
- [ ] Dependencies flow inward (domain has no deps)
- [ ] Interfaces for external dependencies
- [ ] Dependency injection used consistently

### Class Design
- [ ] No god classes (< 500 lines, < 20 methods)
- [ ] Single responsibility per class
- [ ] Domain objects have behavior
- [ ] Proper encapsulation

### Architecture Layers
- [ ] Clear layer separation
- [ ] No layer violations
- [ ] Proper abstractions between layers
- [ ] Cross-cutting concerns centralized

### Testability
- [ ] No direct instantiation of dependencies
- [ ] No global state access
- [ ] No hardcoded external calls
- [ ] All dependencies injectable
