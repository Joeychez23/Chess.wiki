The [issues list](https://github.com/Joeychez23/Chess/issues) is always current. This page was written on 2026-12-05 from the open issues, at v1.42.0. Labels: an `area:` label (`interface`, `rules`, `community`, `learning`, `platform`) and a `priority` label (2 core, 3 features, 4 major systems, 5 last). Bugs carry a `bug priority` label.

Parent issues of shipped features stay open until the release to `main`, so they show in the issues list even though the feature is live. Only follow-ups (bugs, tests, polish) are listed under Follow-ups below.

## Shipped

- **Chat, notifications, premoves, spectating, profiles, the leaderboard and Spanish** (v1.25.0). See [[Social]], [[Languages]], [[Chess Cards|Chess-Cards]] and [[3D Board|3D-Board]]. Spanish is switched off until it is finished (v1.31.1, [#612](https://github.com/Joeychez23/Chess/issues/612)).
- **Timed games** (v1.26.0): [#85](https://github.com/Joeychez23/Chess/issues/85) with #125 to #129. See [[Play Online|Play-Online]].
- **Analysis board** with Stockfish in the browser and engine lines (v1.27.0): [#90](https://github.com/Joeychez23/Chess/issues/90), #145, #146 and #148. Max depth is a 10 to 30 slider (v1.38.0, v1.42.0, [#619](https://github.com/Joeychez23/Chess/issues/619)). See [[Analysis and Review|Analysis-and-Review]].
- **Play online** matchmaking (v1.28.0): [#86](https://github.com/Joeychez23/Chess/issues/86) with #130 to #133.
- **Game review** (v1.29.0): [#91](https://github.com/Joeychez23/Chess/issues/91) with #149 to #152.
- **Opening explorer** (v1.30.0): [#93](https://github.com/Joeychez23/Chess/issues/93), #156 and #157.
- **Puzzles** (v1.31.0): [#87](https://github.com/Joeychez23/Chess/issues/87) with #134 to #137. See [[Puzzles]].
- **Themes** Classic, Olympus, Armory and Club (v1.32.0 and v1.33.0): [#92](https://github.com/Joeychez23/Chess/issues/92), #153, #154 and #155. See [[Themes]].
- **Site bar, Home redesign, the Experimental page, the board menu overlay and the side panel** (v1.34.0 to v1.40.2), and a 2D board by default (v1.36.0). See [[Pages and Navigation|Pages-and-Navigation]].

## Planned features

### Clubs & Forums

- [#94](https://github.com/Joeychez23/Chess/issues/94) Clubs, forums, blogs
- [#158](https://github.com/Joeychez23/Chess/issues/158) Clubs
- [#159](https://github.com/Joeychez23/Chess/issues/159) Forums
- [#160](https://github.com/Joeychez23/Chess/issues/160) Blogs
- [#161](https://github.com/Joeychez23/Chess/issues/161) Moderation tools
- [#162](https://github.com/Joeychez23/Chess/issues/162) Storage and pages for community content

### Tournaments

- [#97](https://github.com/Joeychez23/Chess/issues/97) Tournaments (arena, Swiss)
- [#172](https://github.com/Joeychez23/Chess/issues/172) Tournament creation and scheduling
- [#173](https://github.com/Joeychez23/Chess/issues/173) Arena pairing and scoring
- [#174](https://github.com/Joeychez23/Chess/issues/174) Swiss pairing and tie-breaks
- [#175](https://github.com/Joeychez23/Chess/issues/175) Live standings
- [#176](https://github.com/Joeychez23/Chess/issues/176) Running many games at once

### Lessons

- [#95](https://github.com/Joeychez23/Chess/issues/95) Lessons, courses, videos
- [#163](https://github.com/Joeychez23/Chess/issues/163) Lesson format and player
- [#164](https://github.com/Joeychez23/Chess/issues/164) Write the first course
- [#165](https://github.com/Joeychez23/Chess/issues/165) Videos
- [#166](https://github.com/Joeychez23/Chess/issues/166) Track lesson progress

### Anti-Cheat

- [#98](https://github.com/Joeychez23/Chess/issues/98) Anti-cheat
- [#177](https://github.com/Joeychez23/Chess/issues/177) Basic engine-match flag
- [#178](https://github.com/Joeychez23/Chess/issues/178) Statistical model across games
- [#179](https://github.com/Joeychez23/Chess/issues/179) Review queue and actions
- [#180](https://github.com/Joeychez23/Chess/issues/180) Client-side signals

### App Stores

- [#88](https://github.com/Joeychez23/Chess/issues/88) App Store / Play Store apps
- [#138](https://github.com/Joeychez23/Chess/issues/138) Capacitor wrapper
- [#139](https://github.com/Joeychez23/Chess/issues/139) Auth0 sign-in inside the app
- [#140](https://github.com/Joeychez23/Chess/issues/140) iOS build and App Store release
- [#141](https://github.com/Joeychez23/Chess/issues/141) Android build and Play Store release

### Membership

- [#89](https://github.com/Joeychez23/Chess/issues/89) Paid membership
- [#142](https://github.com/Joeychez23/Chess/issues/142) Stripe Checkout and billing portal
- [#143](https://github.com/Joeychez23/Chess/issues/143) Stripe webhooks
- [#144](https://github.com/Joeychez23/Chess/issues/144) Lock features behind membership

### Variants

- [#96](https://github.com/Joeychez23/Chess/issues/96) Other variants (crazyhouse, 3-check, etc.)
- [#167](https://github.com/Joeychez23/Chess/issues/167) Fairy-Stockfish in the engine API
- [#168](https://github.com/Joeychez23/Chess/issues/168) Variant rules on the server and client
- [#169](https://github.com/Joeychez23/Chess/issues/169) Three-check
- [#170](https://github.com/Joeychez23/Chess/issues/170) Crazyhouse
- [#171](https://github.com/Joeychez23/Chess/issues/171) Choosing a variant
- [#467](https://github.com/Joeychez23/Chess/issues/467) Maybe: Chess Cards mode where only king against king is a draw by material
- [#476](https://github.com/Joeychez23/Chess/issues/476) Maybe: Chess Cards card variants, where a higher rarity gives a stronger effect or a lighter debuff
- [#466](https://github.com/Joeychez23/Chess/issues/466) Chess Cards: Second Wind as a possible future passive card

## Follow-ups on shipped features

### Timed games and Play online

- [#561](https://github.com/Joeychez23/Chess/issues/561) A stale read can replace a correct clock timer with an older one
- [#562](https://github.com/Joeychez23/Chess/issues/562) A move that lost on time says "That move wasn't accepted" beside the result
- [#564](https://github.com/Joeychez23/Chess/issues/564) A forfeit or agreed draw can save a slightly wrong final clock when a move lands at the same instant
- [#565](https://github.com/Joeychez23/Chess/issues/565) A route whose own read closes the game on time refuses without saying it timed out
- [#566](https://github.com/Joeychez23/Chess/issues/566) Lag compensation has no quota
- [#575](https://github.com/Joeychez23/Chess/issues/575) Matchmaking: a missing player row ends both seekers' searches
- [#576](https://github.com/Joeychez23/Chess/issues/576) Matchmaking: a match request that times out can leave a game nobody is told about
- [#577](https://github.com/Joeychez23/Chess/issues/577) Matchmaking: the busy check and the game's creation are not one write
- [#578](https://github.com/Joeychez23/Chess/issues/578) Matchmaking: no cost for players who let games abort over and over
- [#579](https://github.com/Joeychez23/Chess/issues/579) Matchmaking: the seek socket wiring has untested paths
- [#580](https://github.com/Joeychez23/Chess/issues/580) An aborted game's PGN says it was a draw
- [#581](https://github.com/Joeychez23/Chess/issues/581) A rematch of an online game has no abort rule
- [#583](https://github.com/Joeychez23/Chess/issues/583) Matchmaking: the last-opponent and blocked-pair maps never shrink

### Analysis board

- [#568](https://github.com/Joeychez23/Chess/issues/568) 3D room on the analysis board
- [#569](https://github.com/Joeychez23/Chess/issues/569) Copy the FEN and export the PGN from the analysis board
- [#570](https://github.com/Joeychez23/Chess/issues/570) A set position's castling rights and en passant square aren't checked against the pieces
- [#571](https://github.com/Joeychez23/Chess/issues/571) The analysis board waits forever on an engine that never answers
- [#572](https://github.com/Joeychez23/Chess/issues/572) Keyboard focus is lost after playing an engine line into a finished position
- [#574](https://github.com/Joeychez23/Chess/issues/574) Variations on the analysis board
- [#147](https://github.com/Joeychez23/Chess/issues/147) GPL compliance for shipping Stockfish (the Licenses page and a README section exist; the issue is still open)
- [#620](https://github.com/Joeychez23/Chess/issues/620) Max depth slider: check it on a real phone in the board menu
- [#621](https://github.com/Joeychez23/Chess/issues/621) Max depth slider: check the thumb and focus ring in Firefox and Safari

### Game review

- [#584](https://github.com/Joeychez23/Chess/issues/584) Draw the engine's best-move arrow on the 3D board
- [#585](https://github.com/Joeychez23/Chess/issues/585) View button words can be stale on a ?review=1 replay
- [#586](https://github.com/Joeychez23/Chess/issues/586) A single engine blip during a review trips the STOCKFISH FAILED alarm
- [#587](https://github.com/Joeychez23/Chess/issues/587) A reviewed game's item grows by up to about 29 KB
- [#588](https://github.com/Joeychez23/Chess/issues/588) The review page's rate-limit message talks about hints
- [#589](https://github.com/Joeychez23/Chess/issues/589) Signing in from a /replay/:gameId?review=1 link drops ?review=1
- [#590](https://github.com/Joeychez23/Chess/issues/590) An underpromotion is marked best when it lands on the engine's squares
- [#591](https://github.com/Joeychez23/Chess/issues/591) The evaluation graph is mouse only
- [#592](https://github.com/Joeychez23/Chess/issues/592) The review queue keeps working on games nobody is waiting for
- [#593](https://github.com/Joeychez23/Chess/issues/593) Tests still missing
- [#594](https://github.com/Joeychez23/Chess/issues/594) Review links show for games that can't be reviewed

### Opening explorer

- [#595](https://github.com/Joeychez23/Chess/issues/595) No tests for the replay and analysis board wiring
- [#596](https://github.com/Joeychez23/Chess/issues/596) stop() cancels but a later step or click starts it again
- [#597](https://github.com/Joeychez23/Chess/issues/597) Positions with impossible castling rights or material reach Lichess as sent
- [#598](https://github.com/Joeychez23/Chess/issues/598) Screen readers hear "1 games" for a move with one game
- [#599](https://github.com/Joeychez23/Chess/issues/599) On a replay nothing says why one move is a button
- [#600](https://github.com/Joeychez23/Chess/issues/600) The gap between Lichess requests is a guess
- [#601](https://github.com/Joeychez23/Chess/issues/601) Focus can jump into the panel after a clicked move's answer goes stale
- [#602](https://github.com/Joeychez23/Chess/issues/602) Not reachable in the 3D room

### Puzzles

- [#603](https://github.com/Joeychez23/Chess/issues/603) The answer can be learned before a rated attempt
- [#604](https://github.com/Joeychez23/Chess/issues/604) Changing the theme with a puzzle open shows the old puzzle under the new theme
- [#605](https://github.com/Joeychez23/Chess/issues/605) No test of the page route and the route middleware
- [#606](https://github.com/Joeychez23/Chess/issues/606) A band can be passed over though it still has untried puzzles
- [#607](https://github.com/Joeychez23/Chess/issues/607) Two puzzles in one band can get the same pick key
- [#608](https://github.com/Joeychez23/Chess/issues/608) GET /api/chess/puzzle/next writes for a signed in player
- [#609](https://github.com/Joeychez23/Chess/issues/609) 2D board only
- [#610](https://github.com/Joeychez23/Chess/issues/610) No rating for guests, and the rating deviation never grows while a player is away
- [#611](https://github.com/Joeychez23/Chess/issues/611) Checks that need a real page

### Side panel and fonts

- [#614](https://github.com/Joeychez23/Chess/issues/614) Side panel redesign: check a game page with chat in the browser
- [#615](https://github.com/Joeychez23/Chess/issues/615) Side panel redesign: check the panel on a real phone (390px)
- [#616](https://github.com/Joeychez23/Chess/issues/616) Side panel redesign: check narrow desktop windows at their real size
- [#622](https://github.com/Joeychez23/Chess/issues/622) Every element defaults to Trirong, a font no page loads

### Chat

- [#535](https://github.com/Joeychez23/Chess/issues/535) Chat box stops at 100 emoji: maxlength counts UTF-16 units, the server counts characters
- [#536](https://github.com/Joeychez23/Chess/issues/536) Blocked players with no username or a deleted account can't be listed or unblocked
- [#537](https://github.com/Joeychez23/Chess/issues/537) A report with "Block this player too" doesn't refresh either player's Home
- [#538](https://github.com/Joeychez23/Chess/issues/538) Chat word filter: spaced-out and stretched words pass, joined emoji are split
- [#539](https://github.com/Joeychez23/Chess/issues/539) Report list is a table Scan with untested paging
- [#540](https://github.com/Joeychez23/Chess/issues/540) Chat panel: keyboard and focus polish
- [#541](https://github.com/Joeychez23/Chess/issues/541) Chat: cases never run in a browser, and tests that only read the source
- [#549](https://github.com/Joeychez23/Chess/issues/549) Chat word filter: add a Spanish word list

### Notifications

- [#542](https://github.com/Joeychez23/Chess/issues/542) Web manifest has no icons
- [#545](https://github.com/Joeychez23/Chess/issues/545) Notifications box on the settings page: small polish
- [#546](https://github.com/Joeychez23/Chess/issues/546) Notifications: small hardening and missing tests
- [#548](https://github.com/Joeychez23/Chess/issues/548) Notifications: checks that need real services and a browser

### Premoves

- [#525](https://github.com/Joeychez23/Chess/issues/525) A piece picked up while your own move is saving is put down when the save returns (fixed in v1.41.0)
- [#526](https://github.com/Joeychez23/Chess/issues/526) Clicking the piece you just moved, while it saves, cancels a queued premove
- [#527](https://github.com/Joeychez23/Chess/issues/527) A recapture premove can't be made by clicking (fixed in v1.41.0 for 2D, not yet 3D)
- [#528](https://github.com/Joeychez23/Chess/issues/528) Escape doesn't cancel a queued premove with a mouse or keyboard
- [#529](https://github.com/Joeychez23/Chess/issues/529) The opponent's knight hop is drawn over the 2D promotion picker for a moment
- [#530](https://github.com/Joeychez23/Chess/issues/530) refreshData's error path leaves a promotion picker and the selection set
- [#531](https://github.com/Joeychez23/Chess/issues/531) Premoves: two small things to tidy
- [#532](https://github.com/Joeychez23/Chess/issues/532) Tests: gaps on the premove input handlers and the 3D wiring
- [#563](https://github.com/Joeychez23/Chess/issues/563) The 5-second poll while the socket is down can replay the player's own move

### Profiles and leaderboard

- [#507](https://github.com/Joeychez23/Chess/issues/507) Tests: the profile and leaderboard pages have no DOM-level test
- [#508](https://github.com/Joeychez23/Chess/issues/508) Tests: can_replay is only checked for a viewer who played white
- [#509](https://github.com/Joeychez23/Chess/issues/509) Tests: Home's challenge link isn't checked to fill the form after Home is drawn
- [#511](https://github.com/Joeychez23/Chess/issues/511) Leaderboard can list fewer than 50 players
- [#512](https://github.com/Joeychez23/Chess/issues/512) Tests: the profile and leaderboard rate limit has no 429 test

### Spectating

- [#515](https://github.com/Joeychez23/Chess/issues/515) Spectator board can lock when a slide never lands (fixed in v1.41.0)
- [#516](https://github.com/Joeychez23/Chess/issues/516) Live Games and Watch can show a game that already ran out of time (fixed in v1.41.0)
- [#517](https://github.com/Joeychez23/Chess/issues/517) 3D monitor tells a spectator to type resign first
- [#518](https://github.com/Joeychez23/Chess/issues/518) A game closed on time by a spectator's read isn't announced to the players (fixed in v1.41.0)
- [#519](https://github.com/Joeychez23/Chess/issues/519) A signed-out /watch/ with no game id is treated as a guest's game
- [#520](https://github.com/Joeychez23/Chess/issues/520) Spectators don't see a standing draw offer or takeback request
- [#521](https://github.com/Joeychez23/Chess/issues/521) A lazy require and an unused export to tidy
- [#522](https://github.com/Joeychez23/Chess/issues/522) Tests: gaps on the spectator board and the Watch buttons (client)
- [#523](https://github.com/Joeychez23/Chess/issues/523) Tests: gaps on who has a game to watch and the live index (data service)
- [#524](https://github.com/Joeychez23/Chess/issues/524) Tests: gaps on watch-game and the watch page (server)
- [#567](https://github.com/Joeychez23/Chess/issues/567) A spectator whose socket is down sees no moves or result until it reconnects
- [#582](https://github.com/Joeychez23/Chess/issues/582) The watch page shows no names or ratings by the clocks

### Languages

- [#612](https://github.com/Joeychez23/Chess/issues/612) Finish the Spanish implementation before turning it back on
- [#547](https://github.com/Joeychez23/Chess/issues/547) Settings routes send the player's own id back in their message
- [#550](https://github.com/Joeychez23/Chess/issues/550) Translation helper: small edge cases in t() and the merged word list
- [#551](https://github.com/Joeychez23/Chess/issues/551) Spanish server messages: English left inside some sentences, "1 segundos", generic rate-limit text
- [#552](https://github.com/Joeychez23/Chess/issues/552) Translation tests: two checks that cannot fail
- [#553](https://github.com/Joeychez23/Chess/issues/553) Switching language on the game page reloads mid-game without the leave cleanup
- [#554](https://github.com/Joeychez23/Chess/issues/554) Spanish: manual checks before release
- [#555](https://github.com/Joeychez23/Chess/issues/555) Script to draft a new language's files with a translation API
- [#556](https://github.com/Joeychez23/Chess/issues/556) Language choice: browser Translate undoes it, an inferred account language follows you, and English visitors download the Spanish text

### Chess Cards

- [#490](https://github.com/Joeychez23/Chess/issues/490) The Card Guy name tag overlaps the player's Board Effects pile
- [#492](https://github.com/Joeychez23/Chess/issues/492) Browser checks still to run on a real card game
- [#494](https://github.com/Joeychez23/Chess/issues/494) Card Guy: his guess of what he can't see is uniform and has no memory
- [#495](https://github.com/Joeychez23/Chess/issues/495) Card Guy: refusals under fog cost a whole turn of thinking each
- [#496](https://github.com/Joeychez23/Chess/issues/496) Card Guy: the card duel is decided by fixed piece values, not by the position
- [#498](https://github.com/Joeychez23/Chess/issues/498) Card Guy: he rerolls his passive almost every turn once 3 are waiting
- [#500](https://github.com/Joeychez23/Chess/issues/500) Card Guy: the search is one action deep with a 24-board budget
- [#501](https://github.com/Joeychez23/Chess/issues/501) Card Guy: the card score is flat starting weights
- [#502](https://github.com/Joeychez23/Chess/issues/502) Card Guy: the level only weakens plain moves, card actions are always seen

### Other

- [#510](https://github.com/Joeychez23/Chess/issues/510) A guest's finished AI game makes one write that always fails
- [#573](https://github.com/Joeychez23/Chess/issues/573) The Terraform README says assets are cached for a year, the upload script sets one day
