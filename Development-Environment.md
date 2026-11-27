[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) › Development Environment

Use native Windows x64 for the current desktop client. Install native x64 Python 3.12. Add Inno Setup 7 only when you need to produce a Windows installer.

~~~powershell
git clone https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor.git
cd Adaptive_Resource_Monitor
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe monitor.pyw
~~~

A direct source launch uses the current user's regular app profile. Use the isolated Windows harness for development checks where an active installation or data must be preserved. See [Automated Testing](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Automated-Testing) and [BUILD.md](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/BUILD.md).

---

[Previous · Source Code Organization](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Source-Code-Organization) · [Next · Building from Source](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Building-from-Source)
