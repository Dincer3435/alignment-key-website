# Site changes: menus, pages, buttons and site-wide facts

Directions for changes beyond coach and cohort data: updating a figure that appears on several
pages, adding a page to a menu category, renaming or relinking buttons, and editing the footer.
Read `CLAUDE.md` first; its rules (branch + pull request, no build step, everything is public)
apply here too.

## The one thing to know: every page is self-contained

There are no shared templates or includes. Each `.html` page carries its **own copy** of the
header menu, footer, CSS (in a `<style>` block in `<head>`), cookie banner and tracking snippets.
So a change to anything that appears on more than one page is a **sweep**: find every copy,
change each one identically, and confirm none were missed. A sweep is finished only when a
search for the old text returns zero results (apart from intentional exceptions you list in the PR).

```bash
grep -rn --include='*.html' --include='*.js' "old text" .        # find every copy
grep -rn --include='*.html' --include='*.js' "old text" . | wc -l  # must be 0 after the sweep
```

Pages without the standard header/footer (leave these out of menu and footer sweeps):
`admin-certifications.html`, `team.html` (redirects to `story-vision.html#founders`),
`quiz-submitted.html`, `sample-report-download.html`, and `case-studies/pathkey-partner.html`
(lives in a subfolder with its own simplified header bar).

---

## 1. Site-wide facts and figures (e.g. "41+ coaches", "16 countries")

These numbers are typed directly into the page HTML. They are **business figures supplied by the
owner**: "41+ certified coaches" counts the whole certified ecosystem, which is larger than the
number of profiles listed in `coaches-data.js`. Use the exact number the user gives; ask if unsure.

Known locations (verify with the sweep search; wording varies, e.g. "coaches", "practitioners",
"professionals"):

| Figure | Where it appears |
|---|---|
| Coach count `41+` | `index.html` (stat band "certified coaches"), `coaches.html` (hero strip "41+ certified coaches worldwide", "41+ certified professionals in 16 countries", big stat `41+`), `partner-network.html` ("41+ Certified Practitioners" proof strip + stat band), `case-studies.html` (stat card "certified coaches in the ecosystem"), `assets/ak-cohort-promo.js` (pop-up: "Join 41+ certified coaches in 16 countries") |
| Country count `16` | `coaches.html` ("…in 16 countries"), `partner-network.html` ("16 Countries" proof strip + stat band), `assets/ak-cohort-promo.js` (same pop-up line) |
| `16` ICF CCE credits | `coaches.html`, `faq.html`, `accreditation-science.html` (including its meta description), `case-studies.html`, `index.html` hero strip, `certifications-data.js` (written "16 CCE"), `assets/ak-cohort-promo.js` (pop-up) |
| `40+` pages (report length) | `academic-institutions.html`, `faq.html`, `platform-pathkey-career.html` |

Search with several patterns, because the number may sit inside a tag by itself:

```bash
grep -rn --include='*.html' --include='*.js' -E "41\+|16 [Cc]ountries|>16<" .
```

The search includes `.js` files because the cohort pop-up text lives in `assets/ak-cohort-promo.js`. After
editing that file, bump its `?v=` value in every page that loads it.

Careful: `16` also means "16 ICF CCE credits". Change only the occurrences that mean the figure the
user asked about, and list every changed file and line in the PR.

The homepage animated counters (`index.html`, `data-count="…"` with `data-prefix`/`data-suffix`)
are market statistics, separate from the coach figures. The visible text inside them (e.g. `0%`)
is a placeholder the animation replaces; edit `data-count` to change the number.

---

## 2. Header menu (top navigation and mobile menu)

The desktop menu and the mobile (hamburger) menu are the **same markup**: `<nav class="nav-links">`
inside `<header class="nav" id="nav">`. Updating it once per page updates both views.

Structure: five categories, each a `div.has-drop` whose first `<a>` is the category link and
whose `div.drop` holds the dropdown items:

| Category (top link) | Dropdown items, in order |
|---|---|
| The Platform → `platform-how-it-works.html` | PathKEY Career, PathKEY AI, Future of Work Mapping, PathKEY Talent, PathKEY Team, How It Works, Sample Report, Why PathKEY |
| Solutions → `coaching-new-placement.html` | Coaching & Outplacement, Career Navigation & Reskilling, Talent & Role Alignment, Team & Leadership Development |
| Coaches & Partners → `coaches.html` | Become a Certified Coach, Upcoming Certifications, Find a Coach / Partner, Partner Network / Affiliate |
| About → `story-vision.html` | Story & Vision, Founders (`story-vision.html#founders`), Methodology & Accreditation |
| Resources → `blog-insights.html` | Blog / Insights, Case Studies, Ebooks, FAQ, Future Skill Signals |

Menu sweep rules:

- Apply the change to the header of **every page that has one** (36 pages). Use the same text,
  link and position everywhere. Write `&` as `&amp;`.
- Page-specific variations to preserve exactly as they are:
  - `coaches.html` marks its category link `class="active"`.
  - The outlined header button (`nav-cta .btn-out`) differs per page: default
    "See a Sample Report" → `platform-sample-report.html`; `coaches.html` "Upcoming Certifications »";
    `find-a-coach.html` "Become a Coach"; `coach.html` "All Coaches".
  - `book-a-call.html` points its "Book a Call" button at `#book`.
- Mobile dropdowns open to a fixed `max-height:420px` (CSS rule `#nav.nav-open .has-drop.open .drop`
  in each page). "The Platform" already has 8 items; if a dropdown grows past ~10 items, raise
  that value in every page's CSS and check the mobile menu shows every item.
- The footer has its own partial copy of these links; see section 5.

Check: after the sweep, every standard page's `<nav class="nav-links">` block should be
identical apart from the `active` class. This compares them:

```bash
python3 - <<'PY'
import re,glob,collections
g=collections.defaultdict(list)
for f in glob.glob('*.html'):
    m=re.search(r'<nav class="nav-links">.*?</nav>',open(f,encoding='utf-8').read(),re.S)
    if m: g[m.group(0).replace(' class="active"','')].append(f)
print(len(g),"distinct menu version(s)"); [print(len(v),sorted(v)[:5]) for v in g.values()]
PY
```

Expected output: `1 distinct menu version(s)`.

---

## 3. Adding a new page to a category

1. **Start from the closest sibling page** in the same category and copy it to the new file
   (e.g. a new Solution → copy `talent-role-alignment.html`; a new blog post → copy an existing
   `blog-*.html`; a new Platform page → copy a `platform-*.html`). This carries over the exact
   header, footer, CSS, Google Tag Manager snippet, cookie banner and consent-log script.
2. **File name:** lowercase, hyphenated, matching the category prefix where one exists
   (`platform-…`, `blog-…`). Pages live in the repo root.
3. **Replace the content**: `<title>` (format `Page Name — Alignment Key`),
   `<meta name="description">`, the hero, and the body sections. Keep the page's
   section/class structure so it inherits the existing styling. Content comes from the user; ask
   for anything missing rather than writing marketing claims yourself.
4. **Breadcrumb** (Solutions and similar pages): update the last item, e.g.
   `Home / Solutions / New Page Name`.
5. **Add it to the header menu** in the right category's `div.drop` at the position the user
   wants (default: end of the list), as a sweep across all pages (section 2).
6. **Footer**: add it to the matching footer column if the category appears there (section 5).
7. **Listing pages**: blog posts also get a card (`<a class="post reveal" href="…">`) on
   `blog-insights.html`, newest first; case studies get a card on `case-studies.html`. Copy an
   existing card's markup.
8. **Sitemap**: add a `<url>` entry to `sitemap.xml` (copy an existing entry's format; `lastmod`
   = today). Utility/thank-you pages stay out of the sitemap and get a `Disallow` line in
   `robots.txt` instead.
9. **Cross-links**: some pages link to their siblings in body text or "related" sections. Search
   for links to a sibling page (`grep -rn 'href="talent-role-alignment.html"' *.html`) and ask
   whether the new page should be added alongside it.

Removing or renaming a page: reverse each step, then search for every link to the old file name
and update it. Add a small redirect page under the old name if it may be bookmarked or indexed
(copy `team.html`, which redirects with a meta refresh plus `window.location.replace`).

---

## 4. Buttons and links

Buttons are `<a class="btn btn-…">` elements. Variants (styles defined in each page's CSS):

| Class | Look | Typical use |
|---|---|---|
| `btn-gold` | Gold, filled | Primary action: "Book a Call", "Reserve Your Place" |
| `btn-out` | Outlined | Secondary action: "See a Sample Report" |
| `btn-primary` | Teal, filled | Alternative primary action |
| `btn-light` | Light, for dark backgrounds | Final call-to-action bands |
| `btn-ghost` | Minimal | Rare |

- **Renaming one button** on one page: change only its text, keeping any trailing arrow
  (`<span class="arrow">→</span>`) or `&raquo;`.
- **Renaming a button everywhere** (e.g. "Book a Call" → "Book a Discovery Call"): sweep. The same
  label appears in the header of every page plus in heroes and final sections, so expect dozens of
  matches. Confirm with the user whether body buttons change as well as header buttons.
- **Changing where a button goes**: update the `href`; for links to external sites keep or add
  `target="_blank" rel="noopener noreferrer"`.
- Cohort-card buttons ("Reserve Your Place", "Explore Level 1 Program") come from
  `certifications-data.js` (`primaryCta` / `secondaryCta`); edit them there, as `CLAUDE.md` describes.
- Form submit buttons: edit the label only. Form actions, field names and the backend URL stay
  as they are unless the user asks for a form change.

---

## 5. Footer

Same sweep approach as the header. The footer has four parts: brand blurb + social links
(LinkedIn, Instagram), and the columns **For**, **Coaches & Partners**, **Company**, plus the
bottom bar (© year, tagline, Cookie Settings link). There are a few footer variants (homepage,
coach pages, platform pages), so search for the specific link or text you are changing rather
than replacing whole footer blocks, and keep the `ak-cookie-settings-link` element intact.

Year change: sweep `© 2026` → new year.

---

## 6. Check before opening the pull request

- [ ] Every sweep search for the old text returns zero results (or only listed exceptions).
- [ ] Menu check prints `1 distinct menu version(s)` (when the menu changed).
- [ ] New pages: title, description, breadcrumb, menu entry, footer entry (if applicable),
      listing card (blog/case study) and sitemap entry all present.
- [ ] Every new or changed internal link points to a file that exists:
      ```bash
      python3 - <<'PY'
      import re,glob,os
      bad=set()
      for f in glob.glob('*.html'):
          for h in re.findall(r'href="([^"#?:]+\.html)',open(f,encoding='utf-8').read()):
              if not os.path.exists(h): bad.add((f,h))
      print("broken links:",sorted(bad) or "none")
      PY
      ```
- [ ] The PR description lists every file touched, in plain language, and flags anything the
      owner should confirm (figures, wording, button destinations).
