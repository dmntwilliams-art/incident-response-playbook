# Phase 6: Lessons Learned

**Goal:** Understand what happened, why it happened, and how to keep it from happening again.

## 6.1 Post-incident review

Hold it within 5 business days of closure.

**Attendees:** IR Lead (facilitator), analysts who worked the incident, IT/Engineering (if systems were affected), business unit owner, CISO or security manager, Legal (if there's regulatory impact)

**Agenda**

1. Timeline: what happened and when
2. Root cause: how the attacker got in
3. Response: what worked and what didn't
4. Detection: why it took as long as it did
5. Action items: improvements with owners and deadlines

## 6.2 Timeline template

| Time (UTC) | Event | Source |
|---|---|---|
| [datetime] | Attacker first gained access (estimated) | Log analysis |
| [datetime] | Malware executed or lateral movement began | EDR telemetry |
| [datetime] | Alert triggered | SIEM |
| [datetime] | Analyst began investigation | Ticket system |
| [datetime] | Incident declared, IR team activated | IR Lead |
| [datetime] | Containment completed | IR Lead |
| [datetime] | Eradication completed | IR Lead |
| [datetime] | Systems restored | IT Operations |
| [datetime] | Incident closed | IR Lead |

## 6.3 Metrics

Record these for each incident. Averaged over time, they give you MTTD, MTTR, and MTTC.

| Metric | Value |
|---|---|
| Time to detect | [X] hours |
| Time to respond | [X] hours |
| Time to contain | [X] hours |
| Total duration | [X] hours |
| Systems affected | [X] |
| Data exposed | Yes / No |
| Estimated business impact | $[X] / [X] hours of downtime |

## 6.4 What went well

- *Example: EDR detected the malware within 3 minutes of execution.*
- *Example: The team followed the ransomware runbook accurately.*
- *Example: Executive updates went out on schedule.*

## 6.5 What needs improvement

Be honest here. This is how the team gets better.

- *Example: No memory forensics capability, so the analyst waited for outside help.*
- *Example: An alert sat for 4 hours because of an overnight shift gap.*
- *Example: Backup restoration took 6 hours against a 2-hour target.*

## 6.6 Action items

| # | Action | Owner | Priority | Due |
|---|---|---|---|---|
| 1 | Tune SIEM rule to reduce false positives | SOC Analyst | High | [Date] |
| 2 | Enable MFA on all privileged accounts | IT Admin | Critical | [Date] |
| 3 | Run phishing awareness training | HR / Security | Medium | [Date] |
| 4 | Add a memory forensics tool to the IR toolkit | IR Lead | High | [Date] |
| 5 | Add new IOC categories to the playbook | IR Lead | Low | [Date] |

## 6.7 Playbook updates

- [ ] New IOC types and attack patterns added to detection rules
- [ ] Escalation contacts corrected
- [ ] Any phase that caused delay or confusion revised
- [ ] New checklist added if this was a new scenario
- [ ] Tool list updated

## 6.8 Report distribution

| Audience | Report | Includes |
|---|---|---|
| Executives / Board | [Executive summary](../templates/executive-summary.md) (1 page) | Business impact, risk, remediation |
| IR team | Full technical report | Complete timeline, TTPs, IOCs |
| Legal | Privileged IR report | Liability-sensitive findings |
| Regulators | Breach notification (if required) | Legally required disclosures |

---

**Back to:** [Phase 1: Preparation](01-preparation.md) | [Overview](../README.md)
