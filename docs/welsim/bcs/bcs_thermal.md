# Thermal boundary conditions

This page documents the boundary and body conditions of the **Thermal** analysis family (Steady-State, Transient). For general boundary condition concepts, see [Setting up boundary conditions](overview.md).

## Temperature
A temperature boundary condition imposes a constant temperature to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

### Boundary condition application
To apply Temperature: 

1. On the menu or toolbar of the Thermal, click Temperature button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Temperature**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Temperature scalar value.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Temperature**: Defines the Temperature value.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Temperature example
Temperature boundary condition is applied as shown in Figure below.



## Heat flux
A Heat Flux boundary condition imposes a constant flux to one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

### Boundary condition application
To apply Heat Flux: 

1. On the menu or toolbar of the Thermal, click Heat Flux button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Flux**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Heat Flux scalar value.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Heat Flux**: Defines the flux value. A positive flux acts into the boundary, and a negative heat flux acts away from the boundary.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Heat flux example
Heat Flux boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_heat_flux](../../img/3_guide/ch3_guide_bc_heat_flux_full.png "A heat flux boundary condition is applied on the scoped surface.")



## Heat convection
A heat convection boundary condition imposes a constant convection onto one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

### Boundary condition application
To apply Heat Convection: 

1. On the menu or toolbar of the Thermal, click Heat Convection button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Convection**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Convection Coefficient and Ambient Temperature scalar values.

### Properties view
The available settings in the Properties View are described below. 

* Geometry Selection: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* Convection Coefficient: Defines the convection value. A positive convection acts into the boundary, and a negative heat convection acts away from the boundary.
* Ambient Temperature: Defines the ambient temperature value for the convection condition. 
* Suppressed: Include (False - default) or exclude (True) the boundary condition.

### Heat convection example
Heat Convection boundary condition is applied in Figure below. 

![finite_element_analysis_welsim_bc_heat_convection](../../img/3_guide/ch3_guide_bc_heat_conv_full.png "A Heat Convection boundary condition is applied on the scoped surface.")



## Heat radiation
A heat radiation boundary condition imposes a constant radiation onto one or more entities, such as surfaces, edges, or vertices. This boundary condition is available for all thermal analysis. 

### Boundary condition application
To apply Heat Radiation: 

1. On the menu or toolbar of the Thermal, click Heat Radiation button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Radiation**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Define the Radiation Coefficient and Ambient Temperature scalar values.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Emissivity**: Defines the radiation coefficient value. 
* **Ambient Temperature**: Defines the ambient temperature value. 
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Heat radiation example
Heat Radiation boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_heat_radiation](../../img/3_guide/ch3_guide_bc_heat_radiation_full.png "A Heat Radiation boundary condition is applied on the scoped surface.")



## Initial temperature
An Initial Temperature condition defines the temperature state at the start of a transient thermal analysis. It is available for transient thermal analyses, and a project supports at most one Initial Temperature object.

### Boundary condition application
To apply Initial Temperature: 

1. On the Menu or Toolbar of the Thermal, click Initial Temperature button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Initial Temperature**.
2. Set the Initial Temperature value or use the default value.

### Properties view
The available settings in the Properties View are described below. 

* **Initial temperature**: Define initial temperature value.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Initial temperature example
Initial Temperature boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_initial_temp](../../img/3_guide/ch3_guide_initial_temp.png "An initial temperature condition is applied on the entire model.")

!!! note
    Inserting the Initial Temperature command requires the Physics Type and Analysis Type properties of the FEM Project object to be Thermal and Transient, respectively. The context-menu command disappears once the project already has an Initial Temperature object.



## Heat flow
### Boundary condition application
To apply Heat Flow: 

1. On the Menu or Toolbar of the Thermal, click Heat Flow button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Heat Flow**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.
3. Set the Heat Flow value.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Heat Flow**: Define the heat flow value.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Heat flow example
Heat Flow boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_heat_flow](../../img/3_guide/ch3_guide_bc_heat_flow.png "A heat flow condition is applied on the scoped boundary.")



## Perfectly insulated
### Boundary condition application
To apply Perfectly Insulated: 

1. On the Menu or Toolbar of the Thermal, click Perfectly Insulated button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Perfectly Insulated**.
2. Click the property of Geometry Selection, and scope the geometric entities from Graphics window.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the Face, Edge, or Vertex entities. The selected entities must be the same type.
* **Suppressed**: Include (False - default) or exclude (True) the boundary condition.

### Perfectly insulated example
Perfectly Insulated boundary condition is applied as shown in Figure below.

![finite_element_analysis_welsim_bc_perfectly_insulated](../../img/3_guide/ch3_guide_bc_insulated.png "A zero heat flow condition is applied on the scoped boundary.")



## Internal heat generation
The Internal Heat Generation condition determines the heat flow generated from the body. This body condition is available for all thermal analysis. 

### Internal heat generation application
To apply Internal Heat Generation: 

1. On the menu or toolbar of the Thermal, click Internal Heat Generation button. Or, right-click the Study object in the tree and select **Impose conditions ...** > **Internal Heat Generation**.
2. Keep the All bodies Scoping Method, or choose the Geometry Selection and scope the geometric entities from Graphics window.
3. Define the coefficients of Heat Flow value.

### Properties view
The available settings in the Properties View are described below. 

* **Geometry Selection**: Selection field allows you to select the body entities. This property is shown if the Scoping Method property is set to Geometry Selection.
* **Heat Flow**: Defines the magnitude of the volume heat generation.
* **Suppressed**: Include (**False** - default) or exclude (**True**) the boundary condition.

### Internal heat generation example
The Internal Heat Generation is applied as shown in Figure below. 

<!-- ![finite_element_analysis_welsim_dc_rotational_velocity](../../img/3_guide/ch3_guide_dc_rotvel_full.png "A Rotational Velocity condition applied with a velocity magnitude of 100.") -->
