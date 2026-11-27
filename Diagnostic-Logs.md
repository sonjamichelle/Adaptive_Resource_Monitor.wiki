[Home](./Home) / [Support and Troubleshooting](./Support-and-Troubleshooting) / Diagnostic Logs

Open **Settings → Diagnostics** for selectable status information and logging level. The application writes `arm.log` under `%LOCALAPPDATA%\Adaptive Resource Monitor` and rotates files there. Choose DEBUG temporarily if a maintainer requests more detail. Return to the usual level afterward.

Updater transactions live under the profile's `updates\transactions` directory. Look for the relevant transaction's `maintenance.log`, `installer.log` when Setup ran, and its status and restart records. Keep originals private and work from copies when preparing a report.

Share a narrow, sanitized excerpt that includes the approximate time, error, version and stage. Remove account names, hostnames, addresses, fingerprints, private paths, tokens, credentials and unrelated information. **Copy Application Information** in About supplies a smaller, sanitized starting point. See [Reporting Issues](./Reporting-Issues).

---

[Previous · Performance Problems](./Performance-Problems) · [Next · Known Limitations](./Known-Limitations)
