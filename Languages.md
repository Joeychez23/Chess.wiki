The site has English and Spanish text, but Spanish is switched off until it is finished ([#612](https://github.com/Joeychez23/Chess/issues/612)). The site always shows English, the language button is hidden from the menu, and a saved choice of Spanish in the browser or on the account goes back to English (the account follows once the player opens Home or Settings, so emails and push are in English again). The flag is `SPANISH_ENABLED` in `client/src/js/i18n/index.js`; the Spanish tests turn it on with `globalThis.CHESS_SPANISH`. What follows describes how it works with the flag on.

## How the language is chosen
1. The saved choice, in `localStorage` under `chess_lang`.
2. Otherwise the first language in the browser's list that the site has (`pickLanguage` in `client/src/js/i18n/index.js`).
3. Otherwise English.

While Spanish is on, a menu item on every page, `#langBtn`, shows the other language's name (Español or English). Clicking it saves the choice and reloads the page. On the game page this reloads mid-game ([#553](https://github.com/Joeychez23/Chess/issues/553)).

A signed-in player's language is also saved on the account (`PUT /api/user/settings/language`, from Home and the settings page). A new device takes the account's language. Emails and push notifications are written in it.

## What is translated
Pages, the game screen, the 3D monitor (the pixel font has accented letters), card names and rules, bot bios and lines, server messages, the Privacy and Terms pages, and a signed-in player's emails and push. Player names, bot names and usernames are never translated.

Known gaps: [#612](https://github.com/Joeychez23/Chess/issues/612) (finish Spanish before turning it back on), [#551](https://github.com/Joeychez23/Chess/issues/551) (English left in some Spanish server messages), [#549](https://github.com/Joeychez23/Chess/issues/549) (no Spanish chat word list).

## How strings are organised
- The English text is the key. `t("Waiting for {name}", { name })` returns the Spanish sentence from `client/src/js/i18n/es/*.json`, or the English text when there is no entry. `tn` handles plurals (`Intl.PluralRules`), `tm` is the message helper, and `{name}` slots are filled in one pass.
- Files in `client/src/js/i18n/es/`: `home.json`, `pages.json`, `game.json`, `monitor.json`, `cards.json`, `cardsUi.json`, `server.json`, `bots.json`. Patterns (regex to Spanish) cover server messages with numbers in them.
- `client/src/js/i18n/bots.js` and `cards.js` swap in bot and card text by level or card.
- `applyPage` sets `<html lang>` and translates static text and the `aria-label`, `title`, `placeholder` and `alt` attributes.
- Server-side, `LANGUAGES = ["en", "es"]` in `server/utils/games.js` is the list the account setting accepts.

## Adding a language
Add the code to `LANGUAGES` in the client and server, add a folder of JSON files, and give `#langBtn` a way to list more than two (it assumes two today). A script to draft the files is open as [#555](https://github.com/Joeychez23/Chess/issues/555).

Related: [[Social|Social]], [[Gameplay-and-Rendering|Gameplay-and-Rendering]].
