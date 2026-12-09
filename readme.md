&lt;div align=&quot;center&quot;&gt;

# CBSE Class 10 & 12 Resources

**A fast, glassy library of CBSE Class 10 and Class 12 previous year papers, sample papers, question banks, notes, marking schemes and solutions.**
Choose your class on entry, switch between Class 10 and Class 12 anytime, read every PDF in the browser, run a timed exam on any paper, and manage both classes from a hidden admin page.

[cbse.shekharjha.tech](https://www.google.com/search?q=https%3A%2F%2Fcbse.shekharjha.tech) &nbsp;·&nbsp; Plain HTML, CSS and JavaScript &nbsp;·&nbsp; Hosted on Cloudflare Pages &nbsp;·&nbsp; No framework, no database

&lt;/div&gt;

---

## Contents

1. [Features](#features)
2. [Project layout](#project-layout)
3. [How it fits together](#how-it-fits-together)
4. [Deploying on Cloudflare Pages](#deploying-on-cloudflare-pages)
5. [Adding resources](#adding-resources)
6. [The admin page](#the-admin-page)
7. [Timed exam mode](#timed-exam-mode)
8. [Settings reference](#settings-reference)
9. [Data reference](#data-reference)
10. [Search and Google](#search-and-google)
11. [Accounts and sync](#accounts-and-sync)
12. [Running locally](#running-locally)
13. [Troubleshooting](#troubleshooting)

---

## Features

| For students | For Me |
| --- | --- |
| **Dual-class experience (Class 10 & 12).** A first-visit class gate asks whether you're in Class 10 or Class 12 and curates the library, countdown, subjects and search for your class — with a 1-tap top-bar toggle to switch classes anytime. | **Hidden admin** at `/admin` with a **Class 10 / Class 12 toggle** in the top bar: upload, edit, drafts, bulk edit, undo, JSON backup — all scoped cleanly per class. |
| **Smart search.** Type "CBSE Physics sample paper 2025" or "Class 10 Science 2024" and the right filters switch on by themselves. | **Autoread on upload.** Subject, type and year from the file name (matched against the active class first), plus keywords, a description, time allowed, total marks and marking scheme page from the PDF. |
| **Multi-select filters** for subject, type and year tailored to the active class. Pick everything and it resets to All. | **Every change is one Git commit**, so Cloudflare Pages redeploys on its own and Undo is one click. |
| **Sorting:** Latest year (default, newest year first), Oldest added, Most downloaded. | **SEO built at deploy time:** dedicated `/class-10/...` and `/class-12/...` pages for every subject, type, year and paper, plus a sitemap. |
| **In-page PDF reader** with zoom, page jump, fullscreen, pinch and swipe. A chapterwise question bank also gets a collapsible **Contents** sidebar, built automatically from its own text. | **Per-subject exam defaults** for writing time and total marks, editable per class in the admin. |
| **Timed exams** with reading time, a countdown, a beep, History and scores. The marking scheme stays hidden until time is up. | **Download, open and timed exam counters** kept in your own Firebase project (Firestore documents), shown on every card. |
| **Bookmarks, share links, QR codes, WhatsApp share** and a "Report an error" button. **Optional accounts** (email or Google) sync bookmarks, history, progress, theme and selected class (`prefs.cls`), with a "Continue where you left off" row. | **Light and dark mode** with the `#009999` teal glow theme on both the public site and the admin. They follow the device until you pick one. |
| **Class-specific countdowns to CBSE 2027**, read from the server clock, so a wrong phone clock cannot change them. | **Per-class subject management** allowing shared CBSE codes (e.g. `041` / `241`) cleanly across Class 10 and Class 12. |

### Chapters sidebar in the reader

Some question banks print a clear two-level structure right in the page text — a top heading for each chapter
or section, and a sub-heading for each part underneath it. The reader reads that same text in the background
once a PDF opens, and if it finds that structure, a **Contents** button appears in the toolbar: a collapsible
sidebar listing every heading and sub-heading, each one jumping straight to its page on click, with the
current one highlighted as the student scrolls.

This needs no setup per resource — it isn't admin-entered data, and it doesn't rely on a PDF table-of-contents
(bookmarks) either, since Word-exported PDFs like these usually don't have one. A PDF without this structure
(a normal single past paper) simply never shows the button. Two wordings are recognised today:

| Level | Recognised wording | Example |
| --- | --- | --- |
| Top (chapter) | `Chapter <number>: <title>` or `Section <number>: <title>` | `Chapter 3: Current Electricity`, `Section 2: Reading Comprehension` |
| Sub | `A.`/`B.`/`C.` followed by "Multiple Choice Questions", "Short Questions" or "Long Questions" | `A. Multiple Choice Questions` |
| Sub | `<number>.<number>` followed by any text | `1.1 CBSE 2026 Board Examination`, `2.1 Board Examination Papers (2023–2026)` |

Other wording won't be picked up — if a future bank titles things differently, the patterns in `scanOutline()`
in `assets/js/viewer.js` are the place to add it. A cover page that lists all the chapters again (a "Chapters
Covered" summary) or a real table of contents (with dotted leaders and a page number, like `Chapter 3:
Current Electricity ..................... 11`) is handled automatically either way: a dotted-leader line is never treated as a
heading at all, and a chapter-style line is only kept when it's the only one on its page, since a summary
list bunches several together while a real heading always stands alone at the top of its own page.

---

## Project layout

```text
.
├── index.html                 The library page (served at the site root) with Class 10/12 gate & toggle
├── about/index.html           About page, also the shell for generated paper pages
├── admin/index.html           The admin console (served at /admin) with Class 10/12 toggle
├── privpol/index.html         Privacy policy
├── tos/index.html             Terms of service
├── auth/action/index.html     Custom email-verification / password-reset handler page
├── data/
│   ├── resources.json         Class 10 & 12 subjects (c10-*, c12-*), types, resources, exam defaults
│   ├── exams.json             Class 10 & Class 12 exam countdowns (date, time, label)
│   └── seo.json               CBSE Class 10 & 12 SEO keywords and subject aliases
├── pdfs/                      The PDF files (kept in the repo, not in zip copies)
├── assets/
│   ├── css/style.css          All public styles, light and dark (#009999 teal glow)
│   ├── css/admin.css          Admin-only styles
│   ├── js/config.js           Site settings. Edit this one most often
│   ├── js/app.js              Class gate/switcher, search, filters, sorting, cards, bookmarks, share, History
│   ├── js/viewer.js           The PDF reader
│   ├── js/exam.js             Timed exam mode, and the PDF reading shared with the admin
│   ├── js/theme.js            Light / dark switch
│   ├── js/account.js          Sign up, log in, log out and the sync of bookmarks, history, progress, settings & class
│   ├── js/firebase-config.js  Firebase config placeholder (filled at build time from Cloudflare Secrets)
│   ├── js/theme-boot.js       Sets the theme before first paint (admin)
│   ├── js/admin.js            The admin console (dual-class upload, library & subjects)
│   ├── js/admin-gh.js         GitHub client (reads and commits through the API)
│   ├── js/admin-keywords.js   Keyword and description suggestions
│   ├── js/admin-config.js     Admin settings: repo, branch, allowed users, Analytics IDs
│   ├── vendor/                PDF.js, the QR library and a small Firebase build, self-hosted
│   ├── og.jpg                 Share image for WhatsApp and social previews
│   └── beep.mp3               Exam start, writing start and time-up sound
├── scripts/
│   ├── write-firebase-config.js Injects FIREBASE_* Cloudflare Secrets into firebase-config.js at build time
│   ├── build-seo.js           Runs on every deploy: /class-10 & /class-12 landing pages and sitemap
│   └── check-links.js         Checks every PDF path in resources.json exists
├── firestore.rules            Security rules for the accounts & stats database (publish in Firebase)
├── _headers                   Cloudflare Pages: security (CSP) and cache headers
├── _redirects                 Cloudflare Pages: the /resource redirects
├── robots.txt                 Keeps /admin out of search, points to the sitemap
└── favicon.svg
```

---

## How it fits together

```text
 I (admin page) ──token──▶ GitHub repo, branch "website" ──auto deploy──▶ Cloudflare Pages
                                   │                                          │
                         data/resources.json + pdfs/                 write-firebase-config.js
                                                                     && build-seo.js
                                                                              │
 Student's browser ◀── static files, /class-10 & /class-12 SEO pages, sitemap ◀┘
```

- **No backend.** The site is static files. The admin talks to GitHub directly from the browser.
- **One commit per action.** Uploading, editing or deleting commits the PDF and `resources.json` together. Commits start with `[admin]`, which is how Undo finds them.
- **The build injects Firebase secrets and adds SEO.** `write-firebase-config.js` populates `firebase-config.js` from Cloudflare Pages environment variables, then `build-seo.js` regenerates `/class-10/...` and `/class-12/...` landing pages, paper pages, `sitemap.xml` and the crawlable links on `index.html` at deploy time. None of the generated SEO files are committed.
- **Without an account, exam history, bookmarks and selected class live in the visitor's browser** and do not sync between devices. With an account (optional), they follow the student everywhere. See [Accounts and sync](#accounts-and-sync).

---

## Deploying on Cloudflare Pages

The project is a **Pages** project connected directly to the GitHub repo (`jhakumarshekhar11/cbse`).

| Setting | Value |
| --- | --- |
| Production branch | `website` |
| Build command | `node scripts/write-firebase-config.js && node scripts/build-seo.js` |
| Build output directory | `/` |
| Root directory | `/` (leave blank unless the site is in a sub-folder) |
| Environment variable | `SITE_URL = https://cbse.shekharjha.tech` (used by `build-seo.js` for canonical links and the sitemap) |
| Custom domain | `cbse.shekharjha.tech`, added under the Pages project's **Custom domains** tab |

**Domain (registered on get.tech, DNS kept at get.tech)**

The domain's nameservers stay with get.tech — only the DNS records are changed, Cloudflare is not the authoritative DNS for the zone. This works because `cbse.shekharjha.tech` is a subdomain, which can simply be a `CNAME`:

1. In the Cloudflare Pages project, open **Custom domains** → **Set up a custom domain** → enter `cbse.shekharjha.tech`. Cloudflare shows a `CNAME` target (your project's `*.pages.dev` address) to add at the DNS provider.
2. At get.tech's DNS records page (not nameservers), add a `CNAME` record: host `cbse`, value the `*.pages.dev` target Cloudflare gave you.
3. Back in Cloudflare Pages, the custom domain moves from "Pending" to "Active" once it detects the record and issues the SSL certificate — usually within minutes, sometimes up to a few hours depending on get.tech's DNS propagation.
4. If anything stays stuck on "Pending" for a long time, double check the record at get.tech is a `CNAME` (not an `A` record) and that get.tech isn't proxying or caching DNS responses.

**Redirects and headers**

Cloudflare Pages reads `_redirects` and `_headers` from the repo root automatically — no dashboard configuration needed. `/about`, `/admin`, `/privpol`, `/tos` and `/auth/action` are real folders with their own `index.html`, so Cloudflare serves them at those clean paths without any rewrite rule.

`_redirects`:

| Type | From | To |
| --- | --- | --- |
| Redirect | `/resource` | `/` |
| Redirect | `/resource/*` | `/*` |

`_headers`:

| Path | Header |
| --- | --- |
| `/admin`, `/admin/*` | `X-Robots-Tag: noindex, nofollow, noarchive` and `Cache-Control: no-store` |
| `/assets/*` | `Cache-Control: public, max-age=300, must-revalidate` |
| `/data/*` | `Cache-Control: public, max-age=60` |
| `/pdfs/*` | `Cache-Control: public, max-age=3600` |
| `/sitemap.xml` | `Cache-Control: public, max-age=3600` |

Because assets are cached for five minutes, a change can take a few minutes to show on a device that already loaded the site. A hard refresh skips the wait.

**Keeping the keys out of Git on Cloudflare Pages:** add `FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`, `FIREBASE_APP_ID` (and optionally `GOOGLE_ONE_TAP_CLIENT_ID`) as environment variables on the Pages project (Settings → Environment variables, for the Production environment). The build command runs `write-firebase-config.js` first, which fills them into `firebase-config.js` at build time.

---

## Adding resources

**Easiest: the admin page.** Open `/admin`, select **Class 10** or **Class 12** in the top-bar toggle, choose a PDF, check the filled-in fields, and press **Publish**. See [The admin page](#the-admin-page).

**By hand:**

1. Put the PDF in `pdfs/`.
2. Add one entry to `resources` in `data/resources.json`:

```json
{
  "id": "c10-science-2025-sample-paper",
  "title": "CBSE Class 10 Science Sample Paper 2025",
  "subject": "c10-science",
  "class": "10",
  "type": "Sample Papers",
  "year": 2025,
  "file": "/pdfs/c10-science-2025-sample-paper.pdf",
  "pages": 18,
  "size_kb": 1120,
  "added": "2026-12-09",
  "downloads": 0,
  "description": "CBSE Class 10 Science sample question paper and marking scheme.",
  "tags": ["cbse", "class 10", "sample paper", "science", "2025"]
}
```

Rules of thumb: `id` becomes the share link (`/?file=c10-science-2025-sample-paper`), so keep it short, lowercase and hyphenated. `subject` must match a subject `id` (`c10-*` for Class 10 or `c12-*` for Class 12), `class` must be `"10"` or `"12"`, and `type` must be one of the `types`.

---

## The admin page

Open `cbse.shekharjha.tech/admin`. It is not linked from the site and is hidden from search (a `noindex` tag, an `X-Robots-Tag` header and `robots.txt`).

### Signing in

1. GitHub, Settings, Developer settings, **Fine-grained personal access tokens**, Generate new token.
2. Repository access: **Only select repositories**, pick `jhakumarshekhar11/cbse`.
3. Permissions, Repository: **Contents: Read and write**. Leave the rest.
4. Choose a short expiry (30 days), generate, paste it into the sign-in box.

Only accounts listed in `allowedUsers` (in `admin-config.js`) are accepted. The token stays in that browser tab and is cleared on sign out, tab close or 30 idle minutes. Revoke it on GitHub if a device is lost.

> **Why not a password?** Anything checked inside a web page can be read from the page source, so it would not protect the repository. The GitHub token is the real lock.

### Class 10 / Class 12 admin toggle

The top bar includes a **Class 10 | Class 12** segmented toggle (saved locally in `cbse:admin:class`) matching the public site's switcher:

- **Upload (single & bulk):** displays an `Uploading for Class 10 / 12` badge, restricts the subject dropdown to that class, defaults the class field, auto-generates `CBSE Class 10/12 ...` titles, and matches filenames against the active class's subjects first.
- **Library:** defaults to filtering by the active class, with a dropdown to view `Active (Class 10/12)`, `All classes`, `Class 10`, or `Class 12`. Every row shows a Class badge, and switching a paper's class inside the Edit modal updates its subject list automatically.
- **Subjects and types:** shows and adds subjects for the active class (auto-prefixing new IDs with `c10-` or `c12-`), validates duplicate names/codes per class, and preserves both classes on save.

### What each tab does

| Tab | What I can do |
| --- | --- |
| **Upload** | Drop a PDF (or bulk upload). Subject, type, year and title are guessed from the file name for the active class. Keywords, a one-line description, time allowed, total marks and the marking scheme page are read from the PDF. A live preview shows the card. **Publish** or **Save as draft**. |
| **Library** | Search, filter by class, subject, type, year or status, sort by update, upload order or site order. Preview in the reader, edit, delete, or select several for bulk edit and delete. A **Timer** badge marks papers that get a timed exam. |
| **Subjects and types** | Add, rename and recolour Class 10 or Class 12 subjects (with CBSE numeric/alpha codes), manage types, and set **Timed exam defaults** per subject. |
| **Activity** | Recent uploads and the Git history, with links to each commit. |
| **Analytics** | Live GA4 visitor stats, popular papers and traffic sources directly in the browser. |

The top bar also has **Undo last change** (reverts the latest `[admin]` commit as a new commit, nothing is erased), **Export JSON** (a backup of `resources.json`), the **Theme** button and Sign out.

### Good to know

- **Drafts** are hidden from the public list, but the PDF is still reachable by its direct address. Never put anything private in a draft.
- **Replacing a PDF** saves it under a new name (`-v2`, `-v3`) so old caches never serve the wrong file, and deletes the old one.
- **Branch:** the admin commits to the branch in `admin-config.js` (`website`). If it ever commits to `main`, that file has the wrong `branch`.
- **Large files:** the limit is `maxPdfMB` (25 MB). GitHub itself stops at 100 MB.

---

## Analytics page

The admin **Analytics** tab shows your Google Analytics 4 numbers: visitors right now (last 30 minutes), visits over a chosen period compared with the period before, visitors per day, signed in against guest visitors, new sign ups and log ins, countries, devices, where visits come from, and the most opened papers.

It reads Google directly from your browser. There is no server and no secret key on the site: you press **Connect Google Analytics**, sign in with Google, and get an access token that lasts about an hour. The token is kept for that browser tab only (sessionStorage), so a refresh keeps the numbers on screen, and it is dropped when you press Disconnect or sign out of admin.

**One-time setup** (the tab shows the same steps):

1. Copy the numeric **Property ID** (Analytics → Admin → Property details) into `assets/js/admin-config.js` as `analytics.propertyId`.
2. In Google Cloud Console (your `cbseresources240411` Firebase project works), enable **Google Analytics Data API**.
3. OAuth consent screen: External, add yourself under Test users. Testing mode is fine.
4. Credentials → OAuth client ID → **Web application**, Authorised JavaScript origin `https://cbse.shekharjha.tech`. Copy the Client ID into `admin-config.js` as `analytics.clientId`.
5. For the signed in / guest split: Analytics → Admin → Custom definitions → **Create custom dimension**, name `Account status`, scope **User**, user property `account_status`. It fills in from the day you create it.

**What the site sends to Analytics:** `analytics.js` sets a user property `account_status` (`signed_in` or `guest`), and `account.js` sends the standard `sign_up` and `login` events with a `method` (`google` or `email`). Never an email, name or account id.

The admin page's security policy (`<meta http-equiv="Content-Security-Policy">` in `admin/index.html`) allows Google's sign-in script and `analyticsdata.googleapis.com` for this tab only.

## Open and timed exam counts

Every card shows three small numbers in its footer: **downloads**, **opens** and, on papers that get a timer, **timed exams taken**.

| Count | When it goes up |
| --- | --- |
| Downloads | Every click on a Download button. |
| Opens | A paper is opened in any way: the Read button, a share link or `?file=` address, Resume on *Continue where you left off*, a timed exam, the second paper picked in Compare, a Download click, or a visit to the paper's own page. **Once per paper per browser tab session**, so reloading or reopening the same paper does not inflate it. |
| Timed exams | A timed exam is started on the paper (the moment the reading or writing time begins). Cancelling later does not take it back. |

How it is stored: one Firestore document, `stats/activity`, with a field per paper and kind: `o-<paper id>` for opens and `e-<paper id>` for exams. The library reads it once (cached for `counter.cacheMinutes`, like the downloads). Each count is one write that adds exactly 1 to one field, the same shape as the download counter.

**One-time setup:** publish `firestore.rules` (it includes `stats/downloads`, `stats/activity`, and `stats/live`; the first count creates each document by itself, no seeding needed). Until then the cards simply show 0 for opens and exams.

`resources.json` may carry optional starting values, `"opens": 0` and `"exams": 0`, like `downloads`. Live counts are added on top.

---

## Timed exam mode

Every paper type listed in `exam.types` (`Previous Year Papers`, `Sample Papers`) gets a **Timed exam** button on its card, in the reader and on its own page.

**Signed-in students only.** The button stays visible and enabled for everyone, so a guest can always see that exam mode exists. Pressing it as a guest shows a welcoming sign-up prompt instead of the real setup dialog, explaining what an account unlocks (reading time and hidden marking schemes, exam history and scores, synced across devices), with **Create free account**, **I already have an account** and **Maybe later**. On a deployment with no accounts (`firebase-config.js` empty), exam mode stays open to everyone.

### What a student sees

1. Press **Timed exam**. The dialog shows the **writing time** (adjustable), the fixed **total marks**, an optional **reading time** (15 min default) and a beep switch.
2. A timer chip counts down. It turns amber at 10 minutes and red at 5, with a message at 30, 10, 5 and 1 minutes.
3. The timer keeps running if the paper or page is closed. A banner on the library page brings the student back.
4. When time is up, or the student presses **Finish**, the marking scheme unlocks and the attempt is saved to **History** with a score box.

### Where the time and marks come from

For each setting, the first of these that exists wins:

| Priority | Time | Total marks |
| --- | --- | --- |
| 1. Set on the paper (admin Edit sheet or `resources.json`) | `minutes` | `marks` |
| 2. Read from the PDF's first two pages | "Time allowed: 3 hours", "Two hours", "120 minutes" | "Maximum Marks: 80", "Max. Marks: 70", "Full Marks: 50" |
| 3. Subject defaults saved in the admin (`examDefaults`) | per subject | per subject |
| 4. `config.js` | `exam.minutes` (180m default; 120m for Class 10 IT/AI/CA) | `exam.maxMarks` (80 default; 50 for Class 10 IT/AI/CA; 70 for Class 12 practical subjects) |

The **total marks cannot be changed by the student**. The score box has only a "marks scored" field, and marks above the total are refused.

### The marking scheme

- **Sample papers from `exam.schemeFromYear`** (2025) may carry the marking scheme at the end of the same PDF. When an exam starts, the reader finds the first page (from page 2) whose opening text contains a word from `exam.schemeWords` (`marking scheme`, `answer key`, `marking guidelines`), then hides that page and everything after it. The Download and Share buttons are switched off for that paper until the exam ends.
- **Previous year papers have no marking scheme.** The types in `exam.noSchemeTypes` are never scanned or locked, and a stray `msFrom` on them is ignored. In the admin their marking scheme setting is switched off.
- This is self-discipline, not proctoring. The PDF address itself is public.

### Overrides on a paper

```json
"minutes": 180,    // writing time in minutes
"marks": 70,       // total marks
"msFrom": 14       // marking scheme starts on page 14 (0 = this paper has none)
```

### In the admin

- **Edit sheet, "Timed exam" box** (paper types only): writing time, total marks and the marking scheme page. Empty boxes are worked out by the site when an exam starts. **Read from the PDF** refills them.
- **Autoread on upload** fills the same boxes from the file. Check them against the paper.
- **Library:** a **Timer** badge. Green means time and marks are both fixed on the paper, blue "auto" means the site works them out. Hover for details. The status filter has **Has a timer**.
- **Subjects and types, "Timed exam defaults":** writing time and total marks per subject.

### History, sound and screen

- **History** (top bar pill) lists every finished attempt with its score bar. Cancelled exams are not saved. An exam that ends while the page is closed is saved when the page next opens.
- **Beep:** put your sound at `assets/beep.mp3` (or change `exam.beep.src`). Students can switch it off in the start dialog.
- **Screen:** `exam.keepAwake` keeps a phone screen on while an exam runs.

### Checking every paper at once

Paste into the browser console on the live site to see what the scan finds for each 2025+ sample paper:

```js
const list = (await (await fetch('/data/resources.json')).json()).resources
  .filter(r => r.type === 'Sample Papers' && r.year >= 2025);
for (const r of list) {
  const doc = await pdfjsLib.getDocument(r.file).promise;
  const i = await Exam.info(doc);
  console.log(r.id, '| time', i.minutes || 'not found', '| marks', i.marks || 'not found',
    '| scheme from', (await Exam.detect(doc)) || 'NOT FOUND');
}
```

---

## Settings reference

*(Note: internal JS globals like `ICSE_CONFIG`, `ICSE_FIREBASE`, and `ICSE_ACCOUNT` keep their original identifiers for compatibility across the shared codebase.)*

### `assets/js/config.js` (site)

| Setting | What it does |
| --- | --- |
| `dataUrl`, `basePath` | Where the resource list lives, and the site's public path (`/`). |
| `portfolioUrl`, `notice` | The back link and the footer line. |
| `analyticsId` | Google Analytics 4 measurement ID (`G-2TQ1MWH8L9`). Leave `""` to turn GA4 off. |
| `reportEmail` | Where "Report an error" emails go. |
| `newDays` | A resource is **New** for this many days. |
| `tiers` | View/download badges, lowest first: `id`, `name`, `min`. Default: sixteen tiers from The Null Pointer (5+) to `while(true) { Centum(); }` (200+). |
| `counter` | Download, open, exam, and live reader counters (`stats/downloads`, `stats/activity`, `stats/live`). |
| `subjectOrder` | Order of subjects (by `c10-*` / `c12-*` id) when no filter or search is active. |
| `quickSearches` | The suggestion chips under the search bar. |
| `exam.types` | Types that get a timed exam (`Previous Year Papers`, `Sample Papers`). |
| `exam.minutes` | Writing time per subject id, plus `default` (`180`, with `120` for `c10-it`, `c10-ai`, `c10-computer`). |
| `exam.readingMinutes` | Optional reading time before writing starts (`15` by default; `0` removes it). |
| `exam.schemeFromYear` | Sample papers from this year are scanned for an attached marking scheme. |
| `exam.noSchemeTypes` | Types that never have a marking scheme. Default: `Previous Year Papers`. |
| `exam.schemeWords` | Words that mark the first page of a marking scheme. |
| `exam.maxMarks` | Total marks when a paper does not state them (`80` default; `50` for Class 10 IT/AI/CA; `70` for Class 12 practical subjects). |
| `exam.keepAwake`, `exam.beep` | Screen wake lock, and the sound file and its default. |

### `assets/js/admin-config.js` (admin)

| Setting | What it does |
| --- | --- |
| `owner`, `repo`, `branch` | The repository (`jhakumarshekhar11/cbse`) and branch (`website`) the admin commits to. |
| `allowedUsers` | GitHub accounts allowed to sign in. |
| `basePath`, `dataPath`, `pdfDir` | Where the site, the data file and the PDFs sit in the repo. |
| `maxPdfMB`, `idleMinutes` | Upload size limit, and auto sign-out time. |
| `commitPrefix` | Marks commits made by the admin (Undo relies on it). |
| `analytics` | GA4 `propertyId` and OAuth Web `clientId` for the Admin Analytics tab. |

### `data/exams.json` (countdowns)

```json
{
  "10": { "title": "CBSE Class 10 Board Exams 2027", "label": "Class 10 exams begin on",
          "date": "2027-02-15", "time": "10:30", "timezone": "+05:30" },
  "12": { "title": "CBSE Class 12 Board Exams 2027", "label": "Class 12 exams begin on",
          "date": "2027-02-15", "time": "10:30", "timezone": "+05:30" }
}
```

The countdown automatically switches to match the visitor's active class, reads the **server's** clock from response headers, then ticks with a monotonic timer so a wrong device clock cannot change it. It hides itself once the exam has started.

---

## Data reference

`data/resources.json` has four top-level keys.

| Key | Contents |
| --- | --- |
| `subjects` | `id` (`c10-*` or `c12-*`), `name`, `class` (`"10"` or `"12"`), `accent` (hex colour), optional `code` and `altCode` (CBSE subject codes). |
| `types` | The list of type names, in display order (`Previous Year Papers`, `Sample Papers`, `Question Banks`, `Notes`, `Marking Schemes`, `Solutions`). |
| `resources` | One object per resource (below). |
| `examDefaults` | Optional. `{ "minutes": { "c10-it": 120 }, "marks": { "c12-physics": 70 } }`, written by the admin. |

**A resource**

| Field | Notes |
| --- | --- |
| `id`, `title` | The id is the share link. Keep it short, lowercase, hyphenated. |
| `subject`, `type`, `class`, `year` | `subject` must match a subject `id`, `class` is `"10"` or `"12"`, and `type` must exist in `types`. |
| `file`, `pages`, `size_kb` | The PDF path, and facts shown on the card. |
| `added`, `updated` | `YYYY-MM-DD`. `added` drives the New badge and the Just added row. |
| `downloads`, `tier` | Starting count and optional minimum tier id from `tiers`. |
| `draft` | `true` hides it from the public site. |
| `rev` | Bumped when the PDF is replaced. |
| `description`, `tags` | A line for the card, and words that make search find it. |
| `minutes`, `marks`, `msFrom` | Optional exam overrides, see [Timed exam mode](#timed-exam-mode). |

---

## Search and Google

**On the site.** The search box understands plain phrases for the active class, and deep links bypass the first-visit class gate automatically:

```text
/?class=10                                         opens directly in Class 10
/?class=12                                         opens directly in Class 12
/?class=12&q=physics sample paper 2025
/?class=10&subject=c10-science&type=sample-papers&year=2025
/?file=c10-science-2025-sample-paper&page=3        opens the reader on page 3 (switches to that paper's class)
/?file=c10-science-2025-sample-paper&exam=1        opens the reader with the timer dialog
```

**For Google.** On every deploy the build creates:

- class-prefixed landing pages for every subject, type and year combination, such as `/class-10/science/sample-papers/2025/` and `/class-12/physics/previous-year-papers/2025/`, which open the library directly in that class with those filters already on;
- a dedicated page for every paper;
- `sitemap.xml`, title and description tags, structured data and crawlable "Browse" links.

After the first deploy, submit `https://cbse.shekharjha.tech/sitemap.xml` in Google Search Console. Pages are indexed over days to weeks.

**Share previews.** WhatsApp and social apps use `assets/og.jpg` (1200 × 630, under 100 KB). They cache a preview per address, so to refresh it use the Facebook Sharing Debugger ("Scrape Again") or share a new address such as `/?v=2`.

---

## Accounts and sync

Accounts are **optional**. Without one the site works cleanly with browser storage. A student who signs up or logs in (email and password, or Google) gets these saved to their account and shared across their devices:

| Saved | Details |
| --- | --- |
| **Bookmarks** | The Saved list (with Class 10 / Class 12 badges when viewing saved papers across classes). |
| **Exam history and scores** | Every finished timed exam, with the score a student entered. |
| **Reading progress** | The last page opened in each paper. Drives the **Continue where you left off** row (shown only when logged in, up to 8 papers, each with Resume and a remove button). |
| **Preferences** | Light or dark theme, sort order, exam beep switch, and **selected class (`prefs.cls`: `"10"` or `"12"`)**. |

It uses **Firebase Authentication** and **Cloud Firestore** (free Spark plan is plenty). There is still no server of your own.

### How it behaves

- **Email check.** Accounts made with an email and password must confirm the email (a link is sent on sign up). Until then nothing is saved to the account and the menu shows **I have verified** and **Resend email**. Google accounts are already verified. `firestore.rules` enforces this.
- **Invitations for guests.** A quiet "Create a free account" message appears once per device after the first bookmark and after the first finished exam. A guest who taps **Saved** or **History** with nothing there yet is offered the sign up dialog.
- **Account settings.** The menu has **Account settings** to change the name and (for email accounts) the password.
- **Local first.** Everything is still written to the browser first, so the site is fast and works offline. When logged in, each change is also queued and sent to Firestore.
- **Signing in merges, never replaces.** Bookmarks, history and progress already on that device are added to the account. If both have a theme, sort order, or selected class, the account's wins.
- **Live sync.** A bookmark, class switch, or theme changed on a phone appears on the laptop within a second or two.
- **Logging out clears the synced data from that browser** (bookmarks, history, progress), so the next person on a shared computer does not see it. It stays safe in the account.
- **Light on the first visit.** The Firebase code (about 175 KB compressed) is downloaded only when someone opens the Log in dialog, or when a signed-in student returns.
- **Account data** is one Firestore document per student, `users/{uid}`, holding the maps `saved`, `history`, `progress` and `prefs`. Only that student can read or write it (see `firestore.rules`).

### One-time setup (about 10 minutes)

1. **Firebase console** (console.firebase.google.com): open your `cbseresources240411` project.
2. **Authentication:** Build → Authentication → **Get started**. Under **Sign-in method** turn on **Email/Password** and **Google** (pick a support email for Google).
3. **Authorized domains:** Authentication → Settings → **Authorized domains**. Add `cbse.shekharjha.tech` (and your `*.pages.dev` address if you test there). `localhost` is already allowed.
4. **Firestore:** Build → **Firestore Database** → Create database (production mode, region near India such as `asia-south1`). Open the **Rules** tab, paste the contents of `firestore.rules`, **Publish**.
5. **Cloudflare Pages Secrets:** add `FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`, `FIREBASE_APP_ID`, and optionally `GOOGLE_ONE_TAP_CLIENT_ID` under Cloudflare Pages → Settings → Environment variables.
6. Deploy. A **Log in** button appears in the top bar.

While `apiKey` is empty, no account button appears and everything stays local.

### Settings (`assets/js/firebase-config.js`)

| Setting | What it does |
| --- | --- |
| `ICSE_FIREBASE` | Your Firebase web app values (injected at build time from Cloudflare Pages Secrets). Empty `apiKey` switches accounts off. |
| `ICSE_ACCOUNT.google`, `.email` | Show or hide "Continue with Google" and the email form. |
| `ICSE_ACCOUNT.minPassword` | Shortest password accepted when signing up (default 8). |
| `ICSE_ACCOUNT.maxProgress`, `.maxHistory` | How many papers to remember for Continue (60), and how many finished exams to keep (200). |

### Your own page for email links

Confirm-email, reset-password and undo-email-change links open `/auth/action/` on this site instead of the plain Firebase page. One-time setup: Firebase console → Authentication → Templates → click the pencil on "Email address verification" → "Customize action URL" → enter `https://cbse.shekharjha.tech/auth/action/` → Save. It applies to all the email templates.

### Google One Tap (optional)

Guests on the home page see Google's "Continue as &lt;name&gt;" prompt. It is off until you set a client ID.

1. Firebase console → Authentication → Sign-in method → Google → **Web SDK configuration**: copy the **Web client ID**.
2. Set the Cloudflare Pages environment variable `GOOGLE_ONE_TAP_CLIENT_ID` (or paste into `oneTapClientId` in `assets/js/firebase-config.js`).
3. Google Cloud console → APIs & Services → Credentials → that Web client → **Authorized JavaScript origins**: add `https://cbse.shekharjha.tech` (and your `*.pages.dev` address if you test there).
4. Redeploy.

---

## Running locally

PDF.js needs a web server, not `file://`.

```bash
python3 -m http.server 8000      # in this folder, then open http://localhost:8000
node scripts/check-links.js      # every PDF path in resources.json exists, no duplicate ids
```

> `node scripts/build-seo.js` **rewrites `index.html`** and creates folders. Run it on a copy of the project, never on your working folder.

**Keyboard shortcuts.** Library: `/` or `Ctrl+K` focuses search, `Esc` clears it. Reader: `←` `→` change page, `+` `-` zoom, `0` fit width, `G` jump to page, `F` fullscreen, `Esc` close. Touch: pinch to zoom, swipe to change page.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The admin commits to `main` | Set `branch: "website"` in `assets/js/admin-config.js`. |
| A change is not showing | Assets are cached for 5 minutes. Hard refresh, or wait. |
| WhatsApp shows no share image | Check `/assets/og.jpg` opens in a browser, then refresh the preview with the Facebook Sharing Debugger. |
| "Timed exam" start dialog says it could not check for a marking scheme | The PDF loaded slowly or failed. Set `msFrom` on the paper by hand. |
| Wrong time or marks in an exam | Set `minutes` and `marks` on the paper (admin Edit sheet), or fix the subject defaults. |
| Opens or exam counts stay at 0 | The rules for `stats/activity` are not published. Press F12, Console, and look for "Activity counter" warnings. |
| Download counts stay at the starting number | Firebase is not set up, `firestore.rules` is not published, or Firestore is unreachable. Press F12, Network, and check requests to `firestore.googleapis.com` (403 means rules). |
| "This website address is not allowed yet" when signing in | Add `cbse.shekharjha.tech` under Firebase → Authentication → Settings → Authorized domains. |
| "This sign-in method is not turned on yet" | Enable Email/Password and Google under Authentication → Sign-in method. |
| Menu says "Sync is paused" | Create the Firestore database and publish `firestore.rules` (the newest version). |
| Email account says "Waiting for email verification" | Open the verification link in the email (check spam), then return to the site. **Resend email** sends it again. |
| Google sign-in popup does not appear | Allow popups for the site. The site falls back to a redirect on browsers that block them. |
| A PDF will not load | Check the `file` path in `resources.json` and that the file is in `pdfs/` on the `website` branch. |

---

&lt;div align=&quot;center&quot;&gt;

**CBSE Resources is an independent educational reference project.** It is not affiliated with, endorsed by or sponsored by the Central Board of Secondary Education (CBSE) or NCERT. All exam names, syllabi and sample papers belong to their respective governing bodies.

Made by [Shekhar Kumar Jha](https://www.google.com/search?q=https%3A%2F%2Fshekharjha.tech) *(an ICSE Class 10 student, not a CBSE student)*

&lt;/div&gt;
