[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) › Application Architecture

ARM keeps GUI rendering on one Qt event loop. Each local provider or remote target has a supervised worker with its own sampling schedule and counter baseline. Workers send timestamped observations to the GUI-owned model through queued signals. A separate history worker handles optional SQLite operations.

~~~mermaid
flowchart LR
    WIN["Windows local providers"] --> WORK["Supervised collectors"]
    LIN["Linux SSH channels"] --> WORK
    WORK --> MODEL["Qt-owned telemetry model"]
    MODEL --> VIEW["Tray, hover and expanded views"]
    MODEL --> HIST["Optional SQLite history worker"]
    CFG["Per-user preferences and trust"] --> WORK
    CFG --> VIEW
    REL["Public signed releases"] --> UP["Update panel and maintenance launcher"]
    UP --> APP["Verified app replacement and restart"]
~~~

Windows collectors cover native performance counters and hardware-specific data. Linux collectors send a fixed read-only script over persistent SSH channels. Machine, device and metric identities remain distinct. First observations, counter resets and stale data use availability and time information rather than fabricated zeros.

Settings, SSH trust and optional recording remain separate from app deployment. Updates check a pinned public signature and package hashes and hand off to an independent maintenance executable. See [architecture notes](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/ARCHITECTURE.md) and [Source Code Organization](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Source-Code-Organization).

---

[Next · Technology Stack](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Technology-Stack)
