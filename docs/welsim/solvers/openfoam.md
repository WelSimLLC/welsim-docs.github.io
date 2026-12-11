# OpenFOAM

*OpenFOAM* ([openfoam.org](https://openfoam.org)) is the open-source CFD toolbox — a solver framework built around case directories of plain-text dictionaries: a computational mesh, initial and boundary fields, physical properties and numerics, run with commands such as `simpleFoam` and `pisoFoam`.

WELSIM supports OpenFOAM **by case export**: **Tools → Export OpenFOAM script** writes a complete, native OpenFOAM case into the study folder, generated from your WELSIM geometry, mesh, fluid material and boundary conditions. WELSIM does not start OpenFOAM and does not read its results — the export is a hand-off to your own OpenFOAM installation (OpenFOAM ships nothing with the WELSIM installer).

For a survey of all open-source solvers supported by WELSIM, see [External solvers](external_solvers.md).

## Getting OpenFOAM

Download and install OpenFOAM from [openfoam.org](https://openfoam.org) (Linux native, or Windows via WSL). Nothing needs to be registered in WELSIM — WELSIM only writes files; OpenFOAM is launched by you, wherever it is installed.

## Exporting the case

With a fluid study prepared — geometry, mesh, fluid material, boundary condition groups, time-stepping for transient runs — choose **Tools → Export OpenFOAM script**. A native case directory `welsim_openfoam_case` is created in the study folder (`<project folder>\<study name>`) and rewritten in full on every export.

```
welsim_openfoam_case/
├── 0/
│   ├── U                  # velocity field: initial + boundary conditions
│   └── p                  # pressure field: initial + boundary conditions
├── constant/
│   ├── polyMesh/          # the generated mesh, fully assembled
│   │   ├── points, cells, faces, owner, neighbour
│   │   └── boundary       # one patch per model part and BC group
│   ├── transportProperties    # Newtonian viscosity/density from the material
│   └── turbulenceProperties   # laminar (see Limitations)
└── system/
    ├── controlDict        # solver, run length, write control
    ├── fvSchemes          # discretization schemes
    ├── fvSolution         # linear-solver settings
    └── decomposeParDict   # domain decomposition for parallel runs
```

Because the mesh is exported **already assembled** under `constant/polyMesh`, the geometry comes across directly and the case is ready to solve, with all length units converted to **meters**. The exported patches are one per model part plus one per boundary-condition group, named with an `ID_` prefix followed by the object number so each patch can be traced back to its WELSIM object; internal patches with no external faces are dropped.

## Preprocessing

The export maps the fluid model onto OpenFOAM's dictionaries:

| WELSIM model item | OpenFOAM result |
| --- | --- |
| Model mesh | complete `constant/polyMesh` (points, cells, faces, owner/neighbour, boundary), in meters |
| Model parts and boundary groups | one named patch each (default patch type: wall) |
| Inlet boundary group | patch re-typed as a plain patch with a fixed-value velocity profile in `0/U` |
| Outlet boundary group | plain patch with fixed-value pressure in `0/p` and zero-gradient velocity |
| Fluid material | single incompressible Newtonian fluid in `constant/transportProperties` (kinematic viscosity from the material's viscosity and density) |
| Study time stepping | `startTime`, `endTime`, `deltaT`, `writeControl` and `writeInterval` in `controlDict` (for the steady solver, the end-time row is consumed as the iteration count) |
| Study type | `application simpleFoam` for steady studies, `application pisoFoam` for transient studies |

## Running the exported case

Copy `welsim_openfoam_case` to wherever OpenFOAM is installed, then in a terminal with the OpenFOAM environment loaded:

```bash
cd welsim_openfoam_case
simpleFoam        # or pisoFoam, whatever controlDict selects
```

For a parallel run, the decomposition dictionary ships with the case:

```bash
decomposePar
mpirun -np 8 simpleFoam -parallel
```

Visualize with `paraFoam` or open the case in ParaView as usual. Typical follow-up edits before solving — changing schemes in `fvSchemes`, adding turbulence model fields, refining numerics in `fvSolution` — are ordinary OpenFOAM case work on your copy of the case.

## Postprocessing

There is **none in WELSIM**: no run integration, and no reader for OpenFOAM result fields. All post-processing happens in OpenFOAM/ParaView tooling against your copy of the case directory.

## Units

The exported *OpenFOAM* case carries the model units, and no length factor is declared:
the physical values are written as entered. Keep coordinates and values in one consistent
set -- a millimetre model needs millimetre-based values.


## Limitations

- **One-way export.** Files are rewritten on every export — always copy the case before editing, or your changes are lost at the next export.
- **Laminar template.** `constant/turbulenceProperties` is written as laminar; RANS/LES runs need you to switch the model and add the turbulence fields (`k`, `epsilon`/`omega`, `nut`) in your copy.
- **Incompressible single fluid.** Only the Newtonian incompressible solver family is targeted (simpleFoam/pisoFoam templates); compressible, multiphase or conjugate-heat setups must be rebuilt by hand.
- **Boundary coverage is partial.** Inlet and outlet groups receive velocity/pressure conditions; every other patch (including other named WELSIM boundary conditions) exports as a wall — convert types and set the conditions in the copied case as needed.
- **ASCII paths only** — non-ASCII characters in the project path abort the export.

---
<small>
WelSim is not directly affiliated with OpenFOAM. References to OpenFOAM are solely for technical documentation purposes and software usage guidance.
</small>
