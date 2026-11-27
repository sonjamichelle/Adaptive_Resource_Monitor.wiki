[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) / [Developer Documentation](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Developer-Documentation) / Building from Source

Use native Windows x64 with Python 3.12 and Inno Setup 7. From the repository root with the development environment created:

~~~powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-build.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\.venv\Scripts\python.exe tools\build_windows.py --iscc 'C:\Program Files\Inno Setup 7\ISCC.exe' --output .\release\candidate
.\.venv\Scripts\python.exe tests\windows_gui.py --package .\release\candidate --portable-only
Get-FileHash .\release\candidate\*.zip, .\release\candidate\*.exe -Algorithm SHA256
~~~

Use the actual local ISCC.exe path. The build script freezes the payload, embeds the version metadata, produces the portable ZIP and runs Setup compilation. The existing official build pipeline adds its signed manifest and build receipt. An installer-mode validation requires an appropriately disposable environment with no production installation sharing its app ID. [Build reference](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/src/branch/main/BUILD.md)

---

[Previous · Development Environment](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Development-Environment) · [Next · Automated Testing](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Automated-Testing)
