[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Resource Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-Monitoring) / RAM Monitoring

RAM refers to physical memory. ARM uses **total minus available** for physical used memory. Available memory includes what the operating system can reclaim under its own accounting. The utilization percentage is physical used divided by physical total.

The detailed view may show Windows commit and pagefile counters or Linux commit and swap fields. These describe virtual-memory backing and use different totals. An increase in commit does not necessarily mean resident RAM rose by the same amount.

Compare ARM with a native tool using the same definition, machine and sample time. Give missing fields their own interpretation. Read [CPU Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/CPU-Monitoring) for sample deltas and [VRAM Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/VRAM-Monitoring) for GPU memory.

---

[Previous · GPU Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/GPU-Monitoring) · [Next · VRAM Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/VRAM-Monitoring)
