# Automatic updates

WELSIM keeps itself current over the internet: it watches the official release page for new versions and, when one is available, downloads and installs it silently — no administrator rights needed. Updates arrive through a background check at startup and through a manual check you can run at any time.

## Automatic check at startup

Five seconds after WELSIM starts, it queries the official release feed in the background:

* The check never interrupts you — no pop-ups, no dialogs. If the installed version is current, or the network is unreachable, nothing happens and nothing is reported.
* If a newer release is found, a link appears at the **right end of the status bar**, showing the new release together with the marker `(update)`, for example `2026R3 (update)`.
* Click the link to open the [Check updates dialog](#the-check-updates-dialog).

## Manual check

To check on demand, choose **Help > Check for Updates**. The Check updates dialog opens and immediately contacts the release feed (the request is guarded by a ~20 second timeout).

### The Check updates dialog

The dialog reports one of three outcomes:

| Result | What you see |
| ------ | ------------ |
| Current | **"WELSIM is up to date."** together with your version, e.g. `Version 2026R3 (3.4)`. The **Update now** button stays disabled. |
| Newer release found | **"New version available"** (or **"New pre-release available"**) with a line such as `WELSIM 2026R3 (3.4) is now available -- you have 2026R3 (3.4). Install it now?`. The **Update now** button becomes enabled. |
| Lookup failed | **"An error occurred while checking for updates"** with the reason; the error message is shown in the dialog. You can still download manually from the WELSIM release page. |

### Installing an update

Clicking **Update now** asks for confirmation first, naming the release and its size:

> WELSIM 2026R3 (123 MB) will be downloaded and installed silently into your user folder (no administrator rights needed). WELSIM keeps running; restart it afterwards to use the new version.

After you confirm:

1. The installer file for your platform is downloaded into a temporary folder, with a live progress bar and percentage. The **Maybe later** button turns into **Cancel**, which aborts the download at any time.
2. The installer then runs **silently** (no installer wizard appears) into your per-user WELSIM folder — on Windows this is `%LOCALAPPDATA%\Programs\WELSIM`, so no UAC prompt appears. WELSIM keeps running while this happens.
3. When the install finishes, the dialog confirms `WELSIM <release> was installed. Restart WELSIM to use the new version.` Any replaced older version folder is uninstalled automatically and mentioned in the same line. **Restart WELSIM to start using the new version.**
4. If the install fails, the message includes the exit code and the path of the saved installer file, so you can run it by hand.

!!! warning "Closing mid-install"
    Closing the dialog while the silent installer is still running stops the installer halfway and may leave a partial installation. WELSIM warns you before doing so; canceling a *download* is always safe.

## Official and experimental releases

By default WELSIM only offers **official** releases. If you want early builds as well, enable the **Check experimental version** option on the **General** page of the settings dialog (it is **off** by default). With the option on:

* Pre-releases (beta, alpha, dev, rc) are offered too — draft releases are never offered.
* Version tags may carry suffixes, such as `3.5dev`.
* A release with the *same* version number also counts as an update when its installer was uploaded after your current build was installed — so a refreshed build of the same release is offered again.

The startup check and **Help > Check for Updates** both honor this setting.

## What gets downloaded

The update comes from the official WELSIM apps release feed (`github.com/WelSimLLC/WelSim-Apps`). WELSIM picks the installer asset matching your platform:

| Platform | Installer asset |
| -------- | --------------- |
| Windows | `WelSim…Setup.exe` |
| Linux | `WelSim…SetupUbuntu.run` (or any `WelSim*.run`) |

If a release carries no installer for your platform, the dialog says so and opens the release web page so you can download manually.

## Requirements and notes

* An internet connection that allows HTTPS access to GitHub (`api.github.com` and the release download URLs). On restricted or offline machines nothing is shown at startup; install updates manually from the release page instead.
* Installing an update does not require administrator rights; the update replaces the files in your per-user WELSIM folder.
* After any update, restart WELSIM — a running session keeps using the old version until it is restarted.
