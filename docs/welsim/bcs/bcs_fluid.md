# Fluid boundary conditions

This page documents the boundary and body conditions of the **Fluids (CFD)** analysis family (Steady, Transient). For general boundary condition concepts, see [Setting up boundary conditions](overview.md).

## Euler Wall
The Euler Wall boundary condition imposes an Euler (inviscid) wall condition on the selected boundary entities. This boundary condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types.

### Boundary condition application
To apply Euler Wall: 

1. On the menu or toolbar of the **Fluids**, click **Euler Wall** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Euler Wall**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window. The Euler Wall condition requires no additional values beyond the scoping.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Farfield
The Farfield boundary condition imposes a farfield condition on the selected boundary entities, typically used for the outer boundary of a fluid flow domain. This boundary condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types.

### Boundary condition application
To apply Farfield: 

1. On the menu or toolbar of the **Fluids**, click **Farfield** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Farfield**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window. The Farfield condition requires no additional values beyond the scoping; free stream flow properties are set with the [Free Stream Field](#free-stream-field) object.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Inlet
The Inlet boundary condition imposes inflow flow conditions on the selected boundary entities for Fluids analysis, for both the **Steady** and **Transient** analysis types.

### Boundary condition application
To apply Inlet: 

1. On the menu or toolbar of the **Fluids**, click **Inlet** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Inlet**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Set the inlet **Type**, then define the flow condition values that appear for the chosen type.

### Properties view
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


## Outlet
The Outlet boundary condition imposes outflow flow conditions on the selected boundary entities for Fluids analysis, for both the **Steady** and **Transient** analysis types.

### Boundary condition application
To apply Outlet: 

1. On the menu or toolbar of the **Fluids**, click **Outlet** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Outlet**.
2. Click the property of **Geometry Selection**, and scope the geometric entities from **Graphics** window.
3. Set the outlet **Type**, then define the corresponding value that appears for the chosen type.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Type**: Drop-down field defines the outlet flow condition. Options are **Pressure** (default), **Mass Flow**, and **Supersonic**.
* **Pressure**: Outlet pressure imposed on the selected boundaries (**0** - default). This property is shown only when **Type** is **Pressure**.
* **Mass Flow**: Mass flow imposed on the selected boundaries. This property is shown only when **Type** is **Mass Flow**. When **Type** is **Supersonic**, neither value property is shown.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Initial Velocity
The Initial Velocity condition sets the velocity components at the start of the analysis. This condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types, and for Structural analysis of the **Transient** analysis type.

### Boundary condition application
To apply Initial Velocity: 

1. On the menu or toolbar of the **FEM**, click **Initial Velocity** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Initial Velocity**.
2. Keep the **Geometry Selection** Scoping Method and scope the body entities from **Graphics** window, or choose **All Bodies**.
3. Define the velocity components on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options **Geometry Selection** (default) and **All Bodies**. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Velocity X**: Initial velocity at X direction (**0** - default).
* **Velocity Y**: Initial velocity at Y direction (**0** - default).
* **Velocity Z**: Initial velocity at Z direction (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

!!! note
    Only one Initial Velocity object is allowed per project. If it already exists, WELSIM shows a message and no new object is added. For Structural analyses, this condition is listed in the context menu only when the analysis type is **Transient**.


## Initial Acceleration
The Initial Acceleration condition sets the acceleration components at the start of the analysis. This condition is available for Fluids analysis and for Structural analysis of the **Transient** analysis type.

!!! note
    The **Impose conditions ...** context menu of a Fluids study does not list Initial Acceleration; add it from the **FEM** menu or toolbar. In a Structural study, the context menu lists it only when the analysis type is **Transient**.

### Boundary condition application
To apply Initial Acceleration: 

1. On the menu or toolbar of the **FEM**, click **Initial Acceleration** button. In a Structural study of the **Transient** analysis type, you can also right-click the **Study** object in the tree and select **Impose conditions ...** > **Initial Acceleration**.
2. Keep the **Geometry Selection** Scoping Method and scope the body entities from **Graphics** window, or choose **All Bodies**.
3. Define the acceleration components on X, Y, and Z directions.

### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options **Geometry Selection** (default) and **All Bodies**. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Acceleration X**: Initial acceleration at X direction (**0** - default).
* **Acceleration Y**: Initial acceleration at Y direction (**0** - default).
* **Acceleration Z**: Initial acceleration at Z direction (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.


## Initial Pressure
The Initial Pressure condition sets the pressure value at the start of the analysis. This condition is available for Fluids analysis, for both the **Steady** and **Transient** analysis types, and for Structural analysis of the **Transient** analysis type.

### Boundary condition application
To apply Initial Pressure: 

1. On the menu or toolbar of the **FEM**, click **Initial Pressure** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Initial Pressure**.
2. Keep the **Geometry Selection** Scoping Method and scope the body entities from **Graphics** window, or choose **All Bodies**.
3. Set the initial pressure value.

### Properties view
The available settings in the Properties View are described below. 

* **Scoping Method**: Drop-down field has options **Geometry Selection** (default) and **All Bodies**. 
* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Pressure**: Initial pressure (**0** - default).
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

!!! note
    For Structural analyses, this condition is listed in the context menu only when the analysis type is **Transient**.


## Free Stream Field
The Free Stream Field body condition defines the free stream flow properties on the bodies for Fluids analysis, for both the **Steady** and **Transient** analysis types. It is applied to all bodies by default.

### Body condition application
To apply Free Stream Field: 

1. On the menu or toolbar of the **Fluids**, click **Free Stream Field** button. Or, right-click the **Study** object in the tree and select **Impose conditions ...** > **Free Stream Field**.
2. Keep the **All Bodies** Scoping Method, or choose the **Geometry Selection** and scope the body entities from **Graphics** window.
3. Define the **Mach Number**, **Angle of Attack**, and **Side-Slip Angle** of the free stream flow.
4. Choose the **Initial Condition** option and the **Thermodynamics State** option, then define the free stream **Pressure**, **Temperature**, or **Reynolds Number** that appear for the chosen options.

### Properties view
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
