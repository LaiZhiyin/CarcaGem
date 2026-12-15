<p align="center">
  <img src="docs/media/v1.1.9/icon-underwater.png" width="88" alt="CarcaGem Underwater game icon">
  &nbsp;&nbsp;
  <img src="docs/media/v1.1.9/icon-twilight.png" width="88" alt="CarcaGem Twilight game icon">
</p>

<h1 align="center">CarcaGem</h1>

<p align="center"><strong>A watercolor island tile game · Live version 1.1.9</strong></p>

<p align="center">
  <a href="https://carcagem.online/"><strong>PLAY THE GAME ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/CarcaGem_AI_Product_Manager_Interview_Reflection.md">AI Product Manager Reflection</a>
  &nbsp;·&nbsp;
  <a href="docs/CarcaGem_AI_Product_Manager_Interview_Reflection.zh-CN.md">中文项目复盘</a>
  &nbsp;·&nbsp;
  <a href="README.zh-CN.md">简体中文说明</a>
</p>

CarcaGem is a turn-based island-building game for desktop and mobile browsers. Place watercolor tiles, connect beaches and boardwalks, claim features with your explorers, and compete for the highest score. Play locally against AI, share a device, or invite friends to an online room.

This README documents the live **1.1.9 · build 103943** interface and rules. The default look is **Underwater**; **Twilight** is available from Settings.

## Two watercolor themes

The blue explorer icon appears over a miniature tile board in both themes. Changing the Watercolor Theme updates the home art, tiles, board surface, player panels, dialogs, controls, and score icons together.

| Underwater · default | Twilight |
| --- | --- |
| <img src="docs/media/v1.1.9/icon-underwater.png" width="96" alt="Underwater icon: blue explorer on turquoise island tiles"> | <img src="docs/media/v1.1.9/icon-twilight.png" width="96" alt="Twilight icon: blue explorer on violet sunset island tiles"> |
| <img src="docs/media/v1.1.9/theme-underwater.webp" width="100%" alt="Underwater landing artwork with a lighthouse island in clear turquoise water"> | <img src="docs/media/v1.1.9/theme-twilight.webp" width="100%" alt="Twilight landing artwork with a lighthouse island in rose-gold sunset light"> |
| Clear turquoise water, cream-white sand, and airy daylight. | Blue-violet sea, rose-gold light, and a warm dusk sky. |

### Home screen · live 1.1.9

| Underwater · default | Twilight |
| --- | --- |
| <img src="docs/media/v1.1.9/home-underwater.jpg" width="100%" alt="CarcaGem 1.1.9 home screen in the default Underwater theme"> | <img src="docs/media/v1.1.9/home-twilight.jpg" width="100%" alt="CarcaGem 1.1.9 home screen in the Twilight theme"> |

The home screen offers **Local Game**, **Online Game**, **How to Play**, and **Settings**. A saved local match can be resumed. Use the lower-right control to enter or leave fullscreen.

## How to play

### 1. Choose a game

**Local Game**

1. Choose two, three, or four seats.
2. For each seat, choose a portrait, nickname, one of five colors, and Human or AI control. Player 1 starts as Human; the other seats start as AI.
3. Choose **Standard** or **Professional** AI and a map: **Standard · 80 tiles** or **Expansion · 160 tiles**.
4. Select **Start Game**. Your local match is saved so you can return with **Resume Local Game** from the home screen.

**Online Game**

1. Create a private room or join one with its five-digit room code.
2. Pick your portrait and seat color, then enter a nickname. The host chooses two to four total seats and the map and AI difficulty.
3. The host can add AI to open seats. Human guests mark themselves Ready; the host starts when the room is ready.

Online rooms support up to four seats in total, shared by people and AI. A room’s host controls its game options and AI pace.

<img src="docs/media/v1.1.9/setup-local.jpg" width="100%" alt="Local setup with player count, portraits, names, five seat colors, Human or AI control, AI difficulty, and map size">

### 2. Read the table

| Panel | What it tells you |
| --- | --- |
| **Next Tile** | The tile in your hand, the number remaining in the draw pile, and the current prompt. The **+** button opens the 25-type tile inventory. |
| **Players** | Each player’s portrait, color, name, role, and live score. Expand a card for explorers remaining, treasure rewards earned, and projected endgame points for claimed roads, beaches, lighthouses, and seas. |
| **Action History** | Recent points, treasure turns, and final rankings. Each entry uses the player’s color and the matching feature or gem icon. |
| **Board** | The shared island and the currently available placement spaces. |
| **Bottom-left controls** | Zoom in, zoom out, Undo, and fullscreen. |

The six-dot grip moves a panel. Players and Action History can be collapsed. On a wide screen, Next Tile and Players start on the left and Action History on the right. On a phone, Players starts at the upper left, Next Tile at the upper right, and Action History at the lower right.

<img src="docs/media/v1.1.9/table-desktop.jpg" width="100%" alt="CarcaGem 1.1.9 desktop game table with Next Tile, Players, Action History, fog reveal, and available spaces">

<p align="center"><img src="docs/media/v1.1.9/table-mobile.jpg" width="360" alt="CarcaGem 1.1.9 mobile table with compact Players, Next Tile, Action History, and board controls"></p>

### 3. Take a turn

1. **Place the drawn tile.** Choose a highlighted open space connected to the island. The sea, sand, and boardwalk edges must match every neighboring tile. On a computer, hover over an available space to preview the tile. Tap or click the preview, or press **R**, to rotate it.
2. **Claim a feature or keep your explorer.** After choosing a location, select one available colored dot on the new tile to place an explorer on that road, beach, lighthouse, or sea. A feature already claimed cannot be claimed again. Use the checkmark or **Space** to finish without placing an explorer.
3. **Finish the turn.** Completed roads, beaches, and lighthouses score and return their explorers. Explorers at sea stay there until final scoring. The next player draws automatically unless a treasure reward grants an extra turn.

The board begins under soft fog. A placed tile reveals its surrounding 3×3 area. Newly opened legal spaces have a subtle tint; the current tile preview appears when you hover or tap a legal space. A tile must connect to the existing island, so there is no remote placement.

<img src="docs/media/v1.1.9/gameplay-walkthrough.gif" width="800" alt="Animated walkthrough: starting board, a tile ready to place with claimable features, then the next player's turn">

*Animated walkthrough captured from the 1.1.9 interface: open board → tile and feature preview → next turn.*

### 4. Score features

Only explorers on a feature take part in its score. The player with the most explorers on that connected feature receives its full points. A tie for the lead gives every tied player the full score.

| Feature | Example tile | When completed | If still open at game end |
| --- | --- | --- | --- |
| **Road** | <img src="docs/media/v1.1.9/feature-road.jpg" width="92" alt="Watercolor tile with a boardwalk road"> | 1 point per distinct tile in the connected road. | 1 point per distinct tile. |
| **Beach** | <img src="docs/media/v1.1.9/feature-beach.jpg" width="92" alt="Watercolor tile with a connected beach"> | 2 points per distinct tile in the connected beach. | 1 point per distinct tile. |
| **Lighthouse** | <img src="docs/media/v1.1.9/feature-lighthouse.jpg" width="92" alt="Watercolor lighthouse tile"> | 9 points when all eight surrounding spaces are occupied, including diagonals. | 1 point for the lighthouse tile plus 1 for each occupied surrounding space. |
| **Sea** | <img src="docs/media/v1.1.9/feature-sea.jpg" width="92" alt="Watercolor sea tile"> | Sea points are counted at the end of the game. | 3 points for each distinct completed beach touching that connected sea along an edge. |

A beach is counted once per sea even if it touches that sea in multiple places. Open beaches, lighthouses, and diagonal-only contact do not score sea points.

During the match, the player card’s Road, Beach, Light, and Sea icons show projected endgame points for claimed features that have not scored yet. Open projections are not included in the live score.

### 5. Treasure, endgame, and score review

Some tiles carry a gem. If a claimed **road or beach** containing a treasure tile is completed, the player or players tied for the most explorers on that feature earn **one extra turn**. The award is automatic: a seat-colored **+1 turn** gem rises from the tile, pauses at the player card, then flies into its gem counter.

The game ends when the tile supply is exhausted or no remaining tile can be placed. Final scoring adds points for claimed unfinished roads, beaches, and lighthouses, then scores eligible seas. The highest total wins; tied leaders share the win. With sound enabled, your seat gets the matching win or loss cue. The winner panel shows the player’s color, name, portrait, and a confetti celebration.

Choose **Score Stats** in Final Standings to compare the six categories:

- **Road**, **Beach**, and **Light** show completed points / total feature points. The second number includes endgame points for unfinished claims.
- **Sea** is the final sea score.
- **Total** is the player’s final score.
- **Gems** counts treasure bonuses earned during the match.

Highest values in each statistics column are bold. A dash means that an older saved match does not contain the detailed breakdown.

The in-game **How to Play** dialog includes the same scoring examples, tile inventory, controls, strategy notes, and FAQ.

<img src="docs/media/v1.1.9/how-to-play.jpg" width="100%" alt="CarcaGem 1.1.9 How to Play dialog with illustrated tile examples and links to the rule sections">

<img src="docs/media/v1.1.9/remaining-tiles.jpg" width="100%" alt="Remaining Tiles panel listing all 25 tile types and counts">

### 6. Settings and controls

**Settings** contains three groups:

- **Game Sound Effects** turns placement, scoring, and result sounds on or off.
- **The Pace Of AI Turns** selects Relaxed, Balanced, or Fast timing. This changes the wait between AI actions, not the selected difficulty.
- **Watercolor Theme** switches between Underwater and Twilight. The theme preview uses a tile from that palette.

<img src="docs/media/v1.1.9/settings-themes.jpg" width="100%" alt="Settings dialog with sound toggle, three AI pace positions, and Underwater and Twilight theme previews">

| Input | Action |
| --- | --- |
| **R** | Rotate the tile being placed. |
| **Space** | Finish the turn without placing an explorer. |
| **Esc** | Close the current dialog or tile inventory, or cancel a tentative placement. |
| **Ctrl / ⌘ + Z** | Undo an available local turn, or cancel an unconfirmed online placement. |
| **Desktop** | Drag or scroll to pan; hold Ctrl while scrolling to zoom. |
| **Phone or tablet** | Drag to pan, pinch to zoom, and tap tiles or feature dots. |

Use **Return to Home** to leave a local match; a confirmation prevents an accidental exit. Your saved local match can be resumed from the home screen. Online matches are room-based; refreshing or leaving disconnects you from the room.

## Version scope

This README and its referenced screenshots describe the live **1.1.9 · build 103943** game. This update changes documentation and README media only; game source files are intentionally not included in the GitHub update.

