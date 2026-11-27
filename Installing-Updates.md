[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Application Updates](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Application-Updates) › Installing Updates

1. Check for and download the update in About. Confirm the verified target version and review the signed release notes.
2. Choose **Install Update** and approve the confirmation. If the license changed, ARM retrieves the matching source-license text, checks its signed hash and requests acceptance before shutting down.
3. The independent maintenance program waits for ARM to save its state and exit. It re-verifies the package and displays progress while the installer or portable replacement runs.
4. The launcher checks installed files and build identity, then restarts ARM in the same user session. Enabled monitoring connections restore according to their profiles.
5. The restarted process acknowledges readiness. **View Changelog** opens the release notes path and clears the success notice while the completion record remains available.

![Maintenance launcher checking a verified package before installation during the previous Beta upgrade](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/raw/branch/main/docs/screenshots/installation-progress-v0.8.4.4.png)

See [Recovery and Rollback](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Recovery-and-Rollback) if the process reports a failure or an interruption.

---

[Previous · Downloading Updates](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Downloading-Updates) · [Next · Install Later](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Install-Later)
