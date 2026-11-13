Everything in a game is drawn on one canvas. `renderCanvas()` (`client/src/js/gameplay/index.js`) sets it up and runs the loop; since [#198](https://github.com/Joeychez23/Chess/issues/198) the rest is split into modules that share one `game` state object (`gameplay/state`).

## Startup

1. `preloadImages()` loads every sprite in `client/src/js/gameplay/sprites/index.js`. `imageProgress()` reports how many have loaded, and `renderCanvas()` checks every 100 ms until they all have.
2. `startGame()` loads the game (`setInitialData()`), joins the Socket.IO room for friend games, and starts `renderLoop()`.
3. `handleInitialData()` reads the server's board, your color and the piece-facing lists, and picks the draw function for your color. Playing black flips the board so you're always at the bottom.

## The render loop

`renderLoop()` runs about 33 times a second (`frameRate`), but only draws when `refresh` is set or a slide is in progress. On the AI's turn it asks the server for the AI's move (`playAi()`) and slides it in.

Each frame draws:

- The table shadow, the board shadow and the board (`renderBoard()`), which also sizes everything for the window (see Layouts below).
- Each square's piece in three layers: reflection (30% opacity), shadow (75%) and the piece (`renderPiecesToBoard()`).
- Highlights, drawn with the pieces: the squares the selected piece can move to (`move-highlight.png`), moves that take a piece (`takeable-highlight.png`), and a king in check (`check-highlight.png`).
- The taken-piece trays (`renderTakenPieces()`).
- While a piece slides, the pieces in front of it again, so it passes behind them correctly (`drawSlideBox()`, `drawPieceBelow()`).

## Sprites

The image number is the sprite's index in `SPRITES`, and the code refers to them by number (`wFrontKingImg = 5`). New sprites go at the end so existing numbers don't move.

| Numbers | What |
| --- | --- |
| 0–4 | Table, table shadow, board, board shadow, `raw-board.png` (only its size is used, to find the squares inside the wood border) |
| 5–12, 27–34 | White and black pieces, front view. Bishops come in a dark-square and a light-square version; knights face left or right |
| 13–26, 35–48 | Shadows and reflections for those |
| 49–51 | Move, takeable and check highlights |
| 52–57 | Table props (coffee, cards, candle) and their shadows, drawn at size 0 at the moment |
| 58–81 | Back views of kings, queens, bishops and rooks, with shadows and reflections |
| 82–87 | Back views of pawns, with shadows and reflections |

The images aren't in the repo; they're served from S3 through CloudFront (see [[Getting Started|Getting-Started]]).

## Which way pieces face

- **Knights** face left or right, the way they last moved (`handleKnightDirectionW()` / `handleKnightDirectionB()`). The server keeps each knight's last move in `w_knight` / `b_knight`, so this survives a reload.
- **Kings, queens, bishops and rooks** face up or down the board, the way they last moved up or down. A sideways move keeps their facing (`handlePieceDirectionW()` / `handlePieceDirectionB()`, saved as `w_piece` / `b_piece`).
- **Pawns** always face the opponent: yours show their backs, the opponent's their fronts (`handlePawnDirection()`).

The server updates the facing lists on every move in `validateMove()` (`server/utils/validate.js`): castling moves the rook's entry, a captured piece is cleared, and a promoted piece is added. See [[Data Model|Data-Model]].

## Moving

- **Drag and drop**, or **click** a piece and then a square. Holding the mouse on a piece for more than 3 frames makes it a drag. Legal moves are highlighted.
- **Touch:** a finger down is a hover plus a mouse-down, moving far enough makes it a drag, and lifting it is a mouse-up plus a click. Only the first finger counts. iOS only plays audio started by a tap, so the first tap plays the move sound muted once (`unlockAudio()`) so later AI and opponent moves can be heard.
- **Remote-only mode:** with `REMOTE_ONLY` on (`client/src/js/pages/play/index.js`), the arrow keys move a cursor over the board and the menu, and Enter picks up, drops and presses (`handleKeyPress()`).
- **Promotion:** when a pawn reaches the last rank, the taken-piece tray turns into a picker with one of each piece, and you click the one you want.

Once you've played a move the board locks (`opposingMove`) until the server answers and the opponent has moved.

## Animations

- **Slides:** a moved piece slides about 9 frames per square, then the move is sent (`updateUserStateSlide()`) or finished (`updateOpponentStateSlide()`). The move sound plays at the end.
- **Knight hop:** a knight rises and falls on an arc, half a square up at the middle, and its shadow and reflection slide out from under it (`handleKnightHop()`). It moves twice as fast along the long side of its L so both sides finish together.
- **Restart and Rematch:** the old board stays on screen while the new game loads, and the button says Loading. Then every piece slides from where it was back to its starting square over 800 ms (`RESTART_SLIDE_MS`). Pieces are paired by color and type, closest first, and bishops stay on their square color. A taken pawn fades in on its square, and a promoted piece fades out (`getRestartPieces()`, `startRestartSlide()`, `drawRestartSlide()`, added in [#183](https://github.com/Joeychez23/Chess/pull/183)).

## Layouts

`renderBoard()` sizes the board from the window every frame and draws at the device's pixel ratio (up to 2) so it's sharp on phones:

- **Wide landscape:** a large or medium board, with the taken pieces to its right (`widthGreater`).
- **Small landscape and narrow screens:** the board is sized by the height or width, with the taken pieces above and below it.
- **Portrait (phones):** the board fills the width, leaving room for the trays above and below.

The squares are found from the size difference between `chess-board.png` and `raw-board.png`, and `xBoardShadowRatio` nudges them to line up with the board image.

## Taken pieces

`setTakenPieceArr()` works out what's been taken by comparing what's on the board with the starting counts, and `renderTakenPieces()` draws them in squares beside the board, three to a row on wide screens. Kings, queens, bishops, knights and rooks are shown; captured pawns aren't.

## Function guide

| Module (`gameplay/`) | Functions |
| --- | --- |
| `index.js` | `renderCanvas()`, `startGame()`, `renderLoop()` |
| `images` | `loadImage()`, `preloadImages()`, `imageProgress()` |
| `layout` | `renderBoard()`, `renderCoffee()`, `handleWindowResize()` |
| `draw` | `handleInitialData()`, `renderPiecesToBoard()`, `drawSlideBox()`, `setTakenPieceArr()`, `renderTakenPieces()`, `handleKnightDirectionW/B()`, `handlePieceDirectionW/B()`, `handlePawnDirection()` |
| `animate` | `handleKnightHop()`, `getRestartPieces()`, `startRestartSlide()`, `setSlidePiece()`, `drawRestartSlide()` |
| `moves` | `setInitialData()`, `validateMove()`, `updateUserStateSlide()`, `updateOpponentStateSlide()`, `checkOpponentMove()`, `refreshData()` |
| `input` | `getCanvasPoint()`, `handleCanvasClick()`, mouse and touch handlers, `handleKeyPress()`, `unlockAudio()` |
| `menu` | `openMenu()`, `closeMenu()`, `addMenuListeners()`, `handleResume()`, `handleRestart()`, `loadNewBoard()`, `handleFriendBtn()`, `showGameOver()`, `loadRematch()`, `handleLeave()`, `handleExit()` |
| `validate` | Every `/api/chess` and `/api/user` call |
| `ai`, `user`, `utils` | `playAi()`, `playerMove()`, `setTiles()`, `countStartPieces()` |
