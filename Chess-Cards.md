Chess Cards is a second game mode, on the Experimental page (`/experimental`), which the sidebar of every signed-in page links under More. It is chess where a hand of cards decides which pieces you can move, and other cards bend the rules. You play Card Guy, a bot, on the 3D board ([[3D Board|3D-Board]]); there are no card games against friends yet. Normal games start on the 2D board unless you picked 3D before, but a card game has no 2D table, so it always needs 3D. Everything about the mode is separate from normal chess: the rules live in `cards-engine/`, the routes in `server/controllers/cardsController.js`, and the client in `client/src/js/gameplay/cards/`.

## Starting a game

- The Chess Cards box on `/experimental` (signed in; signed out, the page goes through sign in and comes back): pick Card Guy's level (the same levels as the AI) and your color (Random, White, Black or Alternate), then Start. The box also shows the open card game with Continue current game. A card game counts as your one open AI game: starting either kind forfeits the other after a second press, and Home's Play the AI says so while a card game is open.
- It needs 3D. Where 3D isn't available (no WebGL, or a phone or tablet) the Start button is off with a note. Guests do not see the box.
- A card game's moves, hints, takebacks, draw offers, restart, rematch and PGN are not the chess routes; the server answers `400` "Use the Chess Cards routes" (see [[Chess API|Chess-API]]).

## The rules

Chess rules still apply: pieces move as usual, there is castling, en passant and promotion, and a king in check must get out. The cards decide which move you may make.

**Your hand**

- **Move cards:** you are dealt 5 and the hand refills to 5 at the end of your turn (a hand holds at most 9). A card names a piece type: Pawn, Rook, Queen or Knight / Bishop. To move a piece you play a card that fits it.
- **The King card:** permanent and never discarded (unless a Hollow Crown curse says so). It moves your king without a move card. The King has 3 skulls. A skull is spent automatically to pay for a king move that its own statuses would block, or to carry you through a lost turn while you are in check.
- **Active cards:** you hold 1 (up to 3). Playing one is your whole turn and has an effect, often with a debuff. Some cost skulls.
- **Passive cards:** at the start of each turn after the first, you have a 1 in 3 chance to be dealt one if you hold none. You place it in Board Effects, where it waits (up to 3 at once; a fourth replaces the oldest) and fires by itself when its condition happens.
- **Curses:** harmful cards that other cards give you. You can hold at most 2. Each says how it is cleared.
- **Rarity:** common, uncommon, rare, epic or legendary. Rarer cards come up less often, but the odds climb toward the rarer tiers over the first 30 turns. Most cards come in more than one rarity, with stronger text at the higher ones.

**A turn is one action**

- Play a move card to move a piece, or move the king with the King card.
- Or play an active card, or place a passive.
- Free actions that don't end your turn: discard up to 2 move cards (or, instead, one active or a reroll of the held passive), and drop a waiting passive or an active in effect.
- With no card action available, your move cards are thrown out and redrawn automatically.

**Statuses** sit on pieces and tick down on their owner's turns:

- **Frozen:** can't move.
- **Shaken:** can't capture, so it gives no check.
- **Warded:** can't be captured (a king is never Warded).
- **Marked:** whoever captures it draws a move card, and its owner discards 2 random cards.
- **Hexed:** no card can move it.

**Ending the game:** checkmate, stalemate, repetition, the fifty-move rule or insufficient material, as in chess. Taking a king that was left in check also wins (the result reason is `king`).

## The cards

There are 17 active, 23 passive and 11 curse cards. Names and text are in `cards-engine/cards/`.

- **Actives:** All or Nothing (a card duel to promote a piece), Cleanse, Conscription, Double Time, Fog of War, Foresight, Heavy Cavalry, Heretical Subjection, Hexcraft, Insidious Nullification, Last Stand, Mulligan, Opposing Finality, Pickpocket, Stronghold, Swap, Trapdoor.
- **Passives:** Bad Omen, Bleeding Hand, Bounty, Echo, Escape Artist, Four of a Kind, Grace, Hex, Interdicted Foresight, Last Rites, Overwatch, Patience, Pawn Storm, Peasant Immunity, Phalanx, Reinforcements, Retaliation, Spite, Unbroken Line, Underdog, Unjust Retribution, Veto, Witness.
- **Curses:** Dead Weight, Debt, Hollow Crown, Hunger, Leech, Mirage, Pact, Rust, Shackles, Traitor's Mark, Tremor.

All or Nothing plays a card duel on the table: each side gets three face-down cards from a 52-card deck, both pick and flip, and winning hands upgrade the piece step by step (knight or bishop, then rook, then queen), stopping any time after a win. A lost hand has a debuff.

## Controls

- **Mouse:** click a move card to lift it and the squares it allows glow, then click one to play it. Or press a piece directly and the card is spent for you. Drag an active, a passive or a free discard to its place on the desk. Clicking an ability card zooms in so you can read it. Piles of cards open from the table.
- **Keys:** the arrows step through your hand, Enter picks and Escape closes an opened pile. The play page's other keys still work, and a prompt box asks when several plays share the same squares, when a choice is needed (Stop or Continue after a duel win), or before a King move spends a skull.
- **Touch** is not available yet, since 3D itself is desktop only.
- **Promotion** deals promotion cards on the table, as in a normal 3D game.
- **Status display:** the menu's Status Display (and Settings, User Experience) shows a piece's statuses as effects on the piece (glowing shells and rings, per-status looks in `three/statusFx/`) or as badges. It is saved in localStorage for guests and on the account for signed-in players. Hovering a piece names its statuses.
- Card text, names and prompts are translated (see [[Languages]]).

## How it runs

- **The engine** (`cards-engine/`) is plain JavaScript with no dependencies. `newGame()` takes a 64-character hex seed, deals the hands and returns a state; `legalActions` lists what a player may do and `applyAction` resolves one and returns events. It has a version number (`ENGINE_VERSION`), so an older saved game can be refused and the page offers to forfeit it.
- **The server** (`cardsController.js`, `cardsRoutes.js`) holds the state. The data service stores it as a JSON string (`cards_state`) and saves a new one only on the version it was read at, so two saves can't clash. A client never gets the state: it gets `playerView` (its own hand, and the opponent's only as far as the rules show) and the events to animate. See [[Chess API|Chess-API]] for the routes and [[Data Model|Data-Model]].
- **Card Guy** (`server/utils/card-guy/`) sees only its own view. It rebuilds a guess of the hidden parts, tries each candidate action, scores the result with the chess engine's evaluation plus a card score, and picks one. It plays at the level you chose. It has no avatar, bio or lines.
- **The client** runs the game in `gameplay/cards/flow.js`: it sends one legal action at a time (`POST /api/chess/cards/:gameId/action`), then, while Card Guy owes a move (`card_guy_due`), asks for it half a second later and animates the events. The 3D table is `three/cardTable/`.
- **Fog of War:** while Card Guy's fog is up, you are not shown legal moves for hidden squares, so the client offers the plain moves of the card's piece type and the server refuses any that are not legal.
- **Reloading** mid-duel or mid-choice resumes where you were. A finished card game opens on its final board; the replay viewer does not know cards.
- Tests for the engine and the client are in `server/test/cards/`, and Card Guy's in `server/test/cardGuy/`.
