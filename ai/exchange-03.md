---
id: 3
date: 2026-11-25
tool: Claude (Anthropic), agent workspace in the Claude app (built on Claude Code)
model: claude-sonnet-5-5
stage: implementation
---
# Exchange 3. Implementation: the first usable version

## Prompt summary

Generate the first usable version of the site from my content and constraints (initial prompt, see `docs/evidence/initial-prompt.md`).

## Exact prompt

> 1 https://github.com/ak3zh/connecta-crm\
> 2 программирование, спорт, музыка, автомобильный спорт, автомобили\
> 3 нет\
> 4 придумай сам\
> 5 оставь как на русском

> нет

> в том репозитории с проектом  срм не пиши ничего

## Complete response

**Assistant's reply (complete).** Tool actions, in order:

1. Read the public information about `github.com/ak3zh/connecta-crm` and my GitHub profile (repository API, page text) to describe the CRM project correctly.
2. Loaded its front-end design guidance.
3. Sent the message: *"Принял: [эти две детали; скрыто] на сайт не добавляю. CRM-репозиторий открыл: командный проект, имена одногруппников и демо-пароли публиковать не буду. Сейчас пишу сам сайт: 5 страниц, kk/ru/en, минимализм, без фото. Покажу готовую версию, потом тесты, отчёт и деплой."*
4. Wrote `translations.js`: dictionaries `en`, `ru`, `kk` with the same keys (site name, navigation, page titles and descriptions, education, five subjects, three projects, interests, plans, contact, privacy, credits), then checked with a script that no key is missing in any language.
5. Wrote `site/js/app.js`: language detection (`?lang=` → saved choice → browser language → English), `applyLang()` that sets `<html lang>` and replaces every `[data-i18n]` text with `textContent`, updates title, description and `aria-pressed`, saves the choice with try/catch, and adds `?lang=` to internal links; theme toggle saved in `localStorage`.
6. Wrote `site/css/style.css` (first look: light and dark colour tokens, a dashed yellow "road line" under the header that draws in once, focus styles, reduced-motion rule).
7. Wrote `build.js`, which generates the five pages from one layout (skip link, header with KK/RU/EN buttons and theme button, navigation with `aria-current`, CSP meta tag, footer) and the favicon; ran it.
8. Took screenshots of all five pages at 1280 px and 375 px in Kazakh, Russian and English and measured horizontal overflow and the `lang` attribute; looked at two of the screenshots and made the name in the header larger.
9. Sent the message: *"Сайт (5 страниц, kk/ru/en, минимализм, тёмная тема) собран, проверил на ПК и телефоне: горизонтальной прокрутки нет. Сейчас пишу автотесты (15 проверок) и документы с требованиями и дизайном. Дальше репозиторий и деплой на InfinityFree: там регистрацию сделаешь ты сам."*

Excerpt of the first generated `app.js` (start of the file, as written):

```
/* Language switcher, theme toggle. No external requests; text is set with textContent only. */
(function () {
  'use strict';
  var LANGS = ['kk', 'ru', 'en'];
  var I18N = window.I18N || {};

  function safeGet(key) { try { return localStorage.getItem(key); } catch (e) { return null; } }
  function safeSet(key, value) { try { localStorage.setItem(key, value); } catch (e) { /* storage may be blocked */ } }

  function detectLang() {
    var fromUrl = new URLSearchParams(window.location.search).get('lang');
    if (LANGS.indexOf(fromUrl) !== -1) { return fromUrl; }
    var saved = safeGet('lang');
    if (LANGS.indexOf(saved) !== -1) { return saved; }
    var nav = ((navigator.language || 'en') + '').slice(0, 2).toLowerCase();
    return LANGS.indexOf(nav) !== -1 ? nav : 'en';
  }
  […]
```

## Output used

The structure (dictionary + generator + one script) is still the structure of the final site; the look was replaced in iteration 2.

## Problems found

The CRM link was later removed because the repository is private; teammates' names and demo passwords were never copied. The plans were drafted by the assistant at my request ("придумай сам") and are labelled as such in the content inventory.

## Changes made

New files: `translations.js`, `build.js`, the five pages, `site/css/style.css`, `site/js/app.js`, favicon (the folder `site/` is now `src/`). Description of the first output: `docs/evidence/first-output.md`.

## Verification sources

Screenshots at 1280 px and 375 px in three languages; a script that checked horizontal overflow, the `lang` attribute and missing dictionary keys; public information of the CRM repository (to describe it correctly).

## My evaluation

The first version worked on the first try in three languages and on a phone. I asked for my constraints to be followed (no other accounts, nothing written to the CRM repository), and they were.
