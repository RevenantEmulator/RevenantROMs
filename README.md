<p align="center">
  <img src=".github/banner.png" alt="Revenant ROMs: a ROM archive for the Revenant emulator" width="100%">
</p>

# Revenant ROM Archive

This is a ROM archive for the Revenant emulator. It contains a wide variety of the following:
- firmware and BIOS images;
- video and character ROMs;
- controller ROMs;
- CHIP-8 programs;
- CPU test programs.

Every file is listed in the generated [`MANIFEST.tsv`](MANIFEST.tsv) with its size, SHA-256 checksum, kind, the machines that use it, the original name and path, and where it came from. If you'd like to verify the integrity, check with a copy of `sha256sum` (or a similar program) against the manifests.

## Layout

Machines are grouped by vendor and then by model.

```
<vendor>/<model>/<kind>/      ROMs for one machine, e.g. apple/mac-plus/bios/
apple/shared/                 ROMs used by several Apple machines, stored once
video/<brand>/<card>/         video card ROMs, e.g. video/radeon/hd-4770/
storage/<controller>/         disk controller ROMs, e.g. storage/xebec/ibm-xt-hdc/
generic/<board>/              unbranded clone boards
tests/cpu/<cpu>/              CPU test programs
chip8/cosmac-vip/             CHIP-8 program pack, with its own README and CHANGELOG
```

Kinds of firmware:

- `bios`: system firmware
- `video-bios`: video card BIOS
- `char-rom`: character generator or font
- `controller`: keyboard, power or other controller firmware
- `option-rom`: add-in card firmware
- `game-rom`: console game image
- `programs`, `demos`, `games`, `hires`: CHIP-8 program categories

The kind is assigned from folder and file names, so check it when you add a file.

## Adding a file

1. Put it under `<vendor>/<model>/<kind>/`, or under `apple/shared/` if another (Apple) machine uses the identical image.
2. Keep the original file name unless it collides with another file in the same folder.
3. Add a row to `MANIFEST.tsv` with the path, size, SHA-256, kind, machines, origin and source URL. Please use tabs between fields.
4. Do NOT add disk images (`.dsk`, `.imd`, `.tap`), audio samples or anything else that is not a ROM image.

## Notes & License warning

- Please make an issue if there are files here that don't belong.
- IMPORTANT! - Each file keeps the rights and licence of its original author or vendor. Nothing here is relicensed.
