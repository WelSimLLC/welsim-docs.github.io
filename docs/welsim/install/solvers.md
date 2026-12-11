# Solvers

WELSIM supports multiple solvers, including *FrontISTR*, *Elmer FEM*, *OpenRadioss*, *CalculiX*, *SU2*, *Palace*, *MFEM*, *OpenFOAM*, *LAMMPS* and *mufem*. Among them, *FrontISTR*, *SU2*, and *Palace* are included in the installer. Other solvers such as *Elmer FEM*, *OpenRadioss*, *CalculiX*, and *LAMMPS* are not included in the installer due to GNU open-source license restrictions. Users need to download them independently and perform simple configurations through WELSIM's preferences.

For more relevant information, you can refer to the [external solvers](../solvers/external_solvers.md).

*mufem* is configured differently from the other solvers: you install it into a Python of
your own with `pip install mufem`, and give WELSIM that Python's path in the **mufem
(python with mufem)** row of *Preferences* → *Solvers*. It is not offered by **Tools ->
Install third-party software...**. See [mufem](../solvers/mufem_solver.md).

The installer also offers a **Scripting & AI (MCP)** component: the embedded Python runtime, the WELSIM engine with its `WsmCli` command-line host, and the MCP server used by AI agents. It is described in [Scripting and automation](../scripting.md).


---
<small>
WelSim is not directly affiliated with *Elmer FEM*, *FrontISTR*, *OpenRadioss*, *CalculiX*, *Palace*，*SU2*, and *LAMMPS*. References to these open source solvers are solely for technical blog purposes and software usage guidance.
</small>


