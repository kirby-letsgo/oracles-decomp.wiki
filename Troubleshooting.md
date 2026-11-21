## The app will not open

Check the first-launch instructions for your operating system in [Getting started](https://github.com/kirby-letsgo/oracles-decomp/wiki/Getting-started#download).

## My ROM does not appear in the picker

On Android, copy the ROM to Downloads. The app accepts USA and European releases in `.gb`, `.gbc`, `.zip` and `.gz` files. Extract a `.7z` archive first.

## My save seems to be missing

Each game and region has its own saves. If you changed regions, add your original ROM again. Open **Save files** on the game's tab to see its three in-game files. For manual slots, Resume, or a conflict between devices, see [Saves and sync](https://github.com/kirby-letsgo/oracles-decomp/wiki/Saves-and-sync).

## My walkthrough download stopped

Open **Guide → Contents** to see which chapters were saved. When the site is available again, tap **Save walkthrough** to resume.

## Reporting problems

Please open an [issue](https://github.com/kirby-letsgo/oracles-decomp/issues) with your system, which
game, and what you were doing. Never attach a ROM or a save made from one.

**Settings → Copy error log** copies saved engine error reports so you can paste them into an
issue, including on Android. The row is disabled when no report exists. If the game engine stops,
the app shows a message with **Create issue**, **Copy error log**, and **Back to menu** buttons,
and keeps the report available after restarting. Reports include
the game/region, app version, platform, stop reason and room; long logs copy only their recent text.
`adb logcat -s oracles` also shows the Android app's messages.
