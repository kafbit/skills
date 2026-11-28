---
name: deslop
description: Strip AI-generated code slop and perform surgical, behavior-preserving simplification on a branch diff or target module. Use before opening a PR, before code review, or when asked to deslop, clean up, or simplify code without changing behavior.
---

# Deslop & Surgical Simplification

Clean up AI-generated noise and unnecessary complexity while preserving exact behavior.

This skill operates on **your current branch diff** by default (or a specific file/module the user names). For whole-codebase architectural untangling, use a dedicated codebase-level refactor campaign instead.

## Golden rules

1. **Preserve behavior exactly:** never alter outputs, error codes, validation, permissions, accessibility, side effects, or edge-case semantics.
2. **Stay strictly in scope:** default to files touched in the current branch diff (`git diff <base>...HEAD` plus working-tree changes). Never perform drive-by refactors on unrelated files unless explicitly asked.
3. **Never mix refactor with features:** if cleaning up an existing module, keep functional changes in a separate step/commit.
4. **Readability beats clever brevity:** never collapse code into dense one-liners that are harder to debug or extend.

## Step 1: Identify the target

Determine the base branch from the repository (do not guess `main` if the repo targets `dev`), then inspect the changed files:

```bash
git status --short
git diff <base>...HEAD --stat
```

Read every modified human-authored file in full (skip generated files, lockfiles, and migrations). Knowing the surrounding file prevents breaking local conventions or leaving duplicated helpers behind.

## Step 2: Strip AI slop patterns

Inspect the changed code against each category and clean only what clearly earns removal or simplification:

### Comment slop
- Delete comments that restate what the next line does, narrate obvious control flow, paraphrase library/framework docs, or repeat another comment nearby.
- Remove decorative section banners (`// ==== Helpers ====`) and verbose prose padding.
- **Keep** comments that explain non-obvious *why*, rejected alternatives, external constraints, or failure modes, and keep required contract doc comments on load-bearing exports.

### Over-defensive boilerplate
- Remove redundant `try/catch` blocks on trusted internal paths that add no recovery or error mapping.
- Remove impossible null/type checks on values already guaranteed by boundary validation or types.
- Remove swallowed exceptions or fallback defaults that silently mask real failures.

### Type escape hatches
- Replace lazy `as any`, `as unknown as T`, or unnecessary non-null `!` assertions with proper narrowing or accurate types.
- Remove redundant inline type annotations that add noise where inference is already exact and clear.

### Unnecessary indirection & wrappers
- Collapse pass-through wrapper functions or components that only forward arguments unchanged.
- Inline single-use micro-helpers whose indirection hurts readability at the call site; keep a helper only when its name clarifies intent or it eliminates real duplication.
- Remove speculative options, flags, or extension points that have only one caller and one value.
- Delete dead code, unreachable branches, unused imports, and unused variables.

### Tangled control flow & duplication
- Flatten deeply nested `if/else` chains with early returns / guard clauses.
- Replace nested ternary expressions with clear `if/else`, `switch`, or a small lookup map.
- Check whether new helpers, hooks, or UI pieces duplicate something the repository already provides; reuse the existing shared implementation when its contract matches without losing validation or accessibility.

### Ephemeral artifacts & style drift
- Remove stray debug logs (`console.log`, `debugger`), temporary scratch files (`PLAN.md`, `SCRATCH.md`), and formatting or import styles inconsistent with the rest of the file.

## Step 3: Surgical refactor mode (when targeting an existing module)

When the user asks to simplify or refactor a specific existing module beyond the current diff:

1. Run its tests first to establish a green baseline (add a characterization test first if behavior is untested).
2. Apply one micro-transformation at a time: extract cohesive functions, flatten nesting, eliminate duplicate branches, or split over-budget files along responsibility boundaries.
3. Verify after each step; if tests fail or behavior drifts, revert that step and reassess.

## Step 4: Verify and report

Run the repository's fast verification loop on the files you touched (targeted/affected tests, typecheck, lint, format check). Do not bypass hooks or weaken checks.

Report in 2-5 concise bullets:
- Concrete cleanups made (file and what was removed or simplified).
- Exact verification commands run and their results.
