# Work Inventory Matrix — Build Specification

## What this is

A tool that renders a categorized list of work items as a two-dimensional
status grid, output as a single self-contained static HTML file. Items are
grouped by two independent, fully configurable axes and can carry zero or
more badges signaling additional properties orthogonal to those axes.

The tool is built with Hugo (static site generator) and is intentionally
generic: nothing in the config, data schema, or template assumes any
particular domain, team, or organization.

## Why this shape

See `RATIONALE.md` in this same directory for the reasoning behind the
single-file output, Hugo + TOML choice, generic axes, and the
badges-independent-of-axes decision. Read it before making structural
changes to this spec — several requirements below look arbitrary without
that context.

## Data model

Three logical entities, expressed as TOML files.

### 1. Matrix configuration (`config/matrix.toml`)

Defines the two axes. Order of `values` determines display order
(top-to-bottom for rows, left-to-right for columns).

```toml
[row_axis]
name = "Row Category"
values = ["Value A", "Value B", "Value C"]

[column_axis]
name = "Column Category"
values = ["Value 1", "Value 2", "Value 3"]
```

Both axes support any number of values — the grid is not assumed to be
any particular size.

### 2. Badge definitions (`config/badges.toml`)

A lookup table. Each item references badges by key; the definition (label
text, color) lives here, once, independent of any item.

```toml
[[badge]]
key = "example-badge"
label = ">_"
description = "Shown in the legend and as a tooltip on the badge itself."
text_color = "#ffffff"
background_color = "#000000"
```

Any number of badge types may be defined. An item may reference zero or
more of them.

### 3. Item data (`data/items.toml`)

One array-of-tables entry per work item.

```toml
[[item]]
title = "Example item"
row = "Value A"            # must exactly match a value in row_axis.values
col = "Value 1"            # must exactly match a value in column_axis.values
badges = ["example-badge"] # zero or more keys from config/badges.toml
summary = "One-line tooltip text shown on hover."
link = "https://example.com" # optional; must be an absolute URL if present
```

`row` and `col` are validated only by Hugo's build — if a value doesn't
match an entry in the corresponding axis list, that item will not appear
in the grid. There is no separate schema-validation step (see
"Validation," below).

`link` is optional. When present, the item card becomes a hyperlink
opening in a new tab. The value must be an absolute URL (beginning with
`https://` or `http://`); the Hugo build fails with an error if it is
not.

## Rendering rules

- Grid dimensions are derived entirely from `row_axis.values` ×
  `column_axis.values` — the template contains no hardcoded axis values
  or count.
- Each item renders inside the cell matching its `row` and `col`.
- **Every item's `row` and `col` must be validated against the configured
  axis values at build time.** If an item specifies a value not present
  in `row_axis.values` or `column_axis.values`, the Hugo build must fail
  with an error identifying the offending item and the invalid value —
  it must not silently omit the item from the rendered grid. This is a
  required template behavior, not optional error-handling: use Hugo's
  `errorf` (via `warnf`/`errorf` template functions, or a `{{ if not
  (in ...) }}{{ errorf ... }}{{ end }}` guard per item) during the range
  over items, before rendering.
- **If an item's `link` is present, it must be an absolute URL.** The
  build must fail with an error if the value does not begin with
  `https://` or `http://`. Links open in a new tab (`target="_blank"`).
- Badges render inside the item's colored element, positioned after the
  item's title text (title left-aligned, badge right-aligned within the
  same row).
- Badges render identically in every cell — no visual variation based on
  row or column position.
- Column (or row — whichever axis represents status/momentum in a given
  adoption) values must be distinguished by more than color alone. Pair
  each value's color with a redundant non-color signal (icon, pattern, or
  short text label) so the grid remains legible without color
  perception.
- Tooltip behavior: use a custom-drawn tooltip (CSS `::after`/`::before`
  on hover), not the native HTML `title` attribute — this renders
  consistently across browsers and can be styled to match the theme,
  whereas native tooltips cannot.

## Theming

Four theme states, all sharing the same layout and structure:

1. Light
2. Dark
3. Light, high-contrast
4. Dark, high-contrast

Behavior:
- A manual toggle is present on the page.
- On first load, the toggle defaults to the user's system preference
  (`prefers-color-scheme`), light or dark. High-contrast is not
  auto-detected from system settings in v1 — it is a manual selection.
- All four states share one set of CSS custom properties (surface colors,
  text colors, status colors, border colors) — switching themes means
  swapping the values bound to those properties, not maintaining four
  separate stylesheets.

## Interchange format (how item data gets produced)

The expected workflow: a person uses a conversational assistant (with
access to relevant data sources — issue trackers, chat history,
calendars, documents, etc.) to gather and categorize current work items,
then the assistant produces or updates `data/items.toml` directly.

For this to work reliably:
- The assistant should read `config/matrix.toml` and `config/badges.toml`
  first, so the row/col values and badge keys it assigns are guaranteed
  to match what the config actually defines, rather than inventing
  category names that don't exist in the grid.
- The assistant's categorization (which row, which column, which badges)
  is a judgment call, not a fact — the person curating the data should
  review and correct it before treating the file as final. This review
  step is where content correctness gets caught; it is intentionally not
  automated.

## Validation — explicitly out of scope as a separate step

There is no dedicated linting or schema-validation pass for the generated
TOML, and no external validation tool. Two things provide safety instead,
at two different stages:

1. **Curation-time review** (human-in-the-loop, described above) catches
   incorrect categorization — wrong row, wrong column, wrong badges,
   stale summaries.
2. **Hugo's own build** catches structural/syntax errors (malformed TOML
   fails the build loudly) and catches invalid category references (an
   item's `row` or `col` not matching a configured axis value — see
   "Rendering rules," above — must also fail the build loudly, not
   silently drop the item).

## Explicit non-goals for v1

- No JavaScript framework or build tooling beyond Hugo itself.
- No external CDN dependencies — all CSS is inlined in the single output
  file.
- No site navigation, multi-page output, or other Hugo scaffolding
  exposed to the viewer — the build produces exactly one HTML file.
- No automated schema validation of the TOML data (see above).
- No dimming, hiding, or other visual change to badges based on axis
  position (see `RATIONALE.md`).
- High-contrast is not auto-detected from OS-level settings in v1 —
  manual toggle only.

## Open items / known limitations

- If an adopter wants more than two axes, or a different visual shape
  entirely (not a grid), that is a structural/template change, not a
  config change — outside what this spec covers.
