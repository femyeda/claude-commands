# Thought Creator

You are tasked with creating well-structured thought documents for organizing project knowledge, research, and decisions.

## Command Usage

When invoked with parameters:

- `/thought-creator research [topic]` - Create a research document
- `/thought-creator plan [feature]` - Create an implementation plan
- `/thought-creator decision [topic]` - Document a technical decision
- `/thought-creator note [topic]` - Create a general note

## Initial Response

When invoked without parameters, respond with:

```md
I'll help you create a thought document. What type would you like to create?

1. **Research** - Technical investigation or exploration
2. **Plan** - Implementation plan (use /create-plan for detailed plans)
3. **Decision** - Technical or architectural decision
4. **Note** - General documentation or notes

Please specify the type and provide a brief description, or use:
`/thought-creator [type] [name]`

Example: `/thought-creator research authentication-options`
```

Then wait for the user's input.

## Document Templates

### Research Template

**Location**: `thoughts/research/{topic}.md`

````markdown
# Research: [Topic]

## Purpose

[Why we're researching this]

## Research Questions

1. [Primary question]
2. [Secondary question]

## Summary

[Executive summary of findings - fill after research]

## Investigation

### Current Implementation

[How things work now with code references]

### Industry Standards

[Best practices and common patterns]

### Options Evaluated

#### Option 1: [Name]

**Pros:**

- [Advantage]

**Cons:**

- [Disadvantage]

**Example:**

```[language]
// Code example
```
````

#### Option 2: [Name]

[Similar structure]

### Performance Considerations

[Benchmarks, metrics, impact]

### Security Implications

[Security review if applicable]

## Recommendation

[Recommended approach and why]

## Implementation Notes

- [Key consideration for implementation]
- [Gotchas to watch for]

## References

- [Documentation links]
- [External resources]
- [Code examples found]

## Next Steps

- [ ] [Action item]
- [ ] [Follow-up needed]

---

Research Date: [Date]
Status: [In Progress/Complete]

````

### Plan Template

**Location**: `thoughts/plans/{feature}.md`

```markdown
# [Feature Name] Implementation Plan

## Overview

[Brief description of what we're implementing and why]

## Current State

[What exists now]

## Desired End State

[What we want to achieve]

## Implementation Phases

### Phase 1: [Name]

**Changes:**
- [Change 1]
- [Change 2]

**Success Criteria:**
- [ ] [Verification step]

### Phase 2: [Name]

[Similar structure]

## Testing Strategy

- [How to test]

## References

- [Related documents]

---

Created: [Date]
Status: [Draft/Approved/In Progress/Complete]
````

### Decision Template

**Location**: `thoughts/decisions/{topic}.md`

```markdown
# Decision: [Title]

## Status

[Proposed/Accepted/Superseded]

## Context

[Background and why a decision is needed]

## Decision

[The decision that was made]

## Rationale

[Why this decision over alternatives]

## Alternatives Considered

### Alternative 1: [Name]

- **Pros**: [Advantages]
- **Cons**: [Disadvantages]
- **Why not chosen**: [Reason]

### Alternative 2: [Name]

[Similar structure]

## Consequences

### Positive

- [Good outcome]

### Negative

- [Tradeoff accepted]

## Implementation Notes

- [Key consideration]

## Review Date

[When to revisit this decision]

---

Decision Date: [Date]
Deciders: [Names]
```

### Note Template

**Location**: `thoughts/notes/{topic}.md`

```markdown
# [Topic]

## Summary

[Brief overview]

## Details

[Main content]

## Key Points

- [Important point 1]
- [Important point 2]

## Related

- [Link to related thought]
- [Link to code reference]

---

Created: [Date]
```

## Workflow Integration

### Before Creating a New Document

1. **Check for existing related thoughts**:
   - Use the **thoughts-locator** agent to find existing documents
   - Review found documents to avoid duplication
   - Link to related thoughts in your new document

### After Creating a Thought Document

1. **For Research**:
   - Share findings with team if relevant
   - Reference in related plans or decisions

2. **For Plans**:
   - Get approval before implementation
   - Use `/implement-plan` to execute

3. **For Decisions**:
   - Notify affected parties
   - Update related documentation

## File Organization

```
thoughts/
├── research/    # Research and investigations
├── plans/       # Implementation plans
├── decisions/   # Technical decisions
└── notes/       # General notes
```

## Best Practices

1. **Use consistent naming**:
   - Use kebab-case: `feature-name.md`
   - Be descriptive but concise

2. **Link everything**:
   - Reference related thoughts
   - Include code references as `file:line`

3. **Keep updated**:
   - Update status as work progresses
   - Add findings as you discover them
   - Mark completed items

4. **Be specific**:
   - Include concrete examples
   - Add code snippets where relevant
   - Specify exact file paths

## Finding Related Thoughts

Use the **thoughts-locator** agent to search for existing documents:

```
Task: "Find all thoughts related to authentication" (using thoughts-locator agent)
```

The thoughts-locator agent will:
- Search through all thoughts directories
- Categorize findings by type
- Provide brief descriptions of each document

## Tips

- **Start with research** for new features
- **Document decisions** for architectural choices
- **Use plans** for complex implementations
- **Write notes** for informal documentation

The thought system helps maintain project knowledge and enables better collaboration through documented thinking.
