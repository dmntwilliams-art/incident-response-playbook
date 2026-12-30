# Unauthorized Access Response Checklist

Covers brute force, credential stuffing, stolen credentials, insider threat, and privilege escalation.

## First 15 minutes

- [ ] Identify affected accounts and systems
- [ ] Confirm the access isn't legitimate, such as a user in a new location
- [ ] Find out if access is ongoing or historical
- [ ] Disable the compromised account. Don't delete it
- [ ] Revoke all active sessions
- [ ] Notify the IR Lead
- [ ] Start logging actions with timestamps

> **If you suspect an insider,** talk to the IR Lead, HR, and Legal before you alert the user or disable the account, unless damage is happening now.

## Investigation

**Account activity**

- [ ] Authentication logs for the last 7 to 30 days
- [ ] Source IPs: internal, VPN, or external
- [ ] Off-hours or unusual geographic access
- [ ] Files accessed, downloaded, or changed
- [ ] Emails sent or forwarded
- [ ] New accounts or rules created
- [ ] Privilege escalation attempts
- [ ] Cloud resource access

**Attack vector**

- [ ] Brute force: review failed logins
- [ ] Credential stuffing: check Have I Been Pwned
- [ ] Phishing: look for an earlier phishing incident
- [ ] Insider threat: check user behavior analytics
- [ ] MFA bypass: check for MFA fatigue, SIM swap, session theft, or legacy authentication
- [ ] Compromised vendor or third-party account

**Scope**

- [ ] One account or several
- [ ] Lateral movement to other systems or accounts
- [ ] Privileged or admin accounts accessed
- [ ] Cloud resources accessed or changed (AWS, Azure, GCP)
- [ ] Data downloaded or exfiltrated

## Containment

- [ ] Affected accounts disabled
- [ ] Active sessions and tokens revoked
- [ ] VPN access revoked
- [ ] Source IPs blocked (if external)
- [ ] MFA enforced or re-enrolled
- [ ] Accounts created by the attacker disabled
- [ ] Unauthorized email forwarding rules removed
- [ ] Cloud IAM reviewed and suspicious permissions revoked

## Eradication

- [ ] Access vector closed
- [ ] Attacker-created accounts removed after evidence is saved
- [ ] Unauthorized firewall rules and access policies reverted
- [ ] Affected credentials reset
- [ ] Legacy authentication disabled if exploited (NTLM, Basic Auth)
- [ ] Unauthorized OAuth apps removed

## Recovery

- [ ] Legitimate user re-enrolled in MFA
- [ ] Account re-enabled with new credentials
- [ ] User briefed on what happened and what to watch for
- [ ] Extra alerting on the account for 30 days
- [ ] Insider threat: HR and Legal agree before access is restored

## Notifications

| Scenario | Notify |
|---|---|
| PII or sensitive data accessed | Legal, CISO, Compliance |
| Executive or admin account hit | CISO, executive leadership |
| Insider threat suspected | HR, Legal, CISO. Limit it to people who need to know |
| Regulated data accessed | Legal (GDPR, HIPAA, PCI DSS) |
| Customer data exposed | Legal, Customer Communications |

## Improvements

- [ ] Enforce MFA on all accounts
- [ ] Set conditional access policies (location, device compliance)
- [ ] Review password policy against [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html): favor length and screening against breached passwords over complexity rules and forced rotation
- [ ] Turn on user and entity behavior analytics (UEBA)
- [ ] Audit service accounts and shared credentials
- [ ] Apply least privilege to privileged access

## Resources

- [Have I Been Pwned](https://haveibeenpwned.com/): credential exposure
- [MITRE ATT&CK: Credential Access](https://attack.mitre.org/tactics/TA0006/)

---

[Back to overview](../README.md)
