[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) / Automated Testing

Run `python -m unittest discover -s tests -v` in the development environment for model, provider and update regressions. It covers telemetry semantics, history and calculation behavior, update identity and authentication, and validation before replacement.

Use `python tests\windows_gui.py` for native Windows scenarios. It launches a separate desktop and temporary profile. The `--short` path covers core behavior for CI. The package mode can verify the frozen portable payload and executable metadata. Use a disposable test environment for installer interaction and recovery exercises.

Acceptance checks compare the intended release to the exact archived artifact and verify the supported production entry point. Verify an actual automatic shutdown and restart, the transaction result, preservation of the profile and reconnection of enabled targets. Remove disposable validation artifacts and retain relevant evidence privately. See [Release Process](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Release-Process).

---

[Previous · Building from Source](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Building-from-Source) · [Next · Versioning](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Versioning)
