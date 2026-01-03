# CLAUDE-DEBUG.md - Debugging & Troubleshooting Framework

> Framework for systematic debugging, root cause analysis, and incident resolution.
> Use this when diagnosing issues, investigating bugs, or handling production incidents.

---

## Debug Context

<!-- Fill in when starting debugging session -->
- **Issue Type**: [Bug / Performance / Crash / Data Issue / Integration Failure]
- **Severity**: [Critical / High / Medium / Low]
- **Environment**: [Production / Staging / Development / Local]
- **First Occurrence**: [When was this first observed?]
- **Reproducible**: [Always / Sometimes / Rare / Unknown]

---

## Debugging Methodology

### The DERP Method

```
D - DESCRIBE: What exactly is happening?
E - EVIDENCE: What data/logs/observations do we have?
R - REPRODUCE: Can we reliably recreate the issue?
P - PROBE: Systematically narrow down the cause
```

### Phase 1: Describe the Problem

```markdown
## Problem Statement

### Observed Behavior
[What is actually happening?]

### Expected Behavior
[What should be happening?]

### User Impact
[How are users affected?]

### Business Impact
[What's the cost/risk of this issue?]

### Timeline
- First reported: [datetime]
- Last known working: [datetime]
- Frequency: [constant/intermittent/pattern]
```

### Phase 2: Gather Evidence

```markdown
## Evidence Collection

### Error Messages
```
[Exact error messages, stack traces]
```

### Logs
- Application logs: [relevant entries]
- System logs: [relevant entries]
- Access logs: [relevant entries]

### Metrics
- CPU: [normal/elevated]
- Memory: [normal/elevated]
- Network: [normal/elevated]
- Error rate: [percentage]
- Latency: [values]

### User Reports
- Number of affected users: [count]
- Common characteristics: [patterns]
- Steps to reproduce from users: [if available]

### Recent Changes
- Deployments: [list recent deployments]
- Config changes: [list recent config changes]
- Infrastructure changes: [list recent changes]
- Dependency updates: [list recent updates]
```

### Phase 3: Reproduce the Issue

```markdown
## Reproduction

### Environment Setup
[Exact environment needed to reproduce]

### Steps to Reproduce
1. [Step 1]
2. [Step 2]
3. [Step 3]
4. [Expected: X, Actual: Y]

### Reproduction Rate
- [X out of Y attempts reproduced]
- [Conditions that affect reproduction]

### Minimal Reproduction
[Simplest case that still shows the bug]
```

### Phase 4: Systematic Investigation

```markdown
## Investigation

### Hypothesis 1: [Description]
**Test**: [How to validate/invalidate]
**Result**: [Confirmed/Ruled out]
**Evidence**: [What proves/disproves]

### Hypothesis 2: [Description]
**Test**: [How to validate/invalidate]
**Result**: [Confirmed/Ruled out]
**Evidence**: [What proves/disproves]

### Narrowing Down
- [✓] Component A - Verified working
- [✓] Component B - Verified working
- [?] Component C - Under investigation
- [ ] Component D - Not yet tested
```

---

## Common Bug Categories

### 1. Logic Errors

```markdown
## Logic Error Investigation

### Common Causes
- Off-by-one errors (fencepost)
- Incorrect boolean logic
- Wrong comparison operator
- Missing or incorrect conditions
- Race conditions
- Order of operations

### Investigation Approach
1. Add detailed logging at decision points
2. Trace execution path with specific inputs
3. Compare expected vs actual at each step
4. Test boundary conditions
5. Review recent changes to logic

### Debugging Techniques
- Step through with debugger
- Add assertions to validate assumptions
- Print/log intermediate values
- Create unit tests for suspected logic
```

### 2. Null/Nil Reference Errors

```markdown
## Null Reference Investigation

### Common Causes
- Uninitialized variables
- Failed lookups returning nil
- Optional fields not checked
- API returning null unexpectedly
- Concurrent modification

### Investigation Approach
1. Identify the nil value from stack trace
2. Trace back to where value should be set
3. Check all code paths to that point
4. Review data that could cause nil
5. Check for race conditions

### Prevention Pattern
```go
// Always check before use
if obj == nil {
    return ErrNotFound
}

// Use defensive defaults
value := getValueOrDefault(key, defaultValue)

// Explicit nil checks in function entry
func Process(data *Data) error {
    if data == nil {
        return ErrNilInput
    }
    // ...
}
```
```

### 3. Performance Issues

```markdown
## Performance Investigation

### Symptoms
- Slow response times
- High resource usage
- Timeouts
- Queue buildup

### Common Causes
- N+1 queries
- Missing indexes
- Memory leaks
- Inefficient algorithms
- Blocking operations
- Resource exhaustion
- Lock contention

### Investigation Tools
- Profiler (CPU, memory)
- Database query analyzer
- APM tools
- Load testing
- Flame graphs

### Investigation Steps
1. Identify slow component (where is time spent?)
2. Profile the specific component
3. Look for hotspots
4. Check database queries
5. Review memory patterns
6. Check for blocking/waiting
```

### 4. Data Issues

```markdown
## Data Issue Investigation

### Symptoms
- Incorrect values displayed
- Data corruption
- Missing data
- Duplicate data
- Inconsistent state

### Common Causes
- Race conditions
- Failed transactions
- Encoding issues
- Schema mismatch
- Migration problems
- External data quality

### Investigation Steps
1. Identify affected records
2. Check data at each stage of pipeline
3. Look for patterns in corrupted data
4. Review recent migrations/changes
5. Check for concurrent modifications
6. Validate data sources
```

### 5. Integration Failures

```markdown
## Integration Issue Investigation

### Symptoms
- Connection failures
- Timeout errors
- Unexpected responses
- Authentication errors
- Data format mismatches

### Common Causes
- Network issues
- Service downtime
- API changes
- Rate limiting
- Authentication expiration
- Certificate issues
- Firewall/security changes

### Investigation Steps
1. Test connectivity (ping, telnet, curl)
2. Check service status/health
3. Verify credentials/certificates
4. Compare request/response with docs
5. Check rate limits
6. Review firewall/security rules
7. Test with minimal request
```

---

## Debugging Tools & Techniques

### Log Analysis

```markdown
## Log Analysis

### Search Patterns
# Find errors around specific time
grep "ERROR" app.log | grep "2024-01-15 14:"

# Find request by ID
grep "request_id=abc123" *.log

# Find patterns
grep -E "timeout|connection refused|503" app.log

# Count error types
grep "ERROR" app.log | cut -d']' -f2 | sort | uniq -c | sort -rn

### Log Correlation
1. Get request/trace ID from user report
2. Search all services for that ID
3. Build timeline of events
4. Identify where things went wrong

### What to Look For
- First occurrence of error
- Warnings before errors
- Pattern changes
- Resource warnings
- External service responses
```

### Database Debugging

```sql
-- Find slow queries
SELECT query, calls, mean_time, total_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Check for locks
SELECT * FROM pg_locks WHERE NOT granted;

-- Check table sizes
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;

-- Check index usage
SELECT indexrelname, idx_scan, idx_tup_read
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

### Network Debugging

```bash
# Test connectivity
ping hostname
telnet hostname port
nc -zv hostname port

# DNS resolution
nslookup hostname
dig hostname

# HTTP testing
curl -v https://api.example.com/health
curl -X POST -H "Content-Type: application/json" -d '{}' url

# SSL certificate check
openssl s_client -connect hostname:443

# Network traffic
tcpdump -i any port 8080
```

### Memory Debugging

```bash
# Go - memory profile
go tool pprof http://localhost:6060/debug/pprof/heap

# Check process memory
ps aux | grep process_name
top -p PID

# Memory usage over time
while true; do ps -o rss= -p PID; sleep 1; done
```

---

## Incident Response

### Severity Classification

| Level | Impact | Response Time | Example |
|-------|--------|---------------|---------|
| P1 - Critical | Full outage, data loss | Immediate | Production down |
| P2 - High | Major feature broken | < 1 hour | Payments failing |
| P3 - Medium | Feature degraded | < 4 hours | Slow responses |
| P4 - Low | Minor issue | < 24 hours | UI glitch |

### Incident Response Template

```markdown
## Incident Report: [Title]

### Status
[Investigating | Identified | Monitoring | Resolved]

### Summary
[One sentence description of the incident]

### Timeline
| Time | Event |
|------|-------|
| HH:MM | Issue first detected |
| HH:MM | [Event] |
| HH:MM | [Event] |
| HH:MM | Resolution implemented |
| HH:MM | Incident closed |

### Impact
- Duration: [X hours/minutes]
- Users affected: [number/percentage]
- Revenue impact: [if applicable]
- Data impact: [if any]

### Root Cause
[What caused the incident]

### Resolution
[What was done to fix it]

### Action Items
- [ ] [Short-term fix] - Owner: [name]
- [ ] [Long-term fix] - Owner: [name]
- [ ] [Process improvement] - Owner: [name]

### Lessons Learned
- What went well: [list]
- What could improve: [list]
```

### Quick Mitigation Strategies

```markdown
## Mitigation Options

### Traffic/Load Issues
- Scale up resources
- Enable rate limiting
- Activate circuit breakers
- Route traffic to healthy instances
- Enable maintenance mode

### Data Issues
- Revert to known good state
- Disable affected feature
- Manual data fix
- Restore from backup

### Integration Issues
- Fail over to backup service
- Enable cached responses
- Disable dependent feature
- Manual workaround

### Code Issues
- Rollback deployment
- Feature flag disable
- Hotfix deployment
- Bypass problematic code
```

---

## Root Cause Analysis

### 5 Whys Technique

```markdown
## 5 Whys Analysis

**Problem**: [Initial problem statement]

**Why #1**: Why did this happen?
→ [Answer]

**Why #2**: Why did [Answer #1] happen?
→ [Answer]

**Why #3**: Why did [Answer #2] happen?
→ [Answer]

**Why #4**: Why did [Answer #3] happen?
→ [Answer]

**Why #5**: Why did [Answer #4] happen?
→ [Root Cause]

**Root Cause**: [Final answer]

**Corrective Actions**:
1. [Action to prevent recurrence]
2. [Process improvement]
```

### Fishbone Diagram Categories

```
                        Problem
                           │
    ┌──────────────────────┼──────────────────────┐
    │                      │                      │
 Methods              People               Equipment
    │                      │                      │
    ├─ Process flaw        ├─ Training gap        ├─ Hardware failure
    ├─ Missing step        ├─ Communication       ├─ Software bug
    └─ Wrong approach      └─ Workload            └─ Tool limitation
                           │
    ┌──────────────────────┼──────────────────────┐
    │                      │                      │
 Materials            Environment            Measurement
    │                      │                      │
    ├─ Bad data            ├─ Config issue        ├─ Wrong metrics
    ├─ Dependency issue    ├─ External service    ├─ Monitoring gap
    └─ Input quality       └─ Infrastructure      └─ Alert threshold
```

---

## Debug Session Log Template

```markdown
# Debug Session: [Issue Title]
**Date**: [Date]
**Duration**: [Time spent]
**Outcome**: [Resolved/Ongoing/Escalated]

## Initial Information
- Issue reported by: [source]
- Environment: [env]
- Error message: [if any]

## Investigation Log

### [HH:MM] - Started investigation
[What you did, what you found]

### [HH:MM] - [Action taken]
[Results and observations]

### [HH:MM] - [Action taken]
[Results and observations]

## Findings
- Root cause: [if found]
- Contributing factors: [list]

## Solution
- Immediate fix: [what was done]
- Permanent fix needed: [if different]

## Notes for Future
- [Useful information discovered]
- [Tools/techniques that helped]
- [What to check first next time]
```

---

## Claude Instructions for Debugging

When helping with debugging:

1. **Gather information first** - ask for error messages, logs, steps to reproduce
2. **Understand the context** - what changed recently? when did it start?
3. **Think systematically** - don't jump to conclusions
4. **Form hypotheses** - and explain how to test them
5. **Narrow down** - binary search through possibilities
6. **Explain reasoning** - help the user learn debugging skills
7. **Suggest safe experiments** - ways to validate without risk
8. **Consider the environment** - production vs development differences
9. **Document findings** - help build knowledge base
10. **Think about prevention** - how to avoid this in the future

### Debug Request Format

When asking Claude for debugging help:

```markdown
## Debug Request

**Issue**: [What's happening]

**Expected**: [What should happen]

**Environment**: [Where this occurs]

**Steps to reproduce**:
1. [Step 1]
2. [Step 2]

**Error messages**:
```
[Paste exact error]
```

**What I've tried**:
- [Thing 1]
- [Thing 2]

**Relevant code**:
```
[Code snippet]
```

**Recent changes**: [What changed before this started]
```

---

*Use this framework for all debugging, troubleshooting, and incident response tasks.*
