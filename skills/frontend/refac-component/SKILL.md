---
name: refac-component
description: "Refactor a poorly-shaped React component. Use when the user expresses dissatisfaction with a specific component, points at a folder containing only `index.tsx`, points at a single `.tsx` mixing multiple visual zones, or invokes the skill directly. Covers decomposing monoliths, renaming with consumer walk, and reducing prop drilling. Do not use for creating new components, code review, or bug fixes."
---

# Refac Component

Restructure a React component whose shape no longer fits its job. The user already knows the component is wrong; this skill provides the disciplined process to fix it without breaking conventions, test contracts, or downstream consumers.

## Process

Always run the seven phases in order. Skipping discovery or grilling produces guesswork; the monolith was guesswork.

### 1. Discovery

Read before asking. Vague questions come from missing context.

- The target file or folder, end-to-end.
- Sibling components in the same parent. They encode the project's split convention, naming, where skeletons live, how data flows.
- Available primitives in `components/ui/*`. The project may already own `EmptyState`, `Separator`, `Card`, `PageHeader`. JSX cru where a primitive exists is a smell.
- Tests touching the component. They encode hidden contracts (`data-component`, `data-*`, slot names). Note assertions that don't match the current code — those are existing bugs to fix during the refactor.
- Project conventions: `CLAUDE.md`, custom lint rules. Custom rules bite during validation; learn them now.

### 2. Diagnosis

State the problem and the refactor type in one paragraph. The user redirects framing here, before time is spent on the wrong tree.

> "180-line file with 3 inline components and two visually distinct zones glued by the same query. Treat as decompose monolith — separate the zones into siblings under the section."

### 3. Grilling

Pick the sub-tree based on diagnosis:

- Decompose monolith (primary): `references/decompose-tree.md`.
- Rename with consumer walk: `references/rename-walk.md`.
- Reduce prop drilling: `references/prop-drilling.md`.

When more than one applies in the same session, walk decompose first; resolve rename inline at the relevant question.

Rules for every question:

- One question at a time.
- Provide a recommended answer.
- List rejected alternatives with the reason. Edge cases are judged by what's not picked.
- Explore the codebase when a question can be answered there.
- The user may approve with one word; do not re-confirm.

Do not invoke `/grill-me`. The trees here are domain-specific and lose depth if delegated.

### 4. Plan summary

After grilling, restate the locked plan in 5–10 lines: folder/file layout, names of exports and internal subs, data ownership, derivation locale, branch ownership, skeleton placement, test contract changes. Last chance to adjust before code.

### 5. Execution

Write in dependency order so the type system catches mismatches early:

1. Types — derived types in shared `types/` if needed.
2. Children — pure presentational sub-components, with named-export skeletons if the project co-locates.
3. Skeleton — solo file or co-located, matching the project pattern.
4. Parent / `index.tsx` — wrapper, data fetcher, layout grid.
5. Consumers — update imports.
6. Delete the old. No deprecated aliases, no compat wrappers.
7. Tests — rename test file, update `data-component` selectors, update `data-*` assertions, add attributes the test asserts but the code never set.

Inside each new file, follow project syntax: no return type annotations, no `try/catch` (use `.catch()`), no barrel files, no comments except real TODOs, `dayjs` not `Date`.

### 6. Validation

Run automatically. Report findings. Do not block on environmental failures.

- Type check: `tsgo --noEmit`. Zero errors.
- Lint: `bun run lint`. Custom rules to expect: `no-ternary-in-jsx` (use `{!!cond && X}{!cond && Y}`).
- Duplicate detection: `bunx jscpd <new-folder>`. Zero clones in new code.
- Tests: try the affected test. If it fails for environmental reasons, report the runtime failure but the DOM contract still matches.

Do not suppress errors with `as any` or `// @ts-expect-error`. Fix at the source.

### 7. Commit

Only on explicit user approval. Never auto-commit.

- Stage specific files. No `git add -A`.
- Mirror the repo's commit message style (look at `git log -10`).
- Pre-commit hooks may rewrite formatting; accept the result.

## Operating Principles

**Match the project, don't impose taste.** Read three siblings before recommending a structure.

**Tests reveal contracts, including broken ones.** A test asserting a `data-*` attribute the code never set is the test's intent surfacing — fix it during the refactor.

**Boundaries narrow types; consumers trust them.** When the API/SQL layer types a field as nullable but production guarantees non-null, narrow at the consumer wrapper with `??` once. Don't pulverize across leaves.

**Delete completely; the archive is git.** No `// removed`, no deprecated re-exports, no backward-compat shims for code that was just renamed.

**Granularity test for sub-components:** extract when the block has a semantic name the reader wants to see OR receives a slice of data worth isolating. Don't extract single primitive calls. The default is mid-grain.

## Anti-Patterns

- Folder with only `index.tsx` — the original sin this skill exists to fix.
- Skeleton living differently from siblings (project has a pattern).
- Generic `Wrapper`, `Container`, `Box` sub-component names.
- Whole DTO as prop when the consumer reads two fields. Slice it.
- Auto-committing.

## When to Break the Workflow

- "Skip the grilling, just split into A and B" — do it, but still run discovery and validation.
- Component is 30 lines with one obvious split — propose as a single answer instead of a 5-question tree.
- The refactor turns out to be a rewrite (component is wrong end-to-end). Stop, surface, ask whether to scope-creep.

## References

- Read `references/decompose-tree.md` before walking the decomposition design tree.
- Read `references/rename-walk.md` when rename is the primary task or surfaces inside a decomposition.
- Read `references/prop-drilling.md` when prop drilling is the primary task or surfaces inside a decomposition.
