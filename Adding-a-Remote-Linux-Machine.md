[Home](./Home) / [Remote Monitoring](./Remote-Monitoring) / Adding a Remote Linux Machine

1. Open **Remote Targets → Manage Remote Targets** from the tray, then choose **Add**.
2. Set a display name such as **Lab Linux**. Enter your authorized host and port. A documentation example is `linux.example.test`, port `22`, account `monitor`.
3. Choose **Linux**, then **Password** or **Private key**. Private key authentication includes the key-file picker and a passphrase when required. Saved secrets use Windows Credential Manager.
4. Save the initially disabled profile. Select **Test connection** to request the SSH key and one telemetry sample.
5. Obtain the true fingerprint separately from the system or its administrator. Compare it with the prompt, then choose **Approve SSH host key** for a matching fingerprint. Test again.
6. Choose **Connect** or edit the profile to enable monitoring. Check the machine in the monitor dropdown to show it.

![Remote target editor with a generic host, SSH username, and authentication controls](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/raw/branch/main/docs/screenshots/add-linux-machine.png)
![Manage Remote Targets dialog with generic example profiles and testing and trust actions](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/raw/branch/main/docs/screenshots/manage-remote-targets.png)

See [SSH Configuration](./SSH-Configuration) for prerequisites and [Connection Troubleshooting](./Connection-Troubleshooting) for failures.

---

[Next · SSH Configuration](./SSH-Configuration)
