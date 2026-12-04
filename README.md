[README-SWITCH.md](https://github.com/user-attachments/files/35862732/README-SWITCH.md)
# Doom64EX for Nintendo Switch (unofficial)

An unofficial homebrew port of [Doom64EX](https://github.com/svkaiser/Doom64EX) for
Nintendo Switch, built with devkitPro and libnx. It is a fan project and is not
affiliated with or endorsed by Nintendo, Nightdive Studios, id Software or Bethesda.

## What you need

This repository does **not** contain any game data. You must supply your own:

- `doom64.wad`: extracted from your own legally obtained copy of Doom 64
- `doomsnd.sf2`: a General MIDI soundfont of your choice (check its license)

## Installing

1. Download the latest build from the Releases page (or from the Actions artifacts).
2. Copy the `switch/doom64ex` folder to the root of your SD card.
3. Add `doom64.wad` and `doomsnd.sf2` to `sdmc:/switch/doom64ex/`.
4. Launch it from the Homebrew Menu on a Switch running custom firmware.

## Building

See [SWITCH_BUILD.md](SWITCH_BUILD.md), or fork this repo and let the included
GitHub Actions workflow (`.github/workflows/build-switch.yml`) build it for you.

## License

Doom64EX is licensed under the **GNU General Public License v2** (see `COPYING`
and `LICENSE`). This port and all changes made to it are released under the same
license. The complete corresponding source for every release is this repository
at the tagged commit.

Third-party components:

- [fluidsynth-lite](https://github.com/fgsfdsfgs/fluidsynth-lite): cloned at build
  time; see its own repository for its license (LGPL). Its license file stays with its source.
- fmt, glad and other bundled sources keep the license notices in their files.
- Built with [devkitPro](https://devkitpro.org/) and [libnx](https://github.com/switchbrew/libnx).

The game data (`doom64.wad`) is **not** covered by the GPL and is not included.

## Credits

- Samuel Villarreal (svkaiser): original Doom64EX author
- fgsfds (fgsfdsfgs): the original Switch port this work builds on
- See `AUTHORS` for the full list of Doom64EX contributors
- Doom 64 and Doom are trademarks of id Software / Bethesda. Doom 64 is a game by Midway.
- Switch port updates: thegamingboyridwan
