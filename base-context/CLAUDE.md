# CLAUDE.md - Golang Project Framework

> This file provides instructions and context for Claude when working on this Golang project.
> Use this as a base framework for any Go-based project.

---

## Project Overview

<!-- Fill in project-specific details below -->
- **Project Name**: [PROJECT_NAME]
- **Go Version**: 1.21+ (or specify your version)
- **Description**: [Brief description of what this project does]
- **Type**: [API / CLI / Library / Microservice / Monolith]

---

## Project Structure

Follow the standard Go project layout:

```
.
├── cmd/                    # Main applications (entry points)
│   └── [app-name]/
│       └── main.go
├── internal/               # Private application code (not importable)
│   ├── config/             # Configuration handling
│   ├── handler/            # HTTP/gRPC handlers
│   ├── middleware/         # HTTP middleware
│   ├── model/              # Data models/entities
│   ├── repository/         # Data access layer
│   ├── service/            # Business logic layer
│   └── util/               # Internal utilities
├── pkg/                    # Public library code (importable by external projects)
├── api/                    # API definitions (OpenAPI/Swagger, protobuf)
├── configs/                # Configuration files
├── scripts/                # Build, install, analysis scripts
├── test/                   # Additional test data and integration tests
├── docs/                   # Documentation
├── go.mod
├── go.sum
├── Makefile
├── Dockerfile
└── README.md
```

---

## Coding Standards

### Naming Conventions

```go
// Package names: lowercase, single word, no underscores
package userservice  // Good
package user_service // Bad

// Variables and functions: camelCase
var userName string
func getUserByID(id int) {}

// Exported names: PascalCase
type UserService struct {}
func (s *UserService) GetUser() {}

// Constants: PascalCase for exported, camelCase for unexported
const MaxRetries = 3
const defaultTimeout = 30

// Acronyms: keep consistent case
var userID string    // Good
var HTTPClient       // Good
var userId string    // Bad
var HttpClient       // Bad

// Interface names: use -er suffix when single method
type Reader interface { Read() }
type UserRepository interface { /* multiple methods */ }
```

### File Naming

```
user_service.go       # Snake_case for multi-word files
user_service_test.go  # Test files with _test suffix
user_mock.go          # Mock files with _mock suffix
doc.go                # Package documentation
```

### Code Organization Within Files

```go
// Order of declarations in a file:
// 1. Package clause
// 2. Import statements (grouped: stdlib, external, internal)
// 3. Constants
// 4. Variables
// 5. Types (structs, interfaces)
// 6. Constructor functions (New...)
// 7. Methods (grouped by receiver type)
// 8. Helper/private functions

package service

import (
    "context"
    "fmt"
    
    "github.com/pkg/errors"
    
    "myproject/internal/model"
)

const defaultPageSize = 20

var ErrUserNotFound = errors.New("user not found")

type UserService struct {
    repo   UserRepository
    logger Logger
}

func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}

func (s *UserService) GetUser(ctx context.Context, id string) (*model.User, error) {
    // implementation
}
```

---

## Error Handling

### Principles

1. **Always handle errors explicitly** - never ignore returned errors
2. **Wrap errors with context** - use `fmt.Errorf` with `%w` verb
3. **Define sentinel errors** for expected error conditions
4. **Use custom error types** for errors needing additional context

### Patterns

```go
// Sentinel errors (define at package level)
var (
    ErrNotFound     = errors.New("resource not found")
    ErrUnauthorized = errors.New("unauthorized access")
    ErrValidation   = errors.New("validation failed")
)

// Wrapping errors with context
func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) {
    user, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("get user %s: %w", id, err)
    }
    return user, nil
}

// Custom error types for rich error information
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error on field %s: %s", e.Field, e.Message)
}

// Checking error types
if errors.Is(err, ErrNotFound) {
    // handle not found
}

var validErr *ValidationError
if errors.As(err, &validErr) {
    // handle validation error with access to Field and Message
}
```

### Error Response Pattern (for APIs)

```go
type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
    Details any    `json:"details,omitempty"`
}

func NewAPIError(code, message string) *APIError {
    return &APIError{Code: code, Message: message}
}
```

---

## Context Usage

### Rules

1. **Always pass context as first parameter** named `ctx`
2. **Never store context in structs** - pass it through function calls
3. **Use context for cancellation, deadlines, and request-scoped values**
4. **Don't use context for optional parameters**

```go
// Good
func (s *Service) Process(ctx context.Context, data *Data) error {
    // Check for cancellation
    select {
    case <-ctx.Done():
        return ctx.Err()
    default:
    }
    
    // Pass context to downstream calls
    return s.repo.Save(ctx, data)
}

// Bad - storing context in struct
type Service struct {
    ctx context.Context // Never do this
}
```

---

## Dependency Injection

### Interface-Based Design

```go
// Define interfaces where they're used (consumer side)
// Keep interfaces small and focused

// In service package
type UserRepository interface {
    FindByID(ctx context.Context, id string) (*model.User, error)
    Save(ctx context.Context, user *model.User) error
}

type UserService struct {
    repo   UserRepository
    cache  Cache
    logger Logger
}

// Constructor with dependencies
func NewUserService(repo UserRepository, cache Cache, logger Logger) *UserService {
    return &UserService{
        repo:   repo,
        cache:  cache,
        logger: logger,
    }
}
```

### Functional Options Pattern

```go
type ServerOption func(*Server)

func WithTimeout(d time.Duration) ServerOption {
    return func(s *Server) {
        s.timeout = d
    }
}

func WithLogger(l Logger) ServerOption {
    return func(s *Server) {
        s.logger = l
    }
}

func NewServer(addr string, opts ...ServerOption) *Server {
    s := &Server{
        addr:    addr,
        timeout: 30 * time.Second, // default
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Usage
server := NewServer(":8080", 
    WithTimeout(60*time.Second),
    WithLogger(myLogger),
)
```

---

## Concurrency

### Goroutine Safety

```go
// Always use sync primitives for shared state
type SafeCounter struct {
    mu    sync.RWMutex
    count int
}

func (c *SafeCounter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}

func (c *SafeCounter) Get() int {
    c.mu.RLock()
    defer c.mu.RUnlock()
    return c.count
}

// Use channels for communication between goroutines
func worker(ctx context.Context, jobs <-chan Job, results chan<- Result) {
    for {
        select {
        case <-ctx.Done():
            return
        case job, ok := <-jobs:
            if !ok {
                return
            }
            results <- process(job)
        }
    }
}
```

### Worker Pool Pattern

```go
func ProcessItems(ctx context.Context, items []Item, workerCount int) error {
    g, ctx := errgroup.WithContext(ctx)
    itemChan := make(chan Item)
    
    // Start workers
    for i := 0; i < workerCount; i++ {
        g.Go(func() error {
            for item := range itemChan {
                if err := processItem(ctx, item); err != nil {
                    return err
                }
            }
            return nil
        })
    }
    
    // Send items
    g.Go(func() error {
        defer close(itemChan)
        for _, item := range items {
            select {
            case <-ctx.Done():
                return ctx.Err()
            case itemChan <- item:
            }
        }
        return nil
    })
    
    return g.Wait()
}
```

---

## Testing

### Test File Structure

```go
package service_test  // Use _test suffix for black-box testing

import (
    "testing"
    
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
    
    "myproject/internal/service"
)

func TestUserService_GetUser(t *testing.T) {
    // Arrange
    mockRepo := &MockUserRepository{}
    svc := service.NewUserService(mockRepo, nil)
    
    // Act
    user, err := svc.GetUser(context.Background(), "123")
    
    // Assert
    require.NoError(t, err)
    assert.Equal(t, "123", user.ID)
}
```

### Table-Driven Tests

```go
func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        {
            name:    "valid email",
            email:   "user@example.com",
            wantErr: false,
        },
        {
            name:    "missing @",
            email:   "userexample.com",
            wantErr: true,
        },
        {
            name:    "empty string",
            email:   "",
            wantErr: true,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := ValidateEmail(tt.email)
            if tt.wantErr {
                assert.Error(t, err)
            } else {
                assert.NoError(t, err)
            }
        })
    }
}
```

### Mocking with Interfaces

```go
// mock/user_repository.go
type MockUserRepository struct {
    FindByIDFunc func(ctx context.Context, id string) (*model.User, error)
    SaveFunc     func(ctx context.Context, user *model.User) error
}

func (m *MockUserRepository) FindByID(ctx context.Context, id string) (*model.User, error) {
    if m.FindByIDFunc != nil {
        return m.FindByIDFunc(ctx, id)
    }
    return nil, nil
}

// In test
mockRepo := &MockUserRepository{
    FindByIDFunc: func(ctx context.Context, id string) (*model.User, error) {
        return &model.User{ID: id, Name: "Test"}, nil
    },
}
```

### Test Commands

```bash
# Run all tests
go test ./...

# Run with coverage
go test -cover ./...

# Generate coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out

# Run specific test
go test -run TestUserService_GetUser ./internal/service

# Run with race detector
go test -race ./...

# Verbose output
go test -v ./...
```

---

## Logging

### Structured Logging with slog (Go 1.21+)

```go
import "log/slog"

// Setup logger
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level: slog.LevelInfo,
}))

// Usage with context
logger.InfoContext(ctx, "user created",
    slog.String("user_id", user.ID),
    slog.String("email", user.Email),
)

// Error logging
logger.ErrorContext(ctx, "failed to create user",
    slog.String("error", err.Error()),
    slog.String("user_id", userID),
)

// Add request context
logger = logger.With(
    slog.String("request_id", requestID),
    slog.String("trace_id", traceID),
)
```

### Log Levels

- **Debug**: Detailed information for debugging
- **Info**: General operational information
- **Warn**: Warning conditions that should be addressed
- **Error**: Error conditions that need attention

---

## Configuration

### Environment-Based Configuration

```go
type Config struct {
    Server   ServerConfig
    Database DatabaseConfig
    Redis    RedisConfig
}

type ServerConfig struct {
    Host         string        `env:"SERVER_HOST" envDefault:"0.0.0.0"`
    Port         int           `env:"SERVER_PORT" envDefault:"8080"`
    ReadTimeout  time.Duration `env:"SERVER_READ_TIMEOUT" envDefault:"30s"`
    WriteTimeout time.Duration `env:"SERVER_WRITE_TIMEOUT" envDefault:"30s"`
}

type DatabaseConfig struct {
    Host     string `env:"DB_HOST" envDefault:"localhost"`
    Port     int    `env:"DB_PORT" envDefault:"5432"`
    User     string `env:"DB_USER,required"`
    Password string `env:"DB_PASSWORD,required"`
    DBName   string `env:"DB_NAME,required"`
    SSLMode  string `env:"DB_SSL_MODE" envDefault:"disable"`
}

// Load using github.com/caarlos0/env/v9
func LoadConfig() (*Config, error) {
    cfg := &Config{}
    if err := env.Parse(cfg); err != nil {
        return nil, fmt.Errorf("parse config: %w", err)
    }
    return cfg, nil
}
```

---

## HTTP API Patterns

### Handler Structure

```go
type Handler struct {
    userService UserService
    logger      *slog.Logger
}

func NewHandler(userService UserService, logger *slog.Logger) *Handler {
    return &Handler{
        userService: userService,
        logger:      logger,
    }
}

func (h *Handler) GetUser(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    userID := chi.URLParam(r, "userID")  // or mux.Vars(r)["userID"]
    
    user, err := h.userService.GetUser(ctx, userID)
    if err != nil {
        if errors.Is(err, service.ErrNotFound) {
            h.respondError(w, http.StatusNotFound, "user not found")
            return
        }
        h.logger.ErrorContext(ctx, "failed to get user", slog.String("error", err.Error()))
        h.respondError(w, http.StatusInternalServerError, "internal error")
        return
    }
    
    h.respondJSON(w, http.StatusOK, user)
}

func (h *Handler) respondJSON(w http.ResponseWriter, status int, data any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

func (h *Handler) respondError(w http.ResponseWriter, status int, message string) {
    h.respondJSON(w, status, map[string]string{"error": message})
}
```

### Request Validation

```go
type CreateUserRequest struct {
    Email    string `json:"email" validate:"required,email"`
    Name     string `json:"name" validate:"required,min=2,max=100"`
    Password string `json:"password" validate:"required,min=8"`
}

func (h *Handler) CreateUser(w http.ResponseWriter, r *http.Request) {
    var req CreateUserRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        h.respondError(w, http.StatusBadRequest, "invalid request body")
        return
    }
    
    // Using github.com/go-playground/validator/v10
    if err := h.validator.Struct(req); err != nil {
        h.respondError(w, http.StatusBadRequest, err.Error())
        return
    }
    
    // Process request...
}
```

### Middleware

```go
func RequestIDMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        requestID := r.Header.Get("X-Request-ID")
        if requestID == "" {
            requestID = uuid.New().String()
        }
        
        ctx := context.WithValue(r.Context(), requestIDKey, requestID)
        w.Header().Set("X-Request-ID", requestID)
        
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func LoggingMiddleware(logger *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()
            
            wrapped := &responseWriter{ResponseWriter: w, statusCode: http.StatusOK}
            next.ServeHTTP(wrapped, r)
            
            logger.InfoContext(r.Context(), "request completed",
                slog.String("method", r.Method),
                slog.String("path", r.URL.Path),
                slog.Int("status", wrapped.statusCode),
                slog.Duration("duration", time.Since(start)),
            )
        })
    }
}
```

---

## Database Patterns

### Repository Pattern

```go
type UserRepository interface {
    FindByID(ctx context.Context, id string) (*model.User, error)
    FindByEmail(ctx context.Context, email string) (*model.User, error)
    Create(ctx context.Context, user *model.User) error
    Update(ctx context.Context, user *model.User) error
    Delete(ctx context.Context, id string) error
    List(ctx context.Context, filter UserFilter, pagination Pagination) ([]*model.User, int64, error)
}

type PostgresUserRepository struct {
    db *sql.DB
}

func (r *PostgresUserRepository) FindByID(ctx context.Context, id string) (*model.User, error) {
    query := `SELECT id, email, name, created_at, updated_at FROM users WHERE id = $1`
    
    var user model.User
    err := r.db.QueryRowContext(ctx, query, id).Scan(
        &user.ID,
        &user.Email,
        &user.Name,
        &user.CreatedAt,
        &user.UpdatedAt,
    )
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, ErrNotFound
        }
        return nil, fmt.Errorf("query user: %w", err)
    }
    
    return &user, nil
}
```

### Transaction Handling

```go
type TxManager interface {
    WithTransaction(ctx context.Context, fn func(ctx context.Context) error) error
}

func (m *PostgresTxManager) WithTransaction(ctx context.Context, fn func(ctx context.Context) error) error {
    tx, err := m.db.BeginTx(ctx, nil)
    if err != nil {
        return fmt.Errorf("begin transaction: %w", err)
    }
    
    // Store tx in context for repositories to use
    ctx = context.WithValue(ctx, txKey, tx)
    
    if err := fn(ctx); err != nil {
        if rbErr := tx.Rollback(); rbErr != nil {
            return fmt.Errorf("rollback failed: %v (original error: %w)", rbErr, err)
        }
        return err
    }
    
    if err := tx.Commit(); err != nil {
        return fmt.Errorf("commit transaction: %w", err)
    }
    
    return nil
}
```

---

## Performance Guidelines

### Memory Efficiency

```go
// Preallocate slices when size is known
users := make([]User, 0, len(userIDs))

// Use pointer receivers for large structs
func (u *User) Update() {}  // Good for large structs

// Use sync.Pool for frequently allocated objects
var bufferPool = sync.Pool{
    New: func() any {
        return new(bytes.Buffer)
    },
}

func process() {
    buf := bufferPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufferPool.Put(buf)
    }()
    // use buf
}

// Avoid string concatenation in loops
var builder strings.Builder
for _, s := range strings {
    builder.WriteString(s)
}
result := builder.String()
```

### Profiling

```go
import _ "net/http/pprof"

// In main
go func() {
    log.Println(http.ListenAndServe("localhost:6060", nil))
}()
```

```bash
# CPU profiling
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Memory profiling
go tool pprof http://localhost:6060/debug/pprof/heap

# Goroutine profiling
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

---

## Security Checklist

- [ ] Validate and sanitize all user inputs
- [ ] Use parameterized queries (prevent SQL injection)
- [ ] Implement proper authentication and authorization
- [ ] Use HTTPS in production
- [ ] Set secure HTTP headers (CORS, CSP, etc.)
- [ ] Hash passwords with bcrypt or argon2
- [ ] Implement rate limiting
- [ ] Log security-relevant events
- [ ] Keep dependencies updated
- [ ] Use secrets management (don't hardcode secrets)
- [ ] Implement proper error handling (don't leak sensitive info)

---

## Common Commands

```bash
# Initialize module
go mod init github.com/username/project

# Download dependencies
go mod download

# Tidy dependencies
go mod tidy

# Build
go build -o bin/app ./cmd/app

# Run
go run ./cmd/app

# Format code
gofmt -w .
# or
goimports -w .

# Lint (using golangci-lint)
golangci-lint run

# Generate (mocks, etc.)
go generate ./...

# Build for different platforms
GOOS=linux GOARCH=amd64 go build -o bin/app-linux ./cmd/app
GOOS=darwin GOARCH=arm64 go build -o bin/app-darwin ./cmd/app
```

---

## Recommended Libraries

| Category | Library | Purpose |
|----------|---------|---------|
| HTTP Router | `chi`, `gin`, `echo` | HTTP routing |
| Validation | `validator/v10` | Struct validation |
| Database | `sqlx`, `pgx`, `gorm` | Database operations |
| Config | `viper`, `env` | Configuration management |
| Logging | `slog`, `zap`, `zerolog` | Structured logging |
| Testing | `testify`, `gomock` | Testing utilities |
| UUID | `google/uuid` | UUID generation |
| Errors | `pkg/errors` | Error wrapping |
| HTTP Client | `resty` | HTTP client |
| CLI | `cobra`, `urfave/cli` | CLI applications |

---

## Claude Instructions

When working on this project:

1. **Follow the patterns** defined in this document consistently
2. **Write tests** for all new functionality using table-driven tests
3. **Handle errors** explicitly with proper wrapping and context
4. **Use interfaces** for dependencies to enable testing and flexibility
5. **Keep functions small** and focused on a single responsibility
6. **Document exported** functions, types, and packages
7. **Run linters** before committing (`golangci-lint run`)
8. **Use meaningful names** that describe intent
9. **Prefer composition** over inheritance
10. **Keep the main package thin** - delegate to internal packages

---

## Project-Specific Notes

<!-- Add project-specific notes, decisions, and context below -->

### Architecture Decisions

<!-- Document key architectural decisions here -->

### External Dependencies

<!-- Document external services, APIs, and their usage -->

### Deployment Notes

<!-- Document deployment-specific configurations and requirements -->

---

*Last updated: [DATE]*
