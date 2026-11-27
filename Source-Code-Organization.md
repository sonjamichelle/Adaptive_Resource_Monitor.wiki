[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) / Source Code Organization

| Path | Role |
| --- | --- |
| `monitor.pyw`, `arm/application.py` | Windows entry point, Qt application lifetime, composition and control routing. |
| `arm/collect.py`, `arm/model.py`, `arm/history_db.py` | Workers, measurements, histories and optional persistence. |
| `arm/providers/` | Windows/GPU/native providers, Linux SSH transport and Bash probe. |
| `arm/tray.py`, `arm/tray_menu.py`, `arm/views.py`, `arm/graphs.py` | Tray behaviors, monitor widgets and plots. |
| `arm/config.py`, `arm/dialogs.py`, `arm/machine_controls.py` | Settings, connection profiles, dialogs and machine selection or order. |
| `arm/about.py`, `arm/branding.py`, `arm/software_license.py` | About, shared branding and the local license dialog. |
| `arm/update_*.py` | Public discovery, verification, user actions, maintenance and transaction state. |
| `tools/`, `packaging/` | Package generation, signing and release tooling; Windows Setup and notices. |
| `tests/` | Model/provider/update regressions, SSH fixture and isolated native Windows checks. |
| `docs/screenshots/` | Privacy-reviewed reference captures. |

[Browse repository source](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor). The wiki has separate Git history.

---

[Previous · Technology Stack](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Technology-Stack) · [Next · Development Environment](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Environment)
