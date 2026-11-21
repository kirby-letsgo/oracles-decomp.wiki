Choose a guide for your copy of **Oracle of Ages** or **Oracle of Seasons**.

- [Getting started](https://github.com/kirby-letsgo/oracles-decomp/wiki/Getting-started)
- [Controls and settings](https://github.com/kirby-letsgo/oracles-decomp/wiki/Controls-and-settings)
- [Saves and sync](https://github.com/kirby-letsgo/oracles-decomp/wiki/Saves-and-sync)
- [Android and dual-screen handhelds](https://github.com/kirby-letsgo/oracles-decomp/wiki/Android-and-dual-screen-handhelds)
- [Frontend setup](https://github.com/kirby-letsgo/oracles-decomp/wiki/Frontend-setup)
- [Troubleshooting](https://github.com/kirby-letsgo/oracles-decomp/wiki/Troubleshooting)

## How it works

Every routine the games run is readable C: all of Ages, and 99% of Seasons (shared with Ages where
the two games agree, hand-written where Seasons differs; the rest generated from the disassembly).
The native build runs both games with no CPU emulator and no ROM code at all — on first launch the
app takes the graphics, sound and data out of your ROM and zeroes the code bytes, because it no
longer needs them.

Behaviour is checked against the original ROM by replaying full playthroughs and comparing every C
routine with the original code it replaces.

To build it yourself, or work on it, see [DEVELOPMENT.md](https://github.com/kirby-letsgo/oracles-decomp/blob/main/DEVELOPMENT.md).
