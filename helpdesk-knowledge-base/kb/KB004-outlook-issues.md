# KB004 – Outlook Not Opening or Not Syncing
**Category:** Microsoft 365 | **Tier:** 1 | **Avg. time:** 15 min

## Steps
1. Check **Outlook on the web** (outlook.office.com). If it works there, the problem is the desktop app.
2. Check the Microsoft 365 **Service health** page for outages.
3. Bottom of Outlook: does it say *Working Offline* or *Disconnected*? Send/Receive tab → toggle *Work Offline*.
4. Start in safe mode: `Win+R` → `outlook.exe /safe`. If it works, disable add-ins (File → Options → Add-ins).
5. Mailbox full? Check size in File → Info; archive or empty Deleted Items.
6. Repair the profile: Control Panel → Mail → Show Profiles → create a new profile.
7. Last resort: Office Quick Repair (Settings → Apps → Microsoft 365 → Modify).

## Escalate if
Web mail also fails for this user only (license/mailbox issue) → M365 admin / Tier 2.
