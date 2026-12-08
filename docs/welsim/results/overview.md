# Using results
This section describes the details of a result. The result reference is organized by the physics and analysis types:

| Analysis type | Results documented in |
| --- | --- |
| Structural: Static, Transient, Modal, Spectrum Response | [Structural results](result_structural.md) |
| Thermal: Steady-State, Transient | [Thermal results](result_thermal.md) |
| Electromagnetics: ElectroStatic, MagnetoStatic, Eigenmode, Driven, Transient Full-Wave | [Electromagnetic results](result_electromagnetic.md) |
| Fluids (CFD): Steady, Transient | [Fluid results](result_fluid.md) |
| Acoustics: Transient | [Acoustic results](result_acoustic.md) |

Each per-analysis page explains every result object of that family, every quantity type inside the object, and **how each value is obtained** — read from which solver output file, or recomputed by WELSIM from other solver result data.

## Introduction to the results
You can generate results to understand the behaviors of the analyzed model. The advantages of using results in WELSIM application are:

* Illustrates result contour over the simulation domain for various solution quantities, such as stress, deformation, temperature, voltage, etc. 
* Probe results to calculate the abstract engineering quantities, such as reaction forces.
* Displays the minimum and maximum values over time in Chart and Tabular Data windows.
* Allows customized results using User-Defined Results.
* Export result data to external files. 

### Result application
Applying results can be achieved by

* Right-click on the Answer object or its children objects in the tree, select **Insert Results** from the pop-up context menu and then choose from the result options.
* Click the result object from the **Menu** or **Toolbar**.

## Result definitions
This section describes the fundamental features in result definitions. 

### Result controller
In the multi-step or transient analysis, the solution contains result data at various steps. **Result By** property provides a controller to select the desired step data to display. You can determine to show the result by **Set Number** or **Time/Frequency**. The default is by **Set Number**. Additional properties such as **Set Number**, **Time**, or **Frequency** shows up as you define the **Result By** property.

### Clear generated data
You can clear results data from the database using the **Clear Result** command from the **Toolbar**, **Menu**, or the right-click context menu on a result object. 

You also can clear entire solution data from the database using the **Clear Calculated Data** command from the **Toolbar**, **Menu**, or the right-click context menu on an **Answers** object. These two commands from the context menu are shown in Figure [fig:ch3_guide_rst_clear_data].

![finite_element_analysis_welsim_rst_clear_result_menu](../../img/3_guide/ch3_guide_rst_clear_result_menu.png "Clear Result command from the right-click context menu.")
![finite_element_analysis_welsim_rst_clear_solution_menu](../../img/3_guide/ch3_guide_rst_clear_soln_menu.png "Clear Calculated Data command from the right-click context menu.")



### Display controller
You can select the **Graphics** tab on the result **Properties** View pane. As shown in Figure [fig:ch3_guide_rst_display_prop], the following properties are available to adjust the contour display:

* **Line Width**: determines the line width of the mesh frame.
* **Show Mesh**: Show (**True**) or hide (**False** - default) the mesh frames on the result contour.
* **Show Backface**: Show (**True** - default) result contour on the back face.
* **Show Deformation**: Show (**True**) or ignore (**False** - default) the structural deformation on the result contour. This option is only valid for the structural analysis.
* **Deformation Scale**: Determines the scale of the deformation, the default value 1 denotes the true deformation. This option is only valid as **Show Deformation** is True.

![finite_element_analysis_welsim_rst_display_prop](../../img/3_guide/ch3_guide_rst_display_prop.png "The available properties shown in the Graphics tab of a result Properties View.")

## Where result data comes from
Every solved study produces solver output files inside the study's solver folder. WELSIM imports those files after the solve, and each result object then draws on one of two sources:

* **Read directly** — the quantity exists in a solver output file (for example the CalculiX `.frd` result file, the openEMS HDF5 box dumps and CSV signal files, the SU2 `flow.vtu`/`history.csv`, the Palace `postpro/` CSVs and ParaView field output, the LAMMPS `log.lammps` and dump files). WELSIM's result reader for that solver maps the file field onto the result object.
* **Recomputed by WELSIM** — the quantity is *not* stored by the solver; WELSIM derives it on evaluation from fields already loaded — e.g. von Mises stress from the six stress components, principal stresses/values by eigen-decomposition of the stored tensor, and total (magnitude) values from stored vector components.

Each per-analysis result page states, for every object and quantity, which of these paths applies and names the exact file or formula. See:

* [Structural results](result_structural.md)
* [Thermal results](result_thermal.md)
* [Electromagnetic results](result_electromagnetic.md)
* [Fluid results](result_fluid.md)
* [Acoustic results](result_acoustic.md)

## User-Defined Results
This section describes the use of the User-Defined Result feature in WELSIM application. The user-defined result provides you with more flexible result evaluation methods. In addition to the system-provided result types, the User-Defined Result allows you to plot more broad kinds of results with the given expression. 

Like other result types that display contours, chart, and data, the User-Defined results:

* Need you to input a supported Expression to retrieve the result data.
* Need you to specify a set, time, or frequency in the Properties View window.
* Display Maximum and Minimum values in the Properties View window.
* Display Maximum and Minimum data over time in Tabular Data and Chart windows.

Applying a User-Defined Result can be done using one of the following methods:

* Select the User-Defined Result item from the **Menu** of FEM.
* Select the User-Defined Result button from the standard **Toolbar**.
* Right-click the Solution or Result object, and select the User-Defined Result item.

An example of User Defined Result properties view is shown in Figure [fig:ch3_guide_user_defined_rst_prop].

![finite_element_analysis_welsim_rst_user_defined](../../img/3_guide/ch3_guide_user_defined_rst.png "Properties View of the User Defined Result object.")



### User Defined Result expressions
The property Expression accepts the capital string values, and the lower case letters are converted automatically to the capital letters. The following lists the supported Expressions used in the WELSIM application:

| Expression | Result description |
| ----------------- | ----------- |
| UVW | Total deformation for structural analysis |
| U | Directional deformation X for structural analysis | 
| V | Directional deformation Y for structural analysis | 
| W | Directional deformation Z for structural analysis | 
| SIGVM | von-Mises stress for the structural analysis |
| SIG00 | Normal stress X for the structural analysis |
| SIG11 | Normal stress Y for the structural analysis |
| SIG22 | Normal stress Z for the structural analysis |
| SIG01 | Shear stress XY for the structural analysis |
| SIG12 | Shear stress YZ for the structural analysis |
| SIG02 | Shear stress XZ for the structural analysis |
| EPS00 | Normal strain X for the structural analysis |
| EPS11 | Normal strain Y for the structural analysis |
| EPS22 | Normal strain Z for the structural analysis |
| EPS01 | Shear strain XY for the structural analysis |
| EPS12 | Shear strain YZ for the structural analysis |
| EPS02 | Shear strain XZ for the structural analysis |
| RFT | Total reaction force for the structural analysis |
| RFX | Directional reaction force X for the structural analysis |
| RFY | Directional reaction force Y for the structural analysis |
| RFZ | Directional reaction force Z for the structural analysis |
| RMT | Total reaction moment for the shell structural analysis |
| RMX | Directional reaction moment X for the shell structural analysis |
| RMY | Directional reaction moment Y for the shell structural analysis |
| RMZ | Directional reaction moment Z for the shell structural analysis |
| ENEEL | Total energy for the structural analysis |
| V123 | Total velocity for the transient structural analysis |
| V1 | Directional velocity X for the transient structural analysis |
| V2 | Directional velocity Y for the transient structural analysis |
| V3 | Directional velocity Z for the transient structural analysis |
| A123 | Total acceleration for the transient structural analysis |
| A1 | Directional acceleration X for the transient structural analysis |
| A2 | Directional acceleration Y for the transient structural analysis |
| A3 | Directional acceleration Z for the transient structural analysis |
| ROTT | Total rotation for shell structural analysis | 
| ROTX | Directional rotation X for shell structural analysis | 
| ROTY | Directional rotation Y for shell structural analysis |
| ROTZ | Directional rotation Z for shell structural analysis |
| TEMP | Temperature for thermal analysis | 
| EM_U | Voltage for electromagnetic analysis | 
| EM_ET | Total electric field intensity for electromagnetic analysis | 
| EM_EX | Directional electric field intensity X for electromagnetic analysis | 
| EM_EY | Directional electric field intensity Y for electromagnetic analysis |
| EM_EZ | Directional electric field intensity Z for electromagnetic analysis | 
| EM_DT | Total electric displacement for electromagnetic analysis | 
| EM_DX | Directional electric displacement X for electromagnetic analysis |
| EM_DY | Directional electric displacement Y for electromagnetic analysis |
| EM_DZ | Directional electric displacement Z for electromagnetic analysis |
| EM_EN | Energy density for electromagnetic analysis | 
| EM_HT | Total magnetic field intensity for electromagnetic analysis | 
| EM_HX | Directional magnetic field intensity X for electromagnetic analysis |
| EM_HY | Directional magnetic field intensity Y for electromagnetic analysis |
| EM_HZ | Directional magnetic field intensity Z for electromagnetic analysis |
| EM_BT | Total magnetic flux density for electromagnetic analysis |
| EM_BX | Directional magnetic flux density X for electromagnetic analysis |
| EM_BY | Directional magnetic flux density Y for electromagnetic analysis |
| EM_BZ | Directional magnetic flux density Z for electromagnetic analysis |
| EM_AT | Magnitude of a magnetic potential vector for electromagnetic analysis |
| EM_A_x | Magnetic potential vector component X for electromagnetic analysis |
| EM_A_y | Magnetic potential vector component Y for electromagnetic analysis |
| EM_A_z | Magnetic potential vector component Z for electromagnetic analysis |



<!-- ## Result output
This section discusses result display and output.
### Tabular Data and Chart 
### Result contour
### Probe results -->


## Result tools
### Result legend
The result legend feature helps you display the result range and contour colors in a specific design. The legend component is shown in the left of the Graphics window. As shown in Figure below, the legend displays the following information:

* Project Name
* Result Object Name
* Result Type
* Unit
* Time
* Current Date and Time

![finite_element_analysis_welsim_rst_legend](../../img/19/result_legend.png "An example of Result Legend display.")

The Legend style can be adjusted by right-clicking on the Legend field. As shown in Figure below, the Context Menu contains items:

* **Banded**: Displays the contour in banded colors. It is mutually exclusive to the Smooth option. The default is toggled **Off**.
* **Smooth**: Displays the contour in smooth colors. It is mutually exclusive to the Banded option. The default is toggled **On**.
* **User-Defined Max/Min**: Allows you to manually set the Minimum and Maximum values on the result legend, the contour on the bodies can be updated accordingly. Once this option is toggled, a popped-up dialog lets you input the specific minimum and maximum values. You can revert the manual minimum and maximum values by toggling off this option. The min/max input dialog is shown below.
* **Logarithmic Scale**: Set legend markers in a logarithmic scale order. The default is toggled **Off**.
* **Scientific Notation**: Use the scientific notation. The default is **On**.
* **Digits**: Determines the number of digits after the decimal symbol, the range is between **1** and **7**. The default value is **3**.
* **Labels**: Determines the number of legend markers, the range is between **6** and **14**. The default value is **11**.
* **Color Scheme**: Provides you four color options: Rainbow, Reverse Rainbow, Grayscale, Reverse Grayscale. The default is **Rainbow**.
* **Reset All**: Resets all settings to the default.

![finite_element_analysis_welsim_rst_legend_context_menu](../../img/19/result_legend_context_menu.png "The Context Menu of result legend activated by right clicking.")

![finite_element_analysis_welsim_rst_legend_minmax_input](../../img/19/result_legend_user_minmax.png "The dialog of minimum and maximum values input.")

!!! note
    For the option of user-defined max/min settings, the input maximum value must be **greater** than the minimum value.

### Exporting results
The data associated with result objects can be exported in ASCII (.txt or .dat) file format by right-clicking on the desired result object and selecting the **Export Result** option. Once executed, you are asked to define a filename and select the directory to save the file. 

!!! note
    The desired result object must have been successfully evaluated before exporting the result data.

### Opening results in external post-processing tools
Besides the built-in post-processing, WELSIM can hand the results over to dedicated external post-processing tools: **ParaView**, **VisIt**, **Ovito**.

Right-click on a *Solution* or *Result* object and choose **Open Results in...**, then pick the tool. WELSIM locates the existing result files of the current study (for example *.frd, *.vtu, *.vtm, *.vts, *.vtp, *.pvd, *.vtk*) inside the solver folder and opens them directly in the selected application. The same tools are also available on the post-processing toolbar.

The executable path of each tool is configured on the **Post-Processing** page of the **Edit -> Preferences** dialog. If a tool is not installed on the computer yet, WELSIM can download and install it for you; see [Install third-party software](#installing-third-party-software).

### Generating analysis reports
Use **Tools -> Generate Report** to create a complete engineering analysis report of the current project. WELSIM collects the project information, materials, geometry, mesh statistics, study settings, boundary conditions and the figures of the generated results into a single report, which is displayed in a dedicated panel. The report can be saved as an HTML file and exported to PDF.

A separate **Report** panel lists the warnings and notes produced during meshing and evaluation, which helps to review the analysis before reporting it.

### Installing third-party software
**Tools -> Install third-party software...** downloads and sets up helper applications used by WELSIM, such as the external post-processing tools and optional solvers. WELSIM fetches the installer or archive from the project's official release page, unpacks it and configures the path automatically, so no manual browsing or path editing is needed.
