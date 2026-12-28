# CLAUDE.md — Alignment Key website (www.alignmentkey.com)

Instructions for AI coding assistants (Claude Code and similar) working in this repository.
Most requests here come from non-technical site owners asking for **content updates**:
adding/editing coach profiles and adding/editing certification cohorts. Keep those changes
small, safe and predictable.

## How the site works

- Plain static HTML/CSS/JS. **No build step, no framework, no package.json.** Do not add one.
- Hosted on **Render** as a static site, behind Cloudflare. Anything merged into `main`
  is deployed to the live site automatically. Treat `main` as production.
- Every file in this repo is publicly downloadable from the live domain. **Never commit
  secrets, API keys, passwords, private notes or personal data that isn't meant to be public.**
- Lead forms and the cookie-consent log post to a separate backend
  (`https://alignment-key-backend.onrender.com`, repo `alignment-PK/alignment-key-backend`).
  Do not change those URLs or form field names unless explicitly asked.

## Other site changes

**Sweep** changes (menus, adding pages, buttons, footer, figures like "41+ coaches" that repeat across
pages) follow `docs/SITE-CHANGES.md`. Read it before any change outside the two data files below.

## Golden rules

1. **Content changes only touch data files, images and the sitemap** (see below). Do not edit
   page layouts, CSS, navigation, tracking scripts (Google Tag Manager / GA) or the cookie
   banner unless the user explicitly asks for a design or code change.
2. **Never push directly to `main`.** Work on a branch and open a pull request with a short,
   plain-language summary of what changed, so the owner can review before it goes live.
3. Keep the existing formatting, field order and style of the data files. Make the smallest
   change that does the job.
4. If information is missing (photo, bio, booking link, dates, price…), **ask** rather than invent
   it. Never make up credentials, certifications, client names or accreditation claims.
5. After editing a data file, check it still parses (see "Validate before opening a PR").

---

## Task A — Coach profiles

**Data file:** `coaches-data.js` → `window.COACHES = [ ... ]` (one object per coach)
**Photos:** `coaches-img/`
**Pages that use it:** `find-a-coach.html` (directory + filters) and `coach.html?id=<id>` (profile page).
The filter options on Find a Coach are generated automatically from the data — no HTML edits needed.

### Fields (keep this order; every coach has every field)

| Field | Type | Notes |
|---|---|---|
| `id` | string | Unique, lowercase, `firstname-lastname`, ASCII only (e.g. `ozlen-coksezen`). Used in the URL. Never change an existing id — it breaks links. |
| `booking` | string | Coach's own booking link, or `""` (falls back to the contact form). |
| `name` | string | Full name with correct accents (e.g. `Özlen Çoksezen`). |
| `photo` | string | `coaches-img/<firstname>.jpg` |
| `title` | string | Short headline, e.g. `ICF PCC & PathKEY Certified Coach`. |
| `country` | string | Reuse existing spellings, e.g. `Türkiye`, `United Kingdom`, `Serbia`. |
| `city` | string | Or `""`. |
| `status` | string | One of `"strategic"` (Strategic Partner), `"affiliate"` (Affiliate Partner), `"practitioner"` (Certified Practitioner). |
| `trainer` | string | e.g. `"PathKEY Trainer"` if applicable, else `""`. |
| `purpose` | array | Any of `"one-to-one"`, `"workshop"`, `"business-development"`. |
| `workMode` | array | Any of `"Online"`, `"In Person"`. |
| `languages` | array | e.g. `["Turkish", "English"]`. |
| `clients` | array | Prefer existing values (list below). |
| `expertise` | array | Prefer existing values (list below). |
| `industries` | array | Prefer existing values (list below). |
| `bio` | string | 2–4 sentences, third person, plain text. |
| `education` | array | Short strings. |
| `certifications` | array | e.g. `["ICF PCC", "PathKEY Certified Coach"]`. Only what the coach actually holds. |
| `experience` | array | Short strings. |
| `linkedin` | string | Full URL or `""`. |
| `website` | string | Full URL or `""`. |

**Reuse existing tag values** so filters stay clean (new values create new filter options):

- clients: Executives & Senior Leaders · Managers & Emerging Leaders · Professionals · Early-Career Professionals · Professionals in Career Transition · Entrepreneurs · Teams · Organizations · Students & Youth
- expertise: Executive Coaching · Leadership Development · Career Coaching & Guidance · Career Transition & Outplacement · Reskilling & Career Navigation · Team Coaching & Development · Talent Development · Organizational Development · Strategy & Transformation · Entrepreneurship · Sales Coaching · Student & Youth Coaching
- industries: Technology · Financial Services · Healthcare & Pharmaceuticals · Professional Services & Consulting · Education · Manufacturing & Industrial · Consumer & Retail · Construction · Energy & Utilities · Media & Communications · Public Sector · Nonprofit / NGO · Entrepreneurship / Startups

### Adding a coach — checklist

1. Add the photo to `coaches-img/`: square **800×800 px JPG**, face centred, ideally under ~200 KB.
   File name = lowercase first name (add surname if the name is already taken). If the user
   provides a larger/non-square image, resize/crop it to 800×800.
2. Add a new object to `window.COACHES` in `coaches-data.js`, following the field table above
   (copy an existing entry as a template). Place it at the end of the list unless told otherwise —
   list order is display order.
3. Add the profile URL to `sitemap.xml`, next to the other coach entries:
   `<url><loc>https://www.alignmentkey.com/coach.html?id=<id></loc>...</url>` (copy the format of
   an existing coach entry exactly).
4. Bump the cache-busting version (see below) for `coaches-data.js`.

### Editing / removing a coach

- Edit: change only the requested fields of that coach's object.
- Remove: delete the coach's object, its line in `sitemap.xml`, and its photo (only if no other
  coach uses it). Then bump the cache version.

---

## Task B — Certification cohorts (Upcoming Certifications)

**Data file:** `certifications-data.js` → `window.AK_CERTIFICATIONS = [ ... ]` (valid JSON-style objects, double quotes)
**Rendered by:** `assets/cohort-card.js` on `upcoming-certifications.html`, `coaches.html`,
`partner-network.html`, `coaching-new-placement.html`, `platform-how-it-works.html`, and the
promo card/bar `assets/ak-cohort-promo.js`.
There is also a password-protected visual editor, `admin-certifications.html`, which produces a
downloadable `certifications-data.js` — editing the file directly is equivalent.

### Fields

| Field | Notes |
|---|---|
| `id` | Unique, e.g. `l1-en-2027-03` (level-language-year-month). |
| `level` | `"1"` or `"2"` (string). |
| `language` | e.g. `"English"`, `"German"`, `"Serbian"`. |
| `featured` | `true` highlights the card; normally `false`. |
| `title` | e.g. `"PathKEY Level 1 Certification"`. |
| `outcome` | e.g. `"→ PathKEY Certified Coach · ICF Accredited – 16 CCE"`. |
| `description` | 1–2 sentences. |
| `status.label` / `status.tone` | tone is one of `"open"` (green), `"few"` (orange), `"soon"` (grey). Typical labels: `Enrollment Open`, `Few Places Left`, `Coming Soon`. (`"wait"` exists in the admin editor but currently has no styling — avoid it, or add a `.status.wait` style in `assets/cohort-card.css` if asked.) |
| `trainer` | `{ name, role, initials, photo, profileUrl }` — `photo` may be `""` (initials are shown). |
| `meta` | Ordered list of `{ "k": label, "v": value }` rows: Language, Starts, Schedule, Duration, Format, Cohort Size, Trainer, Accreditation / Prerequisite / Outcome… |
| `price` | `{ "value": "€950", "note": "+ VAT" }` |
| `primaryCta` | `{ "label", "url", "style"? }` — `style: "out"` = outlined button; omit for gold. Stripe payment links go here; **only use a Stripe URL the user provides.** |
| `secondaryCta` | `{ "label", "url" }` |
| `smallprint` | e.g. refund deadline text. |
| `icfBadge` | `true` to show the ICF badge. |

**Date format:** `07 Dec 2026` (two-digit day, short English month). When a start date changes,
also check the refund deadline in `smallprint` and the `Starts` row in `meta`.

### Checklist

1. Edit/add/remove the cohort object(s) in `certifications-data.js`. Keep cohorts in chronological
   order. Remove cohorts whose start date has passed only when the user asks.
2. Update the "Son guncelleme" (last updated) date in the file header comment.
3. Bump the cache-busting version for `certifications-data.js` in **all** pages that load it.

---

## Cache-busting versions (important)

Pages load data files with a version query string, e.g.
`<script src="certifications-data.js?v=20261124c"></script>`. Browsers and Cloudflare cache these
files, so **after changing a data file, update its `?v=` value in every HTML file that references
it**, otherwise visitors may keep seeing old content.

- Format: `YYYYMMDD` + a letter (`a`, `b`, `c`…), e.g. `?v=20270115a`. Use today's date.
- Find all references with: `grep -rn "certifications-data.js?v=" *.html` (or `coaches-data.js?v=`).
  - `coaches-data.js` → `coach.html`, `find-a-coach.html`
  - `certifications-data.js` → `upcoming-certifications.html`, `coaches.html`, `partner-network.html`,
    `coaching-new-placement.html`, `platform-how-it-works.html`, `admin-certifications.html`
- All references to the same file should carry the same version.

## Validate before opening a PR

Run this to make sure both data files still load (requires Node.js):

```bash
node -e 'global.window={};require("./coaches-data.js");require("./certifications-data.js");
const ids=window.COACHES.map(c=>c.id);if(new Set(ids).size!==ids.length)throw "duplicate coach id";
const fs=require("fs");window.COACHES.forEach(c=>{if(!fs.existsSync(c.photo))throw "missing photo: "+c.photo});
console.log("OK:",window.COACHES.length,"coaches,",window.AK_CERTIFICATIONS.length,"cohorts")'
```

If Node isn't available, carefully re-read the edited section for missing commas, brackets or quotes.

## Pull request description

Write it for a non-technical reader: what changed on the site, which pages are affected, and
anything they should double-check (e.g. "Please confirm the Stripe link and the refund date").
