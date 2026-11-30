---
id: 5
date: 2026-11-27
tool: Claude (Anthropic), agent workspace in the Claude app (built on Claude Code)
model: claude-opus-5-5
stage: testing
---
# Exchange 5. Deployment and checks of the public site

## Prompt summary

Publish the site on InfinityFree and test the public URL (deployed-site testing).

## Exact prompt

> я зарегистрировался на хостинге

> вошел

answer to the assistant's question whether to create the free hosting account for `ak3zh.freedev.app`:

> Да, создай

after I passed the host's robot check myself:

> готово

## Complete response

**Assistant's reply (complete).** Tool actions, in order: opened the InfinityFree client area in my browser; created the free hosting account with the subdomain `ak3zh.freedev.app` (I signed in and passed the robot check myself; no payment step); opened the File Manager; uploaded a zip of `site/` with "Upload and extract archive" into `htdocs`; opened the public site; read status codes and response headers of every page and asset from the page itself; opened pages in Kazakh, Russian and English and checked that every translated element is filled; opened an unknown address (404 page) and the `http://` address (redirect); read the browser console; saved two screenshots. Visible reply:

Сайт опубликован и работает: **https://ak3zh.freedev.app**

Проверил его в твоём Chrome:

- **Страницы:** главная показывает наш сайт, а не заглушку хостинга. Все 5 страниц, стили и скрипты загружаются, ошибок 500 нет.
- **Три языка:** на KK, RU и EN все тексты подставляются, без пропусков и сырых ключей. Казахские буквы (ә, ғ, қ, ң, ө, ұ, ү, һ, і) отображаются правильно.
- **404:** несуществующий адрес открывает нашу страницу «Page not found».
- **HTTPS:** адрес с `http://` автоматически переходит на `https://`.
- **Защита из `.htaccess`:** заголовки CSP и X-Frame-Options приходят на каждой странице. Сам файл `.htaccess` снаружи не открывается.
- **Чистота:** хостинг не вставляет рекламу или чужие скрипты, грузятся только наши 3 файла. Ошибок в консоли нет.
- **При первом заходе** InfinityFree проверяет cookie и добавляет к адресу `?i=1`. Так делает сам хостинг, на работу сайта это не влияет.

Автотесты на живом адресе (T-22, T-25) отсюда запустить не получилось: у рабочей среды нет доступа к сайту. Поэтому все проверки выше сделаны вручную в браузере. В отчёте я так и отмечу: автозапуск на живом сайте — NOT RUN, ручная проверка — пройдена. Скриншоты живого сайта сохранил для отчёта.

Дальше по плану:

1. Добавить `hreflang` и перезалить сайт.
2. Поставить тег v1.0 на GitHub.
3. Обновить документацию.
4. Собрать сдаваемые файлы: `01_Report.pdf`, `03_AI_Evidence.pdf`, `04_Demo.txt` и `05_presentation.pptx`.

## Output used

The public site; checks T-32 to T-37 in `docs/04_testing.md`; the screenshots in the report.

## Problems found

The automated test run cannot reach the public URL from the development environment, and the free host shows its own cookie check to clients without JavaScript. The result is recorded honestly as NOT RUN, and the same checks were done by hand.

## Changes made

Public site online at https://ak3zh.freedev.app; checks recorded as T-32 to T-37 in `docs/04_testing.md`; screenshots `docs/evidence/live_about_kk.jpg`, `docs/evidence/live_index_en.jpg`.

## Verification sources

Status codes and response headers read in Chrome on the public site; pages opened in three languages; unknown address (404) and `http://` address (redirect); browser console.

## My evaluation

Good. I kept control of the account (my own login and robot check), nothing was bought, and the limitation was reported instead of being hidden.
