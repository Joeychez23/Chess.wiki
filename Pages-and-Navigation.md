The server sends the page (`server/routes/pageRoutes.js`, `server/controllers/pageController.js`). It checks the same access-token cookie as the API, so the client never works out which page it should be on. Each page is its own `.html` and bundle (`client/src/js/pages/`), and the `.html` files are only sent through these routes, never as static files. Signed-out visitors to a signed-in page go through `/api/auth/resume` and come back to it.

| Url | Page |
| --- | --- |
| `/` | Signed in: `home.html`. Signed out: `guest.html`. A signed-in player with no username goes to `/settings` first. The access cookie only lasts as long as the token (15 minutes), so the guest page re-ups the session first and goes Home if it can |
| `/play/:gameId` | A signed-in player's game (chess or Chess Cards). A `PENDING` invite goes to `/`, since invites are answered on Home. A challenge link opened by anyone not in the game shows `join.html`; its creator goes to `/`. Restart and Rematch swap the url to the new game's id |
| `/play` | The guest's game. Signed-in players are sent Home |
| `/replay/:gameId` | A signed-in player's finished game, step by step on a read-only board (`play.html` with `READ_ONLY`), with an Analyze link and the opening explorer. `?review=1` starts the game review. A game still going opens `/play/:gameId` |
| `/analysis` | Anyone: `analysis.html`, a free-move board with Stockfish in the browser. See [[Analysis and Review|Analysis-and-Review]] |
| `/analysis/:gameId` | A signed-in player's finished game on the analysis board (`?ply=N` picks the move). A game still going opens `/play/:gameId` |
| `/puzzles` | Anyone: `puzzles.html`, rated puzzles ([[Puzzles]]) |
| `/watch/:gameId` | Any signed-in player watching a friend game on a read-only board (`play.html` with `READ_ONLY` and `WATCH`). A player of the game is sent to `/play/:gameId`. A game that can't be watched says so |
| `/live` | `live.html`, called Watch in the site bar: up to 50 friend games being played that can be watched, newest move first |
| `/experimental` | Signed in: `experimental.html`, the Chess Cards box. Signed out goes through sign in and comes back |
| `/settings` | `settings.html`: Username, Account, Default start settings, User Experience, Theme ([[Themes]]), Notifications, Friends, Blocked players, Closed games, Delete my account |
| `/u/:username` | `profile.html`: a player's rating, record, rating history chart and last 20 finished games |
| `/leaderboard` | `leaderboard.html`: the 50 highest rated players with 10 or more rated games |
| `/reports` | An admin only (ids in the server's `ADMIN_PLAYER_IDS`): `reports.html`, the newest 100 chat reports, read-only. Anyone else goes Home. No menu links to it |
| `/login`, `/signup` | Signed out: email and password (login also has Forgot password?). Signed in, they go to `?returnTo=` or `/` |
| `/privacy`, `/terms`, `/licenses` | Anyone: `privacy.html`, `terms.html` and `licenses.html` (Stockfish's GPL v3, its source and the libraries' licenses). A signed-in player gets the copy with the full site bar |
| `/unsubscribe?t=` | Anyone: `unsubscribe.html`, the link in a notification email. One button turns the email switches off (`POST /api/notify/unsubscribe`); nothing is sent on load, so a mail scanner changes nothing |

Anything else goes to `/`, and an unknown `/api` route gets a JSON `404`. What the pages do for players is in [[Social]]; the pages' words are in [[Languages]].

## Home (signed in)

Two columns (`client/src/js/pages/home/`). Below 1100px it is one column, with Open games and Invites first.

Main column:
- **Play the AI:** a level dropdown (see [[AI and Stockfish|AI-and-Stockfish]]), a color dropdown (Random, White, Black) and a Start position box (a FEN). While you have an AI game open, the box shows that game's board beside its settings (when the box is wide enough) with **Continue current game**, and Play AI becomes **New game**, which forfeits the open game after a second press. A Chess Cards game counts as that open game too.
- **Play online:** the five clocks as buttons, with the line "Paired with a player near your rating". See [[Play Online|Play-Online]].
- **Play a friend:** your friend's username (typing lists the players it could be) or a challenge link, your color and a clock, with takebacks, spectators, time per move and the start position under More settings. A player has one friend game open at a time; sending or accepting an invite forfeits it after a second press.
- **Recent games:** your last 5, newest first, with the result and reason and a count. All recent games shows the rest in place. Each opens its Replay, and a finished game also has Review ([[Analysis and Review|Analysis-and-Review]]). A card game opens its final board, since replay doesn't know the cards.

Side column:
- **Open games:** each a link; a Chess Cards game reads "Chess Cards".
- **Invites:** invites received (Accept, Decline) and the one sent (Cancel invite).
- **Friends:** requests, then one line per friend: the name links to the profile, Online or Offline under it, Watch when there is a game to watch, and a Challenge button that fills the invite box. A friend is removed from the profile page. See [[Social]].
- **Puzzles:** a small drawn board, your puzzle rating, a theme list and Start, which opens `/puzzles` with that theme.

Under the welcome, Home shows your rating. Home keeps its own Socket.IO connection (`watchGames()`) and redraws when the server sends `games` or `friends`. See [[Socket.IO|Socket-IO]].

## Experimental (signed in)

Chess Cards has its own page, `/experimental` (`client/src/js/pages/experimental/`), linked under More in the sidebar. It holds the Chess Cards box: Card Guy at a level and a color, and Start. It is 3D only, so Start is off, with a note, when the device can't show 3D. A card game is the player's one open AI game: starting either kind forfeits the other after a second press, and the open game's board shows with Continue current game. See [[Chess Cards|Chess-Cards]].

## Guest homepage (signed out)

Boxes: Play the AI (level and color), Play a friend (sign in to use it), Keep your games (signed-in games are saved for 25 days after the last move) and Puzzles. A guest has one game: its id is saved in localStorage as `GUEST_GAME_ID`, the guest's player id is the same as the game id (so it never goes in the url), and New game resets it without a forfeit warning. While it's open, the page shows its board with Continue current game.

## Play page

`client/src/js/pages/play/` finds the player and the game, then starts `renderCanvas()` (see [[Gameplay and Rendering|Gameplay-and-Rendering]] and [[3D Board|3D-Board]]). A guest opening a bare `/play` with no game gets a new one with a random color at the default level.

## The site bar and the sidebar

Every regular page opens with a site bar fixed at the top, written once in `client/src/js/pages/utils/siteBar.js` and printed into each page by webpack. It holds the menu button, the Chess wordmark and the page links.

- **Signed in:** Home, Games, Puzzles, Analysis, Friends, Leaderboard and Watch, with Profile and Settings on the right. Games and Friends go to those boxes on Home. Profile links to your own profile.
- **Signed out:** Home, Puzzles and Analysis, with Sign in.
- **Below 800px** the links move to a tab bar at the bottom (Home, Games, Puzzles, Friends and Watch signed in; Analysis and Leaderboard move to the sidebar under More). From 800 to 1099px the bar uses smaller type so all seven links fit.
- The menu button opens the page's sidebar from the left. It keeps the page's own items and adds Language (only while Spanish is on), Sign out, Privacy, Terms, Licenses, and a Rules of chess link. Under More it has Experimental (signed in).
- **Shortcuts:** G then H, P, A, W, R or S goes to Home, Puzzles, Analysis, Watch, Leaderboard or Settings, except while typing or with the sidebar, a list or a dialog open. The sidebar lists them, hidden on touch screens.

## The game menu

On the board pages (play, analysis, puzzles, replay and watch) the menu button is at the top left, 44px and clear of a phone's notch. It opens a full screen overlay: walnut at 72 percent with a light blur, so the board shows through. The button stays on top as its X. Esc, the X, Delete and Backspace close it, and focus goes back to the button.

- **Layout:** the width decides. From 700px the groups sit in four columns (This game, View, End the game, Go to), with Privacy, Terms and Licenses and a keys hint along the foot. Under 700px they stack two to a row, and a button with nothing to its right takes the whole row. Resume is the cream button; Review and Replay are outlined.
- Items show only when they apply:
  - This game: Resume, then Hint (AI games), Takeback, Offer Draw, Type a Move, Chat (friend games when the move list panel has no room, or the room's monitor is up), Monitor (3D).
  - View: Turn Sound On/Off, Flip Board, View: 3D / 2D, Reset View, Turn Auto Lean On/Off (3D), Status Display (Chess Cards), Turn Eval Bar On/Off, Download PGN, Copy Watch Link (friend games that can be watched). Sound, View, Auto lean, Eval bar and Status display show their current state on the right and are read out that way.
  - End the game: Forfeit (friend games, "Are you sure?") or Restart (AI games), Cancel, and after the game Review and Replay.
  - Go to: Home, Analysis, Settings. Then Exit, Privacy, Terms and Licenses (a new tab, so the game keeps running).
- **The side panel.** The Moves, Analysis or Puzzle panel sits left of the board, 340px wide (or the free space when that is between 260 and 340px). With less than 260px free it moves into the menu as its first tab, and from 700px wide it shows there in two columns, the engine on the left and the moves and explorer on the right. On a phone the overlay has two tabs, the panel first and the menu second, and opens on the tab used last; a finished puzzle opens it on its Puzzle tab. In 3D the panel stays on the monitor and there are no tabs.
- When the game ends the menu opens with the result, the reason and, in a rated game, the rating change. Restart becomes Rematch in friend games; when either player is already in another friend game, the button reads Can't rematch. A Chess Cards game hides the chess-only items (Hint, Takeback, Offer Draw, Type a Move, View, Eval Bar, PGN).

## Keyboard and box navigation

- **Menu:** `createNav()` (`pages/utils/nav.js`) opens and closes the menu, moves focus with the arrow keys (W, A, S and D work as arrows except where a letter is typed), Tab goes around the page, and Left and Right move between the page's elements.
- **Home, Guest, Login, Signup, Settings, Leaderboard, Live, Profile and Reports** use box navigation (`pages/utils/boxNav.js`): the site bar is the row above the boxes (Up from the top boxes goes to the nearest bar item, Left and Right move along it, Down comes back), and the arrows move between the boxes, Enter goes into a box, Escape comes back out. Inside a box the arrows move among its items. A text box keeps its own keys; the arrows still leave it.
- **Dropdowns** are drawn as a button and a list (`pages/utils/dropdown.js`): Enter, Space or a click opens; Up, Down, W and S move and loop; Enter picks; Escape, Backspace or Delete closes.
- **Game page:** the arrow keys also drive the move list, the typed move box (the `/` key), the replay bar (Left, Right, Home, End) and the 3D room's monitor. Remote-only mode is in [[Gameplay and Rendering|Gameplay-and-Rendering]].

## Moving between pages without a flash

- Every button into a game (Play AI, Accept, Continue current game, Open games) and the game's Home and Settings links say **Loading** and fill up as the game's images load, then go to the page. They go after 8 seconds anyway. Cmd- or ctrl-click still opens a new tab. The code is `startLoading()`, `goToPage()`, `stopLoading()` and `startGameLinks()` in `client/src/js/pages/utils/index.js`.
- Each page starts hidden (`class="loadingPage"` on `<html>`) and fades in once it's drawn, using a cross-document view transition (`@view-transition`). The play page waits for the board. There's an 8-second fallback.
- Coming back to a page the browser kept in its back/forward cache puts the Loading button back, and a game page reloads, because its render loop had stopped.

Home and the guest page also call `preloadImages()` as soon as they open, so the game's sprites are already in the browser cache. The assets carry a `Cache-Control: public, max-age=86400` header (`deploy/upload-assets.sh`).

Each page's first step is `startErrorReports()`, which sends uncaught errors, rejected promises, 5xx answers and failed requests to `POST /api/client-errors`, at most 10 different ones per page load.
