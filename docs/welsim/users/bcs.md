# Setting up boundary conditions
Boundary or Body conditions are essential conditions for the most analyses. A boundary condition is imposed on the boundary of the geometry. For example, a displacement condition imposed on the face of the 3D solid geometry. A body condition is imposed on the entire body. For example, the rotational velocity imposed on the body. 

Each analysis type has its boundary and body conditions. These boundary and body conditions will be described separately regarding structural, thermal, and electromagnetic analyses. 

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
This section describes the boundary conditions that are provided in the WELSIM application.

### Displacement
Displacement determines the spatial motion of one or more faces, edges, or vertices for their original location. This boundary condition is available for all structural analysis. 

#### Boundary condition application
To apply **Displacement**: 

1. On the menu or toolbar of the **Structural**, click **Displacement** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Displacement**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Displacement** components on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Displacement vector**: Component field allows you to input displacement values on X, Y, and Z directions.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

#### Displacement example
**Displacement** boundary condition is applied as shown in Figure below. 

![finite_element_analysis_welsim_bc_disp_full](../../img/3_guide/ch3_guide_bc_disp_full.png "A displacement boundary condition is applied in the Z direction. Other directions on the scoped surface are free to move.")


### Fixed support
Fixed Support is a special case of [Displacement](#displacement) boundary condition. It essentially sets the displacement to zero at the scoped geometries. This boundary condition is available for all structural analyses. It is listed as **Constraint** on the menu and toolbar. 

#### Boundary condition application
To apply the Fixed Support: 

1. On the menu or toolbar of the **Structural**, click **Constraint** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Fixed Support**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Determine the constraint status on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Constraint status**: Component field allows you to set the constraints on X, Y, and Z directions.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

#### Fixed support example
**Fixed support** boundary condition is applied as shown in Figure below. 

![finite_element_analysis_welsim_bc_fixed_support](../../img/3_guide/ch3_guide_bc_fixed_support.png "A Fixed Support boundary condition is applied in the X and Z directions. Y direction on the scoped surface is free to move.")


### Pressure
A pressure boundary condition imposes a constant normal pressure to one or more surfaces. A positive pressure acts into the surface, which compresses the scoped body. Similarly, a negative pressure pulling away from the scoped surface. This boundary condition is available for all structural analysis. 

#### Boundary condition application
To apply **Pressure**: 

1. On the menu or toolbar of the **Structural**, click **Pressure** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Pressure**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Input the magnitude of normal pressure. A positive pressure acts into the surface, and a negative pressure pulls away from the surface.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Normal Pressure**: Scalar value field allows you to pressure. A positive value indicates a compression pressure, and negative value denotes a tensile pressure.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Pressure example
**Pressure** boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_pressure](../../img/3_guide/ch3_guide_bc_pressure.png "A Pressure boundary condition is applied on the scoped surface.")


### Force
A force boundary condition imposes a constant force to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all structural analysis. 

#### Boundary condition application
To apply Force: 

1. On the menu or toolbar of the Structural, click Force button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Force**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Force components on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Force Vector**: Defines the Force component values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Force example
Force boundary condition is applied as shown in Figure below. 

![finite_element_analysis_welsim_bc_force](../../img/3_guide/ch3_guide_bc_force.png "A Force boundary condition is applied on the scoped surface.")


### Velocity
A velocity boundary condition imposes a constant velocity to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for transient structural analysis. 

#### Boundary condition application
To apply Velocity: 

1. On the menu or toolbar of the **Structural**, click **Velocity** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Velocity**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Define the **Velocity** components on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Velocity Vector**: Defines the Velocity component values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Velocity example
Velocity boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_velocity](../../img/3_guide/ch3_guide_bc_velocity.png "A velocity boundary condition is applied on the scoped surface.")


### Acceleration
An acceleration boundary condition imposes a constant acceleration to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for transient structural analysis. 

#### Boundary condition application
To apply Acceleration: 

1. On the menu or toolbar of the Structural, click Acceleration button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Acceleration**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Acceleration components on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Acceleration Vector**: Defines the Acceleration component values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Acceleration example
Acceleration boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_acceleration](../../img/3_guide/ch3_guide_bc_acceleration.png "A acceleration boundary condition is applied on the scoped surface.")


### Nodal Force
A nodal force boundary condition imposes force components in the X, Y, and Z directions on the nodes associated with the scoped geometry entities. This boundary condition is available for all structural analysis types.

#### Boundary condition application
To apply **Nodal Force**: 

1. On the menu or toolbar of the **Structural**, click **Nodal Force** button.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Force X**, **Force Y**, and **Force Z** components.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Force X**: Force X imposed on the selected boundaries. A blank entry is treated as (**0**).
* **Force Y**: Force Y imposed on the selected boundaries. A blank entry is treated as (**0**).
* **Force Z**: Force Z imposed on the selected boundaries. A blank entry is treated as (**0**).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Spring
A spring boundary condition imposes a spring of the specified stiffness on the selected boundaries, tying their motion to the ground. This boundary condition is available for all structural analysis types.

#### Boundary condition application
To apply **Spring**: 

1. On the menu of the **Structural**, click **Spring** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Spring**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Spring Constant**.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Spring Constant**: Spring constant imposed on the selected boundaries. The value is ramped from 0 to the entered stiffness while the load is applied.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Remote Displacement
A remote displacement boundary condition connects the scoped geometry to a remote point through a rigid connection, and imposes displacement and rotation components at that remote point. You can also add mass to the rigid body node at the remote point. This boundary condition is available for all structural analysis types.

#### Boundary condition application
To apply **Remote Displacement**: 

1. On the menu or toolbar of the **Structural**, click **Remote Displacement** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Remote Displacement**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Displacement X**, **Displacement Y**, and **Displacement Z** components and the **Rotation X**, **Rotation Y**, and **Rotation Z** components; optionally set the **Mass** of the remote rigid body node.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Displacement X**: Displacement X imposed on the selected boundaries. A component left as Free keeps that degree of freedom unconstrained at the remote point.
* **Displacement Y**: Displacement Y imposed on the selected boundaries. A component left as Free keeps that degree of freedom unconstrained at the remote point.
* **Displacement Z**: Displacement Z imposed on the selected boundaries. A component left as Free keeps that degree of freedom unconstrained at the remote point.
* **Rotation X**: Rotation X imposed on the selected boundaries. A component left as Free keeps that degree of freedom unconstrained at the remote point.
* **Rotation Y**: Rotation Y imposed on the selected boundaries. A component left as Free keeps that degree of freedom unconstrained at the remote point.
* **Rotation Z**: Rotation Z imposed on the selected boundaries. A component left as Free keeps that degree of freedom unconstrained at the remote point.
* **Mass**: Mass imposed on the rigid body node (**0**).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Temperature
A temperature boundary condition imposes a constant temperature to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

#### Boundary condition application
To apply Temperature: 

1. On the menu or toolbar of the Thermal, click Temperature button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Temperature**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Temperature scalar value.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Temperature**: Defines the Temperature value.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Temperature example
Temperature boundary condition is applied as shown in Figure below.


### Heat flux
A Heat Flux boundary condition imposes a constant flux to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

#### Boundary condition application
To apply Heat Flux: 

1. On the menu or toolbar of the Thermal, click Heat Flux button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Flux**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Heat Flux scalar value.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Heat Flux**: Defines the flux value. A positive flux acts into the boundary, and a negative heat flux acts away from the boundary.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Heat flux example
Heat Flux boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_heat_flux](../../img/3_guide/ch3_guide_bc_heat_flux_full.png "A heat flux boundary condition is applied on the scoped surface.")


### Heat convection
A heat convection boundary condition imposes a constant convection onto one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

#### Boundary condition application
To apply Heat Convection: 

1. On the menu or toolbar of the Thermal, click Heat Convection button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Convection**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Convection Coefficient and Ambient Temperature scalar values.

#### Properties view
The available settings in the Properties View are described below. 

* Geometry Selection: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* Convection Coefficient: Defines the convection value. A positive convection acts into the boundary, and a negative heat convection acts away from the boundary.
* Ambient Temperature: Defines the ambient temperature value for the convection condition. 
* Suppressed: Include (False - default) or exclude (True) the boundary condition.

#### Heat convection example
Heat Convection boundary condition is applied in Figure below. 

![finite_element_analysis_welsim_bc_heat_convection](../../img/3_guide/ch3_guide_bc_heat_conv_full.png "A Heat Convection boundary condition is applied on the scoped surface.")


### Heat radiation
A heat radiation boundary condition imposes a constant radiation onto one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

#### Boundary condition application
To apply Heat Radiation: 

1. On the menu or toolbar of the Thermal, click Heat Radiation button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Radiation**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Radiation Coefficient and Ambient Temperature scalar values.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Emissivity**: Defines the radiation coefficient value. 
* **Ambient Temperature**: Defines the ambient temperature value. 
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

#### Heat radiation example
Heat Radiation boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_heat_radiation](../../img/3_guide/ch3_guide_bc_heat_radiation_full.png "A Heat Radiation boundary condition is applied on the scoped surface.")


### Initial temperature
An Initial Temperature condition defines the temperature state at the start of a transient thermal analysis. It is available for transient thermal analyses, and a project supports at most one Initial Temperature object.

#### Boundary condition application
To apply Initial Temperature: 

1. On the Menu or Toolbar of the Thermal, click Initial Temperature button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Initial Temperature**.
2. Set the Initial Temperature value or use the default value.

#### Properties view
The available settings in the Properties View are described below. 

* **Initial temperature**: Define initial temperature value.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Initial temperature example
Initial Temperature boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_initial_temp](../../img/3_guide/ch3_guide_initial_temp.png "An initial temperature condition is applied on the entire model.")

!!! note
    Inserting the Initial Temperature command requires the Physics Type and Analysis Type properties of the FEM Project object to be Thermal and Transient, respectively. The context-menu command disappears once the project already has an Initial Temperature object.


### Heat flow
#### Boundary condition application
To apply Heat Flow: 

1. On the Menu or Toolbar of the Thermal, click Heat Flow button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Flow**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the Heat Flow value.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Heat Flow**: Define the heat flow value.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Heat flow example
Heat Flow boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_heat_flow](../../img/3_guide/ch3_guide_bc_heat_flow.png "A heat flow condition is applied on the scoped boundary.")


### Perfectly insulated
#### Boundary condition application
To apply Perfectly Insulated: 

1. On the Menu or Toolbar of the Thermal, click Perfectly Insulated button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Perfectly Insulated**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Perfectly insulated example
Perfectly Insulated boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_perfectly_insulated](../../img/3_guide/ch3_guide_bc_insulated.png "A zero heat flow condition is applied on the scoped boundary.")


### Voltage
Voltage determines the electric potential to one or more faces or edges, or vertices. This boundary condition is available for the electrostatic, eigenmode, and driven analyses. 

#### Boundary condition application
To apply Voltage: 

1. On the menu or toolbar of the Electromagnetic, click Voltage button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Voltage**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Voltage value.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Voltage**: Scalar field allows you to input voltage value.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

#### Voltage example
Voltage boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_voltage](../../img/3_guide/ch3_guide_bc_voltage_full.png "A Voltage boundary condition is applied on the scoped surface.")


### Ground
A Ground boundary condition is a special case of [Voltage](#voltage) boundary condition. It essentially sets the voltage to zero at the scoped geometries. This boundary condition is available for the electrostatic, eigenmode, and driven analyses. 

#### Boundary condition application
To apply Ground: 

1. On the menu or toolbar of the Electromagnetic, click Ground command. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Ground**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

#### Ground example
Ground boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_ground](../../img/3_guide/ch3_guide_bc_ground_full.png "A Ground boundary condition is applied on the scoped surface.")


### Zero charge 
A Zero Charge boundary condition defines the zero surface charge for the scoped geometry. This boundary condition is available for electrostatic analysis. 

#### Boundary condition application
To apply Zero Charge: 

1. On the menu or toolbar of the Electromagnetic, click Zero Charge button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Zero Charge**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Zero charge example
Zero Charge boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_zero_charge](../../img/3_guide/ch3_guide_bc_zerocharge_full.png "A Zero Charge boundary condition is applied on the scoped surface.")


### Surface charge density
A Surface Charge Density boundary condition defines the surface charge density for the scoped geometry. This boundary condition is available for electrostatic analysis. The command is marked **(Deprecated)** in the context menu. 

#### Boundary condition application
To apply Surface Charge Density: 

1. On the menu or toolbar of the Electromagnetic, click Surface Charge Density button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Surface Charge Density**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Charge Density**: A scalar value field determines the surface charge density on the scoped geometry. 
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Surface charge density example
Surface Charge Density boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_charge_density](../../img/3_guide/ch3_guide_bc_surf_charge_den_full.png "A Surface Charge Density boundary condition is applied on the scoped surface.")


### Insulating
An Insulating boundary condition defines the zero magnetic field for the scoped geometry. This boundary condition is available for the magnetostatic analysis. 

#### Boundary condition application
To apply Insulating: 

1. On the menu or toolbar of the Electromagnetic, click Insulating command. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Insulating**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Insulating example
Insulating boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_insulating](../../img/3_guide/ch3_guide_bc_insulating_full.png "An Insulating boundary condition is applied on the scoped surface.")


### Magnetic flux density
A Magnetic Flux Density boundary condition defines the magnetic flux density for the scoped geometry. This boundary condition is available for the magnetostatic analysis. 

#### Boundary condition application
To apply Magnetic Flux Density: 

1. On the menu or toolbar of the Electromagnetic, click Magnetic Flux Density button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Magnetic Flux Density**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Magnetic Flux Density**: A component field determines the magnetic flux density on the X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Magnetic flux density example
Magnetic Flux Density boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_magnetic_flux_density](../../img/3_guide/ch3_guide_bc_electric_disp_full.png "A Magnetic Flux Density boundary condition is applied on the scoped surface.")


### Absorbing
An Absorbing boundary condition imposes a wave-absorbing, open-boundary condition on the scoped faces, edges, or vertices, attenuating outgoing electromagnetic waves so that the region outside the model behaves as unbounded. This boundary condition is available for all electromagnetic analysis types.

#### Boundary condition application
To apply Absorbing: 

1. On the menu or toolbar of the Electromagnetics, click **Absorbing** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Absorbing**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Conductivity
A Conductivity boundary condition imposes surface conductivity and permeability on the scoped faces, edges, or vertices, representing a thin conductive sheet on the boundary. The **Impose conditions ...** context menu lists this command for the ElectroStatic, Eigenmode, and Driven analyses.

#### Boundary condition application
To apply Conductivity: 

1. On the menu or toolbar of the Electromagnetics, click **Conductivity** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Conductivity**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Conductivity and Permeability values.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Conductivity**: Scalar field sets the conductivity imposed on the selected boundaries.
* **Permeability**: Scalar field sets the permeability imposed on the selected boundaries (**1** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Impedance
An Impedance boundary condition imposes surface resistance, inductance, and capacitance on the scoped faces, edges, or vertices, modeling a finite-conductivity or thin-layer boundary. The **Impose conditions ...** context menu lists this command for the ElectroStatic, Eigenmode, and Driven analyses.

#### Boundary condition application
To apply Impedance: 

1. On the menu or toolbar of the Electromagnetics, click **Impedance** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Impedance**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Surface Resistance, Surface Inductance, and Surface Capacitance values.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Surface Resistance**: Scalar field sets the surface resistance imposed on the selected boundaries (**0** - default).
* **Surface Inductance**: Scalar field sets the surface inductance imposed on the selected boundaries (**0** - default).
* **Surface Capacitance**: Scalar field sets the surface capacitance imposed on the selected boundaries (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### PEC
A PEC (Perfect Electric Conductor) boundary condition sets the tangential electric field to zero on the scoped faces, edges, or vertices, treating the boundary as an ideal conductor. This boundary condition is available for all electromagnetic analysis types.

#### Boundary condition application
To apply PEC: 

1. On the menu or toolbar of the Electromagnetics, click **PEC** button.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### PMC
A PMC (Perfect Magnetic Conductor) boundary condition sets the tangential magnetic field to zero on the scoped faces, edges, or vertices, treating the boundary as an ideal magnetic conductor. This boundary condition is available for all electromagnetic analysis types.

#### Boundary condition application
To apply PMC: 

1. On the menu or toolbar of the Electromagnetics, click **PMC** button.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Surface current
A Surface Current boundary condition imposes a current of specified magnitude and direction on the scoped faces, edges, or vertices. The **Impose conditions ...** context menu lists this command for the MagnetoStatic analysis.

#### Boundary condition application
To apply Surface Current: 

1. On the menu or toolbar of the Electromagnetics, click **Surface Current** button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Surface Current**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the current magnitude and the direction components X, Y, and Z.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Current**: Scalar field sets the current imposed on the selected boundaries.
* **Component X**, **Component Y**, **Component Z**: Component fields determine the direction of the imposed current; the defaults are **0**, **0**, and **-1** (the current points in the -Z direction).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Euler Wall
The Euler Wall boundary condition imposes an Euler (inviscid) wall condition on the selected boundary entities. This boundary condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types.

#### Boundary condition application
To apply Euler Wall: 

1. On the menu or toolbar of the **Fluids**, click **Euler Wall** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Euler Wall**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window. The Euler Wall condition requires no additional values beyond the scoping.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Farfield
The Farfield boundary condition imposes a farfield condition on the selected boundary entities, typically used for the outer boundary of a fluid flow domain. This boundary condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types.

#### Boundary condition application
To apply Farfield: 

1. On the menu or toolbar of the **Fluids**, click **Farfield** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Farfield**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window. The Farfield condition requires no additional values beyond the scoping; free stream flow properties are set with the [Free Stream Field](#free-stream-field) object.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Inlet
The Inlet boundary condition imposes inflow flow conditions on the selected boundary entities for Fluids analysis, for both the **Steady** and **Transient** analysis types.

#### Boundary condition application
To apply Inlet: 

1. On the menu or toolbar of the **Fluids**, click **Inlet** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Inlet**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Set the inlet **Type**, then define the flow condition values that appear for the chosen type.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Type**: Drop-down field defines the inlet flow condition. Options are **Total** (default), **Mass Flow**, **Velocity**, **Pressure**, and **Supersonic**.
* **Temperature**: Temperature imposed on the selected boundaries. This property is shown when **Type** is **Total**, **Velocity**, **Pressure**, or **Supersonic**.
* **Pressure**: Pressure imposed on the selected boundaries. This property is shown when **Type** is **Total**, **Pressure**, or **Supersonic**.
* **Density**: Density imposed on the selected boundaries. This property is shown only when **Type** is **Mass Flow**.
* **Velocity X**: Velocity X component imposed on the selected boundaries.
* **Velocity Y**: Velocity Y component imposed on the selected boundaries.
* **Velocity Z**: Velocity Z component imposed on the selected boundaries.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Outlet
The Outlet boundary condition imposes outflow flow conditions on the selected boundary entities for Fluids analysis, for both the **Steady** and **Transient** analysis types.

#### Boundary condition application
To apply Outlet: 

1. On the menu or toolbar of the **Fluids**, click **Outlet** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Outlet**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Set the outlet **Type**, then define the corresponding value that appears for the chosen type.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Type**: Drop-down field defines the outlet flow condition. Options are **Pressure** (default), **Mass Flow**, and **Supersonic**.
* **Pressure**: Outlet pressure imposed on the selected boundaries (**0** - default). This property is shown only when **Type** is **Pressure**.
* **Mass Flow**: Mass flow imposed on the selected boundaries. This property is shown only when **Type** is **Mass Flow**. When **Type** is **Supersonic**, neither value property is shown.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Initial Velocity
The Initial Velocity condition sets the velocity components at the start of the analysis. This condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types, and for Structural analysis of the **Transient** analysis type.

#### Boundary condition application
To apply Initial Velocity: 

1. On the menu or toolbar of the **FEM**, click **Initial Velocity** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Initial Velocity**.
2. Keep the **Geometry Selection** Scoping Method and scope the body entities from **Graphics** window, or choose **All Bodies**.
3. Define the velocity components on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options **Geometry Selection** (default) and **All Bodies**. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Velocity X**: Initial velocity at X direction (**0** - default).
* **Velocity Y**: Initial velocity at Y direction (**0** - default).
* **Velocity Z**: Initial velocity at Z direction (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

!!! note
    Only one Initial Velocity object is allowed per project. If it already exists, WELSIM shows a message and no new object is added. For Structural analyses, this condition is listed in the context menu only when the analysis type is **Transient**.

### Initial Acceleration
The Initial Acceleration condition sets the acceleration components at the start of the analysis. This condition is available for Fluids analysis and for Structural analysis of the **Transient** analysis type.

!!! note
    The **Impose conditions ...** context menu of a Fluids study does not list Initial Acceleration; add it from the **FEM** menu or toolbar. In a Structural study, the context menu lists it only when the analysis type is **Transient**.

#### Boundary condition application
To apply Initial Acceleration: 

1. On the menu or toolbar of the **FEM**, click **Initial Acceleration** button. In a Structural study of the **Transient** analysis type, you can also right-click the **Study** object in the tree and select **Impose conditions ...** > **Initial Acceleration**.
2. Keep the **Geometry Selection** Scoping Method and scope the body entities from **Graphics** window, or choose **All Bodies**.
3. Define the acceleration components on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options **Geometry Selection** (default) and **All Bodies**. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Acceleration X**: Initial acceleration at X direction (**0** - default).
* **Acceleration Y**: Initial acceleration at Y direction (**0** - default).
* **Acceleration Z**: Initial acceleration at Z direction (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Initial Pressure
The Initial Pressure condition sets the pressure value at the start of the analysis. This condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types, and for Structural analysis of the **Transient** analysis type.

#### Boundary condition application
To apply Initial Pressure: 

1. On the menu or toolbar of the **FEM**, click **Initial Pressure** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Initial Pressure**.
2. Keep the **Geometry Selection** Scoping Method and scope the body entities from **Graphics** window, or choose **All Bodies**.
3. Set the initial pressure value.

#### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options **Geometry Selection** (default) and **All Bodies**. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Pressure**: Initial pressure (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

!!! note
    For Structural analyses, this condition is listed in the context menu only when the analysis type is **Transient**.

## Types of body conditions
This section describes the Body Conditions that are provided in the WELSIM application. 

### Earth gravity
The earth gravity condition defines gravitational effects on structure bodies. This body condition is available for all structural analysis.

#### Body condition application
To apply Earth Gravity: 

1. On the menu or toolbar of the Structural, click Earth Gravity button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Earth Gravity**.
2. Keep the All bodies Scoping Method, or choose the Geometry Selection and scope the geometric entities from Graphics window.
3. Define the Earth Gravity magnitude on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options All Bodies and Geometry Selection. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Gravity**: Component field allows you to input gravity values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the body condition.

#### Earth gravity example
The Earth Gravity body condition is applied as shown in Figure below.

![finite_element_analysis_welsim_dc_gravity](../../img/3_guide/ch3_guide_dc_gravity_full.png "An Earth Gravity condition is applied on all bodies.")


### Body force
The body force condition defines a linear force acting structure bodies. This body condition is available for all structural analysis. The contribution of body force to the governing equation can be seen at [Infinitesimal deformation linear elasticity static analysis](../theory/structures.md#infinitesimal-deformation-linear-elasticity-static-analysis).

#### Body condition application
To apply Body Force: 

1. On the menu or toolbar of the Structural, click Body Force button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Body Force**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Body Force magnitude on X, Y, and Z directions.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Force Vector**: Component field allows you to input body force values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the body condition.

#### Body force example
The Body Force is applied as shown in Figure below. 

![finite_element_analysis_welsim_body_force](../../img/3_guide/ch3_guide_dc_bodyforce_full.png "A Body Force condition is applied in the X direction.")


### Rotational velocity
The Rotational Velocity condition determines the centrifugal force generated from a part spinning at a constant rate. This body condition is available for all structural analysis. 

#### Body condition application
To apply Rotational Velocity: 

1. On the menu or toolbar of the Structural, click Rotational Velocity button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Rotational Velocity**.
2. Keep the All bodies Scoping Method, or choose the Geometry Selection and scope the geometric entities from Graphics window.
3. Define the coefficients of Angular Velocity, Rotating Axis.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Angular Velocity**: Defines the magnitude of the angular velocity.
* **Rotating Origin**: Defines the origin location of the rotation axis.
* **Rotating Axis**: Defines the direction vector of the rotation axis.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

#### Rotational velocity example
The Rotational Velocity is applied as shown in Figure below. 

![finite_element_analysis_welsim_dc_rotational_velocity](../../img/3_guide/ch3_guide_dc_rotvel_full.png "A Rotational Velocity condition applied with a velocity magnitude of 100.")


### Internal heat generation
The Internal Heat Generation condition determines the heat flow generated from the body. This body condition is available for all thermal analysis. 

#### Internal heat generation application
To apply Internal Heat Generation: 

1. On the menu or toolbar of the Thermal, click Internal Heat Generation button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Internal Heat Generation**.
2. Keep the All bodies Scoping Method, or choose the Geometry Selection and scope the geometric entities from Graphics window.
3. Define the coefficients of Heat Flow value.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Heat Flow**: Defines the magnitude of the volume heat generation.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

#### Internal heat generation example
The Internal Heat Generation is applied as shown in Figure below. 

<!-- ![finite_element_analysis_welsim_dc_rotational_velocity](../../img/3_guide/ch3_guide_dc_rotvel_full.png "A Rotational Velocity condition applied with a velocity magnitude of 100.") -->

### Point charge
The Point Charge body condition imposes a point charge source, a total charge concentrated at a specified center point. This body condition is available for the ElectroStatic, Eigenmode, and Driven analyses.

#### Body condition application
To apply Point Charge: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Point Charge**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the Center location and define the Total Charge value.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Center**: Vector field sets the origin point of the spherical charge (**(0, 0, 0)** - default).
* **Total Charge**: Scalar field sets the total charge on the sphere.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.

### Charge density
The Charge Density body condition imposes a spherical charge source, spreading a total charge over a sphere of specified radius centered at a specified point. This body condition is available for the ElectroStatic, Eigenmode, and Driven analyses.

#### Body condition application
To apply Charge Density: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Charge Density**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the Center location and the Radius, and define the Total Charge value.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Center**: Vector field sets the origin point of the spherical charge (**(0, 0, 0)** - default).
* **Radius**: Scalar field sets the radius of the sphere (**1.0** - default).
* **Total Charge**: Scalar field sets the total charge on the sphere.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.

### Polarization
The Polarization body condition imposes a polarization source distributed over a cylinder defined by a center point, a normal direction, a radius, and a height. This body condition is available for the ElectroStatic, Eigenmode, and Driven analyses.

#### Body condition application
To apply Polarization: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Polarization**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the cylinder Center, Normal, Radius, and Height, and define the polarization Magnitude.

#### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Center**: Vector field sets the origin point of the cylinder (**(0, 0, 0)** - default).
* **Normal**: Vector field sets the normal (axis) direction of the cylinder (**(0, 0, 1)** - default).
* **Radius**: Scalar field sets the radius of the cylinder (**1.0** - default).
* **Height**: Scalar field sets the height of the cylinder (**3.0** - default).
* **Magnitude**: Scalar field sets the magnitude of the polarization cylinder.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.

### Current pulse
The Current Pulse body condition imposes a time-varying current pulse excitation over a cylinder defined by a center point, a normal direction, a radius, and a height, with the pulse shape controlled by a pulse center time and a pulse width. This body condition is available for the Transient Full-Wave analysis.

#### Body condition application
To apply Current Pulse: 

1. Right-click the Study object in the tree and select **Impose conditions ...** > **Current Pulse**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the cylinder Center, Normal, Radius, and Height, define the Amplitude, and set the Pulse Center and Pulse Width of the time profile.

#### Properties view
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

### Free Stream Field
The Free Stream Field body condition defines the free stream flow properties on the bodies for Fluids analysis, for both the **Steady** and **Transient** analysis types. It is applied to all bodies by default.

#### Body condition application
To apply Free Stream Field: 

1. On the menu or toolbar of the **Fluids**, click **Free Stream Field** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Free Stream Field**.
2. Keep the **All Bodies** Scoping Method, or choose the **Geometry Selection** and scope the body entities from **Graphics** window.
3. Define the **Mach Number**, **Angle of Attack**, and **Side-Slip Angle** of the free stream flow.
4. Choose the **Initial Condition** option and the **Thermodynamics State** option, then define the free stream **Pressure**, **Temperature**, or **Reynolds Number** that appear for the chosen options.

#### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options **All Bodies** (default) and **Geometry Selection**. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Mach Number**: Mach number on the field (**0.1** - default).
* **Angle of Attack**: Angle of attack on the field (**0** - default).
* **Side-Slip Angle**: Side-slip angle on the field (**0** - default).
* **Initial Condition**: Drop-down field selects the initial option for the free stream field. Options are **Reynolds** (default) and **Thermodynamics**. The **Reynolds Number** property is shown only when this option is **Reynolds**.
* **Thermodynamics State**: Drop-down field selects the thermodynamic state used for the free stream field. Options are **Temperature** (default) and **Density**. The **Temperature** property is hidden when this option is **Density**.
* **Pressure**: Pressure imposed on the field.
* **Temperature**: Temperature imposed on the field.
* **Reynolds Number**: Reynolds number on the field (**1000** - default). This property is shown only when **Initial Condition** is set to **Reynolds**.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the body condition.
