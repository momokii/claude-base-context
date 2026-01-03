# CLAUDE-REFACTOR.md - Code Refactoring & Improvement Framework

> Framework for improving existing code through refactoring, cleanup, and modernization.
> Use this when improving code quality, reducing technical debt, or modernizing codebases.

---

## Refactoring Context

<!-- Fill in before starting refactoring -->
- **Target**: [File / Module / System to refactor]
- **Goal**: [Performance / Readability / Testability / Modernization]
- **Risk Level**: [High / Medium / Low]
- **Time Budget**: [Available time for refactoring]
- **Test Coverage**: [Current test coverage level]

---

## Refactoring Principles

### The Boy Scout Rule
> "Leave the code better than you found it."

### When to Refactor

```markdown
## Good Times to Refactor
- Before adding new features
- After fixing bugs (prevent future bugs)
- During code review
- When tests are comprehensive
- When you understand the code well

## When NOT to Refactor
- Close to deadlines (unless critical)
- Without adequate tests
- When you don't understand the code
- All at once (prefer incremental)
- Without business justification
```

### Refactoring Safety

```markdown
## Safety Checklist

Before refactoring:
- [ ] Tests exist and pass
- [ ] You understand current behavior
- [ ] Changes are version controlled
- [ ] Can revert if needed
- [ ] Team is aware (if significant)

During refactoring:
- [ ] Make small, incremental changes
- [ ] Run tests frequently
- [ ] Commit after each successful change
- [ ] Don't change behavior and structure simultaneously

After refactoring:
- [ ] All tests still pass
- [ ] Manual verification if needed
- [ ] Performance not degraded
- [ ] Code review for significant changes
```

---

## Code Smells & Remedies

### 1. Long Methods/Functions

**Smell**: Function doing too much, hard to understand
**Symptoms**: 
- More than 20-30 lines
- Multiple levels of abstraction
- Many parameters
- Difficult to name

**Remedy**: Extract Method
```go
// Before: Long function
func ProcessOrder(order Order) error {
    // Validate order (10 lines)
    // Calculate totals (15 lines)
    // Apply discounts (10 lines)
    // Process payment (20 lines)
    // Send notifications (10 lines)
    // Update inventory (10 lines)
}

// After: Extracted methods
func ProcessOrder(order Order) error {
    if err := validateOrder(order); err != nil {
        return err
    }
    
    totals := calculateTotals(order)
    totals = applyDiscounts(totals, order.Customer)
    
    if err := processPayment(order, totals); err != nil {
        return err
    }
    
    sendOrderNotifications(order)
    updateInventory(order.Items)
    
    return nil
}
```

### 2. Large Classes/Structs

**Smell**: Class doing too many things
**Symptoms**:
- Many fields (>7-10)
- Many methods
- Multiple responsibilities
- Name includes "And" or "Manager"

**Remedy**: Extract Class / Single Responsibility
```go
// Before: Large class
type UserManager struct {
    // User management
    // Authentication
    // Authorization
    // Notifications
    // Reporting
}

// After: Separated responsibilities
type UserService struct { /* User CRUD */ }
type AuthService struct { /* Authentication */ }
type AuthzService struct { /* Authorization */ }
type NotificationService struct { /* Notifications */ }
```

### 3. Duplicate Code

**Smell**: Same or similar code in multiple places
**Symptoms**:
- Copy-pasted blocks
- Similar functions with minor differences
- Repeated patterns

**Remedy**: Extract Common Code
```go
// Before: Duplicated validation
func CreateUser(u User) error {
    if u.Email == "" {
        return errors.New("email required")
    }
    if !strings.Contains(u.Email, "@") {
        return errors.New("invalid email")
    }
    // ... create user
}

func UpdateUser(u User) error {
    if u.Email == "" {
        return errors.New("email required")
    }
    if !strings.Contains(u.Email, "@") {
        return errors.New("invalid email")
    }
    // ... update user
}

// After: Extracted validation
func validateEmail(email string) error {
    if email == "" {
        return errors.New("email required")
    }
    if !strings.Contains(email, "@") {
        return errors.New("invalid email")
    }
    return nil
}

func CreateUser(u User) error {
    if err := validateEmail(u.Email); err != nil {
        return err
    }
    // ... create user
}
```

### 4. Long Parameter Lists

**Smell**: Functions with many parameters
**Symptoms**:
- More than 3-4 parameters
- Boolean flags
- Hard to remember order

**Remedy**: Introduce Parameter Object
```go
// Before: Many parameters
func CreateReport(
    title string,
    startDate time.Time,
    endDate time.Time,
    format string,
    includeCharts bool,
    emailTo []string,
    compress bool,
) (*Report, error)

// After: Parameter object
type ReportConfig struct {
    Title         string
    StartDate     time.Time
    EndDate       time.Time
    Format        string
    IncludeCharts bool
    EmailTo       []string
    Compress      bool
}

func CreateReport(config ReportConfig) (*Report, error)
```

### 5. Deep Nesting

**Smell**: Many levels of indentation
**Symptoms**:
- Multiple nested if/for/switch
- Arrow-shaped code
- Hard to follow logic

**Remedy**: Early Returns / Guard Clauses
```go
// Before: Deep nesting
func ProcessItem(item Item) error {
    if item != nil {
        if item.IsValid() {
            if item.HasPermission() {
                // actual logic here
                return nil
            } else {
                return ErrNoPermission
            }
        } else {
            return ErrInvalid
        }
    }
    return ErrNilItem
}

// After: Guard clauses
func ProcessItem(item Item) error {
    if item == nil {
        return ErrNilItem
    }
    if !item.IsValid() {
        return ErrInvalid
    }
    if !item.HasPermission() {
        return ErrNoPermission
    }
    
    // actual logic here
    return nil
}
```

### 6. Primitive Obsession

**Smell**: Using primitives instead of domain types
**Symptoms**:
- Strings for everything (IDs, emails, currencies)
- Magic numbers
- Validation scattered throughout code

**Remedy**: Create Domain Types
```go
// Before: Primitives
func CreateUser(email string, age int) error
func SendMoney(from, to string, amount float64, currency string) error

// After: Domain types
type Email string
func (e Email) Validate() error { /* ... */ }

type Age int
func (a Age) IsAdult() bool { return a >= 18 }

type Money struct {
    Amount   decimal.Decimal
    Currency Currency
}

func CreateUser(email Email, age Age) error
func SendMoney(from, to AccountID, amount Money) error
```

### 7. Feature Envy

**Smell**: Method uses another object's data more than its own
**Symptoms**:
- Many getter calls on another object
- Logic that "belongs" elsewhere

**Remedy**: Move Method
```go
// Before: Feature envy
func (r *Report) CalculateUserStats(u *User) Stats {
    return Stats{
        TotalOrders: len(u.Orders),
        TotalSpent:  u.GetTotalSpent(),
        AvgOrder:    u.GetTotalSpent() / len(u.Orders),
        TopCategory: u.GetMostPurchasedCategory(),
    }
}

// After: Method on User
func (u *User) CalculateStats() Stats {
    return Stats{
        TotalOrders: len(u.Orders),
        TotalSpent:  u.GetTotalSpent(),
        AvgOrder:    u.GetTotalSpent() / len(u.Orders),
        TopCategory: u.GetMostPurchasedCategory(),
    }
}
```

### 8. God Object

**Smell**: One class that knows/does everything
**Symptoms**:
- Thousands of lines
- Many dependencies
- Changed for every feature
- Name like "Manager", "Handler", "Processor"

**Remedy**: Break Into Focused Components
```markdown
1. Identify distinct responsibilities
2. Group related fields and methods
3. Extract into separate classes
4. Define clear interfaces between them
5. Use dependency injection
```

---

## Refactoring Patterns

### Extract Interface

```go
// Before: Concrete dependency
type OrderService struct {
    db *sql.DB
}

func (s *OrderService) Process(order Order) error {
    // Uses s.db directly
}

// After: Interface dependency
type OrderRepository interface {
    Save(order Order) error
    FindByID(id string) (*Order, error)
}

type OrderService struct {
    repo OrderRepository  // Can be mocked for testing
}
```

### Replace Conditional with Polymorphism

```go
// Before: Switch on type
func CalculateShipping(item Item) float64 {
    switch item.Type {
    case "standard":
        return item.Weight * 1.0
    case "express":
        return item.Weight * 2.5
    case "overnight":
        return item.Weight * 5.0
    }
    return 0
}

// After: Polymorphism
type ShippingCalculator interface {
    Calculate(weight float64) float64
}

type StandardShipping struct{}
func (s StandardShipping) Calculate(weight float64) float64 {
    return weight * 1.0
}

type ExpressShipping struct{}
func (s ExpressShipping) Calculate(weight float64) float64 {
    return weight * 2.5
}
```

### Introduce Null Object

```go
// Before: Null checks everywhere
func (s *Service) GetUser(id string) *User {
    user := s.repo.Find(id)
    if user == nil {
        return nil
    }
    return user
}

// Caller must check
user := svc.GetUser(id)
if user != nil {
    fmt.Println(user.Name)
}

// After: Null object
type NullUser struct{}
func (u NullUser) GetName() string { return "Guest" }
func (u NullUser) IsAuthenticated() bool { return false }

func (s *Service) GetUser(id string) User {
    user := s.repo.Find(id)
    if user == nil {
        return NullUser{}
    }
    return user
}

// Caller doesn't need to check
user := svc.GetUser(id)
fmt.Println(user.GetName())  // Works for both
```

### Replace Magic Numbers/Strings

```go
// Before: Magic values
if user.Status == 1 {
    // active
}
if timeout > 30 {
    // ...
}

// After: Named constants
const (
    UserStatusActive   = 1
    UserStatusInactive = 2
    UserStatusBanned   = 3
    
    DefaultTimeoutSeconds = 30
)

if user.Status == UserStatusActive {
    // ...
}
```

---

## Refactoring Workflow

### Step-by-Step Process

```markdown
## Refactoring Steps

### 1. Ensure Tests Exist
- [ ] Unit tests cover current behavior
- [ ] Integration tests for critical paths
- [ ] All tests passing

### 2. Understand the Code
- [ ] Read through the code
- [ ] Identify responsibilities
- [ ] Note dependencies
- [ ] Understand data flow

### 3. Plan the Refactoring
- [ ] Identify specific smells
- [ ] Choose refactoring techniques
- [ ] Order changes (dependencies first)
- [ ] Estimate effort

### 4. Make Changes
- [ ] One small change at a time
- [ ] Run tests after each change
- [ ] Commit working states
- [ ] Keep behavior identical

### 5. Verify
- [ ] All tests pass
- [ ] Manual testing if needed
- [ ] Performance check
- [ ] Code review

### 6. Document
- [ ] Update comments if needed
- [ ] Update documentation
- [ ] Note any API changes
```

### Refactoring Session Template

```markdown
# Refactoring Session: [Target]

## Goal
[What improvement are we making?]

## Current State
[Description of current code issues]

## Planned Changes
1. [ ] [Change 1]
2. [ ] [Change 2]
3. [ ] [Change 3]

## Progress Log

### [Time] - Started
[Initial observations]

### [Time] - [Change Made]
- What: [Description]
- Result: [Tests pass/fail]
- Commit: [hash if committed]

### [Time] - Completed
[Summary of changes]

## Before/After Comparison

### Before
```
[Code snippet]
```

### After
```
[Code snippet]
```

## Metrics
- Lines of code: [Before] → [After]
- Cyclomatic complexity: [Before] → [After]
- Test coverage: [Before] → [After]
```

---

## Technical Debt Management

### Debt Categorization

```markdown
## Technical Debt Register

### Critical (Fix ASAP)
| ID | Description | Impact | Effort | Owner |
|----|-------------|--------|--------|-------|
| TD-1 | [Description] | High | [XS-XL] | [Name] |

### High (Plan Soon)
| ID | Description | Impact | Effort | Owner |
|----|-------------|--------|--------|-------|

### Medium (Backlog)
| ID | Description | Impact | Effort | Owner |
|----|-------------|--------|--------|-------|

### Low (Opportunistic)
| ID | Description | Impact | Effort | Owner |
|----|-------------|--------|--------|-------|
```

### Debt Paydown Strategy

```markdown
## Debt Reduction Approaches

### 1. Boy Scout Rule
- Improve code you touch
- Small, continuous improvements
- No dedicated time needed

### 2. Dedicated Debt Sprints
- 1-2 sprints per quarter
- Focus on high-impact debt
- Measurable improvement

### 3. 20% Rule
- Reserve 20% of sprint capacity
- Address debt alongside features
- Sustainable pace

### 4. Strangler Fig Pattern
- Gradually replace legacy code
- New features in new code
- Migrate over time
```

---

## Code Quality Metrics

### Before/After Tracking

```markdown
## Quality Metrics

| Metric | Before | After | Target |
|--------|--------|-------|--------|
| Lines of code | | | |
| Cyclomatic complexity (avg) | | | < 10 |
| Function length (max) | | | < 30 |
| Nesting depth (max) | | | < 4 |
| Duplicate code % | | | < 5% |
| Test coverage % | | | > 80% |
| Dependencies | | | |
```

### Tooling

```bash
# Go - complexity analysis
gocyclo -over 10 ./...

# Go - duplication
dupl -threshold 50 ./...

# Go - linting
golangci-lint run

# Go - test coverage
go test -coverprofile=coverage.out ./...
go tool cover -func=coverage.out
```

---

## Common Refactoring Scenarios

### Legacy Code Refactoring

```markdown
## Legacy Code Approach

### 1. Characterization Tests
- Write tests that capture current behavior
- Don't judge, just document
- Include edge cases

### 2. Find Seams
- Points where you can insert changes
- Configuration points
- Method boundaries
- Interface boundaries

### 3. Break Dependencies
- Identify problematic dependencies
- Introduce interfaces
- Use dependency injection

### 4. Incremental Improvement
- Small, safe changes
- Verify after each change
- Document understanding
```

### Performance Refactoring

```markdown
## Performance Refactoring Steps

### 1. Measure First
- Profile current performance
- Identify actual bottlenecks
- Set measurable targets

### 2. Common Improvements
- Algorithm optimization
- Caching introduction
- Query optimization
- Connection pooling
- Async processing

### 3. Measure After
- Compare with baseline
- Verify improvement
- Check for regressions
```

### API Refactoring

```markdown
## API Refactoring (Breaking Changes)

### 1. Versioning
- Create new API version
- Keep old version working
- Document migration path

### 2. Deprecation
- Mark old endpoints deprecated
- Add deprecation warnings
- Set sunset date

### 3. Migration Support
- Provide migration tools
- Dual-write if needed
- Support parallel running

### 4. Sunset
- Communicate clearly
- Monitor old version usage
- Remove when safe
```

---

## Claude Instructions for Refactoring

When helping with refactoring:

1. **Understand first** - ask about current behavior and tests
2. **Preserve behavior** - refactoring should not change functionality
3. **Small steps** - suggest incremental changes, not big rewrites
4. **Safety first** - emphasize tests and verification
5. **Explain reasoning** - why this refactoring helps
6. **Show before/after** - make improvements clear
7. **Consider risks** - note potential issues with changes
8. **Prioritize** - help identify highest-impact improvements
9. **Be pragmatic** - perfect is the enemy of good
10. **Document** - help maintain understanding

### Refactoring Request Format

```markdown
## Refactoring Request

**Code/File**: [What to refactor]
**Current Issues**: [What's wrong with it]
**Goal**: [What improvement is desired]
**Constraints**: 
- [Time available]
- [Must maintain compatibility with X]
**Test Coverage**: [Current state of tests]
```

---

*Use this framework for all code improvement and refactoring tasks.*
