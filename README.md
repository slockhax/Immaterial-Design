# Immaterial Design System

A small, framework-free UI kit: one stylesheet, one optional behaviour script. Material-role colour system computed from a few seed colours, with light + dark support. Every visual element is plain CSS you apply with BEM-style classes; a ~5 KB vanilla-JS file adds the few behaviours CSS can't do (dialogs, toasts, sliders, tabs, menus).

```
theme.css        — colour tokens — THE file a designer edits to rebrand
immaterial.css     — all component styles (references the tokens, no hardcoded colours)
immaterial.js      — optional behaviour layer (window.Immaterial)
showcase.html    — live reference of every component
```

---

## 1. Setup

The system uses two typefaces, which it assumes are **already installed / self-hosted** in your app: **Roboto Flex** (UI text) and **Material Symbols Rounded** (icons) — plus optional **Roboto Mono** for the `.text-mono` role. Table cells also use `font-variant-numeric: tabular-nums`, so numeric columns align without needing mono. Make them available under those exact `font-family` names — e.g. via your own `@font-face` rules pointing at local files:

```css
/* your app's font setup — serve the files from your own assets */
@font-face {
  font-family: 'Roboto Flex';
  src: url('/fonts/RobotoFlex.woff2') format('woff2');
  font-weight: 100 1000;
  font-display: swap;
}
@font-face {
  font-family: 'Material Symbols Rounded';
  src: url('/fonts/MaterialSymbolsRounded.woff2') format('woff2');
  font-weight: 100 700;
  font-display: swap;
}
```

Then load the stylesheets (fonts must resolve to the names above) and, optionally, the script:

```html
<link rel="stylesheet" href="theme.css">     <!-- tokens first -->
<link rel="stylesheet" href="immaterial.css">  <!-- then components -->
<!-- before </body> -->
<script src="immaterial.js"></script>
```

> **Load order matters:** `theme.css` must come **before** `immaterial.css`, because every colour in the components references a token defined in `theme.css`.

**Icons.** Anywhere the docs show `<span class="icon">name</span>`, `name` is a Material Symbols Rounded ligature (e.g. `search`, `delete`, `arrow_drop_down`). The `.icon` helper class only sets `font-family: 'Material Symbols Rounded'` — it does not fetch the font, so make sure that family is available locally.

If you inject markup dynamically after load, call `Immaterial.init()` to wire any new sliders/tabs/comboboxes inside it.

---

## 2. Theming

Colour lives in **`theme.css`** — a dedicated designer-input file. It follows the **Material Design role naming** (`primary` / `secondary` / `tertiary` / `surface` / `on-*` / `*-container`), and almost every token is **calculated** from a handful of seed colours using relative colour syntax (`oklch(from …)`) and `light-dark()`:

```css
/* rebrand = change the seeds */
:root {
  --seed-primary: #2563EB;
  /* --seed-secondary / --seed-tertiary default to derivations
     of primary; set your own hexes to break the link */
  --seed-error:   #B3261E;
}
```

From `--seed-primary` the system derives the full role set — containers, on-colours, hover/strong variants, hue-tinted surfaces and text, rows, track, chart bars, focus ring, shadows — for **both light and dark** (each token carries both values via `light-dark()`; no duplicated dark block).

**Escape hatch:** every computed token can still be overridden with a literal colour in your own stylesheet. Derived on-colours are close to Material's tonal contrast but not guaranteed for extreme seeds (e.g. neon yellow) — spot-check and pin any offender:

```css
:root { --on-primary-container: #1A1400; }
```

**Light / dark.** Three modes:

| Goal | How |
| --- | --- |
| Follow the OS | do nothing (default) |
| Force light | `<html data-theme="light">` |
| Force dark | `<html data-theme="dark">` |

`Immaterial.setTheme('light' \| 'dark' \| 'auto')` sets this at runtime and remembers the choice in `localStorage`.

**Intensity.** How much colour the palette carries. The default is Material's muted look; three dials in `theme.css` blend each token from its muted value (`0`) to a vibrant one (`1`):

| Dial | Moves | Notes |
| --- | --- | --- |
| `--intensity-tint` | surfaces, containers, dividers, row hover/selected | pale tints also step slightly **darker** as they gain colour — very light tones can't hold much chroma on screen |
| `--intensity-mid` | outlines, tracks, secondary text | |
| `--intensity-accent` | dark-mode primary, secondary / tertiary, chart bars | light-mode primary is the seed itself and never changes |

Text on containers and the error / success / warning colours are fixed at every intensity. Use a preset, or set the dials yourself (in-between values work; above `1` isn't contrast-checked):

| Preset | tint | mid | accent | How |
| --- | --- | --- | --- | --- |
| Muted (default) | 0 | 0 | 0 | do nothing, or `data-intensity="muted"` |
| Balanced | 1 | 0.5 | 0 | `<html data-intensity="balanced">` |
| Vibrant | 1 | 1 | 1 | `<html data-intensity="vibrant">` |

```css
/* custom: between muted and balanced */
:root { --intensity-tint: 0.6; --intensity-mid: 0.3; }
```

`data-intensity` also works on any element (a sidebar, a card) to give that section its own intensity — the tokens are recalculated there. If you override tokens on `:root` yourself, repeat those overrides on `[data-intensity]` for them to apply inside such sections. `Immaterial.setIntensity('muted' | 'balanced' | 'vibrant')` sets the page at runtime and remembers the choice in `localStorage`; pass an element as a second argument to set just that section (not remembered).

How strong a given intensity looks varies a little by hue: yellows and greens can carry more colour in pale tones than blues and purples, so the same dial setting reads stronger on some seeds.

Token roles (see `theme.css` for the formulas):

- Brand — `--primary` `--primary-hover` `--primary-strong` `--on-primary` `--primary-container` `--on-primary-container` (same set for `secondary` and `tertiary`)
- Surfaces — `--surface`, `--surface-dim` (page bg), `--surface-container`, `--surface-container-high`, `--outline`, `--outline-variant` (borders), `--divider`
- Text — `--on-surface`, `--on-surface-variant`, `--on-surface-faint`
- Semantic — `--error` `--error-hover` `--on-error` `--error-text` `--error-container` `--on-error-container` · `--success(-container)` · `--warning(-container)`
- Component — `--track`, `--row-hover`, `--row-selected`, `--chart-bar`, `--ring`, `--scrim`, `--snackbar-*`, `--disabled-*`

Corner radii and shadows are baked into the component rules to keep the token surface small. Radii in use: **16px** cards, **10px** controls, **999px** pills. Sizes are the one exception — see Density below.

**Density.** Control heights, padding, text and icon sizes come from a small set of tokens at the top of `immaterial.css` (section 1), with three presets. Each preset is a block of plain values, so any number is easy to find and change.

| Preset | Size | How |
| --- | --- | --- |
| Compact | ≈ 80% | `<html data-density="compact">` |
| Standard (default) | ≈ 90% | do nothing, or `data-density="standard"` |
| Roomy | 100% — the original sizes | `<html data-density="roomy">` |

Key values (px):

| | Compact | Standard | Roomy |
| --- | --- | --- | --- |
| Controls — buttons, fields, icon buttons, nav items (`--control-h`) | 32 | 36 | 40 |
| Small controls — `--sm` variants, table filters (`--control-h-sm`) | 26 | 30 | 32 |
| Table cell padding (`--cell-py` · `--cell-px`) | 7 · 12 | 10 · 16 | 12 · 20 |
| Card padding (`--card-pad`) | 12 | 16 | 20 |
| Body text (`--text-body`) | 11 | 13 | 14 |
| Icons (`--icon`) | 16 | 18 | 20 |
| Sidebar (`--sidebar-w`) | 192 | 216 | 240 |

The full list (19 tokens, including five text sizes and three icon sizes) is in `immaterial.css`. Not tokenized on purpose: borders, focus rings, shadows, corner radii, switch / checkbox / radio internals and small internal gaps.

**Mixing densities.** `data-density` works on any element, not just `<html>` — the innermost one wins:
```html
<html>                                                   <!-- standard -->
  <table class="table" data-density="compact">…</table>  <!-- tighter table -->
  <button class="btn btn--filled" data-density="roomy">Export</button>
```
To change one measurement without switching density, set the token inline: `<table class="table" style="--cell-py: 6px">`. The `--sm` variants (`btn--sm`, `field--sm`, `icon-btn--sm`) follow the surrounding density, staying one step smaller; `table--dense` tightens rows further at any density.

- A component takes the density of where its **markup** sits, not where it appears on screen: menus and combobox lists follow their wrapper, dialogs follow their markup, toasts always use the page's density.
- Put the attribute on the outermost element you mean — on a card's body alone, the body changes and the header doesn't.
- Mixing sizes in one row works, but the row grows to fit the largest item (e.g. a roomy button in a standard toolbar).

`Immaterial.setDensity('compact' | 'standard' | 'roomy')` sets the page at runtime and remembers the choice in `localStorage`; pass an element as a second argument to set just that section (not remembered).

**Upgrading:** Standard is the default, so existing pages become about 10% smaller. Add `data-density="roomy"` to `<html>` to keep the previous sizes — and if you were shrinking pages with `zoom: 0.9`, remove it, or the two stack.

---

## 3. Typography

The system is dashboard-scaled — components carry their own type, so these five roles are for **free-standing text** only (section headers, card labels, indicators). Apply the class to any element; heading tags carry no styling of their own.

| Role | Class | Size token (compact · standard · roomy px) / weight | Use for |
| --- | --- | --- | --- |
| Value | `.text-value` | `--text-value` (22 · 24 · 28) / 700 | KPIs, indicators |
| Mono | `.text-mono` | `--text-small` (10 · 12 · 13) / Roboto Mono | IDs, code literals, logs |
| Title | `.text-title` | `--text-title` (13 · 15 · 16) / 650 | section & card headers |
| Body | `.text-body` | `--text-body` (11 · 13 · 14) / 400 | default copy |
| Label | `.text-label` | `--text-small` (10 · 12 · 13) / 500, muted | card labels, form context |
| Overline | `.text-overline` | `--text-xs` (9 · 10 · 11) / 700, caps, letterspaced | group headers |
| Overline + rule | `.text-overline--rule` | adds a hairline to the container edge | uncarded section headers |

```html
<span class="text-overline">Facilities — Zone 4</span>
<h2 class="text-title">Maintenance queue</h2>
<div class="text-value">1,284</div>
<span class="text-label">Open work orders</span>
```

---

## 4. Simple components

These need only classes — no JS.

### Buttons
```html
<button class="btn btn--filled">Filled</button>
<button class="btn btn--tonal">Tonal</button>
<button class="btn btn--outlined">Outlined</button>
<button class="btn btn--text">Text</button>
<button class="btn btn--danger">Danger</button>
<button class="btn btn--filled" disabled>Disabled</button>

<button class="btn btn--filled"><span class="icon">add</span> With icon</button>
```
Sizes: add `btn--sm` or `btn--lg`.

### Icon buttons
```html
<button class="icon-btn"><span class="icon">notifications</span></button>
<button class="icon-btn icon-btn--filled"><span class="icon">search</span></button>
<button class="icon-btn icon-btn--selected"><span class="icon">favorite</span></button>
<button class="icon-btn icon-btn--sm"><span class="icon">more_vert</span></button>
```

### Segmented buttons — *pure CSS*
Radio inputs drive selection; the selected option reveals a leading check automatically. No JS.
```html
<div class="segmented" role="radiogroup" aria-label="Range">
  <label class="segmented__option">
    <input type="radio" name="range" checked>
    <span class="icon segmented__check">check</span>
    <span class="icon">calendar_view_week</span>Week
  </label>
  <label class="segmented__option">
    <input type="radio" name="range">
    <span class="icon segmented__check">check</span>
    <span class="icon">calendar_view_month</span>Month
  </label>
</div>
```

### Connected button group
```html
<div class="button-group button-group--icons">
  <button class="is-active"><span class="icon">density_medium</span></button>
  <button><span class="icon">density_small</span></button>
</div>
```
Move the `is-active` class to the chosen segment (one line of JS, or a radio pattern like the segmented control).

### Chips
```html
<!-- filter chip: toggle .is-selected -->
<button class="chip is-selected"><span class="icon">check</span>HVAC</button>
<button class="chip"><span class="icon">add</span>Electrical</button>
<!-- assist chip: static -->
<span class="chip chip--assist"><span class="icon">schedule</span>Due today</span>
```

### Switch & checkbox — *pure CSS, native inputs*
```html
<label class="switch">
  <input type="checkbox" checked>
  <span class="switch__track"><span class="switch__thumb"></span></span>
</label>

<input class="checkbox" type="checkbox">   <!-- check glyph drawn by CSS -->
```

### Badges & priority
Badges carry a 1px border derived from their text colour (30% mix) so they hold up on any surface.
```html
<span class="badge badge--primary">In progress</span>
<span class="badge badge--warning">Queued</span>
<span class="badge badge--success">Done</span>
<span class="badge badge--neutral">Draft</span>

<span class="priority priority--high">High</span>
<span class="priority priority--medium">Medium</span>
<span class="priority priority--low">Low</span>
```

### Due-date badge
Escalates by colour, icon **and** wording, so it reads without colour. Your app picks the state and writes the relative text; put the absolute date in `title`.
```html
<span class="due due--later" title="Nov 27, 2026"><span class="icon">event</span>Due in 3 days</span>
<span class="due due--soon" title="Nov 24, 5:00 PM"><span class="icon">schedule</span>Due in 4h</span>
<span class="due due--overdue" title="Nov 22, 2026"><span class="icon">warning</span>Overdue 2d</span>
<span class="due due--done" title="Completed Nov 20"><span class="icon">check</span>Done · Nov 20</span>
<span class="due due--none">No due date</span>
```
| State | When | Icon |
| --- | --- | --- |
| `--later` | more than the warning window away | `event` |
| `--soon` | inside the warning window (24h is a sensible default; choose per use) | `schedule` |
| `--overdue` | past due — count up ("Overdue 2d") | `warning` |
| `--done` | completed — show when | `check` |
| `--none` | no date set | none |

### Radio buttons — *pure CSS, native inputs*
```html
<div class="radio-group">
  <label class="radio-group__option"><input class="radio" type="radio" name="poll" checked> Every hour</label>
  <label class="radio-group__option"><input class="radio" type="radio" name="poll"> Daily</label>
</div>
```
For 2–4 short, always-visible options prefer the segmented control; use radios for longer lists or longer labels.

### Alerts / banners
Persistent inline messaging — for transient feedback use the toast instead.
```html
<div class="alert alert--warning">
  <span class="icon">warning</span>
  <div class="alert__content">
    <span class="alert__title">Optional title</span>
    <span>3 sensors have not reported in over an hour.</span>
  </div>
  <button class="icon-btn icon-btn--sm"><span class="icon">close</span></button>  <!-- optional dismiss; wire the click yourself -->
</div>
```
Variants: `--info` `--success` `--warning` `--error`.

### Breadcrumbs
```html
<nav class="breadcrumbs">
  <a href="#">Dashboard</a>
  <span class="icon">chevron_right</span>
  <a href="#">Facilities</a>
  <span class="icon">chevron_right</span>
  <span class="breadcrumbs__current">Zone 4</span>
</nav>
```

### List
Icon + content + trailing rows, for items where fields are descriptive rather than compared column-to-column (if column headers would help, use the table). Add `list--interactive` for hover states.
```html
<div class="card">
  <div class="list list--interactive">
    <div class="list__item">
      <span class="icon">build</span>
      <div class="list__content">
        <span class="list__title">Work order #4211 closed</span>
        <span class="list__meta">Compressor A-12 · J. Moreno</span>
      </div>
      <span class="list__trailing">12m ago</span>
    </div>
  </div>
</div>
```

### Progress
```html
<div class="progress"><div class="progress__bar" style="width:68%"></div></div>
<div class="spinner"></div>          <!-- also --sm / --lg -->
```

### Stat card & sidebar nav
```html
<div class="stat-card">
  <div class="stat-card__label"><span class="icon">bolt</span>Active jobs</div>
  <div class="stat-card__value">128</div>
  <div class="stat-card__delta stat-card__delta--up">▲ 12% this week</div>
</div>
<!-- accent variant: add stat-card--accent -->

<nav class="sidebar">
  <div class="nav-section">Overview</div>
  <a class="nav-item is-active"><span class="icon">dashboard</span>Dashboard</a>
  <a class="nav-item"><span class="icon">monitoring</span>Reports</a>
  <div class="nav-section">Operations</div>
  <a class="nav-item"><span class="icon">task_alt</span>Tasks</a>
</nav>
```
`.nav-section` is an optional overline-style group header.

### Property panel (description list)
Label/value pairs on a native `<dl>`. Values take any content — badges, avatars, links, mono IDs, a copy button (`.icon-btn` inside the value is sized down automatically).
```html
<dl class="props">
  <div class="props__row"><dt class="props__label">Status</dt><dd class="props__value"><span class="badge badge--primary">In progress</span></dd></div>
  <div class="props__row"><dt class="props__label">Assignee</dt><dd class="props__value">Morgan Kim</dd></div>
  <div class="props__row"><dt class="props__label">Asset ID</dt>
    <dd class="props__value"><span class="text-mono">AST-00912</span>
      <button class="icon-btn" aria-label="Copy asset ID"><span class="icon">content_copy</span></button></dd></div>
</dl>
```
- **Label width:** 104px by default; set `--props-label-width` on the `.props` to change it.
- **Grid (`props--grid`):** label above value in wrapping columns — a summary band at the top of a record page. Column minimum is `--props-min` (160px).
- **Grouped:** put `<div class="props__section">Details</div>` between rows for overline group headers (hairlines between rows drop away once sections are used).
- **Editable rows:** put an inline edit (§6) in the value; the whole row tints on hover and the pencil appears at the row end.
  ```html
  <div class="props__row"><dt class="props__label">Category</dt>
    <dd class="props__value"><div class="inline-edit" data-inline-edit>
      <button class="inline-edit__display" type="button"><span class="inline-edit__value">HVAC</span><span class="icon">edit</span></button>
      <input class="inline-edit__input" aria-label="Category" hidden>
    </div></dd></div>
  ```
- **Show more:** mark extra rows `props__row--more` and follow the `<dl>` with a toggle (behaviour in `immaterial.js`):
  ```html
  <button class="props__more" data-props-more="wo-props" aria-expanded="false"><span class="icon">expand_more</span><span class="props__more-label">Show 4 more fields</span></button>
  ```
  `data-props-more` is the panel's `id` (leave it empty if the button directly follows the `<dl>`); `data-less-label` sets the expanded text (default "Show fewer").

### Floating toolbar
An elevated pill of actions that floats over content (M3 floating toolbar). Reuses `.icon-btn`; `.icon-btn--selected` shows a toggled action. Pure CSS: show or hide it by toggling the `hidden` attribute.
```html
<div class="floating-toolbar" role="toolbar" aria-label="Report actions">
  <button class="icon-btn" aria-label="Edit"><span class="icon">edit</span></button>
  <button class="icon-btn" aria-label="Comment"><span class="icon">add_comment</span></button>
  <button class="icon-btn icon-btn--selected" aria-pressed="true" aria-label="Show annotations"><span class="icon">visibility</span></button>
  <span class="floating-toolbar__divider"></span>
  <button class="icon-btn" aria-label="Share"><span class="icon">share</span></button>
</div>
```
- **Colour:** standard is `surface-container`; add `floating-toolbar--vibrant` for a `primary-container` fill.
- **Orientation:** add `floating-toolbar--vertical` (and `aria-orientation="vertical"`) for maps, canvases and side-anchored tools.
- **Placement:** position it yourself (e.g. `position:absolute` inside a relative container), or add `floating-toolbar--fixed` to pin it to the viewport: bottom-centre, or end-centre when vertical.

**Contextual (bulk-action) variant.** Shown while table rows are selected; carries a clear button, a count, and labelled actions. The inverse fill keeps it distinct from the row-selected tint. Add `floating-toolbar--tonal` for a quieter surface treatment. Put destructive actions last with `floating-toolbar__danger`.
```html
<div class="floating-toolbar floating-toolbar--contextual floating-toolbar--fixed" role="toolbar" aria-label="Actions for selected tasks" hidden id="bulk-bar">
  <button class="icon-btn" aria-label="Clear selection"><span class="icon">close</span></button>
  <span class="floating-toolbar__label">3 selected</span>
  <span class="floating-toolbar__divider"></span>
  <button class="floating-toolbar__action"><span class="icon">person_add</span>Assign</button>
  <button class="floating-toolbar__action"><span class="icon">sync_alt</span>Status</button>
  <button class="icon-btn floating-toolbar__danger" aria-label="Delete selected"><span class="icon">delete</span></button>
</div>
<script>
  // app-side: show while anything is selected, keep the count current
  bulkBar.hidden = selectedCount === 0;
</script>
```

---

## 5. Cards & header treatments

Base card:
```html
<div class="card">
  <div class="card__body">…</div>
</div>
```

The title sits **inside** the card, anchored one of two ways:

**1a — Inside, with divider** (the default)
```html
<div class="card">
  <div class="card__header card__header--divider">
    <span class="card__title"><span class="icon">ecg_heart</span>Asset health</span>
  </div>
  <div class="card__body">…</div>
</div>
```

**1b — Inside, filled tonal bar** *(wrap in `card--clip` so the bar honours the radius)*
```html
<div class="card card--clip">
  <div class="card__header card__header--filled">
    <span class="card__title" style="color:inherit"><span class="icon">ecg_heart</span>Asset health</span>
  </div>
  <div class="card__body">…</div>
</div>
```

---

## 6. Components that use JS

`immaterial.js` auto-initialises on load and exposes `window.Immaterial`.

### Dialog
Markup lives in the page, hidden. A trigger opens it by id.
```html
<button class="btn btn--danger" data-dialog-open="del-dialog">Delete</button>

<div class="dialog-scrim" id="del-dialog" hidden>
  <div class="dialog">
    <div class="dialog__icon dialog__icon--error"><span class="icon">delete_forever</span></div>
    <div class="dialog__title">Delete 3 tasks?</div>
    <div class="dialog__text">This can't be undone.</div>
    <div class="dialog__actions">
      <button class="btn btn--outlined" data-dialog-close>Cancel</button>
      <button class="btn btn--danger" data-dialog-close>Delete</button>
    </div>
  </div>
</div>
```
- Opens via `data-dialog-open="ID"`, closes via `data-dialog-close`, a click on the scrim, or **Esc**.
- Programmatic: `Immaterial.openDialog('del-dialog')` / `Immaterial.closeDialog('del-dialog')`.

### Toast / snackbar
No markup needed — call it:
```js
Immaterial.toast('Task created and added to the queue');

Immaterial.toast('Task deleted', {
  actionLabel: 'Undo',
  onAction() { restore(); },
  duration: 6000        // ms; 0 = sticky
});
```
Returns a `dismiss()` function. Toasts stack in a bottom-centre host that's created on first use.

### Menu / split button
Wrap a trigger and a `.menu` in a positioned `[data-menu-wrap]`. The trigger carries `data-menu-toggle`.
```html
<div class="split-button" data-menu-wrap>
  <button class="btn btn--filled split-button__main">Create task</button>
  <button class="btn btn--filled split-button__arrow" data-menu-toggle aria-label="More">
    <span class="icon">arrow_drop_down</span>
  </button>
  <div class="menu menu--right" hidden>
    <button class="menu__item">Create &amp; assign…</button>
    <button class="menu__item">Save as draft</button>
  </div>
</div>
```
Opens on trigger click; closes on item click, outside click, or Esc. The same pattern works for any dropdown — the trigger doesn't have to be a split-button arrow.

**Rich items** — menu items are flex rows: optional leading `.icon`, label, optional `.menu__trailing` (keyboard shortcut or count). `.menu__divider` separates groups; add `menu__item--danger` to destructive actions (place them last, after a divider).

### Menu popover — deferred commit (filter)
Add `menu--deferred` for multi-select filters: items become `<label>`s wrapping a native `.checkbox`, and a `.menu__footer` holds Clear/Apply. Clicks inside a deferred menu don't close it; `[data-menu-clear]` unchecks everything, `[data-menu-apply]` closes the menu and fires `menuapply` on it (`e.detail.values` = checked input values). Use the default instant menu for actions and single-select; use deferred when applying each change immediately would be wrong (e.g. re-running a table query per checkbox).
```html
<div data-menu-wrap style="position:relative">
  <button class="btn btn--tonal" data-menu-toggle><span class="icon">filter_list</span>Status</button>
  <div class="menu menu--left menu--deferred" hidden id="status-menu">
    <label class="menu__item"><input type="checkbox" class="checkbox" value="Open" checked>Open<span class="menu__trailing">24</span></label>
    <label class="menu__item"><input type="checkbox" class="checkbox" value="Done">Done<span class="menu__trailing">86</span></label>
    <div class="menu__footer">
      <button class="btn btn--text btn--sm" data-menu-clear>Clear</button>
      <button class="btn btn--filled btn--sm" data-menu-apply>Apply</button>
    </div>
  </div>
</div>
<script>
  document.getElementById('status-menu').addEventListener('menuapply',
    e => applyFilter(e.detail.values));
</script>
```

### Combobox — type-to-filter picker
An outlined `.field` with a listbox under it. Typing filters the options and bolds the match; ↑/↓ + Enter pick, Esc closes. Behaviour comes from `immaterial.js` via `data-combobox` (call `Immaterial.init()` after injecting one dynamically). Each option needs a `.combobox__label` (the text that's matched and shown in the field); `data-value` is optional and defaults to the label.

**Single-select** — picking fills the input and closes; the current value shows a trailing check. Options can be plain or rich (avatar / icon, secondary line, trailing count).
```html
<div class="combobox" data-combobox>
  <div class="field field--block combobox__field">
    <label class="field__label" for="assignee">Assignee</label>
    <span class="icon field__leading">person_search</span>
    <input class="field__input combobox__input" id="assignee" placeholder="Search people">
    <button class="combobox__clear" type="button" aria-label="Clear"><span class="icon">close</span></button>
    <span class="icon combobox__caret">arrow_drop_down</span>
  </div>
  <div class="combobox__list" hidden>
    <div class="combobox__option" data-value="mk">
      <span class="combobox__avatar">MK</span>
      <span class="combobox__text">
        <span class="combobox__label">Morgan Kim</span>
        <span class="combobox__meta">Facilities lead · Zone 4</span>
      </span>
    </div>
    <div class="combobox__option" data-value="jm" aria-selected="true">…</div>   <!-- starts selected -->
    <div class="combobox__divider"></div>
    <div class="combobox__create" data-combobox-create><span class="icon">person_add</span>Invite “<span class="combobox__create-label"></span>”</div>
    <div class="combobox__empty" hidden>No matches</div>
  </div>
</div>
```

**Multi-select** — add `combobox--multi`. Options show a checkbox; each pick becomes a removable input chip inside the field and the list stays open. Backspace on an empty input removes the last chip. (The clear button is for single-select; leave it out here.)
```html
<div class="combobox combobox--multi" data-combobox>
  <div class="field field--block combobox__field">
    <label class="field__label" for="tags">Tags</label>
    <input class="field__input combobox__input" id="tags">
    <span class="icon combobox__caret">arrow_drop_down</span>
  </div>
  <div class="combobox__list" hidden>
    <div class="combobox__option" aria-selected="true"><span class="combobox__label">HVAC</span><span class="combobox__trailing">31</span></div>
    <div class="combobox__option"><span class="combobox__label">Roof</span><span class="combobox__trailing">14</span></div>
    <div class="combobox__divider"></div>
    <div class="combobox__create" data-combobox-create><span class="icon">add</span>Create tag “<span class="combobox__create-label"></span>”</div>
  </div>
</div>
```

- **Events:** `comboboxchange` on the `.combobox` — `e.detail` is `{ value, label }` (single) or `{ values }` (multi). `comboboxcreate` fires when the create row is picked: the library adds the query as a new option and selects it; `e.detail` is `{ value, option }` so you can persist it (or remove `option` if the save fails).
- **Create row:** optional. It appears only when the query is non-empty and doesn't exactly match an existing option; `.combobox__create-label` is filled with the query. The divider hides with it.
- **Empty state:** optional `.combobox__empty` shows when nothing matches and there's no create row.
- **Rich rows:** `.combobox__avatar` (initials circle) or a leading `.icon`, `.combobox__text` wrapping `__label` + `__meta`, and `.combobox__trailing` for a count.
- **Notch:** the floating label follows the field rule in §9 — match its background to the surface behind the field.

**Input chip on its own.** `.chip--input` with a `.chip__remove` button works outside a combobox (e.g. a row of active filters); wire the remove click yourself.
```html
<span class="chip chip--input">HVAC<button class="chip__remove" aria-label="Remove HVAC"><span class="icon">close</span></button></span>
```

### Inline edit — click-to-edit values
For table cells and property-panel values. Hovering shows a tint, underline and pencil; click (or Enter on the focused value) swaps in the editor. **Enter** or leaving the field saves, **Esc** cancels. Delegated in `immaterial.js` — no init call, works on rows added later.
```html
<td>
  <div class="inline-edit" data-inline-edit>
    <button class="inline-edit__display" type="button"><span class="inline-edit__value">12</span><span class="icon">edit</span></button>
    <input class="inline-edit__input" type="number" min="0" required aria-label="Estimated hours" data-error="Enter a number of hours" hidden>
  </div>
</td>
```
- **Saving:** listen for `inlineedit` (bubbles) — `e.detail` is `{ value, previous, element, waitUntil }`. Pass your save promise to `waitUntil()` and the cell shows a spinner, then a "Saved" tick. If the promise rejects (with an `Error` or a string), the old value is restored and the message shows under the field with what they typed kept for fixing. Without `waitUntil` the edit just counts as saved.
  ```js
  table.addEventListener('inlineedit', e => {
    e.detail.waitUntil(api.update(rowId(e.detail.element), { hours: e.detail.value }));
  });
  ```
- **Validation:** native constraints on the input (`required`, `min`, `pattern`, `type="number"`…) run before saving; `data-error` replaces the browser's message.
- **Select editors:** use a `<select class="inline-edit__input">` instead of an input — it saves on change. Put the raw value in `data-value` on the `.inline-edit` when the shown text differs from the option value.
- **States** (set by the script, styleable): `.is-editing`, `.is-saving`, `.is-saved`, `.is-error`.

### Slider
```html
<div class="slider" data-slider
     data-min="1" data-max="8" data-step="1" data-value="3"
     data-output="#dur" data-suffix=" hours" aria-label="Duration">
  <div class="slider__track"></div>
  <div class="slider__fill"></div>
  <div class="slider__thumb"></div>
</div>
<span id="dur">3 hours</span>
```
- `data-output` (optional) is a selector whose text is updated with `value + data-suffix`.
- Supports pointer drag and keyboard (arrows / Home / End).
- Listen for changes: `slider.addEventListener('change', e => console.log(e.detail.value))`.

### Tabs
```html
<div data-tabs-scope>
  <div class="tabs" data-tabs>
    <button class="tab is-active" data-tab="all">All <span class="tab__count">9</span></button>
    <button class="tab" data-tab="queued">Queued <span class="tab__count">4</span></button>
  </div>
  <div class="tab-panel" data-tab-panel="all">…</div>
  <div class="tab-panel" data-tab-panel="queued" hidden>…</div>
</div>
```
- Clicking a tab activates it and shows the matching `[data-tab-panel]`.
- Panels are optional — a filter bar can have tabs with no panels; listen for `tabchange` (`e.detail.tab`) and filter your data yourself.
- Wrap tabs + panels in `[data-tabs-scope]` so panel switching stays scoped when a page has several tab groups.

---

## 7. Constructing a data table

The table is a native `<table>` with the `table` class. It fills its container (`width: 100%`); columns size to content by default, or pin widths with a `<colgroup>`.

```html
<div class="card" style="overflow:hidden">
  <table class="table">
    <colgroup><col style="width:44px"><col><col><col><col></colgroup>
    <thead>
      <tr>
        <th><input class="checkbox" type="checkbox"></th>
        <th><span class="table__sort is-active">Task <span class="icon">arrow_upward</span></span></th>
        <th>Category</th>
        <th><span class="table__sort">Priority <span class="icon">unfold_more</span></span></th>
        <th><span class="table__sort">Status <span class="icon">unfold_more</span></span></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><input class="checkbox" type="checkbox"></td>
        <td class="is-primary">Compressor A-12 — quarterly service</td>
        <td class="is-muted">HVAC</td>
        <td><span class="priority priority--medium">Medium</span></td>
        <td><span class="badge badge--primary">In progress</span></td>
      </tr>
      <!-- …more rows… -->
    </tbody>
  </table>
  <div class="pagination">
    <span style="margin-right:8px">1–3 of 9</span>
    <button class="icon-btn icon-btn--sm"><span class="icon">chevron_left</span></button>
    <button class="icon-btn icon-btn--sm"><span class="icon">chevron_right</span></button>
  </div>
</div>
```

**Rules of thumb**
- **Column widths:** optional — leave them to the browser, or pin specific columns via `<col style="width:44px">` in a `<colgroup>`. Add `style="table-layout:fixed"` on the table if you want strict widths regardless of content.
- **Column visibility:** toggle `is-hidden` on the column's `th` + `td` cells — the remaining columns reflow automatically:
  ```js
  // hide/show column index i
  table.querySelectorAll('tr').forEach(r => r.cells[i].classList.toggle('is-hidden'));
  ```
- **Group rows:** insert a full-width header row between groups — columns stay aligned across groups:
  ```html
  <tr class="table__group"><th colspan="3">HVAC</th></tr>
  ```
  Make a group collapsible by adding `table__group--collapsible` and wrapping the label in a toggle button (behaviour is in `immaterial.js`, event-delegated — no init call):
  ```html
  <tr class="table__group table__group--collapsible">
    <th colspan="3"><button class="table__group-toggle"><span class="icon">expand_more</span>HVAC</button></th>
  </tr>
  ```
  Note: `.table__group` rows are skipped by the column-visibility snippet above only if you account for the `colspan` — hide data-row cells, not group rows. When groups exist, sort within groups (or disable sorting) so a sort doesn't scatter group members.
- **Column filters:** an optional `table__filters` row in `<thead>` under the column labels, one filter per column. Text columns use `.table__filter-input`; enum columns use `.table__filter-select` with the existing `.menu` (the `data-menu-toggle` behaviour in `immaterial.js` handles open/close). Placeholder text on inputs is optional — the search icon carries the meaning; add a short one only where the column is wide:
  ```html
  <tr class="table__filters">
    <th>
      <div class="table__filter-input">
        <span class="icon">search</span><input type="text" data-filter-col="0">
      </div>
    </th>
    <th>
      <div data-menu-wrap style="position:relative">
        <button class="table__filter-select" data-menu-toggle><span data-value-label>All</span><span class="icon">arrow_drop_down</span></button>
        <div class="menu" hidden style="left:0;right:0">
          <button class="menu__item menu__item--selected" data-filter-value="">All</button>
          <button class="menu__item" data-filter-value="High">High</button>
        </div>
      </div>
    </th>
  </tr>
  ```
  The *filtering logic itself is app-side* (match rows, set `row.style.display`) since matching rules are data-specific — the `table-filters-mockup.html` file alongside this package has a complete working reference (~40 lines), including the `has-value` selected state and an optional `.table__filter-clear` button.
- **Standalone (no card):** add `table--standalone` to the `<table>` — it gets its own border, rounded corners, and surface background. Note: no footer slot; put `.pagination` outside it if needed.
- **Tighter rows:** add `table--dense` to the `<table>` to tighten row padding beyond the current density (wire it to a `.button-group--icons` toggle). For overall sizing see Density in §2.
- **Selected row:** add `is-selected` to a `<tr>`.
- **Sortable header:** wrap the label in `.table__sort`; add `is-active` and swap the icon (`arrow_upward` / `arrow_downward` / `unfold_more`) to show sort state.
- **Toolbar** above the table:
  ```html
  <div class="toolbar">
    <span style="font-size:16px;font-weight:650">Maintenance queue</span>
    <span class="toolbar__spacer"></span>
    <div class="button-group button-group--icons">…density…</div>
    <span class="toolbar__divider"></span>
    <button class="icon-btn icon-btn--sm"><span class="icon">refresh</span></button>
  </div>
  ```

**Behaviour is yours to wire.** Sorting, filtering, select-all and pagination are application logic — the design system only provides the visual states above. A select-all checkbox, for example:
```js
selectAll.addEventListener('change', e => {
  table.querySelectorAll('tbody .checkbox').forEach(cb => {
    cb.checked = e.target.checked;
    cb.closest('tr').classList.toggle('is-selected', e.target.checked);
  });
});
```

---

## 8. Constructing a bar chart

Flex row of bars; each bar's **height is a percentage set inline** (0–100 % of the chart height). Labels are a matching flex row beneath.

```html
<div class="bar-chart">
  <div class="bar-chart__bar" style="height:46%"></div>
  <div class="bar-chart__bar" style="height:62%"></div>
  <div class="bar-chart__bar" style="height:88%"></div>
</div>
<div class="bar-chart__labels">
  <span class="bar-chart__label">Mon</span>
  <span class="bar-chart__label">Tue</span>
  <span class="bar-chart__label">Wed</span>
</div>
```

- Chart height is fixed by `.bar-chart` (96px by default; override with an inline `height`).
- Convert data to a percentage yourself: `height = value / max * 100`.
- Keep the label count equal to the bar count so columns line up (both use `flex:1`).
- Bars use `--chart-bar` and brighten to `--primary-hover` on hover.

For anything beyond simple bars (axes, lines, stacks) reach for `<svg>` or `<canvas>` — Immaterial doesn't ship a charting engine.

---

## 9. Text fields — a note on the notch

The floating label (`.field__label`) and the card notch (`.card__notch`) use the same trick: a small element positioned over the container's top border, filled with the **background colour behind it**, so the border appears to break around the text.

- `.field__label` defaults to `background: var(--surface)` — correct when the field is inside a card.
- If a field sits directly on the page, override to `var(--surface-dim)`.
- Get this colour wrong and you'll see a stripe of border passing through the label.

---

## 10. Browser support

Uses modern CSS: custom properties, `:has()`, `color-mix()`, relative colour syntax (`oklch(from …)`), and `light-dark()`. Targets evergreen Chrome / Edge / Firefox / Safari (2024+). No build step, no polyfills, no dependencies.

## 11. Class index

| Area | Classes |
| --- | --- |
| Typography | `.text-value` (28/700) `.text-title` (16/650) `.text-body` (14/400) `.text-label` (13/500 muted) `.text-overline` (11/700 caps) `.text-mono` (13 mono) |
| Buttons | `.btn` · `--filled` `--tonal` `--outlined` `--text` `--danger` · `--sm` `--lg` |
| Icon buttons | `.icon-btn` · `--filled` `--selected` `--sm` |
| Split button | `.split-button` `.split-button__main` `.split-button__arrow` |
| Menu | `.menu` `--left` `--right` `--deferred` · `.menu__item` `--selected` `--danger` · `.menu__trailing` `.menu__divider` `.menu__footer` |
| Segmented | `.segmented` `.segmented__option` `.segmented__check` |
| Button group | `.button-group` `--icons` · `.is-active` |
| Chips | `.chip` `--selected`/`.is-selected` `--assist` `--input` · `.chip__remove` |
| Fields | `.field` `--block` `--pill` `--sm` `--error` `--select` `--area` · `.field__label` `__input` `__leading` `__trailing` `__caret` `__error` |
| Combobox | `.combobox` `--multi` `.is-open` · `.combobox__field` `__input` `__clear` `__caret` `__list` `__option` (`.is-active`, `aria-selected`) `__label` `__text` `__meta` `__avatar` `__trailing` `__match` `__divider` `__create` `__create-label` `__empty` · `[data-combobox]` `[data-combobox-create]` |
| Slider | `.slider` `.slider__track` `__fill` `__thumb` `__scale` |
| Switch / checkbox | `.switch` `.switch__track` `__thumb` · `.checkbox` |
| Cards | `.card` `--clip` · `.card__header` `--divider` `--filled` · `.card__body` `__title` |
| Badges | `.badge` `--primary` `--success` `--warning` `--neutral` · `--dot` (quiet weight) · `.priority` `--high` `--medium` `--low` |
| Due date | `.due` `--later` `--soon` `--overdue` `--done` `--none` |
| Tabs | `.tabs` (`--pill`) `.tab` `.is-active` `.tab__count` `.tab-panel` |
| Toolbar | `.toolbar` `.toolbar__spacer` `.toolbar__divider` |
| Dialog | `.dialog-scrim` `.dialog` `.dialog__icon` `--error` `__title` `__text` `__actions` |
| Snackbar | `.snackbar-host` `.snackbar` `.snackbar__action` |
| Progress | `.progress` `--tall` `.progress__bar` · `.spinner` `--sm` `--lg` |
| Table | `.table` (on `<table>`) `--dense` `--standalone` · `tr.is-selected` · `th/td.is-hidden` · `td.is-primary` `td.is-muted` · `.table__sort` `.is-active` · `.table__group` `--collapsible` `.table__group-toggle` · `.table__filters` `.table__filter-input` `__filter-select` `.has-value` `__filter-clear` · `.pagination` |
| Radio | `.radio` · `.radio-group` `.radio-group__option` |
| Alert | `.alert` `--info` `--success` `--warning` `--error` · `.alert__content` `__title` |
| Floating toolbar | `.floating-toolbar` `--vibrant` `--vertical` `--fixed` `--contextual` `--tonal` · `.floating-toolbar__divider` `__label` `__action` `__danger` · reuses `.icon-btn` `--selected` |
| Breadcrumbs | `.breadcrumbs` `.breadcrumbs__current` |
| List | `.list` `--interactive` · `.list__item` `__content` `__title` `__meta` `__trailing` |
| Property panel | `.props` (on `<dl>`) `--grid` `.is-expanded` · `.props__row` `--more` · `.props__label` `__value` `__section` `__more` `__more-label` · `[data-props-more]` |
| Inline edit | `.inline-edit` `[data-inline-edit]` `.is-editing` `.is-saving` `.is-saved` `.is-error` · `.inline-edit__display` `__value` `__input` `__status` `__spinner` `__error` |
| Chart | `.bar-chart` `.bar-chart__bar` `.bar-chart__labels` `.bar-chart__label` |
| Nav / stats | `.sidebar` `.nav-section` `.nav-item` `--active`/`.is-active` · `.stat-card` `--accent` `.stat-card__label` `__value` `__delta` `--up` `--down` |

| JS API | |
| --- | --- |
| `Immaterial.toast(msg, opts)` | show a snackbar → returns `dismiss()` |
| `Immaterial.openDialog(id)` / `closeDialog(id)` | control dialogs |
| `Immaterial.setTheme('light'\|'dark'\|'auto')` | switch theme |
| `Immaterial.setIntensity('muted'\|'balanced'\|'vibrant', el?)` | set colour intensity (page, or one section) |
| `Immaterial.setDensity('compact'\|'standard'\|'roomy', el?)` | set density (page, or one section) |
| `Immaterial.init(root?)` | wire sliders/tabs/comboboxes in newly-added markup |
