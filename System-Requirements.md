[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Getting Started](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Getting-Started) › System Requirements

ARM currently ships as a native Windows x64 desktop application. Windows 11 x64 build 26300 is the verified desktop configuration in the published project documentation. Setup enforces Windows build 17763 or later. That installer check does not establish tested support for every Windows edition or build.

| Area | Requirement or consideration |
| --- | --- |
| Runtime | The installer and portable ZIP bundle CPython and Qt/PySide6. Running the published executable needs no separate Python installation. |
| Storage | Allow room for the extracted payload, verified update downloads, update staging and any optional history database. Use the package sizes on the release page to plan downloads. |
| Local metrics | CPU, memory, disk and network depend on the Windows providers. GPU and VRAM availability varies with drivers, adapters and the counters they expose. |
| Remote Linux | Reachable SSH, an authorized account, Bash, procfs and readable sysfs. Vendor GPU data requires its corresponding readable interfaces or supported tool. |
| Updates | HTTPS access to the public Gitea releases. Manual package downloads are available from the same site. |

For developer requirements, see [Development Environment](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Environment). For platform plans, see [Development Roadmap](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Roadmap).

---

[Next · Installation Guide](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Installation-Guide)
