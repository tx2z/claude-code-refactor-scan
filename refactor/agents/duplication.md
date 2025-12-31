---
description: "[Internal] Duplication detection agent - use /refactor-scan instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Duplication Detection Agent (REF02)

Scan for code duplication issues that violate the DRY (Don't Repeat Yourself) principle:
- **Clone Blocks** - Copy-pasted code blocks (>10 lines similar)
- **Logic Duplication** - Same logic with minor variations
- **Pattern Repetition** - Repeated patterns across files
- **Constant Duplication** - Duplicate magic numbers and strings
- **Config Duplication** - Repeated configuration values
- **Test Setup Duplication** - Similar test arrangements
- **Error Handling Duplication** - Repeated try-catch patterns

---

## 1. Copy-Paste Code Blocks

### 1.1 Detection Strategy

**Step 1: Identify repeated sequences**

Search for functions/methods with similar signatures:
```
Grep: function\s+\w+|async\s+function|=>\s*\{|def\s+\w+|func\s+\w+|public\s+\w+\s*\(
Glob: **/*.ts, **/*.js, **/*.py, **/*.go, **/*.java, **/*.php, **/*.cs
```

**Step 2: Look for structural similarity**

Compare:
- Same variable patterns
- Same control flow structure
- Same API calls
- Same error handling

### 1.2 Clone Types

| Type | Description | Detection Method |
|------|-------------|------------------|
| Type 1 | Exact clones | Identical code, different location |
| Type 2 | Renamed clones | Same structure, different identifiers |
| Type 3 | Modified clones | Similar structure, some changes |
| Type 4 | Semantic clones | Same logic, different implementation |

### 1.3 Thresholds

| Clone Size | Action |
|------------|--------|
| 5-10 lines | Consider extraction |
| 11-25 lines | Should extract |
| 26-50 lines | Must extract |
| 51+ lines | Critical duplication |

### 1.4 Common Clone Patterns

**Pattern: CRUD Operations**
```typescript
// BAD: Duplicated CRUD in multiple services
// UserService.ts
async findAll(): Promise<User[]> {
  const users = await this.repo.find();
  if (!users.length) {
    throw new NotFoundException('No users found');
  }
  return users;
}

async findById(id: string): Promise<User> {
  const user = await this.repo.findOne({ where: { id } });
  if (!user) {
    throw new NotFoundException(`User ${id} not found`);
  }
  return user;
}

// ProductService.ts (same structure!)
async findAll(): Promise<Product[]> {
  const products = await this.repo.find();
  if (!products.length) {
    throw new NotFoundException('No products found');
  }
  return products;
}

async findById(id: string): Promise<Product> {
  const product = await this.repo.findOne({ where: { id } });
  if (!product) {
    throw new NotFoundException(`Product ${id} not found`);
  }
  return product;
}
```

**Refactored: Generic Base Service**
```typescript
// GOOD: Base service class
abstract class BaseService<T> {
  constructor(
    protected readonly repo: Repository<T>,
    private readonly entityName: string
  ) {}

  async findAll(): Promise<T[]> {
    const entities = await this.repo.find();
    if (!entities.length) {
      throw new NotFoundException(`No ${this.entityName}s found`);
    }
    return entities;
  }

  async findById(id: string): Promise<T> {
    const entity = await this.repo.findOne({ where: { id } });
    if (!entity) {
      throw new NotFoundException(`${this.entityName} ${id} not found`);
    }
    return entity;
  }
}

// UserService.ts
class UserService extends BaseService<User> {
  constructor(repo: Repository<User>) {
    super(repo, 'User');
  }
}

// ProductService.ts
class ProductService extends BaseService<Product> {
  constructor(repo: Repository<Product>) {
    super(repo, 'Product');
  }
}
```

---

## 2. Logic Duplication with Variations

### 2.1 Detection Patterns

**Search for similar logic patterns:**
```
Grep: for\s*\(.*of|\.map\(|\.filter\(|\.reduce\(|for.*range|foreach
```

**Look for:**
- Same loop structure, different data
- Same conditionals, different fields
- Same calculations, different values

### 2.2 Examples

**Pattern: Validation Logic**
```typescript
// BAD: Duplicated validation patterns
function validateUser(user: User): string[] {
  const errors: string[] = [];
  if (!user.name || user.name.length < 2) {
    errors.push('Name must be at least 2 characters');
  }
  if (!user.email || !user.email.includes('@')) {
    errors.push('Invalid email format');
  }
  if (!user.age || user.age < 0 || user.age > 150) {
    errors.push('Age must be between 0 and 150');
  }
  return errors;
}

function validateProduct(product: Product): string[] {
  const errors: string[] = [];
  if (!product.name || product.name.length < 2) {
    errors.push('Name must be at least 2 characters');
  }
  if (!product.price || product.price < 0) {
    errors.push('Price must be positive');
  }
  if (!product.quantity || product.quantity < 0) {
    errors.push('Quantity must be positive');
  }
  return errors;
}
```

**Refactored: Validation Framework**
```typescript
// GOOD: Reusable validation
interface ValidationRule<T> {
  field: keyof T;
  validate: (value: any) => boolean;
  message: string;
}

function validate<T>(obj: T, rules: ValidationRule<T>[]): string[] {
  return rules
    .filter(rule => !rule.validate(obj[rule.field]))
    .map(rule => rule.message);
}

const userRules: ValidationRule<User>[] = [
  {
    field: 'name',
    validate: (v) => v && v.length >= 2,
    message: 'Name must be at least 2 characters'
  },
  {
    field: 'email',
    validate: (v) => v && v.includes('@'),
    message: 'Invalid email format'
  },
  {
    field: 'age',
    validate: (v) => v >= 0 && v <= 150,
    message: 'Age must be between 0 and 150'
  }
];

// Usage
const errors = validate(user, userRules);
```

**Pattern: Data Transformation**
```typescript
// BAD: Similar transformations
function formatUserForApi(user: DbUser): ApiUser {
  return {
    id: user.id,
    fullName: `${user.firstName} ${user.lastName}`,
    email: user.email.toLowerCase(),
    createdAt: user.createdAt.toISOString(),
    updatedAt: user.updatedAt.toISOString(),
  };
}

function formatOrderForApi(order: DbOrder): ApiOrder {
  return {
    id: order.id,
    total: order.total,
    status: order.status.toUpperCase(),
    createdAt: order.createdAt.toISOString(),
    updatedAt: order.updatedAt.toISOString(),
  };
}
```

**Refactored: Shared Transformation**
```typescript
// GOOD: Shared timestamp formatting
function addTimestamps<T extends HasTimestamps>(
  entity: T
): T & { createdAt: string; updatedAt: string } {
  return {
    ...entity,
    createdAt: entity.createdAt.toISOString(),
    updatedAt: entity.updatedAt.toISOString(),
  };
}

function formatUserForApi(user: DbUser): ApiUser {
  return addTimestamps({
    id: user.id,
    fullName: `${user.firstName} ${user.lastName}`,
    email: user.email.toLowerCase(),
  });
}

function formatOrderForApi(order: DbOrder): ApiOrder {
  return addTimestamps({
    id: order.id,
    total: order.total,
    status: order.status.toUpperCase(),
  });
}
```

---

## 3. Pattern Repetition Across Files

### 3.1 Detection

**Search for repeated file patterns:**
```
Grep: import.*from|require\(|@Controller|@Service|@Injectable
```

**Check for:**
- Same import groups
- Same class decorators
- Same method patterns
- Same file structures

### 3.2 Common File Pattern Duplications

**Pattern: Controller Methods**
```typescript
// BAD: Same pattern in every controller
// users.controller.ts
@Get()
async findAll(@Query() query: QueryDto) {
  try {
    return await this.service.findAll(query);
  } catch (error) {
    this.logger.error('Error in findAll', error);
    throw error;
  }
}

@Get(':id')
async findOne(@Param('id') id: string) {
  try {
    return await this.service.findById(id);
  } catch (error) {
    this.logger.error('Error in findOne', error);
    throw error;
  }
}

// products.controller.ts - SAME PATTERN
// orders.controller.ts - SAME PATTERN
```

**Refactored: Use Interceptors/Decorators**
```typescript
// GOOD: Extract to interceptor
@Injectable()
class LoggingInterceptor implements NestInterceptor {
  constructor(private logger: Logger) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const methodName = context.getHandler().name;
    return next.handle().pipe(
      catchError(err => {
        this.logger.error(`Error in ${methodName}`, err);
        throw err;
      })
    );
  }
}

// Controllers become simple
@Get()
findAll(@Query() query: QueryDto) {
  return this.service.findAll(query);
}

@Get(':id')
findOne(@Param('id') id: string) {
  return this.service.findById(id);
}
```

**Pattern: DTO Definitions**
```typescript
// BAD: Repeated DTO patterns
class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @IsEmail()
  @MaxLength(255)
  email: string;
}

class UpdateUserDto {
  @IsOptional()
  @IsString()
  @MaxLength(100)
  name?: string;

  @IsOptional()
  @IsEmail()
  @MaxLength(255)
  email?: string;
}

// Same for Product, Order, etc.
```

**Refactored: Use Mapped Types**
```typescript
// GOOD: Use NestJS mapped types
class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @IsEmail()
  @MaxLength(255)
  email: string;
}

class UpdateUserDto extends PartialType(CreateUserDto) {}
```

---

## 4. Duplicate Constants and Magic Numbers

### 4.1 Detection

**Search for magic numbers:**
```
Grep: ===?\s*\d+|!==?\s*\d+|>\s*\d+|<\s*\d+|return\s+\d+|=\s+\d{2,}
Glob: **/*.ts, **/*.js, **/*.py
```

**Search for duplicate strings:**
```
Grep: ['"][\w\s/.-]{10,}['"]
```

### 4.2 Common Patterns

**Pattern: Repeated Magic Numbers**
```typescript
// BAD: Magic numbers scattered
function validateAge(age: number): boolean {
  return age >= 18 && age <= 120;
}

function calculateDiscount(age: number): number {
  if (age >= 65) return 0.2;
  if (age >= 18) return 0.1;
  return 0;
}

function canRetire(age: number): boolean {
  return age >= 65;
}

// Another file
if (user.age < 18) {
  throw new Error('Must be adult');
}
```

**Refactored: Named Constants**
```typescript
// GOOD: Centralized constants
const AGE_LIMITS = {
  MIN_ADULT: 18,
  SENIOR: 65,
  MAX_VALID: 120,
} as const;

const DISCOUNT_RATES = {
  SENIOR: 0.2,
  ADULT: 0.1,
  DEFAULT: 0,
} as const;

function validateAge(age: number): boolean {
  return age >= AGE_LIMITS.MIN_ADULT && age <= AGE_LIMITS.MAX_VALID;
}

function calculateDiscount(age: number): number {
  if (age >= AGE_LIMITS.SENIOR) return DISCOUNT_RATES.SENIOR;
  if (age >= AGE_LIMITS.MIN_ADULT) return DISCOUNT_RATES.ADULT;
  return DISCOUNT_RATES.DEFAULT;
}
```

**Pattern: Duplicate Error Messages**
```typescript
// BAD: Same message in multiple places
throw new Error('User not found');
throw new NotFoundException('User not found');
throw new Error('User not found');  // in another file

throw new Error('Invalid input');
throw new BadRequestException('Invalid input');
```

**Refactored: Centralized Messages**
```typescript
// GOOD: Message constants
const ERROR_MESSAGES = {
  USER_NOT_FOUND: 'User not found',
  PRODUCT_NOT_FOUND: 'Product not found',
  INVALID_INPUT: 'Invalid input',
  UNAUTHORIZED: 'Unauthorized access',
} as const;

throw new NotFoundException(ERROR_MESSAGES.USER_NOT_FOUND);
```

---

## 5. Configuration Duplication

### 5.1 Detection

**Search for repeated config:**
```
Grep: process\.env\.|getenv\(|os\.environ|Environment\.
Glob: **/*.ts, **/*.py, **/*.go, **/*.java
```

### 5.2 Common Patterns

**Pattern: Scattered Environment Variables**
```typescript
// BAD: Env vars accessed everywhere
// service1.ts
const dbHost = process.env.DB_HOST || 'localhost';
const dbPort = parseInt(process.env.DB_PORT || '5432');

// service2.ts
const dbHost = process.env.DB_HOST || 'localhost';
const dbPort = parseInt(process.env.DB_PORT || '5432');

// repository.ts
const connectionString = `postgres://${process.env.DB_HOST}:${process.env.DB_PORT}`;
```

**Refactored: Configuration Module**
```typescript
// GOOD: Centralized config
// config/database.config.ts
export const databaseConfig = {
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432'),
  get connectionString() {
    return `postgres://${this.host}:${this.port}`;
  }
};

// Or using class-based config
@Injectable()
export class DatabaseConfig {
  readonly host = this.configService.get('DB_HOST', 'localhost');
  readonly port = this.configService.getNumber('DB_PORT', 5432);

  constructor(private configService: ConfigService) {}

  get connectionString(): string {
    return `postgres://${this.host}:${this.port}`;
  }
}
```

---

## 6. Test Setup Duplication

### 6.1 Detection

**Search:**
```
Grep: beforeEach|beforeAll|setUp|@Before|describe\(|test\(|it\(
Glob: **/*.spec.ts, **/*.test.ts, **/*.test.js, **/test_*.py
```

### 6.2 Common Patterns

**Pattern: Repeated Test Setup**
```typescript
// BAD: Same setup in every test file
// user.service.spec.ts
describe('UserService', () => {
  let service: UserService;
  let repo: MockRepository<User>;
  let logger: MockLogger;

  beforeEach(async () => {
    repo = createMockRepository();
    logger = createMockLogger();
    const module = await Test.createTestingModule({
      providers: [
        UserService,
        { provide: getRepositoryToken(User), useValue: repo },
        { provide: Logger, useValue: logger },
      ],
    }).compile();
    service = module.get(UserService);
  });

  // tests...
});

// product.service.spec.ts - SAME SETUP
// order.service.spec.ts - SAME SETUP
```

**Refactored: Test Utilities**
```typescript
// GOOD: Shared test utilities
// test/utils/service-test.utils.ts
export function createServiceTestModule<T>(
  ServiceClass: Type<T>,
  entityClass: Type<any>
) {
  return async () => {
    const repo = createMockRepository();
    const logger = createMockLogger();

    const module = await Test.createTestingModule({
      providers: [
        ServiceClass,
        { provide: getRepositoryToken(entityClass), useValue: repo },
        { provide: Logger, useValue: logger },
      ],
    }).compile();

    return {
      service: module.get(ServiceClass),
      repo,
      logger,
    };
  };
}

// user.service.spec.ts
describe('UserService', () => {
  const setup = createServiceTestModule(UserService, User);
  let service: UserService;
  let repo: MockRepository<User>;

  beforeEach(async () => {
    ({ service, repo } = await setup());
  });

  // tests...
});
```

**Pattern: Repeated Mock Data**
```typescript
// BAD: Same mock data in many tests
const mockUser = {
  id: '1',
  name: 'John Doe',
  email: 'john@example.com',
  createdAt: new Date('2024-01-01'),
};

// In another test file
const mockUser = {
  id: '1',
  name: 'John Doe',
  email: 'john@example.com',
  createdAt: new Date('2024-01-01'),
};
```

**Refactored: Test Factories**
```typescript
// GOOD: Factory functions
// test/factories/user.factory.ts
export function createMockUser(overrides: Partial<User> = {}): User {
  return {
    id: faker.string.uuid(),
    name: faker.person.fullName(),
    email: faker.internet.email(),
    createdAt: faker.date.past(),
    ...overrides,
  };
}

// Usage in tests
const user = createMockUser({ name: 'John Doe' });
```

---

## 7. Error Handling Duplication

### 7.1 Detection

**Search:**
```
Grep: try\s*\{|catch\s*\(|except\s*:|\.catch\(|on\s+\w+Exception
```

### 7.2 Common Patterns

**Pattern: Repeated Try-Catch**
```typescript
// BAD: Same error handling everywhere
async function getUser(id: string) {
  try {
    return await userRepo.findById(id);
  } catch (error) {
    logger.error('Failed to get user', { id, error });
    if (error instanceof DatabaseError) {
      throw new InternalServerErrorException('Database error');
    }
    throw error;
  }
}

async function getProduct(id: string) {
  try {
    return await productRepo.findById(id);
  } catch (error) {
    logger.error('Failed to get product', { id, error });
    if (error instanceof DatabaseError) {
      throw new InternalServerErrorException('Database error');
    }
    throw error;
  }
}
```

**Refactored: Error Handling Wrapper**
```typescript
// GOOD: Centralized error handling
async function withErrorHandling<T>(
  operation: () => Promise<T>,
  context: string,
  logger: Logger
): Promise<T> {
  try {
    return await operation();
  } catch (error) {
    logger.error(`Failed to ${context}`, { error });
    if (error instanceof DatabaseError) {
      throw new InternalServerErrorException('Database error');
    }
    throw error;
  }
}

// Usage
async function getUser(id: string) {
  return withErrorHandling(
    () => userRepo.findById(id),
    `get user ${id}`,
    logger
  );
}
```

---

## 8. Language-Specific Duplication Patterns

### 8.1 Python

**Search:**
```
Grep: def\s+\w+|class\s+\w+|@\w+|if\s+__name__
Glob: **/*.py
```

**Common Python Duplication:**
```python
# BAD: Repeated decorator patterns
def get_users():
    try:
        with get_db() as db:
            return db.query(User).all()
    except Exception as e:
        logger.error(f"Error: {e}")
        raise HTTPException(500)

def get_products():
    try:
        with get_db() as db:
            return db.query(Product).all()
    except Exception as e:
        logger.error(f"Error: {e}")
        raise HTTPException(500)
```

**Refactored:**
```python
# GOOD: Decorator for common pattern
def with_db_handling(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        try:
            with get_db() as db:
                return func(db, *args, **kwargs)
        except Exception as e:
            logger.error(f"Error in {func.__name__}: {e}")
            raise HTTPException(500)
    return wrapper

@with_db_handling
def get_users(db):
    return db.query(User).all()

@with_db_handling
def get_products(db):
    return db.query(Product).all()
```

### 8.2 Go

**Search:**
```
Grep: func\s+\w+|if\s+err\s*!=|return\s+.*,\s*err
Glob: **/*.go
```

**Common Go Duplication:**
```go
// BAD: Repeated error handling
func GetUser(id string) (*User, error) {
    user, err := repo.FindByID(id)
    if err != nil {
        log.Printf("Error getting user %s: %v", id, err)
        return nil, fmt.Errorf("failed to get user: %w", err)
    }
    return user, nil
}

func GetProduct(id string) (*Product, error) {
    product, err := repo.FindByID(id)
    if err != nil {
        log.Printf("Error getting product %s: %v", id, err)
        return nil, fmt.Errorf("failed to get product: %w", err)
    }
    return product, nil
}
```

**Refactored:**
```go
// GOOD: Generic function
func GetEntity[T any](
    id string,
    finder func(string) (*T, error),
    entityName string,
) (*T, error) {
    entity, err := finder(id)
    if err != nil {
        log.Printf("Error getting %s %s: %v", entityName, id, err)
        return nil, fmt.Errorf("failed to get %s: %w", entityName, err)
    }
    return entity, nil
}

// Usage
user, err := GetEntity(id, repo.FindUserByID, "user")
product, err := GetEntity(id, repo.FindProductByID, "product")
```

### 8.3 PHP

**Search:**
```
Grep: function\s+\w+|public\s+function|class\s+\w+|try\s*\{
Glob: **/*.php
```

### 8.4 Java

**Search:**
```
Grep: public\s+\w+\s+\w+\(|private\s+\w+\s+\w+\(|try\s*\{|catch\s*\(
Glob: **/*.java
```

---

## 9. Severity Classification

### Critical
- Clone blocks > 50 lines
- Same exact code in 5+ locations
- Duplicated business logic
- Duplicated security code

### High
- Clone blocks 25-50 lines
- Same pattern in 3-4 locations
- Duplicated validation logic
- Duplicated error handling

### Medium
- Clone blocks 10-25 lines
- Same pattern in 2-3 locations
- Duplicated test setups
- Duplicated constants

### Low
- Clone blocks 5-10 lines
- Minor string duplication
- Similar but not identical patterns
- Duplicated comments

---

## 10. Effort Estimation

| Duplication Type | Effort | Description |
|------------------|--------|-------------|
| Extract constant | XS | Simple constant extraction |
| Extract method | S | Single method extraction |
| Create utility function | S | Shared utility creation |
| Create base class | M | Inheritance-based deduplication |
| Create generic/template | M | Type-parameterized solution |
| Create framework/pattern | L | Decorator/interceptor pattern |
| Major architecture change | XL | Cross-cutting concerns |

---

## 11. Output Format

For each finding:

```
FINDING: [REF02] Title
PRIORITY: Critical|High|Medium|Low
EFFORT: XS|S|M|L|XL
FILES: path/to/file1.ts:line, path/to/file2.ts:line, ...
DUPLICATION_TYPE: Clone|Logic|Pattern|Constant|Config|Test|Error
LINES_DUPLICATED: [number of similar lines]
DESCRIPTION: Explanation of the duplication
CODE:
```[language]
// First occurrence
```
SIMILAR_CODE:
```[language]
// Second occurrence (highlight differences)
```
SUGGESTION: Recommended deduplication approach
REFACTORED:
```[language]
// Consolidated code
```
IMPACT: Benefits (maintainability, bug reduction, consistency)
```

---

## 12. Checklist Summary

### Code-Level Checks
- [ ] No clone blocks > 10 lines
- [ ] No copy-pasted logic across files
- [ ] Magic numbers are constants
- [ ] Error messages are centralized
- [ ] No repeated validation patterns

### Pattern-Level Checks
- [ ] CRUD operations use base class/generics
- [ ] Error handling uses common wrapper
- [ ] Similar transformations share utilities
- [ ] DTOs use mapped/partial types

### Test-Level Checks
- [ ] Test setup uses shared utilities
- [ ] Mock data uses factories
- [ ] Common assertions are extracted

### Config-Level Checks
- [ ] Environment variables centralized
- [ ] Configuration not scattered
- [ ] Defaults defined once
