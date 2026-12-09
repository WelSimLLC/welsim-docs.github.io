# Structural boundary conditions

This page documents the boundary and body conditions of the **Structural** analysis family (Static, Transient, Modal, Spectrum Response). For general boundary condition concepts — adding conditions and the scoping method — see [Setting up boundary conditions](overview.md).

## Displacement
Displacement determines the spatial motion of one or more faces, edges, or vertices for their original location. This boundary condition is available for all structural analysis. 

### Boundary condition application
To apply **Displacement**: 

1. On the menu or toolbar of the **Structural**, click **Displacement** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Displacement**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Displacement** components on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Displacement vector**: Component field allows you to input displacement values on X, Y, and Z directions.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Displacement example
**Displacement** boundary condition is applied as shown in Figure below. 

![finite_element_analysis_welsim_bc_disp_full](../../img/3_guide/ch3_guide_bc_disp_full.png "A displacement boundary condition is applied in the Z direction. Other directions on the scoped surface are free to move.")



## Fixed support
Fixed Support is a special case of [Displacement](#displacement) boundary condition. It essentially sets the displacement to zero at the scoped geometries. This boundary condition is available for all structural analyses. It is listed as **Constraint** on the menu and toolbar. 

### Boundary condition application
To apply the Fixed Support: 

1. On the menu or toolbar of the **Structural**, click **Constraint** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Fixed Support**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Determine the constraint status on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Constraint status**: Component field allows you to set the constraints on X, Y, and Z directions.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Fixed support example
**Fixed support** boundary condition is applied as shown in Figure below. 

![finite_element_analysis_welsim_bc_fixed_support](../../img/3_guide/ch3_guide_bc_fixed_support.png "A Fixed Support boundary condition is applied in the X and Z directions. Y direction on the scoped surface is free to move.")



## Pressure
A pressure boundary condition imposes a constant normal pressure to one or more surfaces. A positive pressure acts into the surface, which compresses the scoped body. Similarly, a negative pressure pulling away from the scoped surface. This boundary condition is available for all structural analysis. 

### Boundary condition application
To apply **Pressure**: 

1. On the menu or toolbar of the **Structural**, click **Pressure** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Pressure**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Input the magnitude of normal pressure. A positive pressure acts into the surface, and a negative pressure pulls away from the surface.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Normal Pressure**: Scalar value field allows you to pressure. A positive value indicates a compression pressure, and negative value denotes a tensile pressure.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Pressure example
**Pressure** boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_pressure](../../img/3_guide/ch3_guide_bc_pressure.png "A Pressure boundary condition is applied on the scoped surface.")



## Force
A force boundary condition imposes a constant force to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all structural analysis. 

### Boundary condition application
To apply Force: 

1. On the menu or toolbar of the Structural, click Force button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Force**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Force components on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Force Vector**: Defines the Force component values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Force example
Force boundary condition is applied as shown in Figure below. 

![finite_element_analysis_welsim_bc_force](../../img/3_guide/ch3_guide_bc_force.png "A Force boundary condition is applied on the scoped surface.")



## Velocity
A velocity boundary condition imposes a constant velocity to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for transient structural analysis. 

### Boundary condition application
To apply Velocity: 

1. On the menu or toolbar of the **Structural**, click **Velocity** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Velocity**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Define the **Velocity** components on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Velocity Vector**: Defines the Velocity component values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Velocity example
Velocity boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_velocity](../../img/3_guide/ch3_guide_bc_velocity.png "A velocity boundary condition is applied on the scoped surface.")



## Acceleration
An acceleration boundary condition imposes a constant acceleration to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for transient structural analysis. 

### Boundary condition application
To apply Acceleration: 

1. On the menu or toolbar of the Structural, click Acceleration button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Acceleration**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Acceleration components on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Acceleration Vector**: Defines the Acceleration component values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Acceleration example
Acceleration boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_acceleration](../../img/3_guide/ch3_guide_bc_acceleration.png "A acceleration boundary condition is applied on the scoped surface.")



## Nodal Force
A nodal force boundary condition imposes force components in the X, Y, and Z directions on the nodes associated with the scoped geometry entities. This boundary condition is available for all structural analysis types.

### Boundary condition application
To apply **Nodal Force**: 

1. On the menu or toolbar of the **Structural**, click **Nodal Force** button.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Force X**, **Force Y**, and **Force Z** components.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Force X**: Force X imposed on the selected boundaries. A blank entry is treated as (**0**).
* **Force Y**: Force Y imposed on the selected boundaries. A blank entry is treated as (**0**).
* **Force Z**: Force Z imposed on the selected boundaries. A blank entry is treated as (**0**).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Spring
A spring boundary condition imposes a spring of the specified stiffness on the selected boundaries, tying their motion to the ground. This boundary condition is available for all structural analysis types.

### Boundary condition application
To apply **Spring**: 

1. On the menu of the **Structural**, click **Spring** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Spring**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Spring Constant**.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Spring Constant**: Spring constant imposed on the selected boundaries. The value is ramped from 0 to the entered stiffness while the load is applied.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Remote Displacement
A remote displacement boundary condition connects the scoped geometry to a remote point through a rigid connection, and imposes displacement and rotation components at that remote point. You can also add mass to the rigid body node at the remote point. This boundary condition is available for all structural analysis types.

### Boundary condition application
To apply **Remote Displacement**: 

1. On the menu or toolbar of the **Structural**, click **Remote Displacement** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Remote Displacement**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from Graphics window.
3. Define the **Displacement X**, **Displacement Y**, and **Displacement Z** components and the **Rotation X**, **Rotation Y**, and **Rotation Z** components; optionally set the **Mass** of the remote rigid body node.

### Properties view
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


## Earth gravity
The earth gravity condition defines gravitational effects on structure bodies. This body condition is available for all structural analysis.

### Body condition application
To apply Earth Gravity: 

1. On the menu or toolbar of the Structural, click Earth Gravity button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Earth Gravity**.
2. Keep the All bodies Scoping Method, or choose the Geometry Selection and scope the geometric entities from Graphics window.
3. Define the Earth Gravity magnitude on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options All Bodies and Geometry Selection. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Gravity**: Component field allows you to input gravity values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the body condition.

### Earth gravity example
The Earth Gravity body condition is applied as shown in Figure below.

![finite_element_analysis_welsim_dc_gravity](../../img/3_guide/ch3_guide_dc_gravity_full.png "An Earth Gravity condition is applied on all bodies.")



## Body force
The body force condition defines a linear force acting structure bodies. This body condition is available for all structural analysis. The contribution of body force to the governing equation can be seen at [Infinitesimal deformation linear elasticity static analysis](../theory/structures.md#infinitesimal-deformation-linear-elasticity-static-analysis).

### Body condition application
To apply Body Force: 

1. On the menu or toolbar of the Structural, click Body Force button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Body Force**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Body Force magnitude on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities.
* **Force Vector**: Component field allows you to input body force values on X, Y, and Z directions.
* **Suppressed**: Include (False - default) or exclude (True) the body condition.

### Body force example
The Body Force is applied as shown in Figure below. 

![finite_element_analysis_welsim_body_force](../../img/3_guide/ch3_guide_dc_bodyforce_full.png "A Body Force condition is applied in the X direction.")



## Rotational velocity
The Rotational Velocity condition determines the centrifugal force generated from a part spinning at a constant rate. This body condition is available for all structural analysis. 

### Body condition application
To apply Rotational Velocity: 

1. On the menu or toolbar of the Structural, click Rotational Velocity button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Rotational Velocity**.
2. Keep the All bodies Scoping Method, or choose the Geometry Selection and scope the geometric entities from Graphics window.
3. Define the coefficients of Angular Velocity, Rotating Axis.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Angular Velocity**: Defines the magnitude of the angular velocity.
* **Rotating Origin**: Defines the origin location of the rotation axis.
* **Rotating Axis**: Defines the direction vector of the rotation axis.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Rotational velocity example
The Rotational Velocity is applied as shown in Figure below. 

![finite_element_analysis_welsim_dc_rotational_velocity](../../img/3_guide/ch3_guide_dc_rotvel_full.png "A Rotational Velocity condition applied with a velocity magnitude of 100.")
