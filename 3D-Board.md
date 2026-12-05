The 3D view puts the game on a wooden board in a library room, drawn with three.js. It is a desktop view: a game opens in 2D until the player picks 3D, and the pick is kept. It is the only view for [[Chess Cards|Chess-Cards]]. The code is in `client/src/js/gameplay/three/` and loads as its own webpack chunk (`three/load.js`) the first time 3D is turned on, so players who stay in 2D never download it. The 2D canvas is described in [[Gameplay and Rendering|Gameplay-and-Rendering]].

## Turning it on and off

- The menu's **View: 3D / 2D** button switches mid-game. The choice is saved in localStorage (`VIEW`).
- **Not on touch screens yet.** A phone or tablet (a coarse pointer) and remote-only mode stay on 2D (`can3D()` in `gameplay/renderer/renderer.lifecycle.js`; the menu's button says "3D touch in progress..." or "3D remote in progress..."). A tablet whose keyboard is taken off while 3D is on drops to 2D by itself. A touch laptop with a mouse keeps 3D.
- **Fallback to 2D.** With no WebGL (`hasWebGL()`), or a download or mount failure, the game says why in the message area and stays on 2D. If the browser loses the WebGL context, the board waits 3 seconds for it to return, then builds a new one; three losses within 2 minutes put the game back on 2D.
- Chess Cards needs 3D: the Experimental page turns its Start button off where 3D isn't available.
- The analysis board and the puzzles page have no 3D board ([#568](https://github.com/Joeychez23/Chess/issues/568), [#609](https://github.com/Joeychez23/Chess/issues/609)).

## The board and pieces

- The board, its frame, gold inlay and labels are built in code (`three/board/board.js`). The player's theme ([[Themes]]) picks the piece model and its six textures (all from one theme or all from Classic, never mixed), and the frame color. Pieces are meshes from `pieces.glb` (`three/board/pieces.js`) with soft blob shadows. The 3D pieces match the 2D sprites' facing rules (knights face left or right, others face the way they last moved, pawns face the opponent).
- Moves slide and knights hop (`three/board/motion.js`), captured pieces stand in piles on the desk (`gameplay/captures`), and a promotion deals promotion cards.
- Selective bloom (`three/bloom.js`) lights only Chess Cards' status effects.
- Textures, `pieces.glb` and the room files are served from S3 and CloudFront under `images/3d/` and need CloudFront's CORS headers. They are not in the repo (see [[Getting Started|Getting-Started]]).

## Controls (mouse)

- **Left-drag** on a piece moves it; left-drag elsewhere pans along the table.
- **Right-drag** rotates the camera. **Scroll** zooms. The middle button also zooms.
- **Click** a piece, then a square, works as in 2D. Hovering a square lights it.
- Zoom is limited to between a distance of 12 and 70 and the tilt stays above the table (80 degrees from straight down at most).
- A first-time bar at the bottom of the screen lists these controls ("Got it" or the first camera move dismisses it, saved as `CONTROLS_HINT`). In a replay it lists pan, rotate and zoom only, since no piece moves. A touch version (drag, two fingers to rotate, pinch to zoom) exists in the code for when touch is enabled.
- **Camera damping:** an orbit or pan you let go of glides on and slows (`DAMPING`, 0.12). The wheel is eased too: `three/camera/wheelZoom.js` keeps the pending zoom as a log distance and closes on it over about 90 ms (`WHEEL_ZOOM_MS`), so notches and trackpad deltas add up. It steps aside while a scripted camera move runs, and a trackpad pinch zooms faster than a wheel notch. With reduced motion on, damping is off and the wheel zooms in one step.

## Camera menu items

- **Flip Board** turns the camera (and the room with it) to the other side over 700 ms. The turn is cancelled if you move the camera.
- **Reset View** puts the camera back at its default spot for your side, gliding there as Flip Board does.
- **Turn Auto Lean On/Off** (off by default, saved as `AUTO_LEAN`): the camera leans in over the board while the pointer is on it and goes back 400 ms after the pointer leaves.
- **Monitor** zooms to the room's monitor.
- In a Chess Cards game the camera opens on a pose that fits the whole hand and the board (`three/camera/openingCamera.js`).

## The library room

After the board is up and playable, the room downloads (`three/three.mount.js addRoom()`, 15 second timeout). Until then, or if it fails, the board stands on a green baize table. The room (`three/room/room.js`, from `library.glb` and `library-room.glb`) is a desk, a fireplace, shelves and a longcase clock. Nothing in it is lit by the scene: each surface is a detail texture times a light map baked in Blender.

- **Fire** (`room/fire.js`): swaying flames, rising embers and a flickering light on the room, about 30 frames a second. It pauses while the tab is hidden and is still with reduced motion.
- **Clock** (`room/clock.js`): the longcase clock shows the viewer's local time, stepping each second, with a swinging pendulum.
- Phones get the desk and monitor only. Reduced motion is respected throughout.

## The CRT monitor ("Meridian")

A CRT monitor on the desk is both the game's display and its menu in 3D. It is a small terminal drawn on a canvas used as the glass's texture (`three/monitor/screen.js`, on a 426 x 240 pixel grid with a glow and scanlines). The game's side is `gameplay/monitor/`.

- **On the desk** it shows the opponent. In a friend game: the opponent's username, whose move it is or the result. In an AI game: colour bars, then a pixel face that reacts (happy when the bot captures or checks, sad when you take a minor piece, angry when you take a rook or queen or give check, won or lost at the end, thinking while it picks a move). The faces are data in `three/monitor/faces.js`, drawn with a 5 x 7 pixel font (`three/pixelFont.js`, with the accents Spanish needs).
- **Zoomed in** (Enter on its keyboard stop, a click on the glass, or the menu's Monitor item) the camera flies to the glass in 400 ms and the terminal takes the keys and the pointer. It then shows a desktop of windows you can move, resize, minimize and close: **Session** (a console), **Log** (every event, numbered), **Mail** (game events as mail, with Accept and Decline for a draw or takeback offer), **Systems** (meters, Sound, the evaluation graph and lamps), **Diagnostics**, **Theme** and **Administrative Control** (request a takeback, or resign on a second press).
- **Console commands:** `help`, `board`, `move e2e4` (or just `e2e4`, `Nf3`), `moves`, `status`, `hint`, `takeback`, `draw`, `resign`, `init`, `flip`, `clock`, `whoami`, `clear`, `log`, `mail`, `systems` and `exit`. A watched game accepts none that play or end it.
- **Keys while zoomed:** W, A, S, D or the arrows move the focus, Enter or Space presses, 1 to 4 open Session, Log, Mail and Systems, and Escape leaves. While typing in the console, Enter runs a line, Backspace erases, Up and Down (or Tab) move and Control + C cancels.
- **Monitor themes:** five colour themes (these are separate from the site [[Themes]]) (`slateamber` default, `base`, `paper`, `contrast`, `contrastgreen`), saved in localStorage (`MONITOR`). The windows and kept lines are saved as `MERIDIAN`.
- While the room and monitor are up (and reduced motion is off), what the monitor shows (the move list, the opening, the opponent's name, the Hint, Takeback, Offer Draw and Eval Bar menu items) leaves the page. The lamps on the monitor's body show the move, check and draw state, and a keyboard tray slides out while you're at the glass.
- A screen reader hears the monitor through `#monitorAnnouncement`, and its keyboard stop (`#monitorStop`) is the leftmost of Left and Right's stops.

## Chess Cards on the board

A card game adds a table of hands, decks and Board Effects (`three/cardTable/`) and status effects on pieces (`three/statusFx/`). See [[Chess Cards|Chess-Cards]].

## Browsers and performance

- Needs WebGL (WebGL 2 or 1). The 3D chunk and room are fetched only with 3D on.
- `?perf=1` on the play page shows a readout of the board's frame rate (`three/perf.js`), for testing on real devices.
- The pixel font, faces, monitor state machine, camera maths and card layout are pure modules with tests in `client/test/`, so they run in Node.
