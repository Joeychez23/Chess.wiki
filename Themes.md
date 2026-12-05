A signed in player picks a theme in the Theme box on the settings page, which shows a live picture of the board. Every board on the site follows it: the 2D game, the analysis board, puzzles, replays, the board pictures on Home, the 3D board, and the site's own colors. The theme code is `client/src/js/gameplay/themes/index.js`.

## The four themes

- **Classic:** the original look, and the default.
- **Olympus:** white marble and patinated bronze pieces with lapis and crimson cloth, cloth caparison knights, gold trim, a white marble and verde antico board and a travertine table.
- **Armory:** polished steel and blackened iron pieces with red and purple cloth, armoured knights, silver trim, a limestone and slate board with an iron frame and a flagstone table.
- **Club:** all maple against all oxblood pieces, bare horse knights, brass trim, a maple and rosewood board and an oxblood leather table.

Every piece keeps the Classic shapes; only the knight design and the materials change.

## How it is kept

- The choice is stored in the browser (`chess_theme`) and on the account (`settings.theme`, through `PUT /api/user/settings/theme`, with the settings rate limit). Home and Settings line the two up the way they do for language. A browser that never picked one shows Classic, and a stored choice stays after signing out.
- A theme's files have the same paths as Classic's under `images/themes/<id>/` on S3. The art is not in the repo. A file a theme lacks loads from Classic one file at a time, except that the 3D piece model and its six textures come from one theme or all from Classic, never mixed.
- The table props always come from Classic.
- The site's eleven color variables are set per theme in `themes.css`. Every page applies the theme right after its error reports start, and the browser bar color follows it.
- The 3D frame takes each board's `frame3d` color from `THEMES`.

Spanish labels, while Spanish is off, are Olimpo, Armería and Club ([[Languages]]). The 3D room's monitor has its own five color themes, which are separate ([[3D Board|3D-Board]]).
