# Data Reference

Sidelines currently runs on static fixtures plus browser-stored demo state.
This page documents every data source and its shape.

## Events — `src/lib/events-data.ts`

Each `EventItem` (see `src/types/index.ts`):

| Field | Type | Example |
| --- | --- | --- |
| `slug` | string | `"harbor-spring-open"` (route `/events/[slug]`) |
| `name` | string | `"Harbor Spring Open"` |
| `start` / `end` | ISO date | `"2026-10-07"` |
| `city` / `country` | string | `"Manila"` / `"Philippines"` |
| `code` | string | `"PH"` (country chip) |
| `tags` | string[] | `["Open", "Outdoor", "Tournament"]` |
| `status` | `"upcoming" \| "past"` | drives the Upcoming/Past tabs |
| `featured` | boolean? | shows in the spotlight block |
| `live` | boolean? | orange "Live now" badge |
| `teams` | number | team count / avatar stack |
| `color` | hex string | event accent (`--event-color`) |
| `monogram` | string | `"HSO"` tile letters |
| `hasLogo` | boolean | `false` → date tile instead |

**Filter groups** (same file): Division (Open/Women/Mixed), Setting
(Outdoor/Indoor/Beach), Type (Tournament/League). The browser ANDs across
groups and ORs within a group.

**Helpers:** `formatRange`, `dayOf`, `monthShort`, `monthLabel`, `getEvent`,
`dayOf`. All dates format in UTC so server and client render identical text.

**Adding an event:** append an entry to `events[]`, then add a matching detail
fixture in `event-detail.ts`. `generateStaticParams()` will build the page
automatically.

## Event detail — `src/lib/event-detail.ts`

`getEventDetail(slug)` returns everything the detail page needs: venue, timezone,
facts, announcements, teams, matches, pools, bracket, standings, stats, MVP
votes and crew. Sections with no results yet render the "Not available yet"
empty state.

## Mock dashboard data — `src/lib/mock-data.ts`

| Export | Used by | Contents |
| --- | --- | --- |
| `tournaments` | Organizer home | 3 tournaments with Live/Draft status |
| `teams` | Organizer teams | 7 teams with pool/seed |
| `games` | Schedule, scoring | 6 games with time, field, score, status |
| `keepers` | Scorekeepers | 4 people with field assignment |
| `roster`, `MY_TEAM`, `JOIN_CODE` | Player team page | Ironwood roster |
| `openTournaments` | Player "Find tournaments" | Real events with `slug` links to registration |

`Game.status` is `"live" | "final" | "next"` — shared with `StatusBadge`.

## Demo accounts & session — `src/lib/auth.ts`

Storage keys (all `localStorage`, JSON):

| Key | Shape |
| --- | --- |
| `sidelines.demo.accounts` | `[{ email, name, password, role }]` |
| `sidelines.demo.session` | `{ email, name, role }` |
| `sidelines.demo.registrations` | `["event-slug", …]` |

Behavior:

- **Sign up** (player/organizer) → validates with Zod, stores the account,
  auto-signs in, then redirects to `?next=` or the role home.
- **Log in** → password check for known accounts; emails starting with
  `player` fall back to the player dashboard for quick demoing.
- **Register for event** → signed-out users are sent to
  `/login?next=/events/<slug>` and returned after auth.

## Validators — `src/lib/validators/auth.ts`

- `loginSchema`, `signupSchema` (legacy generic form), `playerSignupSchema`,
  `organizerSignupSchema`
- Shared option lists: `positions`, `levels`, `matches`, `orgTypes`, `volumes`
