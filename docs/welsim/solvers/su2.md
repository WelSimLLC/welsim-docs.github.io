# SU2

*SU2* ([su2code.github.io](https://su2code.github.io)) is an open-source computational fluid dynamics suite developed by the SU2 Community. It solves **compressible and incompressible** flow — Euler, Navier–Stokes and RANS, steady and unsteady — with Spalart–Allmaras and Menter SST turbulence models, and it carries the adjoint machinery behind shape optimization.

WELSIM integrates SU2 in two ways:

- **As a study solver.** Select **SU2** in the study settings (it is the default solver for fluid studies) and solve — WELSIM writes the SU2 configuration and mesh, starts the solver, and imports the history and flow-field results back into the result tree.
- **By script export.** **Tools → Export SU2 script** writes `su2_welsim.cfg` and `mesh_welsim.su2` into the study folder, ready to run by hand or on [WELSIM Cloud](https://cloud.welsim.com). Both paths use the same case writer, so the exported files are exactly what a study run generates.

For a survey of all open-source solvers supported by WELSIM, see [External solvers](external_solvers.md).

## Getting SU2

A WELSIM-compatible SU2 build (**SU2_CFD**) ships **with the WELSIM installer** — no separate download is needed, and the SU2 license files come with the installer as well. WELSIM points at the bundled executable by default.

To use a different SU2 instead (or to repair a moved installation):

1. Open **Preferences** and select the **Third-party** page.
2. In the **Su2** row, browse to your `SU2_CFD` executable, or press the auto-search button to locate one.

Thread control is global: on the **Solver** preferences page, either use all logical cores or set a fixed thread count; WELSIM passes it to SU2 with its native threading option when a fixed count is chosen.

## Starting an SU2 run

1. Create a **Fluid** study (steady or transient) and build the model — geometry, fluid material, mesh (linear elements only), boundary conditions, and for compressible flow a free-stream definition.
2. In **Study Settings**, set **Solver** to **SU2** (or leave **Program Controlled**, which resolves to SU2 for fluid studies).
3. Solve. WELSIM generates the case into the study folder (`<project folder>\<study name>`), runs `SU2_CFD` there, and loads the results when it finishes. Every file is rewritten on each solve, so save hand-edited copies outside the folder before rerunning the case by hand.

| File | Written by | Role |
| --- | --- | --- |
| `su2_welsim.cfg` | WELSIM | the SU2 configuration: equations, physics, markers, numerics, convergence |
| `mesh_welsim.su2` | WELSIM | the mesh in native SU2 format, referenced from the configuration |
| `history.csv` / `history.curve` | SU2 | iteration history (residuals, coefficients) that WELSIM reads back |
| `flow.vtu`, `surface_flow.vtu` | SU2 | volume and surface flow fields that WELSIM reads back |
| `restart_flow.dat` | SU2 | restart data (kept in the study folder) |

## Preprocessing

**Mesh.** The model mesh is exported in native SU2 format as linear (first-order) elements; quadratic meshes are rejected for SU2 studies. Each model part and each boundary condition group becomes a named SU2 marker, and the configuration references those markers, so renaming an object before a rerun simply renames the marker.

**Fluid properties.** The fluid material and study controls map onto the configuration as follows:

| WELSIM setting | Written to SU2 as |
| --- | --- |
| Fluid model (ideal gas, van der Waals, Peng–Robinson, constant density, incompressible ideal gas, standard air) | `FLUID_MODEL` |
| Viscosity model — constant viscosity with the material's dynamic viscosity, or Sutherland | `VISCOSITY_MODEL`, `MU_CONSTANT` |
| Thermal conductivity model — constant conductivity, or constant Prandtl with the laminar and turbulent Prandtl numbers | `CONDUCTIVITY_MODEL`, `PRANDTL_LAM`, `PRANDTL_TURB` |
| Specific heat (with the energy equation and a constant-density / incompressible ideal-gas model) | `SPECIFIC_HEAT_CP` |
| Incompressible density and initial velocity | `INC_DENSITY_INIT`, `INC_VELOCITY_INIT` |
| Gravity body load | `BODY_FORCE`, `BODY_FORCE_VECTOR` |
| Free-stream definition — Mach number, angle of attack, sideslip, initialization option (temperature or density prescribed), free-stream pressure/temperature, Reynolds number | `MACH_NUMBER`, `AOA`, `SIDESLIP_ANGLE`, `INIT_OPTION`, `FREESTREAM_OPTION`, `FREESTREAM_PRESSURE`, `FREESTREAM_TEMPERATURE`, `REYNOLDS_NUMBER` |
| Moment origin and reference length | `REF_ORIGIN_MOMENT_X/Y/Z`, `REF_LENGTH` (reference area is computed automatically) |

**Boundary conditions.**

| WELSIM boundary condition | SU2 marker |
| --- | --- |
| Wall (slip or no-slip Euler/no-slip Navier–Stokes) | `MARKER_EULER` |
| Far Field | `MARKER_FAR` |
| Symmetry | `MARKER_SYM` |
| Periodic | `MARKER_PERIODIC` |
| Heat Flux (value written with the marker) | `MARKER_HEATFLUX` |
| Convection (film coefficient and ambient temperature written with the marker) | `MARKER_HEATFLUX` |
| Temperature | `MARKER_ISOTHERMAL` |
| Inlet (velocity or pressure type for incompressible flow) | `MARKER_INLET`, `INC_INLET_TYPE` |
| Supersonic inlet | `MARKER_SUPERSONIC_INLET` |
| Outlet (pressure or mass-flow type for incompressible flow) | `MARKER_OUTLET`, `INC_OUTLET_TYPE` |
| Supersonic outlet | `MARKER_SUPERSONIC_OUTLET` |

Wall markers are additionally registered as `MARKER_PLOTTING` and `MARKER_MONITORING`, so force and moment coefficients of the walls are recorded in the iteration history automatically.

## Solver controls

The rows below appear in **Study Settings** when the solver is SU2 (grouped under *CFD Controls*, *Convergence Parameters*, *Multi-Grid* and *Solver Controls*); all of them are written into the configuration file.

| Study Settings row | Options / effect |
| --- | --- |
| **Governing Equation** | Incompressible Euler, Incompressible Navier–Stokes, Incompressible RANS, Euler, Navier–Stokes, RANS — selects the SU2 flow solver. Validation: incompressible Navier–Stokes requires turbulence **None**; incompressible RANS requires a turbulence model |
| **Turbulence Model** | None, Spalart–Allmaras, Spalart–Allmaras Negative, Shear Stress Transport → `KIND_TURB_MODEL` |
| **Hybrid RANS/LES Type** | None, DES, and three delayed-DES variants (applies with Spalart–Allmaras) → `HYBRID_RANSLES` |
| **Objective Function** | Drag, Lift, Sideforce, Moment X/Y/Z, Efficiency, Equivalent Area, Nearfield Pressure, Force X/Y/Z, Thrust, Torque, Free Surface, Total/Max Heat Flux, inverse-design targets → `OBJECTIVE_FUNCTION` (used by SU2's adjoint/gradient runs; `of_grad.dat` names the gradient output) |
| **CFL Number**, **CFL Adaptive**, **Adaptive CFL Parameters** | `CFL_NUMBER`, `CFL_ADAPT`, `CFL_ADAPT_PARAM` |
| **RK Alpha Coefficients** | `RK_ALPHA_COEFF` |
| **Number of Iterations** | `ITER` (steady) or inner iterations per time step (transient) |
| **Energy Equation** (incompressible) | `INC_ENERGY_EQUATION` with `INC_TEMPERATURE_INIT` |
| **Density Model** (incompressible) | Constant, Boussinesq, Variable → `INC_DENSITY_MODEL` |
| **Fluid Model / Viscosity Model / Thermal Conductivity Model** | see the fluid-properties table above |
| **Convective Method** | Jameson–Schmidt–Turkel, Lax–Friedrich, Convective Upwind Split Pressure, Classic Roe, Advection Upstream Splitting (AUSM), Harten–Lax–van Leer–Contact (HLLC), Roe with Turkel preconditioning, Modified Steger–Warming, Flux Difference Splitting → `CONV_NUM_METHOD_FLOW` |
| **MUSCL Scheme** | second-order TVD reconstruction on/off → `MUSCL_FLOW` |
| **Slope Limiter**, **Limiter Coefficient** | None, Venkatakrishnan, Venkatakrishnan–Wang, Barth–Jespersen, van Albada Edge → `SLOPE_LIMITER_FLOW`, `VENKAT_LIMITER_COEFF` |
| **JST Sensor Coefficient** | second- and fourth-order dissipation coefficients → `JST_SENSOR_COEFF` |
| **Time Solver** | Euler Implicit, Runge–Kutta Explicit, Euler Explicit → `TIME_DISCRE_FLOW` and `TIME_DISCRE_TURB` |
| **Convergence Criteria** | Cauchy, Residual, RMS Pressure, RMS Density → `CONV_FIELD` |
| **Min Residual**, **Start Iteration**, **Cauchy Elements**, **Cauchy Epsilon** | `CONV_RESIDUAL_MINVAL`, `CONV_STARTITER`, `CONV_CAUCHY_ELEMS`, `CONV_CAUCHY_EPS` |
| **Multi-Grid Level / Cycle / Smoothing / Damping** | `MGLEVEL`, `MGCYCLE` (V, W, Full MG), `MG_PRE_SMOOTH`, `MG_POST_SMOOTH`, `MG_CORRECTION_SMOOTH`, `MG_DAMP_RESTRICTION`, `MG_DAMP_PROLONGATION` |
| **Preconditioner** and linear-solver rows | `LINEAR_SOLVER`, `LINEAR_SOLVER_PREC`, `LINEAR_SOLVER_ERROR`, `LINEAR_SOLVER_ITER` |

A transient study additionally writes `TIME_DOMAIN`, `TIME_STEP`, `TIME_ITER` and the dual-time stepping scheme from the study's time-stepping definition, together with the windowed Cauchy convergence controls.

## Postprocessing

When the run finishes, WELSIM reads two kinds of SU2 output back into the study:

- **Iteration history.** `history.csv` is parsed into the **Tabular Data** dock and the linked **Chart** view — residual and monitored-coefficient columns are plotted against iteration (or inner iteration for transient runs), exactly as for built-in solvers.
- **Flow field.** The ParaView VTK volume output (`flow.vtu`; `surface_flow.vtu` for walls) is imported under the result tree. Every field SU2 saved — velocity, pressure, density, Mach number, temperature, turbulence quantities — is available as a result row: **Evaluate** draws the contour and reports min/max, and transient runs keep one result set per written increment for animation.

## Units

Nothing in the *SU2* case declares a length factor: the mesh carries the model units and
the physical values are written as you entered them. Keep the two together. If you model
in millimetres, use values that suit millimetres, or model in metres and let the unit
system stay metre-based, which is what SU2's own examples assume.


## Limitations

- **Linear meshes only.** SU2 studies reject quadratic meshes; mesh the model with linear elements.
- **Turbulence coverage.** The study interface exposes the Spalart–Allmaras family and SST only (plus DES variants on Spalart–Allmaras).
- **Compressible runs need a free-stream definition;** incompressible Euler/Navier–Stokes studies must leave the turbulence model at None, and incompressible RANS requires one.
- **The configuration is fully generated.** There is no pass-through for arbitrary SU2 keywords in the study settings — for advanced options, export the case, copy `su2_welsim.cfg` elsewhere, and extend the copy by hand. The objective-function row targets adjoint/gradient runs; a normal WELSIM study runs the direct problem only.
- **The study folder is rewritten on every solve;** keep edited copies of exported files outside it.

---
<small>
WelSim is not directly affiliated with SU2. References to SU2 are solely for technical documentation purposes and software usage guidance.
</small>
