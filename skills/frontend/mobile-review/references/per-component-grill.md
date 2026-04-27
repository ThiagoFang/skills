# Mobile Review Templates

Use these templates for the user-facing flow. Keep language concrete and avoid internal codes. Severity is always visible (`Crítico`, `Importante`, `Baixo`). Each finding carries a one-line **Impacto** in PT describing what the user feels on mobile today.

## Turn 1

```text
Reviewed `<target>` (<N> files).
Found <N> direct fixes and <N> layout decisions.
[Contexto inferido: <checkout|admin|landing|outro>]

If you want to provide a component, screenshot, or description as a reference, send it now.

Continue?
```

Omit the `Contexto inferido` line if no context was inferred.

If the target was truncated:

```text
The target is over 500 lines; I read the first 200 lines and searched the rest for mobile risk patterns.
```

If no red flags were found:

```text
Reviewed `<target>` (<N> files). I did not find mobile responsiveness issues.
If something specific is bothering you, point me at that component and I will review it manually.
```

## Browser MCP Offer

If the environment exposes a browser MCP and the target maps to a reachable route, ask once before reading code:

```text
Detectei que posso abrir essa rota no navegador em viewport mobile (360x640) pra ver o problema na prática. Demora alguns segundos. Quer rodar?
```

Accept `sim` / `ok` to run, anything else to skip. Do not repeat the offer.

## Direct Fixes Table

```text
### Direct Fixes - Confirm?

| # | Severidade | File:Line | Impacto | Problem | Fix |
|---|---|---|---|---|---|
| 1 | Crítico | Button.tsx:18 | botão sai da tela no iPhone SE | fixed `340px` width | `w-full max-w-[340px]` |
| 2 | Importante | Input.tsx:5 | iOS dá zoom no input ao focar | input text below 16px | `text-base` |

Reply `ok` to accept all, or list rows to skip, for example `skip 2`.
```

Rows skipped by the user must appear in the final plan as intentionally left unchanged.

## Individual Decision

```text
### Decision <i> of <N> - `<file:line>` [<Crítico|Importante|Baixo>]

<One sentence describing the concrete mobile problem.>
Impacto: <what the user feels on mobile today, in PT>

**Recommended: <option>.** <short reason>

Alternatives:
- **<option B>** - <tradeoff>
- **<option C>** - <tradeoff>
```

Do not say "registered" after each answer. Move to the next decision or the plan.

## Broad Fix Decision

```text
### Decision <i> of <N> - structural issue in `<file:line>` [<Crítico|Importante|Baixo>]

This affects <N> components: <short list>.
<One sentence describing the shared mobile problem.>
Impacto: <what the user feels on mobile today, in PT>

**Recommended: <upstream fix>.** <short reason>

Alternatives:
- **Local fixes** - keep the parent as-is and resolve each child separately.
- **Skip** - leave this structure unchanged.

Accepting this resolves the affected child findings.
```

## Manual Review Decision

Use this when the user points at a component but static detection found nothing.

```text
### Manual review - `<file>`

Não achei nada óbvio aqui. Qual destas coisas acontece no celular? (responda uma ou várias letras, ex: `a, c`)

(a) algo cortado / saindo da tela
(b) preciso rolar pro lado pra ver tudo (scroll horizontal)
(c) botões ou inputs pequenos demais / difícil clicar
(d) texto grudado, sem espaço entre coisas
(e) algo some embaixo da barra do iPhone (notch / home indicator)
(f) outro — descreve em uma frase

Se preferir, manda um screenshot path.
```

Map each letter to a red-flag family before opening normal decisions:

- `(a)` → fixed pixel widths, unjustified `overflow-hidden`, flex children that cannot shrink
- `(b)` → wide flex row, wide table, fixed grid columns, dynamic long text that cannot wrap
- `(c)` → input font below 16px, small touch targets
- `(d)` → static `whitespace-nowrap`, missing wrap on long text
- `(e)` → fixed top/bottom without safe area, `h-screen` / `100vh`
- `(f)` → ask one short follow-up to identify the family

When multiple letters are selected, open one decision per family in severity order.

## Decision Options By Family

### General Layout

Recommended default: stack on mobile and restore the desktop shape at `sm:` or `md:`.

Alternatives:

- Dedicated mobile variant.
- Hide secondary content on mobile.

### Grid

Recommended default: progressive grid, usually `grid-cols-1 sm:grid-cols-2 lg:grid-cols-N`.

Alternatives:

- Compact grid starting at two columns for tiny tiles.
- Horizontal carousel for visual feeds or galleries.

### Flex Row

Recommended default: stack semantic blocks on mobile.

Alternatives:

- Wrap chips, tags, or short controls.
- Horizontal scroll only when the row is intentionally browseable.

### Wide Table

Recommended default depends on the table:

- Transactional rows with actions: cards per row.
- Compact admin data: horizontal scroll wrapper.
- Comparison tables: hide secondary columns or accordion details.

Always name the visible tradeoff: density, scanability, scroll, or hidden detail.

### Long Text

Recommended default:

- Truncate identifiers and status-like values.
- Clamp titles.
- Wrap descriptions or free text.

## Too Many Decisions

If there are more than 8 layout decisions:

```text
I found <N> layout decisions. Review all, or focus on the top 7 by severity?
The rest will be listed as pending in the plan.
```

## Apply With `make-responsive`

After saving the plan, ask once:

```text
Plano salvo em `<path>`. Quer aplicar agora com `make-responsive`?
```

Accept `sim` / `ok` to chain `make-responsive` pointing at the saved plan. Anything else ends the flow. Do not loop or insist.

## Plan Format

```markdown
# Mobile Review - <target>

Generated: <ISO date>

## Context

- Target: `<target>`
- Inferred page context: `<checkout | admin | landing | none>`
- Files read:
  - `<file>`
- Screenshot: `reviews/<target>-mobile.png` (if Browser MCP was used)
- Assumptions:
  - Minimum width: 360px
  - Breakpoints: Tailwind defaults
  - Horizontal overflow: only in intentional named containers

## Direct Fixes

| Status | Severidade | File:Line | Impacto | Problem | Fix |
|---|---|---|---|---|---|
| accepted | Crítico | `Button.tsx:18` | botão sai da tela no iPhone SE | fixed width | `w-full max-w-[340px]` |

## Broad Fixes

| Severidade | Decision | Affects | Impacto | Choice | Reason |
|---|---|---:|---|---|---|

## Layout Decisions

| Severidade | File:Line | Impacto | Problem | Choice | Reason |
|---|---|---|---|---|---|

## Pending

- <items skipped or deferred>

## Como testar agora

1. Abra a página em `<rota relevante>`.
2. No Chrome, abra DevTools (`F12` ou `Ctrl+Shift+I`).
3. Ative o modo mobile (`Ctrl+Shift+M`) e escolha **iPhone SE** (320×568) e **iPhone 12 Pro** (390×844).
4. Verifique especificamente:
   - `<comportamento esperado da fix 1>`
   - `<comportamento esperado da fix 2>`
5. Se algo continuar quebrado, rode `mobile-review` novamente apontando pro componente específico.
```
