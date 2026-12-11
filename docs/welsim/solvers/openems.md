# openEMS

*openEMS* ([openems.de](https://openems.de)) is an open-source finite-difference time-domain (FDTD) solver for transient electromagnetic problems: antennas, broadband structures, scattering, shielding and SAR. WELSIM integrates it as a study solver: pick **openEMS** in the study settings, model the case exactly like any other WELSIM study, and solve — WELSIM writes the FDTD control deck and the mesh-derived geometry, runs the solver, and imports the results back into the result tree.

Unlike the frequency-domain FEM solvers (Palace), openEMS marches in time over a Cartesian grid. The whole 3D volume is discretized with a tensor grid whose cell size comes from the WELSIM mesh sizing, so the mesh you build in WELSIM directly controls the FDTD resolution.

## Getting openEMS

openEMS is **not** included in the WELSIM installer. Download and install it from the project's [download page](https://openems.de/index.php?option=com_content&view=article&id=93&Itemid=477) (Windows builds and Linux packages are both available).

Then point WELSIM at the executable:

1. Open **Preferences** (gear icon, or *Edit → Preferences*).
2. Select the **Third-party** page.
3. In the **openEMS** row, browse to `openEMS.exe` (the console executable inside the installed `bin` folder).

WELSIM also tries to detect an installed openEMS automatically when the field is filled in or the preferences page opens, and a matching version hint is shown next to the field. If the field is left empty, WELSIM falls back to looking for `openEMS` on the system `PATH`. When neither works, solving still writes the complete case folder but skips the run with a message in the message console.

The openEMS solver process is single-image; the global thread options on the *Solvers* preferences page do not apply to it.

## Starting an openEMS run

1. Create a study whose physics is **Electromagnetics** with a transient full-wave analysis type.
2. In **Study Settings**, set **Solver** to **openEMS**. (It also becomes available as an automatic choice for electromagnetic analyses; **Palace** remains the default electromagnetic solver under *Program Controlled*.)
3. Build the model — geometry or a mesh with per-part sizing, materials, electromagnetic boundary conditions, ports/probes — and set the time controls (steps / end time) like for any transient study.
4. Solve. WELSIM writes everything into the study folder and starts `openEMS` on the control file; progress appears in the message console.

The case folder contains, rewritten on every run:

| File | Role |
| --- | --- |
| `openems.xml` | the openEMS control deck (grid, boundary conditions, materials, ports, probes, time settings) |
| `<case>.msh` | the Gmsh mesh exported from the WELSIM mesh |
| `stl/` | one STL surface per part; `openems.xml` references them for the geometry materials |
| `run_openems.bat` / `run_openems.sh` | the script WELSIM uses to launch the solver — rerun it by hand to iterate on `openems.xml` without re-exporting |

Because CAD, mesh and control deck are decoupled, you can edit `openems.xml` or the STL set by hand and rerun `run_openems.bat`; WELSIM only overwrites them when you solve again from the GUI.

## Preprocessing

### Grid and mesh

openEMS solves on a structured Cartesian grid. The FDTD cell edge comes from the **Maximum Size** of the mesh control (Mesh Sizing), or, when not set, is derived from the model extent. Per-part local sizing in WELSIM refines the exported mesh, which in turn sets the resolution of the geometry snapping; keep at least a few cells across the smallest feature you care about. WELSIM aborts the export with an error before writing a deck whose grid would exceed a few million lines per axis — refine only the critical parts instead of shrinking the global cell.

### Materials

WELSIM classifies parts the same way as its other electromagnetic solvers:

| WELSIM | openEMS |
| --- | --- |
| *Metal* (PEC) body | perfect conductor over the part box |
| *Conducting sheet* (surface conductivity, thickness) | thin-sheet property on the surface |
| Dielectric with **Relative Permittivity** | electric material, relative permittivity |
| **Relative Permeability** | magnetic material, relative permeability |
| **Electrical Conductivity** | lossy dielectric (conductivity) |
| **Loss Factor** (loss tangent) | folded into the complex permittivity at the excitation frequency |
| Orthotropic *Relative Permittivity* / *Relative Permeability* (X/Y/Z values) | the three diagonal components |

Material properties that openEMS cannot represent (for example dispersive models) are skipped with a warning in the message console.

### Boundary conditions and excitations

Boundary conditions that fully cover an outer face select the FDTD boundary condition of that grid side — symmetry planes become magnetic conductor (PMC) sides, metallic backs become PEC sides, absorbing conditions map to the MUR absorbing type, and everything not otherwise covered stays a perfectly matched layer (PML). Conditions attached to internal faces or surfaces become openEMS property boxes:

| WELSIM condition | openEMS export |
| --- | --- |
| *Lumped Port* (resistance, optional L/C, direction) | lumped RLC element; with an excitation flag it becomes the driven port and the pulse source of the run |
| *Impedance* (Rs, Ls, Cs) | lumped RLC element |
| *Metal sheet* / *Conducting Sheet* | thin conducting sheet property |
| *Voltage* source | excited 50 Ohm lumped port (openEMS drives transient runs with a modulated pulse; the voltage amplitude has no direct equivalent) |
| *Terminal* | 50 Ohm lumped element |
| *Surface current* | current excitation box |
| *Probe* / field probes | time-signal traces (and frequency-domain companions) of the sampled field |

Wave ports, current-source excitations, tangential-H, radiation, periodic, sink, voltage-drop, floating-potential and electric-field conditions have no control-deck equivalent and are skipped with a warning — see [Limitations](#limitations).

## Solver controls

With **Solver = openEMS** the study settings show an extra group of rows:

| Property | Default | Meaning |
| --- | --- | --- |
| *OpenEMS PML Cells* | 10 | number of PML layers on each PML side of the grid |
| *OpenEMS Energy Limit* | −40 dB | total-energy drop that stops the time stepping early |
| *OpenEMS Gridding Speed* | Default | shown for completeness; openEMS has no control-deck option for geometry snapping speed, so this row is currently inert |
| *OpenEMS Burst Cycles* | 3.0 | shown for completeness; no control-deck option exists yet, so this row is currently inert |

The time window itself comes from the usual *Step Controls*: the number of timesteps is written when set, otherwise openEMS runs to the **Current End Time** (or, if that is unset, a 10 ns default with a warning) and stops early once the energy limit is reached.

## Postprocessing

After the run WELSIM imports everything openEMS wrote into the case folder:

* **Signal curves** — one text file per probe/port (named after the probe) with time columns and openEMS's derived integrals (reflection, S-parameters and other frequency-domain quantities arrive as the matching `_FD` companion files). These fill the result log, so port/probe traces plot like any other WELSIM curve.
* **Field dumps** — the HDF5 box dumps (`<box name>.h5`) that cover the model volume. WELSIM reads electric, magnetic, current-density, flux-density and SAR (local / 1 g / 10 g) samples, both the time-domain series and the frequency-domain samples, and creates the usual electromagnetic result objects (`Electric Field`, `Magnetic Field`, `Current Density`, …) on the grid. Vector and scalar quantities appear in the result tree with the standard component table, and tools such as *Max/Min Value* work on them.

For frequency-domain samples only the real part is imported (the imaginary slots exist but stay empty).

## Units

*openEMS* works in metres, and the mesh file carries the model units. The control XML
declares the conversion instead:

```
<RectilinearGrid DeltaUnit="0.001" ...>
```

`DeltaUnit` is metres per mesh unit, taken from the length unit you selected, and the same
factor is used for layer thicknesses and for the time-step estimate. A model built in
millimetres therefore runs with the right physical sizes.


## Limitations

* **Uniform Cartesian grid** — openEMS is a tensor-grid FDTD solver: resolution is controlled by the mesh sizing, and there is no conformal mesh-fitting; curved surfaces are staircased/snapped on the grid.
* **No wave ports** — waveguide/wave ports have no control-deck equivalent; model feeding with lumped ports instead.
* **No dispersive material models** — only the constant epsilon/mu/sigma (plus loss tangent at the excitation frequency) shown above; Drude/Lorentz models need manual editing of `openems.xml`.
* **Approximated excitations** — voltage sources and terminals become 50 Ohm lumped elements; current-source excitations are skipped.
* **Skipped conditions** — tangential-H, radiation, periodic, sink, voltage-drop, floating-potential and electric-field boundary conditions are dropped with a warning (use symmetry/PML sides instead).
* **Two GUI rows are inert** — *OpenEMS Gridding Speed* and *OpenEMS Burst Cycles* have no openEMS control-deck option yet.
* **Frequency-domain fields are real-part only** — imaginary parts are not imported.
* **Not bundled** — openEMS must be installed separately (see [Getting openEMS](#getting-openems)).

---
<small>
WelSim is not directly affiliated with openEMS. References to openEMS are solely for software usage guidance.
</small>
