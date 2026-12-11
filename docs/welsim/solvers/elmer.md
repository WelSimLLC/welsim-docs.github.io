# Elmer FEM

*Elmer FEM* ([elmerfem.org](https://elmerfem.org)) is a general-purpose multiphysics finite-element solver. Its equation set spans heat transfer, structural mechanics, electrostatics and currents, magnetostatics and magneto-dynamics, and incompressible flow, and several equations can be coupled in a single solution.

WELSIM integrates Elmer in two ways:

- **As a study solver.** Select **Elmer FEM** in the study settings and solve — WELSIM writes the case, starts `ElmerSolver`, and imports the results back into the result tree, like any built-in study.
- **By script export.** **Tools → Export Elmer script** writes `elmer_welsim.sif` plus the Elmer mesh into the study folder, ready to run by hand or on [WELSIM Cloud](https://cloud.welsim.com). Both paths use the same case writer, so the exported case is exactly what a study run would generate.

For a survey of all open-source solvers supported by WELSIM, see [External solvers](external_solvers.md).

## Getting Elmer

Elmer is distributed under the GNU license and is therefore **not included in the WELSIM installer**. Download and install it from [elmerfem.org](https://elmerfem.org), then point WELSIM at it:

1. Open **Preferences** and select the **Third-party** page.
2. In the **Elmer** row, browse to the Elmer **installation folder** (or press the auto-search button to locate an installed copy).

WELSIM sets up the runtime environment for the run — `ELMER_HOME`, `ELMER_LIB` and the search `PATH` — automatically from that folder, so no extra environment configuration is needed.

## Starting an Elmer run

1. Create a study with a physics type Elmer covers — heat transfer, structure, electric/magnetic fields, or fluid flow — and build the model: geometry, per-part materials, mesh, boundary conditions.
2. In **Study Settings**, set **Solver** to **Elmer FEM** and choose the equation in the **Elmer Equation** row.
3. Solve. WELSIM writes the case into the study folder (`<project folder>\<study name>`), starts `ElmerSolver` with it, and launches the run so that every solver output lands inside that folder.

| File | Written by | Role |
| --- | --- | --- |
| `elmer_welsim.sif` | WELSIM | the case: equation selection, materials, boundary conditions, solver settings |
| Elmer mesh (next to the sif) | WELSIM | the model mesh in Elmer's native format, referenced by the case |
| `elmer_welsim.result` / `elmer_welsim.rst` | Elmer | ASCII result file with all saved sets — WELSIM reads this back |
| `elmer_welsim_t0001.vtu`, … | Elmer | one VTK file per saved set for ParaView and other viewers |
| `scalars.dat` (+ `scalars.dat.names`) | Elmer | saved-scalar curves when the study uses the **Save Scalars** equation |

No separate run script is written — the solver is launched directly by WELSIM, as a single `ElmerSolver` process (WELSIM does not manage MPI ranks or thread counts). The run shows a progress dialog with live console output; if the solver fails, the tail of the solver output is reported in the message window. Every file is rewritten on each solve, so save hand-edited copies outside the folder before rerunning the case by hand.

## Preprocessing

**Mesh.** The model mesh is exported in Elmer's native format next to the sif, with bodies becoming Elmer bodies and boundary condition objects becoming named boundaries, so named selections drive the case definition. The coordinate-system declaration follows the project dimension: Cartesian 1D, 2D, or 3D.

**Equations.** The **Elmer Equation** row offers the full equation list; additional equations can be added to the same study with the **Additional Solver** object, which offers the same list (the study then shows all active equations):

| Field | Equations |
| --- | --- |
| Heat transfer | Heat Equation, Poisson BEM |
| Structure | Stress Analysis |
| Electric | Static Electrical Solver, Static Current Solver, Coil Solver |
| Magneto-dynamics | MagnetoDynamics (subtypes: Whitney AV Solver, Whitney AV Harmonic Solver, MagnetoDynamics Calculated Fields), Vector Helmholtz, Fourier Loss, Circuits And Dynamics |
| Flow helpers | Stream Solver, Fluidic Force, Free Surface Reduced |
| Data equations | Save Scalars, Save Line, Mesh Update |

For fluid studies the **Governing Equation** row selects the flow model the deck solves.

The study type maps directly to Elmer's simulation mode: steady studies solve the stationary problem, transient studies add the timestep definitions and save one result set per saved increment.

**Materials.** The following WELSIM material properties are written into the Elmer case: Density, Mass, Constant Damping Coefficient, Isotropic Thermal Expansion (also the instantaneous variant), Local Coordinates, Isotropic Elasticity, Dynamic Viscosity, Enthalpy, Isotropic Thermal Conductivity, Specific Heat, Isotropic Electrical Conductivity, Isotropic Relative Permittivity, and Relative Permeability. Relative permeability can be isotropic or orthotropic — the latter is written as the three diagonal components. Project physics constants (including the gravity vector) are carried into the case header.

**Boundary conditions.** Each boundary condition object becomes a boundary condition in the case:

| WELSIM boundary condition | Analyses | Parameters carried over |
| --- | --- | --- |
| Fixed Support | structure | fully restrained boundary |
| Displacement | structure | per-component prescribed values |
| Temperature | heat transfer | prescribed temperature |
| Heat Flux | heat transfer | surface heat flux |
| Voltage, EM Ground | electric / magneto-dynamics | terminal voltage; zero-potential boundary |
| Magnetic Potential | magneto-dynamics | prescribed magnetic vector potential |
| Wall, Inlet, Velocity | flow | no-slip wall; inflow velocity |

**Body loads.** Body heat flux is exported as a heat source, rotational velocity as an angular velocity body load, and Body Force, Magnetization and Current Density are exported as Elmer body forces on the target bodies (magnetization and current density as the vector components for the magneto-dynamics equations).

**Initial conditions.** Initial Condition objects carry over for transient studies: initial temperature, pressure, velocity and displacement on the target bodies, plus the turbulence initializations (kinetic energy and its dissipation) for flow studies.

**Magneto-dynamics specifics.** For the magneto-dynamics equations the model is built in terms of the magnetic vector potential **AV**: the boundary conditions above (*EM Ground*, *Voltage*, *Magnetic Potential*) apply to the vector-potential components, the body loads above feed the field source terms, and the solver subtypes make the equations use Elmer's Whitney edge elements.

## Solver controls

The rows under **Study Settings** depend on the analysis; the visible ones are written into the case:

| Study Settings row | Effect on the Elmer case |
| --- | --- |
| **Elmer Equation** | the governing equation solved by the study |
| **Magneto Solver** | magneto-dynamics subtype (Whitney AV, harmonic, calculated fields); shown for the magneto-dynamics equations |
| **Governing Equation** | flow model for fluid studies |
| **Number of Steps**, **End Time**, **Current Step** | time span and incrementation of transient studies (written as Elmer timestep cards) |
| **Auto Time Stepping**, **Substeps** | increment control within each step |
| results-per-step control | how many sets Elmer saves per step |
| **Solver Type**, **Direct Method**, **Iterative Method**, **Preconditioner** | linear-system solution strategy |
| **Relative Tolerance**, **Absolute Tolerance**, **Maximum Iterations** | linear-solver convergence targets and iteration limit |

## Postprocessing

Elmer produces all the result variables its solver supports — the deck requests stress/strain recovery for structural runs, electric field/flux/energy for electrostatics, magnetic flux and Joule heating for magnetostatics — and writes them into the ASCII result file and the VTU files. WELSIM reads the result file back into the result tree; add a result row under the **Solution** node and evaluate it to contour the field and report min/max values:

| Field | Displayed quantities |
| --- | --- |
| Heat transfer | Temperature |
| Structure | Displacement; von Mises stress (components selectable); strain (equivalent and components); elastic strain energy. Principal stresses, Tresca stress and — in transient studies — velocity are stored with the results and appear in the VTU files |
| Electric | Voltage (potential), electric field with magnitude, electric flux density, electric energy density, electric force density |
| Magneto-dynamics | Magnetic vector potential, magnetic flux density, magnetic field strength (with magnitudes); Joule heating appears in the VTU files |
| Flow | Velocity, Pressure |

Transient and multi-step studies store one result set per saved step; set 0 (the initial state, for which Elmer writes no file) is shown as an all-zero state so animations start from the undeformed model. Selecting the solution node shows the solution history — saved time plus min/max of each evaluated quantity — in the **Tabular Data** dock and the linked **Chart** view. When the study contains a **Save Scalars** equation, every column of `scalars.dat` (named by the sidecar file — e.g. a coil current or potential difference) becomes an extra table column and chart curve.

The solver log is parsed alongside the result file, so the run history is reconstructed even for runs whose fields you mainly inspect in the VTU files. A run started outside WELSIM can also be read back: refresh the study after the external run finishes, and WELSIM picks up the result file from the study folder as long as the case's output settings were kept.

## Units

*Elmer FEM* asks for no fixed unit system: it works with any set you keep consistent.
WELSIM writes the material and boundary values in the unit system you selected under
*Preferences* -> *Units*, which is the same system the coordinates use, so a millimetre
model gets millimetre-based values. Nothing is rescaled behind your back, and nothing has
to be: keep one consistent set (length, mass, time, charge) and the run is coherent.


## Limitations

- **Structural loads are applied through imposed displacements.** The fixed-support and displacement boundaries are exported, but pressure and force boundary conditions are currently not written to the Elmer case; prescribe the resulting motion on a loaded face instead.
- **Unsupported boundary condition objects are skipped** during case generation with a warning in the message window — check the messages after the first solve of a new model.
- **Initial acceleration is not exported** to Elmer; the initial-condition objects covered above are the supported set.
- **Single-process execution.** WELSIM launches one `ElmerSolver` process and does not distribute the run over MPI ranks.
- **Cartesian coordinate systems only.** The generated case declares the Cartesian system matching the project dimension (1D, 2D, or 3D); Elmer's polar, cylindrical and axisymmetric variants are not selected from WELSIM.
- **Keep the ASCII result output.** WELSIM's reader consumes the ASCII result file the case requests; changing the result-output settings in a hand-edited case prevents WELSIM from reading the results back.
- Like all file-connected solvers, the study folder is fully rewritten on every solve; keep copies of manually edited case files outside it.

---
<small>
WelSim is not directly affiliated with Elmer FEM. References to Elmer FEM are solely for technical documentation purposes and software usage guidance.
</small>
