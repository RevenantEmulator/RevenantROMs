# RevenantROMs

ROM archive for the Revenant emulator: firmware and BIOS images, video and character ROMs, controller ROMs, CHIP-8 programs and CPU test programs.

Every file is listed in [`MANIFEST.tsv`](MANIFEST.tsv) with its size, SHA-256, kind, the machines that use it, the original name and path, and where it came from. Check a copy with `sha256sum` against that manifest.

## Layout

| Folder | What goes there |
|---|---|
| `machines/<id>/<kind>/` | ROMs for one machine. `<id>` is the machine's `-M` id in Revenant (`ibmxt`, `macplus`, `pc98`, ...). |
| `shared/<kind>/` | Identical images used by more than one machine, stored once. The manifest's `machines` column lists every user. |
| `video-cards/<kind>/` | Add-in video and character ROMs that are not tied to one board. |
| `chip8/` | The CHIP-8 program pack (`games/`, `demos/`, `hires/`, `programs/`) with the pack's own README and CHANGELOG. |
| `test-programs/` | CPU exerciser programs (8080 and Z80). |

Kinds:

- `bios`: system firmware
- `video-bios`: video card BIOS
- `char-rom`: character generator or font
- `controller`: keyboard, power or other controller firmware
- `option-rom`: add-in card firmware
- `game-rom`: console game image
- `chip8-program`, `test-program`: as named

The kind is assigned from folder and file names, so check it when you add a file.

## Adding a file

1. Put it under `machines/<id>/<kind>/`, or under `shared/<kind>/` if another machine uses the identical image.
2. Keep the original file name unless it collides with another file in the same folder.
3. Add a row to `MANIFEST.tsv` with the path, size, SHA-256, kind, machines, origin and source URL. Use tabs between fields.
4. Do not add disk images (`.dsk`, `.imd`, `.tap`), audio samples or anything else that is not a ROM image. Those stay with the emulator.

## Notes

- Each file keeps the rights and licence of its original author or vendor. Nothing here is relicensed.
- `MANIFEST.tsv` is the record of where each file came from. If you find a file that should not be here, say so in an issue on this repository.
