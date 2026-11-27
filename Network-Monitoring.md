[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Resource Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-Monitoring) › Network Monitoring

**Network IN (RX)** is received traffic and is green by default. **Network OUT (TX)** is sent traffic and is red by default. They share one automatic or fixed scale per graph. Throughput is in bytes per second, with units such as KiB/s and MiB/s. Network link speed and throughput are distinct quantities.

Choose a particular interface in the expanded monitor, or filter included adapters under **Settings → Monitoring → Interfaces** for local collection. For remote networks, use the corresponding profile. Automatic selection favors physical interfaces and avoids overlapping loopback, VPN and bridge layers where the provider can classify them.

A VPN, bridge or virtual switch may count the same traffic at more than one layer. Select one layer of each path to investigate. Earlier combined-only records remain useful in measurements, with gaps in direction-specific graphs.

![Measurement view showing independently colored network IN and OUT traces](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/raw/branch/main/docs/screenshots/resource-and-hardware-details.png)

---

[Previous · Storage I/O Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Storage-IO-Monitoring) · [Next · Resource History](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-History)
