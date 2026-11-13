The server sends the page (`server/routes/pageRoutes.js`, `server/controllers/pageController.js`). It checks the same access-token cookie as the API, so the client never works out which page it should be on. Each page is its own `.html` and bundle (`client/src/js/pages/`), and the `.html` files are only sent through these routes, never as static files.

| Url | Page |
| --- | --- |
| `/` | Signed in: `home.html`. Signed out: `guest.html`. The access cookie only lasts as long as the token (15 minutes), so the guest page re-ups the session first and goes Home if it can |
| `/play/:gameId` | A signed-in player's game. Signed out, it goes through `/api/auth/resume` and comes back. A `PENDING` invite goes to `/`, since invites are answered on Home. Restart and Rematch swap the url to the new game's id |
| `/play` | The guest's game. Signed-in players are sent Home |
| `/settings` | Signed in: Username, Account, Default start settings and Delete my data. A player without a username lands here first |
| `/login` | Signed out: email and password, with Create account and Forgot password? opening Universal Login. Signed in, it goes to `?returnTo=` or `/` |

Anything else goes to `/`, and an unknown `/api` route gets a JSON `404`.

## Home (signed in)

Six boxes (`client/home.html`, `client/src/js/pages/home/index.js`):

- **Play the AI:** a level dropdown (8 levels with their approximate Elo) and a color dropdown (Random, White, Black). While you have an AI game open, it shows that game's board with **Continue current game**, and Play AI becomes **New game**, which forfeits the open game after a second press.
- **Play a friend:** your friend's username and your color. Typing a username lists the players it could be. While you have a friend game open, it shows its board with Continue current game, and sending or accepting an invite forfeits it after a second press.
- **Invites:** invites you've received, with Accept and Decline, and the one you sent, with Cancel invite. Each shows your color ("You play black (random)").
- **Your games:** your open games, e.g. "vs AI // Level 3 // You play white (random)".
- **Finished games:** your last 20 finished games, newest first, with Won, Lost or Draw and the reason. Each opens the game's final board.

Under the welcome, Home shows your rating. Every box shows usernames, and a Start position box (a FEN) is on Play the AI and Play a friend.

Home keeps its own Socket.IO connection (`watchGames()`) and redraws Play a friend, Invites and Your games whenever the server sends `games`. See [[Socket.IO|Socket-IO]].

## Guest homepage (signed out)

A picture of the board (`images/home/board.webp`), Sign in, and Play the AI with the same level and color dropdowns. A guest has one game: its id is saved in localStorage as `GUEST_GAME_ID`, the guest's player id is the same as the game id (so it never goes in the url), and New game resets it without a forfeit warning. While it's open, the guest page shows its board with Continue current game.

## Play page

`client/play.html` and `client/src/js/pages/play/index.js` find the player and the game, then start `renderCanvas()` (see [[Gameplay and Rendering|Gameplay-and-Rendering]]). A guest opening a bare `/play` with no game gets a new one with a random color at the default level.

## The menu

The three-line button in the top right opens and closes the menu on every page.

- On Home and the guest page it holds the page links.
- In a game it's the game menu: Resume, Restart (AI games) or Forfeit (friend games, with "Are you sure?"), Home, and Logout or Sign in. It opens with the result when the game ends, and Restart becomes Rematch in friend games. When either player is already in another friend game, the button reads Can't rematch.

## Moving between pages without a flash

Since [#181](https://github.com/Joeychez23/Chess/pull/181):

- Every button into a game (Play AI, Accept, Continue current game, Your games) and the game's Home and Settings links say **Loading** and fill up as the game's images load, then go to the page. They go after 8 seconds anyway. Cmd- or ctrl-click still opens a new tab. The code is `startLoading()`, `goToPage()`, `stopLoading()` and `startGameLinks()` in `client/src/js/pages/utils/index.js`.
- Each page starts hidden (`class="loadingPage"` on `<html>`) and fades in once it's drawn, using a cross-document view transition (`@view-transition`). Home and the guest page wait for their boxes and board pictures (`showPageWhenDrawn()`); the play page waits for the board. There's an 8-second fallback, and the table background shows from the first paint.
- Coming Back to a page the browser kept in its back/forward cache puts the Loading button back, and a game page reloads, because its render loop had stopped.

Home and the guest page also call `preloadImages()` as soon as they open, so the game's sprites are already in the browser cache. That only lasts once the S3 objects have a `Cache-Control` header; CloudFront's TTL is 0 and nothing sets one yet.
