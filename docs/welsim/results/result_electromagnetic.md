# Electromagnetic results

This page documents the result objects of the **Electromagnetics** analysis family: every object, every quantity inside it, and **where each value comes from** — which solver output file WELSIM reads it from, or which step WELSIM performs to recompute it. For general result features (result controller, display, export) see [Using results](overview.md).

## Analysis subtypes

| Physics | Analysis subtypes | Solver |
| --- | --- | --- |
| Electromagnetics | **ElectroStatic**, **MagnetoStatic**, **Eigenmode**, **Driven** | [Palace](../solvers/palace.md) |
| Electromagnetics | **Transient Full-Wave** | [openEMS](../solvers/openems.md) |

## Solvers and the result files WELSIM imports

### Palace — ElectroStatic, MagnetoStatic, Eigenmode, Driven

Palace writes two kinds of results into the study's solver output folder, and WELSIM reads both after the solve.

* **Field output — a ParaView collection, one file per analysis type:**
  `electrostatic.pvd`, `magnetostatic.pvd`, `eigenmode.pvd`, or `driven.pvd` in the solution directory. Each `.pvd` references the VTU files holding the meshed field data; every saved step (parameter sweep value, mode, or frequency sample) is one result set. The field arrays carry WELSIM's internal electromagnetic channel names (`EM_V`, `EM_E`, `EM_D`, `EM_B`, `EM_A`, `EM_U_e`, `EM_U_m`, `EM_S_*`, plus `EM_E_imag`/`EM_B_imag` for the imaginary phasor part), and complex frequency-domain output arrives as a real collection plus imaginary-part arrays.
* **Answer/curve output — CSV files** (`domain-E.csv`, `terminal-*.csv`, `eig.csv`, `port-*.csv`, `mode-*.csv`, `surface-*.csv`, `probe-*.csv`, `farfield-rE.csv`, listed per analysis in the table below). WELSIM looks for each file in the solution directory, then one level of subdirectories (e.g. `postpro/driven/`). The curves are imported into the **Solution** object's Chart/Tabular Data window exactly like a solver log, and the column headers are converted to display names with units (quantities recognized from the header suffixes `dB`, `GHz`, `ns`, `V`/`mV`, `A`/`mA`, `J`, `W`, `F`, `H`, `deg`).
* **`palace.json`** — run metadata: total solve time, number of degrees of freedom, and number of mesh elements are stored as solution information.
* **`error-indicators.csv`** — columns `Norm`, `Minimum`, `Maximum`, `Mean` are stored as the solution's error indicators.

### openEMS — Transient Full-Wave

openEMS writes text signal files and HDF5 field dumps into the case directory; WELSIM imports both.

* **Signal files** — openEMS writes **one text file per probe/integral**, and the file name is exactly the probe property name (no extension). Lines are tab-separated; `#`-style comment lines (starting with `%`) carry the column header (`% t/s  <Integral>...` for time-domain files, `% f/Hz` plus a real/imag marker for the frequency-domain companion file `<name>_FD`). The integral curves WELSIM recognizes include `voltage`, `current`, `mode_purity`, and field-probe columns such as `Ex/(V/m)`, `Ey/(V/m)`, `Ez/(V/m)`, `Hz/(A/m)`. openEMS's own log/statistics files (`openEMS_log.txt`, `openEMS_stats.txt`, `openEMS_run_stats.txt`) are skipped. Imported signals become curves in the **Solution** object's Chart/Tabular Data window versus **time** (or frequency for the `_FD` companion files).
* **Field dumps — `<boxName>.h5`, one file per dump box.** The file records the dump type (`E`, `H`, `J`, `rotH`, `D`, `B`, and the SAR variants), the mesh (Cartesian, cylindrical, or spherical, already scaled to metres), and one dataset per saved sample; time-domain samples carry a per-dataset `time` attribute and are read in time order. WELSIM imports the **real part** as nodal solution sets on its internal channels: `EM_E_*` for E, `EM_H_*` for H, `EM_J_*` for J/rotH, `EM_D_*` for D, `EM_B_*` for B, and scalar `SAR_local`/`SAR_1g`/`SAR_10g` arrays. Imaginary-part channels stay empty because only the real part is imported. The dump boxes WELSIM's openEMS deck requests use node-interpolated sampling (DumpMode 1), so samples map directly onto result nodes. E and H are sampled at openEMS's leapfrog time offsets (H at half steps between E samples); WELSIM keeps each sample's own time, so E and H result sets can sit at slightly different times.
* Each dump box additionally contributes per-step **Minimum/Maximum** values and a summary peak curve (`E-Field max`, `H-Field max`, …) to the Chart/Tabular Data tables.

### How a quantity gets its values

There are two ways a quantity gets its values, and each table below names which one applies:

* **Read** — the channel exists in the solver output file and is imported directly.
* **Recomputed by WELSIM** — the solver file has no such channel on its own; WELSIM computes the value while loading or displaying the data.

The recomputations WELSIM performs on electromagnetic data:

| Recomputed quantity | Basis |
| --- | --- |
| `X` / `Y` / `Z` components of any vector field | The 3-component array in the field file is split into one scalar channel per component at read time |
| `Total` magnitude of any vector field | `sqrt(x² + y² + z²)` over those components, computed at read time |
| `Vector` display | The stored `X`/`Y`/`Z` channels drawn as arrows |
| Per-step `Minimum`/`Maximum` and the `"<field> max"` summary curves | Computed by WELSIM from the imported samples |

!!! note "When a quantity has no source"
    If neither a solver channel nor a derivation exists for the selected quantity, WELSIM reports in the console that the quantity was not computed instead of plotting a contour.

## Voltage

Potential of conductors and domain, from the electrostatic solve.

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Voltage** | **Read.** `EM_V` channel in Palace's `electrostatic.pvd` field collection. | ElectroStatic only |

## Electric Field

Electric field intensity **E** (V/m).

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Electric Field X / Y / Z** | **Read** from the field collection's `EM_E` array; individual components are split out by WELSIM at read time when the solver writes one 3-component array. ElectroStatic/MagnetoStatic/Eigenmode/Driven: Palace `<analysis>.pvd`. Transient Full-Wave: openEMS E dump (`EM_E_x/y/z`). | All five |
| **Total Electric Field** | Same source; `sqrt(x² + y² + z²)` computed by WELSIM when the file has no total channel. | All five |
| **Vector Electric Field** | Same three components displayed as vectors. | All five |
| **Imaginary toggle** | Switches the object to the phasor imaginary part (`EM_E_imag_*` channels). Frequency-domain Palace runs export it; openEMS imports the real part only, so the toggle stays empty for Transient Full-Wave. | Eigenmode, Driven |

## Electric Flux Density

Electric displacement / flux density **D** (C/m²).

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Electric Displacement X / Y / Z / Total / Vector** | **Read.** `EM_D` channel in Palace's `electrostatic.pvd`; components/total derived at read time as above. | ElectroStatic only |

## Charge Density

Free/space charge density from the electrostatic solve.

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Charge Density** | **Not available with the current solvers.** The result object exists, but neither the Palace nor the openEMS import pipeline maps a charge-density channel, so no data source is connected. | ElectroStatic (object gated) |

## Energy Density

Field energy density (J/m³). The **Electromagnetic Energy Density** object offers both fields in one dropdown; the separate **Electric Field Energy** and **Magnetic Field Energy** objects resolve to the same channels.

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Electric Field** (electric field energy) | **Read.** `EM_U_e` channel in the Palace field collection. Not written by the openEMS deck, so it is absent in Transient Full-Wave runs. | ElectroStatic, Eigenmode, Driven (rejected in MagnetoStatic) |
| **Magnetic Field** (magnetic field energy) | **Read.** `EM_U_m` channel in the Palace field collection. Absent in Transient Full-Wave (no dump). | MagnetoStatic, Eigenmode, Driven (Palace analyses) |

## Magnetic Flux Density

Magnetic flux density **B** (T).

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Magnetic Flux Density X / Y / Z / Total / Vector** | **Read.** `EM_B` channel in the Palace field collection (`magnetostatic.pvd` for MagnetoStatic; frequency-domain collections when they include `EM_B`). Components/total derived at read time. openEMS does not write B dumps in WELSIM's standard deck. | MagnetoStatic, Eigenmode, Driven (data-dependent); object insertable for any EM analysis |
| **Imaginary toggle** | Phasor imaginary part (`EM_B_imag_*` channels), frequency-domain Palace runs only. | Eigenmode, Driven |

## Magnetic Potential

Magnetic vector potential **A** (Wb/m).

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Magnetic Potential X / Y / Z / Total / Vector** | **Read.** `EM_A` channel in Palace's `magnetostatic.pvd`; components/total derived at read time. | MagnetoStatic only |

## Poynting Vector

Electromagnetic power flux density **S** = E × H (W/m²).

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Poynting Vector (Total)** | **Read.** `EM_S_t` channel of the frequency-domain Palace field collection (X/Y/Z channels `EM_S_x/y/z` also resolve). WELSIM does not recompute it from E and H; where the field output has no `EM_S_*` array the quantity reports as not computed. openEMS writes no Poynting dump. | Eigenmode, Driven (frequency-domain runs whose field output includes `EM_S_*`); object insertable for any EM analysis |

## Current

| Quantity | Where it comes from | Subtypes |
| --- | --- | --- |
| **Current** | **Not available as a field result.** The object exists, but no channel mapping is active; conductor/port currents arrive as **curves**, not field data — see [Answer curves](#answer-curves-chart--tabular-data) (`surface-I.csv`, `port-I.csv` for Palace; `current` integral signals for openEMS). | Object insertable for any EM analysis |

## Objects without an active solver mapping

The following result objects are part of the product and are gated to the analyses listed, but the current Palace/openEMS import pipeline has no active channel mapping for them (the internal channel mappings for `EM_H`, `EM_M`, `EM_J`, `EM_K`, and the current/surface-current channels are commented out or absent in the result table). They display no contour today:

| Object | Gated analyses | Notes |
| --- | --- | --- |
| **Magnetic Field** (H, A/m) | MagnetoStatic | openEMS H dumps are stored internally as `EM_H_*` channels; those channels can be referenced through a User-Defined Result expression (see [User-Defined Result expressions](overview.md#user-defined-result-expressions)). |
| **Magnetization** (M) | MagnetoStatic | No mapped source. |
| **Current Density** (J) | MagnetoStatic | openEMS J/rotH dumps are imported internally as `EM_J_*` channels; no contour object mapping is active. |
| **Surface Current Density** (K) | MagnetoStatic | No mapped source; total terminal currents arrive as curves. |
| **Surface Current Potential** | MagnetoStatic | No mapped source. |

## Answer curves (Chart / Tabular Data)

Curve-style answers are attached to the **Solution** object; its Chart/Tabular Data window plots them against the analysis's natural axis — step index (ElectroStatic, MagnetoStatic), mode (Eigenmode), frequency in GHz (Driven), or time (openEMS signals).

**Palace CSV answers** (imported from the solution directory or a subdirectory such as `postpro/driven/`):

| File | Analyses | Content |
| --- | --- | --- |
| `domain-E.csv` | all four | Domain energies `E_elec (J)`, `E_mag (J)`, `E_cap (J)`, `E_ind (J)` versus step / mode / frequency |
| `terminal-C.csv`, `terminal-Cinv.csv`, `terminal-Cm.csv` | ElectroStatic | Capacitance matrix curves (C, inverse, multi-terminal), in F |
| `terminal-V.csv` | ElectroStatic | Per-terminal voltage quantities |
| `terminal-M.csv`, `terminal-Minv.csv`, `terminal-Mm.csv` | MagnetoStatic | Inductance matrix curves (M, inverse, multi-terminal), in H |
| `terminal-Phi.csv` | MagnetoStatic | Flux quantities |
| `eig.csv` | Eigenmode | Per mode: `Re{f} (GHz)`, `Im{f} (GHz)` — WELSIM stores this as the modal table, so the Solution table shows **Mode** versus **Frequency** and the result controller steps mode by mode |
| `port-Q.csv`, `port-EPR.csv` | Eigenmode | Port quality factor; energy participation ratio |
| `mode-kn.csv` | Eigenmode, Driven | Mode propagation wavenumber |
| `port-S.csv` | Driven | **S-parameters** (dB/phase columns per port pair) |
| `port-floquet-S.csv` | Driven | Floquet port S-parameters |
| `port-V.csv`, `port-I.csv`, `port-Z.csv` | Driven | Port voltage, current, impedance |
| `mode-Z.csv`, `mode-V.csv` | Driven | Waveguide-mode impedance and voltage |
| `surface-F.csv`, `surface-I.csv`, `surface-Q.csv` | per analysis | Surface integral answers (force, current, charge) |
| `probe-E.csv`, `probe-B.csv`, `probe-En.csv`, `probe-Bt.csv` | per analysis | Point probe field samples |
| `farfield-rE.csv` | Driven | Far-field E samples |

**openEMS signal files** (one per probe/integral, named after the probe): port `voltage` and `current` integrals, `mode_purity`, and point-probe field components (`Ex/(V/m)`, `Hz/(A/m)`, …) versus time; frequency-domain companion files (`<name>_FD`) plot versus frequency. These give the Transient Full-Wave equivalent of S-parameter-style port curves.

!!! note "Eigenmode frequencies"
    There is no separate "Frequencies" result object. The `eig.csv` modal table (mode, real and imaginary frequency in GHz) is solution metadata: the Solution's Chart/Tabular Data window shows the Mode–Frequency pair, and mode shapes are plotted with the field objects on this page at the selected mode/set.

## Availability by analysis subtype

| Subtype | Field results | Curves |
| --- | --- | --- |
| **ElectroStatic** | Voltage, Electric Field, Electric Flux Density, Electric Field Energy density (all from Palace `electrostatic.pvd`). | Capacitance matrices, terminal voltages, domain energies, surface/probe integrals. |
| **MagnetoStatic** | Magnetic Flux Density, Magnetic Potential, Magnetic Field Energy density (Palace `magnetostatic.pvd`). Electric Field object inserts but static-M runs export no E; Electric Field Energy is rejected. | Inductance matrices, flux, domain energies, surface/probe integrals. |
| **Eigenmode** | Electric Field (+Imaginary), Magnetic Flux Density, energy densities, Poynting vector (Palace `eigenmode.pvd`, one set per mode). | Mode–Frequency table, port Q, EPR, mode wavenumber, domain energies. |
| **Driven** | Electric Field (+Imaginary), Magnetic Flux Density (when exported), energy densities, Poynting vector (Palace `driven.pvd`, one set per frequency). | **S-parameters**, port V/I/Z, mode Z/V, Floquet-S, far-field E, domain energies. |
| **Transient Full-Wave** | Electric Field from openEMS E dumps (real part; components and total derived by WELSIM); H and SAR dumps are imported as internal channels. No Voltage/D/B/energy-density/Poynting data (not dumped). | Port voltage/current integrals, mode purity, probe signals versus time; `"<field> max"` summary curves. |

## Charts and Tabular Data

* Palace CSV answers and openEMS signal files both feed the **Solution** object's Tabular Data/Chart window (axis: step, mode, frequency, or time, as above).
* Every field quantity contributes a **Minimum**/**Maximum** pair per result step to the same tables; openEMS dumps additionally get a peak summary curve (e.g. `E-Field max`) per sample.
* The legend of any contour object shows the current min/max, which can be overridden manually (see [Using results](overview.md#result-legend)).

!!! note "User-Defined Results"
    The internal channels named on this page (`EM_V`, `EM_E`, `EM_D`, `EM_B`, `EM_A`, `EM_U_e`, `EM_U_m`, `EM_S_*`, and the imported-but-unmapped `EM_H_*`, `EM_J_*`) can be plotted through a User-Defined Result expression — see the expression table in [Using results](overview.md#user-defined-result-expressions).
