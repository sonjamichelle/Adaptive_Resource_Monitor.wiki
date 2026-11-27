[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Development Roadmap](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Roadmap) / Server and Service Monitoring

**Planned.** The roadmap adds optional read-only availability checks for explicitly configured services. Examples include Apache, Nginx, IIS, Jenkins, Gitea, SSH, databases, media services and a configured HTTP, HTTPS or TCP endpoint. A running service and a reachable endpoint can disagree.

Machine uptime comes from boot time. Service uptime uses a reliable activation or process timestamp. Observed availability counts checks with known outcomes, with missing coverage kept visible. Planned outage and recovery notices follow observed transitions. ARM would report state without administering, repairing or restarting services.

Initial scope uses Windows and Linux SSH targets. Other clients would consume the same shared model as their providers become available. [Service collection #10](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/issues/10) · [Transitions #11](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/issues/11) · [Services milestone](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/milestone/2)

---

[Previous · Dedicated Hardware Monitoring Displays](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Dedicated-Hardware-Monitoring-Displays) · [Next · System Updates Available](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/System-Updates-Available)
