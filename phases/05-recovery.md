# Phase 5: Recovery

**Goal:** Return systems to normal operations safely and confirm the environment is clean.

## 5.1 Prerequisites

Don't start recovery until all of these are true:

- [ ] Root cause identified and documented
- [ ] Attacker artifacts and persistence mechanisms removed
- [ ] Exploited vulnerability patched or mitigated
- [ ] Affected credentials rotated
- [ ] Enhanced monitoring in place on affected systems
- [ ] Legal and compliance notified (if required)
- [ ] Business owner has approved the return to service

## 5.2 Restoration steps

1. Identify a clean backup from before the compromise date.
2. Restore it in an isolated environment first.
3. Check backup integrity and scan for malware.
4. Apply all security patches.
5. Reconnect to the network with enhanced monitoring on.
6. Monitor closely for at least 72 hours.
7. Confirm normal operations with the system owner.

## 5.3 Credentials and access

- [ ] Compromised passwords reset
- [ ] MFA re-enrolled on affected accounts
- [ ] API keys and service account credentials rotated
- [ ] OAuth tokens and SSO sessions revoked and reissued
- [ ] Privileged access reviewed and unneeded accounts removed
- [ ] Privileged access management (PAM) audit completed

## 5.4 Monitoring

Watch recovered systems for at least 72 hours.

| What to monitor | Tool | Alert on |
|---|---|---|
| Process execution | EDR | Anomalous or new processes |
| Network connections | SIEM / NDR | C2 IOCs, new external connections |
| Authentication | SIEM | Failed logins, off-hours access |
| File system changes | EDR / FIM | Changes to system directories |
| Cloud resource changes | CloudTrail / Activity Logs | New IAM, compute, or storage events |

## 5.5 Communication

**Internal**

- [ ] Executives told that systems are restored
- [ ] Affected business units briefed on what happened and what was done
- [ ] IR ticket updated with closure details

**External (if it applies)**

- [ ] Regulatory reports confirmed as filed on time. These clocks start at discovery or when the incident is judged material, **not** at recovery. See [Phase 1, section 1.6](01-preparation.md#16-legal-and-regulatory-prep)
- [ ] Follow-up reports sent to regulators
- [ ] Affected customers notified as required
- [ ] Cyber insurance carrier given the incident documentation
- [ ] Law enforcement updated if a crime was involved (FBI IC3, CISA)

## 5.6 Final validation

- [ ] All systems restored and working
- [ ] Business functions back to normal
- [ ] No further malicious activity detected
- [ ] All IOCs still blocked
- [ ] Enhanced monitoring active
- [ ] Stakeholders notified
- [ ] Incident ticket ready to close

---

**Next:** [Phase 6: Lessons Learned](06-lessons-learned.md) | [Back to overview](../README.md)
