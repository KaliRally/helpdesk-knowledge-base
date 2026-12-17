# KB002 – No Internet / Network Connectivity
**Category:** Network | **Tier:** 1 | **Avg. time:** 10–15 min

## Ask first
- One user or many? (Many = possible outage → escalate fast)
- Wired or Wi-Fi? Any recent changes or moves?

## Work up the OSI layers
| Step | Check | Command / action |
|---|---|---|
| 1 Physical | Cable plugged in, Wi-Fi on, airplane mode off | Look at link lights |
| 2 IP | Valid IP? 169.254.x.x = DHCP failure | `ipconfig /all` → `ipconfig /release` + `/renew` |
| 3 Gateway | Can reach router? | `ping <default gateway>` |
| 4 Internet | Reach outside by IP? | `ping 8.8.8.8` |
| 5 DNS | Names resolve? | `nslookup microsoft.com`, `ipconfig /flushdns` |
| 6 App | Only one site/app failing? | Try another browser, clear cache, check proxy |

**Quick fixes:** restart the PC, forget and rejoin Wi-Fi, run *Network troubleshooter*, `netsh winsock reset` (requires restart).

## Escalate if
- Multiple users affected, gateway unreachable, or switch port suspected → Network team with your test results attached.
