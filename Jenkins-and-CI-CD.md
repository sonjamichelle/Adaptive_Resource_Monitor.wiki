[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) › Jenkins and CI/CD

The public-facing workflow starts with a source revision. Jenkins validates the version, runs regressions and native checks, builds the Windows distribution and archives the tested artifacts. Signing, package identity and SHA-256 verification bind that archive to its source and build number.

Authorized publication selects that exact archive. The release job verifies it without rebuilding, publishes the signed attachments and verifies anonymous readback. Production self-update follows through the installed application, with its completion record kept as acceptance evidence.

Documentation changes use the checkout and version path rather than application packaging. Native wiki edits have a separate Git history. The [canonical Jenkins endpoint](https://phantom.zapto.org:8080/jenkins/) requires authorized access for restricted jobs and artifacts. Public downloads and signed metadata are available from [Gitea releases](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/releases).

---

[Previous · Versioning](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Versioning) · [Next · Release Process](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Release-Process)
