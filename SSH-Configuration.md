[Home](./Home) / [Remote Monitoring](./Remote-Monitoring) / SSH Configuration

The Linux host needs a reachable SSH server, an authorized account, Bash, procfs and readable sysfs. Configure the actual service port; ARM defaults to 22. Users can choose password or private-key authentication. Use a key readable by your Windows user and provide its passphrase when required. Root access is unnecessary for ordinary counters.

The target timeout is adjustable from 2 to 30 seconds. A profile also has a sampling interval and **Reconnect automatically**. With retry enabled, transient failures use bounded backoff. An authentication error, unknown key or changed key requires a person to resolve it.

Approve only a fingerprint you obtained and checked independently. The collector sends a fixed read-only program and sampling requests over the existing encrypted connection. See [Credential Management](./Credential-Management) and [remote monitoring details](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/REMOTE_MONITORING.md).

---

[Previous · Adding a Remote Linux Machine](./Adding-a-Remote-Linux-Machine) · [Next · Linux Telemetry](./Linux-Telemetry)
