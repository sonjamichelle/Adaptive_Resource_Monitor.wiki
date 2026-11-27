[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Remote Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Remote-Monitoring) › Linux Telemetry

The Windows client sends a small read-only Bash telemetry program over SSH. Each enabled target owns its SSH channel and sampling schedule. A Linux target with the expected tools and readable counters does not need a full ARM installation.

| Resource | Typical Linux source |
| --- | --- |
| CPU and uptime | procfs CPU times, topology and uptime; optional readable hwmon. |
| RAM | procfs physical memory, swap and commit fields. |
| GPU and VRAM | readable DRM and vendor sysfs attributes and optional NVIDIA SMI. |
| Storage | diskstats and sysfs backing-device information. |
| Network | procfs interface counters and sysfs link state or speed when available. |

A headless system can report CPU, memory, disk and network while exposing little GPU data. The absence of a driver, hardware counter or permission can leave an individual field unavailable. [Provider reference](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/TELEMETRY_PROVIDERS.md)

---

[Previous · SSH Configuration](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/SSH-Configuration) · [Next · Credential Management](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Credential-Management)
