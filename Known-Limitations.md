[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Support and Troubleshooting](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Support-and-Troubleshooting) / Known Limitations

| Area | Present boundary |
| --- | --- |
| Desktop | Published native Windows x64. Linux and macOS desktop versions are roadmap items. |
| Remote collection | Linux over SSH is available. The Windows/Windows Server agent is planned. |
| Hardware | Device-specific counters depend on OS, permissions, hardware and driver support. Missing readings are shown as unavailable or left as gaps. |
| History | Recorded history is optional and constrained by size and retention. In-memory history is session-local. |
| Platform services | Service health, operating system update status, gateway, mobile and dedicated display clients are planned or conditional. |
| Package signing | Update authenticity uses signed manifests and SHA-256. The current Windows packages do not use Authenticode. |
| Maturity | The public Windows release is Beta. Check its release notes for the exact shipped scope. |

Refer to [Development Roadmap](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Roadmap) for status and dependencies. Report unexpected behavior in a supported configuration through [Reporting Issues](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Reporting-Issues).

---

[Previous · Diagnostic Logs](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Diagnostic-Logs) · [Next · Reporting Issues](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Reporting-Issues)
