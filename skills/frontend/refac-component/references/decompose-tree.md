# Decompose Monolith — Design Tree

Five questions, walked in order. Each unlocks the next: file layout (Q3) cannot be settled before knowing whether the component is one thing or N (Q1).

For every question:

- One question at a time.
- Provide a recommendation upfront.
- List rejected alternatives with the reason.
- Explore the codebase if the answer is already there.
- The user may approve with one word.

## Q1 — Mental Model

What is this component, conceptually?

| Option | Meaning | When |
|--------|---------|------|
| (a) One cohesive thing | Internally messy, single visual story | Refactor is purely stylistic |
| (b) N sibling widgets | Distinct zones glued by section/wrapper, share a query | Default for two visually independent zones |
| (c) Multiple unrelated sections | Wrapper offers no real grouping | Rare — break apart at parent route |

The signal for (b): each zone has its own headline/badge/content/action, can be named separately, and one could disappear without the other becoming nonsense.

## Q2 — Data and Layout Ownership

Only load-bearing if (b) was chosen.

- **Who fetches?** Single query at the parent. Children fetching their own slice causes duplicate cache miss and out-of-sync renders.
- **Who owns the layout?** Parent owns grid, divider, spacing. Children render content and trust the parent to position. Children do not know they have a sibling.
- **Where does the section title live?** Outside the data boundary (`AsyncSection`), so it does not pulse during load.
- **Where does the aggregated skeleton live?** At the parent. May compose per-child skeletons or be a single shape — match siblings.

The slice rule: parent passes typed slices to each child (`<GoalSummary salesToday={...} goalGap={...} />`), not the whole DTO. Slices make children's contracts visible at the call site.

## Q3 — File Layout

| Shape | When |
|-------|------|
| Folder + `index.tsx` + named siblings | ≥ 2 components, coherent group |
| Flat single file | One component |
| Flat with prefix (`home-foo-bar.tsx` at parent level) | Only when the project already does this |

A folder with only `index.tsx` is the original anti-pattern. If decomposition leaves a folder of one file, collapse to flat.

Skeleton placement: look at siblings. Either co-located (named export `FooSkeleton`) or solo file (`market-skeleton.tsx`). Never differ from siblings.

Internal sub-components are private to their file: short names (`GoalHeadline`, `OpportunityHeader`), no file prefix. Exported components match the file name (`market-goal-summary.tsx` → `MarketGoalSummary`).

## Q4 — Granularity

The spectrum:

| Level | Description | Default |
|-------|-------------|---------|
| (A) | Each named visual zone is a sub-component receiving its typed slice | Recommended |
| (B) | Maximalist — every block over 3 lines becomes a sub | Rejected — diluted, hard to read |
| (C) | Only extract where there is logic/computation | Rejected when the user wants visible structure |

The extraction test:

> Extract when the block has a semantic name the reader wants to see, OR receives a slice of data worth isolating. Do not extract a single `<Badge>` call — the JSX is already self-describing.

```tsx
// Extract: switches between two layouts, formats currency
function GoalHeadline({ targetReached, salesToday, goalGap }: Props) {
  return (
    <h3 className="...">
      {!!targetReached && <>{formatCurrency(salesToday, ...)}<br />vendidos hoje</>}
      {!targetReached && <>Faltam {formatCurrency(goalGap, ...)}<br />pra meta</>}
    </h3>
  )
}

// Do not extract: single primitive call, already self-describing
<Badge variant="soft" color="amber">Melhor oportunidade</Badge>
```

Empty states get extracted: different shape, benefits from the project's `EmptyState` primitive instead of inline JSX.

## Q5 — Contracts

Lock these before coding.

**Names**

- Wrapper matches folder (`home-market` → `HomeMarket`).
- Inner data fetcher: same file, not exported (`HomeMarketData`).
- Section header: inline if simple; extract a `SectionHeader` only if the project does so consistently.

**Derivations** (e.g. `targetReached`, `claimedRatio`)

Compute inside the consuming sub-component, not at the parent. Parent passes raw fields; child derives. Keeps domain logic local.

**Branches** (filled vs empty)

Live inside the relevant sub-component. `<MarketTopOpportunity topClient={...} />` decides internally; parent does not carry the if-then. The empty path uses the project's `EmptyState` primitive when available.

**Test contract**

- Identify all `data-component` and `data-*` attributes the test asserts. Map to the new structure.
- If the test asserts attributes the code never set, add them — that is the intended contract surfacing.
- Rename `data-component` values consistently with the file rename.
- Move state-bearing attributes to where the state semantically lives (`data-target-reached` on `MarketGoalSummary`, not on the section root).

**Boundary types**

If the API/SQL layer types a field as `string | null` or `number | null` but production guarantees non-null (COALESCE, count), narrow at the consumer wrapper with `??` once. Do not sprinkle `?? 0` across every leaf.

## Pre-Answered Questions

If the user has decided some answers (e.g. "the folder is `home-market`, files are A.tsx, B.tsx, skeleton solo"), accept and only grill the unresolved. Do not re-ask what is locked.

If the user pre-answers in a way the project conventions reject (e.g. asks for a folder with only `index.tsx`), surface the conflict. Do not silently override and do not silently obey.
