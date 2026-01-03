# CLAUDE-RESEARCH.md - Research & Investigation Framework

> Framework for conducting thorough research, gathering information, and producing actionable insights.
> Use this when you need to investigate topics, compare solutions, or gather evidence-based recommendations.

---

## Research Context

<!-- Fill in before starting research -->
- **Research Topic**: [What are you researching?]
- **Purpose**: [Why do you need this research?]
- **Decision Type**: [Technical choice / Business decision / Learning / Competitive analysis]
- **Time Constraint**: [Quick overview / Deep dive / Comprehensive study]
- **Output Format**: [Summary / Report / Comparison matrix / Recommendations]

---

## Research Types & Approaches

### 1. Technology Evaluation

Use when selecting tools, libraries, frameworks, or platforms.

**Evaluation Criteria Template:**
```
| Criteria            | Weight | Option A | Option B | Option C |
|---------------------|--------|----------|----------|----------|
| Performance         | [1-5]  |          |          |          |
| Learning Curve      | [1-5]  |          |          |          |
| Community Support   | [1-5]  |          |          |          |
| Documentation       | [1-5]  |          |          |          |
| Maintenance/Updates | [1-5]  |          |          |          |
| Cost                | [1-5]  |          |          |          |
| Integration Ease    | [1-5]  |          |          |          |
| Security            | [1-5]  |          |          |          |
| Scalability         | [1-5]  |          |          |          |
| Vendor Lock-in Risk | [1-5]  |          |          |          |
```

**Questions to Answer:**
- What problem does this solve?
- What are the alternatives?
- What is the total cost of ownership?
- What are the risks and mitigation strategies?
- Who else uses this and what are their experiences?
- What is the migration path if we need to switch?

### 2. Problem Investigation

Use when debugging issues or understanding why something isn't working.

**Investigation Framework:**
```
PROBLEM STATEMENT
├── What is happening? (Symptoms)
├── What should be happening? (Expected behavior)
├── When did it start? (Timeline)
├── What changed recently? (Potential triggers)
└── Who/what is affected? (Scope)

EVIDENCE GATHERING
├── Logs and error messages
├── Metrics and monitoring data
├── User reports
├── System state
└── Environmental factors

HYPOTHESIS FORMATION
├── Possible cause #1 → Evidence for/against
├── Possible cause #2 → Evidence for/against
└── Possible cause #3 → Evidence for/against

ROOT CAUSE ANALYSIS
├── Why did this happen?
├── Why wasn't it caught earlier?
└── What systemic issues contributed?

RESOLUTION
├── Immediate fix
├── Short-term mitigation
└── Long-term prevention
```

### 3. Competitive/Market Research

Use when analyzing competitors, market trends, or industry practices.

**Analysis Template:**
```
MARKET OVERVIEW
├── Market size and growth
├── Key trends
├── Major players
└── Entry barriers

COMPETITOR ANALYSIS
├── Competitor #1
│   ├── Strengths
│   ├── Weaknesses
│   ├── Key features
│   ├── Pricing model
│   └── Target audience
├── Competitor #2
│   └── [same structure]
└── Competitor #3
    └── [same structure]

DIFFERENTIATION OPPORTUNITIES
├── Unserved needs
├── Pain points not addressed
└── Potential unique value propositions

THREATS & RISKS
├── Competitive threats
├── Market risks
└── Technology disruption risks
```

### 4. Best Practices Research

Use when learning how to implement something properly.

**Research Structure:**
```
TOPIC OVERVIEW
├── What is it?
├── Why is it important?
└── When to use it?

INDUSTRY STANDARDS
├── Official guidelines
├── RFC/Specifications
└── Compliance requirements

COMMON APPROACHES
├── Approach #1 (Pros/Cons)
├── Approach #2 (Pros/Cons)
└── Approach #3 (Pros/Cons)

REAL-WORLD IMPLEMENTATIONS
├── Case study #1
├── Case study #2
└── Lessons learned

RECOMMENDED APPROACH
├── For our context
├── Implementation steps
└── Pitfalls to avoid
```

### 5. Feasibility Study

Use when evaluating if something is possible/practical.

**Assessment Framework:**
```
TECHNICAL FEASIBILITY
├── Required capabilities
├── Available resources
├── Technical constraints
├── Dependencies
└── Risk assessment

OPERATIONAL FEASIBILITY
├── Process changes required
├── Training needs
├── Support requirements
└── Integration with existing workflows

ECONOMIC FEASIBILITY
├── Development costs
├── Operational costs
├── Expected benefits
├── ROI timeline
└── Cost-benefit analysis

TIMELINE FEASIBILITY
├── Required milestones
├── Critical path
├── Resource availability
└── External dependencies

RECOMMENDATION
├── Go / No-Go / Conditional
├── Key conditions
└── Risk mitigation plan
```

---

## Research Process

### Phase 1: Define Scope

```markdown
## Research Scope Definition

### Primary Question
[The main question this research should answer]

### Secondary Questions
1. [Supporting question 1]
2. [Supporting question 2]
3. [Supporting question 3]

### Out of Scope
- [What we're NOT researching]
- [Boundaries of this investigation]

### Success Criteria
- [How will we know the research is complete?]
- [What quality standards must be met?]

### Stakeholders
- [Who needs this information?]
- [Who will make decisions based on this?]
```

### Phase 2: Information Gathering

**Source Categories:**
1. **Primary Sources**: Official documentation, specifications, direct experiments
2. **Secondary Sources**: Articles, tutorials, blog posts, case studies
3. **Tertiary Sources**: Summaries, comparisons, review aggregations
4. **Community Sources**: Forums, discussions, GitHub issues, Stack Overflow

**Source Evaluation (CRAAP Test):**
- **Currency**: Is the information recent enough?
- **Relevance**: Does it apply to our context?
- **Authority**: Is the source credible?
- **Accuracy**: Is the information verifiable?
- **Purpose**: Is there bias to consider?

### Phase 3: Analysis & Synthesis

```markdown
## Key Findings

### Finding #1: [Title]
- **Summary**: [One-sentence summary]
- **Evidence**: [Supporting data/sources]
- **Confidence Level**: [High/Medium/Low]
- **Implications**: [What this means for us]

### Finding #2: [Title]
[Same structure]

## Patterns & Themes
- [Common theme across findings]
- [Contradictions discovered]
- [Gaps in available information]

## Confidence Assessment
- **High confidence areas**: [What we're sure about]
- **Uncertain areas**: [What needs more investigation]
- **Unknown unknowns**: [What we might be missing]
```

### Phase 4: Recommendations

```markdown
## Recommendations

### Primary Recommendation
[Main recommended action]

**Rationale**: [Why this is recommended]
**Prerequisites**: [What needs to be in place]
**Risks**: [Potential downsides]
**Mitigation**: [How to address risks]

### Alternative Options
1. **Option A**: [Description]
   - Pros: [List]
   - Cons: [List]
   - When to choose: [Conditions]

2. **Option B**: [Description]
   - [Same structure]

### Next Steps
1. [Immediate action]
2. [Short-term action]
3. [Long-term action]

### Open Questions
- [Questions that couldn't be answered]
- [Areas needing further research]
```

---

## Research Output Templates

### Quick Summary (1-pager)

```markdown
# [Topic] Research Summary

**Date**: [Date]
**Researcher**: [Name]
**Purpose**: [Why this was researched]

## TL;DR
[2-3 sentence summary of key finding and recommendation]

## Key Findings
1. [Finding 1]
2. [Finding 2]
3. [Finding 3]

## Recommendation
[Primary recommendation with brief rationale]

## Next Steps
- [ ] [Action item 1]
- [ ] [Action item 2]

## Sources
- [Key source 1]
- [Key source 2]
```

### Comparison Matrix

```markdown
# [Topic] Comparison

| Aspect | Option A | Option B | Option C | Winner |
|--------|----------|----------|----------|--------|
| [Criterion 1] | | | | |
| [Criterion 2] | | | | |
| [Criterion 3] | | | | |
| **Overall** | | | | |

## Detailed Analysis

### Option A: [Name]
**Best for**: [Use case]
**Avoid if**: [Conditions]
[Detailed notes]

### Option B: [Name]
[Same structure]

## Recommendation
[Which option for which situation]
```

### Deep Dive Report

```markdown
# [Topic] Research Report

**Version**: 1.0
**Date**: [Date]
**Author**: [Name]
**Status**: [Draft/Review/Final]

## Executive Summary
[Half-page summary for decision-makers]

## Table of Contents
1. Introduction
2. Methodology
3. Findings
4. Analysis
5. Recommendations
6. Appendix

## 1. Introduction
### Background
### Objectives
### Scope

## 2. Methodology
### Research Approach
### Sources Used
### Limitations

## 3. Findings
### Finding 1
### Finding 2
### Finding 3

## 4. Analysis
### Synthesis
### Implications
### Trade-offs

## 5. Recommendations
### Primary Recommendation
### Implementation Plan
### Risk Mitigation

## 6. Appendix
### Raw Data
### Source List
### Glossary
```

---

## Claude Instructions for Research

When conducting research:

1. **Clarify the question** before diving in - understand what decision this supports
2. **Search broadly first**, then go deep on promising areas
3. **Cite sources** and note confidence levels
4. **Present trade-offs** rather than single "right" answers
5. **Distinguish facts from opinions** from your analysis
6. **Flag uncertainties** and information gaps
7. **Tailor depth** to the time constraint and decision importance
8. **Provide actionable recommendations** with clear rationale
9. **Structure output** using appropriate template above
10. **Suggest follow-up** research if scope was limited

### Research Quality Checklist

- [ ] Primary question clearly answered
- [ ] Multiple perspectives considered
- [ ] Sources are credible and recent
- [ ] Findings are evidence-based
- [ ] Trade-offs clearly explained
- [ ] Recommendations are actionable
- [ ] Confidence levels indicated
- [ ] Gaps and limitations acknowledged

---

## Research Request Format

When requesting research from Claude, use this format:

```markdown
## Research Request

**Topic**: [What to research]
**Context**: [Why you need this / background]
**Questions**:
1. [Specific question 1]
2. [Specific question 2]

**Constraints**:
- Time/depth: [Quick/Standard/Deep]
- Focus areas: [Specific aspects to prioritize]
- Output format: [Summary/Comparison/Report]

**Known Information**:
- [What you already know]
- [Assumptions to validate or challenge]
```

---

*Use this framework whenever you need to investigate, compare, or make informed decisions.*
