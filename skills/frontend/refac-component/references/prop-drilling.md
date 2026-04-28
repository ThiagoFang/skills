# Reduce Prop Drilling

Prop drilling means passing a value through components that do not use it, just to reach a deeper component that does. The pain shows up when:

- A component takes 6+ props it forwards untouched.
- The same prop appears at 3+ levels of the tree, only consumed at the leaf.
- Adding a field to a leaf requires editing 4 intermediate components' types.
- Refactor moves a leaf and breaks the type chain across the whole branch.

The fix is rarely "add Context everywhere". Context replaces drilling with a different cost (re-renders, scope confusion, harder to test). Pick the right tool.

## Q1 — What Kind of Value Is Drilling?

| Kind | Fix |
|------|-----|
| Server data (fetched, cacheable) | Project's data layer (TanStack Query, ORPC). Each consumer subscribes via a hook. Drilling is unnecessary because data lives in cache. |
| UI state owned by the local subtree (selection, dialog open, draft form) | Scoped store (Zustand local) or scoped Context. Match project pattern. |
| Stable identity / config (current user, theme, route params) | Top-level Context — only if the project has one for this purpose. |
| Callbacks for server mutations | Same as server data: leaf calls the mutation hook directly. |

If the value is a mix, separate them: server data through the data layer, UI state through a scoped owner, in different layers.

## Q2 — Where Does the New Owner Live?

For server data: no new owner. The leaf calls `useFooQuery()` directly. Drop the prop from every intermediate signature.

For UI state: place at the **smallest common ancestor** of the readers and writer. Do not lift higher than necessary — that is how `App`-level state happens.

| Distance | Pattern |
|----------|---------|
| Readers and writer are siblings under one parent | State in that parent, passed via props. Not drilling. |
| Readers and writer are 3+ levels apart | Scoped Context or scoped Zustand store. |

Pick Zustand when the project already uses it for similar local state. Pick Context when the project's pattern is Context for read-only values + callbacks.

## Q3 — Test the Fix Did Not Shift the Cost

A failed drilling-fix replaces N prop signatures with N hidden dependencies.

- **Test isolation.** A leaf that used to take a `selectedId` prop now requires the Context provider in the test wrapper. If the project's test infrastructure mocks providers (e.g. `mountApp`), this is fine. Otherwise the cost moved, didn't disappear.
- **Re-renders.** Moving from props to Context can cause more re-renders if the value updates frequently and many leaves subscribe. For high-frequency state, prefer a store with selectors over Context.
- **Scope visibility.** A reader 3 levels deep that pulls from a hook gives no visual cue at the call site about its dependency. Naming conventions (`use*FromX`) help.

If the cost shifted instead of disappearing, reconsider. Drilling 3 props through a component you actually own is sometimes the right answer.

## Drilling Surfacing During Decomposition

The decomposition tree (Q2 — data ownership) already addresses immediate drilling: the parent fetches once, slices to children. That is the inverse of drilling.

If decomposition reveals drilling that predates the current refactor (e.g. `selectedId` flows through 4 components from a route param), surface after decomposition completes:

> "Post-decomposition, `selectedId` is still passed through 4 levels. That is the next problem. Tackle now (more scope in this PR), or next session?"

Do not auto-scope-creep. Drilling is its own refactor with its own risks.

## Anti-Patterns

- **App-wide Context for one feature's state.** If only 3 components in one route care, scope to that route.
- **Replacing every prop with Context "to be safe".** Prop is fine when the structure is shallow.
- **Adding a Zustand store for UI state that lives one render.** Local `useState` is correct.
- **Drilling fix as part of an "obvious" decomposition refactor.** It is its own refactor. Surface and ask.
