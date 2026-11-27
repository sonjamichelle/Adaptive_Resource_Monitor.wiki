[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Resource Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-Monitoring) / CPU Monitoring

CPU shows utilization over the sampling interval. The overall line answers how busy the machine was over that interval. In the expanded monitor, select an identified logical processor or CPU device to inspect available individual readings and reported frequency. CPU topology can differ between physical cores and logical processors.

Windows uses psutil CPU times plus reported topology and frequency. Linux uses procfs time deltas, processor information and readable hwmon where applicable. Frequency, thermal and power counters can be unavailable. Frequency measures clock rate and may change independently of CPU busy time.

Use the first few samples to establish a baseline. A reset or long interruption leaves a gap. Compare readings on the same machine and over comparable intervals. [Resource History](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-History) explains status and gaps.

---

[Next · GPU Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/GPU-Monitoring)
