---
name: implement-review
description: Quality-gated code generation with parallel architecture and code reviews
homepage: https://github.com/ziggythebot/ghostclaw-implement-review
emoji: ✅
tags: [code-quality, review, testing, ci-cd, validation, agent-workflow]
metadata:
  clawdbot:
    requires:
      bins:
        - node
        - npm
        - git
---

# Implement-Review Loop

**Optional skill** — adds a quality-gated implementation loop for code generation tasks. Inspired by Smithers' review loop pattern.

## What it does

Wraps code generation tasks with a validation cycle:

```
Implement → Validate → Review (parallel) → Fix → Repeat
```

## When to use

- Building new skills for GhostClaw
- Generating marketing pages that need to avoid "LLM box reversion"
- Creating Remotion animations or video code
- Any task where code quality matters before deployment

## How it works

1. **Implement**: Generate code (Claude/Sonnet)
2. **Validate**: Run tests/linters if available. **Skip review if validation fails** — saves tokens.
3. **Review**: Two parallel agents review:
   - **Architecture review** (Claude Opus) — checks patterns, structure, maintainability
   - **Code review** (Haiku) — checks syntax, edge cases, bugs
4. **Fix**: Original agent addresses all issues
5. **Repeat**: Continue until approved or max iterations (default: 3)

## Key features

- **Smart skipping**: Don't waste tokens reviewing broken code
- **Parallel reviews**: Catch different issue types with different models
- **Structured feedback**: Issues categorized by severity with file locations
- **Iteration limit**: Prevents infinite loops

## Configuration

Set iteration limit and review models in the task prompt:

```
/implement-review --iterations 5 --strict
```

## Phase 1: Pre-flight

Check if already applied:

```bash
grep -q "implement-review" $GHOSTCLAW_GLOBAL_DIR/.ghostclaw/state.yaml
```

If found, skill is already installed.

## Phase 2: Apply

This skill doesn't modify core code — it's invoked as a wrapper around tasks.

No code changes needed. Just document usage in CLAUDE.md:

```markdown
## Implement-Review Loop

Use `/implement-review` to wrap code generation with quality gates:

\`\`\`
/implement-review "Build a new marketing page for gold.services homepage"
\`\`\`

The agent will:
1. Generate code
2. Run validation (tests/linters)
3. Get parallel reviews (architecture + code)
4. Fix issues
5. Repeat until approved (max 3 iterations)
```

## Phase 3: Test

Test the loop with a simple task:

```bash
# Test with a simple code generation task
echo "Create a hello world function in JavaScript" | /implement-review
```

Verify:
- Code is generated
- Validation runs (if applicable)
- Reviews complete in parallel
- Fixes are applied
- Loop terminates

## Phase 4: Document

Add to main CLAUDE.md:

```markdown
### Quality-gated code generation

Use `/implement-review` for tasks requiring validation:

- New skills: `/implement-review "Build /new-skill that does X"`
- Marketing pages: `/implement-review "Create pricing page avoiding LLM boxes"`
- Animations: `/implement-review "Build Remotion video for product launch"`

Max 3 iterations by default. Skip with `--skip-review` for quick drafts.
```

## Usage examples

**Build a skill:**
```
/implement-review "Create /email-digest skill that sends weekly summaries"
```

**Generate a page:**
```
/implement-review "Build landing page for GOLD Services following Variant guidelines"
```

**Create animation:**
```
/implement-review "Generate Remotion video with gold bar spinning animation"
```

**Quick draft (skip review):**
```
/implement-review --skip-review "Quick prototype of auth flow"
```

## Implementation notes

The skill spawns three agents:
- **Implementer** (Sonnet) — generates code
- **Architecture Reviewer** (Opus) — checks patterns
- **Code Reviewer** (Haiku) — checks correctness

Parallel reviews run simultaneously to minimize latency.

Validation commands are auto-detected:
- `npm test` if package.json exists
- `npm run lint` if .eslintrc exists
- Custom validation via `--validate "command"`

## Cost considerations

- Each iteration: ~$0.10-0.30 depending on code size
- Parallel reviews double review cost but save time
- Skipping review on validation failures saves 50% tokens
- Max iterations prevent runaway costs

## Future enhancements

- [ ] Support custom review criteria
- [ ] Integration with Qodo for org-level rules
- [ ] Persist review history to learn common issues
- [ ] Auto-fix common issues without full iteration
