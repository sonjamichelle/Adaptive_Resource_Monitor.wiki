[Home](./Home) / [Support and Troubleshooting](./Support-and-Troubleshooting) / GPU and VRAM Telemetry Problems

A GPU can report utilization while its dedicated memory, temperature, clocks or power remain unavailable. An integrated adapter may rely on shared system memory. A headless Linux system may lack driver interfaces exposed to the SSH account.

1. Select the specific adapter in the expanded monitor and verify it is included in the device selection.
2. Compare the same engine, adapter and time window with a native tool. Overall Windows activity can reflect its busiest engine.
3. Check the relevant installed driver and, on Linux, whether the user can read the supported DRM or vendor counters. Do not change privileges merely to fill a field.
4. If a supported counter differs reproducibly, submit **Hardware Compatibility** with GPU model, driver version, platform, provider and sanitized output.

See [GPU Monitoring](./GPU-Monitoring) and [VRAM Monitoring](./VRAM-Monitoring) for the definitions.

---

[Previous · Remote Connection Problems](./Remote-Connection-Problems) · [Next · Network Monitoring Problems](./Network-Monitoring-Problems)
