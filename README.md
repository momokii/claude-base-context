# Claude Base Context Framework

> A comprehensive collection of context files and frameworks for optimizing AI-assisted software development with Claude.

## Overview

This repository contains a curated set of markdown framework files designed to provide structured context and guidance to Claude (Anthropic's AI assistant) when working on software development tasks. These frameworks help ensure consistent, high-quality outputs across various development scenarios.

**What it does:**
- Provides standardized templates and checklists for common development tasks
- Encodes best practices and coding standards in AI-readable format
- Enables consistent workflows across projects and teams
- Reduces ambiguity in AI-assisted development

**Who it's for:**
- Software engineers using Claude Code or Claude API
- Development teams wanting standardized AI interactions
- Individual developers seeking better AI assistance
- Organizations building AI-augmented development workflows

## Quick Start

### 1. Choose Your Framework

Different tasks require different frameworks. Use this quick guide:

| Task | Framework File |
|------|----------------|
| Writing Go code | [base-context/CLAUDE.md](base-context/CLAUDE.md) |
| Research & investigation | [base-context/CLAUDE-RESEARCH.md](base-context/CLAUDE-RESEARCH.md) |
| System design & architecture | [base-context/CLAUDE-DESIGN.md](base-context/CLAUDE-DESIGN.md) |
| Code review | [base-context/CLAUDE-REVIEW.md](base-context/CLAUDE-REVIEW.md) |
| Debugging & troubleshooting | [base-context/CLAUDE-DEBUG.md](base-context/CLAUDE-DEBUG.md) |
| Project planning | [base-context/CLAUDE-PLANNING.md](base-context/CLAUDE-PLANNING.md) |
| Documentation | [base-context/CLAUDE-DOCS.md](base-context/CLAUDE-DOCS.md) |
| Refactoring | [base-context/CLAUDE-REFACTOR.md](base-context/CLAUDE-REFACTOR.md) |
| Brainstorming & ideation | [base-context/CLAUDE-IDEATION.md](base-context/CLAUDE-IDEATION.md) |
| DevOps & infrastructure | [base-context/CLAUDE-DEVOPS.md](base-context/CLAUDE-DEVOPS.md) |

### 2. Use with Claude Code / CLI

```bash
# Reference a framework directly in your prompt
cat base-context/CLAUDE.md | claude "Review this code following the guidelines"

# Copy to your project directory
cp base-context/CLAUDE.md ./CLAUDE.md

# Claude will automatically use it as context
```

### 3. Use in Claude Chat / API

1. Copy the contents of the relevant framework file
2. Paste it at the beginning of your conversation
3. Proceed with your task

### 4. Customize for Your Project

Each framework has placeholder sections marked with `<!-- Fill in... -->`. Update these with:
- Project-specific conventions
- Team practices and preferences
- Business domain context
- Historical decisions and rationale

### 5. Combine Multiple Frameworks (Optional)

For complex tasks requiring multiple frameworks, use the [Markdown Context Combiner](utils/md-combiner-prompt.md) to create a unified context document. This is especially useful when:
- Working on full feature development (planning + design + implementation)
- Handling production incidents (debugging + documentation + refactoring)
- Conducting technical investigations (research + ideation + design)

## Project Structure

```
claude-base-md/
├── base-context/           # Framework files
│   ├── CLAUDE-INDEX.md     # Master index of all frameworks
│   ├── CLAUDE.md           # Golang coding standards
│   ├── CLAUDE-RESEARCH.md  # Research & investigation
│   ├── CLAUDE-DESIGN.md    # System design & architecture
│   ├── CLAUDE-REVIEW.md    # Code review & quality
│   ├── CLAUDE-DEBUG.md     # Debugging & troubleshooting
│   ├── CLAUDE-PLANNING.md  # Project planning & tasks
│   ├── CLAUDE-DOCS.md      # Documentation writing
│   ├── CLAUDE-REFACTOR.md  # Code refactoring
│   ├── CLAUDE-IDEATION.md  # Brainstorming & ideas
│   └── CLAUDE-DEVOPS.md    # DevOps & infrastructure
├── utils/                  # Utility scripts and prompts
│   └── md-combiner-prompt.md  # Universal prompt for combining frameworks
└── README.md               # This file
```

## Framework Details

### CLAUDE.md - Golang Coding Standards

**Purpose:** Golang-specific coding standards and best practices

**Use when:**
- Writing new Go code
- Understanding Go conventions
- Organizing Go projects
- Writing Go tests
- Optimizing Go performance

**Key sections:**
- Project structure (standard Go layout)
- Naming conventions (packages, variables, functions)
- Error handling patterns (wrapping, sentinel errors)
- Context usage rules
- Dependency injection patterns
- Concurrency patterns (goroutines, channels, worker pools)
- Testing strategies (table-driven tests, mocking)
- Logging with structured logging
- HTTP API patterns
- Database patterns (repository pattern, transactions)
- Performance guidelines
- Security checklist

### CLAUDE-RESEARCH.md - Research & Investigation

**Purpose:** Systematic research and investigation framework

**Use when:**
- Evaluating technologies or tools
- Investigating problems
- Competitive analysis
- Researching best practices
- Feasibility studies

**Key sections:**
- Research types (technology evaluation, problem investigation, market research)
- Investigation frameworks
- Source evaluation (CRAAP test)
- Output templates (quick summary, comparison matrix, deep dive report)
- Research process phases

### CLAUDE-DESIGN.md - System Design & Architecture

**Purpose:** System design and architecture planning

**Use when:**
- Designing new systems
- Creating architecture diagrams
- Designing APIs
- Planning database schemas
- Documenting architecture decisions

**Key sections:**
- Design process (requirements, high-level, detailed design)
- Architecture patterns reference
- Diagram templates (C4, sequence, data flow, state machine, ERD)
- Architecture Decision Record (ADR) template
- API design templates (REST, GraphQL)
- Database schema design templates
- Security design checklist

### CLAUDE-REVIEW.md - Code Review & Quality Assessment

**Purpose:** Code review and quality assessment framework

**Use when:**
- Reviewing pull requests
- Conducting security audits
- Assessing code quality
- Performance reviews

**Key sections:**
- Review checklists (correctness, security, performance, maintainability, style)
- Comment templates with severity levels
- Review process (before, during, after)
- Code quality metrics
- Specialized review checklists (API, database migration, config)

### CLAUDE-DEBUG.md - Debugging & Troubleshooting

**Purpose:** Debugging and incident response framework

**Use when:**
- Investigating bugs
- Handling performance issues
- Managing production incidents
- Conducting root cause analysis

**Key sections:**
- DERP debugging method
- Common bug categories and investigation approaches
- Debugging tools and techniques
- Incident response templates
- Root cause analysis (5 Whys, fishbone diagram)
- Debug session log template

### CLAUDE-PLANNING.md - Project Planning & Task Management

**Purpose:** Project planning and task breakdown framework

**Use when:**
- Planning features
- Sprint planning
- Breaking down work
- Estimating effort
- Tracking progress

**Key sections:**
- Planning hierarchy (Epic -> Feature -> Story -> Task)
- Work breakdown templates
- Task breakdown techniques (vertical slicing, horizontal slicing, INVEST)
- Estimation techniques (T-shirt sizing, story points, three-point)
- Sprint planning templates
- Dependency management
- Risk management
- Definition of done

### CLAUDE-DOCS.md - Documentation Writing

**Purpose:** Documentation writing framework

**Use when:**
- Writing READMEs
- Creating API documentation
- Writing how-to guides
- Creating architecture docs
- Writing runbooks

**Key sections:**
- Documentation type templates (README, API, how-to, architecture, runbook, tutorial)
- Writing best practices
- Style guidelines
- Code example guidelines
- Documentation templates (changelog, FAQ, configuration reference, migration guide)
- Documentation review checklist

### CLAUDE-REFACTOR.md - Code Refactoring & Improvement

**Purpose:** Code improvement and refactoring framework

**Use when:**
- Improving code quality
- Reducing technical debt
- Modernizing codebases
- Performance optimization through refactoring

**Key sections:**
- Refactoring principles (Boy Scout Rule, when to refactor)
- Code smells and remedies (with before/after examples)
- Refactoring patterns (extract interface, replace conditional, etc.)
- Refactoring workflow
- Technical debt management
- Code quality metrics
- Common refactoring scenarios

### CLAUDE-IDEATION.md - Brainstorming & Idea Generation

**Purpose:** Brainstorming and creative problem-solving framework

**Use when:**
- Feature ideation
- Solution exploration
- Creative problem-solving
- Innovation sessions

**Key sections:**
- Ideation techniques (classic brainstorming, SCAMPER, Six Thinking Hats, How Might We, Crazy Eights, reverse brainstorming, first principles)
- Idea evaluation frameworks
- Solution exploration templates
- Constraint-based ideation
- Ideation session templates
- Idea documentation templates

### CLAUDE-DEVOPS.md - DevOps & Infrastructure

**Purpose:** DevOps, CI/CD, and infrastructure framework

**Use when:**
- Setting up CI/CD pipelines
- Infrastructure as Code
- Deployment strategies
- Monitoring setup
- Security automation

**Key sections:**
- CI/CD pipeline design
- Pipeline templates (GitHub Actions, GitLab CI)
- Dockerfile best practices
- Infrastructure as Code (Terraform patterns)
- Deployment strategies (blue-green, canary, rolling)
- Kubernetes manifests
- Monitoring & observability (metrics, alerting)
- Security practices
- Operational checklists

## Combining Frameworks

Many complex tasks benefit from combining multiple frameworks. You have two options:

### Option 1: Sequential Use (Simple)

Use frameworks one at a time as you progress through your task:

#### New Feature Development
1. **CLAUDE-PLANNING.md** -> Break down the feature
2. **CLAUDE-DESIGN.md** -> Design the architecture
3. **CLAUDE.md** -> Implement with best practices
4. **CLAUDE-REVIEW.md** -> Review the implementation
5. **CLAUDE-DOCS.md** -> Document the feature

#### Production Incident
1. **CLAUDE-DEBUG.md** -> Investigate and resolve
2. **CLAUDE-DOCS.md** -> Write postmortem
3. **CLAUDE-REFACTOR.md** -> Fix underlying code issues
4. **CLAUDE-DEVOPS.md** -> Address infrastructure issues

#### Technical Investigation
1. **CLAUDE-RESEARCH.md** -> Research the problem
2. **CLAUDE-DEBUG.md** -> Debug if investigating a bug
3. **CLAUDE-IDEATION.md** -> Generate solutions
4. **CLAUDE-DESIGN.md** -> Design the fix

### Option 2: Combined Context (Advanced)

For complex tasks requiring multiple frameworks simultaneously, use the **Markdown Context Combiner** to create a single, unified context document.

#### Why Combine Context?

- **Single source of truth** - All relevant guidance in one document
- **Better context retention** - AI maintains focus across all frameworks
- **Reduced repetition** - Claude understands the full scope from the start
- **Consistent workflow** - Unified approach across framework boundaries

#### How to Combine Frameworks

A ready-to-use prompt template is available at [utils/md-combiner-prompt.md](utils/md-combiner-prompt.md).

**Quick Start:**

```bash
# 1. Get the combiner prompt
cat utils/md-combiner-prompt.md

# 2. Copy the template, fill in your details, and use with Claude
cat base-context/CLAUDE-PLANNING.md base-context/CLAUDE-DESIGN.md base-context/CLAUDE.md | claude "
[PASTE THE COMBINER PROMPT WITH YOUR CUSTOMIZATIONS]
"
```

**What the combiner does:**

1. **Analyzes workflow relationships** between frameworks
2. **Creates unified structure** with logical flow
3. **Removes duplicates** while preserving unique content
4. **Adds cross-references** where frameworks overlap
5. **Generates table of contents** for easy navigation
6. **Includes usage guide** specific to your task

**Example:**

```
## Files to Combine
base-context/CLAUDE-PLANNING.md, base-context/CLAUDE-DESIGN.md, base-context/CLAUDE.md

## My Task
I am building a new user authentication system with login, registration, and password reset.

## Additional Notes
- Focus on security-related sections
- Include database design patterns
- Emphasize testing patterns
```

See [utils/md-combiner-prompt.md](utils/md-combiner-prompt.md) for the complete prompt template and more examples.

## Best Practices

### DO
- Choose the most relevant framework for your task
- Combine frameworks when tasks span multiple areas
- Customize frameworks with project-specific details
- Keep frameworks updated as practices evolve
- Use framework templates as starting points

### DON'T
- Include all frameworks when only one is needed
- Follow frameworks rigidly when context requires flexibility
- Skip frameworks entirely—they capture valuable patterns
- Forget to update frameworks when learning new practices

## Customization Guide

Each framework file contains placeholder sections for customization:

```markdown
## Project-Specific Notes

<!-- Add your project context here -->
- Team conventions
- Specific tools used
- Business domain context
- Historical decisions
```

### Adding Language-Specific Frameworks

Use [CLAUDE.md](base-context/CLAUDE.md) as a template for other languages:

1. Copy `CLAUDE.md`
2. Rename to `CLAUDE-[LANGUAGE].md` (e.g., `CLAUDE-PYTHON.md`)
3. Update language-specific conventions
4. Replace Go examples with your language
5. Update reference in `CLAUDE-INDEX.md`

### Creating Custom Frameworks

```markdown
# CLAUDE-[CUSTOM].md - [Description] Framework

> [Purpose statement]
> Use this when [use cases]

---

## Context
<!-- Fill in before starting -->

---

## [Main Sections]

---

## Templates

---

## Checklists

---

## Claude Instructions

When helping with [task type]:
1. [Instruction]
2. [Instruction]
...

---

*Use this framework for [specific tasks].*
```

## Integration Examples

### Example 1: Setting Up a New Go Project

```bash
# 1. Copy the Go framework to your project
cp base-context/CLAUDE.md ./CLAUDE.md

# 2. Customize the project overview section
# Edit CLAUDE.md and fill in:
#   - Project Name
#   - Go Version
#   - Description
#   - Type (API/CLI/Library/etc.)

# 3. Use Claude with the context
claude "Create a user service following the patterns in CLAUDE.md"
```

### Example 2: Planning a Feature

```bash
# 1. Use the planning framework
cat base-context/CLAUDE-PLANNING.md | claude "
Help me plan a user authentication feature with:
- Login/logout
- Password reset
- Email verification
"

# 2. Then use design framework for architecture
cat base-context/CLAUDE-DESIGN.md | claude "
Design the authentication system architecture
"

# 3. Finally implement with Go standards
cat base-context/CLAUDE.md | claude "
Implement the authentication system
"
```

### Example 3: Debugging an Issue

```bash
# 1. Start with debugging framework
cat base-context/CLAUDE-DEBUG.md | claude "
Help me debug this issue:
[Describe problem with error messages, logs, etc.]
"

# 2. If code changes are needed, switch to refactor
cat base-context/CLAUDE-REFACTOR.md | claude "
Refactor the problematic code following best practices
"
```

## Contributing

Contributions are welcome! To add or improve frameworks:

1. **Fork the repository**
2. **Create a branch** for your changes
3. **Follow the framework template structure**
4. **Include examples and templates**
5. **Update CLAUDE-INDEX.md** if adding new frameworks
6. **Submit a pull request**

### Contribution Guidelines

- Keep frameworks focused and specific
- Include practical examples
- Use consistent formatting across files
- Maintain the template structure
- Update documentation for changes

## Version History

- **v1.0** - Initial release with 10 framework files covering major development scenarios

## License

This project is provided as-is for use in AI-assisted development. Feel free to modify and adapt for your needs.

## Support

For questions or issues:
- Review the framework files in [base-context/](base-context/)
- Check [CLAUDE-INDEX.md](base-context/CLAUDE-INDEX.md) for guidance on which framework to use
- Refer to individual framework documentation

## Acknowledgments

These frameworks are designed to work with Claude (Anthropic) and are based on industry best practices for software development, code review, testing, DevOps, and documentation.

---

**Last Updated:** 2026-01-02

**Quick Links:**
- [Framework Index](base-context/CLAUDE-INDEX.md)
- [Golang Framework](base-context/CLAUDE.md)
- [Research Framework](base-context/CLAUDE-RESEARCH.md)
- [Design Framework](base-context/CLAUDE-DESIGN.md)
- [Review Framework](base-context/CLAUDE-REVIEW.md)
- [Debug Framework](base-context/CLAUDE-DEBUG.md)
- [Planning Framework](base-context/CLAUDE-PLANNING.md)
- [Documentation Framework](base-context/CLAUDE-DOCS.md)
- [Refactor Framework](base-context/CLAUDE-REFACTOR.md)
- [Ideation Framework](base-context/CLAUDE-IDEATION.md)
- [DevOps Framework](base-context/CLAUDE-DEVOPS.md)
