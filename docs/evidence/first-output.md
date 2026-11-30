# First usable output

Date: 25 November 2026. Produced by the assistant from the prompts in `initial-prompt.md`. The complete exchange (tool actions and the visible replies, word for word) is `ai/exchange-03.md`.

## What the first output contained

- `translations.js`: English, Russian and Kazakh dictionaries with the same keys (site name, navigation, page titles and descriptions, education, five subjects, three projects, interests, plans, contact, privacy, credits), checked by a script for missing keys.
- `site/js/app.js`: language detection (`?lang=`, then the saved choice, then the browser language, then English); `applyLang()` sets `<html lang>`, replaces every `[data-i18n]` text with `textContent`, updates the title, the description and `aria-pressed`, saves the choice inside try/catch and adds `?lang=` to internal links; a light/dark theme toggle.
- `site/css/style.css`: the first look, plain and light, with light and dark colour tokens, a dashed yellow line under the header, focus styles and a reduced-motion rule.
- `build.js`: generates the five pages from one layout (skip link, header with KK/RU/EN and theme buttons, navigation with `aria-current`, CSP meta tag, footer) and the favicon.
- Screenshots of all five pages at 1280 px and 375 px in three languages, with no horizontal scrolling.

The assistant's message at the end of that step, word for word: *"Сайт (5 страниц, kk/ru/en, минимализм, тёмная тема) собран, проверил на ПК и телефоне: горизонтальной прокрутки нет. Сейчас пишу автотесты (15 проверок) и документы с требованиями и дизайном. Дальше репозиторий и деплой на InfinityFree: там регистрацию сделаешь ты сам."*

## Start of the first generated `app.js` (as written)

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

The structure of the first output (one dictionary, one generator, one script) is still the structure of the final site; `detectLang()` above is unchanged in `src/js/app.js`.

## What was not kept

The first version's files were overwritten by the redesign (iteration 2) on the same day, before the repository was published, and no screenshot of the first look was kept. The earliest screenshot that was kept is from iteration 2, the same evening: `iteration2_home_kk.png` (home page in Kazakh, 1280 px).
