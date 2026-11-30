# Content, privacy and ethics

## Content inventory (kk, ru, en)

Every item has a source and an owner. Classification: **public** (shown on the site), **private** (kept off the site), **omitted** (not used at all). All public texts exist in Kazakh, Russian and English in `translations.js` (keys shown); test T-05 fails if a key is missing or empty in any language.

| # | Content item | Keys | Source | Owner | Classification | Notes |
|---|---|---|---|---|---|---|
| 1 | Name: Akezhan Bekov (Russian spelling kept in Kazakh) | site.name, home.h1 | Author | Author | public | Author chose the spelling. |
| 2 | Short introduction | home.lead, home.studies | Written for the site from facts given by the author | Author | public | Needs the author's approval. |
| 3 | University KBTU, School SITE, major Information Systems | about.kbtu.* | Author | Author | public | |
| 4 | High school: Gymnasium No. 68, Almaty | about.school.* | Author | Author | public | School name only; no years, no class, no teachers. |
| 5 | Five completed subjects with one-line descriptions | subj.* | Subject names from the author; descriptions written for the site | Author | public | Descriptions are general; author must check them. No grades. |
| 6 | Project: Connecta CRM (team course project) | proj.crm.* | Team repository `github.com/ak3zh/connecta-crm` (not publicly reachable: returns 404 without sign-in); author's own role statement | Author and team | public (description only, **no link**) | Link removed because the repository is private. Teammate names and the demo passwords from that repository are **omitted**. The author must confirm the contribution sentence is true. |
| 7 | Project: Smart Campus Room Availability Checker | proj.sc.* | Author's own course work (Practice #12) | Author | public (links) | Links to the public demo (Bolt) and the public practice repository `ak3zh/smart-campus-practice12`; fictional data only. |
| 8 | Project: Warehouse Inventory Tracker | proj.wh.* | Author's own course work | Author | public (no link) | No public link. |
| 9 | Interests: programming, sport, music, motorsport, cars | interests.*, int.* | Author | Author | public | |
| 10 | Achievements | none | Author said there are none | Author | omitted | Section not shown instead of inventing one. |
| 11 | Plans | plans.* | **Drafted by the assistant at the author's request ("придумай сам")** | Author | public after approval | Must be read and approved or edited by the author before launch. |
| 12 | GitHub profile link `github.com/ak3zh` | contact.* | Author | Author | public | Only contact method. |
| 13 | Privacy statement | privacy.* | Written for the site | Author | public | |
| 14 | Credits: Cruip style inspiration, GPL-3.0, no code copied | credits.* | Cruip template page | Cruip | public | |
| 15 | Other personal or business accounts | none | Author | Author | omitted | Author decided that GitHub is the only account shown. |
| 16 | Names of AI tools used in development | none | Author | Author | omitted from the site | The honest AI-use record is in the report and `03_AI_Evidence.pdf`. |
| 17 | Teammates' names (CRM project) | none | CRM repository README | Teammates | omitted | No permission to publish personal information about other people. |
| 18 | Demo accounts and passwords from the CRM README | none | CRM repository README | Team | omitted | Never published. |
| 19 | Phone number, e-mail, home address, student ID, grades, transcripts, documents | none | n/a | Author | private / omitted | Not on the site and not in the repository. The student ID appears only where the course requires it: the repository name, `submission.json` and the submission files. |
| 20 | Photograph | none | Author | Author | omitted | Author chose a minimal site without photos, so no consent or image-rights question arises. |
| 21 | Navigation, button labels, language names, alt/aria texts, titles, meta descriptions | nav.*, a11y.*, theme.*, meta.* | Written for the site | Author | public | Translated in all three languages. Language buttons carry their own-language names. |
| 22 | Fonts | none | System fonts, Inter first in the stack only if installed | n/a | public | No font files are loaded or shipped. |
| 23 | Error page texts (page not found, explanation, link home) | nf.*, meta.notfound.* | Written for the site | Author | public | Three languages; the page is marked noindex. |

### Translation review

The English text is the source. Russian and Kazakh versions were written by the assistant and **must be read by the author** (a native Russian speaker with Kazakh knowledge): names of subjects and terms are checked for consistency, Kazakh letters are verified on the deployed site (T-15, T-28). Any correction goes into `translations.js` and the tests are re-run.

## Public / private / omitted

- **Public:** name (Russian spelling, also in Kazakh), short introduction, KBTU, SITE, Information Systems, high school name, five completed subjects with general descriptions, three course projects (a link only for Smart Campus, which is public), interests, plans, GitHub link, privacy statement, credits, navigation and accessibility texts (items 1–9, 11–14, 21–23).
- **Private (kept off the site and out of the repository's site files):** phone number, e-mail, home address, grades, transcripts, documents (item 19). The student ID appears only where the course requires it: the repository name `tsis01-24B030289`, `submission.json` and the submission files.
- **Omitted:** achievements (none to state), other personal or business accounts, names of AI tools on the site, teammates' names, demo accounts and passwords from the CRM repository, photographs (items 10, 15–18, 20).

## Permissions

- All personal facts come from the author, who decided what may be published; he refused two further personal details that were offered (`нет`), so they are not used.
- The CRM project is team work: only the author's own role is described, with no link (the repository is private) and no teammates' names or demo passwords. No permission from teammates is needed for that, because nothing about them is published.
- There are no photographs, so no consent or image rights are needed.
- The Cruip template (GPL-3.0) is used as visual inspiration only; no code, markup, images or fonts are copied, and it is credited on the Contact page (`LICENSES.md`).
- The Smart Campus demo and repository are the author's own public course work.

## Risk assessment: oversharing, copyright, false claims, bias, account security

Scale: Likelihood and Impact are Low / Medium / High. Residual is the level after the control.

| ID | Risk | L | I | Control | Residual | Evidence |
|---|---|---|---|---|---|---|
| RK-01 | **Oversharing**: private data (phone, address, grades, student ID, e-mail) appears on the site or in the repository. | M | H | Content inventory classifies each item; only GitHub is offered as contact; automated scan for phone/e-mail patterns; final grep of the repository before every push. | Low | T-17, inventory items 19 |
| RK-02 | **Third-party personal data**: teammates' names or demo passwords from the CRM project are published. | M | H | Omitted (inventory 17, 18); the CRM repository is private, so the site does not link to it. | Low | Inventory; grep of site files |
| RK-03 | **Copyright and licences**: the Cruip template (GPL-3.0) is copied, or fonts/images are reused without a licence. | M | H | No template code, no images, no font files are included; the stylesheet is original; credit shown on the site. | Low | LICENSES.md and docs/03_design.md; repository file list |
| RK-04 | **False or inflated claims**: wrong statement about the author's role in the CRM project, invented achievements, generated plans presented as facts. | M | M | Achievements left out; plans flagged as drafted at the author's request and approved by him; project descriptions are limited to what the repositories show; author reviews all texts. | Low after review | Inventory 6, 10, 11 |
| RK-05 | **Bias and language quality**: machine-written Kazakh/Russian text may be unnatural or wrong; Kazakh is treated as an afterthought. | M | M | Same keys in all three languages (test), Kazakh letters checked on the real site and on a phone, author reviews translations. | Medium until the author's review is done | T-05, T-15, T-28 |
| RK-06 | **Account security**: the hosting account, GitHub account or FTP details leak (passwords in the repo, in the report or in screenshots). | M | H | No credentials in any file; the author creates the accounts and types passwords himself; the submission contains no passwords; 2FA is advised on GitHub and hosting; screenshots are checked before inclusion. | Low | Security review |
| RK-07 | **Tracking by accident**: analytics, fonts or scripts from third parties are added by the host or by code. | L | M | No external requests (CSP `default-src 'self'`); privacy statement says no cookies. The hosting provider may add its own scripts or notices: checked on the deployed site and recorded. | Low | T-13, T-32 |
| RK-08 | **Malicious input**: crafted URL parameters inject script. | L | M | `?lang` is checked against a whitelist; text is inserted with `textContent`; CSP forbids inline script. | Low | T-04, T-13 |
| RK-09 | **Accessibility exclusion**: keyboard, screen-reader or low-vision users cannot use the site. | M | M | Semantic markup, contrast tests, keyboard test, accessible names (review finding R-01). | Low | T-09, T-10, T-11 |
| RK-10 | **Identical sites**: the site looks too much like the template or another student's site (both would fail). | M | H | Own content, own palette, own CSS, own structure and wording; the template is only an inspiration and is credited. | Medium: depends on the template's popularity | Design document |
| RK-11 | **Loss of work**: hosting account closed or files lost. | L | M | Full source in a Git repository; a source archive kept with the release tag. | Low | Repository |

## Contact method

GitHub profile link only. It needs no personal data from the visitor and no data from the author beyond what the author already publishes. A form or an e-mail address would need a server script or publish an address; both were rejected (see docs/05_ai_review.md, R-05).
