# CLAUDE-PLANNING.md - Project Planning & Task Breakdown Framework

> Framework for planning projects, breaking down work, estimating effort, and managing execution.
> Use this when starting new features, planning sprints, or organizing technical work.

---

## Planning Context

<!-- Fill in before starting planning -->
- **Project/Feature**: [What are you planning?]
- **Type**: [New Feature / Enhancement / Tech Debt / Bug Fix / Research]
- **Timeline**: [Deadline or target completion]
- **Team Size**: [Number of people involved]
- **Dependencies**: [External dependencies or blockers]

---

## Planning Hierarchy

```
Epic (Large initiative)
└── Feature (Deliverable piece of functionality)
    └── Story (User-facing value)
        └── Task (Technical work item)
            └── Subtask (Specific action)
```

---

## Work Breakdown Templates

### Epic Template

```markdown
# Epic: [Epic Name]

## Overview
**Objective**: [What we're trying to achieve]
**Business Value**: [Why this matters]
**Success Metrics**: [How we measure success]

## Scope
### In Scope
- [Included item 1]
- [Included item 2]

### Out of Scope
- [Excluded item 1]
- [Excluded item 2]

## Features
1. [Feature 1]: [Brief description]
2. [Feature 2]: [Brief description]
3. [Feature 3]: [Brief description]

## Dependencies
- [Dependency 1]: [Status]
- [Dependency 2]: [Status]

## Risks
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | H/M/L | H/M/L | [Strategy] |

## Timeline
- Planning complete: [Date]
- Development start: [Date]
- MVP ready: [Date]
- Full release: [Date]

## Team
- Tech Lead: [Name]
- Developers: [Names]
- QA: [Name]
- Product: [Name]
```

### Feature Template

```markdown
# Feature: [Feature Name]

## Summary
[One paragraph describing the feature]

## User Stories
1. As a [user type], I want [action] so that [benefit]
2. As a [user type], I want [action] so that [benefit]

## Acceptance Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

## Technical Requirements
- [Requirement 1]
- [Requirement 2]

## Design Notes
- [Key design decision 1]
- [Key design decision 2]

## Tasks
- [ ] [Task 1] - [Estimate]
- [ ] [Task 2] - [Estimate]
- [ ] [Task 3] - [Estimate]

## Estimate
- Development: [X days/points]
- Testing: [X days/points]
- Total: [X days/points]
```

### User Story Template

```markdown
# Story: [Story Title]

## Description
As a [user type],
I want [action/feature],
So that [benefit/value].

## Acceptance Criteria
**Given** [precondition]
**When** [action]
**Then** [expected result]

**Given** [precondition]
**When** [action]
**Then** [expected result]

## Technical Tasks
- [ ] [Task 1]
- [ ] [Task 2]
- [ ] [Task 3]

## Notes
- [Implementation note]
- [Edge case to consider]

## Definition of Done
- [ ] Code complete
- [ ] Tests written
- [ ] Code reviewed
- [ ] Documentation updated
- [ ] Deployed to staging
- [ ] QA passed
```

### Technical Task Template

```markdown
# Task: [Task Title]

## Objective
[What this task accomplishes]

## Details
[Technical details and approach]

## Subtasks
- [ ] [Subtask 1]
- [ ] [Subtask 2]
- [ ] [Subtask 3]

## Files to Modify
- `path/to/file1.go`
- `path/to/file2.go`

## Testing Requirements
- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing steps

## Estimate
[X hours/days]

## Notes
[Any additional context]
```

---

## Task Breakdown Techniques

### 1. Vertical Slicing

Break by delivering end-to-end value:

```markdown
## Feature: User Authentication

### Slice 1: Basic Login (MVP)
- [ ] Login form UI
- [ ] Login API endpoint
- [ ] Session creation
- [ ] Success redirect

### Slice 2: Registration
- [ ] Registration form UI
- [ ] Registration API
- [ ] Email validation
- [ ] Welcome email

### Slice 3: Password Reset
- [ ] Forgot password form
- [ ] Reset email sending
- [ ] Reset password page
- [ ] Password update API

### Slice 4: Enhanced Security
- [ ] Rate limiting
- [ ] Account lockout
- [ ] 2FA setup
- [ ] Audit logging
```

### 2. Horizontal Slicing (by layer)

Break by technical layer:

```markdown
## Feature: User Profile

### Layer 1: Database
- [ ] Create users table migration
- [ ] Create profiles table migration
- [ ] Add indexes

### Layer 2: Data Access
- [ ] User repository
- [ ] Profile repository
- [ ] Unit tests

### Layer 3: Business Logic
- [ ] User service
- [ ] Profile service
- [ ] Validation logic

### Layer 4: API
- [ ] User endpoints
- [ ] Profile endpoints
- [ ] Request/Response DTOs

### Layer 5: UI
- [ ] Profile page
- [ ] Edit profile form
- [ ] Avatar upload
```

### 3. INVEST Criteria

Good stories should be:

| Criteria | Description | Check |
|----------|-------------|-------|
| **I**ndependent | Can be developed without depending on others | [ ] |
| **N**egotiable | Details can be discussed and refined | [ ] |
| **V**aluable | Delivers value to users/stakeholders | [ ] |
| **E**stimable | Can reasonably estimate the effort | [ ] |
| **S**mall | Small enough to complete in one sprint | [ ] |
| **T**estable | Has clear criteria for testing | [ ] |

---

## Estimation Techniques

### T-Shirt Sizing

| Size | Complexity | Typical Duration | Example |
|------|------------|------------------|---------|
| XS | Trivial | < 2 hours | Config change |
| S | Simple | 2-4 hours | Small bug fix |
| M | Medium | 1-2 days | New endpoint |
| L | Large | 3-5 days | New feature |
| XL | Very Large | 1-2 weeks | Major component |
| XXL | Epic | > 2 weeks | Needs breakdown |

### Story Points (Fibonacci)

| Points | Complexity | Uncertainty | Reference |
|--------|------------|-------------|-----------|
| 1 | Trivial | None | Known solution |
| 2 | Simple | Low | Similar to past work |
| 3 | Moderate | Some | Clear approach |
| 5 | Complex | Moderate | Some unknowns |
| 8 | Very Complex | High | Significant unknowns |
| 13 | Highly Complex | Very High | Major exploration |
| 21+ | Too Large | — | Needs breakdown |

### Three-Point Estimation

```markdown
## Estimate: [Task Name]

**Optimistic (O)**: [Best case] hours/days
**Most Likely (M)**: [Realistic case] hours/days
**Pessimistic (P)**: [Worst case] hours/days

**Expected**: (O + 4M + P) / 6 = [Result] hours/days
**Standard Deviation**: (P - O) / 6 = [Result]
```

### Estimation Checklist

When estimating, consider:

- [ ] Core implementation time
- [ ] Test writing time
- [ ] Code review and iterations
- [ ] Documentation
- [ ] Deployment and verification
- [ ] Buffer for unknowns (typically 20-30%)
- [ ] Dependencies/blockers
- [ ] Context switching overhead
- [ ] Meetings/interruptions

---

## Sprint Planning

### Sprint Planning Template

```markdown
# Sprint [Number]: [Sprint Name]

## Sprint Goal
[One sentence describing what we're trying to achieve]

## Duration
- Start: [Date]
- End: [Date]
- Working days: [Number]

## Team Capacity
| Member | Availability | Points/Hours |
|--------|--------------|--------------|
| [Name] | 100% | [X] |
| [Name] | 80% | [X] |
| **Total** | | [X] |

## Committed Items

### Stories
| ID | Title | Points | Owner | Status |
|----|-------|--------|-------|--------|
| [ID] | [Title] | [X] | [Name] | Not Started |

### Bugs
| ID | Title | Priority | Owner |
|----|-------|----------|-------|

### Tech Debt
| ID | Title | Points | Owner |
|----|-------|--------|-------|

## Sprint Metrics
- Total points committed: [X]
- Velocity (last 3 sprints): [X]
- Confidence level: [High/Medium/Low]

## Risks & Dependencies
- [Risk/Dependency 1]
- [Risk/Dependency 2]

## Notes
- [Important consideration]
```

### Daily Standup Format

```markdown
## Standup - [Date]

### [Team Member Name]
**Yesterday**: [What was accomplished]
**Today**: [What will be worked on]
**Blockers**: [Any impediments]

### Action Items
- [ ] [Action] - Owner: [Name]
```

---

## Dependency Management

### Dependency Map

```markdown
## Dependency Analysis

### Internal Dependencies
```
[Task A] ──depends on──► [Task B]
    │
    └──depends on──► [Task C]
```

### External Dependencies
| Dependency | Owner | Status | ETA | Risk |
|------------|-------|--------|-----|------|
| [External API] | [Team] | In Progress | [Date] | Medium |
| [Design assets] | [Designer] | Complete | — | Low |

### Critical Path
1. [Task X] (blocks everything)
2. [Task Y] (blocks Task Z)
3. [Task Z]

### Parallel Workstreams
- Stream A: [Tasks that can run in parallel]
- Stream B: [Tasks that can run in parallel]
```

---

## Progress Tracking

### Kanban Board Columns

```
┌─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
│  Backlog    │  To Do      │ In Progress │  Review     │   Done      │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│             │             │             │             │             │
│  [Task]     │  [Task]     │  [Task]     │  [Task]     │  [Task]     │
│  [Task]     │  [Task]     │             │             │  [Task]     │
│             │             │             │             │             │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
```

### Progress Report Template

```markdown
# Progress Report: [Project/Sprint]
**Date**: [Date]
**Period**: [Start] - [End]

## Summary
[One paragraph status update]

## Progress
- Completed: [X/Y] items ([Z]%)
- In Progress: [X] items
- Blocked: [X] items

## Key Accomplishments
1. [Accomplishment 1]
2. [Accomplishment 2]

## Blockers & Risks
| Issue | Impact | Owner | Status |
|-------|--------|-------|--------|
| [Issue] | [Impact] | [Name] | [Status] |

## Next Period Focus
1. [Priority 1]
2. [Priority 2]

## Metrics
- Velocity: [X points]
- Burndown: [On track / Behind / Ahead]
- Bugs found: [X]
- Technical debt addressed: [X items]
```

---

## Risk Management

### Risk Register Template

```markdown
## Project Risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Owner | Status |
|----|------|------------|--------|-------|------------|-------|--------|
| R1 | [Risk description] | H/M/L | H/M/L | [1-9] | [Strategy] | [Name] | Open |

### Risk Scoring
- Likelihood: High=3, Medium=2, Low=1
- Impact: High=3, Medium=2, Low=1
- Score = Likelihood × Impact

### Risk Response Strategies
- **Avoid**: Change plans to eliminate risk
- **Mitigate**: Reduce likelihood or impact
- **Transfer**: Shift risk to third party
- **Accept**: Acknowledge and monitor
```

---

## Definition of Done

### Standard Definition of Done

```markdown
## Definition of Done Checklist

### Code Quality
- [ ] Code compiles without errors
- [ ] All linter warnings addressed
- [ ] No hardcoded values (uses config)
- [ ] Error handling implemented
- [ ] Logging added for debugging

### Testing
- [ ] Unit tests written (>80% coverage)
- [ ] Integration tests for critical paths
- [ ] All tests passing
- [ ] Edge cases covered
- [ ] Manual testing completed

### Review
- [ ] Code reviewed by peer
- [ ] Review comments addressed
- [ ] No critical/high issues open

### Documentation
- [ ] Code comments for complex logic
- [ ] API documentation updated
- [ ] README updated if needed
- [ ] Changelog entry added

### Deployment
- [ ] Deployed to staging
- [ ] Smoke tests passed on staging
- [ ] No regression detected
- [ ] Ready for production deploy
```

---

## Planning Templates

### Quick Feature Planning

```markdown
# Quick Plan: [Feature Name]

## Goal
[What we're building and why]

## Tasks
1. [ ] [Task] - [Estimate]
2. [ ] [Task] - [Estimate]
3. [ ] [Task] - [Estimate]

**Total Estimate**: [X hours/days]
**Target Completion**: [Date]
```

### Comprehensive Project Plan

```markdown
# Project Plan: [Project Name]

## Executive Summary
[2-3 sentence overview]

## Objectives
1. [Objective 1]
2. [Objective 2]
3. [Objective 3]

## Scope
### Included
### Excluded

## Phases
### Phase 1: [Name] ([Dates])
- Milestone: [Description]
- Deliverables: [List]

### Phase 2: [Name] ([Dates])
- Milestone: [Description]
- Deliverables: [List]

## Resources
### Team
### Tools
### Budget

## Timeline (Gantt)
| Task | Week 1 | Week 2 | Week 3 | Week 4 |
|------|--------|--------|--------|--------|
| [Task 1] | ████ | | | |
| [Task 2] | | ████ | ████ | |
| [Task 3] | | | ████ | ████ |

## Risks & Mitigations
## Success Criteria
## Communication Plan
```

---

## Claude Instructions for Planning

When helping with planning:

1. **Clarify objectives first** - understand what success looks like
2. **Ask about constraints** - timeline, resources, dependencies
3. **Break down appropriately** - not too big, not too small
4. **Consider risks** - identify and plan for what could go wrong
5. **Include buffer** - tasks usually take longer than expected
6. **Think about dependencies** - what blocks what?
7. **Make it actionable** - each task should be clear and doable
8. **Consider testing** - include time for quality assurance
9. **Plan for unknowns** - spike/research tasks when needed
10. **Keep it maintainable** - plans should be easy to update

### Planning Request Format

```markdown
## Planning Request

**What**: [What needs to be built/done]
**Why**: [Business context/value]
**When**: [Timeline/deadline]
**Who**: [Team/resources available]
**Constraints**: [Technical, business, or other constraints]

**Questions**:
- [Specific questions about scope]
- [Questions about approach]
```

---

*Use this framework for all project planning, task breakdown, and work organization.*
