## Android frontends

1. Open your frontend’s Android apps list and select **Oracles**. If the frontend asks for a package and activity when adding an app shortcut, use the values below.
2. Choose the **Ages** or **Seasons** tab. On first launch, choose **Add ROM…** and select your copy of the game.
3. Choose **Resume** to continue playing, or **Title screen** to start at the title screen.

| App shortcut field | Release build | Side-by-side test build |
|---|---|---|
| Package | `org.oracles` | `org.oracles.test` |
| Activity | `org.oracles.OraclesActivity` | `org.oracles.OraclesActivity` |

The Android shortcut opens the Oracles game picker. Launching an individual ROM from its cover in Daijishō or ES-DE is currently unsupported. Passing a ROM path or adding the desktop `--game` option does not select a game on Android.

## Desktop frontends

To skip the main menu, for example to give each game its own entry in a frontend (ES-DE,
LaunchBox, Playnite, RetroBat, Steam's non-Steam games...), start the app with `--game`:

| System | Oracle of Ages | Oracle of Seasons |
|---|---|---|
| Windows | `Oracles.exe --game ages` | `Oracles.exe --game seasons` |
| Linux | `Oracles-linux-x86_64.AppImage --game ages` | `Oracles-linux-x86_64.AppImage --game seasons` |
| macOS | `Oracles.app/Contents/MacOS/Oracles --game ages` | `Oracles.app/Contents/MacOS/Oracles --game seasons` |

Add the ROMs once from the main menu first; `--game` exits with a message when the game's ROM hasn't
been added. The game starts at its title screen, with your settings, saves and save states as usual,
and **Settings** is in the pause menu (Esc). Closing the window quits; **Quit to menu** opens the
main menu.

More options:

- `--file 1` (to `3`) boots straight into that save file.
- `--state auto` resumes the automatic save state; `--state 1` (to `4`) loads a manual
  save-state slot directly, skipping the launcher. Use with `--game` or a ROM path,
  without `--file`. For example: `oracles --game seasons --state auto`.
  If the battery save is newer than the automatic state, `--state auto` opens file selection instead.
  Missing, corrupt or incompatible states report an error and exit without starting a new game.
- `--latest` loads the newest normal save or save state for the selected ROM, including the
  automatic state and manual slots 1–4. For example: `oracles --game seasons --latest`.
  Use with `--game` or a ROM path, without `--file` or `--state`. Equal dates prefer the automatic
  state, then the lowest manual state slot. If nothing is saved, or the newest state cannot be
  loaded, the app reports an error and exits without overwriting progress or falling back to an
  older state.
  Normal save slots share `sram.sav`; the app now tracks their individual dates locally in
  `sram.sav.dates`. Older or imported saves without matching dates use SRAM's modification time.
  If several normal slots tie for newest, the game opens file selection so you can choose.
- `--game ages-eu` (or `seasons-eu`) picks the European ROM when you have added both releases of a
  game; plain `ages`/`seasons` starts the one the game's tab starts.
- `--cache DIR` keeps everything (ROMs, saves, settings) in that folder instead of the usual one, as
  [Portable](https://github.com/kirby-letsgo/oracles-decomp/wiki/Saves-and-sync#portable-mode) mode does.

On macOS, `open -a Oracles --args --game ages` works too, but only when Oracles isn't already open.
