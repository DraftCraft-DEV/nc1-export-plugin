# NC1 (DSTV) Exporter

![A plate exported from SolidCraft with the NC1 (DSTV) Exporter and the exported file opened again: the same plate](docs/images/export.gif)

Writes a steel plate designed in SolidCraft as a DSTV NC file (`.nc1`). DSTV NC (NC1) is the file steel fabricators' saws, drills, punches and
plasma or oxy-fuel cutters read: one plate or one rolled profile with its holes, contours and
markings, as a detailing program writes it.

This is a plugin for [SolidCraft](https://github.com/tangency-labs/solidcraft) by Tangency Labs, the open-source
parametric CAD app. It is made by [DraftCraft Engineering Ventures {D.E.V.}](https://github.com/DraftCraft-DEV) and is not
part of SolidCraft or made by Tangency Labs. Its partner, the
[NC1 (DSTV) Importer](https://github.com/DraftCraft-DEV/nc1-import-plugin), does the other direction; together they
give an NC1 → design → NC1 round trip.

It uses only SolidCraft's public plugin interface (`formats@0.2`), runs in SolidCraft's sandbox with no
network and no file access of its own, and needs SolidCraft 0.54.0 or later.

## Walkthrough

A round trip in SolidCraft 0.54.1 with both plugins: a made-up 600 × 400 × 20 mm base plate in, the same plate out.
This plugin does the **Export** steps; its partner, the [NC1 (DSTV) Importer](https://github.com/DraftCraft-DEV/nc1-import-plugin), does the **Import** steps.

### Import 1

![Import 1: The plugins add a Plugins group to the Model tab: DSTV NC files opens, DSTV NC (NC1) exports.](docs/images/import-1.png)

The plugins add a **Plugins** group to the Model tab: **DSTV NC files** opens, **DSTV NC (NC1)** exports.

### Import 2

![Import 2: DSTV NC files asks for an optional thickness (the file's own is used when left empty), then Choose File….](docs/images/import-2.png)

**DSTV NC files** asks for an optional thickness (the file's own is used when left empty), then **Choose File…**.

### Import 3

![Import 3: The file opens as an editable plate, named by its piece mark (BP-1): a sketch and an extrude with 8 holes, 2 slots, a round cut-out and R40 corners.](docs/images/import-3.png)

The file opens as an editable plate, named by its piece mark (BP-1): a sketch and an extrude with 8 holes, 2 slots, a round cut-out and R40 corners.

### Import 4

![Import 4: From the top: every hole, slot and arc is where the NC1 file puts it.](docs/images/import-4.png)

From the top: every hole, slot and arc is where the NC1 file puts it.

### Export 1

![Export 1: DSTV NC (NC1) writes the open plate back as an NC1 file; Export… picks where.](docs/images/export-1.png)

**DSTV NC (NC1)** writes the open plate back as an NC1 file; **Export…** picks where.

### Export 2

![Export 2: The exported BP-1.nc1 opened again in a new tab: the same plate. The file keeps the original's header, holes, slots, outline and cut-out.](docs/images/export-2.png)

The exported `BP-1.nc1` opened again in a new tab: the same plate. The file keeps the original's header, holes, slots, outline and cut-out.

## Install

1. Download `nc1-exporter.zip` from the [latest release](https://github.com/DraftCraft-DEV/nc1-export-plugin/releases/latest).
2. In SolidCraft, open **Preferences › Plugins**, choose **Install plugin…** and pick the `.zip`.
3. The confirmation screen shows what the plugin asks for; **Install** approves it.

SolidCraft then offers new releases of this repository on the plugin's card.

## What the exporter writes

File › Export › **DSTV NC (NC1)** writes the open design as a `.nc1` file, when the design is a
plate the way the importer makes it. It reads the design only through three read-only commands
(`document.inspect`, `sketch.inspect`, `inspect.measure`) and has no file access at all.

- the region of the sketch with the most holes, then the most area: its outline as `AK`, its
  cut-outs as `IK`, its round holes and slots as `BO`, all on the front face (`v`);
- arcs as the files write them: the radius on the corner the arc leaves, negative when the contour
  walks it clockwise, an arc of more than half a turn written as two;
- a hole shaped as a slot (two lines and two half circles) as a slotted `BO` hole;
- length, width and thickness from the solid as it is now, so an edited plate exports as edited.
  When the solid is still the size the importer built, the file's own header values are written
  back unchanged;
- the header and the kept blocks (`SI` markings and the like) the importer stored under
  `dev.draftcraft.nc1`; for a design that did not come from NC1, the part number, material,
  project and description properties, profile `PL<thickness>*<width>` and code `B`.

It refuses, with the reason, a design that is not one plate: more than one body, no sketch, a sketch
off the XY plane, or a spline or ellipse in a contour.

### How NC1 files are written

These rules come from the published format description, checked against some 14,000 real plate
files written by several detailing and nesting programs (the files themselves are not part of this
repository):

- **Header:** one field to a line, in the standard's order. A field may hold spaces (`PL1 1/2`,
  `10 GA`, a job name), and a blank line is an empty field: both keep the fields after them in place.
- **Thickness:** programs put a plate's width and thickness in different header fields (most write
  the width as `height` and the thickness in the flange and web fields; some the other way round).
  A plate is no thicker than its outline is wide, so the thickness is the smallest of `height`,
  flange width, flange thickness and web thickness that is not wider than the outline.
- **Arcs:** the third value of an `AK`/`IK` line is the radius of the arc from that corner to the
  next: positive counter-clockwise, negative clockwise, the shorter way round. A round cut-out is
  written as two half circles. Chords up to 0.02 mm longer than the diameter (rounding in the file)
  are accepted.
- **Holes:** `BO` lines give x, y, diameter and depth (0 or none: through). Diameter 0 is a punch
  mark, not a hole.
- **Slots:** a depth with the suffix `l` makes a slot: the next values are its run (dx, dy) and an
  angle that turns the run counter-clockwise. The slot runs from the hole's centre by the run, as
  wide as the diameter. Programs often also write a hole of the same diameter in the slot: it is
  already cut, and the report says so.


## Round trip

Importing the exported file again gives the same plate. Checked on the real host with 746 real
plates (a sample across the programs and shapes in the corpus: arcs, round cut-outs, slots, bevels,
plates with no outline), each imported, exported and imported again: all 746 have the same volume,
holes, slots, cut-outs, thickness, grade, profile and header sizes. The plugins' own test cases
(`nc1-exporter/tests`, and the partner's) are made-up plates, not copies of any file.

The real files were shared for testing by SteelTech Ben ([@Steeltech-ben](https://github.com/Steeltech-ben))
of the SteelCraft team at DraftCraft Engineering Ventures, and by DraftCraft Engineering Ventures; they
are customer work and stay private.

## Build and test

Needs Rust with the `wasm32-unknown-unknown` target, [`wasm-tools`](https://github.com/bytecodealliance/wasm-tools)
and the `solidcraft-cli` of a SolidCraft release (v0.54.1 or later).

```sh
cargo test                                         # the reader, the plate and the design, natively
scripts/build.sh                                   # the component and target/nc1-exporter.zip
solidcraft-cli plugin check nc1-exporter
solidcraft-cli plugin test nc1-exporter --require-cases   # the test cases on the real SolidCraft host
```

The crate's tests read saved replies of SolidCraft's three read-only commands from `tests-data/`.

`shared/nc1.rs` is the DSTV reader and writer. The importer and the exporter carry the same file, kept in
step. It was written from the published format description and checked against real files; no other
reader was consulted.

## Releasing

Set `version` in `nc1-exporter/plugin.json` and `Cargo.toml`, add its section to `CHANGELOG.md`, then push a tag
`v<version>`. The release workflow checks, tests and publishes `nc1-exporter.zip`.

## Credits

Made by DraftCraft Engineering Ventures ({D.E.V.}) for SteelCraft (by D.E.V.) and the steel detailing community.
Real NC1 files for testing were shared by SteelTech Ben ([@Steeltech-ben](https://github.com/Steeltech-ben))
of the SteelCraft team. Those files are customer work: they are not in this repository.

SolidCraft is Tangency Labs' project and name; this plugin uses it only to say what the plugin is for.

## Licence

Copyright (c) 2026 DraftCraft Engineering Ventures {D.E.V.} and contributors.

Licensed under either of

- the Apache License, Version 2.0 ([`LICENSE-APACHE`](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>), or
- the MIT License ([`LICENSE-MIT`](LICENSE-MIT) or <https://opensource.org/licenses/MIT>),

at your option, the same terms as SolidCraft and every DraftCraft Engineering Ventures project.

Unless you explicitly state otherwise, any contribution you intentionally submit for inclusion in this
work, as defined in the Apache-2.0 licence, shall be dual licensed as above, without any additional
terms or conditions.

`NOTICE` and `ATTRIBUTION.md` list the third-party material and its licences.
