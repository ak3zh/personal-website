---
id: 1
date: 2026-11-25
tool: Claude (Anthropic), agent workspace in the Claude app (built on Claude Code)
model: claude-sonnet-5-5
stage: planning
---
# Exchange 1. Planning: understanding the brief

## Prompt summary

Understand what TSIS #01 requires and what to prepare before writing anything: I attached the course brief and asked what has to be done.

## Exact prompt

Attached file `Lesson_14_-_Software_Engineering_-_TSIS_01.pdf` and

> что тут надо делать

## Complete response

**Assistant's reply (complete).** Tool actions: read the attached PDF in four parts (pages 1–12, 13–32, 33–54). Visible reply:

Это итоговая самостоятельная работа TSIS #01: личный сайт на трёх языках (казахский, русский, английский), сделанный через vibe coding и выложенный на бесплатный хостинг. Дедлайн: **6 декабря 2026, 23:59:59**.

**Что нужно сделать**

- **Сайт:** главная с кратким представлением и выбором языка, образование (КБТУ, специальность, школа), пройденные предметы или портфолио, хобби и достижения, проекты, планы, контакты и короткая политика приватности. Должен работать на телефоне и компьютере, с доступной навигацией и alt-текстами. Анимации приветствуются.
- **Хостинг:** InfinityFree, бесплатный поддомен вида `ID.freedev.app`, загрузка через File Manager или FTP, доступ по HTTPS. Ничего покупать не нужно, подписки на платформах тоже.
- **Запрет на публикацию:** адрес, телефон, оценки, документы и личные идентификаторы. Фото других людей только с их разрешения.
- **Оригинальность:** при идентичных или очень похожих сайтах проваливают обоих авторов.

**8 оцениваемых заданий (всё идёт в отчёт)**

1. Требования: не меньше 8 функциональных и 6 нефункциональных, не меньше 6 user stories в формате Given/When/Then, бэклог и две итерации.
2. Контент, приватность и этика: что публично, что приватно, что не публикуется; оценка рисков; контакт без лишних личных данных.
3. Дизайн: карта сайта, прототипы для компьютера и телефона, две UML-диаграммы в исходниках PlantUML или Mermaid, не меньше двух проектных решений.
4. Реализация: первый промпт и первый результат сохранить, репозиторий с осмысленными коммитами, README.md и AGENTS.md, убрать лишнее.
5. Три языка: все тексты, кнопки, сообщения об ошибках и метаданные, переключатель на каждой странице, UTF-8.
6. Тесты: таблица трассируемости, не меньше 12 тестов, ручное тестирование с участием ещё одного человека, проверка безопасности.
7. AI-процесс: не меньше 6 сохранённых обменов с ИИ, проверка кода агентом, не меньше 3 принятых, 1 исправленной и 1 отклонённой подсказки.
8. Запуск: публичный URL, коммит, скриншоты, рефлексия на 400–600 слов.

**Что сдавать**

- `01_Report.pdf`: отчёт по всем 8 заданиям.
- `02`: ссылка на репозиторий (исходники, README, исходники диаграмм, лицензии).
- `03_AI_Evidence.pdf`: точные промпты и полные ответы не менее чем по 6 обменам, плюс твоя оценка.
- `04_Demo.txt`: публичный HTTPS-адрес, финальный коммит, известные ограничения.
- `05_presentation.pptx`: история разработки, ключевые функции, трудности, краткое содержание отчёта.

Пароли от аккаунтов и приватные репозитории сдавать нельзя. Формат строгий: при неправильном оформлении работу отклонят без права пересдачи. Слайды не говорят, куда и как отправлять (письмом или через платформу), поэтому уточни у преподавателя заранее: он сам просит задавать вопросы до сдачи.

**Что нужно от тебя, чтобы я мог сделать работу**

- Факты о себе: специальность в КБТУ, школа, пройденные предметы, интересы и достижения, планы. Для сайта нужна только правдивая информация, которую ты готов публиковать.
- Какие проекты и ссылки можно показывать, какой способ связи использовать (например, форма или почта, которую не жалко публиковать) и есть ли фото.
- Вход в InfinityFree и GitHub делаешь ты сам, пароли я не ввожу.

Напиши эти данные, и я возьмусь за сайт, а потом отчёт и остальные документы.

## Output used

The list of eight tasks and five package files became the checklist for the whole project and the structure of the report.

## Problems found

None in the summary; I checked it against the slides. The submission channel is not stated in the slides; this is still an open question for the teacher.

## Changes made

No files changed. The list of eight assessed tasks and five package files became the checklist for the project and the structure of the report (`docs/01_requirements.md`, `submission/`).

## Verification sources

The TSIS #01 brief (`Lesson 14 - Software Engineering - TSIS 01.pdf`): the summary was compared with its slides on content, hosting, assessed tasks and package files.

## My evaluation

Useful. The summary was accurate and complete, and asking for facts first instead of inventing content was the right order.
