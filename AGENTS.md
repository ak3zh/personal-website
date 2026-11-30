# Agent instructions

## Scope

A static, three-language (kk, ru, en) personal website for Akezhan Bekov, deployed as plain files to free hosting (InfinityFree, https://ak3zh.freedev.app). The author is a student; the site must stay small and understandable. In scope: five pages (home, education, projects, interests and plans, contact with privacy), the error page, the language switcher, the theme, tests and documents. Out of scope: forms, login, analytics, cookies, databases, photos, paid services.

Where things are:
- `translations.js`: the only source of text (copied to `src/js/` by the generator).
- `build.js`: generates `src/*.html` and `src/.htaccess`; edit pages here, not in `src/`.
- `src/css/style.css`, `src/js/app.js`, `src/js/early.js`: styles and behaviour.
- `tests/run-tests.js`: automated checks. `docs/`: requirements, design, testing, review, deployment.

## Commands

```
node build.js                                   # rebuild the pages after any change to texts or layout
node tests/run-tests.js                         # run all checks on the local files (Playwright, Chromium)
CHROMIUM_ONLY=1 node tests/run-tests.js         # skip the WebKit compatibility run
BASE=https://ak3zh.freedev.app/ node tests/run-tests.js   # run against the public site
grep -rniE "password|passwd|secret|token|api[_-]?key|BEGIN (RSA|PRIVATE)" --exclude-dir=docs .   # secret scan before every push
```

## Conventions

Hard rules:
1. **No private data.** Never add phone numbers, e-mail addresses, home address, grades, documents, photos or names of other people. The student ID is used only where the course requires it (repository name, `submission.json`, submission files), never on the site. Do not copy demo accounts or passwords from other repositories.
2. **No secrets.** No passwords, tokens, FTP details or keys in any file, commit message or screenshot.
3. **No external requests.** No CDN, web fonts, analytics, trackers or third-party scripts. The Content-Security-Policy is `default-src 'self'`. Every URL used must be HTTPS.
4. **No inline code.** No inline `<script>`, `style=` attributes or `on*=` handlers. Insert text with `textContent`, never `innerHTML`. Never write `style` attributes from JavaScript: numbers go into the constructed style sheet in `app.js` (`setVars`).
5. **Three languages stay in sync.** Every key in `translations.js` needs non-empty `en`, `ru` and `kk` text. Keep the author's name in Russian spelling in Kazakh. GitHub is the only contact or social link; do not add other accounts, and do not name AI tools on the site.
6. **Keep the checker markers.** The language buttons keep `data-testid="lang-kk"`, `"lang-ru"`, `"lang-en"`; the content blocks keep `data-section` (intro, education, subjects, activities, projects, plans, contact, privacy).
7. **Do not invent facts.** Add no achievements, grades, employers or project claims the author did not state.
8. **Do not touch other repositories.** In particular `ak3zh/connecta-crm` is read-only: never push, commit or edit there.
9. **No new dependencies.** The site has none. Development tools (Playwright, Mermaid CLI) stay out of `src/`.
10. **Respect licences.** The Cruip template is GPL-3.0 and is inspiration only: do not copy its code or assets. Record anything reused in `LICENSES.md`.

Workflow and style:
- Edit the sources, run `node build.js`, commit the generated files in `src/` together with the source.
- Small commits with a message that says what changed and why. Keep `docs/`, `docs/requirements.csv` and `docs/tests.csv` in step with the code (IDs: FR-, NFR-, US-, AC-, T-, R-).
- Remove unused code, placeholders and commented-out code.
- Semantic HTML, one `h1` per page, landmarks, visible focus, contrast of at least 4.5:1, no horizontal scrolling from 320 px.
- Every animation stops under `prefers-reduced-motion: reduce`; the site must work without JavaScript; nothing in the header may animate when a page opens (T-23).
- Plain, short sentences in the texts.

## Acceptance criteria

A change is done when:
- `node tests/run-tests.js` reports 0 failed; checks that cannot run show as NOT RUN, never as passed.
- The acceptance criteria AC-01 to AC-24 in `docs/requirements.csv` still hold; each is covered by at least one test in `docs/tests.csv`.
- The checker markers are present (T-27) and every page passes in all three languages at 375 px and 1280 px.
- The secret scan finds nothing; no private data has been added.
- After an upload, the public site is checked over HTTPS (`docs/04_testing.md`, checks on the deployed site).

- Public repository: no secrets or private data.
- All hosting platforms, URLs and assets use HTTPS.
