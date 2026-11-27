[Home](./Home) / [Application Updates](./Application-Updates) / Downloading Updates

After a successful check, use **View Details** for signed release notes and **Download Update** to fetch the correct installed or portable package. About displays transfer progress. ARM checks the manifest first, then compares the downloaded size and SHA-256 with the signed values.

**Cancel Download** retains a partial file. Retrying requests the remaining bytes where the server supports a valid byte-range response. If a server sends the whole file, the updater starts the content again. A completed file still needs integrity verification.

Avoid replacing cached files by hand. For network or verification problems, see [Update Problems](./Update-Problems). For a verified package you want to keep for later, see [Install Later](./Install-Later).

---

[Previous · Update Notifications](./Update-Notifications) · [Next · Installing Updates](./Installing-Updates)
