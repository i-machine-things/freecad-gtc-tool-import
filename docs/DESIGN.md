# GTC Tool Import: design

## Goal

Import solid round cutting tools from a vendor's GTC package into FreeCAD 26.3 tool libraries,
as ordinary FreeCAD tool bits. Started for Kennametal tools (Allan, 2026-11-27); vendor-neutral
by design.

## Sources (public only)

- GTC Package Specification 2.1.1 and 2.0.0, GTC technical white paper, GTC roadmap
  (gtc-tools.com). The roadmap advises new implementations to target GTC v2 (spec 2.x).
- ISO 13399 itself is a paid standard; we work from the public GTC documents and the property
  symbols as they appear in real packages. GTC's property-definition spreadsheet sits in a
  member area: use it only if we get legitimate access.
- Vendor data stays out of the repository (`.gitignore`): a vendor's catalog has its own terms.
  Tests that need real packages read them from a local, untracked `samples/` folder.

## A GTC package

A folder or zip from the vendor:

- `package_meta_data.xml`: vendor, package and GTC versions.
- `gtc_class_hierarchy_vendor.xml`: the vendor's catalog tree, mapped onto GTC's generic tool
  classes.
- `<product_data_file_id>.p21`, **one per tool**: a STEP Part 21 file (ISO 10303-21) using the
  ISO 13399 EXPRESS schema. It holds the tool's properties (symbols such as DC, APMX, LF, ZEFP,
  RE, DMM) and references to its documents.
- Optional: 3D models (STEP, per ISO 13399-80), drawings, icons.

## Architecture

1. **P21 reader** (`gtc/p21.py`): a small pure-Python reader for STEP Part 21 text
   (`#12=ENTITY(args);`), enough to follow ISO 13399 property references and read values with
   their units. No compiled dependencies.
2. **Package reader** (`gtc/package.py`): opens a zip or folder, reads the meta data and class
   hierarchy, and lists tools lazily (a catalog can hold thousands of `.p21` files).
3. **Mapping** (`gtc/mapping.py`): GTC class + ISO 13399 properties to a FreeCAD tool bit:

   | ISO 13399 / GTC | FreeCAD tool bit |
   |---|---|
   | GTC class + RE (0, D/2, in between) | Shape: `endmill` / `ballend` / `bullnose` |
   | GTC drill / chamfer classes, SIG (point angle) | `drill` / `chamfer` / `vbit`, TipAngle |
   | DC | Diameter |
   | APMX | CuttingEdgeHeight |
   | LF / OAL | Length |
   | DMM | ShankDiameter |
   | ZEFP | Flutes |
   | RE | CornerRadius |
   | substrate / grade | Material (HSS / Carbide) |
   | designation, order code | Label; vendor ID kept for traceability |

   Symbol meanings to confirm against real packages. Tools the mapping can't place are listed
   as skipped, with the reason, never guessed.
4. **FreeCAD side** (`gtc/freecad_import.py`): FreeCAD 26.3's public tool API
   (`Path.Tool.toolbit.ToolBit.from_shape_id`, `Path.Tool.library` `Library.add_bit`,
   `Path.Tool.camassets.cam_assets.add`) to create tool bits and add them to a library.
5. **UI**: an **Import GTC Package...** command, added to the CAM workbench's tool menu and
   toolbar with `FreeCADGui.addWorkbenchManipulator` (the official hook; BIM uses it). FreeCAD's
   own library Import dialog has a fixed list of formats with no add-on hook, so the command is
   our own. The dialog: catalog tree with filters (type, diameter range, flutes), tick boxes,
   target library, then a summary of imported and skipped tools.

## Version 1 scope

- Solid round tools: flat, ball and bull-nose end mills; drills; chamfer mills.
- Geometry only. No feeds and speeds (GTC catalogs don't carry cutting data, to be confirmed on
  a real package): those go into 26.3 tool presets from the vendor's advisor.
- Not in v1: indexable tools (holder + insert assemblies), vendor 3D models as tool shapes.

## Risks

- **Data access:** GTC packages come from vendors (ask the Kennametal rep; Kennametal and
  Sandvik have processes for supplying GTC data). Vendor data is often incomplete (Siemens'
  own warning), so the mapping must cope with missing properties.
- **API stability:** 26.3's tool library API is new; test against each FreeCAD release.

## Later

- If FreeCAD adds a hook for import formats, appear in its own library Import dialog.
- Offer the importer to FreeCAD itself (FreeCAD's AI policy applies to upstream PRs).
