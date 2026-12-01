# Website

Static site (plain HTML/CSS/JS, no build step), hosted on **Cloudflare Pages** at https://jmsbclubs.pages.dev, deployed automatically from the repo root of GitHub `main` (decided Nov 18, 2026; GitHub Pages is not used). Every branch and PR also gets its own preview at `https://<branch-name-with-dashes>.jmsbclubs.pages.dev`.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page: header, Events view, Clubs view, one-club view |
| `assets/style.css` | All styling. Colors and fonts are CSS variables at the top |
| `assets/app.js` | Loads the data and renders everything |
| `clubs.json` | Club list (shared with the updater) |
| `events.json` | Events, written by `updater/run.py` |
| `sample-events.json` | Fake events for design and demos |
| `assets/data/teams.json` | Club exec teams (names + roles), written by `updater/run.py` |
| `assets/data/recruitment-timelines.json` | Usual recruitment timing per club, researched by hand (Nov 18, 2026) |
| `assets/data/recruitment.json` | Recruitment posts with real dates, written by `updater/run.py` (optional; not created until the first recruitment post) |

## Pages

The site is one page; the URL hash picks the view.

| URL | Shows |
|---|---|
| `#home` (default) | Landing page. Hero: full-width JMSB building photo (`assets/img/jmsb-building.jpg`) with dark overlay, headline, "Find Your Club" (→ `#clubs`) and "See Calendar" (→ `#events/month`) buttons, and a white bar with a looping club logo carousel. Below: next 3 upcoming events |
| `#events` | Upcoming events. List (grouped by day) or Month grid. Search box + club filter. "Show past events" toggle. Events with no date go under "Date to be announced" until 21 days after their newest post |
| `#events/month` | Events, opened on the month grid |
| `#clubs` | Grid of all clubs with their number of upcoming events |
| `#club/<ig_handle>` | One club: name, Instagram link, profile text (hidden until written), its upcoming events |

| `#join` | **Turned off (Nov 25, 2026, Louis).** `JOIN_PAGE_ENABLED = false` at the top of `assets/app.js` hides the "Join a Club" nav link and redirects `#join` to home. The page code is kept; set the flag to `true` to bring it back. Content when on: joining a club: general recruitment calendar, "When each club recruits" table (the 21 clubs researched Nov 18, 2026; QUARCC not yet; from `assets/data/recruitment-timelines.json`), and steps (text still placeholder) |
| `#feedback` | Custom feedback form for reporting incorrect or missing information, proposing changes and reporting technical problems. It submits to Google Forms in a hidden frame and stores responses in the linked Google Sheet. |

Club page sections, in order: identity card + About; **Members & roles** (from `assets/data/teams.json`, shown only when the club has a roster; kicker shows the school year); **When <club> recruits** (scraped `assets/data/recruitment.json` tracks first, then the usual timing from `assets/data/recruitment-timelines.json`, "Estimated" badge when not confirmed by a club source; hidden if the club has neither); Upcoming events.

**Sample events (decided by Louis, Nov 18, 2026): they stay for now but must be removed before launch (Nov 25).** When `events.json` is empty, the site automatically loads `sample-events.json`. Add `?sample=1` to force sample data even after real events are available. Example: `index.html?sample=1#events`.

## Data it reads

`events.json` (format set by `updater/run.py`, fields from `db/schema.sql`):

```json
{
  "updated_at": "2026-11-17T14:27:56Z",
  "events": [
    {
      "event_name": "...",
      "date_time": "2026-11-20T18:00",   // or "2026-11-20" (no time) or "not shown"
      "location": "...",
      "description": "...",
      "firms": "A, B, C",                 // comma-separated
      "guest_speakers": "Name (Title, Firm), Name 2",
      "post_url": "https://www.instagram.com/p/...",
      "club": "FISA",
      "ig_handle": "fisajmsb",
      "image_url": "assets/events/DfhyzVEIstb.jpg",  // flyer copy, or null
      "milestones": [                     // [] (or missing) = single-date event
        {"date_time": "2026-12-10", "label": "Applications open", "kind": "open"},
        {"date_time": "2027-01-17T23:59", "label": "Submission deadline", "kind": "deadline"},
        {"date_time": "2027-02-06", "label": "Final round", "kind": "attend"}
      ]
    }
  ]
}
```

- Any field equal to `not shown` is hidden.
- Past events are kept for 4 months (Louis, 2026-11-17). The updater drops older ones from `events.json`; the site also hides anything older than 4 months as a safety net (`PAST_MONTHS` in `assets/app.js`). They show on the month calendar and with "Show past events".
- **Undated events expire** (Louis, 2026-12-01): an event with no date (`date_time` = `not shown`) stops showing everywhere (club pages, Events list, calendar, home) 21 days after its newest post (latest `sources[].posted_at`; a re-post resets the clock). Reason: CREC "From Site to Skyline" (posted Oct 20, no date anywhere in the post) was still listed as upcoming 6 weeks later. Change the window with `UNDATED_DAYS` in `assets/app.js`.
- `image_url` is shown on the event card; `null` shows the "Event image" placeholder. Only `https://` links or `assets/events/<code>.jpg` are accepted.
- Firms and speakers are split on commas that are not inside parentheses and shown as chips.
- Dates are shown in the visitor's local time zone, as written (no time zone conversion).
- **Multi-date events** (Louis, 2026-11-30): an event with `milestones` shows as **one card per milestone** on the calendar, the list, the home page and club pages (`expandMilestones()` in `assets/app.js`). Every card has the same title, flyer and Instagram link, with the milestone label as a gold subtitle under the title ("Applications open", "Submission deadline", "Final round") and a "Timeline" line listing every step (the card's own step in bold). On the calendar the label starts the grey line under the title. The location shows only on `attend` steps. The home page "Coming up" and the club cards' "N upcoming events" count the event once, not once per milestone. Search also matches the milestone label.

`clubs.json`: `name`, `short_name`, `ig_handle`, optional `full_name`, `quiz_tags`, `description` (club profile text). 22 clubs: the 19 official JMSB/CASA accounts plus JMIS and JMTL, which are independent clubs (Louis, Nov 18, 2026; not FISA subsidiaries), and QUARCC (Quantitative Research & Competitions Club, @quarcc.mtl), a Concordia-wide quant club added Nov 25, 2026. QUARCC is not a rename of JMTL: JMTL named a 2026-27 team in April 2026, so both stay (Louis, Nov 25, 2026). Graduate clubs (JMGSA, MBA Society, etc.) are excluded on purpose. All 22 clubs have a `description` (Nov 25, 2026; sources in `docs/club-descriptions.md`). When it's missing, the club page shows a "Club information is coming soon" line with the Instagram handle. Adding `description` doesn't affect the updater (it only reads `name` and `ig_handle`).

`assets/data/teams.json` (from the updater, one entry per club with a roster; matched to clubs by `ig_handle`):

```json
{"updated_at": "...", "teams": [{"club": "FISA", "ig_handle": "fisajmsb", "school_year": "2026-2027",
  "members": [{"name": "...", "role": "Co-President"}], "sources": ["https://www.instagram.com/p/..."]}]}
```

`assets/data/recruitment-timelines.json` (hand-made, from project file `clubs/recruitment-timelines.md`): `general` text plus `clubs[]` with `ig_handle`, optional `apply_url`, and `tracks[]` = `{track: "executive" | "participant", track_name, timing, confirmed}`.

`assets/data/recruitment.json` (from the updater, see `docs/recruitment.md`): `recruitments[]` with `ig_handle`, `track`, `track_name`, `school_year`, `opens_at`, `closes_at`, `how_to_apply`, `eligibility`, `details`, `sources[]`. The club page shows the latest school year's tracks with their dates and the source post.

## Style

Colors sampled from the JMSB logo Louis sent (2026-11-17): red `#92182f`, gold `#b18a63`. Layout ideas from casajmsb.ca: text `#333`, light gray `#eee`, square corners, bold uppercase headings. The site uses Barlow (headings) and Lato (body) from Google Fonts; CASA's own fonts are paid. No CASA logo is used. Follows `docs/design-guidelines.md` (PR #1): no emoji icons, no italic accent words, tabular numbers for dates, visible focus, reduced motion respected.

## Club logos

The home page hero has a tall red bar of all 22 clubs that scrolls slowly right to left in a loop (one full loop takes 2 minutes); the photo continues below the bar and fades to white. It keeps moving on hover; it pauses only while a keyboard user tabs through it, and stops for visitors who turn on reduced motion. Each club shows its logo from `assets/clubs/<ig_handle>.jpg` (then `.png`, `.svg` are tried). All 22 logos are in place (collected in PR #3; JMIS and JMTL added Nov 18, 2026; QUARCC Nov 25, 2026, from quarcc.com/quarcc-logo-512.png). The same logos are used on the club cards and club pages. Until a file exists, a red square with the club's initials is shown. A `logo` field in `clubs.json` overrides the path.

## Adding a new club

Everything on the site is built from `clubs.json`, so a new club needs no code change. Steps:

1. **`clubs.json`**: add one line with `name`, `short_name`, `ig_handle` (Instagram handle, no `@`). Add `full_name` and `quiz_tags` (used by the "Find your fit" quiz) if known; optional `description`. Clubs are sorted A to Z automatically.
2. **Logo**: save it as `assets/clubs/<ig_handle>.jpg` (or `.png` / `.svg`), square, on a white or solid background. Until then the club shows a red square with its initials.
3. **Club count text**: update the number in `index.html` (hero lead "from all N JMSB clubs"), `README.md` and `docs/updater.md`, and the count in "Club logos" above.
4. **Official list**: update `/mnt/project-files/clubs/official-club-list.md` (project files) so it stays in sync.
5. **Check** (`py -m http.server 8000`): carousel on home, card on Clubs, page at `#club/<ig_handle>`, club filter pills on Events.

What updates by itself from `clubs.json`: carousel, clubs grid (with event counts), club page (route, Instagram link, About, members), Events club filters, quiz matching, event card club names, and the updater's scrape list.

## Test locally

From the repo folder: `py -m http.server 8000`, then open http://localhost:8000/?sample=1. Opening `index.html` directly (file://) won't work because the browser blocks loading the JSON files.

## Publish (Cloudflare Pages)

The repo is connected to the Cloudflare Pages project `jmsbclubs`. Every push to `main` deploys https://jmsbclubs.pages.dev within a minute or two (including the updater's pushes of `events.json` and `assets/data/teams.json`). Pull requests get a preview link posted on the PR by the Cloudflare bot.

**Only `index.html`, `assets/`, `clubs.json`, `events.json` and `sample-events.json` are published** (Cloudflare build setting, not in the repo). Any other data file the site reads must go in `assets/data/` (decided by Louis, Nov 18, 2026), otherwise it is not online.

Note: for a file that doesn't exist, Cloudflare answers with the home page and HTTP 200, so optional data files (`assets/data/teams.json`, `recruitment*.json`) are loaded with `getOptionalJson()`, which treats anything that isn't valid JSON as missing.

## Changelog
- 2026-11-30: Multi-date events: one card per milestone with a subtitle and a timeline line (see "Data it reads").
- 2026-11-25: Join page turned off (not deleted) with the `JOIN_PAGE_ENABLED` flag in `assets/app.js`. Recruitment cards on club pages stay.
- 2026-11-25: QUARCC (@quarcc.mtl) added as the 22nd club; JMTL kept.
- 2026-11-25: All 22 clubs got a 2-3 sentence `description` in `clubs.json` (About card on club pages); sources in `docs/club-descriptions.md`.
- 2026-11-23: Added the responsive Feedback page and connected its custom interface to Google Forms through a hidden submission frame.
- 2026-11-18: Event cards show the flyer from `image_url` (files in `assets/events/`, saved by the updater).
- 2026-11-18: `teams.json`, `recruitment.json` and `recruitment-timelines.json` moved to `assets/data/` because Cloudflare only publishes a fixed list of root files. The updater writes there too.
- 2026-11-18: Real data on the site: FISA's scraped events, `assets/data/teams.json` rosters (20 of 21 clubs, 369 people; CASA X has none, so its Members section is hidden; the 10 "Member name" placeholders are gone), recruitment timing on club pages and a "When each club recruits" table on the Join page. Hosting documented as Cloudflare Pages.
- 2026-11-18: JMIS and JMTL added (21 clubs, logos from PR #3); "Adding a new club" checklist added.
- 2026-11-17: Logo bar is red with white club names; logos have no border or shadow.
- 2026-11-17: Logo bar back to white, no shadow on the bar or logos; logos about 25% bigger.
- 2026-11-17: Club page: logo, name, Instagram link (icon + @handle) and description sit in one white card.
- 2026-11-17: Logos: border replaced by a soft bottom shadow.
- 2026-11-17: Real club logos (from PR #3) in the carousel, club cards and club pages.
- 2026-11-17: Header and hero hug the left edge with a fluid gutter on big screens (no centered column); text views capped at 1400px.
- 2026-11-17: Layout scales with screen size (container up to 1320px, fluid hero type, events in 3 columns on wide screens); sharper 2400px hero photo with a 1100px version for phones; smoother fade under the logo bar.
- 2026-11-17: Hero copy changed, top line removed; "Find Your Club" is gold with white text, white with red text on hover.
- 2026-11-17: Logo bar taller and slower; photo continues under it and fades to white; home page background white.
- 2026-11-17: Past events older than 4 months are hidden.
- 2026-12-01: Undated events hidden 21 days after their newest post.
- 2026-11-17: Hero: "This week" cards replaced by a looping club logo carousel; "Coming up" events back below the hero. Colors changed to the JMSB logo red and gold.
- 2026-11-17: Hero redone (option A from the design canvas): full-width photo, "This week" cards in the hero, club grid below.
- 2026-11-17: Removed the yellow "sample data" banner.
- 2026-11-17: Added JMSB building photo (from Louis) to the landing hero.
- 2026-11-17: Added landing page (hero + two buttons + next 3 events), now the default view.
- 2026-11-17: First version: events list + month grid, search, club filter, past toggle, clubs grid, club pages with profile placeholders, sample data. Styled after casajmsb.ca.
