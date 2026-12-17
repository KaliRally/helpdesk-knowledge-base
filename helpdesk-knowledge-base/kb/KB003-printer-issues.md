# KB003 – Printer Not Printing
**Category:** Hardware | **Tier:** 1 | **Avg. time:** 10 min

## Steps
1. Check the obvious: powered on, paper, toner, no error on the printer display, no paper jam.
2. Can others print to it? If **no** → printer/network issue. If **yes** → user's PC.
3. On the PC: *Settings → Bluetooth & devices → Printers*. Is the right printer set as default? Is it "Offline"?
4. Open the queue and cancel stuck jobs.
5. **Clear the print spooler** (admin):
   ```
   net stop spooler
   del /Q /F %systemroot%\System32\spool\PRINTERS\*
   net start spooler
   ```
6. Print a test page. If still failing, remove and re-add the printer (or reinstall the driver from the manufacturer).

## Escalate if
Hardware errors (fuser, hardware fault codes) → vendor/facilities; print server issues → Tier 2.
