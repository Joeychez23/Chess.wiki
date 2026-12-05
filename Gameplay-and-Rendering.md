A game is drawn in one of two views: the 2D canvas (this page) or the 3D board ([[3D Board|3D-Board]]). `renderCanvas()` (`client/src/js/gameplay/index.js`) sets up the canvas and runs the loop; the rest is split into modules that share one `game` state object (`gameplay/state`). `gameplay/renderer` picks the view and keeps the 3D board in step with the game. The view is saved in localStorage (`VIEW`): a game starts in 2D until the player picks 3D, and a saved 3D stays 2D on a phone or tablet. The analysis board and the puzzles page are 2D only.

[[Chess Cards|Chess-Cards]] games run through `gameplay/cards/` on the 3D board instead of the chess code below. The pieces, board, table and highlights follow the player's theme ([[Themes]]).

## Startup

1. `preloadImages()` loads every sprite in `client/src/js/gameplay/sprites/index.js`. `imageProgress()` reports how many have loaded, and `renderCanvas()` checks every 100 ms until they all have.
2. `startGame()` loads the game (`setInitialData()`), joins the Socket.IO room for friend games (or `watch-game` for a spectator), and starts `renderLoop()`.
3. `handleInitialData()` reads the server's board, your color and the piece-facing lists. Playing black flips the board so you're always at the bottom (Flip Board turns it).

## The 2D render loop

`renderLoop()` runs on `requestAnimationFrame` and only draws when something changes (`refresh` is set or a slide is in progress). On the AI's turn it asks the server for the AI's move (`playAi()`) and slides it in.

Each frame draws:

- The table shadow, the board shadow and the board (`renderBoard()`), which also sizes everything for the window (see Layouts below).
- Each square's piece in three layers: reflection, shadow and the piece (`renderPiecesToBoard()`).
- Highlights: the squares the selected piece can move to, moves that take a piece, a king in check, and the Hint's move.
- Your right-click marks (a ring) and arrows.
- The taken-piece trays and the material count.
- While a piece slides, the pieces in front of it again, so it passes behind them correctly.

## Sprites

The code refers to sprites by their index in `SPRITES` (`wFrontKingImg = 5`). New sprites go at the end so existing numbers don't move.

| Numbers | What |
| --- | --- |
| 0 to 4 | Table, table shadow, board, board shadow, `raw-board.png` (only its size is used, to find the squares inside the wood border) |
| 5 to 12, 27 to 34 | White and black pieces, front view. Bishops come in a dark-square and a light-square version; knights face left or right |
| 13 to 26, 35 to 48 | Shadows and reflections for those |
| 49 to 51 | Move, takeable and check highlights |
| 52 to 57 | Table props (coffee, cards, candle) and their shadows |
| 58 to 87 | Back views of the pieces, with shadows and reflections |

The images aren't in the repo; they're served from S3 through CloudFront (see [[Getting Started|Getting-Started]]).

## Which way pieces face

- **Knights** face left or right, the way they last moved.
- **Kings, queens, bishops and rooks** face up or down the board, the way they last moved up or down. A sideways move keeps their facing.
- **Pawns** always face the opponent: yours show their backs, the opponent's their fronts.

The server keeps each piece's facing (`w_knight`, `b_knight`, `w_piece`, `b_piece`) and updates it on every move in `validateMove()` (`server/utils/validate.js`), so it survives a reload. The 3D board uses the same lists. See [[Data Model|Data-Model]].

## Moving

- **Drag and drop**, or **click** a piece and then a square. Legal moves are highlighted.
- **Typed moves:** the `/` key or the menu's Type a Move opens a box at the top right. chess.js reads what you type (`e4`, `Nf3`, `O-O`), the box lists the legal moves as you type, and the move slides like a clicked one. Escape or the menu closes it.
- **Touch:** a finger down is a hover plus a mouse-down, moving far enough makes it a drag, and lifting it is a mouse-up plus a click. Only the first finger counts. iOS only plays audio started by a tap, so the first tap plays the move sound muted once (`unlockAudio()`).
- **Remote-only mode:** with `REMOTE_ONLY` on (`client/src/js/pages/play/index.js`, off in the build), the arrow keys move a cursor over the board and the menu, and Enter picks up, drops and presses (`input/keys.js`).
- **Marks and arrows:** a right click on a square rings it, a right drag between squares draws an arrow, a left click clears them.
- **Promotion:** when a pawn reaches the last rank, a taken-piece tray turns into a picker with the four pieces and you click the one you want. On the 3D board the room deals promotion cards instead.

Once you've played a move the board locks until the server answers and the opponent has moved. A piece you picked up by clicking while your own move was saving stays picked up when the save returns, so your next click queues the premove.

## Premoves

On the opponent's turn, dropping a piece queues one premove (`gameplay/premove/`) instead of sending a move. A piece can be premoved to any square its shape reaches on an empty board, which includes a recapture onto a square your own piece stands on. With a piece in hand, clicking another of your own pieces queues that recapture when the held piece can capture there and an opponent's piece attacks the square right now (a pawn's push and castling never count); any other click on your own piece switches the selection. The 3D board does not have the click yet. When the opponent's move lands, the premove plays if it is legal in the new position and is dropped silently if it isn't. A left click clears it. Premoves are off in replays, spectator boards, Chess Cards games and while a new board loads.

## Takebacks

The menu's Takeback undoes moves.

- **AI games** (guests too): no request and no limit. It takes back your last move and the AI's reply, or only your move if the AI hasn't replied.
- **Friend games:** the first press sends a request and the opponent sees Accept Takeback and Decline Takeback. One request per move; the next move cancels it. It takes back one move if the player who asked just moved, two if the opponent already replied. Takebacks per game (up to 3) are set when the invite is sent, and the item is off when they're used up or disallowed.

## Draw offers

Offer Draw sends one offer per player per move; the next move ends it. In a friend game the opponent sees Accept Draw and Decline Draw. Against the AI the answer is immediate: always accepted until both sides have moved once, then accepted when the engine's win chance for the AI is 50% or less. An accepted draw ends the game with the reason `agreement`.

## Hints and the eval bar

Both ask the engine through `POST /api/chess/game/:gameId/analysis` (depth 12, at most 800 ms, cached by position), which only answers for AI games and finished games; a hint in a friend game that's going would be cheating (`gameplay/analysis/`).

- **Hint** (AI games while they're going) highlights a good move on your turn until the next move.
- **Eval bar** (AI games and finished games; Turn Eval Bar in the menu) is an HTML bar beside the board showing who is ahead, and follows each move. In the 3D room the page's bar is off and the monitor's Systems window shows the evaluation graph instead.

## Move list, opening and captured pieces

- **Side panel:** the Moves panel (`gameplay/movelist/`) sits left of the board, 340px wide, with numbered moves in 14px type, scrolled to the newest. When there is less than 260px free it moves into the board menu as its first tab. Its parts are split by thin lines, and the Opening explorer and Load FEN or PGN folds at its foot remember whether they were left open. It has its own keyboard focus: Up, Down, Home and End move between rows. In friend games with chat, the Moves and Chat tabs are its head (see [[Social]]). In a replay, the current move is highlighted and a click jumps to it. On the analysis board and the puzzles page the same panel holds the engine ([[Analysis and Review|Analysis-and-Review]]) or the puzzle ([[Puzzles]]).
- **Opening name:** "B90 Sicilian Defense: Najdorf Variation" style, shown once a position matches the openings data.
- **Taken pieces:** worked out from the move history, so a promoted piece counts as the piece it became. `renderTakenPieces()` draws them in trays beside the board, three to a row on wide screens, with a material count. On 3D they stand in piles on the desk.
- **Download PGN** in the menu saves the game's moves.
- **Time limit:** a friend game with days per move shows the time left on the move; running out ends the game with the reason `timeout`.
- **Clocks:** a timed friend game draws both clocks over the board (`gameplay/clock/`), with tenths and a beep under ten seconds. See [[Play Online|Play-Online]].

## Replay and spectating

- **Replay** (`/replay/:gameId`, `gameplay/replay/`): a finished game on a read-only board with a bar under it (first, back, forward, last). Left, Right, Home and End (A and D too) step through it, pieces slide forward and back, and the move list's rows jump. The replay works in 2D and 3D, and the eval bar shows on a finished game. It links to the analysis board (Analyze) and holds the opening explorer and the game review, which comes up in 2D ([[Analysis and Review|Analysis-and-Review]]).
- **Watching** (`/watch/:gameId`, `gameplay/watch/`): a read-only board from white's side that follows a friend game over the socket. One new move slides in, anything else is set at once, the result shows when it ends and a rematch moves the page to the new game. Players see "N watching". A timed game shows both clocks.

## Animations

- **Slides:** a moved piece slides about 9 frames per square, then the move is sent or finished. The move sound plays at the end (one sound, `piece-jump.mp4`; Turn Sound in the menu saves `SOUND` in localStorage).
- **Knight hop:** a knight rises and falls on an arc, and its shadow and reflection slide out from under it.
- **Restart and Rematch:** the old board stays on screen while the new game loads, and the button says Loading. Then every piece slides from where it was back to its starting square over 800 ms. Pieces are paired by color and type, closest first, and bishops stay on their square color.

## Layouts

`renderBoard()` sizes the board from the window every frame and draws at the device's pixel ratio (up to 2):

- **Wide landscape:** a large or medium board, with the taken pieces to its right.
- **Small landscape and narrow screens:** the board is sized by the height or width, with the taken pieces above and below it.
- **Portrait (phones):** the board fills the width, leaving room for the trays above and below.
- **From 1000px wide:** the board moves right just far enough to leave the side panel its column, centred in the space beside it, and shrinks a little only when that space is narrower than the board. Under 1000px nothing changes. The squares, coordinates, trays and clicks move with it.

The eval bar, move list and bot display are HTML over the canvas, placed by `renderBoard()`.

## The AI's bot

In an AI game a bot sits beside the board (`gameplay/bots/`): an avatar, a name and lines it says at moments such as a capture, a check or the end of the game. In 3D the same moments change the face on the room's monitor. See [[3D Board|3D-Board]].

## Function guide

| Module (`gameplay/`) | What it holds |
| --- | --- |
| `index.js` | `renderCanvas()`, `startGame()`, `renderLoop()` |
| `images`, `sprites` | `preloadImages()`, `imageProgress()`, the sprite urls and numbers |
| `layout` | `renderBoard()`, resize |
| `draw` | pieces, highlights, slides, trays, marks and arrows, which way pieces face |
| `animate` | slide positions, knight hop, restart slides |
| `moves`, `user`, `ai` | loading the game, sending moves, the AI's and a friend's moves |
| `input` | mouse, touch, keys and remote-only handlers |
| `premove`, `movebox`, `movelist` | premoves, the typed move box, the move list |
| `menu` | menu buttons, offers (`offers.js`), forfeit and rematch (`endGame.js`), game over |
| `analysis`, `captures`, `replay`, `watch` | hint and eval bar, taken pieces, the replay viewer, the spectator board |
| `freeboard`, `engine`, `explorer`, `review` | the analysis board and its panel, the browser Stockfish (UCI), the opening explorer, the game review |
| `puzzle`, `clock`, `themes` | the puzzle board and rules, the chess clocks, the theme list and file paths |
| `chat`, `status`, `bots` | the chat pane, the message area, the AI's bot |
| `renderer`, `three`, `monitor`, `cards` | the 2D/3D switch, the 3D board, the monitor's game side, Chess Cards |
| `validate` | every `/api/chess` and `/api/user` call |
