# Deployment

## Prerequisites

- Node.js 18.18+ and npm 9+
- A [Vercel](https://vercel.com) account (recommended) or any Node host

---

## Local production build

```bash
# Clone the repository
git clone https://github.com/ctoswar/sidelines.git
cd sidelines

# Install dependencies
npm install

# Build (runs type checking across all 31 routes)
npm run build

# Serve the production build
npm run start
```

**Access:** http://localhost:3000

---

## Deploy to Vercel

### Option 1 — Vercel dashboard

1. Import `ctoswar/sidelines` at https://vercel.com/new
2. Framework preset: **Next.js** (auto-detected — no changes needed)
3. Click **Deploy**

### Option 2 — Vercel CLI

```bash
npm i -g vercel
vercel          # preview deployment
vercel --prod   # production deployment
```

### Option 3 — Git integration

Pushes to `main` deploy automatically once the repository is linked in the
Vercel dashboard.

---

## Build configuration

| Setting | Value |
| --- | --- |
| Build command | `next build` (npm default) |
| Output | Default Next.js (no custom config in `next.config.mjs`) |
| Node version | 18.18+ (`engines` not pinned — set in dashboard if needed) |
| Environment variables | none required today |

Notes:

- The app is fully static except the four auth routes, which render on demand
  because they read `searchParams.next`.
- Event pages are pre-rendered from `generateStaticParams()` — adding an event
  requires a rebuild/redeploy.
- No database or external API is called at build time.

---

## Post-deploy checklist

1. `/` loads with the event desk hero and spotlight.
2. Search and filters work (`⌘/Ctrl + K` focuses search).
3. `/signup/player` creates an account; `/login` accepts it afterwards.
4. `/events/harbor-spring-open` → **Register for event** redirects through
   login and returns to the event.
5. Mobile width: no horizontal scroll, sidebar collapses to a horizontal nav.

---

## Troubleshooting

- **Build fails on type check** — run `npm run build` locally first; the
  error output names the file and line.
- **Demo accounts "disappeared"** — they live in the browser's
  `localStorage`; clearing site data or using another browser/device starts
  fresh. This is expected until real auth lands (see [Roadmap](Roadmap)).
- **Images/fonts missing** — fonts load from Google Fonts via `next/font`;
  the build machine needs network access.
