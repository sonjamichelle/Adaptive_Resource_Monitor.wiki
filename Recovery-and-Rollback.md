[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Application Updates](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Application-Updates) / Recovery and Rollback

The maintenance launcher journals its work and holds the previous app files until a new process confirms readiness. If replacement or restart fails, it can restore the previous application files and installer registration. An interrupted update can recover through the independently staged per-user Windows startup action.

1. Allow the maintenance process to finish. Review the result in **About → Application Update**.
2. Keep your settings, SSH trust, history and the transaction records. Inspect `maintenance.log` and, for the installer, `installer.log` under the transaction folder. See [Diagnostic Logs](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Diagnostic-Logs).
3. If automatic restore reports failure, exit ARM normally before recovery. Use the previous verified installer for an installed copy or restore a previous verified portable payload. Preserve the per-user data directory. Seek support if files remain locked or a version mismatch persists.

Use [Package Authenticity](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Package-Authenticity) to check any recovery package. If reporting, share sanitized error details and transaction status rather than the raw transaction directory.

---

[Previous · Package Authenticity](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Package-Authenticity)
