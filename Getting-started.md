## Download

Get the build for your system from the
[**latest release**](https://github.com/kirby-letsgo/oracles-decomp/releases/latest):

| System | File | First launch |
|---|---|---|
| macOS 11+ (Apple Silicon and Intel) | `Oracles-macOS.dmg` | Open the DMG and drag Oracles out. It isn't notarized, so the first time right-click it and choose **Open**. |
| Windows 10/11 (64-bit) | `Oracles-windows-x64.zip` | Unzip and run `Oracles.exe`. If SmartScreen warns about an unknown publisher, choose **More info → Run anyway**. |
| Linux (x86_64) | `Oracles-linux-x86_64.AppImage` | `chmod +x` the file, then run it. |
| Android 8+ (arm64) | `Oracles-android.apk` | Install the APK (allow installs from your browser or file manager). |

Each desktop download is a single self-contained file; nothing else needs installing.

When a newer version is out, the main menu shows it with a **Download** link to your system's file,
and **Settings → Version** has the same link. The version you have is on that row too. On Linux the
AppImage updates itself: Download fetches the new one, checks it against the release's SHA-256,
puts it in place of the old file and restarts (if it can't, the link opens instead).

## Adding your ROM

The app opens on its main menu, with a tab each for Ages and Seasons. A game you have no ROM for yet
shows **Not installed** and an **Add ROM...** row — choose it and the file picker opens. Do the same
on the other tab to add the second game. Nothing is asked for before the menu appears.

The ROM can be a plain `.gbc`/`.gb` file **or a `.zip` or `.gz`** holding one, so a freshly
downloaded archive works as it came. From a zip the `.gbc`/`.gb` file inside is taken, otherwise the
largest one. `.7z` isn't read — extract it first.

Your ROM has to be the USA or the European release of either game; the app checks it and says so if
it isn't. The European ROMs play in English, French, German, Italian or Spanish: the game asks the
first time it starts, and B on the file menu brings the language screen back. Each ROM keeps its own
saves and save states, so a game's USA and European files never mix; adding the other release of a
game makes it the one that tab starts, and adding the first one again switches back, its saves
where you left them. On Android, copy the ROM to the phone's Downloads first so the picker can reach
it.

## Playing

A game's tab leads with **Resume** (the state from when you last quit) and its four save-state slots,
each with when it was saved and the newest marked **Latest**; choosing one starts from it. Below them,
**Save files** opens the game's own three files (name, hearts, essences) — choosing one boots
straight into it — and **Title screen** starts the game from the beginning. Every menu works with a
keyboard, a controller, the mouse, or by tapping its rows.

If an in-game save is newer than the Resume state (for example, after a force quit), Resume opens
the game's file-selection screen to protect that save. A message explains why it did so.
