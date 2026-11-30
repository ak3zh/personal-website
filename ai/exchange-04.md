---
id: 4
date: 2026-11-26
tool: Claude (Anthropic), agent workspace in the Claude app (built on Claude Code)
model: claude-sonnet-5-5
stage: review
---
# Exchange 4. Testing, debugging, refactoring and review: full re-check

## Prompt summary

Full re-check before launch: testing, debugging, refactoring and review of texts, documents, layout and repository. One prompt, so the four stages are in one exchange; the agent code review with its five findings is in `docs/05_ai_review.md`.

## Exact prompt

> перепроверь все

## Complete response

**Assistant's reply (complete).** Tool actions, in order:

1. Printed all dictionary keys with the English, Russian and Kazakh text side by side and read them.
2. Searched the repository for private data (student ID, e-mail, account names) and listed every requirement and test ID used in the documents.
3. Corrected the Kazakh and Russian wording (15 replacements in `translations.js`; the list is in the visible reply).
4. Edited `AGENTS.md`, `docs/02`, `docs/01`, `docs/08`, `docs/07` (wording about accounts, order of user stories, theme button name).
5. Rebuilt the pages, checked that every HTML file is well formed with unique IDs, and listed all links.
6. Took screenshots at 1280 px and 375 px in three languages and both themes; found that the long Kazakh navigation pushed the language buttons onto a separate line; changed the header to two rows and moved the language and theme buttons before the navigation in the HTML so keyboard order matches the screen.
7. Ran a mutation check: a copy of the site with six deliberate faults (empty Kazakh text, removed CSP, low-contrast text, removed reduced-motion rule, removed `rel` on an external link, removed button name); the suite failed exactly the six matching tests.
8. Updated the testing document, wireframes and screenshots; opened the Smart Campus demo to check the link; fixed the repository description on GitHub.
9. Uploaded the changed files to GitHub in seven commits and compared every file in the repository with the local copy by checksum.

Visible reply:

Перепроверил всё и нашёл семь проблем. Все исправлены и залиты на GitHub. Ниже то, что после проверки нужно от тебя.

**Что исправил:**

1. **Казахский текст.** Тему оформления я называл «тақырып», а это значит «тема разговора». Заменил на «режим». Ещё поправил «Тірі демо» → «Онлайн демо» и «Өткен пәндер» → «Оқып шыққан пәндер», два описания предметов и фразу «мамандығы бойынша оқимын». В русском переписал одну корявую фразу на главной.
2. **Кнопка темы.** Её название «Переключить тему» не сочеталось с состоянием «нажата» для скринридера. Теперь она называется «Тёмная тема» на всех трёх языках.
3. **Шапка на компьютере.** Казахское меню длинное и сталкивало кнопки языка на отдельную строку под именем. Теперь шапка во всех языках в два ряда: вверху имя и кнопки языка с темой, внизу меню. Порядок переключения клавишей Tab совпадает с тем, что видно на экране.
4. **Приватность.** В публичных документах репозитория было написано, что упоминать [одну из этих деталей; скрыто] нельзя, и тем самым она упоминалась. Я убрал эти строки. Номера студента и почты в репозитории нет.
5. **Документы.** Номера требований и тестов везде согласованы. Макеты, скриншоты, таблица тестов и лог работы с ИИ обновлены под текущий сайт.
6. **Описание репозитория.** Опечатку «static TML» исправил на «HTML».
7. **Ссылки.** Демо Smart Campus и его репозиторий открываются. CRM-репозиторий приватный, ссылку на него я уже убрал раньше.

**Проверка:**

- Все 18 автоматических тестов проходят. […]
- Я специально внёс в копию сайта 6 ошибок, тесты поймали все 6.
- На ширине 375 и 1280 пикселей нет горизонтальной прокрутки, светлая и тёмная темы выглядят нормально.
- Все 40 файлов на GitHub совпадают с моими по содержимому. В репозитории 23 коммита.

**Одна оставшаяся мелочь:** строки про [эту деталь; скрыто] остались в истории ранних коммитов, хотя в текущих файлах их уже нет. Там не указано название аккаунта, только сам факт. Через сайт GitHub историю переписать нельзя. Полностью убрать их можно только удалением и пересозданием репозитория, это необратимо. Скажи, если это нужно.

**От тебя:**

- Прочитай казахский и русский тексты сайта: я их поправил, но носитель языка здесь ты. Особенно проверь планы и фразу о том, что ты делал в CRM.
- Зарегистрируйся на InfinityFree, как я писал выше, и создай поддомен ak3zh.freedev.app. Потом напиши «готово», и я загружу файлы сайта.

## Output used

All seven corrections; the mutation check is the evidence that the tests detect faults (`docs/04_testing.md`).

## Problems found

Seven, listed in the reply. The two-row header was later replaced by a one-row minimalist header at my request (iteration 3).

## Changes made

15 wording corrections in `translations.js`; theme button renamed "Dark theme"; header rebuilt with matching focus order; private wording removed from public documents; requirement and test IDs aligned; documents, wireframes and screenshots updated; seven commits (DF-03 to DF-05 in `docs/04_testing.md`).

## Verification sources

Automated test run (18 passed at that time); mutation check: 6 deliberate faults, 6 detected; screenshots at 375 and 1280 px in both themes; checksum comparison of all files on GitHub with the local copy.

## My evaluation

This was the most valuable exchange. The Kazakh word "тақырып" for a colour theme is a real mistake a native speaker notices at once, and the privacy problem (a document that names the thing it promises not to name) was not obvious to me.
