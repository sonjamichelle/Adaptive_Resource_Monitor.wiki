[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) / Technology Stack

The desktop client uses CPython 3.12 and PySide6/Qt 6.11.2. Qt provides the interface and drawing. Windows providers combine psutil, native configuration and counter interfaces, DXGI/WDDM and optional NVIDIA NVML. Paramiko runs the Linux read-only probe over SSH, with DRM and optional vendor data on the target.

SQLite stores optional history. Windows Credential Manager holds saved SSH password or key-passphrase values. The installer and update processes use PyInstaller, Inno Setup 7 and a separate maintenance launcher. The former group packages software; ARM's updater uses Ed25519 and SHA-256 to verify the published bytes.

See the pinned [runtime requirements](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/requirements.txt), [build requirements](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/requirements-build.txt) and [Third-Party Licenses](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Third-Party-Licenses) for details.

---

[Previous · Application Architecture](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Application-Architecture) · [Next · Source Code Organization](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Source-Code-Organization)
