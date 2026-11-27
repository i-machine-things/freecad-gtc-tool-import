# GTC Tool Import

A FreeCAD add-on that imports cutting tools from a vendor's **GTC package** (Generic Tool
Catalog, the tool-data format built on ISO 13399 by Siemens, Sandvik Coromant, Iscar and
Kennametal) into FreeCAD CAM tool libraries.

**Status: design stage.** No code yet. The first step is a real GTC package to build and test
against (see the issues). Plan: [docs/DESIGN.md](docs/DESIGN.md).

## What it will do

1. In the CAM workbench: **Import GTC Package...**, pick the vendor's package (zip or folder).
2. Browse the vendor's catalog tree, filter by tool type, diameter and flute count, and tick the
   tools you use.
3. Pick a FreeCAD tool library. Each tool becomes an ordinary FreeCAD tool bit (end mill, ball
   end, bull nose, drill, chamfer...), named by the vendor's designation with its order code.

Imported tools are plain FreeCAD tool bits in plain FreeCAD libraries: nothing depends on this
add-on afterwards. Uninstalling it leaves your tools, libraries and CAM files as they are.

## Requirements

- FreeCAD **26.3** or later (uses 26.3's tool library API).
- A GTC package from your tool vendor. GTC packages come from the vendors; this add-on ships
  no vendor data.

## Not included

- **Feeds and speeds.** GTC catalogs describe tool geometry. Recommended cutting data comes from
  the vendor's own advisor and can be stored as FreeCAD 26.3 tool **presets**.
- Indexable tools (holder + inserts) and vendor 3D models: possible later.

## License

LGPL-2.1-or-later, the same as FreeCAD.
