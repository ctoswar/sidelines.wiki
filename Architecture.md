# Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                      │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │  Public site │  │  Events      │  │  Auth            │   │
│  │  Home / About│  │  Index +     │  │  Login / Signup  │   │
│  │  Header/Footer│  │  Detail      │  │  Role selection  │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
│  ┌──────────────┐  ┌──────────────┐                          │
│  │  Player      │  │  Organizer   │                          │
│  │  Dashboard   │  │  Dashboard   │                          │
│  └──────────────┘  └──────────────┘                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        FEATURE LAYER                        │
│                                                             │
│  src/features/auth       Auth forms (react-hook-form + zod) │
│  src/components/events   Event browser, cards, detail shell │
│  src/components/dashboard Sidebar, headers, toasts, badges  │
│  src/components/ui       Shared primitives (loading dots)   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                          DATA LAYER                         │
│                                                             │
│  ┌──────────────────┐  ┌─────────────────┐  ┌────────────┐  │
│  │  Static data     │  │  Validators     │  │  Local     │  │
│  │  events-data.ts  │  │  validators/    │  │  demo      │  │
│  │  mock-data.ts    │  │  auth.ts (zod)  │  │  accounts  │  │
│  │  event-detail.ts │  │                 │  │  (localStorage) │
│  └──────────────────┘  └─────────────────┘  └────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Tech stack

- **Next.js 15** — App Router, React Server Components, static generation
- **React 19** — UI library
- **TypeScript 5** — type safety across pages, data and validators
- **Tailwind CSS 3** — utility styling driven by CSS custom properties
- **Zod** — schema validation for login and signup forms
- **react-hook-form** — form state, errors and submission

No database, API server or state library is used yet — data is static and demo accounts live in `localStorage`.

## Project structure

```
src/
├── app/                      # Next.js App Router routes
│   ├── page.tsx              # Public event index (event desk)
│   ├── about/                # Product/about page
│   ├── events/[slug]/        # Event detail (SSG per event)
│   ├── (auth)/               # login, signup, signup/player, signup/organizer
│   ├── player/               # Player dashboard (layout + pages)
│   └── organizer/            # Organizer dashboard (layout + pages)
├── components/
│   ├── events/               # Event browser, cards, detail shell, sections
│   ├── dashboard/            # Sidebar, page header, status badge, toast
│   ├── ui/                   # Shared primitives
│   ├── site-header.tsx       # Global marketing header
│   └── site-footer.tsx       # Global marketing footer
├── features/
│   └── auth/                 # AuthShell, fields, forms, Google button
├── lib/
│   ├── auth.ts               # Demo auth: signup, login, session, registration
│   ├── events-data.ts        # Event list + date formatting helpers
│   ├── event-detail.ts       # Full detail fixture per event
│   ├── event-time.ts         # Timezone conversion for schedules
│   ├── mock-data.ts          # Teams, games, keepers, open tournaments
│   └── validators/auth.ts    # Zod schemas and option lists
└── types/index.ts            # Shared interfaces (EventItem, Game, Team…)
```

## Routing map

| Route | Type | Purpose |
| --- | --- | --- |
| `/` | Static | Event index with search, filters, spotlight, calendar |
| `/about` | Static | Product story and features |
| `/events/[slug]` | SSG | Event detail with tabbed sections |
| `/login`, `/signup/*` | Dynamic | Auth (query param `next=` redirects back) |
| `/player/*` | Static | Player dashboard: schedule, team, tournaments, profile |
| `/organizer/*` | Static | Organizer dashboard: tournaments, teams, schedule, scoring |

## Rendering strategy

- Public pages are **statically generated** (`npm run build` prerenders 31 routes).
- Auth pages are **dynamic** because they read `searchParams` for the `next` redirect.
- Event detail pages use `generateStaticParams()` — every event gets a prebuilt page.
- Long event lists render progressively with `IntersectionObserver` (5 events per batch).
- Detail sections reveal on scroll via a lightweight `IntersectionObserver`, with a `prefers-reduced-motion` fallback.

## Authentication (demo)

`src/lib/auth.ts` implements a browser-only demo:

1. **Signup** validates with Zod, stores `{ email, name, password, role }` in `localStorage` (`sidelines.demo.accounts`) and signs the user in.
2. **Login** finds the account, checks the password, restores the role, and redirects to `next` (if it starts with `/`) or the role home.
3. **Session** is stored at `sidelines.demo.session` and read by event pages to enable registration.
4. **Event registration** stores slugs at `sidelines.demo.registrations`.

> ⚠️ This is intentionally a prototype. Production requires a real auth provider and database — see [Roadmap](Roadmap).
