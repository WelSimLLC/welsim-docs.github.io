# LAMMPS

*LAMMPS* ([lammps.org](https://www.lammps.org)) — Large-scale Atomic/Molecular Massively Parallel Simulator, from Sandia National Laboratories — is the standard open-source engine for **molecular dynamics**: particle ensembles under interatomic potentials, granular media, and peridynamic discretizations.

WELSIM supports LAMMPS through a dedicated **Molecular Dynamics** project type: an MD workbench with its own objects (particle creation, potentials, ensembles, walls, initial conditions) that generates a complete LAMMPS input script, runs the solver, and reads the trajectory and thermodynamic history back. The same case writer also serves **Tools → Export LAMMPS script**, which writes `lammps_welsim.in` for running by hand or on [WELSIM Cloud](https://cloud.welsim.com).

For a survey of all open-source solvers supported by WELSIM, see [External solvers](external_solvers.md).

## Getting LAMMPS

Because of its GNU license, LAMMPS is **not included in the WELSIM installer**. Either:

- run **Tools → Install third-party software...**, which downloads and configures LAMMPS from within WELSIM, or
- install a build yourself from [lammps.org](https://www.lammps.org) (or its GitHub releases), then open **Preferences** → **Third-party** and set the **Lammps** row to your `lmp` executable (the auto-search button can locate an installed copy).

WELSIM starts the solver as `lmp -in lammps_welsim.in` with OpenMP threading (`-pk omp`), sized from the thread count on the **Solver** preferences page and exported through the environment, and captures the run in `log.lammps`.

## Starting an MD run

1. Create a new project of type **Molecular Dynamics**. The interface switches to the MD toolbox.
2. Set the project **Units** — LAMMPS unit systems are offered as LJ, Real, Metal, SI, CGS, Electron, Micro, Nano — together with the atom style used by the model.
3. Build the particle system:
   - add a **Discrete Particle** object per part: each fills a primitive region — box, cylinder or sphere — with lattice-packed particles (simple cubic, BCC, FCC, HCP, diamond, square, hexagonal or custom, at a scale you set) and carries one atom type with its mass;
   - use **Pour Particles** to introduce particles progressively during the run;
   - set the simulation box periodicity in the project system settings, direction by direction.
4. Add physics objects from the MD toolbar: **Neighbor Condition**, **Ensemble**, **Body Velocity**, **Body Acceleration**, **Initial Displacement**, **Wall** and **Force** boundary conditions.
5. In **Study Settings**, choose the pair style (interatomic potential), its parameters, the time step and the run length; LAMMPS is the default solver for MD studies.
6. Solve. WELSIM writes `lammps_welsim.in` into the study folder (`<project folder>\<study name>`), runs LAMMPS there, and imports the results when it finishes. Everything in the study folder is rewritten on each solve — keep hand-edited copies outside it.

The generated script follows the standard LAMMPS section order: the system block (units, atom style, box periodicity), neighbor settings, particle creation (`lattice` / `region` / `create_atoms` / `mass`), `pair_style` / `pair_coeff` and `timestep`, body fixes (ensembles, gravity, pouring, initial velocities), initial-displacement and boundary-condition commands, output requests, then `run`.

Each study run keeps three files in the study folder:

| File | Written by | Role |
| --- | --- | --- |
| `lammps_welsim.in` | WELSIM | the complete input script (also what **Tools → Export LAMMPS script** produces) |
| `log.lammps` | LAMMPS | screen/log output incl. the thermodynamic table WELSIM reads back |
| `welsim_dump.lmps` | LAMMPS | the per-step trajectory dump WELSIM reads back |

## Exporting a standalone script

**Tools → Export LAMMPS script** writes the same `lammps_welsim.in` into the study folder, for running by hand (`lmp -in lammps_welsim.in`), on a cluster, or on WELSIM Cloud. The script is self-contained — box, potentials, fixes, output, `run`. If you edit a copy and want WELSIM to still import its results, keep the generated output block intact: the thermo line (`thermo_style custom step temp pe ke etotal press vol`) feeds the history tables, and the `welsimDump` dump (atom id, type, position, velocity, plus any scalar computes) feeds the trajectory result.

## Preprocessing

**Simulation box and atoms.** The box is written from the model extents in the selected project units; particles are created by region (`create_atoms ... region`) per Discrete Particle object, with a single per-object mass. Particle positions from the meshing step define where the regions sit.

**Units.** Everything you enter — time step, temperatures, stiffnesses, gravity — is interpreted in the project's LAMMPS unit system, and the script header writes that system directly; keep the time step consistent with it (a LJ-system step is a fraction of the natural time unit, a Real-system step is in femtoseconds). The dump frames are read back in the same units, and WELSIM labels the imported quantities accordingly.

**Neighbor list.** The **Neighbor Condition** object (or the study settings) writes the neighbor style — Bin, Nsq, Multi, Multi/Old — and the neighbor skin distance; the communication mode (single or multiple) and its cutoff are study settings as well.

**Boundary conditions and body objects.**

| WELSIM MD object | Written to LAMMPS as |
| --- | --- |
| Wall boundary condition | a `fix wall` on the chosen wall potential, with normal/tangent stiffnesses, damping, friction and the defining planes |
| Force boundary condition (spherical indenter) | a `fix indent` with sphere radius, stiffness, center and depth |
| Body Velocity | `velocity create / set / scale / zero / ramp`, with the unit option |
| Body Acceleration (gravity) | a `fix gravity` with magnitude and direction |
| Ensemble | a thermostat/barostat fix for the chosen ensemble (NVE, NVT and the NPH/NPT families, including spherical and aspherical variants), with target temperature, damping and pressure control |
| Initial Displacement | a `displace_atoms` command — move, ramp, or random jitter of the created particles |

## Solver controls

The MD **Study Settings** collect everything the potential and the time integration need:

| Study Settings row | Effect |
| --- | --- |
| **Pair Style** | the `pair_style`/`pair_coeff` block. The list covers Lennard-Jones, Coulomb, Buckingham, Born–Mayer–Huggins, Gaussian, Embedded Atom Method (EAM), MEAM, N-body, hydrogen bonding, DPD, hydrodynamic lubrication, spring, granular, peridynamics, body, zero and hybrid |
| **Cut Off**, **Potential Depth**, **Zero-Crossing Distance** | LJ-style potential parameters |
| **Granular Type** and its constants (elastic constant, damping, yield criterion, tangential damping) | granular pair styles (generalized, Hertzian, Hooke, Hooke with history) |
| **Potential** (peridynamics) with spring constant, bulk/shear modulus, horizon, bond-breaking parameters, viscoelastic parameters, density and volume | peridynamic pair styles (Elastic-plastic solid, Linear peridynamic solid, Prototype microelastic brittle, Viscoelastic solid) and the matching per-atom computes |
| **Hybrid Type**, **Hybrid Sub Styles** | `pair_style hybrid/molecular/overlay/scaled`; sub-style arguments are written verbatim, and each sub-style still needs its own `pair_coeff` — put it in **Extra Commands** |
| **Neighbor Style**, **Neighbor Skin Distance** | the `neigh_modify` block |
| **Communication Mode**, **Communication Cut Off**, **Communicate Velocity** | communication style for ghost atoms |
| **Time Step** | `timestep`, in project units |
| **Defined By** (Substeps or Time), **Number of Substeps**, **End Time** | the length of the `run` command |
| **Extra Commands** | any LAMMPS commands, written verbatim just before `run` — the escape hatch for styles WELSIM does not model |

## Postprocessing

WELSIM reads two outputs back after the run:

- **Thermodynamic history.** The table LAMMPS writes to `log.lammps` (step, temperature, potential/kinetic/total energy, pressure, volume) becomes the solution history in the **Tabular Data** dock and the linked **Chart** view, with the columns recognized and mapped to physical quantities and units automatically.
- **Trajectory.** The per-step dump file `welsim_dump.lmps` (written at the output frequency, one frame per step: atom id, type, position and velocity — plus the damage or rotational-energy column for peridynamic and granular styles) is imported as the **Atom Vector** result. WELSIM rebuilds the particle cloud from the frame positions, carries the atom type as a colorable field, and exposes each dump column as a result; stepping the set number (or pressing play) animates the trajectory.

## Units

The MD data file keeps the model units: WELSIM records the metres-per-unit factor of the
model but does not rescale the coordinates with it, and the potential parameters and study
settings are written as entered. A millimetre model therefore runs in millimetre-based
units; keep the settings consistent with that.


## Limitations

- **Not installer-included.** A LAMMPS executable must be downloaded or installed through the third-party installer before an MD study can run.
- **Pair-style coverage varies.** The long list in the settings mirrors LAMMPS itself; for a few entries the WELSIM writer only emits a `# not supported yet` placeholder instead of a working `pair_style`. Check the console message after generating the script, or move the command into **Extra Commands**. The same applies to some velocity styles.
- **Extra Commands are passed verbatim** — invalid LAMMPS syntax fails the run, not the export.
- **ASCII paths only.** Project folders with non-ASCII characters make script generation fail.
- Like all file-connected solvers, the study folder is fully rewritten on every solve; keep copies of manually edited scripts outside it.

---
<small>
WelSim is not directly affiliated with LAMMPS. References to LAMMPS are solely for technical documentation purposes and software usage guidance.
</small>
