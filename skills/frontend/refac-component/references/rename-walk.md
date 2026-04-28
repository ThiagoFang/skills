# Rename and Walk the Chain

A rename is finished only when every reference in the chain moves with it. Half-renamed code is worse than the old name.

This is a shorter tree than decomposition because most decisions are mechanical. Two real choices: scope and the new name itself.

## Q1 — Scope

What carries the new name?

| Option | Scope |
|--------|-------|
| (a) Just the export identifier | `HomeHero` → `HomeMarket`, file stays |
| (b) File + identifier | `home-hero.tsx` → `home-market.tsx` + identifier |
| (c) Folder + file + identifier + `data-component` and `data-*` selectors | Full chain |

Default (c) when the rename is semantic ("this is not a hero, it is the market section"). Half-measures leave inconsistent identifiers.

(a) only when the file holds multiple components and just one is being renamed.

`data-component` selectors in tests are part of the chain. If the test asserts `get('home-hero')` and the rename is `home-hero` → `home-market`, the test changes too. Test file names also: `home-hero.test.tsx` → `home-market.test.tsx`.

## Q2 — Pick the New Name

Test against three things:

- **Says what it is, not what it is not.** `HomeMarket` says "the market section in home"; `HomeNonAdmin` says nothing.
- **Matches project nomenclature.** If siblings use noun-noun (`HomeHeader`, `HomeNextActions`), do not introduce verb-noun (`OpenMarket`).
- **Survives future changes.** Encode the role, not the current implementation. `MarketTopOpportunity` survives a future redesign of the card; `MarketTopOpportunityCard` would need renaming if it became a list.

Avoid generic suffixes (`Container`, `Wrapper`, `Component`, `Section`) unless they carry meaning in the project's vocabulary.

## Walk the Chain

After name and scope are locked, run through this exhaustively. `rg <old-name>` after the rename catches anything missed; zero hits is the bar.

```
- File renamed (git mv)
- Folder renamed (if applicable)
- Export identifier renamed
- Consumer imports updated
- `data-component="..."` values updated
- `data-*` selectors derived from the old name updated
- Test file renamed (`*.test.tsx`)
- Test selectors (`get('old-name')`) updated
- Type aliases referring to the old name updated
- CSS class names derived from the old name (if any)
- Story / doc references (Storybook, MDX, READMEs)
```

## Rename Surfacing During Decomposition

If decomposition reveals that the original name no longer fits, insert this as Q1.5 between mental model and file layout:

> "Before file layout: does `HomeHero` still fit after the decomposition? Recommend `HomeMarket` — describes the section that remains (mercado interno) instead of the visual role (hero) being distributed across children."

Then proceed with the decomposition tree using the new name.

## What Rename Does Not Cover

- Moving the file to a new folder (relocation, not rename).
- Renaming the public API (props, exported types) — that is a breaking change; needs more grilling.
- Renaming a domain concept (e.g. "claim" → "reservar") — that is copy/UX work, not a refactor.

If any of these are mixed in, surface and ask whether to scope-creep or split into separate sessions.
