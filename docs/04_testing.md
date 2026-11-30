# Testing, security and quality

## Automated checks

Automated suite: `tests/run-tests.js` (Playwright 1.63). Run: `node tests/run-tests.js` for the local files, or `BASE=https://your-site/ node tests/run-tests.js` for the public site. Results of the last local run (30 Nov 2026, after the repository was restructured and the checker markers were added): see below; the full output is in `docs/evidence/test-run-2026-11-30.txt` and `docs/evidence/test-results-2026-11-30.json`. Mutation checks: six deliberate faults were put into a copy of the site (an empty Kazakh text, a removed CSP, low-contrast grey text, a removed reduced-motion rule, a removed rel attribute on an external link, a removed language-button name); the suite failed T-05, T-13, T-11, T-14, T-07 and T-09, exactly the six affected checks, and passed the rest. Later checks of the same kind: hiding the cursor glow under the page background failed T-19 (the test compares screen pixels); removing the early theme and the style settling step failed T-23; deleting one `hreflang` line from a page failed T-26. When the markers required by the course checking script were added (30 Nov 2026), test T-27 was written for them; removing the `data-testid` from one button or one `data-section` block makes it fail.

| Test | Check | Covers | Result |
|---|---|---|---|
| T-05 | Translations complete: every key has non-empty kk, ru and en text; every key used in HTML exists; page titles/descriptions translated | AC-02, NFR-06 | PASS (keys=84 missing=0 unknown=0) |
| T-11 | Accessibility: text/background contrast >= 4.5:1 in light and dark themes | AC-09 | PASS (min ratio 5.93) |
| T-18 | Performance: whole site under 100 KB; any page with its CSS and JS under 60 KB | AC-15 | PASS (site total 75.2 KB in 12 files; largest page bundle 50.6 KB) |
| T-24 | Server rules file: 404 page, forced HTTPS, security headers, UTF-8 | AC-22 | PASS (all rules present (checked as text; behaviour is T-25)) |
| T-25 | Public site: http redirects to https, security headers are sent | AC-22, AC-14 | NOT RUN (needs the public URL (BASE=https://...)) |
| T-26 | Language alternates: every page lists its kk, ru, en and default address as absolute https links; the error page lists none | AC-23 | PASS (5 pages x 4 links) |
| T-01@chromium | Navigation: 5 pages load, nav links work, aria-current correct | AC-13 | PASS |
| T-02@chromium | Language switch KK/RU/EN on every page changes h1 and html lang | AC-01, AC-02 | PASS |
| T-03@chromium | Chosen language persists to another page | AC-03 | PASS (Жобалар) |
| T-04@chromium | URL ?lang=ru applied; invalid ?lang=xx falls back to a supported language | AC-04 | PASS (ru->ru, xx->en) |
| T-06@chromium | Responsive: no horizontal scroll at 320/375/768/1280/1920 px (5 pages x 3 languages) | AC-07 | PASS |
| T-07@chromium | Links: external links have rel=noopener, internal links point to existing pages | AC-06 | PASS |
| T-08@chromium | Forms: site has no forms or text inputs (nothing to submit or validate) | AC-10 | PASS |
| T-09@chromium | Accessibility structure: one h1, landmarks, skip link, button names, title, description, lang | AC-08, AC-17 | PASS |
| T-10@chromium | Keyboard: skip link first, language buttons reachable and operable, focus outline visible | AC-08 | PASS (first=skip reached=true lang=kk outline=true) |
| T-12@chromium | Error handling: site still works when browser storage is blocked | AC-11, AC-17 | PASS (errors=0) |
| T-13@chromium | Security: CSP meta, no inline scripts/styles/handlers, no external resources, crafted ?lang value is not executed | AC-04, AC-10 (NFR-04) | PASS |
| T-14@chromium | Reduced motion: hero animation disabled when the user asks for less motion | AC-12 | PASS (animationName=none) |
| T-15@chromium | Encoding and deployed checks: UTF-8, Kazakh letters present in text (local run: HTTPS not applicable) | AC-14 (local part) | PASS (charset=UTF-8 kk letters on home: әғқөұүі) |
| T-17@chromium | Content: required facts in all 3 languages, 5 subjects, 3 projects, no phone/e-mail-like data, home links in first screen | AC-01, AC-05, AC-10 | PASS |
| T-19@chromium | Cursor spotlight follows the mouse, adds no style attribute, is off with reduced motion and on touch screens | AC-19 | PASS |
| T-20@chromium | Motion and grid: menu underline sits under the current item and slides on navigation, content fades out then in, language kept, cards in 3 columns on desktop and 1 on phones, no motion with reduced motion | AC-19, AC-20 | PASS |
| T-21@chromium | No header jump: same header box on every page, stable scrollbar space, untranslated text never shown, page still readable without JavaScript | AC-21 | PASS |
| T-22@chromium | Error page: unknown address (also inside folders) returns status 404 with a styled page in the chosen language, a working link home and noindex | AC-18 | PASS |
| T-23@chromium | Header steady and compact: saved theme applied before the first paint, nothing in the header animates when a page opens, on phones the header stays short and the current menu item is visible | AC-21 | PASS |
| T-27@chromium | Checker markers: lang-kk/ru/en buttons visible on every page (1280 and 375 px) and set html lang; all 8 data-section blocks; utf-8, viewport, title, alt text, no http:// assets | AC-24 | PASS |
| T-16@chromium | No JavaScript errors on any visited page | AC-11 | PASS |
| T-BROWSER@webkit | Compatibility run in webkit | AC-16 | NOT RUN (browser not installed in this environment) |

WebKit (the engine of Safari) is **not run** automatically: it is not installed in the development environment. It is recorded as NOT RUN, not as passed; Safari itself was used in the user test T-29.

T-25 is **not run as an automated test**. The development environment has no network route to the host, and the free host answers a first visit without its cookie with a small JavaScript check page (the address then gets `?i=1`), so a plain HTTP client would not reach the real page anyway. The same checks were done by hand in Chrome on the public site; the results are in section 3 (T-33, T-36).

Every test with its acceptance criterion, steps, expected and actual result and evidence is also in `docs/tests.csv`. That file lists only tests with a PASS or FAIL result; the two NOT RUN items above (T-25, T-BROWSER) are covered there by the manual checks T-33, T-36 and T-29, T-30.

### Traceability: acceptance criterion to test to result

| AC | Criterion (short) | Tests | Result |
|---|---|---|---|
| AC-01 | Kazakh text and lang=kk on load | T-02, T-17 | PASS (Chromium) |
| AC-02 | Language buttons change all text | T-02, T-05 | PASS |
| AC-03 | Language kept on the next page | T-03 | PASS |
| AC-04 | Invalid ?lang falls back, no script runs | T-04, T-13 | PASS |
| AC-05 | Education facts and 5 subjects in 3 languages | T-17 | PASS |
| AC-06 | 3 projects, safe external links | T-07, T-17 | PASS |
| AC-07 | No horizontal scroll 320 to 1920 px | T-06 | PASS |
| AC-08 | Keyboard use, skip link, focus visible | T-09, T-10, T-31 | PASS (automated and T-31 on the public site) |
| AC-09 | Contrast at least 4.5:1 | T-11 | PASS (min 5.93) |
| AC-10 | Privacy text, no forms, no phone/e-mail | T-08, T-13, T-17 | PASS |
| AC-11 | Works with storage blocked, no JS errors | T-12, T-16 | PASS |
| AC-12 | Reduced motion respected | T-14 | PASS |
| AC-13 | Navigation on every page, current page marked | T-01 | PASS |
| AC-14 | UTF-8, Kazakh letters, HTTPS | T-15, T-33, T-34, T-28 | PASS (local and public site, including a real iPhone in T-28) |
| AC-15 | Site under 100 KB | T-18 | PASS (see T-18) |
| AC-16 | Works in Chrome/Edge and Safari | T-BROWSER, T-29, T-30, T-32 | Chromium and Chrome PASS; Safari PASS in T-29 and T-30; automated WebKit run NOT RUN |
| AC-17 | Accessible names for language/theme buttons | T-09, T-12 | PASS |
| AC-18 | Own 404 page, status 404, link home, noindex | T-22, T-32 | PASS (local server and public site) |
| AC-19 | Sliding underline, page fade, cursor glow; off with reduced motion | T-19, T-20 | PASS |
| AC-20 | Cards in a grid on desktop, one column on phones | T-20 | PASS |
| AC-21 | Header steady and compact, no English flash, saved theme before paint | T-21, T-23 | PASS |
| AC-22 | HTTPS redirect and security headers | T-24, T-25, T-33, T-36 | File PASS; public site PASS by hand (T-33, T-36); automated T-25 NOT RUN |
| AC-23 | Language alternates (`hreflang`) with absolute URLs | T-26, T-38 | PASS |
| AC-24 | Checker markers: lang buttons set html lang; 8 data-section blocks | T-27, T-40 | PASS (local files and public site) |

## Manual user testing

| ID | Test | Who | Result |
|---|---|---|---|
| T-28 | Open the public site on a real phone; read the Kazakh version; check that ә ғ қ ң ө ұ ү һ і render with no boxes or substituted glyphs | Author; 29 Nov 2026; iPhone | PASS: all Kazakh letters displayed correctly |
| T-29 | User test: a second person (not the author) is asked, without help, to (a) switch the site to Kazakh, (b) find the education page, (c) open the GitHub link, (d) say what the site does not collect. Record time, errors and comments | A colleague of the author from work; 29 Nov 2026; MacBook, Safari; public site, opened in English | PASS, 4 of 4 tasks, no help needed, no errors. (a) about 1.5 s, comment: the language buttons are "immediately visible"; (b) about 1 s; (c) 4–5 s; (d) answered by reading the privacy text: "This website collects no personal data and uses no cookies, analytics or forms." (about 7 s). No defects found |
| T-30 | Open the public site in Safari; switch languages, use the navigation and open links | Author's colleague during T-29; 29 Nov 2026; MacBook, Safari | PASS for language switching, navigation and the external link (done in T-29); a separate click-through of every page was not recorded |
| T-31 | Keyboard-only pass: check the focus order, the visible focus and the skip link; operate a language button and a menu link with Enter | AI assistant, keyboard events only, in Chrome on the author's computer, public site, 29 Nov 2026 | PASS: the first Tab shows "Skip to content"; order is skip link, name, five menu items, Қазақша, Русский, English, Dark theme, then the content; a 3 px focus outline on every item; Enter on Қазақша switched the page to Kazakh; Enter on the Education menu item opened about.html?lang=kk |

### Checks on the deployed site

Public address: https://ak3zh.freedev.app (InfinityFree, free subdomain). Site uploaded on 27 Nov 2026; pages with `hreflang` uploaded on 29 Nov 2026. Checks made by the author in Google Chrome on macOS: pages opened in the browser, and scripted requests from the page itself (`fetch`) to read status codes and response headers.

| ID | Check | Result |
|---|---|---|
| T-32 | All pages and assets through the public URL: `/` shows our home page (not the host's placeholder `index2.html`); five pages, `404.html`, CSS and JS answer 200; an unknown address answers 404 with our error page in the chosen language | PASS (27 and 29 Nov 2026). The automated run against the public URL is NOT RUN (see T-25 note) |
| T-33 | The address starts with https and the certificate is valid; `http://ak3zh.freedev.app/contact.html` redirects to `https://` | PASS |
| T-34 | Every page opens in each language: all `data-i18n` elements filled, no raw keys, `lang` attribute matches; Kazakh letters rendered (checked on home, education, interests and contact in Kazakh, education in Russian, interests in English) | PASS |
| T-35 | No file from the repository other than the site files (`site/`, now `src/`) is reachable: `build.js`, `README.md`, `AGENTS.md`, `translations.js`, `tests/`, `docs/` answer 404; `.htaccess` cannot be read; folders such as `/js/` and `/css/` answer 403 (no file listing) | PASS |
| T-36 | Security headers on every response: CSP with `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, UTF-8 content type | PASS (the host allows `mod_headers`; no 500 error) |
| T-37 | Host-injected content: the page loads only `/js/early.js`, `/js/translations.js`, `/js/app.js`; no iframes, banners or ads; no errors in the browser console | PASS |
| T-38 | `hreflang` links present on the public pages (4 per page) | PASS (29 Nov 2026) |
| T-39 | Caching: the host lets browsers keep files for 30 days, so a changed page did not show for a returning visitor (defect found on 29 Nov 2026). Fix: pages are now sent with `Cache-Control: no-cache`, and CSS and JS are linked with a content hash (`?v=...`); checked on the public site after the fix | PASS (29 Nov 2026) |
| T-40 | Checker markers on the public site (30 Nov 2026, after the six pages were uploaded again): each of the five pages has the three `data-testid` language buttons; `data-section` blocks intro (home), education and subjects (education), projects (projects), activities and plans (interests), contact and privacy (contact); pressing `lang-ru` on the contact page set `<html lang>` to `ru` | PASS (30 Nov 2026) |

Screenshots of the public site: `docs/evidence/live_about_kk.jpg`, `docs/evidence/live_index_en.jpg`, `docs/evidence/live_projects_ru.jpg`.

## Defects and corrections

Defects found by the tests, the review, the author or the deployment, and how each was corrected. Review findings R-01 to R-05 are in `docs/05_ai_review.md`.

| ID | Defect | Found by | Correction | Evidence |
|---|---|---|---|---|
| DF-01 | Test selectors `nav a[href="index.html"]` failed because the script appends `?lang=` to internal links | T-01, T-02 while writing the suite | Selectors match the start of the attribute | T-01, T-02 pass |
| DF-02 | The caption in the dark panel on the home page stayed "Akezhan Bekov" in every language | Screenshot review | `data-i18n="site.name"` added | T-05, T-17 |
| DF-03 | Wrong Kazakh words (the word for a colour theme meant "topic"; "live demo"; "completed subjects"; two subject descriptions) and one awkward Russian sentence | Full re-check (`ai/exchange-04.md`) | 15 replacements in `translations.js` | T-05; author's reading |
| DF-04 | The theme button's name ("Switch theme") contradicted its pressed state for screen readers | Re-check after R-03 | Renamed "Dark theme" in three languages | T-09, T-12 |
| DF-05 | The long Kazakh menu pushed the language buttons onto a second line at 1280 px | Screenshot review | Header rebuilt (later one quiet row) with matching focus order | T-10, T-23 |
| DF-06 | Header jumped on every page change (English flash, animated buttons, late dark theme, scrollbar width) | Author, in his browser (P1) | `early.js` before the first paint, no transitions until settled, stable scrollbar space | T-21, T-23 (removing the fix makes T-23 fail) |
| DF-07 | Cursor glow hidden by a later background change; the old test only checked CSS values and still passed | Author (P2) | Body made its own stacking context; T-19 now compares screen pixels | T-19 |
| DF-08 | The new absolute `hreflang` links were reported by T-13 as external resources | T-13 after adding R-04 | T-13 ignores `rel="alternate"` links (they are not loaded); new T-26 checks the links | T-13, T-26 (mutation: deleting a link fails T-26) |
| DF-09 | A removed sentence still showed on the public site: the host lets browsers cache pages, CSS and JS for 30 days | Author, on the public site (T-39) | `Cache-Control: no-cache` for pages in `.htaccess`; CSS and JS linked with a content hash | T-39, T-24 |
| DF-10 | The pages had no markers for the course checking script (`data-testid` on the language buttons, `data-section` on the blocks) | Reading the TSIS #01 Submission Guide (30 Nov 2026) | Markers added in `build.js`; six pages rebuilt and uploaded again | T-27, T-40 |

## HTTPS, input validation, secrets, authentication, failure handling, backup

Scope: the static site in `src/`. Method: code reading, automated tests T-07, T-12, T-13, mutation checks (deliberately breaking the site to confirm the tests notice) and a manual checklist.

### Threat model

Assets: the author's reputation and accounts (GitHub, hosting), visitors' privacy. Entry points: URL query (`?lang=`), browser storage values, third-party links, the hosting account, the Git repository. No authentication, no forms, no server code, so no login attack surface.

| # | Threat | Control | Status |
|---|---|---|---|
| S-1 | Script injection through `?lang=` or stored values | Value checked against the list `kk/ru/en` before use; all text set with `textContent`; CSP forbids inline script | Verified by T-04, T-13 |
| S-2 | Third-party code or tracking | CSP `default-src 'self'`; no external scripts, fonts, images or analytics | Verified by T-13; on the public site the host injects nothing (T-37, 27 Nov 2026) |
| S-3 | Reverse-tabnabbing from external links | `rel="noopener noreferrer"` on every external link | Verified by T-07 (mutation test removed one `rel` and the test failed) |
| S-4 | Clickjacking | `frame-ancestors 'none'` and `X-Frame-Options: DENY` sent by the server (`src/.htaccess`); a meta CSP cannot do this | File checked by T-24; both headers present on the public site (T-36) |
| S-5 | Transport security | HTTPS on the public URL; certificate provided by the host; `.htaccess` redirects every http request to https (rule from the host's own guide, with loop protection behind a proxy) | T-24 (file); on the public site http redirects to https (T-33) |
| S-6 | Secrets in the repository | No keys, passwords or tokens exist in the project; `.gitignore` excludes local files; final search before every push | Verified by search, see below |
| S-7 | Account compromise (hosting, GitHub) | Author creates accounts and types passwords himself; strong unique passwords and 2FA recommended; no credentials in the submission | Author's action |
| S-8 | Loss of the source | Full source in Git, a release tag and a zip archive of the tagged commit | Done at release |
| S-9 | Failure of browser storage or JavaScript | Storage calls wrapped in try/catch; English text is in the HTML | Verified by T-12, T-16 |
| S-10 | Hosting provider interstitial or injected content | Unknown until deployed | Recorded as a limitation after deployment |
| S-11 | Style injection through the motion code | Mouse position and menu-underline values go into a constructed style sheet (`adoptedStyleSheets`) built from numbers only; no style attributes, so the strict CSP stays without `'unsafe-inline'` | T-19, T-20 check that no element gets a style attribute |
| S-12 | Wrong addresses revealing server pages | Own 404 page with `noindex`; server listing of folders is not relied on (only public files exist) | T-22 |

### HTTPS

The public site is served only over HTTPS on `ak3zh.freedev.app` with the host's certificate; `.htaccess` redirects every `http://` request to `https://` (T-33, T-24); the pages load no `http://` assets (T-13, T-27). The only other public URLs used are GitHub (`github.com/ak3zh`, the repository) and the Smart Campus demo on `bolt.host`; all are HTTPS.

### Input validation

The site has no input fields. The only external input is the `lang` query parameter, validated against a whitelist (S-1).

### Secrets

Command run on the repository before publishing: `grep -rniE "password|passwd|secret|token|api[_-]?key|BEGIN (RSA|PRIVATE)" .` The result is recorded in docs/04_testing.md section 5.

- Secret scan of the repository outside `docs/`: no matches for `password|passwd|secret|token|api key|private key` (run 2026-11-29). The word appears in documents only as part of the text of the risk assessment.
- External requests: none (T-13). Forms: none (T-08).

### Authentication

The site has no login, no accounts and no test credentials (`"has_auth": false` in `submission.json`). The author signs in to GitHub and InfinityFree himself; no password, token or hosting detail is stored in the repository, its history or the screenshots.

### Failure handling

- Storage blocked: pages still work (T-12).
- JavaScript off: English text is shown; navigation links work.
- Missing translation key: falls back to English (`t()` function).

### Backup

The full source is in this Git repository with the release tag `v1.0`; the files on the host can be rebuilt from `src/` at any time (`node build.js`, then upload `src/`). A zip of the tagged commit can be downloaded from the GitHub release page.

### Residual risks

The host allows `mod_headers` (headers seen on the public site, T-36), but the free host also adds its own cookie check page on a first visit, which we do not control; repository files outside `src/` are not on the host (T-35); `early.js` reads only the saved theme from storage, inside try/catch; dependence on the free host's availability and policies; translations not yet reviewed by a second native speaker.

### Test limitations

The suite checks structure, behaviour, contrast, layout overflow and encoding. It does not judge translation quality, visual taste or real-device rendering; those are covered by the author's review and by T-28 and T-29.
