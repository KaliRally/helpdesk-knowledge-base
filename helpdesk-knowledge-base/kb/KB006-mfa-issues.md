# KB006 – Multi-Factor Authentication (MFA) Problems
**Category:** Security | **Tier:** 1 | **Avg. time:** 10 min

## Common causes
- New phone / Authenticator app reinstalled
- Phone time out of sync (codes rejected)
- Not receiving push notifications

## Steps
1. **Verify identity** carefully — MFA resets are a top target for social engineering.
2. Phone time: set to automatic date/time.
3. Push not arriving: check notifications allowed, battery saver off, internet on phone.
4. New phone: in the admin center, *Require re-register MFA* for the user, then walk them through https://aka.ms/mysecurityinfo.
5. Confirm sign-in works before closing.

## Security red flag
User receives MFA prompts they did **not** start → tell them to **deny**, reset their password, and escalate to Security immediately.
