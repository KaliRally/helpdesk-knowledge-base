# KB005 – Slow Computer
**Category:** Performance | **Tier:** 1 | **Avg. time:** 15–20 min

## Steps
1. When was the last restart? (`systeminfo | find "Boot Time"`) — restart if over a few days.
2. **Task Manager** (`Ctrl+Shift+Esc`): sort by CPU, Memory, Disk. Note the top process.
3. Disable unneeded **Startup apps** (Task Manager → Startup).
4. Free disk space: keep 15%+ free. Run *Disk Cleanup* or Storage Sense.
5. Check for pending Windows Updates and restart to finish them.
6. Run a full antivirus scan (Microsoft Defender).
7. Check disk health: `wmic diskdrive get status`; look for disk errors in Event Viewer.

## Escalate if
Hardware failure signs (disk errors, overheating), RAM consistently maxed out (upgrade request), or suspected malware.
