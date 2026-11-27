[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Getting Started](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Getting-Started) / Installation Guide

1. Open [the public release](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/releases/tag/v0.8.6.4_beta). Download the Windows x64 installer and SHA256SUMS.txt.
2. In the download folder, run `Get-FileHash -Algorithm SHA256 .\AdaptiveResourceMonitor-*-windows-x64-setup.exe` in PowerShell. Compare the result and filename with the release checksum list. See [Package Authenticity](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Package-Authenticity) for signed-manifest verification.
3. Run Setup under the Windows user who will run ARM. Review and accept the license to proceed.
4. Choose a destination or retain the default per-user path. Setup creates a Start menu shortcut. Select the optional desktop shortcut or Start with Windows task if wanted.
5. Finish Setup and launch **Adaptive Resource Monitor** from the Start menu. Check the notification-area overflow if the icon is hidden.

![Windows Setup license page with Accept and Do not accept radio buttons](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/raw/branch/main/docs/screenshots/windows-installer-license.png)

The illustration is from v0.8.4.4_beta and shows the same license step used by the current installer.

To uninstall, close ARM with its tray **Exit** action, then use Windows **Settings → Apps → Installed apps** and choose **Uninstall** for ARM. Setup removes the installed application and its installer-managed entries. Your per-user settings and optional history remain under `%LOCALAPPDATA%\Adaptive Resource Monitor`.

---

[Previous · System Requirements](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/System-Requirements) · [Next · Portable Edition](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Portable-Edition)
