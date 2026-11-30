---
id: 7
date: 2026-11-30
tool: Claude (Anthropic), agent workspace in the Claude app (built on Claude Code)
model: claude-opus-5-5
stage: refactoring
---
# Exchange 7. Refactoring: restructuring the repository to the Submission Guide

## Prompt summary

The teacher published the TSIS #01 Submission Guide and a course template. I sent them to the assistant to bring the finished project into the required structure: repository `tsis01-<StudentID>`, the site in `src/`, the required document names, CSV files, AI exchanges, `submission.json`, markers for the checking script, and the tag `v1.0` on the graded commit.

## Exact prompt

A message with no typed text, only attachments: `TSIS_01_Submission_Guide.pdf`, `tsis01-template.zip`, `Lesson_14_-_Software_Engineering_-_TSIS_01.pdf`, a screenshot of the TSIS assignment in MS Teams (deadline 6 December 2026, "You must complete the form provided via the MS Forms link"), and a quoted line from the assistant's previous message: "Запомнил, где мы остановились: сохранил в память и дописал в CLAUDE.md в папке tsis01 в «Загрузках»."

My answers to the assistant's questions during the exchange (questions and answers word for word):

> **Q:** По новой инструкции TSIS репозиторий должен называться tsis01-24B030289 и иметь их структуру папок. Что сделать с нынешним репозиторием personal-website (30 коммитов)?
> **A:** Переименовать (Recommended)

> **Q:** Оценивают только коммит с тегом v1.0, а нынешний v1.0 стоит на старом коммите без новой структуры. Перенести тег v1.0 на новый финальный коммит? Для этого придётся удалить старый релиз v1.0 и создать его заново.
> **A:** Да, перенести (Recommended)

> **Q:** В submission.json и в форме TSIS есть поле «group». Что туда писать?
> **A:** Tuesday 13:00–16:00

> **Q:** Проверяющий скрипт ищет на сайте служебные метки (data-testid на кнопках языка и data-section на блоках). Я добавил их в 6 HTML-страниц, внешне сайт не изменился, все тесты проходят. Заменить эти 6 файлов на живом сайте ak3zh.freedev.app?
> **A:** Да, заменить (Recommended)

## Complete response

The assistant worked as an agent; the four questions above were its only visible messages before the end of the work. Tool actions, in order:

1. Read the Submission Guide (4 pages), unpacked the course template and read every template file (headings of the eight documents, CSV columns, exchange front matter, `submission.json` keys, `04_Demo.txt` format).
2. Compared the local copy of the project with the GitHub repository file by file (git blob hashes): identical to the last commit `1ed3269`.
3. Moved `site/` to `src/` and changed the paths in `build.js` and `tests/run-tests.js`.
4. Added the checker markers in `build.js`: `data-testid="lang-kk|lang-ru|lang-en"` on the language buttons; `data-section` on the blocks intro (home), education and subjects (education page), projects, activities and plans (interests page), contact and privacy (contact page). Rebuilt the pages.
5. Wrote test T-27 for the markers (both widths 1280 and 375 px, every page, `<html lang>` after each button, all eight sections, charset, viewport, title, alt text, no `http://` assets). Ran the suite: 26 passed, 0 failed, 2 not run (T-25 public URL, WebKit). Mutation check: removed one `data-testid` and one `data-section` in a copy; T-27 failed on exactly those.
6. Compared screenshots of four pages before and after the change: the layout is the same.
7. After my answer, uploaded the six changed pages to `htdocs` with the InfinityFree File Manager and checked the public pages in Chrome: three marked buttons on each page, all eight sections, `<html lang>` changed to `ru` after pressing `lang-ru` (T-40).
8. Rebuilt the documents into the template's names and headings: `docs/01_requirements.md` (added FR-15, AC-24, iteration 5), `02_content_privacy.md` (content inventory and risk assessment merged; risks renamed RK-01 to RK-11), `03_design.md`, `04_testing.md` (testing and security merged; manual and deployed checks renumbered T-28 to T-40; defects DF-01 to DF-10), `05_ai_review.md` (review table in the required format, R-01 to R-05), `06_deployment.md`, `07_reflection.md` (586 words, four required headings), `08_checkpoints.md` (no record of teacher checkpoints, stated as such).
9. Generated `docs/requirements.csv` (15 FR, 13 NFR, 14 US, 24 AC, iterations 1–5) and `docs/tests.csv` (39 tests, every AC at least once, results PASS only; the two NOT RUN items stay in `04_testing.md`).
10. Updated the component and architecture diagrams (84 keys, 27 checks, `src/`) and rendered them again.
11. Saved the initial prompt and the first usable output in `docs/evidence/`, moved the screenshots there, and saved the test run output.
12. Wrote `ai/exchange-01.md` to `exchange-06.md` from the recorded exchanges (front matter and the seven required headings), and this file.
13. Wrote `README.md`, `AGENTS.md` and `LICENSES.md` with the template's headings, `submission.json`, `submission/02_Source.txt` and `submission/04_Demo.txt`.
14. Rebuilt `submission/01_Report.pdf` from the documents in `docs/`, `submission/03_AI_Evidence.pdf` from `ai/` and `docs/05_ai_review.md`, and `submission/05_presentation.pptx` with the new repository name and test IDs.
15. Renamed the GitHub repository `personal-website` to `tsis01-24B030289` (history kept; the old address redirects) and uploaded the changes in several commits by area (site and tests, documents, CSV files, evidence, AI exchanges, root files, submission files), then deleted the old paths (`site/`, the old `docs/0N-*.md`, `docs/screenshots/`).

Final step of this exchange, after this file was committed: delete the old release `v1.0` (commit `b009bce`) and create the release `v1.0` on the final commit, then check the repository tree against the Guide.

The assistant's closing message to me is not included here, because this file is part of the commit that the message reports on; it summarised the results listed above and the values for the MS Forms submission.

## Output used

Everything above: the new structure, the markers on the public site, the documents, the CSV files and the rebuilt submission files.

## Problems found

- The pages had no markers for the checking script (DF-10); the public site would have failed the automated check.
- Test IDs M-01 to M-04 and D-01 to D-09 did not match the required `T-` pattern; they were renumbered T-28 to T-40.
- The risk IDs `R-01`… in the content document clashed with the review IDs `R-01`… required by the Guide; the risks became RK-01 to RK-11.
- There is no record of teacher checkpoints; `08_checkpoints.md` says so instead of inventing them.
- After the upload, my browser still showed an old copy of one page from its cache; a fresh load showed the new page (the `no-cache` rule from DF-09 applies only to pages fetched after it was added).

## Changes made

Repository renamed and restructured; `build.js`, `tests/run-tests.js` (T-27), six pages on the public site; all documents, CSV files, exchanges, root files and submission files as listed above.

## Verification sources

TSIS #01 Submission Guide and `tsis01-template.zip`; test run `docs/evidence/test-run-2026-11-30.txt`; mutation check of T-27; screenshots before and after; checks of the public site (T-40); the GitHub repository tree compared with the Guide's structure.

## My evaluation

Useful and careful: the questions were about the decisions that only I could make (renaming, moving the release, replacing files on the live site), and nothing was changed on the public site or in the release before I answered.
