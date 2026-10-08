# Design System

Sidelines uses one editorial "matchday paper" visual system across the public
site, auth, and dashboards. Everything is driven by CSS custom properties in
`src/app/globals.css`.

## Colors

| Token | Light | Usage |
| --- | --- | --- |
| `--desk-paper` | `#f4f0e7` | Page background (warm paper) |
| `--desk-card` | `#fffdfa` | Card surfaces |
| `--desk-ink` | `#17231f` | Primary text, dark buttons, active nav |
| `--desk-muted` | `#69746e` | Secondary text |
| `--desk-line` | `#d2cabe` | Borders, separators, grid lines |
| `--desk-acid` | `#c8ef70` | Highlight: active tabs, hover shadows, live pills |
| `--desk-orange` | `#ef653d` | Accent: eyebrows, arrows, live status, focus rings |

Legacy Tailwind tokens (`bg`, `fg`, `card`, `line`, `brand`, `flag`) map onto
these via `:root` variables, so older components stay consistent.

> Dark mode: the original `prefers-color-scheme` dark palette still exists for
> legacy surfaces. New surfaces scope their own light tokens
> (`.events-page`, `.event-detail-page`, `.workspace-shell`, `.auth-page`,
> `.about-page`) so they render identically in both schemes.

## Typography

- **Display / headlines:** Barlow Condensed 600–700 (`font-score`) — tight
  tracking (`-0.03em` to `-0.055em`), line-height around `.8–.95`.
- **Body:** DM Sans (`font-sans`).
- Uppercase micro-labels (eyebrows, section labels): `.68rem`, weight 800,
  letter-spacing `.14em`.

Fonts load through `next/font/google` in `src/app/layout.tsx`.

## Layout & spacing

- Marketing/public containers: `max-w-6xl` with `px-5 sm:px-8`.
- Dashboard main column: `max-w-5xl`/`max-w-6xl` with `p-5 md:p-10`.
- Hairline borders (`1px solid var(--desk-line)`) instead of heavy shadows.
- Faint 84px grid texture overlays on hero sections via CSS gradients + mask.

## Motion

All motion is CSS-only and lightweight — no animation libraries.

| Effect | Where | Notes |
| --- | --- | --- |
| `desk-reveal` | Hero, spotlight cards | Staggered fade-up on load |
| `workspace-enter` | Dashboard/auth content | 10px fade-up, 60ms stagger |
| `detail-reveal` | Event detail sections | IntersectionObserver adds `.is-visible` |
| `loading-dot` | `LoadingDots` component | 3-dot pulse for auth submits |
| Row hover | Event/dashboard rows | Acid offset shadow + arrow nudge |

Rules:

- Every animation is disabled under `@media (prefers-reduced-motion: reduce)`.
- Hover transforms stay at 2–5px; no parallax or large transitions.
- Progress lists use `IntersectionObserver`, never continuous timers.

## Components & conventions

- **Buttons:** `.btn` (outline) and `.btn-pri` (ink/green primary). Primary
  buttons must have explicit foreground colors — never rely on inherited
  `text-white` over themed backgrounds.
- **Event colors:** each event sets `--event-color` inline; rows, tiles and
  detail heroes pick it up automatically.
- **Cards/rows:** grow with content (`min-height: 0` + padding) — avoid fixed
  heights so metadata/avatars never overlap separators.
- **Focus:** global `:focus-visible { outline: 3px solid var(--flag) }`.
- **Loading:** use `src/components/ui/loading-dots.tsx` for submit states.
