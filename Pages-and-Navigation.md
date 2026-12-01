The server sends the page (`server/routes/pageRoutes.js`, `server/controllers/pageController.js`). It checks the same access-token cookie as the API, so the client never works out which page it should be on. Each page is its own `.html` and bundle (`client/src/js/pages/`), and the `.html` files are only sent through these routes, never as static files. Signed-out visitors to a signed-in page go through `/api/auth/resume` and come back to it.

| Url | Page |
| --- | --- |
| `/` | Signed in: `home.html`. Signed out: `guest.html`. A signed-in player with no username goes to `/settings` first. The access cookie only lasts as long as the token (15 minutes), so the guest page re-ups the session first and goes Home if it can |
| `/play/:gameId` | A signed-in player's game (chess or Chess Cards). A `PENDING` invite goes to `/`, since invites are answered on Home. A challenge link opened by anyone not in the game shows `join.html`; its creator goes to `/`. Restart and Rematch swap the url to the new game's id |
| `/play` | The guest's game. Signed-in players are sent Home |
| `/replay/:gameId` | A signed-in player's finished game, step by step on a read-only board (`play.html` with `READ_ONLY`). A game still going opens `/play/:gameId` |
| `/watch/:gameId` | Any signed-in player watching a friend game on a read-only board (`play.html` with `READ_ONLY` and `WATCH`). A player of the game is sent to `/play/:gameId`. A game that can't be watched says so |
| `/live` | `live.html`: up to 50 friend games being played that can be watched, newest move first |
| `/settings` | `settings.html`: Username, Account, Default start settings, User Experience, Notifications, Friends, Blocked players, Closed games, Delete my account |
| `/u/:username` | `profile.html`: a player's rating, record, rating history chart and last 20 finished games |
| `/leaderboard` | `leaderboard.html`: the 50 highest rated players with 10 or more rated games |
| `/reports` | An admin only (ids in the server's `ADMIN_PLAYER_IDS`): `reports.html`, the newest 100 chat reports, read-only. Anyone else goes Home. No menu links to it |
| `/login`, `/signup` | Signed out: email and password (login also has Forgot password?). Signed in, they go to `?returnTo=` or `/` |
| `/privacy`, `/terms` | Anyone: `privacy.html` and `terms.html`, linked from every menu |
| `/unsubscribe?t=` | Anyone: `unsubscribe.html`, the link in a notification email. One button turns the email switches off (`POST /api/notify/unsubscribe`); nothing is sent on load, so a mail scanner changes nothing |

Anything else goes to `/`, and an unknown `/api` route gets a JSON `404`. What the pages do for players is in [[Social]]; the pages' words are in [[Languages]].

## Home (signed in)

Seven boxes (`client/src/js/pages/home/`):

- **Play the AI:** a level dropdown (see [[AI and Stockfish|AI-and-Stockfish]]), a color dropdown (Random, White, Black) and a Start position box (a FEN). While you have an AI game open, the box shows that game's board with **Continue current game**, and Play AI becomes **New game**, which forfeits the open game after a second press.
- **Play a friend:** your friend's username (typing lists the players it could be) or a challenge link, your color and a start position. A player has one friend game open at a time; sending or accepting an invite forfeits it after a second press.
- **Chess Cards (Experimental):** Card Guy at a level and color. It is 3D only, so the Start button is off, with a note, when the device can't show 3D. A card game is the player's one open AI game too: starting either kind forfeits the other. See [[Chess Cards|Chess-Cards]].
- **Invites:** invites received (Accept, Decline) and the one sent (Cancel invite).
- **Your games:** open games, each a link; a Chess Cards game reads "Chess Cards".
- **Finished games:** your last 20, newest first, with the result and reason. Each opens its Replay (a card game opens its final board, since replay doesn't know the cards).
- **Friends:** requests, friends and a Challenge button that fills the invite box. See [[Social]].

Under the welcome, Home shows your rating. Home keeps its own Socket.IO connection (`watchGames()`) and redraws when the server sends `games` or `friends`. See [[Socket.IO|Socket-IO]].

## Guest homepage (signed out)

A picture of the board, Sign in, and boxes: Play the AI (level and color), Play a friend (sign in to use it), Keep your games (signed-in games are saved for 25 days after the last move) and Chess Cards. The Chess Cards Start button stays disabled for guests. A guest has one game: its id is saved in localStorage as `GUEST_GAME_ID`, the guest's player id is the same as the game id (so it never goes in the url), and New game resets it without a forfeit warning. While it's open, the page shows its board with Continue current game.

## Play page

`client/src/js/pages/play/` finds the player and the game, then starts `renderCanvas()` (see [[Gameplay and Rendering|Gameplay-and-Rendering]] and [[3D Board|3D-Board]]). A guest opening a bare `/play` with no game gets a new one with a random color at the default level.

## The menu

The three-line button in the top right opens and closes the menu on every page.

- **Home and the other pages:** the page links (Invites, Your games, Finished games, Friends on Home; Profile, Leaderboard, Live Games, Settings), the language button (Español or English, see [[Languages]]), Logout (or Sign in), Privacy and Terms.
- **Game menu**, in groups. Items show only when they apply:
  - Current game: Resume.
  - Game actions: Hint (AI games), Takeback, Offer Draw, Type a Move, Chat (friend games when the move list panel has no room, or the room's monitor is up), Monitor (3D).
  - View: Turn Sound On/Off, Flip Board, View: 3D / 2D, Reset View, Turn Auto Lean On/Off (3D), Status Display (Chess Cards), Turn Eval Bar On/Off, Download PGN, Copy Watch Link (friend games that can be watched).
  - End the game: Forfeit (friend games, "Are you sure?") or Restart (AI games), Cancel, and after the game Replay.
  - Navigation: Home, Settings, the language button. Then Exit, Privacy and Terms (a new tab, so the game keeps running).
- When the game ends the menu opens with the result, the reason and, in a rated game, the rating change. Restart becomes Rematch in friend games; when either player is already in another friend game, the button reads Can't rematch. A Chess Cards game hides the chess-only items (Hint, Takeback, Offer Draw, Type a Move, View, Eval Bar, PGN).

## Keyboard and box navigation

- **Menu:** `createNav()` (`pages/utils/nav.js`) opens and closes the menu, moves focus with the arrow keys (W, A, S and D work as arrows except where a letter is typed), Tab goes around the page, and Left and Right move between the page's elements.
- **Home, Guest, Login, Signup and Settings** use box navigation (`pages/utils/boxNav.js`): the arrows move between the boxes, Enter goes into a box, Escape comes back out. Inside a box the arrows move among its items. A text box keeps its own keys; the arrows still leave it.
- **Dropdowns** are drawn as a button and a list (`pages/utils/dropdown.js`): Enter, Space or a click opens; Up, Down, W and S move and loop; Enter picks; Escape, Backspace or Delete closes.
- **Game page:** the arrow keys also drive the move list, the typed move box (the `/` key), the replay bar (Left, Right, Home, End) and the 3D room's monitor. Remote-only mode is in [[Gameplay and Rendering|Gameplay-and-Rendering]].

## Moving between pages without a flash

- Every button into a game (Play AI, Accept, Continue current game, Your games) and the game's Home and Settings links say **Loading** and fill up as the game's images load, then go to the page. They go after 8 seconds anyway. Cmd- or ctrl-click still opens a new tab. The code is `startLoading()`, `goToPage()`, `stopLoading()` and `startGameLinks()` in `client/src/js/pages/utils/index.js`.
- Each page starts hidden (`class="loadingPage"` on `<html>`) and fades in once it's drawn, using a cross-document view transition (`@view-transition`). The play page waits for the board. There's an 8-second fallback.
- Coming back to a page the browser kept in its back/forward cache puts the Loading button back, and a game page reloads, because its render loop had stopped.

Home and the guest page also call `preloadImages()` as soon as they open, so the game's sprites are already in the browser cache. The assets carry a `Cache-Control: public, max-age=86400` header (`deploy/upload-assets.sh`).

Each page's first step is `startErrorReports()`, which sends uncaught errors, rejected promises, 5xx answers and failed requests to `POST /api/client-errors`, at most 10 different ones per page load.
