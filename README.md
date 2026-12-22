# oGT CV Pool — AIESEC in India

A password-protected website that shows every **applied** outgoing Global Talent application
(**GTa** and **GTe**) of AIESEC in India as one searchable pool. It is built for AIESEC members
(EP managers and the oGT team) so they can find applicants, their contacts and their CVs quickly.

> **Live:** https://india-ogt.vercel.app/ (one login per entity: 24 LCs + `/india`)
>
> **Status (December 2026):** live since 2026-10-16. About 900 applications from about 350
> people in 24 LCs, refreshed every 15 minutes. 98 automated tests pass.

This README is also the hand-over document for building an **iGT (incoming) CV pool** with the
same design. Read [Building the iGT version](#building-the-igt-version) for what to copy, what to
change and what to check first.

---

## Contents

1. [Features](#1-features)
2. [Frameworks and tools](#2-frameworks-and-tools)
3. [How it works](#3-how-it-works)
4. [Design](#4-design)
5. [Iterations](#5-iterations)
6. [Bottlenecks faced](#6-bottlenecks-faced)
7. [Areas for improvement](#7-areas-for-improvement)
8. [Building the iGT version](#8-building-the-igt-version)
9. [Getting started](#9-getting-started)
10. [Project structure](#10-project-structure)
11. [Security and data handling](#11-security-and-data-handling)
12. [Project documents](#12-project-documents)

**Words used in this file**

| Word | Meaning |
|---|---|
| EXPA | AIESEC's global platform. It holds every applicant, opportunity and application. |
| LC / MC | Local committee (one city or university chapter) / member committee (one country). India's MC id on EXPA is `1585`. |
| oGT / iGT | Outgoing / incoming Global Talent. oGT = Indians applying abroad. iGT = people from abroad applying to Indian opportunities. |
| GTa / GTe | Global Talent / Global Teacher, the two programmes. EXPA programme ids `8` and `9`. |
| EP / EP manager | Exchange participant (the applicant) / the AIESEC member who looks after them. |
| Entity | One login of this site: an LC, or `/india` for the whole country. |
| Sync | A job that copies data from EXPA into our own database. |
| Upsert | "Insert or update": add a row if it is new, update it if it already exists. |
| RLS | Row Level Security: per-table access rules inside the database. |

---

## 1. Features

### What a visitor sees

| Feature | Details |
|---|---|
| **Entity list** | `/` lists the entities (`/india` first, then A–Z). No applicant data on this page. |
| **Login per entity** | `/<entity>` asks for that entity's password. A login lasts 30 days in that browser. An LC sees only applicants whose home LC is that LC; `/india` sees everyone. **Log out** is in the navbar. |
| **One card per applicant** | Newest application first. The card shows name, LC, GTa/GTe badge(s), the company box of their newest matching application (company, work area, dates, weeks), "+N more applications", View CV and the applied date. 12 cards per page. |
| **Details popup** | Clicking a card (or Tab + Enter) opens everything: email and phone with copy buttons, LinkedIn, EP manager(s) with contacts, languages, every application (company name links to its page on aiesec.org), professional experiences, View CV. A centred popup on laptops, a bottom sheet on phones. |
| **Search** | Name, email, company, work area, LC and EP manager name. |
| **Filters** | LC (only on `/india`) and work area. Each option shows how many applicants it has. "Clear" resets search and filters. |
| **Pages** | "‹ Previous 1 … 4 [5] 6 … 79 Next ›"; on phones "‹ Page 5 of 79 ›". |
| **Shareable view** | Search, LC, work area and page live in the address (`?q=…&lc=…&area=…&page=…`). Refresh keeps the view; Back undoes a change. |
| **Statistics** | Two cards beside the title: **Applicants** (people, applications, number of LCs and work areas) and **GTa vs GTe** (ring + counts). "24 LCs ▾" and "8 work areas ▾" open the full lists; clicking a row filters by it. |
| **CSV export** | One row per application, for exactly what is searched and filtered, with all spec fields, experiences, languages and the opportunity link. Opens correctly in Excel. |
| **"Last updated"** | The time of the last successful sync. Turns amber when it is more than 1 hour old. |
| **Light / dark mode** | Dark by default; the choice is remembered per browser. |
| **Responsive** | Works from 320 px phones to 1920 px screens, with large touch targets. |

### Which applications are in the pool

| Rule | Detail |
|---|---|
| Status | "Applied" in EXPA (`open` in the API) |
| Programmes | GTa and GTe |
| Applicant's home | AIESEC in India (MC `1585`) |
| Closed LCs | Hidden (their name starts with `Closed [`) |
| Ended slots | Hidden from the day after the slot ends, India time. A slot ending today is still shown. |
| India National Office | Shown, like an LC |

### What the data looks like (2026-10-28)

903 applications from 349 people. 14 people have 10 or more applications. That is why a card
is one **person**, not one application.

---

## 2. Frameworks and tools

| Part | Choice | Version (package.json) | Why |
|---|---|---|---|
| Website (pages **and** server) | [Next.js](https://nextjs.org) App Router | 16.4.2 | Front end and server in one project, on one host (Vercel). |
| UI library | React | 19.3.0 | Comes with Next.js. |
| Language | TypeScript | 5.x | Catches mistakes before running. Used by the website and the sync job. |
| Styling | Plain CSS (`src/app/globals.css`) | — | User decision: no Tailwind. |
| Fonts | Lato 400/700, Playfair Display 600 via `next/font/google` | — | Picked in `docs/design/type-lab.html`. |
| Database | [Supabase](https://supabase.com) (hosted Postgres), free plan, Mumbai | `@supabase/supabase-js` 2.118.x | Free, has RLS, has a built-in scheduler (Cron). |
| Data source | EXPA GraphQL API, `https://gis-api.aiesec.org/graphql` | — | Read-only. Only the sync job calls it. |
| Sync job runner | GitHub Actions (`.github/workflows/sync.yml`) | — | Free; secrets stay in GitHub. |
| Sync trigger | Supabase Cron (pg_cron + pg_net), every 15 minutes | — | GitHub's own schedule ran only every 2–5 hours (see [Bottlenecks](#6-bottlenecks-faced)). |
| Running TypeScript scripts | `tsx` | 4.23.x | Runs `scripts/sync.ts` directly. |
| Tests | [Vitest](https://vitest.dev) | 5.0.x | Fast unit tests, TypeScript out of the box. |
| Lint | ESLint + `eslint-config-next` | 9 / 16.4.2 | Style and common mistakes. |
| Hosting | [Vercel](https://vercel.com), Hobby plan | — | Made by the Next.js team; zero setup. |
| Runtime | Node.js | ≥ 22.12 | Needed by Vitest 5 and supabase-js. |
| CSV | Built in the browser | — | No extra library. |

**Rejected options and why**

| Option | Why not |
|---|---|
| Spring Boot (Java) backend | Vercel has no Java runtime, so it needed a second host. |
| Fetching EXPA when a visitor opens the page | A full fetch took **298 seconds**. |
| Tailwind CSS | User decision. |
| `content-visibility: auto` on cards | Made fast scrolling drop to about 1 frame per second. |

---

## 3. How it works

```
Supabase Cron (every 15 min) ──► GitHub Actions: sync job ──► EXPA (read-only)
                                        │
                                        │ pool rules + safety brake
                                        ▼  secret key (can write)
                                 Supabase (Postgres + RLS)
                                        │
                                        │ publishable key (read-only), cached 5 min
                                        ▼
                     Next.js server on Vercel: checks the login, keeps only that
                     entity's applicants, groups them by person
                                        │
                                        ▼
                     Browser: search, filters, pages, statistics, CSV
```

### 3.1 The sync job (`scripts/sync.ts` → `src/lib/sync/run.ts`)

Each run takes 12–28 seconds of work (about 1 minute on GitHub with setup).

1. **Fetch.** Ask EXPA for `allOpportunityApplication(filters: { person_home_mc: [1585],
   programmes: [8, 9], status: "open" })`, 100 per page, **5 pages at a time**. Each request
   has a 60 s timeout and up to 3 attempts.
2. **Clean** each record (`src/lib/expa/mapper.ts`):
   - check the status again (EXPA's filter also lets some rejected and withdrawn records through);
   - format phone numbers (see Bottlenecks); a "phone" with no digits counts as missing;
   - keep only `http(s)` links (blocks `javascript:` links);
   - turn dates into India-time dates;
   - sort professional experiences newest first; keep language names once each.
3. **Pool rules** (`src/lib/pool/rules.ts`): drop closed LCs and ended slots.
4. **Safety brake** (`src/lib/sync/brake.ts`). Write nothing and delete nothing if:
   - EXPA returned a different number of records than it said it has; or
   - nothing is left after the rules; or
   - the pool shrank to less than half of the last successful run.

   The site then keeps showing the last good data.
5. **Write**: upsert the kept rows (500 at a time), then delete rows that are no longer in the
   pool.
6. **Log** one row in `sync_runs` (`success`, `blocked` or `failed`, with counts only). A
   blocked or failed run turns the GitHub run red, and GitHub emails the owner.

Three ways a run starts: Supabase Cron at minutes 7, 22, 37 and 52 (main); GitHub's own hourly
schedule (backup); the **Run workflow** button on GitHub (normal / dry-run / force).

Full rules and edge cases: [`docs/sops/sync.md`](docs/sops/sync.md).

### 3.2 The database (`supabase/*.sql`)

| Table | One row = | Who can read | Who can write |
|---|---|---|---|
| `applications` | one application (all card fields, plus experiences and languages as JSON) | website (publishable key) | sync job only (secret key) |
| `sync_runs` | one sync run | website: only `status` and `finished_at` | sync job only |
| `entities` | one login (`slug`, `name`, `lc_id`, `password_hash`, `session_version`) | website: everything **except** the hash | admin, in the SQL editor |

Passwords are stored only as bcrypt hashes (pgcrypto). The website never sees a hash: it calls
the database function `check_entity_password(slug, password)`, which answers with a version
number or nothing.

### 3.3 The website (`src/app/[entity]/page.tsx` → `src/components/PoolApp.tsx`)

1. **Login check (server).** The cookie `ogt_session` holds `slug.version.expiry.signature`,
   signed with `SESSION_SECRET` (HMAC-SHA256, `src/lib/auth/session.ts`). It is valid only if
   the signature matches, it has not expired, it belongs to this entity and its version equals
   the entity's current `session_version`. Changing a password raises the version, which logs
   that entity out everywhere.
2. **Read (server, `src/lib/db/read.ts`).** All rows, 1000 per request (Supabase's limit),
   cached for 5 minutes with Next.js `"use cache"`.
3. **Keep only this entity's rows** (`src/lib/auth/entities.ts`). Other LCs' applicants never
   reach the browser.
4. **Group by person** (`src/lib/pool/people.ts`). One `PoolPerson` per card, with all their
   applications inside. This also keeps the page small: a person's experiences travel once,
   not once per application.
5. **Browser.** Search, filters, pages, statistics and CSV all run on that list, so they react
   instantly with no extra network requests. The view is written into the address with the
   browser's history API (no reload, no new download).

Full rules and edge cases: [`docs/sops/pool-page.md`](docs/sops/pool-page.md).

### 3.4 How fresh is the data?

Sync every 15 minutes + website cache up to 5 minutes = data is usually **at most about
20 minutes old**. If no sync has succeeded for an hour, the footer turns amber.

---

## 4. Design

The look is **monochrome with Apple "Liquid Glass"-style panels**. All values below are in
`src/app/globals.css`; copy that file as the starting point for the iGT site.

### 4.1 Colours

| Role | Dark mode (default) | Light mode |
|---|---|---|
| Page background | `#000` (pure black) | `#f6f1e7` (warm cream) |
| Text / muted / faint | `#ececec` / `#a8a8a8` / `#808080` | `#1c1915` / `#4a443c` / `#6f675c` |
| Links, focus | `#8cc8ff` | `#0360c4` / focus `#0366d6` |
| Buttons | `#0366d6` (white text, 5.4:1), hover `#0257b8` | same |
| AIESEC blue (accents, bars) | `#037ef3` | same |
| GTa | `#0a8ea0`, text `#86e4f0` | text `#066c7a` |
| GTe | `#f85a40`, text `#ffb1a1` | text `#b3321c` |
| Signals | amber `#fbbf24` (stale data), green `#4ade80` (copied) | `#92400e`, `#15803d` |

Rules:
- Blue is a **slight accent only**: links, buttons, focus outline, active tab, list bars.
- Teal and orange appear **only** on GTa/GTe things (badges, avatars, ring).
- Big statistic numbers and stat icons are white.
- Every text/background pair meets **WCAG AA** contrast (4.5:1). Small text uses deeper or
  lighter shades of a colour to pass.

### 4.2 Typography

| Use | Font |
|---|---|
| Page title ("oGT CV Pool") and applicant names | **Playfair Display 600** (serif), title `clamp(34px, 4.7vw, 46px)` |
| Everything else | **Lato 400 / 700**. No weight above 700. |
| Smallest text | 12 px |

### 4.3 Shapes and spacing

| Token | Value | Meaning |
|---|---|---|
| `--r-card` | 30 px | One plain round corner for every big box: navbar, stuck search bar, stat cards, cards, popup. No squircles (chosen in `docs/design/corner-lab.html`). |
| `--pad-card` | 20 px | Inner padding of cards and tiles. |
| `--r-card-inner` | 10 px | **Concentric corners**: inner radius = outer radius − padding, so nested shapes share one centre. |
| `--pill` | 999 px | Capsules for free-standing controls (buttons, fields, theme switch). |
| `--inset` | 21 px | **One text line**: boxes sit at the page margin, and *all* text starts 21 px inside it (1 px border + 20 px padding), inside and outside boxes. |
| `--nav-h` / `--nav-top` | 68 px / 14 px | Floating navbar height and its gap from the top. |
| `.wrap` | max 1240 px, 16 px side padding | Page width. |

### 4.4 Glass material

`.glass` = a faint top sheen gradient + a translucent fill + a 1 px edge + a bright top-left
"specular rim" (a masked gradient border). **Background blur only on the navbar** (`.blur`),
because blur on many cards made scrolling slow. Browsers without blur, and users who ask for
"reduce transparency", get a solid background.

### 4.5 Page layout (top to bottom)

1. **Floating pill navbar**: AIESEC in India · Applications · theme switch · Export CSV · Log out.
2. **Hero row**: title (and the entity name on an LC page) on the left, the 2 statistic cards on
   the right. The full LC / work-area list drops down under this row.
3. **Sticky search bar**: search + LC filter + work-area filter + Clear.
4. **"Showing 13–24 of 349 applicants"**, then the card grid.
5. **Pagination.**
6. **Footer**: "Last updated …" (left), "Built by Praveen" (right).

### 4.6 Breakpoints

| Width | What changes |
|---|---|
| ≤ 1100 px | Cards: 3 → 2 columns |
| ≤ 960 px | Statistic cards move under the title |
| ≤ 900 px | Search bar splits into two rows |
| ≤ 860 px | Navbar links hidden |
| ≤ 760 px | Search bar slides away while scrolling down, returns on scrolling up (never while a field has focus); pagination shows arrows only |
| ≤ 640 px | Cards: 1 column; popups and stat lists become **bottom sheets**; pagination "‹ Page 5 of 79 ›" |
| `pointer: coarse` (touch) | Every tap target at least 44 px |
| `hover: hover` (real mouse) | Hover lifts and hover effects; phones skip them, because a tap "sticks" as a hover |

### 4.7 Motion

| Curve | Value | Used for |
|---|---|---|
| `--spring` | `cubic-bezier(.34, 1.56, .64, 1)` | Buttons squish on press and spring back |
| `--spring-soft` | `cubic-bezier(.22, 1.25, .36, 1)` | Ring and bar fills |
| Popup glide | `cubic-bezier(.32, .72, 0, 1)` | Fast start, long gentle stop, **no bounce**. 0.36 s desktop / 0.45 s phone in, 0.2 s out |

- Popups are native `<dialog>` elements, animated with CSS transitions and `@starting-style`.
  The backdrop fades in; there is no blur behind the popup.
- Animate only `transform` and `opacity` where possible (cheap for the browser).
- "Reduce motion" turns animations off.
- No blue tap flash on cards and buttons (`-webkit-tap-highlight-color: transparent`).

### 4.8 Components (`src/components/`)

| File | What it is |
|---|---|
| `NavBar.tsx` | Floating navbar, theme switch, Export CSV, Log out |
| `StatsSection.tsx` | The 2 statistic cards, the drop-down list (laptops) and bottom sheet (phones) |
| `AppCard.tsx` | One applicant card |
| `DetailsDialog.tsx` | The details popup |
| `Pagination.tsx` | Page buttons |
| `PoolApp.tsx` | The whole pool page: search bar, filters, address handling, toast, CSV |
| `GateShell.tsx`, `LoginForm.tsx` | Entity list and password box |
| `icons.tsx`, `hooks.ts` | Inline SVG icons, small React hooks |

### 4.9 Design reference files

| File | Contents |
|---|---|
| `docs/design/ui-mockup.html` | The first approved mockup (v10). **Its colours are out of date** (it is still the blue look); the layout is right. |
| `docs/design/type-lab.html` | Font combinations side by side; reuse it for type experiments. |
| `docs/design/corner-lab.html` | Corner shapes compared (current / round 30 / squircle 30). |

---

## 5. Iterations

From `git log` and the Maintenance Log in `CLAUDE.md`.

| Date (2026) | Iteration | What changed and why |
|---|---|---|
| 14 Oct | **Discovery and blueprint** | Spec of 10 fields received. Decided: one card per application, "applied" only, LC filter, search box, CSV, statistics. First plan: Next.js only, fetch EXPA on page load, no database. |
| 14 Oct | **EXPA probe** | Read-only script found the endpoint, field names, India's id (`1585`) and that "Applied" = `open`. Found **2404** applications (expected "100+") and that a full fetch took **298 s**. |
| 15 Oct | **Architecture → sync + database** | Page-load fetching was too slow. Switched to a scheduled sync into Supabase (mentor's suggestion). Added pool rules: hide closed LCs and ended slots (2404 → about 940). |
| 15 Oct | **UI mockup** | 10 mockup versions; measured contrast, speed and responsiveness in headless Chrome. Approved v10. |
| 15 Oct | **Sync job + GitHub Actions** | Parallel fetch cut 298 s to about 17 s. Safety brake, upsert + delete, run log. |
| 16 Oct | **Website v1** | Cards, search, LC filter, statistics, CSV, "Load more". Deployed on Vercel. |
| 16 Oct | **Supabase Cron trigger** | GitHub's schedule ran every 2–5 h, so Supabase now starts the sync every 15 min. |
| 16 Oct | Work-area filter; summary cards + details popup; phone search bar that slides away | Cards were too long on phones. |
| 18 Oct | **Final integration test** | 170/170 sync runs green, largest gap 15.2 min; live site matched the database. One fix: touch-screen list rows 36 → 44 px. |
| 18 Oct | Popup motion; condensed statistics (4 short cards) | Popup flashed then jumped; stats took too much room. |
| 22 Oct | **Monochrome look**; warm cream light mode | User wanted pure black with slight blue accents; plain white was harsh. |
| 23 Oct | Statistics → 2 cards beside the title; Next.js 16.4.2 (security fixes) | Fill the empty space top right. |
| 27 Oct | `npm run sync:dry`; professional experiences + languages; **login per entity** (24 LCs + India) | A dry run had become a real run on Windows; users wanted more EP details; data split per LC. |
| 28 Oct | **Fonts** (Playfair + Lato); **pagination** with the view in the address; one text line (`--inset`); one 30 px corner for all boxes | Design polish picked in the type and corner labs. |
| 28 Oct | **One card per person**; popup lists all applications; opportunity links | 903 applications were only 349 people. |

---

## 6. Bottlenecks faced

Grouped by area. Each one says what happened, the cause, and the fix. The iGT build will likely
hit several of the same.

### 6.1 EXPA (data source)

| Problem | Cause | Fix |
|---|---|---|
| Full fetch took **298 s** | Heavy nested fields (managers, CVs, contacts), one page at a time | Sync job instead of page-load fetching; **5 pages in parallel** → about 17 s |
| Pool was 2404, not "100+" | Many old applications with ended slots, plus closed LCs | Pool rules (closed LCs, ended slots) → about 940 |
| `status: "open"` filter returns some rejected / withdrawn records | EXPA filter leaks (11 of 2399 on 15 Oct) | The mapper checks the status again |
| `https://expa.aiesec.org/graphql` answers 403 | Wrong endpoint for API use | Use `https://gis-api.aiesec.org/graphql?access_token=…` |
| Application-level `cv` always empty | Not filled by EXPA | Use `person.cv_url` |
| `person.top_languages` → HTTP 500 | EXPA bug | Use `person.person_profile.languages` |
| Language level 0–4 has no label | Not defined on EXPA | Show names only |
| Phones: "deleted phone number", country code "India (+91)", invisible direction marks, trunk 0 after the code (`+91 0987…`) | Free-text data entry | `formatPhone` in the mapper handles all four (Italy `+39` keeps its 0) |
| "Wrong EP manager" report | Data entry on EXPA (one ex-member assigned to two leads) | No code change; we show `person.managers` exactly as EXPA has it |
| Token lifetime unknown | Not documented | Still working weeks later; a failed sync emails the owner if it expires |

### 6.2 Scheduling and hosting

| Problem | Cause | Fix |
|---|---|---|
| GitHub's 15-minute schedule ran only every **2–5 hours** | GitHub delays or drops scheduled runs under load | Supabase Cron calls GitHub's "run workflow" API every 15 min; GitHub's schedule stays as an hourly backup |
| GitHub pauses schedules after 60 days without repo activity | GitHub rule for public repos | Monthly keep-alive job re-enables the workflow (undocumented method) |
| Vercel build failed without database settings | With Next.js Cache Components, a `"use cache"` read is pre-rendered **at build time** | Set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` on Vercel for builds too |
| Cache settings dropped the data | `cacheLife` `expire` under 5 min removes the data from the pre-render | `stale 300 / revalidate 300 / expire 3600` |

### 6.3 Database

| Problem | Cause | Fix |
|---|---|---|
| "permission denied" when the website filtered `sync_runs` by `id` | Postgres column permissions also apply to columns used in `WHERE` and `ORDER BY` | Website filters and sorts only by the two columns it may read |
| Only 1000 rows came back | Supabase returns at most 1000 rows per request | Read in pages of 1000 until a short page |
| `SUPABASE_URL` with `/rest/v1/` broke the client | The dashboard shows that suffix; supabase-js adds it itself | Use the bare `https://<id>.supabase.co`; `db-check.mjs` checks this |

### 6.4 Tooling (Windows, Node)

| Problem | Cause | Fix |
|---|---|---|
| `npm run sync -- --dry-run` did a **real** run | PowerShell drops the `--` | `npm run sync:dry` script |
| Vitest would not install | `create-next-app` pins `@types/node@^20`; Vitest 5 needs 22+ | `@types/node@^22`, `engines.node >= 22.12` |
| `tsc` failed: `LayoutProps` not found | Next.js generates route types | `npm run typecheck` runs `next typegen` first |
| `tsx`: "Top-level await is not supported" | The package is CommonJS | Wrap scripts in `main()` |

### 6.5 Front end and performance

| Problem | Cause | Fix |
|---|---|---|
| Page data grew to 1.9 MB (324 KB compressed) | Each person's experiences repeated once per application | Server groups rows by person before sending |
| Slow scrolling with many cards | Blur and masks on every card; rendering hundreds of cards | Blur only on the navbar; 12 cards per page |
| `content-visibility: auto` | Fast scrolling fell to about 1 frame/s | Not used |
| Popup "flash, then jump" on phones | Chrome's blue tap highlight; an easing curve that overshoots | Tap highlight off; no-bounce curve; `@starting-style` transitions |
| Card stayed lifted after closing the popup on phones | Phones treat a tap as a hover that sticks | Hover effects only inside `@media (hover: hover)` |
| A strip above the navbar | CSS margin collapsing through `<body>` | `body { display: flow-root }` |
| Sideways scroll at 320 px | `1fr` grid columns and `<select>` minimum widths | `minmax(0, 1fr)` and `min-width: 0` |
| Touch targets of 34–43 px | Mockup sizes made for a mouse | A `pointer: coarse` block raises them to 44 px |
| Card text showed through the stuck search bar and popup | 94 % opaque backgrounds | Fully opaque backgrounds there |
| Address changes throttled | Browsers limit how often the address may change | Typing updates the address only after a 0.4 s pause |

---

## 7. Areas for improvement

My own assessment, most important first.

| # | Area | Why it matters | Suggested fix |
|---|---|---|---|
| 1 | **No limit on password attempts** | Shared passwords can be guessed by trying many | Count failed attempts per entity / IP in the database and slow down after a few |
| 2 | **One shared password per entity** | Can't tell who logged in or remove one person | Personal logins (e.g. AIESEC email + magic link) if the team wants it |
| 3 | **The sync depends on one person's EXPA token** | If that person leaves AIESEC or the token expires, syncing stops | Ask for an official developer app token owned by the MC |
| 4 | **Monitoring is only GitHub's failure email** | It goes to one person | A daily health check, or alerts in a team channel |
| 5 | Supabase free-plan pause | Unverified whether the cron job counts as "activity" | Watch for a pause email; upgrade if it ever happens |
| 6 | No automated browser tests in the repo | The browser audits were one-off scripts in `.tmp/` | Add Playwright tests for login, search, popup and CSV |
| 7 | `/india` sends the whole pool to the browser | Fine at ~350 people; it will grow | Measure page size before the pool grows a lot; move search to the server if needed |
| 8 | Statistics are v1 | Only counts | Applications per week, conversion to "matched" (needs approval) |
| 9 | Close animation is cut short on Safari / Firefox | `overlay` with `allow-discrete` is Chromium-only (as far as I know; not tested on devices) | Accept, or animate the close with JavaScript |
| 10 | Copy / close buttons stay slightly enlarged after a tap on phones | Sticky hover | Move their `:hover` into `@media (hover: hover)` |
| 11 | Mockup colours are outdated | Confusing for a new designer | Regenerate `ui-mockup.html` from the live site |
| 12 | Notes on applicants | Asked for in discovery, not built | Needs a writable table, so a new write path and access rules |

---

## 8. Building the iGT version

> **Status of this section:** a plan, not tested. The EXPA filter and field names for incoming
> applications below are **guesses based on the oGT research**. Verify each one with a
> read-only probe (copy `scripts/expa-probe.mjs`) before writing code.

### 8.1 What changes in meaning

| | oGT (this site) | iGT (new site) |
|---|---|---|
| Who | People from India applying abroad | People from abroad applying to opportunities **in India** |
| The "LC" of a card | Applicant's **home LC** (in India) | Probably the **host LC** (the Indian LC that owns the opportunity) |
| Login per LC sees | Applicants from that LC | Applicants to that LC's opportunities (to confirm) |
| EP manager | `person.managers` (sending side) | Probably `opportunity.managers` (host side) — to confirm what the team needs |
| Applicant's origin | Always India | New field: applicant's home country / MC |

### 8.2 Likely EXPA changes (verify first)

| Item | oGT value | iGT starting point |
|---|---|---|
| Filter | `person_home_mc: [1585]` | `opportunity_home_mc: [1585]` (seen in public AIESEC tools during research; not tested by us) |
| Programmes | `[8, 9]` | Same ids `[8, 9]` (direction comes from the filter, not the programme) |
| Status | `"open"` | `"open"` |
| LC for filter and login | `person.home_lc { id name }` | `opportunity.home_lc { id name }` |
| Closed-LC rule | applicant's home LC | host LC |
| New field | — | `person.home_mc { name }` or `person.home_lc.country` (check which exists) |

Also check: which applicant contact fields (email, phone, CV) an Indian MC token can read for
foreign applicants, and the fill rate of each field. EXPA may restrict them; the probe will show it.

### 8.3 What to copy unchanged

- The whole design: `src/app/globals.css`, `src/components/*`, fonts, tokens, breakpoints, motion.
- Login system: `src/lib/auth/*`, `supabase/entities.sql`, `src/app/actions.ts`.
- Sync machinery: EXPA client (retries, read-only guard, token redaction), safety brake, delete
  diff, `sync_runs`, GitHub workflow, Supabase Cron trigger.
- Page tools: search, filters, pagination, address handling, statistics, CSV with the formula
  guard, grouping by person.
- The tests. Update them where the meaning changes.

### 8.4 What to change (files)

| File | Change |
|---|---|
| `src/lib/expa/applications.ts` | Filter (`opportunity_home_mc`), requested fields (host LC, applicant's country, host managers) |
| `src/lib/expa/mapper.ts` | Map `home_lc_id` / `home_lc` from the host LC (or rename to `host_lc_*`); new country field |
| `src/lib/pool/rules.ts` | Closed-LC rule on the host LC |
| `supabase/schema.sql` | New columns if any (e.g. `home_country`) |
| `src/app/layout.tsx`, `src/app/page.tsx`, `src/components/PoolApp.tsx` | Title "iGT CV Pool", CSV file name `igt-cv-pool-<slug>.csv` |
| `src/lib/auth/session.ts` | Cookie name `igt_session` (avoids clashing with the oGT cookie) |
| `supabase/scheduler.sql` | The new GitHub repository name in the dispatch URL |
| `src/lib/pool/format.ts` | Opportunity link: still `aiesec.org/opportunity/global-talent/<id>` (check it works for Indian opportunities) |
| `CLAUDE.md`, `docs/sops/*` | Rewrite for iGT **first**, then change the code |

### 8.5 Recommended setup (my recommendation)

Use a **separate copy** of this project: a new GitHub repository, a new Supabase project, a new
Vercel project, and new secrets (`EXPA_ACCESS_TOKEN`, `SUPABASE_*`, a **new** `SESSION_SECRET`,
a new GitHub trigger token). Reason: the two pools then cannot break each other, and a mistake
in one never exposes the other's data. Sharing one database would save little and mix two sets
of access rules.

### 8.6 Order of work

1. Decide the questions in 8.1 with the iGT team (which LC, which EP manager, which fields).
2. Run the read-only probe: count, fill rates, field names, fetch time.
3. Update `CLAUDE.md` and the SOPs.
4. Change the mapper and rules, with tests; run `npm run sync:dry`.
5. Create the database, run the SQL files, `db-check.mjs`, first real sync.
6. Change the titles, deploy on Vercel, add the entities and passwords.
7. Turn on the Supabase Cron trigger; check `sync_runs` for a day.

---

## 9. Getting started

### Prerequisites

- Node.js **22.12+** and npm
- An EXPA access token with national (MC-level) reach
- A Supabase project, a Vercel account, a GitHub repository

### 1. Install

```bash
git clone https://github.com/ElementZ76/aiesec-in-india-ogt-dashboard.git
cd aiesec-in-india-ogt-dashboard
npm install
```

### 2. Configure secrets

Copy `.env.example` to `.env.local` and fill it in. `.env.local` is git-ignored and must never
be committed.

| Variable | Used by | Where to find it |
|---|---|---|
| `EXPA_ACCESS_TOKEN` | Sync job only | Your EXPA access token |
| `SUPABASE_URL` | Sync job and website | Supabase → Project Settings → Data API. Use the bare `https://<id>.supabase.co`, without `/rest/v1/` |
| `SUPABASE_PUBLISHABLE_KEY` | Website (read-only) | Supabase → Project Settings → API Keys (`sb_publishable_…`) |
| `SUPABASE_SECRET_KEY` | Sync job only (can write) | Supabase → Project Settings → API Keys (`sb_secret_…`) |
| `SESSION_SECRET` | Website only | Make one: `node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`. Changing it logs everyone out. |

None of these may ever get a `NEXT_PUBLIC_` prefix: that would send them to the browser.

### 3. Create the database

In Supabase → **SQL Editor**, run these files in order:

1. [`supabase/schema.sql`](supabase/schema.sql): tables, RLS, permissions.
2. [`supabase/entities.sql`](supabase/entities.sql): login table and password functions.
   Then add each entity: `select add_entity('<slug>', '<name>', '<lc id or null>', '<password>');`
   Change a password later with `select set_entity_password('<slug>', '<new>');`.
   **Never write real passwords in a repository file** (the repo is public).
3. [`supabase/scheduler.sql`](supabase/scheduler.sql): the 15-minute trigger. First store a
   fine-grained GitHub token (this repo only, Actions read/write) in Supabase Vault as
   `github_dispatch_token`.

Check the setup:

```bash
node --env-file=.env.local scripts/db-check.mjs
```

### 4. Fill the database and run the site

```bash
npm run sync:dry   # fetch and check, write nothing
npm run sync       # first real sync
npm run dev        # website at http://localhost:3000
```

### Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the website locally |
| `npm run build` | Production build (what Vercel runs) |
| `npm test` | Run all automated tests (Vitest) |
| `npm run typecheck` | Generate Next.js route types, then type-check all TypeScript |
| `npm run lint` | Lint the code |
| `npm run sync` | Real sync run |
| `npm run sync:dry` | Fetch and check everything, write nothing. Use this, **not** `npm run sync -- --dry-run`: PowerShell drops the `--` and that becomes a real run |
| `npm run sync -- --force` | Real run that skips the "less than half" brake. Only after a person has checked that the drop is real |

### Deployment

- **Sync job:** GitHub → Settings → Secrets and variables → Actions: add `EXPA_ACCESS_TOKEN`,
  `SUPABASE_URL`, `SUPABASE_SECRET_KEY`. Run by hand: Actions → **Sync EXPA to Supabase** →
  **Run workflow**.
- **Website:** Vercel project environment variables: `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`,
  `SESSION_SECRET` (needed at build time too). The EXPA token and the Supabase secret key must
  **not** be added to Vercel.

### Tests

98 tests in 7 files cover: the EXPA client (refuses mutations, retries, hides the token), the
mapper (phones, links, dates, invalid records), the pool rules (including India time-zone edges),
the safety brake, a full sync run against fake EXPA and database stand-ins, the login cookie,
and the page tools (search, filters, grouping, pagination, statistics, CSV formula guard).

---

## 10. Project structure

```
.github/workflows/sync.yml   Sync job (hourly backup schedule, manual button, monthly keep-alive)
docs/
  design/                    ui-mockup.html, type-lab.html, corner-lab.html
  sops/sync.md               Rules and edge cases of the sync job
  sops/pool-page.md          Rules and edge cases of the website
scripts/
  sync.ts                    Sync job entry point (npm run sync)
  db-check.mjs               Checks the database connection and access rules
  expa-probe.mjs             Read-only EXPA exploration script
src/
  app/                       Pages: / (entity list), /[entity] (pool), login actions, layout, styles
  components/                Navbar, statistics, cards, popup, pagination, login
  lib/
    expa/                    Read-only EXPA client, query, record mapper
    pool/                    Pool rules, grouping by person, search, view/address, stats, CSV, formatting
    sync/                    One sync run, safety brake, delete list
    db/                      Row types, the website's cached reader, the sync job's writer
    auth/                    Login cookie, entity list and filter
supabase/
  schema.sql                 applications + sync_runs tables, RLS, permissions
  entities.sql               Logins: table, bcrypt password functions
  scheduler.sql              Supabase Cron job that starts the sync every 15 minutes
CLAUDE.md                    Project constitution: rules, schema, UI spec, change log
```

Tests live next to the code they test, as `*.test.ts`.

---

## 11. Security and data handling

- **EXPA is read-only.** The client refuses anything but queries; nothing is ever written to EXPA.
- **The website never calls EXPA.** It reads only from Supabase.
- **Least privilege:**
  - the EXPA token and the database secret key live only in GitHub secrets and `.env.local`;
  - the website holds only a read-only key, and only on the server;
  - RLS and column permissions enforce this inside the database;
  - the GitHub trigger token lives only in Supabase Vault.
- **Every applicant page needs a login.** The server filters before sending, so a browser only
  ever receives its own entity's applicants. Passwords are stored only as bcrypt hashes.
- **Public logs stay clean.** Sync output has counts only (no names, emails, phones or links);
  anything that could contain the token is redacted.
- **CSV formula guard.** Cells starting with `=`, `+`, `-` or `@` get a leading `'`, so a
  spreadsheet never runs them as formulas.
- **Links are checked twice** (sync and website): only `http(s)` links are shown.

---

## 12. Project documents

| File | Contents |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Project constitution: scope, data schema, invariants, UI spec, change log |
| [`docs/sops/`](docs/sops) | Step-by-step rules and edge cases (sync job, pool page) |
| [`findings.md`](findings.md) | Research, decisions and verified EXPA facts |
| [`progress.md`](progress.md) | Dated work log with test results and errors |
| [`task_plan.md`](task_plan.md) | Phase checklist |

---

Built by [Praveen](https://www.linkedin.com/in/praveen-pr190705/) for **AIESEC in India**.
