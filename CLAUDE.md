# Sandra Grinschgl's website: instructions for Claude

This folder is the personal academic website of PD Dr. Sandra Grinschgl (University of Bern),
published with GitHub Pages. Sandra edits it herself with your help. She is **not a programmer**:
explain things in plain, friendly language, never ask her to type commands, and avoid technical words
(say "publish" instead of "commit/push", "page" instead of "HTML file"). Always communicate in English.

## How to work with Sandra
1. **Before starting**, update the local copy: run `git pull` quietly. If that fails, tell her in plain words.
2. **Do what she asks, and only that.** Change content, not the design. If a request would change the
   look or layout, or delete content, describe what you would do and ask her first.
3. **After a change**, tell her in one or two sentences what changed and on which page, and how to check it:
   "Open the folder, double-click `teaching.html`, it opens in your browser." Remind her to also look at it
   narrow (as on a phone) if the change affects layout.
4. **Publish only when she says so** ("publish", "put it online", "looks good"). Then:
   `git add -A`, `git commit -m "<short plain description>"`, `git push`. Tell her it will be live in
   about 1–2 minutes. If anything fails, explain simply and don't retry destructive commands.
5. Never use `git push --force`, never rewrite history, never delete the repository or branches.

## Files
| Page | File |
|---|---|
| Home | `index.html` |
| Research Areas | `human-technology-interaction.html` (Human-Computer Interaction), `digital-transformation-higher-education.html` (added 2026-12-20, shown between the other two), `self-assessment-and-improvement.html` (replaced the Cognitive Enhancement and Metacognition pages on 2026-12-20), `metascience-open-science.html` (added 2026-12-20, shown last) |
| Teaching | `teaching.html` |
| Curriculum Vitae | `cv.html` |
| Publications and Presentations | `publications.html` |
| Contact Information (incl. "Join my team") | `contact.html` |
| Design (shared by all pages) | `style.css` |
| Menu, filters, copy buttons, section index | `site.js` |
| Pictures (portrait, research illustrations, browser-tab icons) | folder `images/` |

The menu is repeated in every HTML file (laptop menu + phone menu). If a page is added, renamed or
removed, update the menu in **all** pages.

## Domain and Google (set up 2026-12-19)
- The site is live at **https://sandragrinschgl.com** (the file `CNAME` holds the domain; don't delete or
  change it). `sgrinschgl.github.io` and `www.` forward there.
- The domain is registered at **WordPress.com**, which also manages its DNS. Its DNS has four A records
  (185.199.108–111.153), a `www` CNAME to `sgrinschgl.github.io`, and a Google verification TXT record. The
  old WordPress site (sandragrinschgl.wordpress.com) is set to private. If she asks about DNS, she must make
  changes there herself; never tell her to "restore default records" there (that would switch the domain back
  to WordPress).
- Google Search Console is set up as a **Domain** property (sitemap submitted as the full URL
  `https://sandragrinschgl.com/sitemap.xml`).
- Every page has `<link rel="canonical" href="https://sandragrinschgl.com/…">` right after `<title>`
  (the home page uses `https://sandragrinschgl.com/`). `sitemap.xml` lists all pages; `robots.txt` points to it.
  **If a page is added, renamed or removed**, update its canonical line and `sitemap.xml` too.

## Keep the design consistent
- **Reuse existing patterns.** To add something, copy an existing element of the same kind and change
  the text. Don't invent new styles unless she asks for a design change.
- Colours: page `#F5F5F7`, white top bar, text `#1D1D1F`, gray `#6E6E73`, Bern red `#D6002B` as the only accent.
  Font: Inter.
- Every card (`.raised`) has the short red bar above its title; this is automatic, don't add it by hand.
- **Publications:** exact APA text. Paper title in `<span class="pub-title">…</span>`, her name in
  `<strong>`, journal in `<em>`. Entries in Peer-reviewed / Further / Preprints / Open Peer Review and
  on the Research Areas pages have the copy-citation button (copy the whole `<li class="has-copy">…</li>`).
  Presentations have no copy button; the talk type is a `<span class="pub-tag">…</span>` label.
  Newest first, under the matching `<h3 class="ref-year">` heading (create a new year heading if needed).
- **CV:** timeline entries `<li><span class="cv-date">…</span><div><span class="cv-title">…</span>
  <span class="cv-more">…</span></div></li>`. Ongoing items ("since …") use `<li class="now">`.
  Keep her date format as she writes it.
- **Teaching:** one card per university. Terms are pills: `<span class="term">Winter 2027</span>`
  (write "Winter 2027", "Summer 2028", "Winter 2027/28"). The year filter builds itself from these.
  Update the gray line under the university name (years and number of courses) by hand.
- **Job posting** (Contact → "Join my team"): the PDF must be called `job-posting.pdf` in this folder;
  show the button by removing the word `hidden` from the line with `class="btn-red job-pdf"`.
- Write special characters correctly in HTML (`&amp;` for &).
- **Pictures** go in `images/`. To replace one, save the new file there and update the `src="images/…"` (or the two tab-icon links in every page's `<head>`). Keep files reasonably small (under ~500 KB).
- **Icons** (Contact page, "Contact me") are small SVG drawings written directly in the page (`<svg class="ico" …>`), so they work everywhere; copy an existing one if a new profile needs an icon.

## When `style.css` or `site.js` changes
Update the version number in **all** HTML files (`style.css?v=…` and `site.js?v=…`), e.g. to today's date
like `20270115a`. Otherwise phones keep showing the old design.

## Do not
- The site is meant to appear in Google: Sandra had the `<meta name="robots" content="noindex, nofollow">`
  line removed from all pages on 2026-12-16. Don't add it back unless she asks.
- Do not add tracking, analytics, cookies, forms or outside services without asking.
- Do not change files outside this folder.
