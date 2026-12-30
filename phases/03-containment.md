# Phase 3: Containment

**Goal:** Limit the damage and stop the spread without destroying evidence.

## 3.1 Choose a strategy

| Strategy | When to use | Trade-off |
|---|---|---|
| Immediate | Ransomware spreading, active exfiltration, SEV-1 | May tip off the attacker or lose data |
| Delayed | You need to observe attacker TTPs, or a threat hunt is in progress | Risk of further damage |
| Partial | A critical system can't go offline (production, healthcare) | Attacker keeps some access |

**Default:** immediate containment for any SEV-1 or SEV-2. Delayed containment needs IR Lead and Legal approval.

## 3.2 Short-term actions

- [ ] Isolate affected hosts through EDR or a VLAN/firewall rule
- [ ] Block known malicious IPs and domains at the firewall and proxy
- [ ] Disable compromised accounts. Don't delete them
- [ ] Revoke active sessions and tokens (SSO, OAuth, VPN)
- [ ] Block malicious hashes in EDR/AV
- [ ] Take a snapshot before changing any cloud or virtual machine
- [ ] Ask IT to pause scheduled tasks or deployments that could interfere

## 3.3 Long-term actions

- [ ] Patch the exploited vulnerability or apply a compensating control
- [ ] Add monitoring to all related assets
- [ ] Audit privileged accounts for persistence
- [ ] Hunt for the same IOCs and TTPs on similar assets
- [ ] Tighten firewall rules beyond the immediate incident
- [ ] Enforce MFA on affected and related accounts

## 3.4 Isolation methods

| Method | Best for | Notes |
|---|---|---|
| EDR host isolation | Single endpoint | Fastest, preserves evidence |
| VLAN segregation | Multiple hosts in one segment | Requires the network team |
| Firewall ACL block | Blocking C2 traffic | Block outbound to known bad IPs |
| DNS sinkholing | Blocking malicious domain lookups | Fast to set up, broad coverage |
| Account disable | Compromised credentials | Don't delete, so forensics are preserved |
| Cloud security group | Cloud instances | AWS Security Groups, Azure NSG, GCP firewall |

## 3.5 Communication

Notify:

- [ ] IR Lead / SOC Manager
- [ ] CISO
- [ ] Affected business unit owner
- [ ] IT Operations (for system changes)
- [ ] Legal (if PII or regulated data is involved). Confirm which reporting deadlines are running

Don't:

- Discuss the incident on unsecured channels
- Send details by regular email if email may be compromised
- Notify external parties without legal and executive approval

## 3.6 Containment log

Record every action. Example entries:

| Time (UTC) | Action | System or account | Performed by |
|---|---|---|---|
| [datetime] | Host isolated through EDR | DESKTOP-ABC123 | [Analyst] |
| [datetime] | Account disabled in AD | jsmith@example.com | [IT Admin] |
| [datetime] | Firewall rule added to block 203.0.113.10 | Perimeter firewall | [Network Engineer] |

---

**Next:** [Phase 4: Eradication](04-eradication.md) | [Back to overview](../README.md)
