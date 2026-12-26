# ObjTriadBerth · v1.0

[配布ZIPをダウンロード](./ObjTriadBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Compose independent Wavefront OBJ fragments without drifting vertex, texture or normal references.** Offline, intentionally bounded. Japanese: README.ja.md（配布ZIP内: `README.ja.md`）.

A hand-authored or generated OBJ fragment has three independently numbered tables: v, vt and vn. Positive indices are one-based; negative indices count backward from the declarations available at the face's own line. Simply concatenating files or moving all declarations first can change what a corner references. Names such as Panel and Clay can also collide. This utility resolves each corner in its original file, adds the appropriate per-domain offset and writes positive indices. It retains numeric lexemes and ordered face corners, and provides three output layouts plus a report. Existing applications can merge OBJ files, but an import/export cycle need not retain exact source lexemes, identity and independent corner indices.

## Use
Python 3.10+ standard library. No account, external API, internet, paid package. Extract:

    python3 obj_triad_berth.py examples/case00/manifest.json my-review

Use a new destination folder. The source files are untouched. A candidate has report.json and:
- merged.obj with all attribute declarations before faces.
- streamed.obj with original declaration/state order within each fragment, a smoothing reset between fragments, and positive global indices.
- standalone_PartN.obj with original declaration/state order and the original per-file table scope but positive local indices.
- When material mode is used, merged.obj and streamed.obj both reference merged.mtl; each standalone file references its own sibling MTL. Keep each companion beside its OBJ.

Candidate means supported file semantics, not approval of every target application's editable state. For Blender 4.3.2 installed on PATH:

    python3 native_check.py examples/case00/manifest.json my-review my-native-receipt.json

It compares the saved files and report with exact regeneration before import. It copies only supported source bytes and regenerated candidate bytes into a temporary folder, imports via actual Blender OBJ importer and compares position, UV, numeric corner normal, material values, groups, vertex counts, smoothing and custom-normal flags. Native receipt must be new. verified_combined recommends one merged layout when strict comparison passes; verified_standalone_only recommends sequential standalone imports into a clean scene. native_mismatch_hold (exit 2) when no strict candidate or comparison cannot be completed; modified files held before native load. Both combined layouts can have unchanged visible corner normals yet different editable flags. In this test that occurs on 21/28 projects, and standalone sequential import preserved all observed flags in 28/28. Existing scene names, modifiers, meshes, materials, rendering, export/reimport and other apps are not covered. Keep backups and inspect results.

## Input
Manifest alongside all fragments, only sibling basenames. Example:

    {
      "naming": "namespace",
      "fragments": [
        {"id":"Part0","obj":"frag0.obj","mtl":"frag0.mtl"},
        {"id":"Part1","obj":"frag1.obj","mtl":"frag1.mtl"}
      ]
    }

namespace prefixes object/group/material names with fragment id + double underscore. preserve leaves original names unchanged and holds if any names in the same domain collide (case-insensitive). All materials must either be explicit per fragment, or all mtl fields null and no mtllib/usemtl. OBJ mtllib must match manifest exactly and name just the sibling file. Namespaced outputs are intended for final handoff, not direct recursive input (double underscore is reserved). Report lists source hashes, counts, offsets, negative refs, corner forms, name maps and output hashes.

Boundaries: max 16 fragments, 4 MiB/file, 16 MiB aggregate, manifest 256 KiB, 100,000 records/fragment, 1024 objects/fragment, 256 materials/MTL, 4096-char line. ASCII directives, identifiers limited to safe names, no unknown/reopened object, one explicit group per face, no loose positions or empty objects. v exactly 3, vt exactly 2, vn exactly 3 nonzero. Finite decimal/scientific numeric lexemes ≤32 chars, exponent ±9, magnitude ≤1e6. Only nondegenerate planar convex triangles/quads, positive/negative already-declared refs, no zero, no forward refs, one consistent corner form per face (v, v/vt, v//vn, v/vt/vn). s off/0/positive integer. Restricted MTL newmtl, explicit Kd, optional Ka/Ks/Ns/d/illum=0..2; no textures, paths, additional property/extension, external resources, lines/points/curves, polygons with >4 corners, vertex color/homogeneous records, arbitrary OBJ material formats or comments/format preservation. Unsupported data holds, rather than silently dropping it. Not a renderer, mesh repair, welding, rigging or general scene converter.

## Invariant
With local table count n at a face line and signed index i, positive index local=i; negative local=n+i+1. Global index=local+sum(size of corresponding table in prior fragments). Apply independently for v, vt, vn; absent dimensions remain absent. Case01 Part1 first full corner 7/1/-2 resolves to 7/1/4 (normal count 5), plus offsets 18/16/6 => 25/17/10. The four corner syntaxes stay distinct. No re-triangulation, welding, coordinate transform or rounding of declarations. Standalone uses local positive indices, not global offsets, and preserves original declaration and state sequence.

## Verified
31 CLI projects: 28 candidates and 3 holds, 83 source fragments, 21 namespace / 7 preserve. Independent authored fixture + distinct positive-index parser validated all three output layouts against exact tables, corner refs, state and MTL: 2,557 attribute records, 499 faces, 1,830 corners, 3,736 domain refs, 130 materials; 2,528 negative refs across three domains (1,187 v, 736 vt, 605 vn). Additional 671 projects: 15,433 declarations, 3,355 faces, 12,078 corners, 23,486 domain refs, 2,148 materials, 15,536 negative refs. Four wrong-domain/material controls and seven malformed mutations rejected.

Actual Blender 4.3.2: all 3 layouts per 208 objects/499 faces/1,830 corners, position, UV, numeric corner normals, material state, group membership, vertex counts and UV-layer presence equal to source import, max numeric difference 0. Independent authored coordinates checked source and candidate per layout: 3,660 position triples, 2,000 UV pairs, 1,812 explicit unit-normal triples; max errors 0, 2e-8 and 2.88e-5 respectively (Blender native normal representation). Combined layouts both differ in 42 custom-normal flags and 48 smooth-face flags, 7/28 projects strict. Standalones loaded sequentially into the same clean scene; 28/28 strict, zero flag differences. Recommended streamed 7, standalone 21. Deliberately wrong v and vt controls changed 4 and 1 native corners. Single-project checker verified both recommendation types, and held a modified resource before import. Actual visual rendering, downstream editing/roundtrip and other importers not verified. No speed or universality claim.

    bash tests/verify_release.sh /absolute/new-proof-dir

Regenerates all examples, outputs, independent and native evidence, overview PDF. Tests require installed Blender 4.3.2 and ReportLab (overview only); the normalizer is stdlib. Source links and existing-tool comparison in SOURCES.md. Synthetic examples and original code/docs MIT.
