# Sample Resolved Tickets

---
### INC-1001 | P3 | Password / Lockout
**User:** Sales rep (remote) **Channel:** Phone
**Issue:** Locked out of laptop after password expired over the weekend.
**Troubleshooting:** Verified identity (employee ID + manager). AD showed account locked; 15 bad attempts from mobile device. Old password still saved in phone mail app.
**Resolution:** Unlocked account, reset temp password, user changed at logon. Walked user through updating password on phone.
**Time:** 8 min | **Follow-up:** None. Linked KB001.

---
### INC-1002 | P2 | Network
**User:** Finance team (4 users) **Channel:** Walk-up
**Issue:** No internet for all users in Finance pod.
**Troubleshooting:** All 4 PCs showing 169.254.x.x addresses. Other floors fine. Switch in pod closet showed no uplink light.
**Resolution:** Escalated to Network team with test results (ipconfig output, affected ports). Network team replaced faulty uplink cable. Confirmed all 4 users received valid IPs and could browse.
**Time:** 35 min | **Follow-up:** Sent outage-resolved email to team.

---
### INC-1003 | P4 | Printer
**User:** HR coordinator **Channel:** Ticket portal
**Issue:** Documents stuck in queue, printer shows "Ready".
**Troubleshooting:** Others could print → issue local to PC. Queue showed one 400-page job stuck in "Error".
**Resolution:** Stopped spooler, cleared spool folder, restarted spooler. Test page printed.
**Time:** 10 min | Linked KB003.

---
### INC-1004 | P3 | Performance
**User:** Marketing designer **Channel:** Chat
**Issue:** "Computer is super slow."
**Troubleshooting:** Uptime 23 days. Task Manager: 94% memory, Disk 100%. C: drive 4% free. 12 startup apps enabled.
**Resolution:** Restarted, disabled 8 startup apps, cleared 18 GB temp files, moved old project files to OneDrive. Memory now 55%. Submitted RAM upgrade request (8 GB → 16 GB) as user runs design software.
**Time:** 25 min | **Follow-up:** Checked in next day — user confirmed improvement.
