[Home](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Home) › [Resource Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Resource-Monitoring) › Resource History

Live history stays in bounded in-memory series for each machine and resource. A history selector changes the time window you see; the sampling interval controls how often new data arrives. The expanded view offers longer intervals than the small displays.

Enable **Settings → History → Record persistent history** to retain samples across restarts. Select the database location, retention and maximum size. The default database is `%LOCALAPPDATA%\Adaptive Resource Monitor\history.sqlite`. A separate history worker handles SQLite reads, writes and pruning.

| State | How to interpret it |
| --- | --- |
| Valid zero | A sample measured no activity. |
| Unavailable or unsupported | The data source could not supply this value. |
| Missing sample | The graph has a gap, such as during a counter reset or while establishing a baseline. |
| Stale | The previous valid sample is displayed with its age or connection context. |
| Disconnected | The system has no current connection; earlier readings may remain visible. |

Leave recording off if you only need a live session. Closing the expanded window leaves recording running while ARM remains in the tray.

---

[Previous · Network Monitoring](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/wiki/Network-Monitoring)
