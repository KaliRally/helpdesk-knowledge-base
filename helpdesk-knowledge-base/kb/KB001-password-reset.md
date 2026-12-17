# KB001 – Password Reset & Account Lockout
**Category:** Accounts | **Tier:** 1 | **Avg. time:** 5 min

## Symptoms
- "Your account has been locked out" or "password is incorrect"
- User forgot password or it expired

## Before you start
**Verify identity** per policy (employee ID, manager name, callback to number on file). Never reset a password for an unverified caller.

## Steps
1. Open **Active Directory Users and Computers** (or Entra ID / M365 admin center for cloud accounts).
2. Find the user and check: Enabled? Locked out? Password last set?
3. If **locked**: Account tab → check *Unlock account*. Ask the user about saved passwords on phones (old password on a mobile mail app is the #1 cause of repeat lockouts).
4. If **reset needed**: right-click → *Reset Password* → set temporary password → check *User must change password at next logon*.
5. Give the temporary password securely (phone, not email).
6. Stay on the line while the user logs in and sets a new password.

## Escalate if
- Account is disabled (may be HR-related)
- Lockouts repeat within an hour after updating devices (possible attack)

## Close-out note example
> Verified user via employee ID + manager. Account locked (bad pw on phone). Unlocked, reset pw, user changed at logon and updated phone mail app. Confirmed working.
