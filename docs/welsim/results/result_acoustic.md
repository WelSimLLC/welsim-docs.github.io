# Acoustic results

This page describes the result objects of the **Acoustic** analysis family. For general result features — the result controller, display options, export — see [Using results](overview.md).

!!! warning "Support status"
    Acoustic analysis is **scaffolded but not implemented end-to-end** in the current version:

    * The study **Physics** selector offers Structural, Thermal, Electromagnetics, and Fluids — **Acoustic is not selectable**.
    * Automatic solver selection has no branch for acoustics, and no integrated solver has an acoustic case-generation or result-read path.
    * The commands that create the acoustic boundary-condition objects and the acoustic pressure result object are registered as empty handlers.

    There is therefore no working workflow today that produces acoustic result data. This page documents what the acoustic result model contains so its scope is clear.

## Analysis subtype

The Acoustic physics defines exactly **one** analysis subtype:

| Physics | Analysis subtypes |
| --- | --- |
| Acoustic | **Transient** |

No frequency-domain, harmonic, or modal acoustic subtype exists.

## Result objects

One acoustic result object is defined — **Pressure** (the result **Type** dropdown holds this single entry; the result is a nodal scalar). There is no acoustic particle-velocity, acceleration-potential, sound-pressure-level, or acoustic-intensity result object.

The quantity is registered in WELSIM's result-type table under its own acoustic result group, alongside the structural, thermal, electromagnetic, and fluid groups.

## Quantity and provenance

| Quantity | Source | Availability |
| --- | --- | --- |
| **Pressure** (Trans acoustic) | **None wired.** The value is not read from any solver output file and is not recomputed by WELSIM from another field: the acoustic result group has no entry in any solver's result reader or in WELSIM's result-type-to-field mapping. | Defined in code; **no solver produces it in the current build** |

For comparison, every quantity on the other result pages resolves to a named solver output file or a stated recomputation formula — see [Structural results](result_structural.md), [Thermal results](result_thermal.md), [Electromagnetic results](result_electromagnetic.md), and [Fluid results](result_fluid.md).

## Relation to the solvers

The only integrated solver with an acoustic hook is **Elmer FEM**: its case writer maps the Acoustic physics to Elmer's `PoissonBEM` equation, but the Elmer simulation-mode and solver-variable mappings for acoustics are unimplemented, and Elmer's result reader has no acoustic-pressure field. See [Elmer FEM](../solvers/elmer.md). None of the other solvers WELSIM integrates (FrontISTR, CalculiX, Radioss, Palace, openEMS, SU2, OpenFOAM, and the rest) contains acoustic wiring.

## Modeling-side objects

For completeness: the interface defines acoustic **Pressure**, **Acceleration**, and **Radiation** boundary-condition objects (with **Impedance** and **Absorption** present only as code placeholders). As noted above, their object-creation commands do nothing in the current build, so acoustic loads cannot be applied either.

!!! note "User-Defined Results"
    No acoustic expression is listed among the supported [User-Defined Result](overview.md#user-defined-results) expressions.
