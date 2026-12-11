# Objects reference

This reference provides a specification for the objects in the tree. 

## Adaptive Mesh Region
Adaptive Mesh Region defines a region whose mesh is refined adaptively during structural analyses.

### Tree dependencies

* Valid Parent Tree Object: [Study](#study).
* Valid Child Tree Objects: None.

### Insertion options

* Menu: **Fem > Adaptive Mesh Region**; also on the standard toolbar.
* Right-click on the Study (or Study Settings) object, and choose **Impose conditions ...**.
* Available for structural analyses and Elmer-solver projects.

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name (**Adaptive Mesh Region**) |
| Criterion | A drop-down field: **Angle**, **Thickness Error**, **Both**. The default is **Angle**. |
| Angle | A number field (angle units). The default is **30 degrees** (converted to current units). |
| Thickness | A number field (hidden in the Properties View by default). The default is **0.1**. |

## Answers
The Answers object, a member of class **Fem::FemSolution**, keeps all solver output settings and result-level objects for its [FEM project](#fem-project). Its display name in the tree is **Answers**.

![Answers object](../../img/3_guide/ch3_guide_obj_answers.png)

### Tree dependencies

* Valid Parent Tree Object: [FEM project](#fem-project)
* Valid Child Tree Objects: result-level objects such as deformation, stress, or electric potential results (see [results overview](../results/overview.md)), added from the result-level menu after a successful solve

### Insertion options

* Automatically created, together with Geometry, Mesh and Study, whenever a new [FEM project](#fem-project) is created.
* Right-click it and select **Solve** to run all objects in the project. The **FEM** menu also provides **Solve**, **Mesh && Solve** and **Mesh && Solve All**.
* The context menu also provides **Clear Solution**, **Reveal in Explorer**, **Evaluate All Results** and **Export All Results**.

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Output Time Log | A check-box field indicates whether to output time information to the solver log file at each time step. The default is **False**. |
| Output Iteration Log | A check-box field indicates whether to output log messages at each solver iteration. The default is **False**. |
| Output Frequency | An integer field sets how often, in steps, the solver writes time/iteration information when output logging is enabled. The default is **1**. |
| Output Visual Data | A check-box field to output a visual data file at each time step. It is only visible when the selected solver is **FrontISTR**. |
| Visual File Type | A drop-down field for the visual output file format: **Program Controlled**, **AVS**, **BMP**, **VTK**, **Complete AVS**, **Complete Reorder AVS**, **Separate Complete AVS**, **Complete MicroAVS**, **Binary Complete AVS**, **FEMAP Neutral**. It is only visible when the selected solver is **FrontISTR**. |
| Monitor Transient Results | A check-box field to output transient status information. It is only visible when the selected solver is **FrontISTR**. |
| Thickness Results | A check-box field to output thickness data to the result files. It is only visible when the selected solver is **OpenRadioss**. |
| FLD Results | A check-box field to output FLD failure data to the result files. It is only visible when the selected solver is **OpenRadioss**. |
| Handle Negative Volume | A check-box field: when an element volume becomes negative, automatically switch to the small-strain formulation and continue the solution instead of stopping the analysis. It is only visible when the selected solver is **OpenRadioss**. The default is **True**. |

Note: the old **Solver Method**, **Number of Iterations**, **Residual Threshold** and **Generate Result Files** fields no longer exist on this object. Solver selection and the linear-solver iteration/residual controls now live on [Study Settings](#study-settings).

## Body conditions
Body condition type objects enable you to impose the body condition onto the geometry bodies.

### Application objects
The body conditions available in a project depend on the **Physics Type** property of the [FEM Project](#fem-project) object:

* **Structural**: [Body Force](../bcs/bcs_structural.md#body-force), [Earth Gravity](../bcs/bcs_structural.md#earth-gravity), [Rotational Velocity](../bcs/bcs_structural.md#rotational-velocity), [Adaptive Mesh Region](#adaptive-mesh-region).
* **Thermal**: [Internal Heat Generation](../bcs/bcs_thermal.md#internal-heat-generation).
* **Electromagnetic**: [Point Charge](../bcs/bcs_electromagnetics.md#point-charge), [Charge Density](../bcs/bcs_electromagnetics.md#charge-density), [Polarization](../bcs/bcs_electromagnetics.md#polarization) (offered for electrostatic, eigenmode, and driven studies), and [Current Pulse](../bcs/bcs_electromagnetics.md#current-pulse) (offered for transient full-wave studies).

### Tree dependencies

* Valid Parent Tree Object: [Study](#study).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert body conditions:

* Click the item from the standard Toolbar.
* Click the item from the physics menu: **Structural**, **Thermal**, or **Electromagnetics**.
* Right click on the Study level objects, and choose **Impose conditions ...** and then the target object from the pop-up context menu.

!!! note
    The electromagnetic body-load commands **Point Charge**, **Charge Density**, and **Polarization** are not on the menu bar or toolbar; add them with **Impose conditions ...** in the study context menu for electrostatic, eigenmode, and driven studies.

### Object properties
The properties may vary for different body conditions. See the [Setting Up Boundary Conditions](../bcs/overview.md) section for more information about body conditions.

## Body Velocity
Body Velocity (molecular-dynamics module) imposes a velocity on selected bodies, optionally ramped.

### Tree dependencies

* Valid Parent Tree Object: MD Study object.
* Valid Child Tree Objects: None.

### Insertion options

* Menu: **MD > Body Velocity**; also on the MD toolbar.
* Right-click on the MD Study object, and choose **Impose conditions ...** > **Body Velocity**.
* Available only in MD projects.

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Defined By | A drop-down field: **Create**, **Set**, **Scale**, **Ramp**, **Zero**. The default is **Create**. |
| Velocity X / Y / Z | Number fields. The default is **0**. |
| Temperature | A number field. The default is **0**. |
| Incremental | A Boolean field. The default is **False**. |
| Loop Type | A drop-down field: **All**, **Local**, **Geometry**. The default is **All**. |
| Units Value | A drop-down field: **Box**, **Lattice**. The default is **Lattice**. |
| Ramp Component | A drop-down field: **Vx**, **Vy**, **Vz**. The default is **Vx**. |
| Ramp Axis | A drop-down field: **X**, **Y**, **Z**. The default is **X**. |
| Ramp Velocity Low / High | Number fields. The default is **0**. |

## Boolean geometry
Boolean objects store the result of combining two or more selected geometry objects (imported parts or built-in shapes). The supported operations are **Union**, **Intersection**, **Difference**, and **Fragments**; each is created from the Geometry menu or toolbar.

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
Select two or more geometry objects, then apply an operation from the **Geometry** menu (**Union**, **Intersection**, **Difference**, **Fragments**) or the Geometry toolbar. Each command requires at least two selected shape objects. The result is added under the Geometry Group. Right-click a Boolean result and choose **Revert Boolean** to undo the operation.

### Object properties
A Boolean result carries the common shape rows registered for all geometry objects (see [Part](#part)); no additional property rows are registered for the Boolean itself.

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Source | A read-only field indicates the shape is generated internally |

## Boundary conditions
Boundary condition type objects enable you to impose the boundary condition onto the geometry entities, such as faces, edges, and vertices.

### Application objects
The boundary conditions available in a project depend on the **Physics Type** property of the [FEM Project](#fem-project) object:

* **Structural**: [Displacement](../bcs/bcs_structural.md#displacement), [Fixed Support](../bcs/bcs_structural.md#fixed-support), [Force](../bcs/bcs_structural.md#force), [Pressure](../bcs/bcs_structural.md#pressure), [Nodal Force](../bcs/bcs_structural.md#nodal-force), [Spring](../bcs/bcs_structural.md#spring), [Remote Displacement](../bcs/bcs_structural.md#remote-displacement), and, for transient analyses, [Velocity](../bcs/bcs_structural.md#velocity) and [Acceleration](../bcs/bcs_structural.md#acceleration).
* **Thermal**: [Temperature](../bcs/bcs_thermal.md#temperature), [Heat Flux](../bcs/bcs_thermal.md#heat-flux), [Convection](../bcs/bcs_thermal.md#heat-convection), [Radiation](../bcs/bcs_thermal.md#heat-radiation), [Heat Flow](../bcs/bcs_thermal.md#heat-flow), [Perfectly Insulated](../bcs/bcs_thermal.md#perfectly-insulated).
* **Electromagnetic**: [Ground](../bcs/bcs_electromagnetics.md#ground), [Voltage](../bcs/bcs_electromagnetics.md#voltage), [Zero Charge](../bcs/bcs_electromagnetics.md#zero-charge), [Absorbing](../bcs/bcs_electromagnetics.md#absorbing), [Conductivity](../bcs/bcs_electromagnetics.md#conductivity), [Impedance](../bcs/bcs_electromagnetics.md#impedance), [Perfect Electric Conductor](../bcs/bcs_electromagnetics.md#pec), [Perfect Magnetic Conductor](../bcs/bcs_electromagnetics.md#pmc), [Surface Current](../bcs/bcs_electromagnetics.md#surface-current), [Insulating](../bcs/bcs_electromagnetics.md#insulating), [Magnetic Flux Density](../bcs/bcs_electromagnetics.md#magnetic-flux-density), [Lumped Port](#lumped-port), [Wave Port](#wave-port). The set offered in the context menu is further filtered by the analysis type; for example, Voltage, Impedance, and Conductivity appear for electrostatic, eigenmode, and driven studies, while Surface Current, Insulating, and Magnetic Flux Density appear for magnetostatic studies.
* **Fluids**: [Euler Wall](../bcs/bcs_fluid.md#euler-wall), [Farfield](../bcs/bcs_fluid.md#farfield), [Inlet](../bcs/bcs_fluid.md#inlet), [Outlet](../bcs/bcs_fluid.md#outlet), [Free Stream Field](../bcs/bcs_fluid.md#free-stream-field).

Initial conditions: [Initial Temperature](../bcs/bcs_thermal.md#initial-temperature), [Initial Velocity](../bcs/bcs_fluid.md#initial-velocity), [Initial Acceleration](../bcs/bcs_fluid.md#initial-acceleration), [Initial Pressure](../bcs/bcs_fluid.md#initial-pressure).

### Tree dependencies

* Valid Parent Tree Object: [Study](#study).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a boundary condition:

* Click the item from the standard Toolbar.
* Click the item from the physics menu: **Structural**, **Thermal**, **Electromagnetics**, or **Fluids**.
* Right click on the Study level objects, and choose **Impose conditions ...** and then the target object from the pop-up context menu. The menu contents are filtered by the active physics and analysis type.

!!! note
    The Fixed Support object is listed as **Constraint** on the menu and toolbar. Velocity and Acceleration appear only for transient structural analyses, and the fluid initial conditions appear only when the analysis type makes them applicable.

### Object properties
The properties may vary for different boundary conditions. See the [Setting up Boundary Conditions](../bcs/overview.md) section for more information about boundary conditions. Per-object property detail for electromagnetic ports lives in the [Lumped Port](#lumped-port) and [Wave Port](#wave-port) sections of this page.

## Box
The Box object defines a shape that is generated by the built-in modeler. An example of Box object and properties are illustrated in Figure below.

![finite_element_analysis_welsim_obj_box_prop](../../img/3_guide/ch3_guide_obj_box_prop.png "An example of Box object and properties.")

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
Appears when you create a box shape. You can use any of the following methods to insert a Box:

* Click the **Add Box** item from the Geometry toolbar.
* Click the **Add Box** item from the Geometry menu.
* Right click on the Geometry level objects, and choose the **Add Box** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Length | A vector component field to determine the length, width, and height of the box. The default vector is **(10, 10, 10)** |
| Structure Type | A drop-down field to define the geometry type (see [Part](#part)) |
| Material | A drop-down field to assign the material for the selected part. The available material candidates are defined in the [Material Project](#material-project) |
| Source | A read-only field indicates the shape is generated internally |

The previous **Origin** row is no longer registered; the read-only **Spatial Parameters** row shows the location of the geometry, and editing the box vertices in the 3D view moves it.

## Circle
The Circle object defines a circular edge generated by the built-in modeler. It is typically used as the path for mesh sizing, beams, or sweep-type definitions.

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Circle:

* Click the **Add Circle** item from the Geometry toolbar.
* Click the **Add Circle** item from the Geometry menu.
* Right click on the Geometry level objects, and choose the **Add Circle** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Radius | A field to determine the radius of the circle. The default value is **2** |
| Angle 1 | A field to determine the start angle of the circle. The default value is **0** |
| Angle 2 | A field to determine the end angle of the circle. The default value is **360** |
| Structure Type | A drop-down field to define the geometry type (see [Part](#part)) |
| Material | A drop-down field to assign the material. The available material candidates are defined in the [Material Project](#material-project) |
| Source | A read-only field indicates the shape is generated internally |

## Comment
The Comment object attaches a rich-text note to another object of the project. The note is part of the project file, travels with it, and is meant to document model decisions (load assumptions, idealizations, open follow-up items) right where they apply.

### Tree dependencies

* Valid Parent Tree Object: any object of the project, except a [Comment](#comment) or [Commands](#commands) object (mount nodes do not host mount nodes).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Comment:

* Click the **Insert Comment** item from the Definition menu.
* Right click on an object in the tree, and choose **Insert Comment** from the pop-up context menu.

Both entries require an object selected in the tree, and are unavailable while a Comment or Commands node is selected. The inserted Comment becomes a child of the selected host object.

### Editing comments
While a Comment object is selected, the **Comments** dock opens as a tab of the Output view and shows the note in a rich-text editor: fonts, colors, lists, hyperlinks and images. Leaving the node writes the edits back to the object and hides the dock; the dock reappears whenever a Comment node is selected again.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Author | A rich-text field holding the note body, including embedded images. The field may stay blank; a blank note is valid and leaves the object state **Valid** |

At most **9** comments can be attached to one object.

## Commands
The Commands object attaches a plain-text command script written for one of the supported third-party solvers to another object. Like a [Comment](#comment) it documents the model, but its body is a solver script kept verbatim in the project file. The editor assists writing it with a syntax kit that follows the **Target** solver property. See [External solvers](../external_solvers.md) for the solver integrations themselves.

### Tree dependencies

* Valid Parent Tree Object: any object of the project, except a [Comment](#comment) or [Commands](#commands) object (mount nodes do not host mount nodes).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Commands object:

* Click the **Insert Commands** item from the Definition menu.
* Right click on an object in the tree, and choose **Insert Commands** from the pop-up context menu.

Both entries require an object selected in the tree, and are unavailable while a Comment or Commands node is selected. The inserted node becomes a child of the selected host object.

### Editing commands
While a Commands object is selected, the **Commands** window opens as a tab in the central document area - the same area that hosts the FEM Project editor - and shows the body in a plain-text editor: no rich text. Keyboard focus moves to the editor, so typing can start immediately. The window is closed by its tab close button or by leaving the node; the window that was active before (typically the 3D rendering view) is then restored to its previous state and no other window changes its size. The selected **Target** solver drives the editor:

* **Syntax highlighting** of keywords, comments, numbers and strings per solver. Palace decks are highlighted as JSON and openEMS decks as XML; SU2- and OpenFOAM-style `key = value` lines highlight the left-hand key.
* **Keyword completion** while typing; press **Ctrl+Space** to list all keywords of the target. OpenFOAM, JSON and XML targets complete case-sensitively, the others case-insensitively.
* **Hover tooltips** describing a known keyword.
* A live **structural check** (block pairing, `key = value` shape, JSON/XML well-formedness): the first issue - errors before warnings - is reported as `Line N: ...` on the status strip and its line is marked in the editor.

The script is stored verbatim for documentation and manual reuse; WELSIM does not execute it automatically.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Target | A drop-down field selecting the solver whose syntax kit drives the editor: **FrontISTR**, **Radioss**, **CalculiX**, **Elmer**, **Su2**, **OpenFOAM**, **palace**, **openEMS**, **mufem**, **LAMMPS**. The default is **FrontISTR** |
| Commands | A plain-text field holding the script body, stored verbatim. The field may stay blank; a blank script is valid and leaves the object state **Valid** |

At most **9** Commands objects can be attached to one object.

## Connections
The Connections object is a group-type object that contains the contact pairs detected or defined between parts. The only child object type it holds is [Contact Pair](#contact-pair). See [Setting connections](connections.md) for how contact pairs are detected and solved.

### Tree dependencies

* Valid Parent Tree Object: [FEM Project](#fem-project).
* Valid Child Tree Objects: [Contact Pair](#contact-pair).

### Insertion options
You can use any of the following methods to insert a Connections group:

* Click the **Connections** item from the standard Toolbar.
* Click the **Connections** item from the FEM Menu.
* Right click in the tree, and choose **Connections** from the pop-up context menu.

Only one Connections group exists per FEM project. The group is created automatically when you add a contact pair object (**Add Contact**) while no group exists yet.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Contact Detection Distance | A number field determines the distance used by the **Search Contacts** operation. The default is **1e-3** |
| Contact Detection Angle | A number field determines the angle used by the **Search Contacts** operation. The default is **35** |
| Contact Detection Group By | A drop-down enumeration field groups detected surface pairs into contact pairs. The options are **By Parts** and **By Surface Pairs**. The default is **By Parts** |

## Contact pair
The Contact Pair object defines a contact relationship between the master and target geometry of parts, or a self-contact on a set of bodies. The [Connections](#connections) group holds all contact pairs of the project. Contact detection, grouping, and solver handling are described in [Setting connections](connections.md).

Master and target selections are previewed with distinct colors in the graphics window (the two sides are internally labeled **Master Side** and **Slave Side**). The scoping geometry and the set of available properties depend on the selected **Contact Type**.

### Tree dependencies

* Valid Parent Tree Object: [Connections](#connections).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert contact pairs:

* Click the **Add Contact** item from the standard Toolbar.
* Click the **Add Contact** item from the FEM Menu.
* Right click on the Connections or Contact Pair level objects, and select **Add Contact** from the pop-up context menu.
* Right click on the Connections or Contact Pair level objects and select **Search Contacts** to detect contacting face pairs on the meshed model and add contact objects automatically.
* Right click on a Contact Pair object and select **Switch Target/Master Contacts** to swap the master and target selections.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | A Boolean field to include (**False** - Default) or exclude (**True**) the object in the analysis |
| Master Geometry | A Geometry Selection field to scope geometry entities, such as faces, edges, and vertices. Shown for **Bonded**, **Frictionless**, and **Frictional** contact type |
| Target Geometry | A Geometry Selection field to scope geometry entities, such as faces, edges, and vertices. Shown for **Bonded**, **Frictionless**, and **Frictional** contact type |
| Body Geometry | A Geometry Selection field to scope bodies (volumes) for self contact. Only shown for **Self** contact type |
| Contact Type | A drop-down enumeration field to select a type from four options: **Bonded**, **Frictionless**, **Frictional**, and **Self**. The default is **Bonded** |
| Friction Coefficient | A number field to determine the friction coefficient. The default is **0.1**. This property is only available for **Frictional** or **Self** contact type |
| Formulation | A drop-down enumeration field to select a contact formulation from three options: **Lagrange**, **Augmented Lagrange**, and **Penalty**. The default is **Lagrange**. This property is only available for **Frictionless**, **Frictional**, or **Self** contact type |
| Finite Sliding | A Boolean field to turn on (**True**) or off (**False** - default) the finite sliding algorithm. This property is only available for **Frictionless**, **Frictional**, or **Self** contact type |
| Normal Direction Tolerance | A number field to determine the distance tolerance in the normal direction. The default value is **1e-5** |
| Tangential Direction Tolerance | A number field to determine the distance tolerance in the tangential direction. The default value is **1e-3** |
| Normal Direction Penalty | A number field to determine the penalty value in the normal direction. The default value is **1e3** |
| Tangential Direction Penalty | A number field to determine the penalty value in the tangential direction. The default value is **1e3** |

The tolerance and penalty fields appear only for the contact types whose formulation uses them. See [Supported contact types](connections.md#supported-contact-types) and [Contact settings](connections.md#contact-settings) for solver-specific behavior.

## Coordinate system
The Coordinate System object defines a local coordinate system that can be used to scope and orient definitions. Its origin and axes are derived from the selected scoping method.

### Tree dependencies

* Valid Parent Tree Object: [Coordinate Systems Group](#coordinate-systems-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Coordinate System:

* Click the **Add Coordinate System** item from the FEM toolbar (the Coordinate Systems group is created automatically if it does not exist yet).
* Right click on the Coordinate Systems level object, and choose the **Add Coordinate System** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the coordinate system from the analysis |
| Type | A drop-down field to define the coordinate system type. The options are **Cartesian** and **Cylindrical**. The default is **Cartesian** |
| Defined By | A drop-down field to select the scoping method. The options are **Geometry Selection**, **Named Selection**, and **Global Coordinates**. The default is **Geometry Selection** |
| Geometry | A selection field to pick the faces, edges, or vertices that define the coordinate system origin |
| Origin X / Origin Y / Origin Z | Read-only fields denote the computed origin location. The default is **0** |
| X Axis Data / Y Axis Data / Z Axis Data | Read-only vector fields denote the computed axis directions |
| Principal Axis: Axis | A drop-down field to set a principal axis. The options are **X**, **Y**, and **Z**. The default is **X** |
| Principal Axis: Defined By | A drop-down field to define the principal axis. The options are **Geometry Selection**, **Global X Axis**, **Global Y Axis**, **Global Z Axis**, and **Fixed Vector**. The default is **Global X Axis** |
| Principal Axis: Geometry | A selection field, shown when the principal axis is defined by **Geometry Selection** |
| Orientation About Principal Axis: Axis | A drop-down field to set the orientation axis. The options are **X**, **Y**, and **Z**. The default is **Y** |
| Orientation About Principal Axis: Defined By | A drop-down field to define the orientation. The options are **Default**, **Geometry Selection**, **Global X Axis**, **Global Y Axis**, **Global Z Axis**, and **Fixed Vector**. The default is **Default** |
| Orientation About Principal Axis: Geometry | A selection field, shown when the orientation is defined by **Geometry Selection** |
| Base Configuration | A read-only field denotes the base configuration type. The value is **Absolute** |
| Transformed Configuration | A read-only vector field denotes the configuration of transformation |

## Coordinate systems group
The Coordinate Systems group object contains the local coordinate systems of the FEM project.

### Tree dependencies

* Valid Parent Tree Object: [FEM Project](#fem-project).
* Valid Child Tree Objects: [Coordinate System](#coordinate-system).

### Insertion options
Click the **Coordinate Systems** item from the FEM menu. Only one Coordinate Systems group can exist in a FEM project. The group is no longer created automatically with a new FEM project; insert it when a local coordinate system is needed (the **Add Coordinate System** command creates the group on demand).

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |

## Cross section
A Cross Section object defines a parametric cross section for beam and truss line bodies. The cross section type and dimensions are edited in the cross-section editor window, and the resulting section is referenced by line bodies through the **Cross Section** property of the Part object.

### Tree dependencies

* Valid Parent Tree Object: [Cross section project](#cross-section-project).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a cross section:

* Click the **Add Cross Section** item from the Definition menu.
* Click the **Add Cross Section** item from the Definition toolbar.
* Right click on a Cross Section object or on the Cross Sections project node, and choose **Add Cross Section** from the pop-up context menu.
* If no cross section project exists yet, one is created automatically when you add the first cross section.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | A Boolean field to include (**False** - Default) or exclude (**True**) the object in the analysis |
| Beam Type | A read-only field displaying the selected beam cross section type: **I Beam**, **Hollow Rectangle**, **Rectangle**, **C Beam**, **T Beam**, **Hollow Circle**, **Round Bar**, or **Angle**. The default is **I Beam** |

### Cross section editor
Double click the object (or right click it and choose **Edit**) to open the cross-section editor window. In the editor you pick the cross section type and enter its dimensions; the object updates its **Beam Type** row and its tree icon state automatically, and the icon turns to an error state while the dimension inputs are invalid. To use a cross section, set the **Cross Section** property of a line body Part; the drop-down lists all cross section objects defined in the Cross Sections project, and this property is shown when the Part **Structure Type** is a beam or truss type.

## Cross section project
The Cross Sections project is an independent top-level project node in the Project Explorer that holds all Cross Section objects.

### Tree dependencies

* Valid Parent Tree Object: None (independent project node).
* Valid Child Tree Objects: [Cross section](#cross-section).

### Insertion options
You can use any of the following methods:

* Click the **New Cross Section Project** item from the Definition menu. Only one cross section project is allowed per session; a warning appears if one already exists.
* Appears by default the first time you insert a cross section while no cross section project exists.

Right click the project node for the **Add Cross Section** and **Close Project** commands.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |

## Cylinder
The Cylinder object defines a shape that is generated by the built-in modeler. An example of Cylinder object and properties are illustrated in Figure below.

![finite_element_analysis_welsim_obj_cylinder_prop](../../img/3_guide/ch3_guide_obj_cylinder_prop.png "An example of Cylinder object and properties.")

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
Appears when you create a cylinder shape. You can use any of the following methods to insert a Cylinder:

* Click the **Add Cylinder** item from the Geometry toolbar.
* Click the **Add Cylinder** item from the Geometry menu.
* Right click on the Geometry level objects, and choose the **Add Cylinder** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Normal | A vector component field to determine the normal direction of the cylinder base. The default vector is **(0, 0, 1)** |
| Radius | A field to determine the radius of the cylinder. The default value is **5** |
| Height | A field to determine the height of the cylinder. The default value is **30** |
| Angle | A field to determine the sweep angle of the cylinder. The default value is **360** |
| Structure Type | A drop-down field to define the geometry type (see [Part](#part)) |
| Material | A drop-down field to assign the material for the selected part. The available material candidates are defined in the [Material Project](#material-project) |
| Source | A read-only field indicates the shape is generated internally |

## Ensemble
Ensemble (molecular-dynamics module) sets the statistical ensemble (NVT/NPT/NPH/NVE) and its temperature/pressure control parameters.

### Tree dependencies

* Valid Parent Tree Object: MD Study object.
* Valid Child Tree Objects: None.

### Insertion options

* Menu: **MD > Ensemble**; also on the MD toolbar.
* Right-click on the MD Study object, and choose **Impose conditions ...** > **Ensemble**.

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Ensemble Type | A drop-down field: **Canonical (NVT)**, **Isothermal-Isobaric (NPT)**, **Isenthalpic (NPH)**, **Microcanonical (NVE)**. The default is **Canonical (NVT)**. |
| NVE Condition | A drop-down field of NVE constraint options. The default is **None**. |
| Enable Temperature | A Boolean field. The default is **False**. |
| Start Temperature / End Temperature / Temperature Damping | Number fields. The default is **1**. |
| External Pressure Type | A drop-down field: **None**, **Isotropic**, **Anisotropic**, **Triclinic**. The default is **None**. |
| Start Pressure / End Pressure / Pressure Damping | Number fields. The default is **1**. |

## Face meshing
The Face Meshing object overrides the mesher's element size on a face of the scoped geometry. It is useful when only certain faces need a local size change while the rest of the mesh follows the global and sizing settings.

### Tree dependencies

* Valid Parent Tree Object: [Mesh Group](#mesh-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert Face Meshing:

* Click the **Face Meshing** item from the **Mesh** menu or the **FEM** menu.
* Click the **Face Meshing** item from the **FEM** toolbar.
* Right click on the Mesh level objects, and choose **Insert Mesh Object > Face Meshing** command from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the object from the analysis |
| Scoping Method | A drop-down field to select how the geometry is scoped: **Geometry Selection** (default) or **Named Selection** |
| Geometry | A geometry selection field to scope the geometry entities. This property is shown only when **Scoping Method** is **Geometry Selection** |

## FEM project
A FEM project object, a member of class **Fem::ProjectFem**, represents one complete and independent FEA/CFD analysis. FEM projects are the top-level nodes of the WELSIM tree: any number of them can coexist in the same session, and each owns its geometry, mesh, study and answers. A Material project can be shared across all FEM projects in the session.

![FEM project object](../../img/3_guide/ch3_guide_obj_fem_project.png)

### Tree dependencies

* Valid Parent Tree Object: None, this object is a top-level tree node of its own project
* Valid Child Tree Objects: [Geometry group](#geometry-group), [Mesh group](#mesh-group), [Connections](#connections), [Study](#study) and [Answers](#answers). Coordinate systems and named selections can also be added under the project.

### Insertion options

* Choose **File > New FEA/CFD project**. A default child tree (Geometry, Mesh, Study, Study Settings and Answers) is created automatically inside the new project.
* Multiple FEM projects are allowed; each new project is named **FEM Project** with a unique suffix.

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Dimension | A drop-down field sets the spatial dimension of the project: **Cartesian 1D**, **Cartesian 2D**, **Cartesian 3D**, **Polar 2D**, **Polar 3D**, **Cylindric**, **Cylindric Symmetric**, **Axisymmetric**. The default is **Cartesian 3D**. |
| Physics Type | A drop-down field sets the physics discipline of the project: **Structural**, **Thermal**, **Electromagnetics**, **Fluids**. The default is **Structural**. Changing it resets the Analysis Type field to the first type valid for the new physics and re-validates all objects in the project. |
| Analysis Type | A drop-down field whose options depend on the Physics Type. Structural: **Static**, **Transient**, **Modal**, **Spectrum Response**. Thermal: **Steady-State**, **Transient**. Electromagnetics: **ElectroStatic**, **MagnetoStatic**, **Eigenmode**, **Driven**, **Transient Full-Wave**. Fluids: **Steady**, **Transient**. The default is the first option for the selected physics. Changing it re-validates all objects and may change which properties and result objects are available. |
| Explicit | A drop-down field that selects the explicit solver for transient problems. It is hidden by default and only appears when Physics Type is **Structural** and Analysis Type is **Transient**. |
| Ambient Temperature | A quantity field holding the project ambient temperature reference (default 22.3 degrees in the current temperature unit). This field is hidden by default; convection boundary conditions carry their own ambient temperature. |

Note: the old **Numerical Method** property no longer exists on the project object.

## Geometry group
Geometry Group object contains the geometries in the form of a part or assembly. All imported and created geometries are included in this group-level object as shown in Figure below.

![finite_element_analysis_welsim_obj_geometry_group](../../img/3_guide/ch3_guide_obj_geom_group.png "The Geometry Group object contains parts in the tree.")

### Tree dependencies

* Valid Parent Tree Object: [FEM Project](#fem-project).
* Valid Child Tree Objects: [Part](#part), [Box](#box), [Cylinder](#cylinder), [Sphere](#sphere), [Plate](#plate), [Circle](#circle), [Line](#line), [Surface mesh](#surface-mesh), and Boolean results.

### Insertion options
Appears by default when you create a new FEM project. Right click on this object to access the **Import...**, **Export...**, primitive creation, and geometry show/hide commands from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |

## Line
The Line object defines a shape that is generated by the built-in modeler. An example of Line object and properties are illustrated in Figure below.

![finite_element_analysis_welsim_obj_line](../../img/3_guide/ch3_guide_obj_line_prop.png "An example of a Line object and properties.")

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
Appears when you create a line shape. You can use any of the following methods to insert a Line:

* Click the **Add Line** item from the Geometry toolbar.
* Click the **Add Line** item from the Geometry menu.
* Right click on the Geometry level objects, and choose the **Add Line** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Start Point | A vector component field to determine the start point of the line. The default vector is **(0, 0, 0)** |
| End Point | A vector component field to determine the end point of the line. The default vector is **(10, 10, 0)** |
| Structure Type | A drop-down field to define the geometry type (see [Part](#part)) |
| Material | A drop-down field to assign the material for the selected part. The available material candidates are defined in the [Material Project](#material-project) |
| Source | A read-only field indicates the shape is generated internally |

## Lumped Port
A Lumped Port object assigns a concentrated port (terminal) to a boundary for Eigenmode and Driven electromagnetic analyses. It carries a port impedance and an excitation flag.

### Tree dependencies

* Valid Parent Tree Object: [Study](#study).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Lumped Port:

* Click the **Lumped Port** item from the Electromagnetics menu.
* Click the **Lumped Port** item from the Electromagnetics toolbar.
* Right click on the Study level objects, and choose **Impose conditions ...** > **Lumped Port**.

!!! note
    The command is applicable when the Physics Type property of the FEM Project object is Electromagnetics and the Analysis Type is Electrostatic, Eigenmode, or Driven.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Scoping Method | A drop-down field to select how the port boundary is scoped. The default is **Geometry Selection** |
| Geometry | A selector field to pick the faces receiving the port |
| Direction | A drop-down field for the port polarization direction: **+X**, **+Y**, **+Z**, **+R**, **-X**, **-Y**, **-Z**, **-R**. The default is **+X** |
| Defined By | A drop-down field to define the port impedance by **Circuit** or **Surface**. The default is **Circuit** |
| R | A number field for the series resistance used when Defined By is **Circuit**. The default is **0** |
| L | A number field for the series inductance used when Defined By is **Circuit**. The default is **0** |
| C | A number field for the series capacitance used when Defined By is **Circuit**. The default is **0** |
| Rs | A number field for the surface resistance used when Defined By is **Surface**. The default is **0** |
| Ls | A number field for the surface inductance used when Defined By is **Surface**. The default is **0** |
| Cs | A number field for the surface capacitance used when Defined By is **Surface**. The default is **0** |
| Excitation | A Boolean field that marks this port as the driven excitation. The default is **False**

## Material
A Material object defines a material as a collection of material properties. You can define multiple material objects in the WELSIM application. An example of a Material object and its property definition is shown in Figure below.

![finite_element_analysis_welsim_obj_mat](../../img/3_guide/ch3_guide_obj_mat.png "An example of a Material object and its property definition.")

### Tree dependencies

* Valid Parent Tree Object: [Material project](#material-project).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert material:

* Click the **Add Material** item from the Definition menu.
* Click the **Add Material** item from the Definition toolbar.
* Right click on a Material object or on the Materials project node, and choose **Add Material** from the pop-up context menu.
* If no material project exists yet, one is created automatically when you add a material.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | A Boolean field to include (**False** - Default) or exclude (**True**) the object in the analysis |
| Material Color | A read-only output field showing the color associated with the material |

### Material editor
The old spreadsheet-based editor is replaced by a built-in Material editor window. Double click the Material object, or right click it and choose **Edit**, to open it. The material property rows are not fixed fields: they are database-driven and built at runtime from the properties attached to the material.

* The left side of the editor has two tabs: **Library** and **Build**.
* The **Library** tab is the built-in material database, grouped into Elastic Materials, Nonlinear Materials, Hyperelastic Materials, Thermal Materials, Electromagnetic Materials, Core Loss Materials, Fluid Materials, and Atoms. Double click a preset to copy its data into the current material.
* The **Build** tab lists every available material property, grouped into Basic, Linear Elastic, Test Data, Hyperelastic, Plasticity, Creep, Visco-elastic, Life and Fatigue, Equations of State, Failure, Thermal, Electromagnetics, and Fluid. Checking an item adds the corresponding property to the material; unchecking removes it. Mutually exclusive properties are rejected automatically.
* The property catalog and the material library are provided by the built-in material kernel (the material manager registers all property classes through a property factory at start-up; the catalog enumerates roughly one hundred property types, with implementations for density, linear elasticity, plasticity, hyperelasticity, thermal, electromagnetic, fluid, failure, life, equations of state, and more).
* The **Material Properties** view on the right is assembled dynamically from the attached properties, so each material shows exactly the rows you have selected for it.
* Each property value can be a single scalar, an integer, an enumeration, or a table. Switching a property between a scalar and a table turns it into a temperature-dependent definition; table cells are edited in the built-in table view.
* Hyperelastic materials support curve-fitting properties that take Uniaxial, Biaxial, Shear, Volumetric, and P-B test data as sub-parameters.
* The tree icon of the object reflects the validation state of the entered property data.
* Use the **Import materials** and **Export Materials** items of the Definition menu to exchange materials as **\.wsmat** or **.xml** files, or export them to Radioss (**.rad**), Abaqus (**.inp**), and FrontISTR (**.cnt**) material files.

Geometry objects reference these materials through the **Material** property of the Part object; the drop-down lists all material objects defined in the Materials project, and the row is shown for solid, shell, and beam structural types.

## Material project
The Material project is an independent top-level project node in the Project Explorer. It holds all material definition objects.

### Tree dependencies

* Valid Parent Tree Object: None (independent project node).
* Valid Child Tree Objects: [Material](#material).

### Insertion options
Appears by default when you create a new FEM project, pre-loaded with the **Structural Steel**, **Water**, and **Air** materials. You can also click the **New Material Project** item from the Definition menu (pre-loaded with **Structural Steel** and **Air**); only one material project is allowed per session, and a warning appears if one already exists.

Right click the project node for the **Add Material**, **Import**, and **Export** commands.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |

## Mesh group
The Mesh Group object manages all meshing operations of the project. It holds the global mesher settings, the mesh quality/defeaturing controls, and the statistics of the generated mesh, and it parents all mesh control objects such as Mesh Settings, Mesh Method, Mesh Sizing, Mesh Inflation, Mesh Refinement, and Face Meshing. An example of Mesh Group object and properties is shown in Figure below.

![finite_element_analysis_welsim_obj_mesh_group](../../img/3_guide/ch3_guide_obj_mesh_group.png "An example of Mesh Group object and properties.")

### Tree dependencies
* Valid Parent Tree Object: [FEM Project](#fem-project).
* Valid Child Tree Objects: [Mesh Settings](#mesh-settings), [Mesh Object](#mesh-object), [Mesh Method](#mesh-method), [Mesh Sizing](#mesh-sizing), [Mesh Inflation](#mesh-inflation), [Mesh Refinement](#mesh-refinement), and [Face Meshing](#face-meshing).

### Insertion options
Appears by default when you create a new FEM project.

Right click the Mesh Group object to run meshing operations, such as **Generate Mesh**, **Update Mesh**, **Clear Generated Data**, **Check Mesh**, and mesh/particle export commands from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Physics Preference | A drop-down field to select the physics family the mesher should target: **Mechanical** (default), **CFD**, or **Electromagnetics** |
| Quadratic | A Boolean field to generate linear elements (**False** - default) or quadratic elements (**True**) |
| Maximum Size | A number field to set the global maximum element size for the project. The default value is **1** |
| Check Mesh Quality | A Boolean field (**True** - default) to run mesh quality checks after the mesh is generated |
| Mesher | A drop-down field to select the meshing program: **Program Controlled** (default), **Standard**, or **Netgen** |
| Mesh Defeaturing | A Boolean field (**True** - default) to defeature small geometry details during meshing |
| Defeaturing Size | A number field to set the defeaturing size. The default value is **1**. This property is shown only when **Mesh Defeaturing** is **True** |
| Bounding Box Diagonal | A read-only field that reports the diagonal length of the model bounding box after mesh operations |
| Average Surface Area | A read-only field that reports the average surface area of the mesh after mesh operations |
| Minimum Edge Length | A read-only field that reports the minimum edge length of the mesh after mesh operations |
| Angle Tolerance for Overlapped Facets | A number field to set the angle tolerance used to detect overlapped facets. The default value is **0.1** |
| Nodes | A read-only output field to show the number of generated nodes. The value is automatically updated as the mesh is completed |
| Elements | A read-only output field to show the number of generated elements. The value is automatically updated as the mesh is completed |
| Particles | A read-only output field to show the number of generated particles. The value is automatically updated as the mesh is completed |

## Mesh inflation
The Mesh Inflation object generates boundary-layer (inflation) layers on the scoped geometry, which is important for accurately resolving steep gradients near walls and surfaces. An example of the Inflation object appears as the **Inflation** child under the Mesh group.

### Tree dependencies

* Valid Parent Tree Object: [Mesh Group](#mesh-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert Mesh Inflation:

* Click the **Inflation** item from the **Mesh** menu or the **FEM** menu.
* Click the **Inflation** item from the **FEM** toolbar.
* Right click on the Mesh level objects, and choose **Insert Mesh Object > Inflation** command from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the object from the analysis |
| Scoping Method | A drop-down field to select how the geometry is scoped: **Geometry Selection** (default) or **Named Selection** |
| Geometry | A geometry selection field to scope the geometry entities. This property is shown only when **Scoping Method** is **Geometry Selection** |
| Inflation Option | A drop-down field to determine how the inflation is specified: **Total Thickness**, **First Layer Thickness**, or **Smooth Transition**. The default is **Smooth Transition** |
| First Layer Height | A number field to set the height of the first inflation layer. The default value is **0.1**. This property is shown only when **Inflation Option** is **First Layer Thickness** |
| Number of Layers | A number field to set the number of inflation layers. The default value is **5**. This property is shown when **Inflation Option** is **Total Thickness**, **First Layer Thickness**, or **Smooth Transition** |
| Growth Rate | A number field to set the growth rate between consecutive inflation layers. The default value is **1.2**. This property is shown when **Inflation Option** is **Total Thickness**, **First Layer Thickness**, or **Smooth Transition** |
| Transition Ratio | A number field to set the total thickness to first layer height ratio. The default value is **0.272**. This property is shown only when **Inflation Option** is **Smooth Transition** |
| Maximum Thickness | A number field to set the maximum inflation region thickness. The default value is **1**. This property is shown only when **Inflation Option** is **Total Thickness** |
| Quad/Prism Element | A Boolean field (**True** - default) to generate quad/prism inflation elements |

## Mesh method
The Mesh Method object applies a specific meshing algorithm to the scoped geometry, which helps you fine tune the mesh of specific bodies or faces in a multi-body model. An example of Mesh Method object is shown in Figure below.

![finite_element_analysis_welsim_obj_mesh_method](../../img/3_guide/ch3_guide_obj_mesh_method.png "An example of Mesh Method object and properties.")

### Tree dependencies

* Valid Parent Tree Object: [Mesh Group](#mesh-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert Mesh Method:

* Click the **Method** item from the **Mesh** menu or the **FEM** menu.
* Click the **Method** item from the **FEM** toolbar.
* Right click on the Mesh level objects, and choose **Insert Mesh Object > Method** command from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the object from the analysis |
| Scoping Method | A drop-down field to select how the geometry is scoped: **Geometry Selection** (default) or **Named Selection** |
| Geometry | A geometry selection field to scope the geometry entities. This property is shown only when **Scoping Method** is **Geometry Selection** |
| Method | A drop-down field to select the meshing algorithm applied to the scoped geometry: **Automatic** (default), **Tetrahedrons**, **Hex Dominant**, **Sweep**, **Multi-Zone**, **Cartesian**, or **Layered Tetrahedrons** |

> **Note:** The meshing program itself (Standard or Netgen) is not selected on the Mesh Method object. Select it with the **Mesher** property of the [Mesh Group](#mesh-group) object.

## Mesh object
The Mesh Object is a per-body mesh control that sets an individual mesh size and density for the scoped body. It is the classic way to refine the mesh of a specific part. The object is created with the **Add Mesh Object** command and appears with the label **Method** under the Mesh group.

### Tree dependencies

* Valid Parent Tree Object: [Mesh Group](#mesh-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Mesh Object:

* Right click on the Mesh Settings object, and choose **Add Mesh Object** command from the pop-up context menu.
* Right click on an existing Mesh Object, and choose **Add Mesh Object** command from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Scoping Method | A read-only field that indicates the scoping method (**Geometry Selection**) |
| Geometry | A geometry selection field to scope the body (volume only) |
| Maximum Size | A number field to determine the maximum size of the generated finite element. The default value is **1** |
| Optimize | A Boolean field (**True** - default) to optimize the generated mesh of this object |
| Mesh Density | A drop-down enumeration field to determine the mesh density for the scoped geometry. The options are **Very Coarse**, **Coarse**, **Regular**, **Fine**, **Very Fine**, and **User Defined**. The default is **Regular**. If you select **User Defined**, the additional properties **Growth Rate**, **Segments per Edge**, and **Segments per Radius** are shown |
| Growth Rate | A number field to determine the change of mesh density in space. The default value is **0.3** |
| Segments per Edge | A number field to determine the number of element segments per edge. The default value is **1**. The higher value, the more dense mesh |
| Segments per Radius | A number field to determine the number of element segments per radius. The default value is **2**. The higher value, the more dense mesh |
| Nodes | A read-only output field to show the number of generated nodes. The value is updated as the mesh is completed |
| Volumes | A read-only output field to show the number of generated volume elements. The value is updated as the mesh is completed |
| Exterior Faces | A read-only output field to show the number of generated exterior face elements. The value is updated as the mesh is completed |
| Exterior Edges | A read-only output field to show the number of generated exterior edge elements. The value is updated as the mesh is completed |
| Particles | A read-only output field to show the number of generated particles. The value is updated as the mesh is completed |

## Mesh refinement
The Mesh Refinement object locally refines the generated mesh around the scoped geometry by the specified refinement factor, without changing the global or sizing element sizes. An example of the Refinement object appears as the **Refinement** child under the Mesh group.

### Tree dependencies

* Valid Parent Tree Object: [Mesh Group](#mesh-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert Mesh Refinement:

* Click the **Refinement** item from the **Mesh** menu or the **FEM** menu.
* Click the **Refinement** item from the **FEM** toolbar.
* Right click on the Mesh level objects, and choose **Insert Mesh Object > Refinement** command from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the object from the analysis |
| Scoping Method | A drop-down field to select how the geometry is scoped: **Geometry Selection** (default) or **Named Selection** |
| Geometry | A geometry selection field to scope the geometry entities. This property is shown only when **Scoping Method** is **Geometry Selection** |
| Refinement | A number field to determine the mesh refinement factor applied around the scoped geometry. The default value is **1** |

## Mesh settings
The Mesh Settings object stores global meshing settings used by the mesher. Unlike earlier versions, it is **not** created automatically when you create a new FEM project: the global mesh defaults (maximum size, element order, mesher selection, defeaturing) now live directly on the [Mesh Group](#mesh-group) object. Add a Mesh Settings object only when you need its density-based global settings. Only one Mesh Settings object can exist per project. An example of Mesh Settings object is shown in Figure below.

![finite_element_analysis_welsim_obj_mesh_settings](../../img/3_guide/ch3_guide_obj_mesh_settings.png "An example of Mesh Settings object and properties.")

### Tree dependencies

* Valid Parent Tree Object: [Mesh Group](#mesh-group).
* Valid Child Tree Objects: None.

### Insertion options
Run the **Add Mesh Settings** command. The object is inserted as a child of the Mesh Group. A warning is issued if a Mesh Settings object already exists in the project.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Maximum Size | A number field to determine the maximum size of the generated finite element. The default value is **1** |
| Quadratic | A Boolean field to generate linear elements (**False** - default) or quadratic elements (**True**) |
| Optimize | A Boolean field (**True** - default) to optimize the generated mesh |
| Mesh Density | A drop-down enumeration field to determine the global mesh density. The options are **Very Coarse**, **Coarse**, **Regular**, **Fine**, **Very Fine**, and **User Defined**. The default is **Regular**. If you select **User Defined**, the additional properties **Growth Rate**, **Segments per Edge**, and **Segments per Radius** are shown |
| Growth Rate | A number field to indicate the change of mesh density in space. The default value is **0.3** |
| Segments per Edge | A number field to indicate the element segment per edge. The default value is **1**. The higher value, the more dense mesh |
| Segments per Radius | A number field to indicate the element segment per radius. The default value is **2**. The higher value, the more dense mesh |

## Mesh sizing
The Mesh Sizing object sets a local maximum element size on the scoped geometry, overriding the global maximum size from the Mesh Group. An example of the Sizing object appears as the **Sizing** child under the Mesh group.

### Tree dependencies

* Valid Parent Tree Object: [Mesh Group](#mesh-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert Mesh Sizing:

* Click the **Sizing** item from the **Mesh** menu or the **FEM** menu.
* Click the **Sizing** item from the **FEM** toolbar.
* Right click on the Mesh level objects, and choose **Insert Mesh Object > Sizing** command from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the object from the analysis |
| Scoping Method | A drop-down field to select how the geometry is scoped: **Geometry Selection** (default) or **Named Selection** |
| Geometry | A geometry selection field to scope the geometry entities. This property is shown only when **Scoping Method** is **Geometry Selection** |
| Maximum Size | A number field to determine the maximum element size on the scoped geometry. The default value is **1** |

## Named selection
The Named Selection object stores a named group of node numbers or element numbers, either created in the application or read from an imported solver deck.

### Tree dependencies

* Valid Parent Tree Object: [Named Selections Group](#named-selections-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Named Selection:

* Click the **Add NameSelection** item from the FEM toolbar.
* Click the **Add NameSelection** item from the FEM menu.
* Right click on the Named Selections level object or an existing named selection, and choose the **Add NameSelection** from the pop-up context menu.

Objects are named **Named Selection**, **Named Selection01**, and so on to keep names unique.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Source Set | A field denotes the set name as written in the imported deck. The default value is **unnamed** |
| Kind | A field to determine the selection content: **0** = nodes, **1** = elements. The default is **0** |
| Part Index | A field denotes the regenerated part the set belongs to; **-1** means the whole deck |
| Ids | A field lists the deck-side node or element ids |

## Named selections group
The Named Selections group object contains the named node/element selections of the FEM project, including sets read from imported decks.

### Tree dependencies

* Valid Parent Tree Object: [FEM Project](#fem-project).
* Valid Child Tree Objects: [Named Selection](#named-selection).

### Insertion options
Appears automatically when the first named selection is added (the group is created on demand by the **Add NameSelection** command) or when named sets are read from an imported deck. Right click on this object to add a named selection or delete the group; the group can only be deleted after its selections are removed.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Member | A read-only field lists the named selections belonging to this group |

## Part
The Part object defines a component of the geometry that is imported from an external CAD file. It can also be generated from an imported surface mesh. An example of Part object and properties are illustrated in Figure below.

![finite_element_analysis_welsim_obj_part](../../img/3_guide/ch3_guide_obj_part.png "An example of Part object and properties.")

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
Appears when you import a geometry file. You can use any of the following methods:

* Click the **Import...** item from the Geometry menu or the Geometry toolbar.
* Click the **Import...** item from the FEM menu or the FEM toolbar.
* Right click on the Geometry level objects, and choose the **Import...** from the pop-up context menu.

The import dialog supports **STEP** (*.step, *.stp), **BREP** (*.brep, *.brp), **STL** (*.stl), and **GDS** (*.gds) files. STEP and BREP files create Part objects; STL files create [Surface mesh](#surface-mesh) objects. Use **Export...** to write the selected geometry back to a CAD file.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Scale | A read-only field denotes the scale applied to the imported geometry. The default value is **1** |
| Spatial Parameters | A read-only field shows the location of the geometry |
| Structure Type | A drop-down field to define the geometry type. The options are **Solid**, **Shell**, **Multi-Layer Shell**, **Beam**, **Truss**, **Fluid 3D**, **Fluid 2D**, and **Fluid 1D**. The default is **Solid** |
| Material | A drop-down field to assign the material for the selected part. The available material candidates are defined in the [Material Project](#material-project) |
| Rigid Body | A Boolean field to define the geometry as a rigid body. The default is **False** |
| Source | A read-only field indicates the source of the imported geometry (**Internal** for created shapes) |

Additional rows appear according to the selected **Structure Type**: **Thickness** (default **1**) and **Integration Points** (default **3**) for shell types, and **Cross Section** for **Beam** and **Truss**.

The previous **Origin** row is no longer registered; the read-only **Spatial Parameters** row replaces it.

## Plate
The Plate object defines a thin shell shape that is generated by the built-in modeler. A Plate is created with its structure type preset to **Shell**. An example of Plate object and properties are illustrated in Figure below.

![finite_element_analysis_welsim_obj_plate_prop](../../img/3_guide/ch3_guide_obj_plate_prop.png "An example of Plate object and properties.")

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
Appears when you create a plate shape. You can use any of the following methods to insert a Plate:

* Click the **Add Plate** item from the standard Toolbar.
* Click the **Add Plate** item from the Geometry Menu.
* Right click on the Geometry or Part level objects, and choose the **Add Plate** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Length Vector | A vector component field to determine the length vector of the plate. The default value is **(10, 0, 0)** |
| Width Vector | A vector component field to determine the width vector of the plate. The default value is **(0, 10, 0)** |
| Structure Type | A drop-down field to define the structure type. A Plate is created with **Shell** |
| Material | A drop-down field to assign the material for the selected part. The available material candidates are defined in the [Material Project](#material-project) |
| Thickness | A number field to determine the thickness of the thin structure. The default value is **1.0** |
| Integration Points | A number field to determine the integration points through the thickness direction. The default is **3** |
| Rigid Body | A Boolean field to treat this part as a rigid body in a structural analysis (**False** - default). Shown for structural physics only |
| Source | A read-only field indicates the shape is generated internally (**Internal**) |

## Pour Particles
Pour Particles (molecular-dynamics module) inserts particles into a selected volume.

### Tree dependencies

* Valid Parent Tree Object: MD Study object.
* Valid Child Tree Objects: None.

### Insertion options

* Menu: **MD > Pour Particles**; also on the MD toolbar.
* Right-click on the MD Study object, and choose **Impose conditions ...** > **Pour Particles**.

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Number of Particles | A number field. The default is **10**. |
| Volume Fraction | A number field. The default is **0.1**. |
| Max Number of Attempts | A number field. The default is **10**. |

## Probes
Probe objects evaluate an engineering quantity over a selected group of nodes during or after the solve. The structural probes report the total reaction force or reaction moment transferred through the scoped selection. See [Reaction Force](../results/result_structural.md#reaction-force) for the underlying result quantities.

### Application objects
**Reaction Force Probe**, **Reaction Moment Probe**

### Tree dependencies

* Valid Parent Tree Object: [Answers](#answers).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert probes:

* Click the **Reaction Force Probe** item from the standard Toolbar.
* Click the **Reaction Force Probe** item from the Structural Menu.
* Right click on the Answers or a result object, and choose **Insert Results ...** > **Reaction Force Probe** from the pop-up context menu. This entry is available when the FEM project physics type is Structural and the analysis type is Static or Transient.

The Reaction Moment Probe object is created by the Reaction Moment Probe command; in the current version no Toolbar or Menu entry is wired for this command.

### Object properties
The Properties View for both probe objects include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Scoping Method | A read-only field shows the scoping method: **Geometry Selection** or **Named Selection** |
| Geometry | A Geometry Selection field to scope the entities whose reaction is probed |
| Type | A drop-down field to select the probed component. For the Reaction Force Probe the options are **Reaction Force X**, **Reaction Force Y**, **Reaction Force Z**, and **Total Reaction Force**. For the Reaction Moment Probe the options are **Reaction Moment X**, **Reaction Moment Y**, **Reaction Moment Z**, and **Total Reaction Moment**. The default is the **Total** option |
| Result By | A drop-down field to retrieve the result by **Set** or by **Time/Frequency**. The default is **Set** |
| Set Number | A number field determines the result set number to retrieve. The default is **1** |
| Time | A number field determines the result time (shown as **Result By** is **Time/Frequency** in transient analyses). The default is **1.0** |
| Frequency | A number field determines the result frequency (shown as **Result By** is **Time/Frequency** in harmonic analyses). The default is **1.0** |
| Value | A read-only output field shows the probed value |
| Nodes | A read-only output field shows the number of nodes in the selection |

## Results
Result objects define the simulation output for displaying and analyzing the results from a solution. Each result object draws a contour (or vector display) on the solved model and provides Tabular Data, Chart, animation, and export behavior. WELSIM registers result types in physics groups — structural, thermal, electric, magnetic, fluid, acoustic, and user-defined — and the result objects available in a project are gated by the **Physics Type** and **Analysis Type** of the [FEM Project](#fem-project). Result objects are not created automatically by a solve; you insert the ones you need.

### Application objects
The current result objects, grouped by physics group. Detail for each quantity lives in the linked results pages, not here.

* **Structural**: [Deformation](../results/result_structural.md#deformation), [Stress](../results/result_structural.md#stress), [Strain](../results/result_structural.md#strain), [Principal Stress](../results/result_structural.md#principal-stress), [Principal Strain](../results/result_structural.md#principal-strain), [Rotation](../results/result_structural.md#rotation), [Velocity](../results/result_structural.md), [Acceleration](../results/result_structural.md), [Reaction Force](../results/result_structural.md#reaction-force), [Contact Force](../results/result_structural.md#contact-force), [Strain Energy](../results/result_structural.md#strain-energy), [Reaction Force Probe](../results/result_structural.md#reaction-force), [Reaction Moment Probe](../results/result_structural.md#reaction-force)
* **Thermal**: [Temperature](../results/result_thermal.md#temperature), [Heat Flux](../results/result_thermal.md#heat-flux)
* **Electric**: [Voltage](../results/result_electromagnetic.md#voltage), [Current](../results/result_electromagnetic.md#current), [Electric Field](../results/result_electromagnetic.md#electric-field), [Electric Displacement](../results/result_electromagnetic.md#electric-flux-density), [Charge Density](../results/result_electromagnetic.md#charge-density), [Electric Field Energy](../results/result_electromagnetic.md#energy-density), [Poynting Vector](../results/result_electromagnetic.md#poynting-vector). Vector-display variants exist for Electric Field and Electric Displacement.
* **Magnetic**: [Magnetic Potential](../results/result_electromagnetic.md#magnetic-potential), [Magnetic Flux Density](../results/result_electromagnetic.md#magnetic-flux-density), [Magnetic Field Energy](../results/result_electromagnetic.md#energy-density), and [Magnetic Field, Magnetization, Current Density, Surface Current Density, and Surface Current Potential](../results/result_electromagnetic.md#objects-without-an-active-solver-mapping). Vector-display variants exist for Magnetic Potential, Magnetic Field, and Magnetic Flux Density.
* **Fluid**: [Pressure](../results/result_fluid.md#pressure), [Velocity](../results/result_fluid.md#velocity), [Momentum](../results/result_fluid.md#momentum), [Density](../results/result_fluid.md#density), [Pressure Coefficient](../results/result_fluid.md#pressure-coefficient), [Mach Number](../results/result_fluid.md#mach-number), [Laminar Viscosity](../results/result_fluid.md#laminar-viscosity), [Eddy Viscosity](../results/result_fluid.md#eddy-viscosity), [Y+](../results/result_fluid.md#y), [Nu_tilde](../results/result_fluid.md#nu_tilde), [Skin Friction Coefficient](../results/result_fluid.md#skin-friction-coefficient). Vector-display variants exist for Velocity and Momentum.
* **Acoustic**: [Pressure](../results/result_acoustic.md#result-objects)
* **User-Defined**: [User Defined Result](../results/overview.md#user-defined-results)

### Tree dependencies

* Valid Parent Tree Object: [Answers](#answers).
* Valid Child Tree Objects: None.

### Insertion options
Insert a result object after the project has a solution. You can use any of the following methods:

* Click the item from the standard Toolbar.
* Click the item from the Menu.
* Right click on the Answers level object, and choose the target result from the pop-up context menu.

The available result items depend on the analysis: for example, the Reaction Force Probe and Reaction Moment Probe commands are applicable only to structural analyses (and models using the Elmer solver).

### Object properties
The properties vary by result type; the following are provided by every result object. See the [Using results](../results/overview.md) section and the per-domain results pages for quantity-specific detail.

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the object in the analysis |
| Result By | A drop-down field to display the result by **Set** or by **Time/Frequency**. The default is **Set** |
| Set Number | A number field determines the set number to retrieve the result data. The default is **1** |
| Maximum Value | A read-only field shows the maximum result value at the current step |
| Minimum Value | A read-only field shows the minimum result value at the current step |

A User Defined Result object additionally exposes an **Expression** field that defines the quantity to display from the stored result fields.

## Solution
The current WELSIM tree has no all-encompassing **Solution** root object: every project (FEM project, Material project, cross-section, solution view) appears directly as a top-level node, and the former global solution container has been removed from the source. Two objects still carry the word "Solution":

* **Answers** — the per-project solution node of class **Fem::FemSolution** (see [Answers](#answers)).
* **Solution** — an external-solution node of class **Fem::FemExternalSolution** that lives inside a **Solution View** project, the lightweight viewer document used to post-process results produced outside WELSIM.

### Tree dependencies (FemExternalSolution)

* Valid Parent Tree Object: a Solution View project (top-level tree node; only one Solution View project can exist at a time)
* Valid Child Tree Objects: external result objects (**FemRstSolView**, display name **External Result**)

### Insertion options (FemExternalSolution)

* A Solution View project creates a default **Solution** node and a first **External Result** child when the project is created (command **SolView_NewDoc**, menu text **New Solution View Project**).
* Right-click the Solution View project and select **Add External Solution** to add further external solutions; each new external solution also creates an **External Result** child.
* The Solution View project is created automatically when external result files are loaded (for example the automation **load_vtk** operation and the Palace result-load path); it has no entry in the standard menu bar.

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Result File | A read-only field denotes the external result file (or file set) loaded into this solution |
| File Format | A read-only field denotes the recognized file format of the external result |
| Number of Pieces | A read-only statistic field with the number of distributed result pieces |
| Number of Points | A read-only statistic field with the number of mesh points |
| Number of Cells | A read-only statistic field with the number of mesh cells |
| Number of Point Data | A read-only statistic field with the number of point-data arrays |
| Number of Cell Data | A read-only statistic field with the number of cell-data arrays |
| Number of Field Data | A read-only statistic field with the number of field-data arrays |

## Solution views
Solution views display externally generated result files inside WELSIM without solving an FEM project. A Solution View Project is a dedicated project type that reads VTK result files (.vtu/.pvtu, for example from a Palace run) and plots any point, cell, or field data array found in them.

### Application objects
* **Solution View Project** — a separate top-level project, created with **New Solution View Project**.
* **External Solution** — the tree object (tree name **Solution**) that holds the loaded result file. Its properties report the file name and format and the mesh and data statistics (Number of Pieces, Points, Cells, Point Data, Cell Data, Field Data).
* **External Result** — the child result object that plots one data array of the external solution. It supports the standard result display behavior, plus **Data Array Type** (**Point**, **Cell**, or **Field**) and **Array Name** properties that select which array to draw.

### Tree dependencies

* Valid Parent Tree Object: the Solution View Project (project-level), or an **External Solution** for External Result objects.
* Valid Child Tree Objects: **External Solution** children are **External Result** objects; **External Result** has no children.

### Insertion options

* Choose **New Solution View Project** to create the project.
* Choose **Add External Solution** to add a Solution object together with one External Result object.
* Right click in the project tree and choose **Add External Result** to plot another array of an existing external solution.
* **Load External Result** loads a .vtu/.pvtu file into the solution view, creating a missing External Result object automatically.

### Object properties
The External Solution object reports read-only file and statistics properties; the External Result object carries the standard result display properties plus the two array-selection properties above.

### Post-processing tools, not tree objects
The following are toolbar or menu tools (commands), not objects in the tree:

* **Display Scalar Bar** toggles the result legend (color bar); the scalar bar title and color follow the active result object.
* Clip planes are a display feature attached to the 3D view of geometry, mesh, and result objects, not a separate tree object.
* **Open in ParaView**, **Open in VisIt**, **Open in OVITO**, **Open in GMT**, and **Open in VMD** export the current result to an external post-processor.
* **Evaluate Result**, **Evaluate All**, **Export Result**, and **Export All Results** manage result data generation and export from the solution.
* Note: the **Cross Section** project (**New Cross Section Project**, **Add Cross Section**) defines beam cross-section profiles (a **Beam Type** property) for modeling; it is not a post-processing cut-plane tool.

## Sphere
The Sphere object defines a spherical solid generated by the built-in modeler.

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Sphere:

* Click the **Sphere** item from the Geometry toolbar.
* Click the **Sphere** item from the Geometry menu.
* Right click on the Geometry level objects, and choose the **Sphere** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Radius | A field to determine the radius of the sphere. The default value is **5** |
| Structure Type | A drop-down field to define the geometry type (see [Part](#part)) |
| Material | A drop-down field to assign the material. The available material candidates are defined in the [Material Project](#material-project) |
| Source | A read-only field indicates the shape is generated internally |

## Study
A study object, a member of class **Fem::FemStudy**, collects the solution settings and all physical-condition objects of one analysis run. Exactly one study is created by default inside every [FEM project](#fem-project); there is no command to add a second study to the same project.

![Study object](../../img/3_guide/ch3_guide_obj_study.png)

### Tree dependencies

* Valid Parent Tree Object: [FEM project](#fem-project)
* Valid Child Tree Objects: [Study Settings](#study-settings), [Boundary conditions](#boundary-conditions) (see [types of boundary conditions](../bcs/overview.md#types-of-boundary-conditions)), [Body conditions](#body-conditions) (see [types of body conditions](../bcs/overview.md#types-of-body-conditions)), [Initial temperature](../bcs/bcs_thermal.md#initial-temperature), and Additional Solver objects

### Insertion options

* Automatically created whenever a new [FEM project](#fem-project) is created.
* Right-click it and select **Impose conditions ...** to add boundary/body/initial conditions appropriate for the current physics and analysis type.
* Right-click it and select **Spreadsheet ...** to open the worksheet view of its [Study Settings](#study-settings).

### Object properties

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |

All solution parameters that the old page listed here (Number of Steps, Current Step, Current End Time, ...) now live on the child [Study Settings](#study-settings) object; the study itself shows no editable properties.

## Study Settings
A study settings object, a member of class **Fem::FemStudySettings**, stores every solver and step control of its study: linear/nonlinear solver options, time-stepping, modal, CFD and electromagnetics controls. The visible property set is dynamic and depends on the project physics type, analysis type and selected solver.

![Study Settings object](../../img/3_guide/ch3_guide_obj_study_settings.png)

### Tree dependencies

* Valid Parent Tree Object: [Study](#study)
* Valid Child Tree Objects: None

### Insertion options

* Automatically created as the child of [Study](#study) whenever a new [FEM project](#fem-project) is created. One exists per study.
* Double-click it, or right-click the study and select **Spreadsheet ...**, to open the worksheet editor where settings can be filled in step by step (columns include Current Step, End Time, Auto Time Stepping, Defined By, Substeps, Time Step, Step Option, Study Type, Number of Modes, Lancos Tolerance, Lancos Iterations, Start Mode, End Mode, Relative Tolerance, Absolute Tolerance and Maximum Iterations, shown per analysis type).

### Object properties

The visible rows change with the analysis. Common rows:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Solver | A drop-down field selects the solver: **Program Controlled**, **CalculiX**, **Elmer**, **FrontISTR**, **OpenRadioss**, **Palace**, **SU2**, **openEMS**. The default is **Program Controlled**, which picks the solver automatically from the physics/analysis type. |
| Solver Type | A drop-down field (**Direct Method**, **Iterative Method**) for the linear solver of implicit formulations; visibility depends on the selected solver. |
| Direct Method | A drop-down field for the direct linear-solver method (MUMPS, SuperLU, UMFPACK, PETSc, FrontistrDefault, Cholesky, SparseLU). |
| Iterative Method | A drop-down field for the iterative linear-solver method (FrontistrDefault, CG, GMRES, BICGSTAB). |
| Preconditioner | A drop-down field for the Krylov preconditioner (None, FrontistrDefault, SSOR, ILUT). The default is **FrontistrDefault**. |
| Smoother | A drop-down field for the linear-system solver smoother (None, FrontistrDefault, Chebyshev, SSOR). |
| Number of Iterations | An integer field for the max number of iterations of the linear solver for implicit formulations. The default is **100**. |
| Residual Threshold | A float field for the minimum error of the linear solver for implicit formulations. The default is **1e-8**. |

Step and nonlinear controls (Structural Static/Transient, Thermal Steady-State/Transient, EM ElectroStatic/MagnetoStatic, Fluids Steady/Transient):

| Property Name | Description |
| ------------- | ----------- |
| Number of Steps | An integer field for the number of load/time steps. The default is **1**. |
| Current Step | An integer field for the step currently being edited/analyzed. The default is **1**. |
| Current End Time | A float field for the end time of the current step. The default is **1.0**. |
| Auto Time Stepping | A drop-down field (**Program Controlled**, **On**, **Off**) that lets the solver choose substep sizes. |
| Defined By | A drop-down field (**Substeps**, **Time**) that chooses whether time stepping is defined by number of substeps or by time step. |
| Number of Substeps / Initial / Minimum / Maximum Number of Substeps | Integer fields for the substep counts (defaults 10/1/1/10000). |
| Time Step / Initial / Minimum / Maximum Time Step | Float fields for the time-step sizes (defaults 0.1/0.1/1e-12/100.0). |
| Relative Tolerance | A float field for the relative tolerance of the nonlinear solver. The default is **1e-4**. |
| Absolute Tolerance | A float field for the absolute tolerance of the nonlinear solver. The default is **1e-5**. |
| Maximum Iterations | An integer field for the max number of nonlinear-solver iterations. The default is **100**. |
| Large Deflection | A check-box field that activates large-deflection analysis; visible for structural static/transient analyses. |

Modal controls (Structural Modal, EM Eigenmode):

| Property Name | Description |
| ------------- | ----------- |
| Number of Modes | An integer field for the number of eigenmodes to compute. The default is **6**. |
| Lancos Tolerance | A float field for the Lanczos solver tolerance. The default is **1e-7**. |
| Lancos Iterations | An integer field for the number of Lanczos iterations. The default is **60**. |
| Target Frequency | A float field: frequency target above which to search for eigenvalues (EM Eigenmode). The default is **1.0**. |
| Eigen Solver | A drop-down field selecting the eigenmode solver (**SLEPc**, **ARPACK**, **FEAST**). |
| Lancos Start/End Mode | Integer fields for the Lanczos search range. |

Electromagnetics controls:

| Property Name | Description |
| ------------- | ----------- |
| Time Solver | A drop-down field (**Generalized Alpha**, **Newmark Beta**, **Central Difference**) for Transient Full-Wave analyses. |
| Excitation | A drop-down field for the source waveform (e.g. **Sinusoidal**, **Gaussian**, ramp/harmonic variants). Frequency/width fields appear for the waveform that needs them. |
| Excitation Frequency | A float field for the source frequency. The default is **1**. |
| Excitation Width | A float field for the source pulse width. The default is **0.05**. |
| Start Frequency | A float field for the frequency sweep start (Driven). The default is **2**. |
| End Frequency | A float field for the frequency sweep end (Driven). The default is **30**. |
| Frequency Step | A float field for the frequency sweep increment (Driven). The default is **2**. |
| OpenEMS PML Cells / OpenEMS Burst Cycles / OpenEMS Energy Limit / OpenEMS Gridding Speed | openEMS-solver controls (defaults 10 / 3.0 / -40 dB). |

Solver-specific additions: **CalculiX** adds Step Option and Study Type rows; **Elmer** adds Elmer Equation (plus Magneto Solver or Governing Equation for the magneto/flow equation families); **OpenRadioss** adds Nonlinear Solver and Arc-Length Method rows; the full CFD control set (Governing Equation, Turbulence Model, CFL, multigrid, fluid property rows, ...) becomes available for Fluids projects.

## Surface mesh
The Surface mesh object holds a triangulated surface mesh (STL) that is imported as geometry input. WELSIM creates it automatically when you import a surface mesh file, and the object takes the file name as its label.

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
Appears when you import a surface mesh file (STL) as geometry. You can start the import from any of the following methods and then select the STL format filter:

* Click the **Import...** item from the Geometry toolbar.
* Click the **Import...** item from the Geometry menu or the FEM menu.
* Right click on the Geometry level objects, and choose **Import...** from the pop-up context menu.

The object is inserted under the [Geometry Group](#geometry-group) with the source file name as the label.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Scale | A read-only field denotes the scale applied when the surface mesh was imported. The default value is **1** |
| Mesh Data | A read-only field that references the internal mesh data of the imported surface |
| Material | A drop-down field to assign the material for the surface mesh. The available material candidates are defined in the [Material Project](#material-project) |
| Structure Type | A drop-down field to define the geometry type: **3D STL** (default) or **Shell STL** |
| Source | A read-only field denotes the name of the imported surface mesh file

## Torus
The Torus object defines a toroidal solid generated by the built-in modeler.

### Tree dependencies

* Valid Parent Tree Object: [Geometry Group](#geometry-group).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Torus:

* Click the **Torus** item from the Geometry toolbar.
* Click the **Torus** item from the Geometry menu.
* Right click on the Geometry level objects, and choose the **Torus** from the pop-up context menu.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Suppressed | Include (**False** - default) or exclude (**True**) the geometry from the analysis |
| Radius 1 | A field to determine the main (center-line) radius of the torus. The default value is **10** |
| Radius 2 | A field to determine the tube radius of the torus. The default value is **2** |
| Angle 1 | A field to determine the start angle of the torus. The default value is **-180** |
| Angle 2 | A field to determine the end angle of the torus. The default value is **180** |
| Angle 3 | A field to determine the revolution angle of the torus. The default value is **360** |
| Structure Type | A drop-down field to define the geometry type (see [Part](#part)) |
| Material | A drop-down field to assign the material. The available material candidates are defined in the [Material Project](#material-project) |
| Source | A read-only field indicates the shape is generated internally |

## Wave Port
A Wave Port object assigns a modal waveguide port to a boundary. It is available for all stationary and harmonic electromagnetic analyses, and it is one of the two loads kept for Transient Full-Wave studies. Port orientation and RLC matching are defined like a [Lumped Port](#lumped-port); mode selection is added.

### Tree dependencies

* Valid Parent Tree Object: [Study](#study).
* Valid Child Tree Objects: None.

### Insertion options
You can use any of the following methods to insert a Wave Port:

* Click the **Wave Port** item from the Electromagnetics menu.
* Click the **Wave Port** item from the Electromagnetics toolbar.
* Right click on the Study level objects, and choose **Impose conditions ...** > **Wave Port**. The command is available for every electromagnetic analysis type.

### Object properties
The Properties View for this object include the following:

| Property Name | Description |
| ------------- | ----------- |
| ID | A read-only field denotes the ID of this object |
| Class Label | A read-only field denotes the class name |
| Scoping Method | A drop-down field to select how the port boundary is scoped. The default is **Geometry Selection** |
| Geometry | A selector field to pick the faces receiving the port |
| Direction | A drop-down field for the port propagation direction: **+X**, **+Y**, **+Z**, **+R**, **-X**, **-Y**, **-Z**, **-R**. The default is **+X** |
| Defined By | A drop-down field to define the port impedance by **Circuit** or **Surface**. The default is **Circuit** |
| R / L / C | Number fields for the series circuit impedance used when Defined By is **Circuit**. The default is **0** |
| Rs / Ls / Cs | Number fields for the surface impedance used when Defined By is **Surface**. The default is **0** |
| Excitation | A Boolean field that marks this port as the driven excitation. The default is **False** |
| Mode | A number field for the mode index. The default is **1** |
| Offset | A number field for the mode offset. The default is **0**
