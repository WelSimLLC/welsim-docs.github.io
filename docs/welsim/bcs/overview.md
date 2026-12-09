# Setting up boundary conditions
Boundary or Body conditions are essential conditions for the most analyses. A boundary condition is imposed on the boundary of the geometry. For example, a displacement condition imposed on the face of the 3D solid geometry. A body condition is imposed on the entire body. For example, the rotational velocity imposed on the body. 

Each analysis type has its boundary and body conditions. They are documented separately per physics family — structural, thermal, electromagnetic, and fluid — as listed below. 

!!! note
    The **boundary condition** here includes both boundary and body conditions.

## Add boundary condition
Adding boundary and body conditions in WELSIM application is straightforward. The following describes the adding method and its behaviors.

* Adding new conditions from the **Menu**.
* Adding new conditions from the **Toolbar**.
* Right clicking on the **Study** or its children objects and selecting the condition item from the context menu.

## Scoping method 
The scoping method supports the geometry selection, and you can select the target geometry entities and set to the properties. A voltage boundary condition scoping is illustrated in Figure below. You can select multiple geometry entities such as bodies, faces, edges, or vertices to a Geometry property, but all these entities must be the same type. 

![finite_element_analysis_welsim_bc_voltage_prop](../../img/3_guide/ch3_guide_bc_voltage_prop.png "Geometry scoping in the Voltage boundary condition Properties View.")

### Tips in geometry selection
The following describes the tips in selecting geometries for boundary and body conditions:

* You can first select geometries and then apply to Geometry Selection property, or you can click the Geometry Selection property then select the geometries from the Graphics window.
* You can select multiple entities by pressing the **Ctrl** or **Shift** key.
* For the body conditions, you only select the volumes or bodies. 
* For the boundary conditions, you only can select the faces or edges.


## Types of boundary conditions
This section describes the boundary conditions that are provided in the WELSIM application. Each physics family has its own page:

| Physics family | Conditions documented in |
| --- | --- |
| Structural: Static, Transient, Modal, Spectrum Response | [Structural boundary conditions](bcs_structural.md) |
| Thermal: Steady-State, Transient | [Thermal boundary conditions](bcs_thermal.md) |
| Electromagnetics: ElectroStatic, MagnetoStatic, Eigenmode, Driven, Transient Full-Wave | [Electromagnetic boundary conditions](bcs_electromagnetics.md) |
| Fluids (CFD): Steady, Transient | [Fluid boundary conditions](bcs_fluid.md) |

## Types of body conditions
This section describes the Body Conditions that are provided in the WELSIM application. Each body condition is documented on its physics family page:

* **Structural**: [Body Force](bcs_structural.md#body-force), [Earth Gravity](bcs_structural.md#earth-gravity), [Rotational Velocity](bcs_structural.md#rotational-velocity).
* **Thermal**: [Internal Heat Generation](bcs_thermal.md#internal-heat-generation).
* **Electromagnetic**: [Point Charge](bcs_electromagnetics.md#point-charge), [Charge Density](bcs_electromagnetics.md#charge-density), [Polarization](bcs_electromagnetics.md#polarization) (offered for electrostatic, eigenmode, and driven studies), and [Current Pulse](bcs_electromagnetics.md#current-pulse) (offered for transient full-wave studies).
* **Fluids**: [Free Stream Field](bcs_fluid.md#free-stream-field).
