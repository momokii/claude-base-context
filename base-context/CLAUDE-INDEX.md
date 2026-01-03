# CLAUDE Framework Index

> Master index for all CLAUDE.md framework files.
> Use this guide to understand which framework to use for different tasks.

---

## Quick Reference

| Task Type | Framework File | When to Use |
|-----------|----------------|-------------|
| Golang coding | `CLAUDE.md` | Writing Go code, following Go best practices |
| Research & investigation | `CLAUDE-RESEARCH.md` | Comparing options, investigating issues, gathering info |
| System design & architecture | `CLAUDE-DESIGN.md` | Planning systems, creating diagrams, API design |
| Code review | `CLAUDE-REVIEW.md` | Reviewing PRs, quality assessment, security audit |
| Debugging & troubleshooting | `CLAUDE-DEBUG.md` | Finding bugs, incident response, root cause analysis |
| Project planning | `CLAUDE-PLANNING.md` | Breaking down work, sprint planning, estimation |
| Documentation | `CLAUDE-DOCS.md` | Writing READMEs, API docs, guides, runbooks |
| Refactoring | `CLAUDE-REFACTOR.md` | Improving code quality, reducing tech debt |
| Brainstorming & ideation | `CLAUDE-IDEATION.md` | Generating ideas, creative problem-solving |
| DevOps & infrastructure | `CLAUDE-DEVOPS.md` | CI/CD, deployment, monitoring, IaC |

---

## Framework Files

### 🔧 CLAUDE.md
**Purpose**: Golang-specific coding standards and best practices

**Use for**:
- Writing new Go code
- Understanding Go conventions
- Code structure and organization
- Testing patterns in Go
- Performance optimization

**Key sections**:
- Project structure
- Naming conventions
- Error handling patterns
- Context usage
- Dependency injection
- Testing best practices

---

### 🔍 CLAUDE-RESEARCH.md
**Purpose**: Systematic research and investigation

**Use for**:
- Technology evaluation
- Problem investigation
- Competitive analysis
- Best practices research
- Feasibility studies

**Key sections**:
- Research types & approaches
- Investigation frameworks
- Source evaluation
- Output templates

---

### 📐 CLAUDE-DESIGN.md
**Purpose**: System design and architecture planning

**Use for**:
- Designing new systems
- Creating architecture diagrams
- API design
- Database schema design
- Architecture Decision Records (ADRs)

**Key sections**:
- Design process phases
- Diagram templates (C4, sequence, ERD)
- API design patterns
- Security design checklist

---

### 👁️ CLAUDE-REVIEW.md
**Purpose**: Code review and quality assessment

**Use for**:
- Pull request reviews
- Security audits
- Quality assessments
- Performance reviews

**Key sections**:
- Review checklists (correctness, security, performance)
- Comment templates
- Review process
- Quality metrics

---

### 🐛 CLAUDE-DEBUG.md
**Purpose**: Debugging and incident response

**Use for**:
- Bug investigation
- Performance issues
- Production incidents
- Root cause analysis

**Key sections**:
- DERP debugging method
- Common bug categories
- Debugging tools & techniques
- Incident response templates
- 5 Whys analysis

---

### 📋 CLAUDE-PLANNING.md
**Purpose**: Project planning and task management

**Use for**:
- Feature planning
- Sprint planning
- Work breakdown
- Estimation
- Progress tracking

**Key sections**:
- Work breakdown templates
- Estimation techniques
- Sprint planning templates
- Risk management
- Definition of done

---

### 📝 CLAUDE-DOCS.md
**Purpose**: Documentation writing

**Use for**:
- README files
- API documentation
- How-to guides
- Architecture docs
- Runbooks

**Key sections**:
- Documentation templates
- Writing best practices
- Style guidelines
- Review checklist

---

### ♻️ CLAUDE-REFACTOR.md
**Purpose**: Code improvement and refactoring

**Use for**:
- Code cleanup
- Technical debt reduction
- Modernization
- Performance improvement

**Key sections**:
- Code smells & remedies
- Refactoring patterns
- Safety checklist
- Technical debt management

---

### 💡 CLAUDE-IDEATION.md
**Purpose**: Brainstorming and creative problem-solving

**Use for**:
- Feature ideation
- Solution exploration
- Creative problem-solving
- Innovation sessions

**Key sections**:
- Ideation techniques (SCAMPER, Six Hats, etc.)
- Idea evaluation frameworks
- Session templates
- Idea documentation

---

### 🚀 CLAUDE-DEVOPS.md
**Purpose**: DevOps, CI/CD, and infrastructure

**Use for**:
- CI/CD pipeline setup
- Infrastructure as Code
- Deployment strategies
- Monitoring setup
- Security automation

**Key sections**:
- Pipeline templates (GitHub Actions, GitLab CI)
- Dockerfile best practices
- Terraform patterns
- Kubernetes manifests
- Deployment strategies
- Monitoring & alerting

---

## Combining Frameworks

Many tasks benefit from combining multiple frameworks:

### New Feature Development
1. **CLAUDE-PLANNING.md** → Break down the feature into tasks
2. **CLAUDE-DESIGN.md** → Design the architecture
3. **CLAUDE.md** → Implement following best practices
4. **CLAUDE-REVIEW.md** → Review the implementation
5. **CLAUDE-DOCS.md** → Document the feature

### Technical Investigation
1. **CLAUDE-RESEARCH.md** → Research the problem space
2. **CLAUDE-DEBUG.md** → If investigating a bug
3. **CLAUDE-IDEATION.md** → Generate solution options
4. **CLAUDE-DESIGN.md** → Design the chosen solution

### Production Incident
1. **CLAUDE-DEBUG.md** → Investigate and resolve
2. **CLAUDE-DOCS.md** → Document the incident (postmortem)
3. **CLAUDE-REFACTOR.md** → If code changes needed
4. **CLAUDE-DEVOPS.md** → If infrastructure changes needed

### Code Modernization
1. **CLAUDE-REVIEW.md** → Assess current state
2. **CLAUDE-REFACTOR.md** → Plan and execute refactoring
3. **CLAUDE.md** → Ensure new code follows best practices
4. **CLAUDE-DEVOPS.md** → Update CI/CD if needed

---

## How to Use These Frameworks

### In Claude Code / CLI

```bash
# Reference the framework in your prompt
cat CLAUDE.md | claude "Review this code following the guidelines"

# Or copy to your project and reference
cp ~/frameworks/CLAUDE.md ./CLAUDE.md
```

### In Claude Chat / API

1. Paste the relevant framework content at the start of your conversation
2. Or reference specific sections when asking questions
3. Combine frameworks by including multiple in context

### In Your Project

1. Copy relevant frameworks to your project root
2. Name the primary one `CLAUDE.md`
3. Include others as `CLAUDE-[TYPE].md`
4. Claude will reference these automatically

---

## Customization

### Adding Project-Specific Context

Each framework has placeholder sections for project-specific information:

```markdown
## Project-Specific Notes

<!-- Add your project context here -->
- Team conventions
- Specific tools used
- Business domain context
- Historical decisions
```

### Creating Custom Frameworks

Use these as templates to create your own:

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

---

## Best Practices

### Do
- ✅ Choose the most relevant framework for your task
- ✅ Combine frameworks when tasks span multiple areas
- ✅ Customize frameworks with project-specific details
- ✅ Keep frameworks updated as practices evolve
- ✅ Use framework templates as starting points

### Don't
- ❌ Include all frameworks when only one is needed
- ❌ Follow frameworks rigidly when context requires flexibility
- ❌ Skip frameworks entirely—they capture valuable patterns
- ❌ Forget to update frameworks when you learn something new

---

## File Locations

```
frameworks/
├── CLAUDE-INDEX.md      # This file - master index
├── CLAUDE.md            # Go coding standards
├── CLAUDE-RESEARCH.md   # Research & investigation
├── CLAUDE-DESIGN.md     # System design & architecture
├── CLAUDE-REVIEW.md     # Code review & quality
├── CLAUDE-DEBUG.md      # Debugging & troubleshooting
├── CLAUDE-PLANNING.md   # Project planning & tasks
├── CLAUDE-DOCS.md       # Documentation writing
├── CLAUDE-REFACTOR.md   # Code refactoring
├── CLAUDE-IDEATION.md   # Brainstorming & ideas
└── CLAUDE-DEVOPS.md     # DevOps & infrastructure
```

---

*Updated: [DATE]*
*Version: 1.0*
