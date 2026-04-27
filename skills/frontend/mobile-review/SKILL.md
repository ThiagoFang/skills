---
name: mobile-review
description: "Mobile responsiveness review. Use when auditing pages or components on phones/tablets, finding responsive breakage, or producing a per-component mobile correction plan."
---

# Mobile Review

Review a page or component for mobile responsiveness and guide the user through the choices that actually need human judgment. The output is a markdown plan that `make-responsive` can consume later.

Use this for read-only analysis. Do not edit application code.

Assume the project uses Tailwind. All fixes are described as Tailwind classes.

## References

- `references/red-flags.md`: detection rules, severity, direct fixes vs layout decisions.
- `references/per-component-grill.md`: user-facing question templates and plan format.

Read `references/red-flags.md` before classifying findings. Read `references/per-component-grill.md` before asking user-facing decisions or writing the plan.

## Workflow

1. Resolve the target.
2. Read the target, direct local imports, the nearest layout parent, Tailwind config, and global CSS.
3. Infer page context silently from the target's path or filename. Use it to bias defaults.
4. If browser MCP is available and the target maps to a reachable route, ask the user once whether to open the page in a mobile viewport. If yes, capture a screenshot and use it to confirm overflow findings.
5. Detect red flags and split them into direct fixes, broad fixes, and layout decisions. Tag each with severity in PT (`Crítico`, `Importante`, `Baixo`).
6. Show a short summary and pause.
7. Ask for confirmation on direct fixes as one table that includes severity and a short impact column.
8. Ask layout decisions one at a time, with severity visible.
9. Save a markdown plan that includes the impact column, the inferred context, and a "Como testar" block.
10. Offer to chain `make-responsive` to apply the plan.

## Target Resolution

An explicit file, route, component, URL, or screenshot wins.

If no target is explicit, infer from recent conversation, dirty files, then the latest diff. When inference finds a strong candidate, confirm it before reading code:

```text
I found `Checkout.tsx` in the current diff. Is that the component you want reviewed?
```

If there is no strong candidate, ask for the page, component, or route. Never silently guess the target.

## Page Context Detection

Infer the page context silently from the target's path or filename. Use the inferred context to bias defaults during decisions; never ask the user to confirm it.

- `/checkout/*`, `/cart/*`, `/payment/*`, names like `Checkout`, `Payment`, `Cart` → **checkout**. Stricter mobile: avoid horizontal scroll on critical info, never hide actions, prioritize tappability.
- `/admin/*`, `/dashboard/*`, `/manage/*`, names like `Admin*`, `Dashboard`, `*Table` → **admin**. Tolerate horizontal scroll on dense tabular data; hidden secondary columns are acceptable.
- Root `/`, `/landing`, `/home`, names like `Hero`, `Landing`, `Marketing*` → **landing**. Prioritize stacking and visual hierarchy; carousels are acceptable for galleries.
- Anything else, or conflicting signals → **no context**. Use generic defaults.

Cite the inferred context in the final plan. If the signal is weak or conflicting, skip context biasing — do not ask.

## Browser MCP (Optional Visual Check)

If the environment exposes a browser MCP (Playwright, Chrome DevTools, or equivalent) and the target is reachable as a route, ask the user once before reading code:

```text
Detectei que posso abrir essa rota no navegador em viewport mobile (360x640) pra ver o problema na prática. Demora alguns segundos. Quer rodar?
```

If yes:

- Open the route in a 360x640 viewport.
- Save a screenshot to `reviews/<target>-mobile.png` and reference its path in the plan.
- Use the screenshot to confirm horizontal overflow and clipping findings.

If no, or if MCP browser is unavailable, proceed with static analysis silently. Do not insist or repeat the offer.

## What To Read

For each target, read:

- The target file.
- Direct local imports. Stop after one level unless a child is trivial.
- The nearest parent that controls layout: flex, grid, container, max width, or viewport sizing.
- `tailwind.config.*` when present.
- Global CSS such as `globals.css`, `app.css`, or equivalent.

For files over 500 lines, read the first 200 lines fully and search the rest for red-flag patterns. Mention the truncation in the first summary.

## Classification

Use `references/red-flags.md`.

- **Direct fix**: one obvious change with no meaningful UX tradeoff.
- **Broad fix**: one parent or repeated pattern fixes several children.
- **Layout decision**: multiple valid mobile treatments with visible tradeoffs.

Broad fixes come before individual decisions. Accepting a broad fix removes the affected child decisions.

Each finding carries a severity from `red-flags.md` (`Crítico`, `Importante`, `Baixo`). Severity is **always visible** to the user in the chat output and in the saved plan, so they can prioritize at a glance.

Each finding also carries a one-line **impact**: a concrete description in PT of what the user feels on mobile today (e.g., "cartão sai da tela no iPhone SE", "scroll horizontal forçado pra ler a tabela"). The impact column appears in the chat table and in the plan.

Red flag families:

- direct fixes: fixed pixel widths, inputs below 16px, `h-screen` / `100vh`, fixed top/bottom UI without safe area, missing viewport meta, unjustified `overflow-hidden`, flex children that cannot shrink, static `whitespace-nowrap`
- layout decisions: layout-heavy files with no responsive strategy, fixed grid columns, wide flex rows, wide tables, dynamic long text that cannot wrap

## Assumptions

Infer these silently and include them in the final plan:

- Minimum width: 360px unless the codebase clearly targets smaller screens.
- Breakpoints: `tailwind.config.theme.screens`, otherwise Tailwind defaults.
- Horizontal overflow: never on `body`; allowed only in named containers with clear intent.

Do not make the user choose breakpoints or device baselines unless they volunteer a constraint.

## User Flow

Turn 1:

```text
Reviewed `<target>` (<N> files).
Found <N> direct fixes and <N> layout decisions.
[Contexto inferido: <checkout|admin|landing|outro>]

If you want to provide a component, screenshot, or description as a reference, send it now.

Continue?
```

Omit the contexto line when the inference was skipped.

Turn 2 lists all direct fixes in one table with severity and impact columns and asks for approval. The user can approve all or skip specific rows.

Then ask one layout decision at a time:

```text
### Decision <i> of <N> - `<file:line>` [<Crítico|Importante|Baixo>]

<Concrete mobile problem in one sentence.>
Impacto: <what the user feels on mobile today, in PT>

**Recommended: <option>.** <short reason>

Alternatives:
- **<option B>** - <tradeoff>
- **<option C>** - <tradeoff>
```

Accepted shortcuts:

- `ok` / `default`: accept the recommendation.
- `skip`: leave this item unchanged in the plan.
- `finish` / `use defaults`: accept recommendations for all remaining decisions and save the plan.

If there are more than 8 decisions, ask whether to review all or focus on the top 7 by severity. Put skipped lower-priority items in the plan as pending.

## Degenerate Cases

- No red flags: say that nothing needs mobile adjustment and stop. Do not write a plan.
- Only direct fixes: show the table, confirm, then write the plan without individual decisions.

## Plan Output

Save the plan under `reviews/` unless the user gives another path. Include:

- Target and files read.
- Inferred page context, when one was inferred.
- Assumptions used.
- Direct fixes table with severity, impact, file:line, problem, and fix.
- Broad fixes accepted or rejected.
- Layout decisions with severity, impact, chosen option, and rationale.
- Pending items.
- Path to any captured screenshot.
- A "Como testar agora" block with concrete steps the user can run themselves (Chrome DevTools mobile emulation, rotas relevantes).

The plan must be specific enough for `make-responsive` to apply without re-asking decisions.

## Apply With `make-responsive`

After the plan is saved, ask once:

```text
Plano salvo em `<path>`. Quer aplicar agora com `make-responsive`?
```

If yes, invoke `make-responsive` pointing at the saved plan. If no, end. Do not loop, repeat, or insist.
