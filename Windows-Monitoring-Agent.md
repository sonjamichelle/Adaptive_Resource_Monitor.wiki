[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Development Roadmap](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Roadmap) / Windows Monitoring Agent

**Planned.** A small headless Windows service would expose read-only telemetry to authorized clients on Windows, Linux or macOS without a logged-in desktop session. Service installation is independent of the ARM desktop app. Sample once on the host, retain bounded buffers and serve multiple authorized clients.

Evaluate a least-privilege service account, authenticated TLS, explicit enrollment, per-client revocation and a bounded, versioned telemetry protocol. Keep its access private by default. Test unattended startup, Windows Server Core separately from desktop environments, and local and remote counter availability before claiming compatibility.

[Agent development #4](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/issues/4) · [Agent milestone](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/milestone/5)

---

[Previous · Native Linux Application](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Native-Linux-Application) · [Next · Native macOS Application](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Native-macOS-Application)
