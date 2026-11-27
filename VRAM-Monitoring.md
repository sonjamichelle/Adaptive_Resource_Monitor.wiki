[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Resource Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-Monitoring) / VRAM Monitoring

Dedicated memory belongs to a GPU. When the provider exposes both capacity and used memory for an included adapter, ARM can compute dedicated utilization. Machine-level dedicated totals use measured adapters with both values. Select a specific GPU in the expanded view for its own capacity and use.

Shared GPU memory is system-backed memory. Windows can show its usage and budget where exposed by WDDM. ARM presents it per adapter because several devices may share the same system budget. An integrated GPU may rely primarily on shared memory or present no useful separate dedicated total.

Linux dedicated fields require readable vendor interfaces. Missing total or used data can leave the ratio unavailable even when GPU activity works. See [GPU and VRAM Telemetry Problems](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/GPU-and-VRAM-Telemetry-Problems).

---

[Previous · RAM Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/RAM-Monitoring) · [Next · Storage I/O Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Storage-IO-Monitoring)
