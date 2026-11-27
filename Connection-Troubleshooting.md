[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Remote Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Remote-Monitoring) / Connection Troubleshooting

1. In **Manage Remote Targets**, confirm the intended host, SSH port, Linux profile and user. Use **Test connection** and read the displayed result.
2. For an authentication failure, confirm account access and the selected password or key. Replace a saved value through the profile editor if required.
3. For a timeout, verify reachability from the Windows workstation and confirm the SSH service with its administrator. Adjust the profile timeout if a legitimate connection is slow.
4. For a new or changed key, obtain the current fingerprint independently. Investigate an unexpected change first. Forget an old pin and approve its replacement only after verification.
5. For stale readings with an otherwise reachable host, confirm Bash and readable counters, sampling interval and collection status. Enable retry for transient outages if appropriate.

A Windows profile shows a planned connection type in this release. [Windows Monitoring Agent](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Windows-Monitoring-Agent) describes future development. Share sanitized details through [Reporting Issues](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Reporting-Issues) if the failure persists.

---

[Previous · Credential Management](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Credential-Management)
