# CalculiX

*CalculiX* ([calculix.de](https://calculix.de)) is an open-source finite-element analysis solver in the Ansys input-deck tradition. It covers **structural** analyses (linear and nonlinear statics, frequency, transient dynamics, large deflection, contact), **heat transfer** (conduction, convection, radiation, transients), and **steady incompressible fluid flow**, with one combined solver (`ccx`) handling all of them through an Abaqus-style input deck.

WELSIM integrates CalculiX in two ways:

- **As a study solver.** Select **CalculiX** in the study settings and solve — WELSIM generates the deck, starts the solver, and imports the results back into the result tree, like any built-in study.
- **By script export.** **Tools → Export CalculiX script** writes `calculix_welsim.inp` (plus the mesh) into the study folder, ready to run by hand or on [WELSIM Cloud](https://cloud.welsim.com). Both paths use the same case writer, so the exported deck is exactly what a study run would generate.

For a survey of all open-source solvers supported by WELSIM, see [External solvers](external_solvers.md).

## Getting CalculiX

CalculiX is distributed under the GNU license and is therefore **not included in the WELSIM installer**. Download and install it from [calculix.de](https://calculix.de), then point WELSIM at it:

1. Open **Preferences** and select the **Third-party** page.
2. In the **CalculiX** row, browse to the CalculiX executable (or press the auto-search button to locate an installed copy).

Alternatively, **Tools → Install third-party software...** downloads and configures the supported external solvers, CalculiX among them, from within WELSIM.

WELSIM starts the solver as `<executable> -i <study folder>/calculix_welsim`; it does not pass a thread-count option, so for a parallel run select a multithreaded CalculiX build in the preferences.

## Starting a CalculiX run

1. Create a **Structural**, **Thermal**, or **Fluid** study and build the model — geometry, per-part materials, mesh, boundary conditions, contacts.
2. In **Study Settings**, set **Solver** to **CalculiX**.
3. Solve. WELSIM writes the deck into the study folder (`<project folder>\<study name>`) and runs the solver there; every file is rewritten on each solve, so save hand-edited copies outside the folder before rerunning the deck by hand.

| File | Written by | Role |
| --- | --- | --- |
| `calculix_welsim.inp` | WELSIM | the deck: material sections, steps, loads, contacts, output requests |
| `mesh_welsim.inp` | WELSIM | the WELSIM mesh in Abaqus input format, referenced from the deck with `*INCLUDE` |
| `calculix_welsim.frd` | CalculiX | the result file WELSIM reads back |
| `calculix_welsim.sta` | CalculiX | the job summary / convergence log |

No separate run script is written — the solver is launched directly by WELSIM. When the run finishes, results appear under the study's **Solution** node automatically.

## Preprocessing

**Mesh.** The model mesh is exported in Abaqus input format: one part per body, with element and node sets so that named selections and boundary condition objects drive the deck. Solid and shell meshes are both supported; shell sections take the **Thickness** property of the shell geometry (with the section reference side and integration-point options), and parts flagged as rigid are exported as rigid bodies.

**Materials.** The material properties below are written into the section definitions of the parts that use them:

| WELSIM material property | Written for |
| --- | --- |
| Density (and per-unit-area mass for shells) | all analyses |
| Elasticity — isotropic | structural |
| Plasticity — multilinear isotropic / kinematic hardening | structural |
| Hyperelasticity — NeoHookean, Mooney-Rivlin, Ogden (1–3), Polynomial (1–3), Yeoh (1–3), Arruda-Boyce | structural |
| Creep — Norton power law | structural |
| Constant viscous damping coefficient | structural |
| Thermal expansion — isotropic / orthotropic (also instantaneous variants) | structural |
| Thermal conductivity — isotropic / orthotropic | thermal |
| Specific heat, electrical conductivity | thermal / EM-coupled data |
| Relative permeability — isotropic / orthotropic | magnetic materials |
| Dynamic viscosity, specific gas constant | fluid |

The physics constants of the project (gravity, absolute zero, Stefan–Boltzmann constant, Newtonian constant of gravitation) are carried into the deck header, so unit systems match the project.

**Boundary conditions — structural.**

| WELSIM boundary condition | Written as |
| --- | --- |
| Fixed Support | fully restrained node set |
| Displacement | per-component prescribed values; time-varying values become amplitude curves |
| Nodal Force / Force | concentrated loads |
| Pressure | surface pressure with sign for direction |
| Gravity (body load) | gravitational acceleration on the target bodies |
| Rotational velocity / Rotational acceleration | centrifugal and angular-acceleration loads (transient steps) |
| Velocity / Acceleration | prescribed motion loads |
| Spring | spring stiffness with orientation |
| Initial Condition | initial velocity / acceleration on the target nodes |

**Boundary conditions — thermal.**

| WELSIM boundary condition | Written as |
| --- | --- |
| Temperature | prescribed temperature (amplitude-capable) |
| Heat Flux | surface heat flux (amplitude-capable) |
| Body Heat Flux | internal heat generation in the target bodies |
| Nodal Heat Flow | concentrated heat flow |
| Convection | film condition: film coefficient and ambient temperature |
| Radiation | radiation to ambient with emissivity |
| Initial Condition | initial temperature field |

**Boundary conditions — fluid.** Inflow/outflow velocity, pressure and mass-flow-rate conditions are written for the CFD step; see Limitations for the scope.

**Contacts.** Contact pairs between part surfaces are exported as:

| WELSIM contact | CalculiX behavior |
| --- | --- |
| Bonded | tied (merged) surfaces |
| Frictionless | contact with hard pressure-overclosure |
| Frictional | hard contact plus Coulomb friction with the defined coefficient |

**Load amplitudes.** Boundary conditions whose values are defined versus time are exported as computed amplitude curves and referenced from the load steps, so transient load histories carry over.

## Solver controls

The rows under **Study Settings** depend on the study type; all of them feed the deck:

| Study Settings row | Effect on the CalculiX deck |
| --- | --- |
| **Study Type** | selects the step type: static (linear or nonlinear), frequency, transient, steady fluid flow |
| **Step Option** | how the transient time span is divided (number of steps vs. end time/step size bookkeeping) |
| **Number of Steps**, **End Time**, **Current Step** | time period and incrementation of transient steps |
| **Auto Time Stepping**, **Substeps** | automatic increment control and initial increments per step |
| **Large Deflection** | switches the step to the large-displacement (nonlinear geometry) formulation |
| **Number of Modes** | eigenvalues requested in a frequency step |
| **Relative Tolerance**, **Absolute Tolerance**, **Maximum Iterations** | convergence targets and iteration limit of the nonlinear/linear solution |
| **Direct Method** | **Pardiso** can be selected to run the direct sparse solver |

## Postprocessing

After the run, WELSIM reads `calculix_welsim.frd` into the result tree, and the run log (the *Summary of Job Information* table CalculiX writes to `calculix_welsim.sta` — step, increment, attempts, iterations, total time) becomes the solution history in the **Tabular Data** dock and the linked **Chart** view. The quantities mapped from the result file are:

| Field | Displayed quantities |
| --- | --- |
| Structural | Displacement (magnitude and components), stress components with von Mises, total strain components, reaction forces, velocity, acceleration |
| Thermal | Temperature |

Multi-step and transient runs store one result set per saved increment; a result row evaluates any set by its set number and the animation control steps through the sets like for a built-in study.

## Units

*CalculiX* takes no fixed unit system either: it works with whatever set you keep
consistent. WELSIM writes the material and boundary values in the unit system selected
under *Preferences* -> *Units*, the same system the exported coordinates follow. A
millimetre model with millimetre-based material values is coherent; mixing the two is the
usual source of wrong answers.


## Limitations

- **The deck references the mesh by absolute path.** `calculix_welsim.inp` pulls in `mesh_welsim.inp` through an `*INCLUDE` card that stores the full path. Copying only the deck — or moving the study folder after generation — breaks the include; regenerate the deck from WELSIM after moving a project.
- **Fluid flow is steady and incompressible only.** The CFD step is always generated in steady-state mode; transient fluid analyses are not exported.
- **Structural fixed constraints are exported for translational degrees of freedom**; rotational fixity variants (e.g. for shell edges) are not yet written to the deck.
- **Boundary condition objects not listed in the tables above are not exported**; check the message window after generating a deck for skipped items.
- **Contact definitions cover bonded, frictionless and frictional pairs**; gap/clearance adjustments and advanced contact controls are not written.
- Like all file-connected solvers, the study folder is fully rewritten on every solve; keep copies of manually edited decks outside it.

---
<small>
WelSim is not directly affiliated with CalculiX. References to CalculiX are solely for technical documentation purposes and software usage guidance.
</small>
