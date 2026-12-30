# Phase 1: Preparation

**Goal:** Make sure the organization is ready to respond before an incident happens.

## 1.1 Roles and responsibilities

| Role | Responsibility |
|---|---|
| IR Lead | Coordinates response, owns communication, makes decisions |
| Security Analyst | Performs triage, investigation, and containment |
| Threat Intel Analyst | Provides context on TTPs, threat actors, and IOCs |
| IT / Sysadmin | Carries out technical containment (isolation, patching) |
| Legal / Compliance | Advises on regulatory obligations and evidence handling |
| Communications / PR | Manages external messaging if a breach becomes public |
| Executive Sponsor | Authorizes major decisions, such as taking production down |

## 1.2 Contact directory

Replace the placeholders before you rely on this.

| Name | Role | Phone | Email | Availability |
|---|---|---|---|---|
| [Name] | IR Lead | [Phone] | [Email] | 24/7 |
| [Name] | SOC Manager | [Phone] | [Email] | Business hours |
| [Name] | Legal Counsel | [Phone] | [Email] | On call |
| [Name] | CISO | [Phone] | [Email] | 24/7 |

Keep an offline copy. If the network is down or email is compromised, you won't be able to open this page.

## 1.3 Tools and access

Confirm these work before an incident:

- [ ] SIEM access (Splunk, Sentinel, or QRadar)
- [ ] EDR console access (CrowdStrike or SentinelOne)
- [ ] Network tap or packet capture
- [ ] Forensic workstation with licensed tools
- [ ] Isolated response network segment
- [ ] Incident ticketing system (Jira or ServiceNow)
- [ ] Secure out-of-band communication channel (Signal or encrypted Slack)
- [ ] Evidence storage location, defined and accessible
- [ ] Backup and recovery systems tested

## 1.4 Documentation

Keep these current:

- [ ] Network topology and asset inventory
- [ ] Critical asset register
- [ ] Data flow diagrams
- [ ] Cloud environment architecture
- [ ] Third-party and vendor access list
- [ ] Regulatory and compliance requirements (PCI DSS, HIPAA, SOC 2)

## 1.5 Training and exercises

| Activity | Frequency | Owner | Last completed |
|---|---|---|---|
| Tabletop exercise | Quarterly | IR Lead | [Date] |
| Red team / purple team | Annually | Security | [Date] |
| Phishing simulation | Monthly | Security | [Date] |
| IR playbook review | Semi-annually | IR Lead | [Date] |

## 1.6 Legal and regulatory prep

Know your reporting clocks **before** an incident. Most start early, so you can't wait until recovery.

| Requirement | Deadline | Clock starts |
|---|---|---|
| GDPR (supervisory authority) | 72 hours | When you become aware of a personal data breach |
| HIPAA (affected individuals) | Without unreasonable delay, 60 days at most | When the breach is discovered |
| SEC Form 8-K, Item 1.05 (public companies) | 4 business days | When you decide the incident is material |
| DFARS 252.204-7012 (DoD contractors) | 72 hours | When the cyber incident is discovered |
| PCI DSS | Set by your acquirer and the card brands | Check your agreements |

- [ ] Relationship set up with outside counsel who handles cyber incidents
- [ ] Cyber insurance policy reviewed: what's covered and who to call first
- [ ] Chain of custody requirements understood by everyone who handles evidence

---

**Next:** [Phase 2: Identification](02-identification.md) | [Back to overview](../README.md)
