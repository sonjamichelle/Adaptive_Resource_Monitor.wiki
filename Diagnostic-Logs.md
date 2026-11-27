[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Support and Troubleshooting](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Support-and-Troubleshooting) / Diagnostic Logs

Open **Settings → Diagnostics** for selectable status information and logging level. The application writes `arm.log` under `%LOCALAPPDATA%\Adaptive Resource Monitor` and rotates files there. Choose DEBUG temporarily if a maintainer requests more detail. Return to the usual level afterward.

Updater transactions live under the profile's `updates\transactions` directory. Look for the relevant transaction's `maintenance.log`, `installer.log` when Setup ran, and its status and restart records. Keep originals private and work from copies when preparing a report.

Share a narrow, sanitized excerpt that includes the approximate time, error, version and stage. Remove account names, hostnames, addresses, fingerprints, private paths, tokens, credentials and unrelated information. **Copy Application Information** in About supplies a smaller, sanitized starting point. See [Reporting Issues](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Reporting-Issues).

---

[Previous · Performance Problems](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Performance-Problems) · [Next · Known Limitations](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Known-Limitations)
