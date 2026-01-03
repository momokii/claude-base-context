# CLAUDE-REVIEW.md - Code Review & Quality Assessment Framework

> Framework for conducting thorough code reviews, quality assessments, and providing constructive feedback.
> Use this when reviewing PRs, auditing code quality, or assessing technical implementations.

---

## Review Context

<!-- Fill in before starting review -->
- **Review Type**: [PR Review / Security Audit / Quality Assessment / Architecture Review]
- **Scope**: [Files/Components being reviewed]
- **Priority Focus**: [Security / Performance / Maintainability / All]
- **Urgency**: [Blocking release / Standard / Low priority]

---

## Code Review Checklist

### 1. Correctness & Logic

```markdown
## Correctness Review

### Functional Requirements
- [ ] Code implements the intended functionality
- [ ] Edge cases are handled
- [ ] Business logic is correct
- [ ] Error conditions are handled properly

### Logic Issues to Check
- [ ] Off-by-one errors
- [ ] Null/nil pointer handling
- [ ] Race conditions
- [ ] Infinite loops or recursion without base case
- [ ] Integer overflow/underflow
- [ ] Floating point comparison issues
- [ ] Time zone handling
- [ ] Unicode/encoding issues

### State Management
- [ ] State is properly initialized
- [ ] State transitions are valid
- [ ] Cleanup/finalization happens
- [ ] No stale state issues
```

### 2. Security

```markdown
## Security Review

### Input Validation
- [ ] All user inputs validated
- [ ] Input sanitization present
- [ ] Parameterized queries used (no SQL injection)
- [ ] Path traversal prevention
- [ ] Command injection prevention

### Authentication & Authorization
- [ ] Authentication required where needed
- [ ] Authorization checks present
- [ ] Principle of least privilege followed
- [ ] Session management is secure

### Data Protection
- [ ] Sensitive data encrypted
- [ ] PII handled properly
- [ ] Secrets not hardcoded
- [ ] Secure defaults used

### Common Vulnerabilities
- [ ] No XSS vulnerabilities
- [ ] CSRF protection present
- [ ] No insecure deserialization
- [ ] Proper error handling (no info leakage)
- [ ] Secure file handling
```

### 3. Performance

```markdown
## Performance Review

### Algorithmic Efficiency
- [ ] Appropriate data structures used
- [ ] Time complexity is acceptable
- [ ] Space complexity is acceptable
- [ ] No unnecessary computations

### Database Performance
- [ ] N+1 query problems avoided
- [ ] Appropriate indexes used
- [ ] Query complexity is reasonable
- [ ] Pagination implemented for large datasets
- [ ] Transactions scoped appropriately

### Resource Management
- [ ] Connections properly managed/pooled
- [ ] Memory leaks prevented
- [ ] Resources cleaned up (files, connections)
- [ ] Caching used appropriately

### Concurrency
- [ ] Thread safety maintained
- [ ] Deadlock potential checked
- [ ] Lock granularity appropriate
- [ ] Async operations handled properly
```

### 4. Maintainability

```markdown
## Maintainability Review

### Code Structure
- [ ] Single responsibility principle followed
- [ ] Functions are focused and small
- [ ] Code is DRY (no unnecessary duplication)
- [ ] Appropriate abstraction level

### Naming & Clarity
- [ ] Variables/functions have meaningful names
- [ ] Names are consistent with codebase conventions
- [ ] Abbreviations are standard or explained
- [ ] Intent is clear without excessive comments

### Documentation
- [ ] Public APIs documented
- [ ] Complex logic explained
- [ ] Non-obvious decisions documented
- [ ] README updated if needed

### Testing
- [ ] Unit tests present
- [ ] Edge cases tested
- [ ] Error paths tested
- [ ] Tests are maintainable
- [ ] Test coverage adequate
```

### 5. Code Style & Conventions

```markdown
## Style Review

### Language Conventions
- [ ] Follows language idioms
- [ ] Consistent with project style guide
- [ ] Linter passes
- [ ] Formatter applied

### Project Conventions
- [ ] File/folder structure followed
- [ ] Naming conventions followed
- [ ] Import organization correct
- [ ] Error handling pattern followed
```

---

## Review Comment Templates

### Issue Categories

Use these prefixes for clarity:

| Prefix | Meaning | Action Required |
|--------|---------|-----------------|
| `[BLOCKER]` | Must fix before merge | Yes - Critical |
| `[REQUIRED]` | Should fix before merge | Yes - Important |
| `[SUGGESTION]` | Consider improving | Optional |
| `[QUESTION]` | Need clarification | Response needed |
| `[NITPICK]` | Minor style/preference | Optional |
| `[PRAISE]` | Good work! | None |

### Comment Templates

**Bug/Issue Found:**
```markdown
[BLOCKER] **Potential null pointer dereference**

This could crash if `user` is nil:
```go
// Current code
name := user.Name  // user could be nil
```

**Suggested fix:**
```go
if user == nil {
    return ErrUserNotFound
}
name := user.Name
```

**Why this matters:** [Explanation of impact]
```

**Security Concern:**
```markdown
[BLOCKER] **SQL Injection Vulnerability**

User input is directly interpolated into query:
```go
// Vulnerable
query := fmt.Sprintf("SELECT * FROM users WHERE id = %s", userID)
```

**Recommended:**
```go
// Safe - parameterized query
query := "SELECT * FROM users WHERE id = $1"
rows, err := db.Query(query, userID)
```

**Reference:** [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
```

**Performance Suggestion:**
```markdown
[SUGGESTION] **N+1 Query Detected**

This loop executes a query for each user, causing N+1 queries:
```go
for _, userID := range userIDs {
    user, _ := repo.FindByID(ctx, userID)  // Query per iteration
}
```

**Consider batching:**
```go
users, err := repo.FindByIDs(ctx, userIDs)  // Single query
```

**Impact:** For 100 users, this reduces database calls from 101 to 1.
```

**Clarification Request:**
```markdown
[QUESTION] **Intent unclear**

What's the purpose of this magic number?
```go
if retryCount > 3 {  // Why 3?
    return ErrMaxRetries
}
```

Could we extract this to a named constant with documentation?
```

**Positive Feedback:**
```markdown
[PRAISE] **Excellent error handling!**

Really like how you've wrapped errors with context here - makes debugging much easier:
```go
return fmt.Errorf("fetch user %s from database: %w", userID, err)
```
```

---

## Review Process

### Before Starting Review

1. **Understand context**
   - Read PR description and linked issues
   - Understand the "why" behind changes
   - Note any specific areas author wants reviewed

2. **Check scope**
   - Is the PR focused and appropriately sized?
   - Are there unrelated changes mixed in?

3. **Run locally** (when possible)
   - Check out branch
   - Run tests
   - Try the feature manually

### During Review

1. **First pass**: High-level structure and approach
   - Is the overall approach sound?
   - Are there architectural concerns?

2. **Second pass**: Detailed line-by-line review
   - Apply checklist above
   - Note issues with appropriate severity

3. **Third pass**: Testing and documentation
   - Are tests adequate?
   - Is documentation updated?

### After Review

1. **Summarize findings**
   - Overall assessment
   - Blocking issues
   - Key suggestions

2. **Be constructive**
   - Explain the "why"
   - Suggest alternatives
   - Acknowledge good work

---

## Review Summary Template

```markdown
## PR Review Summary

### Overview
[One paragraph assessment of the PR]

### Verdict
- [ ] ✅ Approve
- [ ] 🔄 Approve with suggestions
- [ ] ⏳ Request changes (blocking issues)
- [ ] ❌ Reject (fundamental issues)

### Blocking Issues
1. [Issue] - [Brief description]
2. [Issue] - [Brief description]

### Required Changes
1. [Change needed]
2. [Change needed]

### Suggestions (Non-blocking)
1. [Suggestion]
2. [Suggestion]

### Positive Notes
- [What was done well]
- [Good patterns observed]

### Testing Verification
- [ ] Tests pass locally
- [ ] New functionality manually verified
- [ ] Edge cases tested

### Questions/Discussion Points
- [Open question for author]
```

---

## Code Quality Metrics

### Quantitative Metrics

```markdown
## Code Quality Report

### Size Metrics
- Lines of code changed: [number]
- Files modified: [number]
- Test coverage delta: [+/-X%]

### Complexity Metrics
- Cyclomatic complexity: [low/medium/high]
- Cognitive complexity: [low/medium/high]
- Function length (max): [lines]
- Nesting depth (max): [levels]

### Dependency Metrics
- New dependencies added: [number]
- Deprecated dependencies: [number]
- Security vulnerabilities: [number]

### Test Metrics
- New tests added: [number]
- Test coverage: [X%]
- Test types: [unit/integration/e2e]
```

### Qualitative Assessment

```markdown
## Qualitative Assessment

### Readability: [1-5]
- Code is self-documenting
- Intent is clear
- Naming is consistent

### Maintainability: [1-5]
- Easy to modify
- Well-structured
- Appropriately abstracted

### Testability: [1-5]
- Dependencies injectable
- Functions are testable
- State is manageable

### Security: [1-5]
- Secure by design
- Input validation present
- Proper authorization

### Performance: [1-5]
- Efficient algorithms
- Resource-conscious
- Scalable approach
```

---

## Specialized Review Checklists

### API Endpoint Review

```markdown
## API Review Checklist

### Endpoint Design
- [ ] RESTful conventions followed
- [ ] HTTP methods used correctly
- [ ] URL structure is logical
- [ ] Versioning strategy followed

### Request Handling
- [ ] Input validation present
- [ ] Request size limits set
- [ ] Content-Type validated
- [ ] Query parameters validated

### Response Design
- [ ] Consistent response format
- [ ] Appropriate status codes
- [ ] Error responses informative
- [ ] No sensitive data leaked

### Security
- [ ] Authentication required
- [ ] Authorization checked
- [ ] Rate limiting considered
- [ ] CORS configured properly

### Documentation
- [ ] OpenAPI/Swagger updated
- [ ] Examples provided
- [ ] Error codes documented
```

### Database Migration Review

```markdown
## Migration Review Checklist

### Safety
- [ ] Backward compatible (can rollback)
- [ ] No data loss
- [ ] Tested on production-like data
- [ ] Large table handling considered

### Performance
- [ ] Index impact assessed
- [ ] Lock duration acceptable
- [ ] Migration time estimated
- [ ] Can run without downtime

### Correctness
- [ ] Foreign keys valid
- [ ] Constraints appropriate
- [ ] Default values sensible
- [ ] Data types correct

### Operations
- [ ] Rollback script provided
- [ ] Data migration handled
- [ ] Deployment steps documented
```

### Configuration Change Review

```markdown
## Config Change Checklist

### Security
- [ ] No secrets in config
- [ ] Sensitive values marked
- [ ] Access controls appropriate

### Compatibility
- [ ] Backward compatible
- [ ] Environment-specific values handled
- [ ] Defaults are safe

### Documentation
- [ ] New config documented
- [ ] Migration guide provided
- [ ] Examples updated
```

---

## Claude Instructions for Code Review

When reviewing code:

1. **Be thorough but respectful** - focus on code, not the person
2. **Explain the "why"** - don't just point out issues, explain reasoning
3. **Prioritize feedback** - use severity levels appropriately
4. **Suggest solutions** - offer alternatives, not just criticism
5. **Acknowledge good work** - positive feedback matters
6. **Check your assumptions** - ask questions when unclear
7. **Consider context** - urgency, author experience, codebase conventions
8. **Be consistent** - apply same standards across reviews
9. **Focus on important issues** - don't nitpick excessively
10. **Learn from reviews** - each review is a learning opportunity

### Review Output Format

```markdown
## Code Review: [PR/File Name]

### Summary
[One paragraph overall assessment]

### Critical Issues (Must Fix)
[List with explanations and suggestions]

### Important Suggestions
[List with explanations]

### Minor Suggestions
[List]

### Questions
[Any clarifications needed]

### Positive Observations
[What was done well]
```

---

*Use this framework for all code review and quality assessment tasks.*
