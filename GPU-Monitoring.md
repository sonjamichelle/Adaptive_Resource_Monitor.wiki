[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Resource Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-Monitoring) › GPU Monitoring

On Windows, DXGI provides adapter identity and WDDM exposes engine activity. ARM can use NVIDIA NVML where the driver makes it available, matching it to the adapter. Where supported, the detailed view can distinguish engines such as 3D, decode, encode and compute. A WDDM summary reflects the busiest observed engine, and the machine GPU percentage is the maximum of the included GPUs.

An integrated GPU and a discrete GPU can both appear. Inspect each by selecting the adapter in the expanded monitor. Device selections under **Settings → Monitoring → GPUs** change which devices contribute to local readings. A blank selection uses automatic detection.

Linux uses readable DRM/vendor sysfs values and optional NVIDIA tooling. Temperature, power, clocks and fan data depend on hardware and drivers. Check [GPU and VRAM Telemetry Problems](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/GPU-and-VRAM-Telemetry-Problems) before interpreting a missing reading.

---

[Previous · CPU Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/CPU-Monitoring) · [Next · RAM Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/RAM-Monitoring)
