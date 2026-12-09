# Thermal results

This page describes the result objects of the **Thermal** analysis family — every quantity inside each object and how each value is obtained. For general result features — the result controller, display options, export — see [Using results](overview.md).

## Analysis subtypes

The Thermal physics defines two analysis subtypes:

| Physics | Analysis subtypes |
| --- | --- |
| Thermal | **Steady-State**, **Transient** |

A thermal steady-state analysis is restricted to a single load step; if **Number of Steps** is larger than 1, WELSIM reports `Thermal steady-state analysis does not support multi-step analysis, please set Number of Steps to 1.`

By default a thermal study runs on **FrontISTR**. WELSIM also generates and reads thermal runs for **Elmer FEM** (see [Elmer FEM](../solvers/elmer.md)) and for **CalculiX** — each solver writes its own result files into the study's solver folder, and WELSIM's reader for that solver maps them onto the result objects below.

## Result objects

The thermal result group contains two objects:

* **Temperature** — created from the **Thermal** menu / toolbar (**Temperature Result**) or by right-clicking the Answer object and choosing **Insert Results ... → Temperature**.
* **Heat Flux** — the object and its command exist in the model, but in the current version no **Thermal** menu item, toolbar button, or **Insert Results ...** entry exposes it; see [Heat Flux](#heat-flux) for its status.

## Temperature

**Temperature** is a nodal scalar result in temperature units. Its **Type** dropdown holds this single entry, and its values are read from the solver output — never recomputed by WELSIM. As usual, **Result By** selects the displayed step by **Set Number** or **Time**, and evaluating the object fills the **Minimum Value** / **Maximum Value** properties of the current set.

| Quantity (Type) | Source | Steady-State | Transient |
| --- | --- | --- | --- |
| **Temperature** | **Read** from the solver result files listed below (stored internally as the `TEMP` channel). | ✔ | ✔ |

Exactly where the values are read from depends on the solver of the study:

| Solver | File WELSIM opens | How the mapping works |
| --- | --- | --- |
| **FrontISTR** (default) | `file_rst.0.<set>` — one AVS-format visual file per saved step in the solver folder; step times and per-step extremes also come from the solver log `0.log` | The AVS data type `TEMPERATURE` is renamed to the internal channel `TEMP`. The log probe lines ` Time  =`, ` Maximum Temperature :`, and ` Minimum Temperature :` supply the time axis and the per-set min/max. |
| **Elmer** | One ASCII result file that holds every saved step, opened in this order: `elmer_welsim.result`, then `elmer_welsim.rst`, then `case.result`, otherwise any `*.result` / `*.rst` / `*.ep` found in the solver folder (the `.ep` legacy export carries the same data). | The Elmer variable `Temperature` — the only variable the WELSIM-generated solver setup declares for the `HeatSolver` (`Heat Equation`) — is mapped to `TEMP`. ElmerSolver has no separate log file: the step timeline is parsed from the `Time:` lines inside the result file, and `SaveScalars` curves are collected from next to it. Elmer never writes the initial step, so WELSIM synthesizes **Set 0** at *t* = 0 with all-zero values. |
| **CalculiX** | `calculix_welsim.frd` (older jobs: `calculix_welsim.dat`) | WELSIM writes heat-transfer steps (`*Heat transfer`, with `Steady state` for steady analysis) that request nodal temperature output (`*NODE FILE` → `NT`). The reader maps the `NDTEMP` / `TEMP` / `NT` data sets in the `.frd` file to `TEMP`. |

## Temperature in Chart and Tabular Data

For both subtypes the **Tabular Data** and **Chart** windows show the minimum and maximum of the selected quantity for every saved set; for a transient analysis this is the temperature history curve over the saved steps.

* **FrontISTR**: the per-set min/max and times are the values reported in the solver log `0.log`. Because FrontISTR reports `Time = 0.0` for a steady solution, WELSIM substitutes the study's end times as the time axis for steady-state runs, and the first table row (the initial-condition set) is filled with the project's **Initial Temperature** value.
* **Elmer**: the time axis comes from the `Time:` lines of the result file; each step's min/max is recorded from the `Temperature` data as it is read. Set 0 (initial step) appears at *t* = 0 with zeroed values.

## Heat Flux

The **Heat Flux** result object defines four quantities — the Type dropdown lists them in this order, in heat-flux units:

| Quantity (Type) | Source | Steady-State | Transient |
| --- | --- | --- | --- |
| **Heat Flux X** | **Neither read nor recomputed today** (see below). | ✘ | ✘ |
| **Heat Flux Y** | — | ✘ | ✘ |
| **Heat Flux Z** | — | ✘ | ✘ |
| **Total Heat Flux** | — | ✘ | ✘ |

!!! warning "Current support status"
    In the current version **no thermal path delivers heat-flux values**, and the object is not exposed in the UI:

    * The result database looks for the internal channel names `HFLUX`, `HFLUY`, `HFLUZ`, and `HFLUT`, but no thermal reader creates them: the FrontISTR AVS name-renaming table maps only `TEMPERATURE`; the Elmer reader's name map has no heat-flux entry, and the Elmer thermal setup WELSIM generates saves only the `Temperature` variable; the CalculiX deck does request element heat flux (`*EL FILE` → `HFL`), but the `.frd` reader logs such unmapped data sets and skips them.
    * WELSIM does not recompute the heat flux from the temperature field (no Fourier `-k·grad(T)` derivation exists in the result pipeline).
    * No menu, toolbar, or **Insert Results ...** entry creates the object today.

If a Heat Flux result object is evaluated anyway, WELSIM reports, once per project and quantity:

`The <Quantity> data is not available. Please check that the solver (<solver>) generates this type of result: for the result object '<object>' the value '<value>' is not in the result files.`

!!! note "User-Defined Results"
    The temperature field is also reachable through the [User-Defined Result](overview.md#user-defined-results) expression `TEMP`.
