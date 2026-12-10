# mufem

*mufem* ([raiden-numerics.github.io/mufem-doc](https://raiden-numerics.github.io/mufem-doc))
is a Python-first finite-element solver from Raiden Numerics, built on the
[MFEM](https://mfem.org) library, so a *mufem* study is a Python program that builds a
model, runs it and writes files. WELSIM writes that program for you, runs it, and reads
back what it needs. WELSIM does not link *mufem* and does not ship it: you install
*mufem* yourself and point WELSIM at the Python interpreter that has it.

This page describes how the integration works, what is supported today, and what is not
finished yet. It was written against *mufem* 0.8.63 and WELSIM 34; *mufem*'s own
documentation marks the Windows build as Alpha, so treat a first run as a test.

For where *mufem* sits among the other solvers, see
[External solvers](external_solvers.md); for what the installer carries and what you
install yourself, see [Solvers](../install/solvers.md).

## Getting mufem

1. Install *mufem* in a Python you own (64-bit Python 3.12 or 3.13):

   ```
   py -3.13 -m pip install mufem
   ```

   A virtual environment is the tidiest way. Nothing is installed for WELSIM.
2. Open *Preferences* → *Solvers* and put the Python program of that environment in the
   **mufem (python with mufem)** row (on Windows `…\Scripts\python.exe`, on other systems
   `…/bin/python`). **Auto search** looks for candidate interpreters and keeps only one
   where `import mufem` really works, so an empty field after a search means no working
   install was found.

## Starting a mufem run

Select *mufem* in **Study Settings** and pick the physics like any other study. When the
study is solved, WELSIM writes the case, starts the interpreter, and reports the run in
the console.

No path to a *mufem* executable is needed: the interpreter is the program, and the case
file tells it what to solve.

## What WELSIM writes for a study

A study folder gets three files, and each can be regenerated on its own:

| File | Written by | What it holds |
| --- | --- | --- |
| `mufem_welsim.py` | the CAE model | the control script: model, materials, conditions, reports |
| `mufem_materials.py` | the Material module | plain material values, one entry per body |
| `gmsh_welsim.msh` | the mesh exporter | the mesh, referenced by name only |

The mesh is a separate file and the control script only names it, so the geometry and the
model description are not mixed together. You can open `mufem_welsim.py` in an editor,
change a report or a condition, and run it by hand — WELSIM does not have to be the one
that starts it.

The material file carries numbers in SI units (relative permittivity, relative
permeability, conductivity, and a magnetic B–H curve when the material has one). The
control script turns those values into *mufem* material objects, because which object is
right depends on the physics chosen, while the material data does not. That split means
the Material module can produce and be checked without any solver being run. WELSIM reads
the values back through the units you set in the unit system, the same as for other
solvers. If a material is anisotropic, the script prints a warning and uses one direction,
because the simple *mufem* material methods take a single value.

## Analysis types

| WELSIM physics | mufem model | Notes |
| --- | --- | --- |
| Electro-static | Electrostatics | potential and charge conditions |
| Magneto-static, Eddy current | Time-domain magnetic | conductivity, B–H curve, remanence |

For a time-dependent run, the *End time* and *Number of steps* fields of the study
settings drive the *mufem* time runner.

## Results

A solved *mufem* study is marked solved, and the numbers *mufem* reported are read back:
volume integrals (electric energy, ohmic heating) and a straight line probe across the
model are written next to the case and shown in the console. The field output
(`mufem_field/`, VTU files per body) is written by the case and can be opened in a VTK
viewer such as ParaView.

As a check of the whole path, the capacitor case in the WELSIM test set
(`WelSimTestScripts/34_Mufem/34001_mufem_electrostatic_capacitor.py`) solves a
20 mm × 20 mm × 1 mm block at 1 V between two electrode faces. The test reads the
electrode gap and area back out of the exported mesh, works out the parallel-plate
capacitance, energy and field from them, and compares: reported energy 9.20836e-15 J
against 9.20836e-15 J analytic, and a probe field of 50.000 V/m against 50 V/m
(1 V over a 20 mm gap). Those numbers were measured on *mufem* 0.8.63.

## Limitations

The integration is deliberately reported rather than hidden. Three things are open:

- **Field results are not imported into the WELSIM result tree yet.** Only the reported
  numbers come back. The VTU field files are still on disk and use *mufem*'s own array
  names, so a *mufem* reader is needed for contour plots inside WELSIM.
- **Not every electromagnetic condition has a *mufem* equivalent wired up.** Coils and
  circuit coupling, ports, lamination, surface impedance and perfect conductor boundaries
  are not mapped yet. A condition that has no mapping is skipped and says so in the
  console; it is never dropped silently.
- **Anisotropic materials use one direction** until the *mufem* anisotropic methods are
  connected, and the warning says so.

## Units

*mufem* has no unit system of its own and no normalisation: the numbers in the case are
read as metres, volts, seconds, siemens per metre, and its material methods take relative
permittivity and permeability because the vacuum values are built in. That is why WELSIM
writes the case in SI. Note that WELSIM's model coordinates follow the unit system you
pick, so a model built in millimetres has millimetre coordinates: WELSIM scales the mesh
copy and the model box for *mufem* up to metres before the run and says so in the console.
You do not have to model in metres for an *mufem* study: a model typed 20 x 20 x 1 mm under
a millimetre unit system produced a model box of 0.02 x 0.02 x 0.001 metres in the case, and
the run's energy 9.20836e-15 J against the metre-based 9.20836e-15 J.

## Mesh notes

WELSIM exports the mesh as Abaqus/Gmsh MSH 2.2 and rewrites it into the strict form
MFEM's reader expects: quoted physical-group names, one element section, and matching item
counts. This happens only to the copy used by *mufem*, so other solvers see the normal
export. If you supply your own `.msh`, keep it in that strict form — otherwise *mufem*
stops with a message about physical names or about attributes with no material.

## Licence

*mufem* is not distributed with WELSIM. WELSIM only starts the user's own installation and
reads the output files *mufem* documents. Please read *mufem*'s own licence and terms
before use.

---
<small>
WelSim is not directly affiliated with mufem. References to mufem are solely for technical
documentation purposes and software usage guidance.
</small>
