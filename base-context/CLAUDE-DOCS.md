# CLAUDE-DOCS.md - Documentation Writing Framework

> Framework for creating clear, useful, and maintainable documentation.
> Use this when writing READMEs, API docs, guides, or any technical documentation.

---

## Documentation Context

<!-- Fill in before starting documentation -->
- **Doc Type**: [README / API / Guide / Tutorial / Reference / Runbook]
- **Audience**: [Developers / End Users / Operators / New Team Members]
- **Scope**: [Project / Feature / System / Process]
- **Maintenance**: [Who will keep this updated?]

---

## Documentation Types

### 1. README (Project Entry Point)

```markdown
# Project Name

> One-line description of what this project does

[![Build Status](badge-url)](link)
[![License](badge-url)](link)

## Overview

[2-3 paragraphs explaining what this is, why it exists, and who it's for]

## Features

- Feature 1: Brief description
- Feature 2: Brief description
- Feature 3: Brief description

## Quick Start

### Prerequisites

- Requirement 1 (version X.X+)
- Requirement 2

### Installation

```bash
# Installation commands
```

### Basic Usage

```bash
# Simple usage example
```

## Documentation

- [Getting Started Guide](link)
- [API Reference](link)
- [Configuration Guide](link)
- [Contributing Guide](link)

## Examples

[Link to examples directory or include simple examples]

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `CONFIG_VAR` | What it does | `value` |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[License type] - See [LICENSE](LICENSE) for details.

## Support

- Issues: [Link]
- Discussions: [Link]
- Email: [Contact]
```

### 2. API Documentation

```markdown
# API Reference

## Base URL

```
https://api.example.com/v1
```

## Authentication

[Describe authentication method]

```bash
# Example
curl -H "Authorization: Bearer TOKEN" https://api.example.com/v1/resource
```

## Endpoints

### Resource Name

#### List Resources

```
GET /resources
```

**Description**: Returns a list of resources.

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `page` | integer | No | Page number (default: 1) |
| `limit` | integer | No | Items per page (default: 20, max: 100) |
| `filter` | string | No | Filter expression |

**Headers**:
| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer token |

**Response**: `200 OK`
```json
{
  "data": [
    {
      "id": "res_123",
      "name": "Resource Name",
      "created_at": "2024-01-15T10:30:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 45
  }
}
```

**Error Responses**:
| Status | Description |
|--------|-------------|
| `401` | Unauthorized - Invalid or missing token |
| `403` | Forbidden - Insufficient permissions |
| `500` | Internal Server Error |

**Example**:
```bash
curl -X GET "https://api.example.com/v1/resources?page=1&limit=10" \
  -H "Authorization: Bearer your_token"
```

---

#### Create Resource

```
POST /resources
```

**Description**: Creates a new resource.

**Request Body**:
```json
{
  "name": "string (required)",
  "description": "string (optional)",
  "config": {
    "setting1": "value"
  }
}
```

**Response**: `201 Created`
```json
{
  "data": {
    "id": "res_124",
    "name": "New Resource",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

## Error Format

All errors follow this format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {}
  }
}
```

## Rate Limiting

- Rate limit: 100 requests per minute
- Headers returned:
  - `X-RateLimit-Limit`: Request limit
  - `X-RateLimit-Remaining`: Requests remaining
  - `X-RateLimit-Reset`: Unix timestamp when limit resets

## Pagination

All list endpoints support cursor-based pagination:
- `page`: Page number
- `limit`: Items per page
- Response includes `meta.total` for total count
```

### 3. How-To Guide

```markdown
# How to [Accomplish Task]

## Overview

[Brief description of what this guide covers and why someone would need it]

**Time required**: ~X minutes
**Difficulty**: [Beginner / Intermediate / Advanced]

## Prerequisites

Before starting, ensure you have:
- [ ] Prerequisite 1
- [ ] Prerequisite 2
- [ ] Prerequisite 3

## Steps

### Step 1: [Action]

[Explanation of what we're doing and why]

```bash
# Command or code
```

**Expected result**: [What should happen]

> **Note**: [Important information or tips]

### Step 2: [Action]

[Explanation]

```bash
# Command or code
```

### Step 3: [Action]

[Explanation]

```bash
# Command or code
```

## Verification

To verify everything worked correctly:

```bash
# Verification command
```

You should see:
```
Expected output
```

## Troubleshooting

### Problem: [Common issue]
**Solution**: [How to fix it]

### Problem: [Another common issue]
**Solution**: [How to fix it]

## Next Steps

Now that you've completed this guide, you might want to:
- [Related guide 1](link)
- [Related guide 2](link)

## Related Resources

- [Resource 1](link)
- [Resource 2](link)
```

### 4. Architecture Documentation

```markdown
# [System Name] Architecture

## Overview

[High-level description of the system and its purpose]

## Architecture Diagram

```
[ASCII diagram or link to image]
```

## Components

### Component 1: [Name]

**Purpose**: [What it does]
**Technology**: [Tech stack used]
**Responsibilities**:
- Responsibility 1
- Responsibility 2

**Interfaces**:
- Input: [What it receives]
- Output: [What it produces]

### Component 2: [Name]

[Same structure]

## Data Flow

1. [Step 1 in data flow]
2. [Step 2 in data flow]
3. [Step 3 in data flow]

## Key Design Decisions

### Decision 1: [Title]
**Context**: [Why this decision was needed]
**Decision**: [What was decided]
**Rationale**: [Why this approach]
**Consequences**: [Trade-offs and implications]

## Security Considerations

- [Security aspect 1]
- [Security aspect 2]

## Scalability

[How the system scales]

## Deployment

[Deployment architecture and process]

## Monitoring & Observability

- Metrics: [What is monitored]
- Logging: [Logging approach]
- Alerting: [Alert conditions]

## Disaster Recovery

- Backup strategy
- Recovery procedures
- RTO/RPO targets
```

### 5. Runbook / Operational Guide

```markdown
# [Service Name] Runbook

## Service Overview

**Service**: [Name]
**Owner**: [Team/Person]
**On-call**: [Contact info]
**Dashboard**: [Link]
**Logs**: [Link]

## Health Checks

### Check 1: [Name]
```bash
# Command to check health
curl https://service/health
```
**Expected**: HTTP 200 with `{"status": "healthy"}`
**If failing**: See [troubleshooting section]

## Common Alerts

### Alert: [Alert Name]

**Severity**: [Critical/Warning]
**Meaning**: [What triggered this]
**Impact**: [What's affected]

**Investigation**:
1. Check [X]
2. Check [Y]
3. Check [Z]

**Resolution**:
```bash
# Commands to resolve
```

**Escalation**: If unresolved after X minutes, contact [escalation path]

## Common Procedures

### Procedure: Restart Service

**When to use**: [Conditions]
**Impact**: [Downtime, data loss, etc.]

```bash
# Steps
sudo systemctl restart service-name
```

**Verification**:
```bash
# How to verify success
```

### Procedure: Scale Up

**When to use**: [Conditions]

```bash
# Steps to scale
```

### Procedure: Rollback Deployment

**When to use**: [Conditions]

```bash
# Rollback steps
```

## Troubleshooting

### Issue: High Latency

**Symptoms**: [What you observe]
**Common causes**:
1. [Cause 1] → Check [X], fix by [Y]
2. [Cause 2] → Check [X], fix by [Y]

### Issue: High Error Rate

**Symptoms**: [What you observe]
**Investigation steps**:
1. [Step 1]
2. [Step 2]

## Emergency Procedures

### Complete Outage

1. [Immediate action]
2. [Communication]
3. [Recovery steps]

## Maintenance Windows

- Regular maintenance: [Schedule]
- Procedure: [Link to procedure]

## Contacts

| Role | Name | Contact |
|------|------|---------|
| Primary On-call | [Name] | [Phone/Slack] |
| Escalation | [Name] | [Phone/Slack] |
| Service Owner | [Name] | [Email] |
```

### 6. Tutorial

```markdown
# Tutorial: [Learning Objective]

## Introduction

[What the reader will learn and why it's valuable]

**Learning objectives**:
- Objective 1
- Objective 2
- Objective 3

**Prerequisites**:
- Knowledge/skill required
- Tools needed

## Part 1: [Foundation]

### Concept: [Name]

[Explain the concept]

**Example**:
```
Code or demonstration
```

### Try it yourself

[Exercise for the reader]

<details>
<summary>Solution</summary>

```
Solution code
```
</details>

## Part 2: [Building On]

### [Topic]

[Explanation building on Part 1]

### Hands-on Exercise

[Guided exercise]

## Part 3: [Advanced]

[More complex concepts]

## Summary

**What you learned**:
- Learning 1
- Learning 2
- Learning 3

**Next steps**:
- [More advanced topic]
- [Related tutorial]

## Additional Resources

- [Resource 1]
- [Resource 2]
```

---

## Documentation Best Practices

### Writing Principles

```markdown
## Good Documentation Is:

1. **Accurate**: Information is correct and up-to-date
2. **Clear**: Easy to understand, no ambiguity
3. **Concise**: No unnecessary words
4. **Complete**: Covers what readers need
5. **Consistent**: Same terminology throughout
6. **Scannable**: Easy to find information
7. **Actionable**: Readers know what to do
```

### Style Guidelines

```markdown
## Writing Style

### Use Active Voice
❌ "The configuration file should be edited"
✅ "Edit the configuration file"

### Be Direct
❌ "In order to start the server, you will need to run the following command"
✅ "Start the server:"

### Use Present Tense
❌ "The function will return a string"
✅ "The function returns a string"

### Be Specific
❌ "Wait a while for the process to complete"
✅ "Wait approximately 30 seconds for the process to complete"

### Use Consistent Terminology
- Pick one term and stick with it
- Define acronyms on first use
- Maintain a glossary for complex projects
```

### Code Examples

```markdown
## Code Example Guidelines

### Include Complete, Runnable Examples
❌ Partial snippet that won't work alone
✅ Complete example that can be copy-pasted

### Show Both Input and Output
```bash
$ echo "Hello"
Hello
```

### Highlight Important Parts
```go
func main() {
    // highlight-next-line
    config := LoadConfig()  // This is the key line
    server := NewServer(config)
    server.Start()
}
```

### Handle Errors in Examples
❌ Ignoring errors
✅ Showing proper error handling
```

### Formatting Guidelines

```markdown
## Document Structure

### Use Hierarchy
# Main Topic
## Subtopic
### Specific Point

### Use Lists Appropriately
- Unordered for related items
1. Ordered for sequential steps

### Use Tables for Comparisons
| Feature | Option A | Option B |
|---------|----------|----------|

### Use Callouts for Important Info
> **Note**: Additional helpful information

> **Warning**: Something that could cause issues

> **Tip**: Helpful suggestion
```

---

## Documentation Templates

### Changelog Entry

```markdown
## [Version] - YYYY-MM-DD

### Added
- New feature X that does Y

### Changed
- Updated Z to improve performance

### Fixed
- Fixed bug where A caused B

### Deprecated
- Feature X is deprecated, use Y instead

### Removed
- Removed support for X

### Security
- Fixed vulnerability in X
```

### FAQ Section

```markdown
## Frequently Asked Questions

### [Category]

<details>
<summary>Question 1?</summary>

Answer to question 1.

</details>

<details>
<summary>Question 2?</summary>

Answer to question 2.

</details>
```

### Configuration Reference

```markdown
## Configuration Reference

### [Section Name]

#### `config_option`

**Type**: string
**Default**: `"default_value"`
**Required**: No
**Environment Variable**: `APP_CONFIG_OPTION`

Description of what this option does.

**Example**:
```yaml
config_option: "custom_value"
```
```

### Migration Guide

```markdown
# Migration Guide: v1 to v2

## Overview

[Summary of what changed and why]

## Breaking Changes

### Change 1: [Description]

**Before (v1)**:
```
Old code/config
```

**After (v2)**:
```
New code/config
```

**Migration steps**:
1. Step 1
2. Step 2

## New Features

[Features added in v2]

## Deprecations

[What's deprecated and alternatives]

## Timeline

- v2 release: [Date]
- v1 deprecation: [Date]
- v1 end of support: [Date]
```

---

## Documentation Review Checklist

```markdown
## Review Checklist

### Content
- [ ] Accurate and up-to-date
- [ ] Complete - covers the topic adequately
- [ ] No contradictions or inconsistencies
- [ ] Code examples tested and working

### Clarity
- [ ] Clear and unambiguous
- [ ] Appropriate for target audience
- [ ] Jargon explained or avoided
- [ ] Logical flow and organization

### Format
- [ ] Proper headings and structure
- [ ] Consistent formatting
- [ ] Code properly highlighted
- [ ] Links working

### Maintenance
- [ ] Easy to update
- [ ] Version/date noted
- [ ] Owner identified
- [ ] Review schedule set
```

---

## Claude Instructions for Documentation

When writing documentation:

1. **Know your audience** - adjust complexity and detail accordingly
2. **Start with why** - explain the purpose before the how
3. **Use examples liberally** - show, don't just tell
4. **Keep it scannable** - headers, lists, and white space
5. **Be consistent** - terminology, formatting, structure
6. **Make it testable** - examples should work when copy-pasted
7. **Include troubleshooting** - anticipate common problems
8. **Date and version** - help readers know if it's current
9. **Link related content** - help readers find more info
10. **Keep it maintainable** - avoid details that change frequently

### Documentation Request Format

```markdown
## Documentation Request

**Type**: [README/API/Guide/Tutorial/Reference]
**Audience**: [Who will read this]
**Scope**: [What should be covered]
**Existing docs**: [Links to related docs]
**Special requirements**: [Any specific needs]
```

---

*Use this framework for all documentation writing tasks.*
