# MFEM

*MFEM* ([mfem.org](https://mfem.org)) is a library of modular **high-order finite element** methods — arbitrary-order H¹-conforming, discontinuous Galerkin, mixed and H(div)/H(curl) spaces on curved meshes — developed at LLNL and used as the discretization backbone of many research codes. Its mesh format, NURBS support and finite-element space machinery are what make it useful beyond WELSIM.

WELSIM supports MFEM **by case export**: **Tools → Export MFEM script** writes an MFEM mesh of your model (plus a machine-readable description of the study) into the study folder. WELSIM does not run MFEM and does not import MFEM results — MFEM is a library rather than a ready-made solver binary, so the export is the hand-off point to MFEM-based codes. The MFEM license text ships with the WELSIM installer, but no MFEM binaries are included.

For a survey of all open-source solvers supported by WELSIM, see [External solvers](external_solvers.md).

## Exporting the case

With a study in place — geometry, materials, mesh, boundary conditions — choose **Tools → Export MFEM script**. The export lands in the study folder (`<project folder>\<study name>`) and rewrites the whole set of files on every run.

| File | Content |
| --- | --- |
| `mfem_welsim.mmesh` | the model mesh in MFEM's own `MFEM mesh v1.0` format: vertices, edges, triangles, quadrilaterals, tetrahedra and hexahedra as the mesh contains them, with an integer **attribute** on every element and boundary element |
| `mfem.json` | a JSON description of the whole WELSIM model — physics, analysis settings, materials and boundary conditions, each item identified by the same ID that appears in the mesh attributes |
| `wsfem_ctrl.input` | a small manifest that names the mesh and the JSON file; it is the entry point for WELSIM's MFEM-based run services |

**Attributes are the mapping.** The mesh writer stamps each element with the ID of the model part it belongs to, and each boundary element with the ID of the boundary-condition group covering that face. That is the bridge to MFEM: in any MFEM code you select materials by element attribute and boundaries by boundary attribute, so WELSIM's parts and BC groups come across as selectable integer attributes in the `.mmesh`.

## Preprocessing

The export carries the same case preparation a WELSIM study uses:

- the model **mesh** (element types and curvature as meshed, linear elements by default);
- **part** identities (element attributes) so multi-material models stay separable;
- **boundary condition groups** (boundary attributes) so loads and supports are selectable on the surface of the model.

Physics semantics are not baked into the mesh — that is what `mfem.json` is for; a standalone MFEM program reads it only if the application is built to consume it.

## Using the exported mesh

MFEM itself is a library, so a typical workflow takes the `.mmesh` into code built on it:

1. Load `mfem_welsim.mmesh` in an MFEM example or your own application — the MFEM distribution's example codes (e.g. the Poisson and elasticity miniapps) accept external meshes the same way.
2. Select boundary attributes corresponding to your WELSIM BC groups to apply supports and loads (the `ID_<number>` naming in WELSIM tells you which object each attribute came from).
3. Use element attributes to assign per-part material parameters.
4. Postprocess with MFEM's own tools — the library's data-collection output opens in ParaView.

To run MFEM applications you need the library itself; build it from [mfem.org](https://mfem.org) sources, or use a build that ships with your MFEM-based solver.

## Units

The exported mesh keeps the model units and no length factor is written with it. Whatever
you do with the mesh afterwards, keep it and your physical values in one consistent set.


## Limitations

- **No run integration.** WELSIM never starts MFEM and reads no MFEM results; the export is one-way, and there is no WELSIM post-processing of MFEM output.
- **The files are rewritten on every export.** If you edit `mfem.json` or the manifest for a custom tool, save copies outside the study folder.
- **Attributes encode identity, not physics.** WELSIM's boundary-condition *values* live in `mfem.json`; the raw mesh only carries the numeric attributes, so plain MFEM example codes see geometry plus attribute numbers.
- Mesh fidelity is the WELSIM mesh as generated — no p-refinement or NURBS mapping is invented during export.

---
<small>
WelSim is not directly affiliated with MFEM. References to MFEM are solely for technical documentation purposes and software usage guidance.
</small>
