# Palace

*Palace* ([awslabs.github.io/palace](https://awslabs.github.io/palace)) is an open-source finite-element (FEM) electromagnetic solver. It is built around frequency-domain FEM: its two flagship analyses are **Eigenmode** (resonant frequencies, Q factors and modal fields of cavities and resonators) and **Driven** (frequency sweeps with S-parameters and port quantities), and it also covers electrostatic, magnetostatic and transient full-wave analyses with the same finite-element engine.

WELSIM integrates Palace in two ways:

- **As a study solver.** Select Palace in the study settings and solve — WELSIM writes the case, starts the solver, and imports the results back into the result tree, like any built-in study.
- **By script export.** **Tools → Export Palace script** writes `palace_welsim.json` (plus the mesh) into the study folder, ready to run by hand or on [WELSIM Cloud](https://cloud.welsim.com). Both paths use the same case writer, so the exported file is exactly what a study run would generate.

## Getting Palace

Palace is **included in the WELSIM installer**. On first use WELSIM points at the bundled `palace.exe` (on Linux/macOS, `palace`) located in the WELSIM installation folder automatically — no configuration is needed in the normal case. The runtime libraries Palace depends on (MFEM, PETSc/SLEPc, ARPACK-NG, HYPRE, MUMPS, libCEED and friends) ship with WELSIM as well; they are listed under the third-party acknowledgements in the Help menu.

If you installed Palace yourself from the [Palace download site](https://awslabs.github.io/palace) and want WELSIM to use that build:

1. Open **Preferences**.
2. Select the **Third-party** page and use the **Palace (palace.exe)** row: browse to the executable, or press the auto-search button to locate an installed Palace.
3. The same **Palace file** field is also available on the **Solvers** preferences page.

**Tools → Install third-party software...** downloads and configures solvers that are *not* bundled (Elmer FEM, CalculiX, LAMMPS). Palace does not need it; the tool is only useful here when you want a standalone Palace build for other purposes.

If the configured path does not point at a valid executable, WELSIM reports it in the message console and does not start the run — re-check the path in **Preferences** rather than rerunning the study.

## Starting a Palace run

1. Create a study whose **Physics Type** is **Electromagnetics** and pick the **Analysis Type** (ElectroStatic, MagnetoStatic, Eigenmode, Driven, Transient Full-Wave).
2. In **Study Settings**, set **Solver** to **Palace**. With **Program Controlled**, electromagnetic studies automatically select Palace, so this row rarely needs touching.
3. Build the model — geometry with per-part materials, a mesh, and electromagnetic boundary conditions and ports — and solve.

During the run WELSIM rewrites the following files in the study folder (`<project folder>\<study name>`):

| File / folder | Role |
| --- | --- |
| `palace_welsim.json` | the Palace case: problem type, model/mesh reference, domains (materials), boundaries, solver settings |
| `mfem_welsim.mmesh` | the WELSIM mesh exported in MFEM format, referenced by the case file |
| `postpro/` | created by Palace during the run: log `palace.json`, indicator CSVs, and field output under `postpro/paraview/` |

The solver runs with a progress dialog and console output; the console echoes the exact executable and case file being run (`palace palace_welsim.json`), so the same command can be replayed from the study folder. When the run finishes, WELSIM reads the results back automatically. Because every file is rewritten on each solve, save hand-edited copies before modifying `palace_welsim.json` and rerunning it externally.

A few modeling notes that apply to every Palace study:

- The model length unit is carried into the case file, so the geometry unit (mm, m, ...) does not have to match the solver's internal metre base.
- Frequency quantities (driven sweep bounds, eigenmode target) are handled in GHz, matching the units in the imported results.
- Parts with no assigned material still occupy the mesh; assign the intended background material (e.g. Air) explicitly rather than relying on an implicit vacuum.

## Preprocessing

**Mesh.** The model mesh is exported to MFEM format with one volume attribute per part and one surface attribute per boundary condition object, so named selections drive the case definition. The polynomial order used by the solver follows the mesh: a linear mesh runs at second order, and a quadratic mesh (10-node tets) runs at third order.

**Materials.** The electromagnetic properties below are written into the domain definitions of every part sharing the material; a material used by several parts is written once and shared. Orthotropic values are exported as the three diagonal components (x, y, z). Only constant values are supported.

| WELSIM material property | Written as | Notes |
| --- | --- | --- |
| Relative Permittivity (isotropic / orthotropic) | `Permittivity` | constant only |
| Relative Permeability (isotropic / orthotropic) | `Permeability` | constant only |
| Electrical Conductivity (isotropic / orthotropic) | `Conductivity` | constant only |
| Dielectric Loss Tangent (isotropic / orthotropic) | `LossTan` | constant only |

**Boundary conditions.** Each boundary condition object becomes a boundary group in the case file:

| WELSIM boundary condition | Palace boundary | Parameters carried over |
| --- | --- | --- |
| Lumped Port | `LumpedPort` | R/L/C or Rs/Ls/Cs (per **Defined By**), **Direction**, **Excitation** flag |
| Wave Port | `WavePort` | **Mode**, **Offset**, **Excitation** flag |
| PEC | `PEC` | — |
| PMC | `PMC` | — |
| Symmetry | `PEC` or `PMC` | value 1 (or unset) → electric wall; value ≥ 2 → magnetic wall |
| Ground | `Ground` | — |
| Zero Charge | `ZeroCharge` | — |
| Absorbing | `Absorbing` | first-order; on a Driven model it also enables far-field sampling (100 sample points) on the same faces |
| Impedance | `Impedance` | Surface Resistance Rs, Surface Inductance Ls, Surface Capacitance Cs |
| Conductivity | `Conductivity` | surface conductivity + permeability |
| Voltage | `Terminal` | voltage value |
| Surface Current | `SurfaceCurrent` | direction vector |

For electrostatic and magnetostatic studies, at least one **Voltage** terminal (or a **Ground** boundary) defines the excitation; for driven studies, exactly the boundaries flagged as excited inject the incident wave; for eigenmode studies the model is usually closed by PEC/PMC boundaries.

## Solver controls

The rows shown under **Study Settings** depend on the analysis type; all of them are written into the case file:

| Study Settings row | Shown for | Effect on the Palace case |
| --- | --- | --- |
| **Start Frequency**, **End Frequency**, **Frequency Step** | Driven | frequency sweep interval and step |
| **Target Frequency**, **Number of Modes** | Eigenmode | shift (target) frequency and number of eigenvalues requested |
| **End Time**, **Time Steps**, saved-step interval | Transient Full-Wave | maximum simulated time, time-step size and the number of steps between saved states |
| **Time Solver**, **Excitation**, **Excitation Frequency**, **Excitation Width** | Transient Full-Wave | time integration scheme and source pulse shape (Sinusoidal, Gaussian, Differentiated Gaussian, Modulated Gaussian, Ramp, Smooth Step); frequency and width are used only for the harmonic and Gaussian-type pulses |
| **Relative / Absolute Tolerance**, **Maximum Iterations** | all types | linear-solver residual tolerance and iteration limit; the absolute tolerance also drives the eigenmode tolerance |
| **Direct Method** | all types | Program Controlled / Banded / MKL map to the solver default; SuperLU, StrumPack, MUMPS, AMS, BoomerAMG select their named backends |
| **Iterative Method** | all types | CG, GMRES, FGMRES, BiCGSTAB; any other choice falls back to the solver default |
| **Eigen Solver** | Eigenmode | shown, but currently not passed to Palace (see Limitations) |

The static analyses need no solver rows of their own: electrostatic and magnetostatic studies request field and boundary-quantity saving automatically, and every analysis is solved as a linear problem at the interpolation order implied by the mesh.

## Postprocessing

After the run, WELSIM reads the contents of the `postpro/` folder into the study's result tree:

- **Run summary** — from the Palace log: total degrees of freedom, mesh element count, elapsed time per stage, and the error-indicator norms (minimum, maximum, mean).
- **Eigenfrequencies** — for eigenmode studies the modal table is imported per mode: real and imaginary frequency (GHz) and Q; these drive the modal list and the per-mode field results.
- **Measurement curves** — every port/matrix/probe CSV the run produced is imported as chart curves and table columns, one row per frequency, time step or mode. Depending on the analysis type these include S-parameters (e.g. `S12 (dB)`), port voltage/current/impedance, modal and port Q, energy participation ratios, terminal capacitance/inductance matrices, surface forces and charges, probe E/B values, Floquet S-parameters and far-field (rE) samples. Open them through the **Solution** object's table and chart views — for example S11/S21 versus frequency after a driven run, or Re f, Im f and Q versus mode after an eigenmode run.
- **Domain energies** — driven and eigenmode studies request the electric, magnetic, capacitive and inductive energy sums over all parts; they arrive as curves over frequency, mode or time, useful for spotting resonances before inspecting fields.
- **Field results** — Palace writes ParaView field output per analysis type (`postpro/paraview/eigenmode`, `.../driven`, etc.); WELSIM loads it into the post-processor so the electric field, flux density and related quantities can be contoured, animated over frequency/time, and evaluated with the usual result objects (e.g. **Electric Field Result**). Eigenmode and driven runs step through modes or sweep frequencies like the modal and harmonic studies of the built-in solvers.

If a run produced no measurement CSVs (for example, a model without excited ports), the table falls back to the basic per-frequency or per-mode summary, so the Solution object is never empty after a successful solve.

## Units

*Palace* reads its mesh coordinates in metres, and WELSIM's mesh keeps the model units:
a model built with millimetres exports millimetre coordinates. The case closes the gap by
declaring the length, in `palace_welsim.json`:

```
"L0": 0.001
```

That number is metres per mesh unit, written from the length unit you have selected, so a
millimetre model gives `0.001` and Palace still sees the right distances. Checked with a
20 mm x 20 mm x 1 mm capacitor at 1 V: the run's terminal capacitance was 1.84167e-14 F,
against the metre-based value 1.84167e-14 F (a relative difference of about 7e-10).


## Limitations

- **CPU execution only.** The generated case always requests the CPU device; Palace's GPU offload options are not exposed.
- **Material data must be constant.** Frequency- or temperature-dependent (tabulated) permittivity, permeability, conductivity or loss tangent values are not written; a tabulated value stops the case from being generated.
- **Magnetic Loss Tangent is not exported** to Palace, even though the isotropic property exists in the material editor.
- **Time scheme selection is limited.** The study offers Newmark Beta and Central Difference, but these are not available in Palace: any choice other than Generalized Alpha falls back to Generalized Alpha.
- **Eigen Solver selection is ignored.** Choosing SLEPc, ARPACK or FEAST does not reach the case file yet; Palace applies its own default.
- **Iterative methods outside CG / GMRES / FGMRES / BiCGSTAB** (and the solver default, which also covers MINRES) fall back to the default Krylov method.
- **No dedicated symmetry planes.** Symmetry boundaries are rewritten as electric or magnetic walls, as Palace has no symmetry boundary group of its own.
- **Far-field extraction** is configured automatically only for driven studies with an Absorbing boundary; elsewhere far-field output is not requested.
- **Field output is ParaView-based only**; the alternative restart-style output formats are not enabled, so results should be inspected in WELSIM (or any ParaView reader).
- Like all file-connected solvers, the study folder is fully rewritten on every solve; keep copies of manually edited case files outside it.

---
<small>
WelSim is not directly affiliated with Palace. References to Palace are solely for technical documentation purposes and software usage guidance.
</small>
