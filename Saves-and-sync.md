## Save states

Esc pauses the game: Resume, Save state, Load state (4 slots, each with a thumbnail and the time
it was saved, to the second) and Quit to menu, which saves a Resume state and returns to the main
menu. Cmd+S and Cmd+R (Ctrl+S and Ctrl+R on Windows and Linux), or L3 and R3 on a controller,
are shortcuts for slot 1. Messages like *Saved to slot 2* or *Sound off*
appear at the bottom of the picture; after a save the message offers **Undo**, which puts back what
the slot held before.

Save states work across every platform — all 64-bit builds share one layout, so a state made on your
desktop loads on your phone.

## Save sync

Settings > SYNC keeps your saves in step across devices, with no passwords: **CREATE ACCOUNT** gives
you a 16-digit code, and **ENTER CODE** on another device joins the same account.

Synced: each game's save, the save-state slots with their pictures and item buttons, and your
settings. Never your ROM or anything derived from it.

It syncs when the launcher opens, before a game starts, and when you leave a game or the app;
**SYNC NOW** does it by hand. A sync that fails because you're offline is retried automatically, and
again the moment the app comes back to the foreground. If the same save changed on two devices, a
**KEEP WHICH?** screen shows you both — the files and hearts, or the state's picture — and you pick.
The copy you turn down isn't thrown away: it stays in the game's folder as `<name>.bak` (a save
state's picture too), until the next KEEP WHICH? about the same file replaces it.

## Where your files are

Everything — the data read from your ROM, your saves, save states and settings — lives in one
per-user folder:

| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/oracles-decomp/oracles/` |
| Windows | `%APPDATA%\oracles-decomp\oracles\` |
| Linux | `~/.local/share/oracles-decomp/oracles/` |
| Android | the app's own storage (removed when you uninstall) |

Deleting that folder resets the app; you'll be asked for your ROM again.

### Portable mode

To keep everything next to the app instead (on a USB stick or external drive, or shared between
computers), turn on **Settings → Portable** and choose **Restart** on the message that appears. The
app writes an empty `portable.txt` beside itself and, from then on, keeps its data in an
`oracles-data` folder there:

| System | Beside |
|---|---|
| macOS | `Oracles.app` (never inside it) |
| Windows | `Oracles.exe` |
| Linux | the `.AppImage` file |

Creating `portable.txt` by hand does the same, so a folder holding the app, `portable.txt` and
`oracles-data` can be copied anywhere as it is.

On the first start in the new place, the app copies your current data across, so your saves come
with you. It never overwrites: if the folder it switches to already holds data, that data is used as
it is, and the folder it left stays untouched as a backup. Turning Portable off again goes back to
the per-user folder, as it was when you left it.

The app needs to be able to write where it sits. On macOS, a freshly downloaded app runs from a
read-only copy until it has been moved once, so drag it to its final place first. Portable mode
isn't offered on Android.
