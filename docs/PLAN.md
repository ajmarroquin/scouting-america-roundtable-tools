# Roundtable Tools: Build Plan

Status: v4, October 2026. Phases 0 to 2 are built: sign-in, users, contacts, and roster import. Live at `rpc.pack662nyc.com`.

## What this is

A small web hub for a district roundtable team. Signed-in volunteers get a set of tools that share one contact layer. The first two tools are **Contacts** and **Attendance + Metrics**. Every tool exports to CSV and Excel so data can move into the systems we already use.

The code is public. The data is not. Most of the design below follows from that split.

## Decisions so far

| Topic | Decision |
| --- | --- |
| Hosting accounts | The maintainer's personal accounts, not an employer's. Vercel Hobby. |
| Stack | Neon Postgres and Better Auth (email codes), not Supabase. See "Why Neon". |
| Users | 2 to 10 people sign in. |
| District | The roundtable serves one district. Import keeps that district's rows and drops the rest. |
| Youth | Import adults only. Youth rows are dropped in the browser before anything is saved. Youth can be added by hand when needed. |
| Positions | Import every adult position. Filter later; some announcements go out broadly. |
| Contact source | Scouting America's "all registered people" roster export (CSV). There is no import into Scouting America's tools; data only flows out. |
| Domain | `rpc.pack662nyc.com` for the app. `mail.pack662nyc.com` verified in Resend for sending, so a future pack app can share it. Move to a dedicated domain if the tools outgrow this. |
| Email provider | Resend: transactional email for sign-in codes, Broadcasts for roundtable announcements. |
| Meetings | One session a month. Breakouts are coming but not tracked separately: what matters is whether someone attended the meeting. |
| Attendance capture | A volunteer checks people in by hand. QR self check-in later. |
| Data storage | Approved by the district. |
| Headline metric | What council asks for: the percent of units with at least one representative at a roundtable this scouting year. Goal: 100%. |

## Goals

- One source of truth for roundtable contacts (300 to 500 adults) and the units they serve.
- Fast attendance capture at the meeting, with history that rolls up into useful metrics.
- Import the roster export, keep adults only, and merge it without creating duplicates.
- One-click "copy emails" for any filtered list, and a path to send announcements without using a personal mailbox.
- CSV and XLSX export everywhere.
- Runs on free tiers.

## Non-goals for now

- Two-way sync with my.scouting.org or Scoutbook.
- Importing youth records.
- Public self check-in (see Later ideas).

## Architecture

| Layer | Choice | Why |
| --- | --- | --- |
| Web app | Next.js (App Router) + TypeScript on Vercel Hobby | Native to Vercel; all database access stays on the server |
| UI | Tailwind, shadcn/ui, TanStack Table | Accessible components; 500 rows sort and filter fine in the browser |
| Database | Neon Postgres (Free), added through the Vercel Marketplace | Scales to zero after 5 idle minutes and wakes on the next query in well under a second. No manual restore after quiet weeks. |
| ORM and migrations | Drizzle, migrations in `drizzle/` | Typed queries; schema changes are reviewable in the open |
| Auth | Better Auth with the email OTP plugin, sign-up disabled | 6-digit code by email, no passwords; auth tables live in our own database |
| Email | Resend, sending from a verified subdomain | Free tier: 3,000 transactional emails a month (100 a day), plus 1,000 marketing contacts for Broadcasts |
| CSV parsing | Papa Parse, in the browser | The raw export never leaves the user's machine; only allowed columns from adult rows are sent to the server |
| XLSX export | ExcelJS, loaded only when someone exports | Formatted workbooks; avoids the unmaintained `xlsx` npm package, which has unpatched CVEs |
| Charts | Recharts | Enough for a metrics page |
| Tests and CI | Vitest + GitHub Actions (lint, typecheck, test on every PR) | Free for public repos |

### Why Neon and not Supabase

Supabase was the first idea. Its free tier pauses a project after 7 days without activity, and a paused project stays down until someone restores it from the Supabase dashboard. Roundtable meets monthly, so without a keep-alive job the database would be paused at most meetings. Neon's free tier instead suspends compute after 5 idle minutes and resumes on its own on the next connection.

What we give up: Supabase Auth and row level security. Better Auth covers sign-in. Authorization moves into application code, which is acceptable here because the database has no public API. It is reachable only from our server with a secret connection string. Every server action goes through one `requireRole()` guard in `lib/auth`.

### Hub structure

```
app/
  login/                  email, then code
  (hub)/layout.tsx        auth gate + nav built from the tool registry
  (hub)/page.tsx          hub home: tool cards and quick stats
  (hub)/contacts/
  (hub)/roundtables/
  (hub)/admin/            users, import log, settings, full backup
lib/
  auth/                   Better Auth config, requireRole()
  db/                     Drizzle schema and the only code that queries the database
  tools/registry.ts       one entry per tool: slug, name, icon, minimum role
  import/                 parse, normalize, filter, dedupe (pure functions, unit tested)
  export/                 CSV and XLSX writers shared by all tools
drizzle/                  migrations
tests/fixtures/           synthetic data only, never real exports
```

Adding a tool means a folder under `app/(hub)/` and one registry entry. Contacts and units are shared services every tool can read.

## Data model (first pass)

- **units**: Scouting America unit ID (unique when present), type (Pack, Troop, Crew, Ship, Post, Club), number, designation, chartered organization, district, active flag. Troops carry B or G for linked boys' and girls' troops ("Troop 101 B"). Packs are F (family) or B. Crews and Ships have none.
- **contacts**: first, last, and preferred name; primary and alternate email; phone; member ID (unique when present); youth flag; parent or guardian email (youth only); notes; status (active, not in latest roster, archived); source (import, manual, walk-in); timestamps.
- **affiliations**: links contacts to units with a position (Cubmaster, Committee Chair, and so on). Unit is optional so district positions like Unit Commissioner or Merit Badge Counselor fit the same table. Each carries its registration status and expiry date from the export.
- **meetings**: date, scouting year, title or topic, format (in person, virtual, hybrid), status (held, cancelled), notes. Breakouts are not modeled; attendance is per meeting.
- **attendance**: meeting, contact, unit represented that night (optional), method (manual, legacy import, pasted list), check-in time. Unique on meeting + contact.
- **imports**: who ran it, when, file name, counts (rows read, youth dropped, other districts dropped, new, updated, unchanged, needs review).
- **users, sessions, verifications**: Better Auth tables, plus a role (admin, editor, viewer).
- **audit_log**: imports, merges, deletes, role changes.
- **settings**: districts served, scouting year start month, email separator default.

Meetings are their own records because the current sheets have months with no attendance marked and months with no column at all. A meeting record says whether it happened, which keeps "percent of meetings attended" honest.

## Tool 1: Contacts

- Searchable, sortable table. Filters for unit type, unit, position, district position, registration status, has email, attended in the last N meetings, never attended.
- Contact detail page: units and positions, attendance history, notes.
- Add, edit, and archive by hand. Merge two contacts, keeping attendance from both.
- **Youth, by hand only.** Adding a youth contact requires a parent or guardian email. Whenever a youth is in a copied or exported email list, their parent's address is included automatically, so no message to a youth goes out one-on-one.
- **Copy emails** copies the deduped addresses of whatever is filtered right now, then confirms: "Copied 312 emails. 14 contacts in this list have no email." Separator toggle (comma, or semicolon for Outlook). Option to copy in batches, for example 50 at a time, for sending from a normal mailbox. A short reminder to paste into BCC.
- Export the current view to CSV or XLSX, including a preset shaped for Resend's contact import.

### Import from the roster export

The export has 90 columns, one row per registration. `tests/fixtures/roster-export-sample.csv` reproduces the exact header with synthetic rows covering each case below.

**Columns we read.** Everything else is ignored in the browser and never sent to the server.

| Purpose | Export columns |
| --- | --- |
| Identity | `MemberID`, `FirstName`, `MiddleName`, `LastName`, `Suffix`, `CommonName` (preferred name) |
| Contact | `Email`, then `EmailHome`, then `EmailBus`; `PhoneNo`, `PhoneType`, `PhoneExtension` |
| Youth test | `IsYouth`, `unitPosition`, `aboveUnitPosition` |
| Unit | `UnitID`, `UnitType`, `UnitNo`, `GenderAccepted`, `SponsoringOrg`, `DistrictLong` |
| Unit position | `unitPosition`, `EffectiveDT`, `ExpiryDT`, `RegistrationStatusLong`, `IsPaidRegistration` |
| District position | `aboveUnitPosition`, `aboveUnitDistrictLong`, `aboveUnitEffectiveDt`, `aboveUnitExpiryDt` |

**Never read:** street address, ZIP, county, birthdate, age, gender, ethnicity, citizenship, school, rank, Eagle data, special needs, parent and guardian fields, and the rest of the demographic columns.

**Steps.**

1. Upload the CSV. It is parsed in the browser. The byte-order mark is stripped, and short (truncated) rows are flagged, not guessed at.
2. **Harvest units, then drop youth.** Unit records (ID, type, number, designation, chartered org, district) are read from every row first, youth rows included. Unit details are not personal data, and a unit whose only registered members are youth or "Multiple" adults listed elsewhere must still count toward coverage. Then personal data is dropped for youth rows. A row is youth if `IsYouth` is 1. If `IsYouth` is blank, a row with no unit position and no district position is treated as youth. Age alone is not used: Venturers and Sea Scouts can be 18 to 20 and are still youth members.
3. **Filter by district.** Keep rows whose `DistrictLong` or `aboveUnitDistrictLong` matches the district set in Settings. The export covers more than one district, and district names are not formatted consistently ("SAMPLE DISTRICT 30" vs. "Other River District 15"), so matching is on the exact configured string.
4. **Normalize.** Trim and fix capitalization. Lowercase emails. Standardize phone numbers. Parse dates in either `MM-DD-YY` or `M/D/YYYY` form (both appear in the same column). Read unit numbers as integers (`UnitName` zero-pads to four digits, `UnitNo` does not).
5. **Dedupe.**
   - Inside the file: rows sharing a `MemberID` collapse into one contact with several affiliations, as a safeguard.
   - `RegistrationStatusLong = Multiple`: the export lists these people once, with one unit, and only flags that they hold other registrations. Their other units are added by hand on the contact and are never removed by a later import. The contact shows a "registered in more than one place" hint so it's clear the list may be incomplete.
   - Against the database, in order of confidence: member ID; then email plus first name; then a fuzzy name match (legal "James" vs. preferred "Jim", typos) with a shared unit. Only the first two merge automatically. Fuzzy matches go to a review queue. This matters most for walk-ins and the legacy attendance sheets, which have no member IDs.
   - Families often share one email. Same email with a different first name means two people. These are flagged, not merged.
6. **Preview** before saving: rows read, youth dropped, other districts dropped, new, updated (changed fields shown), unchanged, needs review.
7. **Save** in one database transaction and record it in the import log.
8. People already in the database but missing from this import are marked "not in latest roster". They are never deleted, so recharter churn does not erase attendance history.

Import never overwrites hand-entered notes, preferred names set by hand, or hand-added youth.

## Tool 2: Attendance + Metrics

### Capture

- Check-in screen built for a phone or tablet at the door: today's meeting preselected, type-ahead name search, tap to mark present, undo.
- Walk-in quick add (name, email, unit). Walk-ins are flagged so the next import can match them to official records.
- Bulk mark from a pasted list, such as a Zoom attendance report, using the same matching and review flow as import.

### Legacy import

One-time import of the existing Google Sheets (Name, Unit, a notes column, one column per month marked "Attended"). It creates meetings from the month columns, matches names to contacts with a review step, and parses the notes column into extra units and roles. A month column with no attendance is created as a cancelled meeting (those months had other events), and the importer asks before assuming that. Run it after the first roster import so names match against real records.

### Metrics, first set

**Headline: unit coverage, the number council asks for.**

> Units with at least one representative at a held roundtable this scouting year ÷ active units in the district. Goal: 100%.

- *Active units* come from the latest roster import, read from every row, so units with only youth members still count. Linked troops (B and G) are separate units with separate unit IDs, so each counts on its own.
- *Represented*: if the check-in names the unit the person came for, that unit counts. Otherwise every unit the attendee is affiliated with counts, including units added by hand for "Multiple" registrations.
- Shown as a progress bar toward 100%, with the number of units still to reach.

Supporting metrics:

- **Units not represented** this year, with one-click copy of their leaders' emails. This is the outreach list that moves the headline number.
- Coverage per meeting, and cumulative coverage across the year.
- Headcount per meeting, next to the same month last year.
- New vs. returning attendees, and year-over-year retention.
- Mix by program: Packs, Troops, Crews, Ships.
- Per person: meetings attended this year, last attended, current streak.

### Exports

- Attendance matrix: people by meetings, marked "Attended". Same shape as today's sheet so it drops into existing tools.
- Long format: one row per attendance (date, name, email, unit) for pivot tables.
- Metrics summary.
- The XLSX export puts these on separate sheets in one workbook.

## Announcements (Resend Broadcasts)

Pasting 300+ addresses into a personal mailbox risks recipient caps and spam flags. Resend's free tier includes Broadcasts for up to 1,000 contacts, separate from the sign-in email quota, with unsubscribe links handled for us.

- **Available from Phase 1, no code:** export the filtered list in the Resend preset, import it to a Resend audience, send from the Resend dashboard.
- **Phase 5:** a "Sync to Resend" button pushes the current list (or a saved segment, like "all unit leaders" or "units not represented") to a Resend audience. Unsubscribes come back and are shown on the contact.
- New sending domains need warming up. Send a small test first, and let the first full send go to a list that expects it.

## Security and data handling

The repo is public, so the code assumes anyone can read it.

- **Secrets** live only in Vercel environment variables. `.env*` files are ignored by git. GitHub secret scanning and push protection are on.
- **No real data in git.** `*.csv` and `*.xlsx` are ignored everywhere except `tests/fixtures/`, which holds synthetic data only.
- **Sign-in** is a 6-digit email code, 10-minute expiry, limited attempts. Sign-up is disabled on the server, so unknown addresses get no code and no account. Admins add users. Rate limits are stored in the database, not memory, because serverless instances do not share memory.
- **Authorization**: all data access is server-side through `lib/db`, and every server action and route handler calls `requireRole()`. No database credentials or queries in the browser.
- **Roles**: admin (users, imports, deletes, merges, settings), editor (contacts, attendance), viewer (read, export, copy emails).
- **Data minimization**: only the columns listed above are stored. Youth are never imported.
- **Hosting protection**: Vercel Authentication stays on for preview deployments and the `*.vercel.app` URLs. The app is public only on its custom domain, where our own sign-in applies.
- **Environments**: Neon's `main` branch is production. Preview deployments never get `DATABASE_URL`, even though the Neon integration attaches it to Preview: `lib/db/url.ts` gives previews only `PREVIEW_DATABASE_URL`, meant for a Neon branch with fake data. Until that's set, previews have no database.
- **Backups**: the free tier's restore window is short. The admin page gets a full backup export (every table, XLSX and JSON).

## Domain and DNS

DNS is at Namecheap. Step-by-step records are in `docs/SETUP.md`.

- App: `rpc.pack662nyc.com`, a CNAME to Vercel.
- Email: `mail.pack662nyc.com` is verified in Resend. Its records sit on sub-names of `mail.`, so the pack site and the pack's existing email are unaffected.
- Sender: "Roundtable Tools" display name, `no-reply@mail.pack662nyc.com` for sign-in codes. Announcements use the From name an admin sets on the Announcements page, at the same address, with replies going to the admin who sent it.
- If the tools move to a dedicated domain later, it is a DNS change and a Resend re-verify, about an hour.

## Delivery phases

| Phase | Scope | Size | Main risk |
| --- | --- | --- | --- |
| 0. Foundation (built) | Vercel project, Neon, custom subdomain, Resend domain, Better Auth OTP, users and roles, hub shell, CI | M | DNS and email deliverability |
| 1. Contacts (built) | Units, contacts, affiliations; filters; copy emails; manual youth with parent email; CSV and XLSX export | M | Low |
| 2. Import (built) | Roster parser, youth and district filters, dedupe, preview, save, log. Fuzzy review queue moves to Phase 3, where walk-ins and the legacy sheets need it. | L | Fuzzy match quality |
| 3. Attendance (built) | Meetings, check-in screen, walk-ins, pasted lists, legacy import, exports | M | Name matching on legacy data with no emails or IDs |
| 4. Metrics (built) | Units tool, coverage on meeting pages, council report, outreach list, metrics export | S to M | Low once units are imported |
| 5. Announcements (built) | Resend audience sync, segments, unsubscribe sync | S to M | Sending domain reputation |
| 6. Meeting page (built) | Self check-in at the door, meeting place and join link, filling announcements from a meeting, RSVP, reminders | M to L | A public page in front of a private roster |

Each phase ships to the production URL behind login and gets used at the next roundtable before the next phase starts.

## Phase 0: what was built

- Next.js 16 app with Cache Components; session reads stream inside `<Suspense>`.
- Sign-in by 6-digit email code (Better Auth email OTP). Sign-up disabled; unknown emails get the same response and no email. Codes stored hashed, 10-minute expiry, 3 tries per code, rate-limited sends.
- First admin claimed through `BOOTSTRAP_ADMIN_EMAILS`, only while no admin exists.
- Users page for admins: add, change role, remove. The last admin can't be demoted or removed. Every change is written to `audit_log`.
- Hub home built from the tool registry, filtered by role.
- `proxy.ts` sends visitors without a session cookie to `/login`; every page and action re-checks the session on the server.
- Drizzle schema and migrations; production applies them during the build.
- CI on every PR: lint, typecheck, unit tests, build.

Verified locally against Postgres 16 with a browser test: unknown email gets no code; bootstrap admin signs in; add, duplicate, role change, and last-admin guard; sign-out; viewer can't see or open admin pages; the auth API refuses a self-assigned role; wrong codes lock out; code requests are rate-limited.

## Phases 1 and 2: what was built

- **Contacts** (`/contacts`): search; filters for program, unit, position, email, and status; copy emails with comma or semicolon separators and optional batches of 50 or 100, guardian emails included for youth; export to CSV, Excel, or a Resend contact list. Exports neutralize spreadsheet formulas.
- **Contact page**: roster details, preferred name and notes, positions added by hand (for "Multiple" registrations), archive and restore. Roster fields are read-only there; imports own them.
- **Add contact** (editors): walk-ins and youth. Youth require a parent or guardian email, enforced by a database constraint.
- **Import** (admins): parse in the browser, pick the district, see what's in the file, compare with current contacts, confirm. One transaction per import, serialized with an advisory lock. Logged in `import_run` and `audit_log` with counts only.
- **Tests**: the parser and import plan are covered against the synthetic fixture; the database write runs against a real Postgres in CI.

## Phase 3, part 1: what was built

- **Roundtables** (`/roundtables`, called Attendance until November 2026; `/attendance` links redirect): one per date, held or cancelled, in person, virtual, or hybrid, with an optional topic and start and end times (local to `APP_TIME_ZONE`; a new meeting starts with the latest meeting's times, or 7:00 to 8:30 pm). Listed by scouting year (September to August) with people and units counted per meeting. Editors add and edit; deleting a meeting, which takes its check-ins, is admin-only.
  - **Upcoming meetings** (`lib/attendance/schedule.ts`): the whole year can go on the calendar ahead of time. A meeting dated after today shows as Upcoming ("Scheduled" in the editor), takes no check-ins until its day, and is left out of held counts, coverage, the council report, each person's record, and exports until then.
- **Check-in** (`/roundtables/[id]/check-in`, editors): built for a phone at the door. Search by name, preferred name, or unit; tap to check in, tap again to undo; the search clears after each check-in. "Add a walk-in" prefills the name from the search and checks them in. A walk-in who's already a contact (same email and first name) is just checked in.
- **Meeting page**: who came, what unit each represented, and how they were checked in. A person in several units counts for all of them unless an editor picks the one they came for.
- **Exports**: per scouting year, the old sheet's shape (people by meetings, "Attended", headcount row) and one row per check-in, as CSV or one Excel workbook; per meeting, a CSV.

## Phase 3, part 2: what was built

- **Name matching** (`lib/attendance/match.ts`): matches a typed name to a contact by first and preferred name, nicknames (Jim and James), accents, compound last names (Del Rosario), small typos, and email. A unit named on the sheet breaks ties. Only a confident, unambiguous match is taken on its own; a first name alone, a last initial, or a close spelling goes to review.
- **Review step** (shared): confident matches are picked; guesses wait until someone picks or takes the best guesses; "Someone else…" searches all contacts; unknown names are added as new contacts or skipped.
- **Load an old sheet** (`/roundtables/import`, admins): a CSV download or cells pasted from Google Sheets. Reads the Name column (or first and last), the Unit column, and one column per meeting headed by a month ("Nov 25") or a date; other columns become notes on new contacts.
  - A month heading becomes the 1st of the month unless a meeting that month is already in the app; dates are editable.
  - Empty past months default to cancelled, empty future months to "don't load", and a meeting already in the app keeps its status.
  - New people are walk-ins. They get the units the sheet names as "Adult member", but only units already in the app that the text picks out without doubt ("troop 1 b, g" is Troop 1 B and Troop 1 G; "Troop 1" with both is left alone and noted).
  - When the sheet names exactly one of a person's units, the check-in records it as the unit represented.
  - Loading the same sheet twice adds nothing: meetings are found by date, and check-ins are one per person per meeting.
- **Paste a list** (meeting page, editors): one name per line, a Zoom participant report (using the original name when someone renamed themselves), or cells from a sign-in sheet. After review, everyone is checked in with method "pasted list". A full name that matches nobody defaults to a new contact; a single word, like a device name, defaults to skip.
- **Fixed**: the format badge on the meeting page was blank, because the page read the labels from a client-only file.

## Phase 4, part 1: what was built

- **Unit list** (`/units/load`, admins): Scouting America's Unit Membership Totals report (OLR Membership Status Summary) as CSV. It has unit names and current youth and adult counts, no people and no unit IDs, so units are matched by type, number, and designation.
  - A unit on the list with at least one member counts toward coverage. Before any list is loaded, coverage counts the roster's active units.
  - A troop that changed designation (girls to family) is updated, not duplicated. New units are added. Units listed with no members are left out.
  - The preview shows what will change before anything is saved.
- **Units** (`/units`, a tool on the home page): every unit with sub-district, members from the list, contacts in the app, and how many of the year's roundtables it was represented at.
  - Units not on the council's unit list are flagged: usually a walk-in's unit typed by hand, or a unit that folded.
  - Editors can add a unit by hand. Troops can now be family (F) as well as boys or girls.
- **Unit page** (`/units/[id]`): meetings this year and who came for the unit, how often each person came, and the adults in the app with their positions. A scouting-year picker covers past years.
- **Old sheets**: units written in other columns ("troop 662B, troop 662g, pack 662") become positions for new people and help matching. "Troop 414 G" finds Troop 414 when it's a family troop now.

## Phase 4, part 2: what was built

- **Coverage math** (`lib/attendance/coverage-math.ts`, pure and tested): for each held meeting in a scouting year, the counted units represented, units here for the first time that year, the year's running total, headcount, first-time attendees, and units represented that aren't on the unit list.
- **Meeting page**: four numbers for every held meeting: units at this roundtable (of the counted units), the year so far toward 100%, units here for the first time this year, and people (with first-timers). Units represented that aren't on the council's unit list are called out with a link to Units.
- **Council report** (`/report`, a tool on the home page): coverage for a scouting year as a percentage and progress bar, with what it's measured against (the unit list's date, or the roster before any list).
  - **Units still to reach**, with each unit's Key 3 from contacts (unit leader, committee chair, and the chartered org rep or council unit representative), and one button to copy their emails. Units with no such contact are marked.
  - **By roundtable**: people, units, and the running total with percentages, and the units new at each one.
  - **By unit**: roundtables attended and the last one, including units not on the list.
  - **Export**: one Excel workbook (Summary, By roundtable, By unit, Still to reach) or CSVs.

## Phase 4, part 3: what was built

- **Trends** (`lib/attendance/trends.ts`, pure and tested), on the council report:
  - Different people this year, and how many were at their first roundtable ever.
  - Back from last year: the share of last year's people who came again this year.
  - Coverage by program: packs, troops, crews, and ships reached, of those on the unit list.
  - Each roundtable's headcount next to the same month last year.
  - The Excel export adds these to the summary, a "Same month last year" column, and a By program sheet.
- **Contact page**: a Roundtables card with this year's count of those held, the last one attended, the current streak, and the most recent roundtables with how each was recorded.

## Phase 5: what was built

- **Announcements** (`/announcements`, admins): pick an audience, write a subject and message, preview it, send yourself a test, then confirm and send.
  - **Audiences** (`lib/announcements/audiences.ts`): everyone, Unit Key 3 (unit leader, committee chair, and the chartered org rep or council unit representative), units not at roundtable yet this year, all Cub Scout, Scouts BSA, Venturing, Sea Scouts, and Exploring volunteers, district volunteers, and people who came this year. Always adults with an email who are still in the roster or were added by hand, one per address, and never anyone unsubscribed.
  - **Message** (`lib/announcements/render.ts`): plain text with a small syntax: `#` and `##` headings, `-` and `1.` lists, `**bold**`, `_italic_`, links, `[button: Label](https://…)`, `---` dividers, and {first name}. Everything typed is escaped and only http(s) links are linked. It renders as a table-based email that holds up in Outlook and Gmail: a colored header band, a white card, bulletproof buttons, and a footer with who sent it and Resend's unsubscribe link. Optional preview text sits hidden at the top for the inbox line.
  - **Editor** (`lib/announcements/editor.ts`, `app/(hub)/announcements/compose.tsx`): a toolbar that inserts the syntax at the cursor (Ctrl+B, Ctrl+I, Ctrl+K too, and pasting a link over selected words links them), starter templates, warnings for unfinished links and [bracketed] spots, and a live preview with the inbox line and a phone width.
  - **Look** (`lib/announcements/brand.ts`, stored as the `announcements.brand` setting): admins set the From name, header, color (preset colors that pass contrast with white text), an optional https logo, and a footer line. The From name is quoted around the verified sending address, so mail can come from "Riverbend Roundtable Team" instead of the tool's name.
  - **Sending** (`lib/announcements/send.ts`): first pick up new unsubscribes from Resend, then make the audience's Resend segment match who's in it now (one contact import plus removing anyone who left), then send a broadcast to it. Replies go to the admin who sent it. Each send, or failure with its reason, is kept in a history table and the audit log.
- **Groups** (`/contacts/groups`, `lib/groups/store.ts`, migration 0007): lists built by hand in `contact_group` and `contact_group_member`. Editors make, rename, and delete them, and add or remove people from the contacts list (pick rows, then add to a group, new or existing) or from a contact's page. Every group is also an audience, keyed `group:<id>`. The contacts list filters by any audience or group, and a contact's page lists the audiences they're in and why.
  - **Who an announcement reaches** (`lib/announcements/reach.ts`): one rule for counts, the "who's in it" list, and the send. Youth never; then archived, not in the latest roster, no email, unsubscribed; then one per address, first by name. Everyone left out is listed with the reason.
- **Unsubscribes**: pulled from Resend before each send and by a "Check Resend" button. The contact gets an Unsubscribed badge and is left out of announcements, copied emails, and the Resend export.
- **Keys**: contacts, segments, and broadcasts need a full-access Resend key. The Marketplace key may only send email; in that case add a full-access key as `RESEND_BROADCAST_API_KEY` (the app says so if it hits that).
- **Limits**: Resend's free plan covers marketing email for up to 1,000 contacts, separate from the 100-a-day sign-in email cap, as far as Resend's published plans show. Check before the list grows past that.
- Without a Resend key locally, sends are logged instead (`DEV_UNSUBSCRIBED` fakes unsubscribes for testing).

## Phase 6: the meeting page (planned)

One public page per meeting, reached by a QR code or a link in an announcement. Before the meeting it takes RSVPs; from 30 minutes before the start to 30 minutes after the end it takes check-ins. People find themselves by **email plus last name**, so the page never lets anyone browse the roster. Four PRs, in this order, each merged and verified before the next.

### Rules for everything public

- Route `app/(public)/m/[token]`, outside the hub layout. `proxy.ts` lets `/m/` through without a session. The token is random (128 bits, base64url) in `meeting.public_token`, made when an editor first shows the QR code, and an editor can reset it if the link spreads.
- These are the only server actions with no signed-in caller. Instead of `requireUser()`, each one checks the token, the time window, and a rate limit. AGENTS.md gets a line saying so, so nobody copies the pattern elsewhere.
- **Matching**: an adult contact, not archived, whose email or second email and last name both match (trimmed, case and accents ignored). Youth are never matched. Two matches on one family email: ask "Which one are you?" with first names only. No match: the "new here" form, never "did you mean...".
- **What the page shows back**: first name and unit labels. Never an email, phone, position, or anyone else's name.
- **Rate limits** in a small `public_rate_limit` table: generous per IP, because a whole room shares the venue wifi (about 60 tries per 10 minutes per meeting), plus about 10 tries per email per meeting. A hidden honeypot field stops simple bots. Messages are generic.
- **Written by the public, reviewed by editors**: new people, newly claimed units, and "I'm not with this unit anymore" go to a review list. Roster data is never overwritten by what someone types at the door.

### 6A. Self check-in (built)

Built as planned: `app/(public)/m/[token]` with `lib/selfcheckin/rules.ts` (window, matching) and `lib/selfcheckin/service.ts` (every public step, the link, the review list); migration 0009 adds `meeting.public_token`, `contact.pending_review`, `attendance.units_confirmed`, `attendance_unit`, `checkin_review`, and `public_rate_limit`. The meeting page has the Self check-in card (QR drawn in the browser, copy, download, reset) and the To review list; the volunteer's check-in board refreshes every 15 seconds while the window is open. Verified with a DB test of every path and a phone-viewport browser run.


- **Window**: from 30 minutes before `start_time` to 30 minutes after `end_time` (start plus 2 hours if there's no end), in `APP_TIME_ZONE`. No start time, no window: the link stays closed and the meeting page tells editors to add one. Outside the window the page says when check-in opens, or that it has closed (6C fills the "before" side with RSVP).
- **Known person, units on record**: "Hi Sam. You're checking in and representing Pack 12, Troop 40 & Crew 7." Each unit can be unticked for tonight (not removed from their record), "Not with Troop 40 anymore?" files a removal for review, and "Representing another unit?" adds one from the district unit list, with an optional role. One unit: "...representing Pack 12. Representing more? Add them below." No units: "Which unit are you representing tonight?" plus "District, no unit".
- **New person**: first name, last name, email, units, and "I'm 18 or older" (required; under 18 is told to check in with the volunteer at the table). Creates a contact with source `self_check_in` and `review_status = 'pending'`, checked in right away. Pending contacts are left out of every audience (a new reach reason, "Waiting for review") and carry a "To review" badge in contacts.
- **What counts toward coverage**: a new `attendance_unit (attendance_id, unit_id, approved)` table records the units each check-in represented. Units already on their record count at once; newly claimed units count once an editor approves them. A check-in with no rows keeps today's rule (`attendance.unit_id`, else all their units), so existing data doesn't change.
- **Review list** on the meeting page (editors): new people (approve, "it's actually..." to fold them into an existing contact by moving the check-in and deleting the duplicate, or reject), unit claims (approve adds a hand-added affiliation with the role given, default "Unit volunteer (self-reported)"), and removals (approve deletes a hand-added affiliation; a roster affiliation is only noted, since the next import is the source of truth). Each review is audited.
- **Editor tools** on the meeting page: a Self check-in card with the window ("Opens at 6:30 pm", "Open now", "Closed"), the QR code drawn in the browser (the `qrcode` package; never an outside QR service, which would see the token), copy link, and reset link. The check-in board tags self check-ins and refreshes every 15 seconds while the window is open.
- **Tests**: pure tests for the window and matching normalization. DB tests for a match, no match, youth and archived never matched, a shared family email, idempotent check-in, a claim pending until approved and counted after, a removal, "it's actually...", outside-window and reset-token refusals, and rate limits. A browser check on a phone viewport.

### 6B. Meeting place and join link, and filling an announcement from a meeting (built)

Built as planned (migration 0010, `lib/announcements/meeting-fill.ts`). An empty message starts from the reminder template when a meeting is picked. Until 6C, the button's page is the check-in page, which says when check-in opens.


- `meeting.place` (text) and `meeting.join_url` (https only), edited with the other meeting fields and shown on the meeting page. On the public page the join link appears only after someone is matched or RSVPs, so posting the QR code doesn't hand out the Zoom link.
- In Announcements, a "For meeting" picker of upcoming meetings fills the template's blanks in the text itself, where the sender can still edit them: `[day, date]`, `[date]`, `[time]`, and `[place]` ("on Zoom" for virtual, "at the library or on Zoom" for hybrid), and a button with no address gets the meeting's RSVP link (making the token if needed). The draft warnings then clear on their own.

### 6C. RSVP (built)

Built as planned (migration 0011 `rsvp`). The page takes RSVPs from when the link exists until check-in opens, or through the day for a meeting with no time yet. The "Said yes" and "Haven't answered" audiences cover the next two meetings that have a link.


- Before the window, the same page asks "Coming to roundtable on Thu, Nov 19 at 7:00 pm?" Email plus last name, then "I'll be there" or "Can't make it". Changing your answer is fine. A new person gets the same form as check-in and lands in review.
- `rsvp (meeting_id, contact_id, response, updated_at)`, one per person per meeting.
- After answering yes: the join link for virtual or hybrid meetings, and an "Add to calendar" .ics file.
- Meeting page (editors): RSVP counts and the list. The check-in board marks who said yes, to speed up the door.
- Audiences for each upcoming meeting: "Said yes to Nov 19" and "Hasn't answered for Nov 19", for reminders.

### After testing (built)

- **Self check-in**: units show with the person's roles ("Pack 662 · Cubmaster"), earlier claims carry forward as "waiting to be added to your record", and someone already checked in sees "You're representing Pack 662 tonight" with **Looks right** or **Change my units**. A unit claimed by someone who matched a contact counts at once; the review only asks whether to add it to their record ("Add to record" or "Not with this unit", which also takes it off the count). A new person's units count once they're approved.
- **Roles next to names**: every list of people (review, RSVPs, attendees, door check-in search, who's in it, the merge picker, pasted-list matches) shows their roles, from `lib/contacts/roles.ts`, so people are easy to tell apart.
- **Roundtables**: the Attendance tool is now Roundtables, first on the home page, then Announcements, Contacts, Units, Council report, and Users.
- **Searchable dropdowns** (`components/ui/combobox.tsx`): long lists can be typed into and, for filters, several picked at once (a contact matches any choice in a filter; filters combine). Used for the contacts filters (program, unit, position, group, status), unit and position on a contact, the unit on the check-in page, and the announcement To list, which can combine lists ("All Cub Scout Volunteers + All Scouts BSA Volunteers", keyed `packs,troops`, one email per person).
- **Built-in lists explained**: the Groups page lists each built-in list with what it means and how many people are in it, and the same definitions show in the dropdowns.
- **Place and join link remembered**: a new meeting starts with the last ones used, earlier ones are offered as you type, and an empty field offers "Use …" with the last one.
- **Announcements**: "For meeting" sets the subject ("Roundtable: Monday, Nov 9 at 6:30 pm") and preview line from the meeting; hybrid meetings read "at St. Mark's Hall, and online for anyone who can't make it in person".
- **Unit Key 3 and program lists**: "Unit leaders" is now **Unit Key 3**: the unit leader (Cubmaster, Scoutmaster, Skipper, Crew, Post, or Club Advisor), the Committee Chair, and the unit rep, who is either the Chartered Organization Rep or a Council Unit Representative (`KEY3_POSITIONS` in `lib/contacts/positions.ts`; also used for outreach on the council report). The program lists are All Cub Scout Volunteers, All Scouts BSA Volunteers, All Venturing Volunteers, All Sea Scouts Volunteers, and All Exploring Volunteers (posts and clubs). The built-in lists stay fixed; AJ decided they don't need editing in the app.
- **Same toolbar on every list page** (`components/list-toolbar.tsx`): Roundtables, Contacts, Groups, Units, and Users share one row above the list. Search sits first, then a short summary ("3 held, 1 upcoming, 0 cancelled", "19 count toward coverage, 1 not on the unit list"), then the Add button and a ⋮ menu for import, export, and options. More filters go on a second row (the year, unit type, the contacts filters, and "Only units not on the unit list" as a checkbox). Add opens its form inline under the toolbar, with Save and Cancel; nothing adds on a separate page anymore (`/contacts/new` now opens the form on Contacts). On Groups, your own groups come first with the same row, then the built-in lists. Copy options open in a panel under the Copy button, so nothing on the row moves. Contacts and Groups are tabs at the top of both pages.

### After the first real roundtable (built)

- **Matched people represent their record units, always.** The check-in page used to show each unit as a ticked box, and a tap to "confirm" unticked it, so people checked in with no unit. Now it lists their units with "Not with this unit anymore" and "Representing another unit?", and that's all: every unit on their record counts unless they say they've left it (which goes to an editor and stays remembered until resolved). Someone checked in at the door first gets the same. Migration 0013 gave earlier self check-ins their record units back, except units the person said they'd left.
- **One rule for every check-in.** However someone was checked in (by a volunteer, on their phone, from a pasted list or an old sheet), the check-in keeps the units it counts (`lib/attendance/check-in-units.ts`): the unit named on it, or every unit on their record. A unit added to someone later, by hand, by approving their claim, or from a roster import, counts for their check-ins this scouting year only; earlier years stay as they were, since people move between units. A check-in an editor narrowed to one unit stays narrowed. Migration 0014 kept exactly what older check-ins counted.
- **"Came on Nov 9" lists for recaps.** The announcement To list offers everyone checked in at the last two roundtables (keyed `came:<meeting id>`, any way they checked in), and the "Recap after roundtable" template picks the latest one when To is empty. They combine with other lists like any audience.

### 6D. Reminders (built)

AJ's choices: a reminder a week before and the day of, at 9 am Eastern, and nothing sends unless the exact message was approved. Built with a daily Vercel cron (free plan: once a day per job, any time in the hour), run at 13:00 and 14:00 UTC with a 9 am local gate so it holds across daylight time; `app/api/cron/reminders` checks `CRON_SECRET`. `reminder` table (migration 0012): one per meeting per kind, its day follows the meeting's date, editing an approved reminder makes it a draft again, it sends as its approver (who must still be an admin) so replies go to them, and it's claimed before sending so it never goes twice. Defaults: the week-before goes to Unit Key 3 with the meeting filled in; the day-of goes to "Said yes" with the check-in and join buttons. Both are editable before approval. The job also clears rate-limit counters older than a day. A week-before approved after its day goes at the next 9 am run while the meeting is still two or more days away; closer than that it won't send (the day-of covers it), and the meeting page and editor say which before you approve. Any reminder that hasn't gone has a **Send now** button, on the meeting page and in the editor, from its day until the meeting's start time (admins, and only when its audience has someone in it), whether it's a draft, approved, or didn't send: sending it is the approval. It confirms who it reaches, sends right away as the admin who clicks so replies go to them, and is claimed first so a double click or the 9 am run can't send it twice. That covers missing the 9 am run by a few seconds. Saving a change to an approved reminder opens a prompt to approve it again, or to send it now once the 9 am run has passed, since one admin both edits and approves. No automatic retries, by AJ's choice.

**Resend segments:** Resend's plan caps how many segments exist (3 on the free plan). Each send now puts its audience in a fresh segment and first deletes this app's own segments (names starting "Roundtable Tools: ") older than 15 minutes, by which time their broadcast has gone. Contacts and unsubscribes are kept; only the grouping goes.


- First verify two things: how often cron can run on this Vercel plan, and whether Resend broadcasts can be scheduled ahead. Then pick: a daily Vercel cron (protected by `CRON_SECRET`) that sends what's due, which picks up whoever is in the group on the day, or Resend's scheduling for anything that must go at a set hour, where the group is fixed when it's scheduled.
- Scheduled announcements: `announcement.scheduled_for` and a `scheduled` status, written ahead with the same editor and the "For meeting" fill, listed with a cancel button, and audited.
- Defaults to confirm with AJ before building: a week before to unit leaders, and the day before to "Said yes" with the join link.

### Defaults chosen so the build can start (AJ can change any)

1. A meeting with no start time keeps self check-in closed.
2. A claimed unit asks for an optional role; the default is "Unit volunteer (self-reported)".
3. The join link appears only after a match or an RSVP.
4. Reminders wait for AJ's answer on timing and audiences (6D).

## Contact upkeep

### Compare a list (built)

For a list someone sends with names, emails, and phones but no units (the district commissioner's spreadsheet, a training roster). `/contacts/compare`, editors, from the Contacts ⋮ menu.

- The .xlsx, CSV, or pasted cells are read in the browser and matched there (`lib/contacts/compare.ts`, pure and tested); nothing is uploaded or stored. It finds the header row and the First Name, Last Name (or one Name), Suffix, Email, and Phone columns, and ignores the rest.
- A match is the same email or phone (either contact email, any phone format) together with the name, or the name alone when only one contact fits, with nicknames and small typos. A shared family email or phone with a different name, or two contacts with one name, waits for a person to pick, using the same review as an old sheet.
- Then: download the results (Excel, with who each person matched and why) or the ones not in contacts (CSV); add the missing people as adults with no unit yet (`lib/contacts/list-compare.ts`); and optionally put everyone on the list in a new group. A taken group name stops before anyone is added.

### Data checks (next, admins)

A page that lists what needs fixing, each with a link to fix it, worked out fresh on every visit and kept inside the app:

- **Contacts:** adults with no unit or position (like hand-added people and anyone added from a compared list), no email, likely duplicates (same last name and the same first name or nickname, or the same email with the same name), people from self check-in still waiting for review, and hand-added people never seen in a roster import.
- **Units:** missing part of their Key 3 (no unit leader, committee chair, or unit rep in contacts), not on the council's unit list, and on the list but with nobody in contacts.

## Demo and screenshots

- `scripts/demo/data.mjs` generates a made-up district, the same every run: 18 units (plus one new on the unit list and one with no members), about 100 adults with positions, youth rows the import skips, last year's sign-in sheet with nicknames, a first name alone, a last initial, and a typo, and a Zoom report with a renamed attendee and a device.
- `npm run demo:screenshots` wipes a local demo database (`DEMO_DATABASE_URL`, refused unless it's localhost), builds and starts the app, then uses it like a person with Playwright: imports the roster, loads the unit list and the sheet, pastes the Zoom report, checks people in on a phone, and saves `docs/screenshots/*.png` for the README.
- A public live demo is a later option. It would need its own Vercel project and database, a sign-in that skips email, and a nightly reset, so it waits until someone outside the district asks for it.

## Open questions

1. Reply-to address for announcements (Phase 5).
2. Scouting year start month (a setting; defaults to September).

## Later ideas

- Contact change history: who changed what, with old and new values, shown on the contact page. Today `audit_log` records who, when, and which fields, but not the values.

- Roundtable planning: topics, speakers, agenda archive.
- Commissioner follow-up notes per unit.
- Short feedback survey after each roundtable.
