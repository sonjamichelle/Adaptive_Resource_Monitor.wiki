[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Support and Troubleshooting](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Support-and-Troubleshooting) / System Tray Problems

| Symptom | Safe check and corrective action |
| --- | --- |
| Icon appears missing | Look in the Windows notification-area overflow. Enable ARM in taskbar icon settings. Verify ARM is running before launching it again. |
| Icon shows a logo | Check **Tray Display** and whether data is still initializing. Switch from Application Icon to a live visualization if wanted. |
| Hover does not open | Verify the visible icon, hover delay and popup dimensions. Choose **Open Resource Monitor** as an alternate entry point. |
| Popup remains open | Look for **Unpin**. Move the pointer away after unpinning and allow the dismissal delay. |
| Wrong machine in icon | Check **Tray icon machine** and whether you are looking at a separate target icon. The monitor's machine checkboxes are independent. |

If you can reproduce the problem outside the overflow with normal delays, report the Windows build, tray mode and what menu entries work. See [System Tray Icon](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/System-Tray-Icon).

---

[Previous · General Troubleshooting](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/General-Troubleshooting) · [Next · Remote Connection Problems](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Remote-Connection-Problems)
