# Deployment and launch

## Hosting platforms (all must use HTTPS)

| Platform | Used for | Address | HTTPS |
|---|---|---|---|
| InfinityFree (free plan, free subdomain) | Hosting the static site from `src/` | https://ak3zh.freedev.app | Yes: certificate from the host; `http://` redirects to `https://` (T-33) |
| GitHub | Source code, history, release `v1.0` | https://github.com/ak3zh/tsis01-24B030289 | Yes |
| Claude app (Anthropic) | Vibe-coding platform: agent workspace with file, shell and browser tools | Private sessions, not public (see `submission/02_Source.txt`) | Yes |

Nothing was bought: the hosting account, the subdomain and the GitHub repository are free, and no paid plan was used on any platform.

### How the site was deployed

1. Created a free InfinityFree account and the free subdomain **ak3zh.freedev.app** (27 November 2026). The author signed in and passed the host's robot check himself.
2. Uploaded the site files (five pages, `404.html`, the hidden `.htaccess`, `css/`, `js/`, `assets/`) to `htdocs` through the InfinityFree File Manager ("Upload and extract archive").
3. Opened the HTTPS address and checked the public site (see below).
4. 29 November 2026: uploaded the pages with `hreflang` links (finding R-04) and, after a caching defect (DF-09), the pages, the dictionary and `.htaccess` with `Cache-Control: no-cache` for pages and hashed CSS/JS links.
5. 30 November 2026: uploaded the six pages again with the markers for the course checking script (FR-15) and checked them on the public site (T-40).
6. Tagged the final commit as `v1.0` on GitHub.

To deploy again: run `node build.js`, then upload the contents of `src/` (including `.htaccess`) to `htdocs`.

## Public URL

https://ak3zh.freedev.app

Pages: `index.html` (home), `about.html` (education and subjects), `projects.html`, `interests.html` (interests and plans), `contact.html` (contact, privacy, credits), and `404.html` for unknown addresses. A language can be linked directly with `?lang=kk`, `?lang=ru` or `?lang=en`.

## Release tag

`v1.0`, on the final commit of this repository (the full 40-character SHA, `git rev-parse v1.0`, is given in the submission form). The files in `src/` at that commit are the files on the public site.

History: a first `v1.0` release was created on 29 November 2026 on commit `b009bce`. On 30 November 2026 the repository was restructured to the TSIS #01 Submission Guide, so that release was deleted and `v1.0` was created again on the new final commit, because only the tagged commit is graded.

## Launch date

27 November 2026: site online at the public URL. 29 November 2026: language links, caching fix, first release. 30 November 2026: checker markers and final release `v1.0`.

## Screenshots

Taken from the public site in Google Chrome on macOS:

- `docs/evidence/live_about_kk.jpg`: Education page in Kazakh (https://ak3zh.freedev.app/about.html?lang=kk), 27 November 2026.
- `docs/evidence/live_index_en.jpg`: Home page in English, dark theme, 27 November 2026.
- `docs/evidence/live_projects_ru.jpg`: Projects page in Russian, 29 November 2026.

Phone and desktop layout from the same files before upload (Chromium, 375 px and 1280 px): `docs/evidence/mobile_index_kk.png`, `mobile_projects_en.png`, `mobile_contact_ru_dark.png`, `desktop_index_kk.png`, `desktop_projects_en.png`, `desktop_interests_en_dark.png`.

## Checks on hosted site

Checked in Google Chrome on macOS by opening the pages and by reading status codes and response headers from the page itself. Full table with results: `docs/04_testing.md`, "Checks on the deployed site" (T-32 to T-40).

- Every page answers 200; the root shows our home page, not the host's placeholder; an unknown address shows our own 404 page in the chosen language (T-32).
- `http://` redirects to `https://`; the certificate is valid (T-33).
- All five pages open in Kazakh, Russian and English with every text filled; Kazakh letters render (T-34), also on a real iPhone (T-28).
- `.htaccess` and repository files outside the site cannot be read; folders give 403, not a file list (T-35).
- Security headers arrive on every response (T-36); the host injects no scripts, banners or ads, and the browser console shows no errors (T-37).
- Four `hreflang` links on every content page (T-38); pages sent with `Cache-Control: no-cache` and CSS/JS loaded with a content hash (T-39).
- Checker markers: `data-testid` language buttons on every page set `<html lang>`; all eight `data-section` blocks present (T-40, 30 November 2026).
- Navigation links, the GitHub link and the Smart Campus demo and code links open.
- Manual tests on the public site: a colleague completed all four tasks of the user test without help in Safari (T-29); the keyboard-only test passed (T-31).

## Hosting limitations

- On the first visit InfinityFree may show its own short browser check and add `?i=1` to the address. Plain HTTP clients (scripts, the automated test run) do not get past it, which is why the automated public-URL run T-25 is recorded as NOT RUN and the public checks were made in a browser.
- Free hosting has no uptime guarantee and limits daily traffic; inactive free accounts can be suspended.
- The host tells browsers to keep files for 30 days; without the fix in T-39 a returning visitor would see an old version after an update. A visitor whose browser cached a page before that fix may still need one reload.
- A new free subdomain can take up to 72 hours to be reachable everywhere because of DNS caching.
- There is no server-side code; anything that needs it (forms, login) is out of scope by design (NFR-04, NFR-05, finding R-05).
