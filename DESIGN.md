# DESIGN.md — Design System

`src/app.css` is the source of truth for what ships. This file defines the system agents should reuse and extend.

> **Status:** the refinements and on-demand components below are not yet in `app.css`. Implement from §8, then delete this note.

**Direction:** quiet, precise, fast to scan. The same system serves a one-page app and a production tool.

1. **One dark action per view.** Everything else is outlined or text.
2. **Hairlines, not shadows.** Shadows are only for things that float (toast, dialog, menu).
3. **State is always visible.** Hover, focus, disabled, busy and invalid are part of a component, not polish.
4. **Density follows the task.** Airy for reading, compact for operating.

## 1. Foundations

- **TailwindCSS 4** via `@import "tailwindcss"` + `@plugin "@tailwindcss/typography"`.
- **Fonts** (`@theme` in `app.css`, loaded via Fontsource in `src/main.ts`):
  - `--font-sans: "Geist Variable", "Geist", ui-sans-serif, system-ui, …`
  - `--font-mono: "Geist Mono Variable", "Geist Mono", ui-monospace, …`
- **Base:** background `#fff`, text `neutral-900`, antialiased. Selection is neutral-900 with white text.
- **Palette:** white + Tailwind `neutral-*`. Red for danger and errors only. No brand color, no dark mode.

### Color roles

| Role | Value |
|---|---|
| Text | `neutral-900` |
| Secondary text, hints, labels | `neutral-500` (`neutral-600` on `neutral-100`) |
| Placeholder, disabled, decoration | `neutral-400` — never for text people must read |
| Borders | `neutral-200`; `neutral-100` for row dividers |
| Wells and hover | `neutral-50` / `neutral-100` |
| Code surface | `neutral-950` |
| Danger | `red-600`; `red-700` on `red-50` |

`neutral-400` on white is about 2.6:1, below the 4.5:1 needed for small text.

### Shape, size, motion

| Aspect | Rule |
|---|---|
| Radius | Pill: buttons, badges. `xl`: form controls. `2xl`: containers. `md`: inline chips. |
| Control height | `--control-h`: 40px, or 32px inside `.compact`. |
| Spacing | 4px grid. 8–16px within a group, 24px between groups, 48px between sections. |
| Focus | 2px `neutral-900` outline, 2px offset, via `:focus-visible`. White on dark surfaces. |
| Motion | 150ms color and press transitions. No entrance animations. Respect reduced motion. |
| Numbers | `tabular-nums` wherever values are compared or update live. |

**Chrome sync:** `theme_color` / `background_color` in `vite.config.ts` and the `theme-color` meta in `index.html` must match the app chrome. Known mismatch: `#0f172a` is a slate navy, while the UI is white and neutral. Left unchanged until decided.

## 2. Layout

| Class | Usage |
|---|---|
| `.page` | Default shell: `max-w-xl`, `min-h-dvh`, `px-6 py-24`. On every top-level `main`. |
| `.page-wide` | *On demand.* Add to `.page` for tables and dashboards: `max-w-5xl`, `py-12`. |
| `.compact` | *On demand.* Tightens controls and table rows inside it. |
| `.section` | Top border + `mt-12 pt-8`. Headed by `.h2`. |
| `.footer` / `.footnote` | Footer bar / mono microcopy. |
| `.actions` | CTA row under a hero (border-t, wraps). |
| `.meta` | Inline meta row with `.dot` separators. |
| `.toolbar` | *On demand.* Filters and actions above data. Primary action last. |

## 3. Type

| Class | Usage |
|---|---|
| `.eyebrow` | Mono, xs, uppercase, tracking-widest, neutral-500. Only when it adds context the title lacks. |
| `.title` | `text-4xl → sm:text-5xl`, medium, tracking-tighter, balanced. One per page. |
| `.lede` | 17px/7, neutral-500, `max-w-md`. |
| `.body` | 15px/7, neutral-500, `max-w-md`. |
| `.h2` | lg, medium, tight. |
| `.link-inline` | neutral-900, underline neutral-300 → 500 on hover. |
| `.link-quiet` | sm neutral-500 → 900. |
| `.hint` | xs neutral-500. |

Use mono only for code, IDs, timestamps and microcopy. Use sentence case elsewhere.

## 4. Components

**Core** is what simple apps need. **On demand** is added to `app.css` when first used, and removed with its last usage.

### Core

- **`.btn-primary`** — neutral-900 pill, white text, `active:scale-[0.98]`.
- **`.pre` / `.code`** — dark scrollable block / bordered inline chip. `.pre .code` strips the chip.
- **`.steps`**, `.step-title`, `.step-body` — ordered instructions.
- **`.note`** — neutral-50 well, 13px.
- **`.form`**, `.field`, `.label`, `.input`, `.form-error` — see `knowledge/frontend-patterns.md` §5. Pair `.label` with `for`/`id`. With every `.form-error`, set `aria-invalid="true"`, `role="alert"` and `aria-describedby`. Inputs are 16px on mobile to prevent iOS zoom.
- **`.toast`** (`.toast-text`, `.toast-btn-solid`, `.toast-btn-quiet`) — bottom-center pill, used by `PwaUpdate.svelte`.
- **`.github-link` / `.github-icon`** — mono xs, neutral-500 → 900.

### On demand

| Class | Usage |
|---|---|
| `.btn-secondary` | Outlined. Alternative actions. |
| `.btn-ghost` | Borderless. Toolbars and row actions. |
| `.btn-danger` | Red outline. Destructive actions only. |
| `.select`, `.textarea` | Same states as `.input`. |
| `.card` | A self-contained object. Don't wrap page sections in cards or nest them. |
| `.table-wrap` + `.table` | Data lists. `.num` right-aligns numeric cells. |
| `.badge` | Status as dot + word. `data-tone="idle"` (hollow) or `"danger"`. |
| `.empty` | Says what is missing and offers the next action. |
| `.skeleton` | Loading placeholder shaped like the content. |
| `.dialog` | Native `<dialog>` opened with `showModal()`. |

## 5. Production behavior

- **Data views** handle four states: loading, empty, error (with retry) and ready.
- **Pending actions** set `disabled` and `aria-busy="true"`. Keep the label so the button doesn't jump.
- **Destructive actions** need undo, or a dialog that names the object. Label the button with the verb (“Delete project”), not “OK”.
- **Errors** say what failed and what to do next. Keep them inline until resolved, not in a toast.
- **Color never carries status alone.** Pair it with a word.
- **Icon-only buttons** need an `aria-label`.

## 6. Markdown rendering

- Post body renders via `{@html post.html}` inside `<article class="prose prose-neutral max-w-none pt-8">` (`src/routes/Post.svelte`). `prose-neutral` replaces the plugin's default gray.
- Constrain layout with `.page`, not by overriding `prose` internals. Typography modifiers are fine.
- Headings arrive with a stable `id` and an empty `.heading-anchor` link (see `knowledge/content-authoring.md`). It shows `#` on heading hover or keyboard focus.

## 7. Changing the system

1. **Re-skin** through `@theme` tokens.
2. **Add a component** as a semantic class in `@layer components`. No ad-hoc utility dumps in Svelte.
3. **Share styles** with grouped selectors. Tailwind 4 can't `@apply` a custom component class.
4. **Prune freely:** `app.css` keeps only classes used by `src/`.
5. **Document** additions here.

**Before shipping UI:** check 320px width, keyboard-only use, 200% zoom, long text and all data states.

## 8. Reference CSS

Merge into existing definitions; don't duplicate selectors. Copy only the on-demand blocks you use.

```css
/* Base and core refinements */
@layer base {
  :root { --control-h: 2.5rem; --row-y: 0.75rem; }
  :focus-visible { outline: 2px solid var(--color-neutral-900); outline-offset: 2px; }
}

@layer components {
  .eyebrow, .hint, .footnote, .github-link { @apply text-neutral-500; }
  .title { @apply tracking-tighter text-balance; }
  .lede, .body { @apply text-pretty; }

  .btn-primary, .btn-secondary, .btn-ghost, .btn-danger {
    @apply inline-flex h-(--control-h) items-center justify-center gap-2 rounded-full border px-5 text-sm font-medium whitespace-nowrap transition active:scale-[0.98] disabled:pointer-events-none disabled:opacity-50 motion-reduce:transition-none;
  }
  .btn-primary { @apply border-neutral-900 bg-neutral-900 text-white hover:bg-neutral-700; }

  .input { @apply h-(--control-h) w-full rounded-xl border border-neutral-200 bg-white px-3.5 text-base placeholder:text-neutral-400 hover:border-neutral-300 focus:border-neutral-900 disabled:bg-neutral-50 disabled:text-neutral-400 sm:text-sm; }
  .input[aria-invalid="true"] { @apply border-red-600; }

  .heading-anchor::after { content: "#"; @apply ml-2 text-neutral-400 opacity-0; }
  :is(h2, h3, h4):hover .heading-anchor::after,
  .heading-anchor:focus-visible::after { @apply opacity-100; }
}

/* On demand */
@layer components {
  .page-wide { @apply max-w-5xl py-12; } /* define after .page */
  .compact { --control-h: 2rem; --row-y: 0.375rem; }
  .toolbar { @apply flex flex-wrap items-center gap-2; }

  .btn-secondary { @apply border-neutral-200 bg-white text-neutral-900 hover:border-neutral-300 hover:bg-neutral-50; }
  .btn-ghost { @apply border-transparent text-neutral-600 hover:bg-neutral-100 hover:text-neutral-900; }
  .btn-danger { @apply border-red-200 bg-white text-red-600 hover:bg-red-50 hover:text-red-700; }
  [aria-busy="true"]:is(.btn-primary, .btn-secondary, .btn-ghost, .btn-danger)::before {
    content: "";
    @apply size-3.5 animate-spin rounded-full border-2 border-current border-r-transparent motion-reduce:animate-none;
  }

  .select, .textarea { @apply w-full rounded-xl border border-neutral-200 bg-white px-3.5 text-base hover:border-neutral-300 focus:border-neutral-900 disabled:bg-neutral-50 disabled:text-neutral-400 sm:text-sm; }
  .select { @apply h-(--control-h); }
  .textarea { @apply min-h-24 py-2.5; }
  :is(.select, .textarea)[aria-invalid="true"] { @apply border-red-600; }

  .card { @apply rounded-2xl border border-neutral-200 p-5; }

  .table-wrap { @apply overflow-x-auto rounded-2xl border border-neutral-200; }
  .table { @apply w-full text-sm tabular-nums; }
  .table th { @apply bg-neutral-50 px-4 py-(--row-y) text-left text-xs font-medium text-neutral-500; }
  .table td { @apply border-t border-neutral-100 px-4 py-(--row-y); }
  .table tbody tr:hover { @apply bg-neutral-50; }
  .table .num { @apply text-right; }

  .badge { @apply inline-flex items-center gap-1.5 rounded-full border border-neutral-200 px-2 py-0.5 text-xs font-medium text-neutral-700; }
  .badge::before { content: ""; @apply size-1.5 rounded-full border border-current bg-current; }
  .badge[data-tone="idle"]::before { @apply bg-transparent; }
  .badge[data-tone="danger"] { @apply border-red-200 bg-red-50 text-red-700; }

  .empty { @apply rounded-2xl border border-dashed border-neutral-300 px-6 py-12 text-center text-sm text-neutral-500; }
  .skeleton { @apply animate-pulse rounded-md bg-neutral-100 motion-reduce:animate-none; }
  .dialog { @apply m-auto w-[calc(100%-2rem)] max-w-md rounded-2xl border border-neutral-200 bg-white p-6 shadow-xl backdrop:bg-neutral-950/40; }
}
```

## 9. Non-goals (not yet built)

No dark mode, brand palette, success/warning colors, type-scale tokens or code syntax highlighting.

SEO defaults (canonical, OG/Twitter tags, `sitemap.xml`/`rss.xml`/`robots.txt`, per-route `<title>`) ship via `plugins/seo.ts` + `src/Seo.svelte`. Interactive patterns (route + lazy import, `localStore`, async fetch, form + validation) live in `knowledge/frontend-patterns.md` with primitives in `src/lib/`.
