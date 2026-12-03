# Keeping WELSIM up to date

WELSIM can check for new versions from inside the application on both Windows and Linux. After WELSIM is installed, you do not need to visit the website for every new version: open WELSIM and select **Help -> Check for Updates**. The dialog compares the installed version against the latest public release (beta releases included when enabled in the preferences) and reports whether a newer release is available.

<div align="center">
<img src="../../../img/12_install_win/welsim_check_for_updates.png" alt="finite_element_analysis_welsim_check_updates" title="Check for Updates dialog." width="60%">
</div>

## Automatic upgrade

Since 2026R3 (3.4), the dialog can also download the new installer and start the upgrade directly inside WELSIM, on both Windows and Linux. The existing installation is updated in place and your project files are not touched.

## Third-party software

The same mechanism installs third-party helper applications: **Tools -> Install third-party software...** downloads and configures external post-processing tools and optional solvers inside WELSIM. See [Installing third-party software](../users/results.md#installing-third-party-software).
