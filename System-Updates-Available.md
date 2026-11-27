[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Development Roadmap](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Roadmap) › System Updates Available

**Planned.** This per-machine feature would report information the monitored OS already exposes. It is distinct from the signed ARM application updater.

The proposed fields cover availability, count, security update count, restart-required status and last OS-reported check where reliable. Show unknown, unsupported, stale and disconnected states explicitly, and keep observations independent for each machine.

The feature uses only supported read-only status or cached OS metadata. ARM would not trigger update scans, refresh package indexes, download or install OS updates, restart services or reboot a target. The host's own tools continue to manage those actions.

[OS update reporting #14](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/issues/14) · [OS update milestone](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/milestone/12)

---

[Previous · Server and Service Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Server-and-Service-Monitoring)
