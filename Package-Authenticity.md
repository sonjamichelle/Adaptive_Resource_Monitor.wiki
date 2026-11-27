[Home](./Home) / [Application Updates](./Application-Updates) / Package Authenticity

The release page provides `SHA256SUMS.txt`, a signed update manifest and a verification key. A manual SHA-256 comparison detects changes relative to the published checksum. For the built-in updater, Ed25519 authenticates the manifest with the public key pinned inside ARM. The signed metadata binds the version, app identity, architecture, package kind, filenames, sizes and hashes to a release.

ARM checks the package SHA-256 before staging and again before replacement. A release's signed notes also bind the license hash. Read the authoritative contract in [UPDATE_MECHANISM.md](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/UPDATE_MECHANISM.md).

Windows Authenticode is a separate mechanism for checking executable publishers. ARM's Ed25519 signatures cover the update manifest and the packages it references. The current packages do not apply Authenticode. For verification errors, follow [Update Problems](./Update-Problems) and retain all verification controls.

---

[Previous · Release Channels](./Release-Channels) · [Next · Recovery and Rollback](./Recovery-and-Rollback)
