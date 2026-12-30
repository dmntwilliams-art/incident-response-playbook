# Incident Ticket Template

Copy this for every new incident and fill it in as you learn more.

## Overview

| Field | Value |
|---|---|
| Incident ID | INC-[YYYY-MM-DD]-[###] |
| Discovered | [UTC datetime] |
| Opened | [UTC datetime] |
| Closed | [UTC datetime] |
| Severity | SEV-1 / SEV-2 / SEV-3 / SEV-4 |
| Type | Malware / Phishing / Unauthorized Access / Data Breach / Other |
| Status | Open / Contained / Eradicated / Closed |
| IR Lead | [Name] |
| Assigned analyst | [Name] |
| Reporting deadline | [UTC datetime, or None confirmed by Legal] |

## Affected systems

| Hostname / IP | OS | Owner / department | Criticality | Action taken |
|---|---|---|---|---|
| [hostname] | [OS] | [Owner] | High / Medium / Low | Isolated / Rebuilt / Monitored |

## Affected accounts

| Username | Account type | Domain / system | Action taken |
|---|---|---|---|
| [user] | Admin / User | [domain] | Disabled / Password reset |

## Description

[2 to 5 sentences: how the incident was discovered, what systems and data were involved, and the nature of the threat.]

## Indicators of compromise

Defang everything: `.` becomes `[.]` and `http` becomes `hxxp`.

| Type | Example value | Source |
|---|---|---|
| IP address | 203[.]0[.]113[.]10 | SIEM / EDR |
| Domain | malicious-domain[.]example | Proxy logs |
| File hash (SHA-256) | [hash] | EDR |
| Email sender | attacker@malicious-domain[.]example | Email gateway |
| URL | hxxps://malicious-domain[.]example/path | Web proxy |

## MITRE ATT&CK mapping

| Tactic | Technique ID | Technique |
|---|---|---|
| Initial Access | T1566.001 | Spearphishing Attachment |
| Execution | T1059.001 | PowerShell |
| Persistence | T1053.005 | Scheduled Task |
| Command and Control | T1071.001 | Web Protocols |

Look up techniques at [attack.mitre.org](https://attack.mitre.org/).

## Actions taken

| Time (UTC) | Phase | Action | Performed by |
|---|---|---|---|
| [datetime] | Identification | Alert triaged, true positive confirmed | [Analyst] |
| [datetime] | Containment | Host isolated through EDR | [Analyst] |
| [datetime] | Eradication | Malware removed, credentials reset | [Analyst] |
| [datetime] | Recovery | System restored from clean backup | [IT Operations] |

## Evidence

| Item | Location | SHA-256 | Collected by | Time (UTC) |
|---|---|---|---|---|
| Memory dump, DESKTOP-ABC123 | `\\evidence-share\INC-001` | [hash] | [Analyst] | [datetime] |
| SIEM log export (72 hours) | `\\evidence-share\INC-001` | [hash] | [Analyst] | [datetime] |
| Email `.eml` file | `\\evidence-share\INC-001` | [hash] | [Analyst] | [datetime] |

## Root cause

[Describe it once you know.]

*Example: The attacker sent a spearphishing email with a macro-enabled Word document. The user opened it, which ran a PowerShell download cradle and set up a C2 connection over HTTPS to 203[.]0[.]113[.]10.*

## Business impact

| Category | Details |
|---|---|
| Systems affected | [X] endpoints, [X] servers |
| Downtime | [X] hours |
| Data exposed | Yes / No. [Describe if yes] |
| Financial impact | $[X] estimated |
| Regulatory impact | Yes / No. [GDPR / HIPAA / PCI DSS / SEC if yes] |

## Closure

[Brief statement confirming the incident is fully remediated and the environment is clean.]

| Field | Value |
|---|---|
| Closed by | [Name] |
| Closed at | [UTC datetime] |
| Approved by | [IR Lead / Manager] |

---

[Back to overview](../README.md)
