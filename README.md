# RevenantROMs

ROM archive for the Revenant emulator: firmware and BIOS images, video and character ROMs, controller ROMs, CHIP-8 programs and CPU test programs.

Every file is listed in [`MANIFEST.tsv`](MANIFEST.tsv) with its size, SHA-256, kind, the machines that use it, the original name and path, and where it came from. Check a copy with `sha256sum` against that manifest.

## Layout

Machines are grouped by vendor, then by model:

```
<vendor>/<model>/<kind>/      ROMs for one machine, e.g. apple/mac-plus/bios/
apple/shared/                 ROMs used by several Apple machines, stored once
video/<brand>/<card>/         video card ROMs, e.g. video/radeon/hd-4770/
storage/<controller>/         disk controller ROMs, e.g. storage/xebec/ibm-xt-hdc/
generic/<board>/              unbranded clone boards
tests/cpu/<cpu>/              CPU test programs
chip8/cosmac-vip/             CHIP-8 program pack, with its own README and CHANGELOG
```

Kinds:

- `bios`: system firmware
- `video-bios`: video card BIOS
- `char-rom`: character generator or font
- `controller`: keyboard, power or other controller firmware
- `option-rom`: add-in card firmware
- `game-rom`: console game image
- `programs`, `demos`, `games`, `hires`: CHIP-8 program categories

The kind is assigned from folder and file names, so check it when you add a file.

## Adding a file

1. Put it under `<vendor>/<model>/<kind>/`, or under `apple/shared/` if another Apple machine uses the identical image.
2. Keep the original file name unless it collides with another file in the same folder.
3. Add a row to `MANIFEST.tsv` with the path, size, SHA-256, kind, machines, origin and source URL. Use tabs between fields.
4. Do not add disk images (`.dsk`, `.imd`, `.tap`), audio samples or anything else that is not a ROM image. Those stay with the emulator.

## Notes

- Each file keeps the rights and licence of its original author or vendor. Nothing here is relicensed.
- `MANIFEST.tsv` is the record of where each file came from. If you find a file that should not be here, say so in an issue on this repository.
