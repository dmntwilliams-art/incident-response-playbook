# Ransomware Response Checklist

> **SEV-1. Activate the IR team immediately.**

## First 15 minutes

- [ ] Confirm ransomware activity (encrypted files, ransom note, EDR alert)
- [ ] Identify affected hosts: how many and which segments
- [ ] Isolate affected hosts from the network (EDR isolation or pull the cable)
- [ ] Page the IR Lead and SOC Manager
- [ ] Leave affected systems powered on. Rebooting destroys memory evidence
- [ ] Start a timestamped log of every action, including the time of discovery

## First hour

- [ ] Identify the variant (ransom note, file extension, hash lookup)
- [ ] Find Patient Zero: which host was infected first
- [ ] Identify the initial infection vector (phishing, RDP brute force, vulnerable software)
- [ ] Scan network shares for encrypted files to find the blast radius
- [ ] Check for exfiltration before encryption. Many groups use double extortion
- [ ] Isolate network shares and backup systems
- [ ] Block C2 domains and IPs at the firewall
- [ ] Disable affected accounts. Don't delete them
- [ ] Notify the CISO, executive leadership, and Legal

## Containment

- [ ] All affected endpoints isolated
- [ ] Network shares offline or restricted
- [ ] Backup systems isolated
- [ ] RDP disabled or restricted if it was the attack vector
- [ ] Privileged accounts audited and suspicious ones disabled
- [ ] Domain controllers checked for compromise
- [ ] Cloud environments checked for lateral movement

## Investigation

- [ ] Memory dumps collected before any changes
- [ ] SIEM logs exported, starting at least 72 hours before detection. Go back further if initial access was earlier
- [ ] EDR telemetry and process tree pulled from Patient Zero
- [ ] Email logs checked for phishing delivery
- [ ] VPN and authentication logs checked for unauthorized access
- [ ] Attacker TTPs mapped to MITRE ATT&CK
- [ ] All compromised accounts and systems identified
- [ ] Exfiltration confirmed or ruled out (DLP, proxy, firewall egress logs)

## Eradication

- [ ] All encrypted systems identified
- [ ] Ransomware payload and artifacts removed
- [ ] Persistence removed (scheduled tasks, services, registry keys)
- [ ] Compromised credentials rotated
- [ ] Initial access vector closed
- [ ] Remaining systems scanned for indicators of compromise

## Recovery

- [ ] Clean backup identified and confirmed to predate the first access, not only the encryption
- [ ] Backup integrity verified
- [ ] Restored in isolation and scanned before reconnecting
- [ ] Systems patched before returning to the network
- [ ] Normal operations confirmed with the business owner
- [ ] Enhanced monitoring active for at least 72 hours

## Notifications

| Who | When | By whom |
|---|---|---|
| IR Lead / CISO | Immediately | Analyst |
| Executive leadership | Within 1 hour | IR Lead |
| Legal | Within 1 hour | IR Lead |
| Cyber insurance carrier | Within 24 hours, or sooner if the policy says so | Legal / CISO |
| Law enforcement (FBI IC3) | Optional, discuss with Legal | CISO |
| Regulators | Per the [regulatory deadlines](../phases/01-preparation.md#16-legal-and-regulatory-prep) | Legal |
| Affected customers | Per legal guidance | Legal / Communications |

## Don't

- Reboot infected systems before memory is captured
- Pay the ransom without legal and executive approval. Payments to sanctioned groups can break the law
- Delete the ransom note. It has forensic value
- Restore from backup before the threat is eradicated
- Use regular email if email may be compromised
- Make public statements without Legal and PR approval

## Resources

- [No More Ransom](https://www.nomoreransom.org/): free decryptors
- [ID Ransomware](https://id-ransomware.malwarehunterteam.com/): identify the variant
- [CISA StopRansomware](https://www.cisa.gov/stopransomware)
- [FBI IC3](https://www.ic3.gov/): report an incident

---

[Back to overview](../README.md)
