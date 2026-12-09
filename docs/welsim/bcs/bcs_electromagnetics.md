# Electromagnetic boundary conditions

This page documents the boundary and body conditions of the **Electromagnetics** analysis family (ElectroStatic, MagnetoStatic, Eigenmode, Driven, Transient Full-Wave). For general boundary condition concepts, see [Setting up boundary conditions](overview.md).

## Voltage
Voltage determines the electric potential to one or more faces or edges, or vertices. This boundary condition is available for the electrostatic, eigenmode, and driven analyses. 

### Boundary condition application
To apply Voltage: 

1. On the menu or toolbar of the Electromagnetic, click Voltage button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Voltage**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Voltage value.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Voltage**: Scalar field allows you to input voltage value.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Voltage example
Voltage boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_voltage](../../img/3_guide/ch3_guide_bc_voltage_full.png "A Voltage boundary condition is applied on the scoped surface.")



## Ground
A Ground boundary condition is a special case of [Voltage](#voltage) boundary condition. It essentially sets the voltage to zero at the scoped geometries. This boundary condition is available for the electrostatic, eigenmode, and driven analyses. 

### Boundary condition application
To apply Ground: 

1. On the menu or toolbar of the Electromagnetic, click Ground command. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Ground**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Ground example
Ground boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_ground](../../img/3_guide/ch3_guide_bc_ground_full.png "A Ground boundary condition is applied on the scoped surface.")



## Zero charge 
A Zero Charge boundary condition defines the zero surface charge for the scoped geometry. This boundary condition is available for electrostatic analysis. 

### Boundary condition application
To apply Zero Charge: 

1. On the menu or toolbar of the Electromagnetic, click Zero Charge button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Zero Charge**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Zero charge example
Zero Charge boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_zero_charge](../../img/3_guide/ch3_guide_bc_zerocharge_full.png "A Zero Charge boundary condition is applied on the scoped surface.")



## Surface charge density
A Surface Charge Density boundary condition defines the surface charge density for the scoped geometry. This boundary condition is available for electrostatic analysis. The command is marked **(Deprecated)** in the context menu. 

### Boundary condition application
To apply Surface Charge Density: 

1. On the menu or toolbar of the Electromagnetic, click Surface Charge Density button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Surface Charge Density**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Charge Density**: A scalar value field determines the surface charge density on the scoped geometry. 
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Surface charge density example
Surface Charge Density boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_charge_density](../../img/3_guide/ch3_guide_bc_surf_charge_den_full.png "A Surface Charge Density boundary condition is applied on the scoped surface.")



## Insulating
An Insulating boundary condition defines the zero magnetic field for the scoped geometry. This boundary condition is available for the magnetostatic analysis. 

### Boundary condition application
To apply Insulating: 

1. On the menu or toolbar of the Electromagnetic, click Insulating command. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Insulating**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Insulating example
Insulating boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_insulating](../../img/3_guide/ch3_guide_bc_insulating_full.png "An Insulating boundary condition is applied on the scoped surface.")



## Magnetic flux density
A Magnetic Flux Density boundary condition defines the magnetic flux density for the scoped geometry. This boundary condition is available for the magnetostatic analysis. 

### Boundary condition application
To apply Magnetic Flux Density: 

1. On the menu or toolbar of the Electromagnetic, click Magnetic Flux Density button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Magnetic Flux Density**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Magnetic Flux Density**: A component field determines the magnetic flux density on the X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Magnetic flux density example
Magnetic Flux Density boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_magnetic_flux_density](../../img/3_guide/ch3_guide_bc_electric_disp_full.png "A Magnetic Flux Density boundary condition is applied on the scoped surface.")



## Absorbing
An Absorbing boundary condition imposes a wave-absorbing, open-boundary condition on the scoped faces, edges, or vertices, attenuating outgoing electromagnetic waves so that the region outside the model behaves as unbounded. This boundary condition is available for all electromagnetic analysis types.

### Boundary condition application
To apply Absorbing: 

1. On the menu or toolbar of the Electromagnetics, click **Absorbing** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Absorbing**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Conductivity
A Conductivity boundary condition imposes surface conductivity and permeability on the scoped faces, edges, or vertices, representing a thin conductive sheet on the boundary. The **Impose conditions ...** context menu lists this command for the ElectroStatic, Eigenmode, and Driven analyses.

### Boundary condition application
To apply Conductivity: 

1. On the menu or toolbar of the Electromagnetics, click **Conductivity** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Conductivity**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Conductivity and Permeability values.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Conductivity**: Scalar field sets the conductivity imposed on the selected boundaries.
* **Permeability**: Scalar field sets the permeability imposed on the selected boundaries (**1** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Impedance
An Impedance boundary condition imposes surface resistance, inductance, and capacitance on the scoped faces, edges, or vertices, modeling a finite-conductivity or thin-layer boundary. The **Impose conditions ...** context menu lists this command for the ElectroStatic, Eigenmode, and Driven analyses.

### Boundary condition application
To apply Impedance: 

1. On the menu or toolbar of the Electromagnetics, click **Impedance** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Impedance**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Surface Resistance, Surface Inductance, and Surface Capacitance values.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Surface Resistance**: Scalar field sets the surface resistance imposed on the selected boundaries (**0** - default).
* **Surface Inductance**: Scalar field sets the surface inductance imposed on the selected boundaries (**0** - default).
* **Surface Capacitance**: Scalar field sets the surface capacitance imposed on the selected boundaries (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## PEC
A PEC (Perfect Electric Conductor) boundary condition sets the tangential electric field to zero on the scoped faces, edges, or vertices, treating the boundary as an ideal conductor. This boundary condition is available for all electromagnetic analysis types.

### Boundary condition application
To apply PEC: 

1. On the menu or toolbar of the Electromagnetics, click **PEC** button.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## PMC
A PMC (Perfect Magnetic Conductor) boundary condition sets the tangential magnetic field to zero on the scoped faces, edges, or vertices, treating the boundary as an ideal magnetic conductor. This boundary condition is available for all electromagnetic analysis types.

### Boundary condition application
To apply PMC: 

1. On the menu or toolbar of the Electromagnetics, click **PMC** button.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Surface current
A Surface Current boundary condition imposes a current of specified magnitude and direction on the scoped faces, edges, or vertices. The **Impose conditions ...** context menu lists this command for the MagnetoStatic analysis.

### Boundary condition application
To apply Surface Current: 

1. On the menu or toolbar of the Electromagnetics, click **Surface Current** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Surface Current**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the current magnitude and the direction components X, Y, and Z.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Current**: Scalar field sets the current imposed on the selected boundaries.
* **Component X**, **Component Y**, **Component Z**: Component fields determine the direction of the imposed current; the defaults are **0**, **0**, and **-1** (the current points in the -Z direction).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Point charge
The Point Charge body condition imposes a point charge source, a total charge concentrated at a specified center point. This body condition is available for the ElectroStatic, Eigenmode, and Driven analyses.

### Body condition application
To apply Point Charge: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Point Charge**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the Center location and define the Total Charge value.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Center**: Vector field sets the origin point of the spherical charge (**(0, 0, 0)** - default).
* **Total Charge**: Scalar field sets the total charge on the sphere.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.


## Charge density
The Charge Density body condition imposes a spherical charge source, spreading a total charge over a sphere of specified radius centered at a specified point. This body condition is available for the ElectroStatic, Eigenmode, and Driven analyses.

### Body condition application
To apply Charge Density: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Charge Density**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the Center location and the Radius, and define the Total Charge value.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Center**: Vector field sets the origin point of the spherical charge (**(0, 0, 0)** - default).
* **Radius**: Scalar field sets the radius of the sphere (**1.0** - default).
* **Total Charge**: Scalar field sets the total charge on the sphere.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.


## Polarization
The Polarization body condition imposes a polarization source distributed over a cylinder defined by a center point, a normal direction, a radius, and a height. This body condition is available for the ElectroStatic, Eigenmode, and Driven analyses.

### Body condition application
To apply Polarization: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Polarization**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the cylinder Center, Normal, Radius, and Height, and define the polarization Magnitude.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Center**: Vector field sets the origin point of the cylinder (**(0, 0, 0)** - default).
* **Normal**: Vector field sets the normal (axis) direction of the cylinder (**(0, 0, 1)** - default).
* **Radius**: Scalar field sets the radius of the cylinder (**1.0** - default).
* **Height**: Scalar field sets the height of the cylinder (**3.0** - default).
* **Magnitude**: Scalar field sets the magnitude of the polarization cylinder.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.


## Current pulse
The Current Pulse body condition imposes a time-varying current pulse excitation over a cylinder defined by a center point, a normal direction, a radius, and a height, with the pulse shape controlled by a pulse center time and a pulse width. This body condition is available for the Transient Full-Wave analysis.

### Body condition application
To apply Current Pulse: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Current Pulse**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the cylinder Center, Normal, Radius, and Height, define the Amplitude, and set the Pulse Center and Pulse Width of the time profile.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Center**: Vector field sets the origin point of the cylinder (**(0, 0, 0)** - default).
* **Normal**: Vector field sets the normal (axis) direction of the cylinder (**(0, 0, 1)** - default).
* **Radius**: Scalar field sets the radius of the cylinder (**1.0** - default).
* **Height**: Scalar field sets the height of the cylinder (**3.0** - default).
* **Amplitude**: Scalar field sets the amplitude of the current pulse.
* **Pulse Center**: Defines the center time of the electromagnetic wave pulses, in nanoseconds (**0.5** - default).
* **Pulse Width**: Defines the width time of the electromagnetic wave pulses, in nanoseconds (**1.0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.
