# Apple \]\[ graphic

A Lazarus/Free Pascal GUI application and decoder library for Apple \]\[ graphics formats. Current version: 1.1.1.

## Features

* Decode HGR and DHGR images in automatic, monochrome, color, and mixed modes.
* Decode Apple IIgs SHR images in `$C1`/PIC format.
* Draw Apple \]\[ shape tables and sprite files.
* Export the current view to BMP or PNG.
* Uses only the LCL widgetset; no additional libraries.

## Supported formats

| Format      | Input                              | Displayed size |
| ----------- | ---------------------------------- | -------------- |
| HGR         | 8192-byte `.hgr`                   | 280 × 192      |
| DHGR        | 16384-byte `.dhr`                  | 560 × 192      |
| SHR         | 32768-byte `$C1`, `.shr`, or `.pic`| 320 × 200      |
| Shape table | `.shp`                             | shape sheet    |
| Sprite      | `.spr` text definitions            | sprite sheet   |

## Requirements

* Free Pascal / Lazarus with LCL.
* Windows, macOS, or Linux.

## Build

With Lazarus installed:

```sh
lazbuild src/Apple2Graphic.lpi --build-mode=Release
```

The executable is written below `$BUILD_PATH` when that variable is set (it must end in `/`); otherwise it goes to `src/Apple2Graphic/<BuildMode>/`. You can also open `src/Apple2Graphic.lpi` in the Lazarus IDE and build or run it from there.

## Usage

1. Load an image from **Picture → Load HGR/DHR/SHR**.
2. Select the color handling under **Picture → Color config**.
3. Save the result with **File → Save picture** (BMP or PNG).
4. Use **Shape → Draw Shape** to render a shape table.
5. Use **Sprite → Load sprite** to render sprites; **Reorder** and **Merge sprite** adjust their layout.

Sample files are in `data/`: `test.hgr`, `test.dhr`, `test.shr`, `test.shp`, and `test.spr`. The `testBW.*` files are monochrome variants.

## License

GPL-3.0-or-later. See [COPYING](COPYING).

[More information at the official site](https://www.eiroca.net/apple2graphic)
