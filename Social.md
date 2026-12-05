Everything on this page needs a signed-in player. Guests only play the AI.

## Usernames
- A player picks a username on the settings page (`PUT /api/user/username`). It is 3 to 20 letters, numbers, `_` or `-` (`server/utils/username.js`). A taken name returns 409.
- A signed-in player with no username is sent to `/settings` from `/`.
- Other players only ever see usernames, never ids or emails.
- Home searches usernames by prefix (`GET /api/user/search?q=`, 2 to 20 characters).

## Friends
- Routes: `POST /api/user/friends/<action>` with `{ username }`, where action is `request`, `accept`, `decline`, `cancel`, `remove`, `block` or `unblock`. `GET /api/user/friends` lists friends, who is online and pending requests.
- Both players' rows are saved and both are told over Socket.IO, so Home updates without a reload.

## Invites and challenge links
- A friend game starts from an invite to a friend (accepted or declined on Home) or from a challenge link, `/play/:gameId`. Someone not in the game who opens the link gets the join screen, which joins the open seat or says it is taken.
- An invite sets the color, the time limit, takebacks (up to 3 accepted per game, or off), and whether spectators are allowed. The time limit is either a move limit (1, 3 or 7 days per move) or a chess clock (1+0, 3+2, 5+0, 10+0 or 15+10). A clock game has no takebacks and no move limit. The server keeps the clocks, and the same settings carry into a rematch.
- A challenge link takes the same settings as an invite.

## Play online
- Home's Play online box has the five clocks. Pressing one searches for an opponent near your rating, and both players go to the game when matched. See [[Play-Online]].
- A match is a friend game marked online. It uses the clocks, ratings, chat, spectators and rematch of any friend game, and it takes your one friend game slot. Pressing a clock while a friend game is open asks first, and the second press forfeits that game.
- Each side has 30 seconds for its first move. Past that the game is aborted with no record and no rating change.

## Ratings
- Every player starts at 1500 (Elo). Finished friend games change it. AI games, games from a set position, aborted games and games that end before both sides moved do not (`server/utils/rating.js`).
- The rating shows "?" for the first 10 rated games. K is 40 while provisional and 20 after. The floor is 100.

## Profiles and leaderboard
- `/u/:username` shows rating, puzzle rating, record, recent games and a rating history (`GET /api/user/profile/:username`, 404 for an unknown name). A viewer can open a finished game of their own in replay from it.
- `/leaderboard` lists the 50 highest rated players with 10 or more rated games (`GET /api/user/leaderboard`). It can list fewer than 50 ([#511](https://github.com/Joeychez23/Chess/issues/511)).
- Both routes are rate limited (429).

## Spectating
- A signed-in player who is not in the game can watch a friend game at `/watch/:gameId`, read-only. Players of the game are sent to `/play/:gameId`.
- A game can be watched while it is going and for 10 minutes after it ends, if the inviter left spectators on. Never AI games, Chess Cards games or unanswered invites (`watchable` in `data-service/utils/games.js`).
- `/live` lists the friend games being played, newest move first. Home's friends list and profiles show a Watch button for a friend in a game. A game that has already run out of time, by its deadline, its clock or its abort time, is left off both.
- A clock game shows both clocks on the watch page.
- Spectators join over the `watch-game` socket event, hear the game's events without the players' ids, and do not see chat. The players see a count of watchers.

## Chat
- Two players of an accepted friend game chat from the Chat tab in the side panel, or from the game menu when the panel has no room. Not in AI games, Chess Cards games or unanswered invites.
- Over Socket.IO event `chat`. Messages are up to 200 characters, the last 200 are kept with the game.
- Four quick messages: Good luck, Good game, Nice move, Thanks. They skip the filter.
- Filter (`server/utils/chatFilter.js`): invisible characters removed, links become `[link]`, listed words are starred out (English list only, [#549](https://github.com/Joeychez23/Chess/issues/549)).
- Limits (`server/utils/chatLimits.js`): one second between messages, 8 per 20 seconds, and the same text is refused for 30 seconds.
- Settings: chat `on`, `quick` (quick messages only) or `off` (`PUT /api/user/settings/chat`). A player can mute the other player, and the Chat tab shows an unread count.
- Report: reasons `abuse`, `spam`, `cheating`, `other`, with an optional "Block this player too". Reports are read on `/reports`, which only ids in `ADMIN_PLAYER_IDS` can open.
- Block and unblock are among the friend actions.

## Notifications
Three events, each with an email and a push switch (six in all) on the settings page, saved with `PUT /api/user/settings/notify`:
- `turn`: it is your move in a friend game.
- `invite`: a friend invited you.
- `deadline`: a move's deadline is close, 4, 12 or 24 hours ahead for 1, 3 and 7 day games.

Email is sent through SES. Every email has an unsubscribe link (`/unsubscribe?t=`, `POST /api/notify/unsubscribe`) that turns the three email switches off with no sign-in.

Push uses Web Push with a VAPID key (`GET /api/notify/key`, `null` while push is off). The browser's subscription is saved with `POST /api/notify/push`, removed with `/push/remove` and checked with `/push/check`. A player can have push on 5 devices. The service worker is `client/src/sw.js`. On an iPhone, push works once the site is added to the Home Screen.

Emails and push are written in the account's language, see [[Languages|Languages]]. Spanish is switched off for now, and an account saved as Spanish goes back to English when its player next opens Home or Settings.

Related: [[Socket-IO|Socket-IO]], [[Pages-and-Navigation|Pages-and-Navigation]], [[Data-Model|Data-Model]].
