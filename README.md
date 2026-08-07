# Work Inventory Matrix

A Hugo theme that generates a single self-contained HTML file showing your work
items as a two-dimensional status grid. Items are placed at the intersection of
two configurable axes (e.g., Category × Status) and can carry optional badges
for properties that don't belong on either axis.

The output file has no external dependencies — open it in a browser, share it
in a message, or attach it to a document.

## Prerequisites

Hugo v0.156 or later. Install via your package manager or from
[gohugo.io](https://gohugo.io/installation/).

## Getting started

### 1. Create a Hugo site

```sh
hugo new site my-inventory
cd my-inventory
```

### 2. Add the theme

Clone this repository into your site's `themes/` directory:

```sh
git clone https://github.com/your-org/work-inventory themes/work-inventory
```

### 3. Configure your site

Edit `hugo.toml`:

```toml
theme = "work-inventory"
disableKinds = ["taxonomy", "term", "RSS", "sitemap", "robotsTXT", "section", "page"]

[params]
title = "My Work Inventory"
subtitle = "Hover any item for details. Toggle themes at right."
show_timestamp = true    # set to false to hide the generated timestamp
timestamp_as_utc = false # set to true to force UTC display
```

The `disableKinds` list is required — it ensures the build produces exactly one
HTML file with no ancillary outputs (sitemap, RSS feed, etc.).

### 4. Define your axes

Create `data/config/matrix.toml`:

```toml
[row_axis]
name = "Category"
values = ["Group A", "Group B", "Group C"]

[column_axis]
name = "Status"
values = ["Active", "Light touch", "Stale"]
```

`values` order controls display order: top-to-bottom for rows,
left-to-right for columns. Both axes support any number of values.

### 5. Define your badges (optional)

Create `data/config/badges.toml`. Badges are properties orthogonal to the
two axes — things like flags, tags, or indicators that aren't tied to where
an item sits in the grid.

```toml
[[badge]]
key = "needs-review"
label = "?"
description = "Awaiting review before next step."
text_color = "#ffffff"
background_color = "#c0392b"

[[badge]]
key = "blocked"
label = "⛔"
description = "Blocked on an external dependency."
text_color = "#1c1d1f"
background_color = "#e0b465"
```

Any number of badge types may be defined. Each item can carry zero or more.

### 6. Add your work items

Create `data/items.toml`:

```toml
[[item]]
title = "Project kickoff"
row = "Group A"          # must exactly match a value in row_axis.values
col = "Active"           # must exactly match a value in column_axis.values
badges = ["needs-review"] # zero or more keys from badges.toml
summary = "Tooltip text shown on hover. Keep to one line."

[[item]]
title = "Legacy migration"
row = "Group B"
col = "Stale"
badges = []
summary = "No movement in three cycles; decision needed."
```

If a `row` or `col` value does not match the configured axis, the build fails
loudly with an error identifying the offending item. There is no silent
omission.

### 7. Build

```sh
hugo
```

The output is `public/index.html` — a single file with all CSS and JavaScript
inlined. No web server required to view it.

The generated timestamp uses the build machine's local timezone by default.
To use a specific timezone, set the `TZ` environment variable before running
Hugo:

```sh
TZ=America/New_York hugo
```

Any [IANA timezone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
works. Set `timestamp_as_utc = true` in `[params]` to always display UTC
regardless of the machine's timezone.

## Data file reference

### `data/config/matrix.toml`

| Field | Type | Description |
|---|---|---|
| `row_axis.name` | string | Label shown in the corner cell |
| `row_axis.values` | string[] | Row labels, top to bottom |
| `column_axis.name` | string | Label shown in the corner cell |
| `column_axis.values` | string[] | Column labels, left to right |

### `data/config/badges.toml`

Each `[[badge]]` entry:

| Field | Type | Description |
|---|---|---|
| `key` | string | Referenced by items |
| `label` | string | Short text or glyph shown on the badge |
| `description` | string | Shown in the legend |
| `text_color` | string | CSS color value (e.g. `#ffffff`) |
| `background_color` | string | CSS color value |

### `data/items.toml`

Each `[[item]]` entry:

| Field | Type | Description |
|---|---|---|
| `title` | string | Displayed in the grid cell |
| `row` | string | Must match a value in `row_axis.values` |
| `col` | string | Must match a value in `column_axis.values` |
| `badges` | string[] | Zero or more badge keys |
| `summary` | string | Tooltip text shown on hover |

## Theming

The output supports four visual states toggled by a button on the page:

- **Light** — warm off-white backgrounds
- **Dark** — dark gray backgrounds
- **Light HC** — high-contrast light (pushed toward pure black/white)
- **Dark HC** — high-contrast dark

On first load, Light or Dark is selected based on the user's system preference
(`prefers-color-scheme`). High-contrast is manual only.

Up to five distinct column colors and glyphs (● ▲ ■ ◆ ★) are built in. If
you need more than five column values, add additional `--status-*` CSS custom
properties in `layouts/index.html`.

## Example site

The `exampleSite/` directory is a working Hugo site using this theme. To build
it, the repository must be checked out in a directory named `work-inventory`:

```sh
cd exampleSite
hugo
```

Output goes to `exampleSite/public/index.html`.
