# CLAUDE-DESIGN.md - System Design & Architecture Framework

> Framework for designing systems, creating architecture diagrams, defining flows, and making technical design decisions.
> Use this when planning new features, designing systems, or documenting technical architecture.

---

## Design Context

<!-- Fill in before starting design work -->
- **Project/Feature**: [What are you designing?]
- **Design Type**: [New system / Feature addition / Refactoring / Integration]
- **Scope**: [Component / Service / System / Platform]
- **Constraints**: [Time / Budget / Technology / Team]
- **Stakeholders**: [Who needs to approve/review this?]

---

## Design Process

### Phase 1: Requirements Gathering

```markdown
## Requirements Document

### Functional Requirements
| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | [Requirement] | Must/Should/Could | |
| FR-02 | [Requirement] | Must/Should/Could | |

### Non-Functional Requirements
| Category | Requirement | Target | Measurement |
|----------|-------------|--------|-------------|
| Performance | Response time | < 200ms | P95 latency |
| Scalability | Concurrent users | 10,000 | Load test |
| Availability | Uptime | 99.9% | Monthly |
| Security | Data encryption | AES-256 | Audit |
| Reliability | Data durability | 99.999% | Annual |

### Constraints
- **Technical**: [Existing tech stack, integrations required]
- **Business**: [Budget, timeline, compliance]
- **Organizational**: [Team skills, maintenance capacity]

### Assumptions
1. [Assumption about usage patterns]
2. [Assumption about data volume]
3. [Assumption about dependencies]

### Out of Scope
- [What this design does NOT cover]
```

### Phase 2: High-Level Design

```markdown
## System Overview

### Purpose
[What problem does this system solve?]

### Key Components
1. **[Component 1]**: [Responsibility]
2. **[Component 2]**: [Responsibility]
3. **[Component 3]**: [Responsibility]

### System Context Diagram
[Describe what external systems/users interact with this system]

### Data Flow Overview
[High-level description of how data moves through the system]
```

### Phase 3: Detailed Design

```markdown
## Component Design: [Component Name]

### Responsibility
[Single sentence describing what this component does]

### Interfaces
**Inputs**:
- [Input 1]: [Type, source, format]
- [Input 2]: [Type, source, format]

**Outputs**:
- [Output 1]: [Type, destination, format]
- [Output 2]: [Type, destination, format]

### Internal Structure
[Description of internal workings]

### Dependencies
- [Dependency 1]: [Why needed]
- [Dependency 2]: [Why needed]

### Error Handling
- [Error scenario 1]: [Handling strategy]
- [Error scenario 2]: [Handling strategy]
```

---

## Architecture Patterns

### Monolith vs Microservices Decision

```markdown
## Architecture Style Decision

### Current State
[Describe existing architecture]

### Requirements Analysis
| Factor | Monolith Fit | Microservices Fit |
|--------|--------------|-------------------|
| Team size | Small (<10) | Large (>10) |
| Deployment frequency | Low-Medium | High |
| Scalability needs | Uniform | Variable by component |
| Technology diversity | Single stack | Multiple stacks |
| Operational maturity | Lower | Higher |

### Recommendation
[Chosen approach with rationale]
```

### Common Patterns Reference

**Architectural Patterns:**
- **Layered Architecture**: Presentation → Business → Data Access → Database
- **Hexagonal/Ports & Adapters**: Core domain with pluggable adapters
- **Event-Driven**: Components communicate via events/messages
- **CQRS**: Separate read and write models
- **Saga Pattern**: Distributed transaction management
- **API Gateway**: Single entry point for clients

**Data Patterns:**
- **Repository Pattern**: Abstract data access
- **Unit of Work**: Track changes in transaction
- **Event Sourcing**: Store state as sequence of events
- **Database per Service**: Each service owns its data

**Integration Patterns:**
- **API-based**: REST, GraphQL, gRPC
- **Message-based**: Queue, Pub/Sub
- **Event-based**: Event streaming (Kafka)
- **File-based**: Batch file transfers

---

## Diagram Types & Templates

### 1. System Context Diagram (C4 Level 1)

```
Purpose: Show system boundaries and external interactions

┌─────────────────────────────────────────────────────────────┐
│                     SYSTEM CONTEXT                          │
│                                                             │
│    ┌──────────┐         ┌──────────────┐         ┌──────┐  │
│    │  User    │ ──────► │   System     │ ──────► │ Ext  │  │
│    │ (Actor)  │         │  (Our App)   │         │ API  │  │
│    └──────────┘         └──────────────┘         └──────┘  │
│                               │                             │
│                               ▼                             │
│                         ┌──────────┐                        │
│                         │ Database │                        │
│                         └──────────┘                        │
└─────────────────────────────────────────────────────────────┘

Elements to include:
- Users/Actors (who uses the system)
- The system being designed (black box)
- External systems (APIs, services, databases)
- Relationships (what flows between them)
```

### 2. Container Diagram (C4 Level 2)

```
Purpose: Show high-level technology choices and responsibilities

┌─────────────────────────────────────────────────────────────┐
│                    CONTAINER DIAGRAM                        │
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │   Web App   │    │   API       │    │  Worker     │     │
│  │  (React)    │───►│  (Go/Gin)   │───►│  (Go)       │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│                            │                  │             │
│                            ▼                  ▼             │
│                     ┌─────────────┐    ┌─────────────┐     │
│                     │  PostgreSQL │    │   Redis     │     │
│                     │  (Primary)  │    │  (Cache)    │     │
│                     └─────────────┘    └─────────────┘     │
└─────────────────────────────────────────────────────────────┘

Elements to include:
- Applications (web, mobile, desktop)
- Services (API, workers, schedulers)
- Data stores (databases, caches, file storage)
- Message queues
- Technology choices in parentheses
```

### 3. Component Diagram (C4 Level 3)

```
Purpose: Show internal structure of a container

┌─────────────────────────────────────────────────────────────┐
│                 API SERVICE COMPONENTS                      │
│                                                             │
│  ┌─────────────┐                                           │
│  │  HTTP       │                                           │
│  │  Handlers   │                                           │
│  └──────┬──────┘                                           │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  Services   │───►│ Repositories│───►│   Models    │     │
│  │  (Business) │    │ (Data)      │    │  (Domain)   │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────┐                                           │
│  │  External   │                                           │
│  │  Clients    │                                           │
│  └─────────────┘                                           │
└─────────────────────────────────────────────────────────────┘
```

### 4. Sequence Diagram

```
Purpose: Show interactions over time

┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐
│Client│     │ API  │     │Service│    │  DB  │
└──┬───┘     └──┬───┘     └──┬───┘     └──┬───┘
   │            │            │            │
   │ Request    │            │            │
   │───────────►│            │            │
   │            │ Validate   │            │
   │            │───────────►│            │
   │            │            │ Query      │
   │            │            │───────────►│
   │            │            │   Result   │
   │            │            │◄───────────│
   │            │  Response  │            │
   │            │◄───────────│            │
   │  Response  │            │            │
   │◄───────────│            │            │
   │            │            │            │

Use for:
- API call flows
- Authentication flows
- Error handling sequences
- Async processing
```

### 5. Data Flow Diagram

```
Purpose: Show how data moves and transforms

┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│  Input  │────►│ Process │────►│  Store  │────►│ Output  │
│  Source │     │  /Trans │     │         │     │         │
└─────────┘     └─────────┘     └─────────┘     └─────────┘
    │               │               │               │
    │ Raw Data      │ Validated     │ Persisted     │ Formatted
    │               │ Data          │ Data          │ Response

Elements:
- Data sources (where data originates)
- Processes (transformations, validations)
- Data stores (databases, caches)
- Data sinks (outputs, reports)
- Data flows (arrows with labels)
```

### 6. State Machine Diagram

```
Purpose: Show states and transitions

                    ┌─────────┐
                    │  START  │
                    └────┬────┘
                         │ create
                         ▼
                    ┌─────────┐
           ┌───────│ PENDING │───────┐
           │       └─────────┘       │
           │ approve                 │ reject
           ▼                         ▼
      ┌─────────┐              ┌─────────┐
      │ APPROVED│              │REJECTED │
      └────┬────┘              └─────────┘
           │ complete
           ▼
      ┌─────────┐
      │COMPLETED│
      └─────────┘

Use for:
- Order/workflow states
- User account states
- Document lifecycle
- Process states
```

### 7. Entity Relationship Diagram

```
Purpose: Show data model relationships

┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│    USER      │       │    ORDER     │       │   PRODUCT    │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ id (PK)      │       │ id (PK)      │       │ id (PK)      │
│ email        │       │ user_id (FK) │       │ name         │
│ name         │───1:N─│ status       │───N:M─│ price        │
│ created_at   │       │ total        │       │ stock        │
└──────────────┘       │ created_at   │       └──────────────┘
                       └──────────────┘

Relationships:
- 1:1 (One-to-One)
- 1:N (One-to-Many)
- N:M (Many-to-Many)
```

---

## Design Decision Record (ADR)

```markdown
# ADR-[NUMBER]: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-XXX]

## Context
[What is the issue that we're seeing that is motivating this decision?]

## Decision
[What is the change that we're proposing and/or doing?]

## Consequences

### Positive
- [Benefit 1]
- [Benefit 2]

### Negative
- [Drawback 1]
- [Drawback 2]

### Risks
- [Risk 1]: [Mitigation]
- [Risk 2]: [Mitigation]

## Alternatives Considered

### Alternative 1: [Name]
- **Description**: [What is it?]
- **Pros**: [Benefits]
- **Cons**: [Drawbacks]
- **Why not chosen**: [Reason]

### Alternative 2: [Name]
[Same structure]

## References
- [Link to relevant documentation]
- [Link to related ADRs]
```

---

## API Design

### REST API Design Template

```markdown
## API: [Resource Name]

### Base URL
`/api/v1/[resource]`

### Endpoints

#### List [Resources]
`GET /api/v1/resources`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| page | int | No | Page number (default: 1) |
| limit | int | No | Items per page (default: 20) |
| sort | string | No | Sort field |
| filter | string | No | Filter expression |

**Response:** `200 OK`
```json
{
  "data": [...],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```

#### Get [Resource]
`GET /api/v1/resources/:id`

**Response:** `200 OK`
```json
{
  "data": {
    "id": "...",
    "...": "..."
  }
}
```

#### Create [Resource]
`POST /api/v1/resources`

**Request Body:**
```json
{
  "field1": "value1",
  "field2": "value2"
}
```

**Response:** `201 Created`

#### Update [Resource]
`PUT /api/v1/resources/:id`

#### Delete [Resource]
`DELETE /api/v1/resources/:id`

**Response:** `204 No Content`

### Error Responses
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human readable message",
    "details": [...]
  }
}
```
```

### GraphQL Schema Template

```graphql
# Type Definition
type Resource {
  id: ID!
  field1: String!
  field2: Int
  related: [RelatedType!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

# Input Types
input CreateResourceInput {
  field1: String!
  field2: Int
}

input UpdateResourceInput {
  field1: String
  field2: Int
}

# Queries
type Query {
  resource(id: ID!): Resource
  resources(filter: ResourceFilter, pagination: Pagination): ResourceConnection!
}

# Mutations
type Mutation {
  createResource(input: CreateResourceInput!): Resource!
  updateResource(id: ID!, input: UpdateResourceInput!): Resource!
  deleteResource(id: ID!): Boolean!
}
```

---

## Database Schema Design

### Schema Design Template

```markdown
## Table: [table_name]

### Purpose
[What data does this table store?]

### Columns
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | Primary identifier |
| [column] | [type] | [constraints] | [description] |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | Creation time |
| updated_at | TIMESTAMP | NOT NULL | Last update time |

### Indexes
| Name | Columns | Type | Purpose |
|------|---------|------|---------|
| idx_[name] | [columns] | BTREE/GIN/etc | [why needed] |

### Foreign Keys
| Column | References | On Delete | On Update |
|--------|------------|-----------|-----------|
| [column] | [table]([column]) | CASCADE/SET NULL | CASCADE |

### Constraints
- [Constraint description]

### Sample Data
| id | field1 | field2 |
|----|--------|--------|
| ... | ... | ... |
```

### Migration Template

```sql
-- Migration: [description]
-- Version: [version_number]
-- Date: [date]

-- UP
CREATE TABLE [table_name] (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- columns
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_[name] ON [table_name] ([columns]);

-- DOWN
DROP TABLE IF EXISTS [table_name];
```

---

## Security Design

### Security Checklist

```markdown
## Security Assessment

### Authentication
- [ ] Authentication method defined (JWT, OAuth, API Key)
- [ ] Token expiration and refresh strategy
- [ ] Secure credential storage
- [ ] Multi-factor authentication (if required)

### Authorization
- [ ] Role-based access control (RBAC) defined
- [ ] Resource-level permissions
- [ ] API endpoint protection
- [ ] Admin access restrictions

### Data Protection
- [ ] Sensitive data identified
- [ ] Encryption at rest
- [ ] Encryption in transit (TLS)
- [ ] PII handling compliance

### Input Validation
- [ ] All inputs validated
- [ ] SQL injection prevention
- [ ] XSS prevention
- [ ] CSRF protection

### Audit & Logging
- [ ] Security events logged
- [ ] Audit trail for sensitive operations
- [ ] Log sanitization (no sensitive data)

### Infrastructure
- [ ] Network segmentation
- [ ] Secrets management
- [ ] Dependency vulnerability scanning
```

---

## Design Review Checklist

### Before Review
- [ ] Requirements documented and validated
- [ ] High-level design complete
- [ ] Key decisions documented (ADRs)
- [ ] Diagrams created and up-to-date
- [ ] Security considerations addressed
- [ ] Performance requirements addressed
- [ ] Error handling defined
- [ ] Testing strategy outlined

### Review Questions
1. Does the design meet all requirements?
2. Are the trade-offs acceptable?
3. Is the design implementable by the team?
4. Are there single points of failure?
5. How will this scale?
6. What could go wrong?
7. How will we monitor and debug this?
8. What's the migration/rollback strategy?

---

## Claude Instructions for Design Work

When helping with design:

1. **Understand the problem first** - ask clarifying questions about requirements
2. **Consider constraints** - technical, business, team, timeline
3. **Present options** with trade-offs, not just one solution
4. **Use appropriate diagram types** for the level of detail needed
5. **Document decisions** with rationale
6. **Think about failure modes** and how to handle them
7. **Consider operational aspects** - deployment, monitoring, debugging
8. **Keep it simple** - avoid over-engineering
9. **Make it reviewable** - clear documentation for stakeholders
10. **Plan for change** - design for evolution, not perfection

---

*Use this framework for any system design, architecture planning, or technical design work.*
