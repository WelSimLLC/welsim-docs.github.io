# Fluid results

This page describes the result objects of the **Fluids (CFD)** analysis family — every quantity inside each object and how each value is obtained. For general result features — the result controller, display options, export — see [Using results](overview.md).

## Analysis subtypes

The Fluids physics defines two analysis subtypes:

| Physics | Analysis subtypes |
| --- | --- |
| Fluids (CFD) | **Steady**, **Transient** |

The **Governing Equation** property selects the formulation: **Incompressible Euler**, **Incompressible Navier-Stokes**, and **Incompressible RANS** are the incompressible options; **Euler**, **Navier-Stokes**, and **RANS** are the compressible options. Turbulence is modeled with **Spalart-Allmaras**, **Spalart-Allmaras Negative**, or **Shear Stress Transport**.

By default a fluid study runs on **SU2** (see [SU2](../solvers/su2.md)). WELSIM also generates flow decks for **Elmer FEM** (see [Elmer](../solvers/elmer.md)), and an **OpenFOAM** integration (see [OpenFOAM](../solvers/openfoam.md)) exists in the product; the per-solver status is stated under [Other solvers](#other-solvers).

## Where the data comes from

After an SU2 solve finishes, WELSIM opens the ParaView volume files that SU2 wrote into the study's solver folder:

| Analysis | File WELSIM opens | Contents |
| --- | --- | --- |
| **Steady** | `flow.vtu` | The volume solution: one point-data array per output field, on the volume mesh. |
| **Transient** | `flow_00000.vtu`, `flow_00001.vtu`, ... — one numbered file per saved output time step | The volume solution at that time step. |

Every fluid result quantity is a **nodal** value taken from these files; the same set of fields is available in every set of a steady or transient study, subject to the formulation conditions noted in the tables below.

Two more files take part in post-processing but do not feed the field objects:

* `history.csv` — SU2's convergence history. WELSIM reads every column into the solver log for convergence display. For fluid studies the WELSIM-generated setup requests the iteration/time columns and the root-mean-square residuals (`RMS_DENSITY`, `RMS_MOMENTUM_*`, `RMS_ENERGY`, `RMS_NU_TILDE`).
* `su2_welsim.cfg` — the generated setup. The **Objective Function** chosen on the Study Settings (Drag, Lift, Sideforce, Moment X/Y/Z, Force X/Y/Z, Thrust, Torque, ...) is passed to SU2 through its `OBJECTIVE_FUNCTION` keyword for the solver's own optimization runs; WELSIM does not surface drag/lift coefficient tables or curves of its own (see [Omissions](#omissions)).

### How SU2 fields map onto the result objects

WELSIM's SU2 reader imports each VTU point-data array into the result database with a small, fixed mapping:

* A **scalar** array is stored under its own name (e.g. `Pressure`, `Density`, `Mach`, `Pressure_Coefficient`, `Y_Plus`, `Nu_Tilde`, `Laminar_Viscosity`, `Eddy_Viscosity`). The only renamed array is `Temperature`, stored as the internal `TEMP` channel.
* A **3-component vector** array is split into three channels with `X`, `Y`, `Z` suffixes — the `Velocity` array becomes `VelocityX/Y/Z`, `Momentum` becomes `MomentumX/Y/Z`, and `Skin_Friction_Coefficient` becomes `Skin_Friction_CoefficientX/Y/Z`.
* **Total (magnitude) channels are the only values WELSIM recomputes.** When `VelocityT` or `MomentumT` is requested, the reader derives it on demand from the stored components as √(X² + Y² + Z²).

Everything else — pressure coefficient, Mach number, Y+, skin-friction components, viscosities, the turbulence variable — is computed by **SU2 itself** and read directly; WELSIM never re-derives these from other fields.

## Result objects

The fluid result group contains these objects, each created from the **Fluids** menu / toolbar or by right-clicking the Answer object and choosing **Insert Results ...**:

**Pressure**, **Velocity**, **Velocity Vector**, **Density**, **Pressure Coefficient**, **Mach Number**, **Laminar Viscosity**, **Eddy Viscosity**, **Y+**, **Nu_tilde**, **Skin Friction Coefficient**, **Momentum**.

### Pressure

Nodal static pressure. **Pressure** is available in every formulation.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Pressure** | **Read** — `Pressure` array in `flow.vtu` / `flow_NNNNN.vtu`. | ✔ | ✔ |

### Velocity

Nodal velocity with five entries in its **Type** dropdown; all of them resolve to the single `Velocity` vector array of the SU2 output. The Velocity objects are offered on **incompressible** studies only (Governing Equation **Incompressible Euler / Navier-Stokes / RANS**); on a compressible formulation the insert command is not available — use [Momentum](#momentum) there.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Velocity X** / **Velocity Y** / **Velocity Z** | **Read** — component channels `VelocityX/Y/Z` from the `Velocity` vector array. | ✔ | ✔ |
| **Total Velocity** | **Recomputed by WELSIM** — √(VelocityX² + VelocityY² + VelocityZ²) evaluated on demand from the stored components. | ✔ | ✔ |
| **Vector Velocity Field** | **Read** — the same velocity components displayed as vector arrows. | ✔ | ✔ |

### Density

Nodal density; present for both incompressible and compressible runs.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Density** | **Read** — `Density` array in `flow.vtu` / `flow_NNNNN.vtu`. | ✔ | ✔ |

### Pressure Coefficient

Nodal pressure coefficient, C<sub>p</sub>. SU2 computes the value with its own free-stream definition; WELSIM reads it without recomputation. The object is valid for **incompressible** studies — on a compressible formulation it is rejected during evaluation.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Pressure Coefficient** | **Read** — `Pressure_Coefficient` array, computed by SU2. | ✔ | ✔ |

### Mach Number

Nodal Mach number. The object is valid for **compressible** studies only (Governing Equation **Euler / Navier-Stokes / RANS**); on incompressible studies it is rejected during evaluation, because SU2 writes the `Mach` field only for compressible flow.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Mach Number** | **Read** — `Mach` array, computed by SU2. | ✔ | ✔ |

### Momentum

Nodal momentum vector, valid for **compressible** studies only (the conserved momentum is a solution variable of the compressible formulation). Its **Type** dropdown offers:

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Momentum X** / **Momentum Y** / **Momentum Z** | **Read** — component channels `MomentumX/Y/Z` from the `Momentum` vector array. | ✔ | ✔ |
| **Total Momentum** | **Recomputed by WELSIM** — √(MomentumX² + MomentumY² + MomentumZ²) evaluated on demand from the stored components. | ✔ | ✔ |
| **Vector Momentum** | **Read** — the same momentum components displayed as vector arrows. | ✔ | ✔ |

### Laminar Viscosity

Nodal dynamic (laminar) viscosity of the fluid model.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Laminar Viscosity** | **Read** — `Laminar_Viscosity` array, computed by SU2 for viscous runs (Navier-Stokes / RANS; incompressible or compressible). Euler runs write no such field. | ✔ | ✔ |

### Eddy Viscosity

Nodal turbulent eddy viscosity, available when a turbulence model (**Spalart-Allmaras**, **Spalart-Allmaras Negative**, or **Shear Stress Transport**) is selected.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Eddy Viscosity** | **Read** — `Eddy_Viscosity` array, computed by SU2 when a turbulence model is active. | ✔ | ✔ |

### Nu_tilde

Nodal Spalart-Allmaras working variable, available with the **Spalart-Allmaras** (or **Spalart-Allmaras Negative**) turbulence model.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Nu_tilde** | **Read** — `Nu_Tilde` array, a solution variable of SU2's Spalart-Allmaras model. | ✔ | ✔ |

### Y+

Nodal non-dimensional wall distance. SU2 writes it for viscous (boundary-layer-resolving) runs; the meaningful values lie on wall marker nodes, and the field is non-zero there.

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **Y+** | **Read** — `Y_Plus` array, computed by SU2 for viscous runs. | ✔ | ✔ |

### Skin Friction Coefficient

Nodal skin-friction coefficient vector on walls, written by SU2 for viscous runs. Its **Type** dropdown offers:

| Quantity (Type) | Source | Steady | Transient |
| --- | --- | --- | --- |
| **X** / **Y** / **Z** | **Read** — component channels `Skin_Friction_CoefficientX/Y/Z` from the `Skin_Friction_Coefficient` vector array. | ✔ | ✔ |
| **Total** | Resolves to the channel `Skin_Friction_CoefficientT`. SU2's volume output writes only the X/Y/Z components, and WELSIM's on-demand magnitude derivation covers velocity and momentum only, so this entry currently has no data source. | — | — |

## Chart and Tabular Data

As with every result family, the fluid result objects fill **Minimum Value** / **Maximum Value** per set and list per-set extremes in the **Chart** and **Tabular Data** windows; **Result By** switches between **Set Number** and **Time**. For transient SU2 runs the set timeline comes from the saved output files, and the solver-level history view shows the `history.csv` residual columns.

## Other solvers

* **Elmer FEM.** WELSIM generates flow decks for Elmer (`elmer_welsim.sif`, with Euler-Wall, Inlet, and Velocity boundary conditions) and its Elmer reader parses the single ASCII result file that holds every saved step (`elmer_welsim.result`, older `elmer_welsim.rst`, or a `*.result` / `*.rst` / `*.ep` file in the solver folder). In that file the flow fields are stored under the internal channels `V1/V2/V3` (velocity components), `V123` (total velocity, **recomputed by WELSIM** as √(V1² + V2² + V3²)), and `P` (pressure); `SaveScalars` curves are collected into the chart timeline. The fluid result objects above, however, resolve their values through SU2 channel names (`Pressure`, `VelocityX`, ...), which the Elmer flow fields do not provide — field display through these objects in an Elmer flow study is not available in the current version.
* **OpenFOAM.** Script generation and a run entry point exist, but OpenFOAM is not one of the selectable study solvers and no post-processing result path (solved state, file format, or reader) is wired for it, so no fluid results are imported from OpenFOAM runs in the current version.

## Omissions

The following were checked in the source and are deliberately not documented as available:

* **No drag/lift (C<sub>d</sub>/C<sub>l</sub>) result tables.** No force- or moment-coefficient result object exists; the configured **Objective Function** only sets SU2's `OBJECTIVE_FUNCTION` keyword, and the `HISTORY_OUTPUT` columns WELSIM requests do not include force coefficients.
* **No Temperature result object for fluids.** The **Temperature** object belongs to the thermal group. The SU2 `Temperature` array is still imported (as the `TEMP` channel) and reachable from **User-Defined Results**, but no dedicated CFD temperature object exists.
* **No Energy result object.** An internal `Energy` channel name is defined (SU2 writes the compressible `Energy` array), but no fluid result object exposes it.
* **Skin Friction Coefficient → Total** has no source channel, as stated in its table above.
