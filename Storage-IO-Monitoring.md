[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Resource Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-Monitoring) / Storage I/O Monitoring

Disk I/O depicts the movement of bytes per second. The disk display can show combined throughput, reads or writes. Use the expanded monitor to select a disk and view the measured breakdown. The **Disks** filter under Monitoring controls local devices used in totals. Remote profiles provide their own device selections.

Windows uses physical drive counters; Linux includes whole devices with the backing device ARM recognizes. Active time, where available, describes busy time rather than capacity or throughput. A valid observation of no activity is zero; an unavailable measurement is labeled or omitted from the trace.

Automatic scaling uses the displayed interval and rounds the maximum to the next power of two. A fixed display reference makes comparisons consistent between views. Sustained throughput beyond the chosen range can clip the plot. See [Resource History](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-History).

---

[Previous · VRAM Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/VRAM-Monitoring) · [Next · Network Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Network-Monitoring)
