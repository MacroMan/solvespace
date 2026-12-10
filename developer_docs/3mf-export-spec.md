# 3MF mesh export: design spec

Status: agreed design, not yet implemented.

## Goal

Export the active group's mesh as a 3MF file with per-triangle colours, so
multi-filament slicers (Creality Print, Orca, Bambu Studio, PrusaSlicer) can
map SolveSpace group colours to filaments.

## Background

- Upstream maintainer approved a PR, asking for a "minimally invasive" change
  with no new dependencies, and was wary of 3MF feature creep.
- The maintainer suggested adding colour to STL instead. Declined: the main
  slicers ignore STL colour bytes, so it would not reach multi-filament printing.
  The maintainer has been told this.
- Assumption: slicers read 3MF core `basematerials` as colour regions. **Check
  this with a hand-made 3MF in Creality Print before writing the C++.**

## Scope

In:
- Geometry and per-triangle colour (3MF core spec `basematerials`).

Out:
- STL colour.
- `Metadata/`, thumbnails, build-plate or print settings.
- Vendor extensions (`slic3rpe:*`, Bambu/Orca `paint_color`).
- Deflate compression.
- Automated tests.

## Code changes

| File | Change |
|---|---|
| `src/export.cpp` | `.3mf` branch in `ExportMeshTo`; new `ExportMeshAs3mfTo`; static ZIP helpers; add `.3mf` to the "can't identify output file type" error |
| `src/solvespace.h` | Declare `void ExportMeshAs3mfTo(FILE *f, SMesh *sm);` next to the other mesh exporters |
| `src/platform/gui.cpp` | `MeshFileFilters` entry: `{ CN_("file-type", "3MF mesh"), { "3mf" } }` |

- The CLI goes through `ExportMeshTo`, so it gets 3MF support with no extra change.
- Do not touch the translation `.po` files.
- Do not add `.wrl` to the error message, although it is missing too. Mention
  it in the PR description instead.

## Model (`3D/3dmodel.model`)

- `unit="millimeter"`. Coordinates are divided by `SS.exportScale` and written with `%.6f`.
  SolveSpace forces the C numeric locale, so the decimal separator is always `.`.
- Resources:
  - `<basematerials id="1">` with one `<base>` per distinct triangle colour:
    `name="#RRGGBB" displaycolor="#RRGGBB"`. Alpha is dropped.
  - One `<object id="2" type="model" pid="1" pindex="0">` for the whole
    `displayMesh` of the active group.
- Every triangle carries `v1 v2 v3 pid="1" p1="k"`, where k is the triangle's
  colour index.
- `<build><item objectid="2"/></build>`, with no transform.

### Vertex dedup

- Use a `std::map` keyed on coordinates rounded to `LENGTH_EPS`. That is O(n log n).
  Do not reuse `SPointList`: its lookup is a linear scan, so dedup is O(n²).
- Skip any triangle whose three indices are not all distinct after dedup.
  3MF forbids such triangles.
- Add a short comment explaining both points.

## ZIP container

- Entries: `[Content_Types].xml`, `_rels/.rels`, `3D/3dmodel.model`.
- Stored entries only (method 0). Build each entry in memory as a `std::string`,
  so the size and CRC are known before its local header is written.
  There are no data descriptors and no ZIP64.
- CRC-32 comes from the vendored zlib (`crc32`). There is no new dependency.
- Timestamp: current local time (`std::time` and `localtime`), packed into DOS date/time.
- Implemented as static functions in `export.cpp`, with no new files and no CMake change.
- Comment each header field and cite PKWARE APPNOTE section 4.3.

## Error handling

Match the existing exporters. `ExportMeshTo` already checks that the file opened.
`fwrite` results are not checked. `ShowNakedEdges` already warns about
non-manifold meshes.

## Verification (no harness test)

- `unzip -t` and `zipinfo` output in the PR description.
- A pass from the 3MF Consortium validator.
- Screenshots from Creality Print, Orca and PrusaSlicer showing the colours mapped
  to filaments.

## Size and PR shape

About 170–200 added lines and about 3 changed lines, across 3 files. One PR, two commits:

1. `export: add minimal stored-ZIP writer`
2. `export: add 3MF mesh export with per-triangle colours`

Squash these if the compiler warns that the static helpers in commit 1 are unused.

| Part | Lines |
|---|---|
| ZIP writer | 60–75 |
| Content types and rels | 15–20 |
| `ExportMeshAs3mfTo` | 70–90 |
| Dispatch, declaration, filter, error message | about 7 |

Risk: if the slicers do not read `basematerials`, adding vendor attributes could
double the size. That work would go in a separate follow-up PR.
