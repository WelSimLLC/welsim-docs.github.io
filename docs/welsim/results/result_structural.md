# Structural results

This page documents the result objects of the **Structural** analysis family: every object, every quantity inside it, and **where each value comes from** — which solver output file WELSIM reads it from, or which formula WELSIM uses to recompute it. For general result features (result controller, display, export) see [Using results](overview.md).

## Analysis subtypes

| Physics | Analysis subtypes |
| --- | --- |
| Structural | **Static**, **Transient**, **Modal**, **Spectrum Response** |

## Solvers and the result files WELSIM imports

Each structural solver writes its results to a dedicated file inside the study's solver folder. WELSIM reads that file after the solve and maps its fields onto the result objects below.

| Solver | Result file imported | Notes |
| --- | --- | --- |
| [CalculiX](../solvers/calculix.md) | `calculix_welsim.frd` (older jobs: `calculix_welsim.dat`) | Block-based `.frd` format. WELSIM maps the `DISP`, `STRESS`, `TOSTRAIN`/`ELET`, `FORC`, `VEL`, and `ACEL` data sets. The step time or eigenfrequency of each set is taken from the `100CL` lines (the `.sta` log is also read for the step/time history). |
| [Elmer](../solvers/elmer.md) | `elmer_welsim.result` (fallbacks: `elmer_welsim.rst`, `case.result`, any `*.result`/`*.rst`/`*.ep`) | One binary result file holds all saved steps. Elmer variable names (`displacement 1`, `stress 1`, `strain 1`, `velocity 1`, `tresca`, `principal stress 1`, …) are renamed to WELSIM's internal channels at read time. |
| FrontISTR | `file_rst.0.<set>` — one AVS UCD file per output set (text `COMPLETE_REORDER_AVS` or the binary `BIN_COMPLETE_AVS` variant) | AVS field names are WELSIM's internal channel names already (`U`, `V`, `W`, `SIG00`…, `V1`…, `RFX`…, `ENEEL`…). The solver log `0.log` additionally supplies per-step time, per-quantity min/max, and the modal table. |
| OpenRadioss | `radioss_welsimA001`, `radioss_welsimA002`, … — one binary `.anim` file per output cycle (1-based) | Vector fields stored as `_x`/`_y`/`_z`/`_t` in the anim file (`Displacement_x`, `Velocity_x`, `Contact Forces_x`, …) are renamed to internal channels on import; global energy/momentum history comes from the Radioss log. |

There are two ways a quantity gets its values, and each table below names which one applies:

* **Read** — the channel exists in the solver output file and is imported directly.
* **Recomputed by WELSIM** — the solver file has no such channel; WELSIM computes the value from channels already loaded.

The recomputations WELSIM performs on structural data:

| Recomputed quantity | Formula |
| --- | --- |
| Total (magnitude) values — `Total Deformation`, `Total Velocity`, `Total Acceleration`, `Total Reaction Force`, `Total Rotation`, `Total Contact Force`, `Total Principal Stress`/`Strain` | `sqrt(x² + y² + z²)` over the stored components |
| von Mises stress / strain | Standard von Mises combination of the six stored tensor components (six normal/shear values → one scalar) |
| Principal stresses / principal strains | Eigen-decomposition of the symmetric 3×3 tensor, closed-form trigonometric solution, roots ordered **P1 ≥ P2 ≥ P3** |
| Tresca stress | `max(|P1−P2|, |P2−P3|, |P3−P1|) / 2` from the three principal stresses |

!!! note "When a quantity has no source"
    If neither a solver channel nor a derivation exists for the selected quantity (for example *Tresca Stress* with CalculiX results), WELSIM reports in the console that the quantity was not computed instead of plotting a contour.

## Deformation

Nodal translation of the model; the modal "mode shape" plot is also a deformation result.

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Deformation X / Y / Z** | **Read.** CalculiX `DISP` block; Elmer `displacement 1..3`; FrontISTR channels `U`, `V`, `W` in the AVS file; OpenRadioss `Displacement_x/y/z` anim vectors. | Static, Transient, Modal |
| **Total Deformation** | **Read or recomputed.** Imported as-is when the solver writes a total channel (`UVW`); otherwise WELSIM computes `sqrt(U² + V² + W²)` at evaluation. OpenRadioss `Displacement_t` is converted on import. | Static, Transient, Modal |
| **Vector Deformation** | Same three components displayed as vectors. | Static, Transient, Modal |

## Rotation

Nodal rotation — exists only where the elements have rotational degrees of freedom (beam and shell models).

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Rotation X / Y / Z** | **Read.** CalculiX writes rotations as components 4–6 of the `DISP` block for beam/shell elements; Elmer writes `rotation 1..3`. | Static, Transient, Modal (beams/shells only) |
| **Total Rotation** | **Recomputed by WELSIM:** `sqrt(ROTX² + ROTY² + ROTZ²)`. | Same |

## Stress

Nodal stress tensor from the solver's element integration points, projected to the nodes.

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Normal Stress X / Y / Z** | **Read.** CalculiX `STRESS` block; Elmer `stress 1..6`; FrontISTR `SIG00/SIG11/SIG22`; OpenRadioss `GPS SIGXX/SIGYY/SIGZZ` tensors. | Static, Transient, Modal |
| **Shear Stress XY / YZ / XZ** | **Read**, same channels (`SIG01/SIG12/SIG02` internally). | Static, Transient, Modal |
| **von-Mises Stress** | **Recomputed by WELSIM** from the six stress components for CalculiX and Elmer (at import/read time). **Read** for OpenRadioss (native `GPS Von Mises` channel) and FrontISTR (`SIGVM` channel in the AVS file). | Static, Transient, Modal |
| **Tresca Stress** | **Read** from Elmer's `tresca` variable (or derived from its principal stresses if absent). **Recomputed by WELSIM** for FrontISTR from the principal stresses (FrontISTR never outputs it). **Not available** for CalculiX or OpenRadioss. | Static, Transient, Modal |

## Strain

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Normal Strain X / Y / Z** | **Read.** CalculiX `TOSTRAIN` block (total strain) or `ELET` (elastic strain); Elmer `strain 1..6`; FrontISTR `EPS00/EPS11/EPS22`; OpenRadioss `GPSTRAIN EPSXX/EPSYY/EPSZZ`. | Static, Transient, Modal |
| **Shear Strain XY / YZ / XZ** | **Read**, same channels (`EPS01/EPS12/EPS02`; note FrontISTR stores engineering shear `γ = 2ε`). | Static, Transient, Modal |
| **von-Mises Strain** | **Recomputed by WELSIM** from the six strain components — currently only for Elmer results. Not written by the other solvers and not derived for them. | Static, Transient, Modal (Elmer) |

## Principal Stress

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Principal Stress X / Y / Z** | P1, P2, P3 (largest to smallest). **Read** from FrontISTR's native `PSIG_x/y/z` channels; **recomputed by WELSIM** from the stress tensor when the output omits them. For Elmer, derived from its `principal stress 1..3` variables. **Not available** for CalculiX or OpenRadioss. | Static, Transient, Modal |
| **Total Principal Stress** | **Recomputed by WELSIM:** magnitude `sqrt(P1² + P2² + P3²)` of the principal triplet. | Same |
| **Vector Principal Stress** | The three principal directions/values drawn as vectors. | Same |

## Principal Strain

Same scheme as Principal Stress, over the strain tensor. Read as FrontISTR-native `PEPS_x/y/z` or recomputed by WELSIM from the `EPS` tensor (shear components halved to tensor values first); Elmer via `principal strain 1..3`. Not available for CalculiX or OpenRadioss. Quantities: **Principal Strain X / Y / Z**, **Total Principal Strain**, **Vector Principal Strain**.

## Reaction Force

Nodal forces the constraints exert on the model — at fixed and supported nodes.

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Reaction Force X / Y / Z** | **Read.** CalculiX writes them in the `FORC` data set of the `.frd` file; FrontISTR writes `RFX/RFY/RFZ` in the AVS file. **Not available** for Elmer or OpenRadioss. | Static, Transient, Modal |
| **Total Reaction Force** | **Recomputed by WELSIM:** `sqrt(RFX² + RFY² + RFZ²)`. | Same |

To get the resultant on a support region, use the **Reaction Force** probe object: it sums the nodal reaction components over the nodes of a selected group.

## Contact Force

Forces transferred across contact interfaces.

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Contact Force X / Y / Z** | **Read.** OpenRadioss `Contact Forces_x/y/z` anim vectors; FrontISTR contact-force channels in the AVS output when contact pairs are defined. **Not available** for CalculiX or Elmer. | Static, Transient |
| **Total Contact Force** | **Recomputed by WELSIM:** `sqrt(x² + y² + z²)` (for OpenRadioss the `Contact Forces_t` channel is converted on import). | Same |

## Strain Energy

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Elastic Energy** | **Read** from the FrontISTR AVS channel `ENEEL`. No other structural solver channel feeds this object, and WELSIM does not integrate stress × strain to synthesize one. | Static, Transient |
| **Plastic Energy** | **Read** from the FrontISTR AVS channel `ENEPL`. | Static, Transient (plasticity) |
| **Strain Energy** | Currently resolves to the same elastic-energy channel `ENEEL`. | Static, Transient |

For OpenRadioss, global energy histories (kinetic, internal, total) are not nodal fields but log values shown in the solution's Chart/Tabular Data window.

## Frequencies (Modal analysis)

There is no separate "Frequencies" result object — the eigenfrequencies are result metadata attached to the solution:

* **FrontISTR** modal runs: the `0.log` file contains a modal table per mode — mode index, eigenvalue, angular frequency, frequency, participation factors, and effective masses. The **Solution** object's Chart/Tabular Data window shows the **Mode** versus **Frequency** table.
* **CalculiX** frequency runs: each result set's `100CL` value in `calculix_welsim.frd` is the mode's eigenfrequency; switch the result controller **Result By** to **Time/Frequency** to step through modes by frequency.

Mode shapes themselves are plotted with the Deformation, Rotation, and Stress objects evaluated at the desired mode/set.

## Availability by analysis subtype

| Subtype | Result content |
| --- | --- |
| **Static** | Full set: deformation, rotation, stress/strain (incl. von Mises), principal values, reaction forces, contact forces, energies (FrontISTR). |
| **Transient** | Everything above at each time step, **plus** Velocity and Acceleration objects (CalculiX `VEL`/`ACEL` blocks, FrontISTR `V1..V3`/`A1..A3`, OpenRadioss `Velocity`/`Acceleration` vectors). Min/max of every quantity versus time appears in the Chart and Tabular Data windows. |
| **Modal** | One result set per mode: mode-shape deformation/rotation, stress/strain of the mode shape, and the Mode–Frequency table. |
| **Spectrum Response** | Study settings (**Start Mode** / **End Mode**) exist and Nastran/Abaqus/FrontISTR case writers accept the subtype — but there is no spectrum-superposition result import. A FrontISTR spectrum study is written as a transient dynamic case, so its results follow the Transient row. |

## Charts and Tabular Data

* The **Solution** object's Tabular Data/Chart window lists the step timeline: **Set Number** versus **Time** (structural runs), or **Mode** versus **Frequency** (FrontISTR modal runs), or the Radioss energy/momentum columns.
* Each structural result quantity contributes a **Minimum**/**Maximum versus Time** pair to those tables (columns: Set Number, Time, quantity Min, quantity Max), so a chart of the peak response over the whole model is available for every object on this page.
* A result object's own table lists the value at every node for the selected set; the legend shows the current min/max, which can also be overridden manually (see [Using results](overview.md#result-legend)).

!!! note "User-Defined Results"
    Every internal channel named on this page (`UVW`, `SIGVM`, `RFX`, `ENEEL`, `A1`, …) can also be plotted through a User-Defined Result expression — see the expression table in [Using results](overview.md#user-defined-result-expressions).
