## Controls

| | Keyboard | Gamepad (Xbox / PlayStation) |
|---|---|---|
| Move | Arrow keys | D-pad or left stick |
| A | `X` | A / Cross |
| B | `Z` | X / Square |
| Start | Return | Start / Options |
| Select | Backspace or Right Shift | Back / Share |
| Pause | Esc | Guide / PS button |
| Fast-forward | Hold Tab | Hold RT / R2 |
| Quick swap | `C` | LB / L1 |
| Item L / Item R (6 items) | `Q` / `W` | LT / L2, RB / R1 |
| Item X / Item Y | `A` / `S` | Y / Triangle, B / Circle |
| Mute | `M` | |
| Fullscreen | F11 or Cmd+F | |
| Save / load state slot 1 | Cmd+S / Cmd+R, or Ctrl+S / Ctrl+R | L3 / R3 |

Every button, including Pause, Fast-forward, Swap, the item buttons and save / load state, can be remapped in
Settings > CONTROLS: pick an action, then press a key, button or trigger, or move either stick in the
direction you want to bind. Unassigned left-stick directions still move Link. Quick swap and the item buttons only do something once their gameplay toggles are on.
The window resizes in whole-pixel steps.

The status bar, the item boxes and the menu hints name the key or controller button each action is
bound to, and switch between keyboard and controller as you use them. Settings > Pad button names
picks how a controller's buttons are named: Auto follows the connected pad (Xbox for anything it
doesn't recognise), or choose Nintendo (the Game Boy's own B and A), Xbox or PlayStation.

## Settings

From the launcher or the pause menu: volume, screen filter (sharp, scanlines, LCD grid, CRT, and the
two pixel-art scalers XBRZ and HQX, which round off jagged diagonals instead of turning each pixel
into a square — they are two different algorithms, so it is worth trying both), scale
(**pixel** for whole-pixel steps, **fill** for the largest size that fits), Game Boy Color colours,
fullscreen, fast-forward speed (2x to 8x, 3x by default, the same on any display), controls and
[portable mode](https://github.com/kirby-letsgo/oracles-decomp/wiki/Saves-and-sync#portable-mode).

There are also quality-of-life toggles, **all off by default**:

- **Fast text** and **faster menus**
- **Quick swap**: `C` swaps the A and B items
- **Holdable items** defaults to **2**. Choose **4** to add X/Y or **6** to add X/Y and L/R.
  Highlight an item in the inventory and press an extra button to assign it. Press or hold that button during play to use it.
  Six-item widescreen mode groups the items at the lower left. With widescreen off, X/L stack in the left margin and Y/R in the right. Narrow margins use compact tabs. On a phone, portrait uses a strip as wide as the native HUD, with item labels inside the screen insets. Landscape fits the side panels around the touch controls, with the top strip as a fallback. When the game and its controls fill the available space, the items use a compact row just below the status bar.
  Four-item mode uses the existing status-bar boxes or side tabs. Bombs, Bombchus and seed tools show their remaining count.

## Widescreen

Settings > Widescreen offers **Off**, **16:10** and **16:9**. Use **Scale > Fill** to fill a
1280×800 screen in 16:10, or **Pixel** for integer scaling. The game's original 160 pixels stay
in the middle, with 35 pixels on each side in 16:10 or 48 in 16:9 showing the rooms
around you, decoded from your ROM: the overworld grid (with the right season in Seasons) and, in
dungeons, the rooms through a doorway once you've visited them. Large dungeon rooms simply show more
of themselves.

The status bar runs the whole way across rather than sitting in a box in the middle. With **Holdable items**
set to **4**, the X and Y items get their own boxes at its left end and the game's own bar slides right to make
room, so the four item slots read across as X, Y, B, A. Holding X or Y then leaves the B box showing
its own item, instead of borrowing it to display the one you pressed.

The sides scroll along with every room change. Nothing moves in them — the game only runs the room
you're in — and they show each room as the ROM describes it, so a chest you opened or grass you cut
won't update until you walk back there. Houses, caves and cutscenes use the game's border colour
instead, while a menu fills them with its own colour and keeps the status bar across the top.
**DIM SIDES** (on by default) draws the sides slightly darker than the live room.
