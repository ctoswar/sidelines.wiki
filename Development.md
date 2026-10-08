# Development

## Prerequisites

- Node.js 18.18+ (Node 20 LTS recommended)
- npm 9+

## Getting started

```bash
# Clone the repository
git clone https://github.com/ctoswar/sidelines.git
cd sidelines

# Install dependencies
npm install

# Start the dev server
npm run dev
```

Open http://localhost:3000.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build + type checking (must pass before a PR) |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |

## Working on a feature

```bash
git checkout -b feature/my-change
# ...make changes...
npm run build
git commit -m "feat: short description"
git push
```

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)
(`feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `chore:`).

## Conventions

- **TypeScript strict** — shared interfaces live in `src/types/index.ts`;
  Zod schemas in `src/lib/validators`.
- **Styling** — Tailwind utilities first; reusable patterns as `@layer
  components` (`.btn`, `.inp`) or scoped classes (`.events-*`,
  `.workspace-*`). Add new colors as CSS variables, never hard-coded hex in
  JSX (inline `--event-color` is the exception — it's data-driven).
- **Client vs server** — pages are Server Components by default; add
  `"use client"` only when using hooks/state/events.
- **Forms** — react-hook-form + zodResolver; errors rendered by the shared
  `Field`/`SelectField` components.
- **Data** — new events go in `src/lib/events-data.ts`; detail fixtures in
  `src/lib/event-detail.ts`.
- **Accessibility** — label icon buttons (`aria-label`), use `aria-pressed` /
  `aria-selected` for toggles, keep the reduced-motion fallback for any new
  animation.

## Testing your change

Manual checklist (no automated tests yet):

1. `npm run build` passes — 31 routes, no type errors.
2. `/` — search (`⌘/Ctrl+K`), filters, tab switch, calendar view, lazy loading.
3. `/events/<slug>` — tabs, follow/share, register (logged out → redirects
   through login and returns to the event).
4. `/signup/player` and `/signup/organizer` — create account, then log out and
   log back in.
5. `/player` and `/organizer` — navigation, toasts, scoring screen.
6. Resize to mobile width — no horizontal overflow or overlapping rows.
