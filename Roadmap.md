# Roadmap

## Current status: v0.1.0 (prototype)

The full front end is functional: public event index and detail pages, auth
flow with demo accounts, player and organizer dashboards, and the sideline
scoring screen. Data is static and accounts live in the browser.

---

## Phase 1: Foundation (complete)

- [x] **Event desk redesign** — editorial hero, spotlight grid, season queue
      with date rails, calendar view, search with `⌘/Ctrl+K`, filter panel
- [x] **Unified design system** — paper/ink/acid/orange palette across public
      site, auth and dashboards ([Design System](Design-System))
- [x] **Event detail experience** — event-colored hero, tabbed sections,
      scroll reveals, time-zone toggle, follow/share
- [x] **Auth flow** — role-aware signup (player/organizer), persistent demo
      login, redirect-back-to-event (`?next=`)
- [x] **Event registration** — register CTA with signed-out redirect and
      persistent registration state
- [x] **Dashboards** — player (schedule, team, tournaments, profile) and
      organizer (tournaments, teams, schedule, scorekeepers, scoring)
- [x] **Performance & motion** — progressive list loading, viewport reveals,
      reduced-motion support, static generation of all event pages
- [x] **Community standards** — license, code of conduct, contributing,
      security policy, issue/PR templates, wiki

---

## Phase 2: Real backend (next)

### Priority: High

- [ ] **Database** — Postgres (Neon/Supabase) with events, teams, games,
      users and registrations tables
- [ ] **Production auth** — replace `localStorage` demo with a real provider
      (Auth.js, Clerk or Supabase Auth); keep the current role model
- [ ] **Server API routes** — `POST/GET /api/events`, `/api/games`,
      `/api/registrations` with Zod validation on every boundary
- [ ] **Event registration persistence** — registrations tied to real
      accounts and visible to organizers

### Priority: Medium

- [ ] **Live scoring sync** — events table or WebSocket broadcast so spectator
      pages update without refresh
- [ ] **Organizer CRUD** — create/edit events from the dashboard instead of
      static fixtures
- [ ] **CSV import** — team/roster import wired up

---

## Phase 3: Product depth

- [ ] Email notifications (schedule changes, game moved fields)
- [ ] QR code spectator links per event/field
- [ ] Multi-language (events span PH, JP, SG, HK, AU, KR, TW, TH…)
- [ ] PWA offline mode for scorekeepers on spotty fields
- [ ] Accessibility audit + automated tests (Vitest/Playwright)

---

## Ideas / parked

- Team pages with rosters and spirit scores
- Historical season archive with stats leaders
- Dark mode for the new design system (tokens are already scoped for it)
