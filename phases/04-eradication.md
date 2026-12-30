# Phase 4: Eradication

**Goal:** Remove the root cause and every attacker artifact from the environment.

## 4.1 Root cause analysis

Find out how the attacker got in before you clean up.

| Vector | What to check |
|---|---|
| Phishing | Email headers, the clicked link or attachment |
| Stolen credentials | Credential exposure on Have I Been Pwned or the dark web |
| Unpatched vulnerability | The CVE and patch history |
| Misconfiguration | Cloud configs, exposed services, open ports |
| Insider threat | Access logs, DLP alerts, user activity |
| Supply chain | Affected software version and blast radius |
| Brute force | Failed logins before a success |

## 4.2 Eradication checklist

- [ ] Malware and attacker tools removed from affected systems
- [ ] Persistence mechanisms removed (registry keys, scheduled tasks, cron jobs, startup items)
- [ ] Backdoors and web shells found and removed
- [ ] Compromised credentials rotated on all affected accounts
- [ ] SSH keys and API tokens revoked and reissued
- [ ] Rogue accounts and services removed
- [ ] Malicious firewall rules and routing changes reverted
- [ ] Cloud resources created by the attacker terminated
- [ ] Exploited vulnerability patched or mitigated

## 4.3 Persistence checks

**Windows**

- [ ] Registry Run keys (`HKCU` and `HKLM`, `\Software\Microsoft\Windows\CurrentVersion\Run`)
- [ ] Scheduled tasks (`schtasks /query`)
- [ ] New or modified services
- [ ] Startup folder items
- [ ] WMI event subscriptions
- [ ] DLL hijacking or side-loading
- [ ] Browser extensions

**Linux and macOS**

- [ ] Cron jobs (`crontab -l`, `/etc/cron.*`)
- [ ] Systemd services (`/etc/systemd/system/`) on Linux
- [ ] LaunchAgents and LaunchDaemons on macOS
- [ ] Changes to `.bashrc`, `.bash_profile`, `.profile`, `.zshrc`
- [ ] SSH `authorized_keys` changes
- [ ] SUID/SGID binaries

**Cloud**

- [ ] IAM users, roles, or access keys created by the attacker
- [ ] New Lambda or cloud functions
- [ ] New VMs or containers
- [ ] Logging or alerting turned off

## 4.4 Rebuild or clean?

| Scenario | Recommendation |
|---|---|
| Ransomware encrypted the system | Rebuild, then restore data from backup |
| Rootkit detected | Rebuild |
| Single malware infection, no persistence | Clean in place |
| Attacker had access for more than 48 hours | Rebuild |
| Active Directory or identity provider hit | Full identity review, including privileged accounts and `krbtgt` |
| Cloud instance compromised | Terminate and redeploy |

**Rule of thumb:** when in doubt, rebuild. You can't fully trust a compromised system again.

## 4.5 Validation

- [ ] System rescanned with updated AV/EDR signatures
- [ ] No active C2 communication in network logs
- [ ] No suspicious processes running
- [ ] All known IOCs blocked and no longer seen in logs
- [ ] No further unauthorized activity on affected accounts

---

**Next:** [Phase 5: Recovery](05-recovery.md) | [Back to overview](../README.md)
