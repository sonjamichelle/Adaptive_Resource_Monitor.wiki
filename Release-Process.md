[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) / Release Process

| Stage | What it establishes |
| --- | --- |
| Successful build | Tests, packaging and applicable native validation finish for a particular source commit. |
| Verified archived candidate | Exact build number, commit, version, hashes and signature are verified. A candidate remains eligible for an authorization decision. |
| Public publication | An authorized job promotes that exact archive and verifies all anonymous download bytes and signatures. |
| Production acceptance | The running application completes the supported upgrade path and preserves its settings and monitoring behavior. |

~~~mermaid
flowchart LR
    SRC["Authoritative source revision"] --> BUILD["Automated and native tests"]
    BUILD --> ARC["Build, sign and archive"]
    ARC --> VERIFY["Verify pinned archive"]
    VERIFY --> AUTH["Explicit release authorization"]
    AUTH --> PUB["Publish and verify downloads"]
    PUB --> PROD["Production acceptance"]
~~~

A source reference can remain open while acceptance is pending. [Release workflow](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/RELEASE_PROCESS.md) · [Issue lifecycle](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/ISSUE_MANAGEMENT.md)

---

[Previous · Jenkins and CI-CD](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Jenkins-and-CI-CD) · [Next · Wiki Maintenance](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Wiki-Maintenance)
