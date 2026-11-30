# AI workflow and agentic review

## Context given to the agent

Tool: Claude (Anthropic), agent workspace in the Claude app, built on Claude Code, with file, shell, browser and Playwright tools. Models as shown in the app: `claude-sonnet-5-5` for the work up to 27 November 2026, `claude-opus-5-5` from the deployment on. The author directed the work, supplied all personal facts and decisions, and reviewed the results. The exchanges with exact prompts and responses are in `ai/exchange-01.md` to `ai/exchange-07.md` and in `submission/03_AI_Evidence.pdf`.

- A short summary of the course task (requirements, deadlines, eight assessed tasks, package format) was kept at the start of every continuation of the session.
- Standing constraints were kept as explicit rules: do not touch the CRM repository; do not publish teammates' names or demo passwords; show GitHub as the only account and no AI tool names on the site; keep the Russian spelling of the name; never type passwords; ask before publishing.
- The content was limited to facts the author gave; the one exception (plans) was labelled as drafted at his request.
- Source material for design: the Cruip template page (read for look only).
- Tests and the traceability table were used as the "memory" of what the site must do.
- The course documents given to the agent: the TSIS #01 brief (`Lesson 14 - Software Engineering - TSIS 01.pdf`), and on 30 November 2026 the TSIS #01 Submission Guide with the course template `tsis01-template.zip`.
- Rules for agents are also written in `AGENTS.md` in this repository.

## Review findings

**Reviewer:** Claude (Anthropic model `claude-sonnet-5-5`, Claude Code environment), in a separate review pass over the finished files `site/*.html`, `site/css/style.css`, `site/js/app.js`, `build.js`, `tests/run-tests.js` (the folder `site/` was renamed `src/` on 30 November 2026). The files were read against these criteria: accessibility, security, compatibility, maintainability and privacy; each finding names the file, the failure scenario and a fix. The same assistant wrote the code, so the review is not independent; this is a limitation. The decisions below are proposed with evidence and must be confirmed by the author.

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | The language buttons are named only by the letters "KK", "RU", "EN"; a screen reader reads them as letters. Give each an accessible name in its own language. | accepted | Real accessibility gap (WCAG 4.1.2 / 2.5.3). | `build.js`: `aria-label="Қазақша"`, `"Русский"`, `"English"`; test T-09 checks the three names; a mutation that removed one name made T-09 fail. |
| R-02 | `color-mix()` in the header: a browser without it drops the whole `background` declaration, so the header becomes transparent over the text. Add a plain fallback colour first. | accepted | Correct CSS cascade behaviour. | `src/css/style.css`: `background: var(--surface);` before the `color-mix()` line; T-09 checks a non-transparent header in Chromium (a browser without `color-mix()` was not available, so the fallback itself was not run). |
| R-03 | The theme button changes the page but does not expose its state. Add `aria-pressed` and update it on click and on load. | accepted | Screen-reader users must hear whether the dark theme is on. | `build.js` (`aria-pressed="false"`), `src/js/app.js` (`syncThemeButton()`); T-12 fails if `aria-pressed` does not change after a click. |
| R-04 | Add `<link rel="alternate" hreflang="kk\|ru\|en">` to every page so that search engines know the language versions. | corrected | Right idea, but `hreflang` needs absolute URLs and the public address was not known yet; added after deployment with the real HTTPS address, `?lang=` URLs and `x-default`, none on the error page; a `canonical` link was left out because it would contradict the alternates. | `build.js` (constant `SITE`); commits "Add hreflang language links to the generator" (e17f66e) and "Test hreflang links (T-26)" (07575cc); T-26 (deleting one link makes it fail); T-38 on the public site. |
| R-05 | Add a contact form with e-mail sending, and basic analytics to see visits. | rejected | Conflicts with NFR-04, NFR-05 and decision DD-4: a form needs server code, validation and spam protection and stores personal data; analytics need cookies or third-party scripts and break the CSP and the privacy statement. GitHub is the agreed contact method. | T-08 (no forms), T-13 (no external requests), privacy text on `src/contact.html`. |

Summary: 3 accepted (R-01, R-02, R-03), 1 corrected (R-04), 1 rejected (R-05).

### Additional observations (not counted above)

- Flash of English text before the script applies Kazakh or Russian: at first **kept as a documented limitation** (DD-1); later fixed without inline code by `early.js` (see P1).
- Re-check after R-03: the button label "Switch light/dark theme" did not match the `aria-pressed` state (pressed what?). The label was changed to "Dark theme" / "Тёмная тема" / "Қараңғы режим", so "pressed" means the dark theme is on.
- Re-check of the layout: at 1280 px the long Kazakh navigation pushed the language buttons onto a second line under the name. The header was then given two fixed rows; in iteration 3 it was replaced by one row (P4), and the HTML order still matches the visual order, so keyboard focus follows it.
- The `translateX(-1.1rem)` centring of the caption in the dark panel is fragile: left as is because it is cosmetic and visually checked.

Problems found later by the author in his own browser, and other defects, are listed in `docs/04_testing.md` (Defects and corrections, DF-01 to DF-10).

## Exchange log (summary of all recorded exchanges)

**Limitation.** The conversation was long and was compacted several times. The author's prompts below are quoted exactly. For the seven exchanges in `ai/`, the assistant's visible replies are quoted in full where they were kept; where a reply was not kept word for word, the exchange file says so and lists the tool actions instead. Two personal details that I decided not to publish are replaced in the quotes by a note in square brackets marked «скрыто» (hidden).

#### 1. Planning (understand the task)

- **Author's prompt (exact):** `@Lesson_14_-_Software_Engineering_-_TSIS_01.pdf что тут надо делать`
- **Assistant reply:** an explanation in Russian of the task, the eight assessed parts, the package files and the questions needed to start. Full reply: from chat.
- **Result:** list of required decisions (major, school, subjects, contact, projects, interests, plans).
- **Author's evaluation:** to be written by the author.

#### 2. Content questions

- **Author's prompts (exact):** `Information systems, школа SITE, пройденные предметы computer networks, Basics of Information Systems, Fundamentals of Business for Information Systems, Cybersecurity Management, Soft skills in English`; then answers to the assistant's questions: high school `Гимназия №68, Алматы`; contact `GitHub`; `Без фото, минимализм`; projects `Smart Campus, Warehouse Inventory Tracker, CRM систему с другого предмета`; link `https://github.com/ak3zh/connecta-crm`; interests `программирование, спорт, музыка, автомобильный спорт, автомобили`; achievements `нет`; plans `придумай сам`; name `оставь как на русском`; to the question whether two more personal details could be mentioned on the site: `нет`.
- **Assistant reply:** questions, then a content plan. Full reply: from chat.
- **Result:** content inventory (now `docs/02_content_privacy.md`). Plans were flagged as drafted by the assistant.

#### 3. Implementation (first usable site)

- **Prompt:** the author's decisions above, with the instruction to build and publish an original trilingual site.
- **Assistant action:** wrote `translations.js` (en/ru/kk), `build.js`, five pages, `style.css`, `app.js`; checked screenshots in three languages on desktop and mobile.
- **Result:** the first usable version (iteration 1). The exact first output was overwritten by later edits; the repository history (once published) starts from the first commit that contains it. Author's evaluation: to be written.

#### 4. Design change

- **Author's prompt (exact):** `используй этот дизайн на сайте https://github.com/cruip/tailwind-landing-page-template`
- **Assistant action:** read the template's page; found it is Next.js/Tailwind and GPL-3.0; recreated only the look in original CSS and credited it; warned about similarity risk.
- **Result:** `site/css/style.css`; credit text on the Contact page; decision DD-2 and licence table (now `docs/03_design.md` and `LICENSES.md`).
- **Author's evaluation:** to be written.

#### 5. Testing

- **Prompt (author's standing task):** the TSIS requirement for at least 12 tests with a traceability table.
- **Assistant action:** wrote `tests/run-tests.js` (16 checks first, 18 after adding content and page-weight checks); ran it; made a mutated copy of the site (emptied Kazakh key, removed CSP, low contrast, disabled reduced-motion rule, removed `rel`) and confirmed the suite fails on exactly those.
- **Result:** `docs/04_testing.md`; local run 18 passed, 0 failed, 1 not run (WebKit).

#### 6. Debugging

- **Problems found while testing:** (a) selectors `nav a[href="index.html"]` failed because the script appends `?lang=`; fixed by matching the start of the attribute; (b) the caption in the dark panel was always "Akezhan Bekov" in every language; fixed with `data-i18n="site.name"`; (c) a messy leftover block in test T-15 was rewritten.
- **Evidence:** tests T-01, T-02, T-15 pass after the fixes.

#### 7. Refactoring and review

- **Assistant action:** read the final files against accessibility, security, compatibility, maintainability and privacy criteria; five findings (see `docs/05_ai_review.md`): 3 accepted (R-01 to R-03), 1 corrected (R-04), 1 rejected (R-05). `build.js` now also copies `translations.js` into `site/js/` so there is one source.
- **Evidence:** diff of `build.js`, `style.css`, `app.js`; tests T-09 and T-12 extended; mutation check failed T-09 as expected.

#### 8. Re-check of everything

- **Author's prompt (exact):** `перепроверь все`
- **Assistant action:** re-read all 79 keys in three languages, the documents, the repository and the screenshots; re-ran the tests and the mutation check.
- **Found and fixed:** Kazakh wording (the word for a UI theme, "live demo", "completed subjects", two subject descriptions, the major phrase); the theme button's name contradicted its pressed state; on desktop the Kazakh navigation pushed the language buttons under the name, so the header was reorganised into two rows with matching focus order; the CRM repository turned out to be private (link removed earlier); personal details the author did not want named were removed from the public documents; the requirement IDs were put in order.
- **Evidence:** tests 18 passed, 0 failed, 2 not run; mutation check 6 of 6 faults detected; new screenshots.
- **Author's evaluation:** to be written.

#### 9. Cursor glow

- **Author's prompt (exact):** `а можно ли сделать чтоб на сайте за мышкой следовала подсвечивающаяся область на фоне, как это называется?`
- **Assistant reply:** named the effect (cursor spotlight / cursor glow), added it: a radial gradient on a fixed background layer, position from `pointermove` via `requestAnimationFrame`, values in a constructed style sheet (CSP stays strict), off on touch screens and with reduced motion. Test T-19 added.
- **Follow-up prompt (exact):** `там не работает этот эффект который ты делал` → the copy in the author's Downloads folder was stale; recopied and verified by checksum.

#### 10. Motion and grid layout

- **Author's prompt (exact):** `мне надо чтоб была плавная анимация когда я навожусь и переключаю между разделами и как то еало блоки с текстом расставиьть не сверху вниз, а в сетку`
- **Assistant action:** sliding menu highlight, fade-out before navigation and staggered rise-in of blocks, hover lift on cards and buttons, text fade after a language change; cards in a 3/2/1-column grid. Test T-20 added; T-03 updated to wait for the delayed navigation.

#### 11. Debugging the header jumps

- **Author's prompts (exact):** `при переключении вкладок шапка дергается`, then `шапка дергается при переключении разделов, пропал эффект обводки за мышкой`
- **Assistant action:** measured which header elements animate on page load (language button, theme colours, menu highlight), found the light-to-dark flash and the English flash, and found that its own earlier CSS change had hidden the glow. Fixes and the new pixel-based test are described in `docs/05_ai_review.md` (P1, P2). Tests T-21 and T-23 added.

#### 12. Error page

- **Author's prompt (exact):** `пока сделай это` (about the suggestion to add an own 404 page)
- **Assistant action:** `404.html` in three languages with root-relative links, `ErrorDocument` rule, test T-22 with a small local server that behaves like the host.

#### 13. Minimalist header

- **Author's prompt (exact):** `дизайн шапки надо поменять, более минималистчино, без аватарки`
- **Assistant action:** removed the logo badge and the floating card; one row with a sliding underline; the subtitle moved to the footer; phones get a single sideways-scrolling menu row.

#### 14. Server rules and publishing the changes

- **Author's prompt (exact):** `делай тогда` (about adding `.htaccess` and pushing the changes to GitHub)
- **Assistant action:** `.htaccess` with forced HTTPS (rule from the host's guide), security headers, UTF-8; test T-24 (file) and T-25 (public site, after deployment); documents updated.

From entry 9 on, the assistant's complete replies are kept in the session record and can be copied into `03_AI_Evidence.pdf` word for word.

#### 15. Deployment

- **Author's prompts (exact):** `я зарегистрировался на хостинге`, `вошел`; answer to the question whether to create the free hosting account with the address `ak3zh.freedev.app`: `Да, создай`; after passing the host's robot check himself: `готово`
- **Model for entries 15 and 16:** `claude-opus-5-5` (as shown in the session settings).
- **Assistant action:** created the free InfinityFree hosting account in the author's browser (the author signed in and passed the robot check himself; nothing was bought), uploaded the contents of `site/` as a zip through the host's File Manager into `htdocs`, then checked the public site: pages and languages, Kazakh letters, error page, http to https redirect, security headers, unreachable repository files, injected content.
- **Problem found:** the automated suite cannot run against the public address from the development environment (no network route; and the host shows a cookie check page to first-time visitors, so plain HTTP clients do not see the real page). The checks were done by hand in Chrome instead and are recorded as T-32 to T-37; T-25 stays NOT RUN.
- **Evidence:** `docs/04_testing.md` section 3; screenshots `docs/evidence/live_*.jpg`.

#### 16. Language links, release and report

- **Author's prompt (exact):** `сделай` (reply to the assistant's plan: add `hreflang` and re-upload, tag v1.0, update the documents, build the submission files)
- **Assistant action:** added four `hreflang` links per page (finding R-04), excluded them from the "no external resources" check in T-13 (they are not loaded), added test T-26 and confirmed by a mutation that it fails when a link is missing; uploaded the five changed pages; updated the requirements, testing, security and code review documents; created release v1.0; prepared the report, the AI evidence file, the demo file and the presentation.
- **Evidence:** local run 25 passed, 0 failed, 2 not run (WebKit, T-25); T-38 on the public site.

#### 17. Removing a sentence, and a caching defect

- **Author's prompt (exact):** `убери эту надпись` (about "Demos use fictional data only." on the Projects page)
- **Assistant action:** removed the sentence in all three languages and uploaded the page and the dictionary. The public page still showed the old text: the host lets browsers cache pages, CSS and JS for 30 days. Fix: `Cache-Control: no-cache` for pages in `.htaccess`, and CSS/JS links with a content hash generated by `build.js`; T-24 checks the new rule; the test hooks that delay `app.js` now match the versioned address.
- **Evidence:** public site after the fix: pages answer `no-cache`, scripts load as `app.js?v=...`, the sentence is gone; check T-39.

#### 18. Restructuring to the Submission Guide

- **Author's prompt (exact):** the TSIS #01 Submission Guide, the course template and the TSIS brief attached, with a screenshot of the TSIS assignment in Teams.
- **Assistant action:** see `ai/exchange-07.md`: repository renamed to `tsis01-24B030289`, site moved to `src/`, checker markers added (FR-15, T-27, T-40), documents renamed and merged into the required files, CSV files, AI exchanges, `submission.json`, release `v1.0` moved to the final commit.
