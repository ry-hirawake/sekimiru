---
description: When and how to delegate research tasks to Gemini CLI via subagent
---

# Gemini Delegation Rule

**Gemini CLI (gemini-3-pro-preview) is your research specialist with 1M token context.**

---

## Context Management (CRITICAL)

**Always use subagent pattern. Gemini output is typically large and consumes main context.**

| 状況 | 方法 |
|------|------|
| ライブラリ調査 | サブエージェント経由（必須） |
| ベストプラクティス調査 | サブエージェント経由（必須） |
| コードベース分析 | サブエージェント経由（必須） |
| 技術スタック選定 | サブエージェント経由（必須） |

```
┌──────────────────────────────────────────────────────────┐
│  Main Claude Code (Orchestrator)                         │
│  → Delegates research to subagent                        │
│  → Continues other work                                  │
│  → Receives concise findings                             │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │  Subagent (general-purpose)                         │ │
│  │  → Calls Gemini CLI for research                    │ │
│  │  → Saves full output to .claude/docs/research/      │ │
│  │  → Returns key findings only                        │ │
│  └────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

---

## About Gemini

Gemini CLI excels at:
- **1M token context window** — Analyze entire codebases
- **Google Search grounding** — Access latest information
- **Fast exploration** — Quick overview before deep work

Think of Gemini as your research assistant for gathering and synthesizing information.

**When you need research → Delegate to subagent → Subagent consults Gemini.**

---

## Gemini vs Codex: Choose the Right Tool

| Task | Codex | Gemini |
|------|-------|--------|
| Design decisions | ✓ | |
| Debugging | ✓ | |
| Code implementation | ✓ | |
| Trade-off analysis | ✓ | |
| Large codebase understanding | | ✓ |
| Pre-implementation research | | ✓ |
| Latest docs/library research | | ✓ |
| Best practices survey | | ✓ |

**Simple rule: Research → Gemini, Reasoning → Codex**

---

## When to Consult Gemini (MUST)

### 1. Pre-Implementation Research
**Trigger**: Before designing Story, need to understand best practices

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
Research for Story-XXX via Gemini:

Context:
- Vision: $(cat .dgic/vision.md)
- TechStack: $(cat .dgic/tech-stack.md)
- Constraints: $(cat .dgic/constraints.md)

gemini -p "
Research best practices for [feature] (2026 standards).

Context:
[provide context]

Research:
1. Industry standard approaches
2. Similar implementations (GitHub, Stripe, Google examples)
3. Security considerations (OWASP, etc.)
4. Performance optimization points
5. Common pitfalls and solutions
6. Recommended libraries/tools

Format: Markdown with code examples.
" 2>/dev/null | tee .claude/docs/research/story-XXX-research.md

Return summary (5-7 bullets):
- Key findings
- Recommended approach
- Important caveats
`
})
```

### 2. Library Comparison
**Trigger**: Need to choose between libraries/frameworks

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
Compare [Library A] vs [Library B] via Gemini:

gemini -p "
Compare [Library A] vs [Library B] for [use case] (2026).

Evaluate:
1. Adoption (major companies, OSS projects)
2. Performance benchmarks
3. Learning curve
4. Community activity
5. Future outlook
6. [Project-specific constraints]

Recommend with rationale.
" 2>/dev/null | tee .claude/docs/research/library-comparison-[topic].md

Return summary: Recommendation + 3 key reasons.
`
})
```

### 3. Best Practices Survey
**Trigger**: Need to understand current best practices for a feature

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
Survey best practices for [feature] via Gemini:

gemini -p "
Research best practices for [feature] implementation (2026).

Cover:
1. Security standards (OWASP, etc.)
2. Industry patterns
3. Example implementations (major services)
4. Anti-patterns to avoid
5. Code examples

Format: Structured markdown.
" 2>/dev/null | tee .claude/docs/research/best-practices-[topic].md

Return summary: Top 3 practices + key warnings.
`
})
```

### 4. Technology Selection
**Trigger**: Choosing between technical options

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
Research technology options for [domain] via Gemini:

Project context:
- Vision: $(cat .dgic/vision.md)
- TechStack: $(cat .dgic/tech-stack.md)
- Constraints: $(cat .dgic/constraints.md)

gemini -p "
Research options for [domain].

Context: [provide context]

Provide:
1. Major options (3-5 choices)
2. Characteristics of each
3. Pros and cons
4. Recommendation with rationale
5. Reference URLs

Format: Comparison table + summary.
" 2>/dev/null | tee .claude/docs/research/tech-selection-[topic].md

Return summary: Recommended option + why.
`
})
```

---

## When NOT to Consult

Skip Gemini for:

- **Design decisions** → Use Codex instead
- **Code implementation** → Use Codex instead
- **Debugging** → Use Codex instead
- **Simple file operations** → Do directly
- **Running tests/linting** → Do directly

---

## Language Protocol

**For optimal Gemini performance, use English in queries:**

1. Ask Gemini in **English** (AI models perform best in English)
2. Subagent receives response in **English**
3. Subagent saves full output to file
4. Subagent extracts key findings
5. Main receives summary, reports to user in **Japanese**

Example:
```typescript
// Good: English to Gemini
"Research authentication best practices for REST APIs in 2026. Include OWASP recommendations."

// Works but may reduce performance: Japanese
"REST APIの認証ベストプラクティスを調査してください（2026年版）。OWASP推奨事項を含めてください。"
```

**Note**: Gemini can handle Japanese well, but English typically yields more comprehensive results due to broader English content availability.

---

## Output Management

**Subagent responsibilities:**
1. Call Gemini with research question
2. Save **full output** to `.claude/docs/research/[topic].md`
3. Extract key findings
4. Return concise summary to main (5-7 bullet points)

**Main orchestrator:**
- Receives summary only
- Context stays clean
- Can reference full research file later

**Research file naming convention:**
```
.claude/docs/research/
├── story-001-authentication-research.md
├── story-002-payment-research.md
├── library-comparison-state-management.md
├── best-practices-jwt-2026.md
└── tech-selection-database.md
```

---

## Parallel Execution (Optional)

For non-blocking research, use background execution:

```typescript
runSubagent({
  type: 'general-purpose',
  background: true,  // Non-blocking
  prompt: `...Gemini research...`
})

// Continue main work while subagent researches in background
// Subagent will report findings when complete
```

---

## Integration with ASTA Workflow

### `/asta:design` (Step 3)
- **Gemini researches** best practices before design
- Input: Story requirements + project context
- Output: Industry standards, examples, recommendations
- Saved to: `.claude/docs/research/story-XXX-research.md`

### `/asta:decision` (Step 2)
- **Gemini researches** options for technical decision
- Input: Decision question + context
- Output: Industry standards, comparisons, examples
- Then: Codex evaluates findings (Step 3)

### Ad-hoc Research
- **Gemini researches** any topic during development
- Output saved for future reference
- Available to all team members

---

## Gemini CLI Commands Reference

For use within subagents:

```bash
# Basic research
gemini -p "research question" 2>/dev/null

# Codebase analysis (includes current directory context)
gemini -p "question about codebase" --include-directories . 2>/dev/null

# JSON output (for structured data)
gemini -p "question" --output-format json 2>/dev/null
```

---

## Integration with Codex

**Typical ASTA workflow: Gemini → Codex**

```
Step 1: Gemini Research
├─ Industry standards
├─ Best practices
├─ Example implementations
└─ Saved to .claude/docs/research/

Step 2: Codex Evaluation
├─ Reads Gemini research
├─ Technical assessment
├─ Project-specific recommendation
└─ Design decision
```

Example:
```typescript
// Step 1: Gemini research
runSubagent({
  type: 'general-purpose',
  prompt: `gemini research... save to .claude/docs/research/auth-research.md`
})

// Step 2: Codex evaluation (uses Gemini results)
runSubagent({
  type: 'general-purpose',
  prompt: `
RESEARCH=$(cat .claude/docs/research/auth-research.md)

codex exec... "Given Gemini research: $RESEARCH
Evaluate for our project and recommend..."
`
})
```

---

## Why Gemini via Subagent?

- **1M token context**: Process massive documentation at once
- **Google Search**: Access latest information
- **Fast exploration**: Quick overview before deep implementation
- **Knowledge sharing**: Research saved for entire team
- **Context preservation**: Main orchestrator stays lightweight

---

## Quick Checklist

Before starting design or implementation, ask:

- [ ] Do I need industry standards/best practices? → **Gemini**
- [ ] Should I compare libraries/frameworks? → **Gemini**
- [ ] Is there recent documentation to review? → **Gemini**
- [ ] Do I need codebase-wide understanding? → **Gemini**

After Gemini research:
- [ ] Technical evaluation needed? → **Codex**
- [ ] Ready to design? → Proceed with design
- [ ] Need more research? → Another Gemini query

**Use Gemini to gather, Codex to analyze, Claude to orchestrate.**
