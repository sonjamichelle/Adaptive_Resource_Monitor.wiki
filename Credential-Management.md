[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Remote Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Remote-Monitoring) / Credential Management

ARM stores saved passwords and optional key passphrases in Windows Credential Manager. Its profile holds a reference, plus the private key's path when applicable. Keep settings, private keys and credential exports out of public reports.

To replace a secret, edit the target, enter the new secret and save. Leaving the secret field blank keeps the prior saved value unless **Remove saved secret** is checked. ARM removes an old credential entry when no other profile still uses it. Removing a machine removes its profile and unused secret reference. Manage SSH trust separately.

Use **Forget SSH host key** only when intentionally retiring trust or rotating a verified key. Verify any replacement fingerprint before approving it. [Connection Troubleshooting](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Connection-Troubleshooting) covers trust failures.

---

[Previous · Linux Telemetry](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Linux-Telemetry) · [Next · Connection Troubleshooting](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Connection-Troubleshooting)
