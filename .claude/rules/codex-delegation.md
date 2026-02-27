---
description: When and how to delegate tasks to Codex CLI via subagent
---

# Codex Delegation Rule

**Codex CLI (gpt-5.2-codex) is your highly capable supporter for deep reasoning tasks.**

---

## Context Management (CRITICAL)

**Always use subagent pattern to preserve main orchestrator context.**

| 状況 | 方法 |
|------|------|
| 設計相談 | サブエージェント経由（必須） |
| TDD実装支援 | サブエージェント経由（必須） |
| デバッグ分析 | サブエージェント経由（必須） |
| コードレビュー | サブエージェント経由（必須） |

```
┌──────────────────────────────────────────────────────────┐
│  Main Claude Code (Orchestrator)                         │
│  → Delegates to subagent                                 │
│  → Continues other work                                  │
│  → Receives concise summary                              │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │  Subagent (general-purpose)                         │ │
│  │  → Calls Codex CLI with full context               │ │
│  │  → Processes complete response                      │ │
│  │  → Returns key insights only                        │ │
│  └────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

---

## About Codex

Codex CLI is an AI with exceptional reasoning and task completion abilities.
Think of it as a trusted senior expert you should ALWAYS consult for non-trivial decisions.

**When facing design decisions, debugging, or implementation planning → Delegate to subagent → Subagent consults Codex.**

---

## When to Consult Codex (MUST)

### 1. Design Decisions
**Trigger**: Multiple implementation approaches, need trade-off analysis

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
Consult Codex about design choice:

Context:
- Vision: $(cat .dgic/vision.md)
- TechStack: $(cat .dgic/tech-stack.md)

Question: Should we use Option A or Option B for [feature]?

codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Compare Option A vs Option B for [feature].

Context:
[provide context]

Evaluate:
1. Technical validity
2. Scalability
3. Maintainability
4. Performance
5. Security

Recommendation with rationale (concise).
" 2>/dev/null

Return summary: Recommendation + 2-3 key reasons.
`
})
```

### 2. Code Review
**Trigger**: Implementation complete, need quality/optimization review

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
Codex code review for Story-XXX:

codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Review this implementation:

Story: [title]
Files: [changed files]

Evaluate:
1. Code quality
2. Performance
3. Security risks
4. Test coverage
5. Naming/structure

Report issues (Critical/Major/Minor) and suggestions.
" 2>/dev/null | tee .dgic/reviews/story-XXX-implementation-review.md

Return summary: Overall assessment + top 3 issues.
`
})
```

### 3. Debugging
**Trigger**: Error occurred, root cause not obvious

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
Debug analysis via Codex:

Error: [error message]
Code: [relevant code]
Context: [what was happening]

codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Analyze root cause and suggest fixes for:

Error: [error]
Code: [code]
Context: [context]

Provide:
1. Root cause
2. Fix strategy
3. Prevention measures
" 2>/dev/null

Return summary: Root cause + recommended fix.
`
})
```

### 4. TDD Implementation Support
**Trigger**: Red/Green/Refactor phases in `/asta:impl`

```typescript
// Red Phase - Test generation
runSubagent({
  type: 'general-purpose',
  prompt: `
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Story: [story content]
Design: $(cat .dgic/designs/story-XXX-design.md)

Generate failing tests (Red phase):
- Framework: [test framework]
- File: [test file path]
- Cover: normal cases, edge cases, error cases

Implement tests.
" 2>/dev/null
`
})

// Green Phase - Implementation
runSubagent({
  type: 'general-purpose',
  prompt: `
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Existing tests: $(cat [test file])

Implement minimal code to pass tests (Green phase):
- File: [implementation file]
- Keep it simple
- Just make tests pass

Implement.
" 2>/dev/null
`
})

// Refactor Phase
runSubagent({
  type: 'general-purpose',
  prompt: `
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Current implementation: $(cat [impl file])

Refactor (Refactor phase):
- Remove duplication
- Improve naming
- Extract functions
- Optimize performance
- Tests must still pass

Refactor.
" 2>/dev/null
`
})
```

---

## When NOT to Consult

Skip Codex for simple, straightforward tasks:

- Simple file edits (typo fixes, small changes)
- Following explicit user instructions
- Standard operations (git commit, running tests, linting)
- Tasks with obvious, single solutions
- Reading/searching files

---

## Language Protocol

**For optimal Codex performance, use English in queries:**

1. Ask Codex in **English** (AI models perform best in English)
2. Subagent receives response in **English**
3. Subagent processes and extracts key insights
4. Main receives summary, reports to user in **Japanese**

Example:
```typescript
// Good: English to Codex
"Compare authentication approaches: JWT vs Session. Recommend for REST API."

// Avoid: Japanese to Codex (works but may reduce performance)
"認証方式を比較してください：JWTとSession。REST APIに最適なものは？"
```

---

## Sandbox Modes

| Mode | Use Case | Files |
|------|----------|-------|
| `--sandbox read-only` | Analysis, review, debugging advice | Read only |
| `--sandbox workspace-write` | Implementation, refactoring, fixes | Read + Write |

**Default to `read-only` unless actual file changes are needed.**

---

## Parallel Execution (Optional)

For non-blocking work, use background execution:

```typescript
runSubagent({
  type: 'general-purpose',
  background: true,  // Non-blocking
  prompt: `...`
})

// Continue main work while subagent runs in background
// Subagent will report back when complete
```

---

## Output Management

**Subagent responsibilities:**
1. Call Codex with full context
2. Process complete Codex response
3. Save full output to file (if applicable): `.dgic/reviews/`
4. Extract key insights
5. Return concise summary to main (max 5-7 bullet points)

**Main orchestrator:**
- Receives summary only
- Context stays clean
- Can reference full file later if needed

---

## Integration with ASTA Workflow

### `/asta:design` (Step 5)
- **Codex reviews design** after Gemini research
- Input: Story + Design + Gemini findings
- Output: Technical validation + suggestions

### `/asta:impl` (All phases)
- **Red**: Codex generates tests
- **Green**: Codex implements minimal solution
- **Refactor**: Codex improves code
- **Step 6**: Codex reviews implementation

### `/asta:review` (Step 6)
- **Codex final review** before Story completion
- Input: Story + All changes + Tests
- Output: Approval/Issues + next actions

### `/asta:decision` (Step 3)
- **Codex evaluates** technical implications
- Input: Decision options + Gemini research
- Output: Technical recommendation

---

## Why Codex via Subagent?

- **Deep reasoning**: Complex analysis and problem-solving
- **Code expertise**: Implementation strategies and patterns
- **Context preservation**: Main stays lightweight
- **Consistency**: Same project context via DGIC structure
- **Parallel work**: Background execution keeps productivity high

---

## Quick Checklist

Before making a non-trivial decision, ask:

- [ ] Is this a design choice with trade-offs? → **Codex**
- [ ] Does this need debugging beyond obvious fixes? → **Codex**
- [ ] Is this implementation complex/risky? → **Codex**
- [ ] Should this be reviewed before merging? → **Codex**

**When in doubt, consult Codex via subagent. Better safe than sorry.**
