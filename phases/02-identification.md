# Phase 2: Identification

**Goal:** Detect, triage, and classify the incident accurately and quickly.

## 2.1 Detection sources

| Source | Examples |
|---|---|
| SIEM alerts | Correlation rules, threshold alerts, anomaly detections |
| EDR telemetry | Malicious process execution, memory injection, C2 beaconing |
| User reports | Phishing emails, locked files, unusual system behavior |
| Threat intelligence | External IOC matches, vendor alerts, dark web mentions |
| Third-party notification | MSSP alerts, law enforcement, partner organizations |
| Automated scanners | Vulnerability scanners, IDS/IPS triggers |

## 2.2 Triage questions

1. Which systems are affected? (hostname, IP, owner, criticality)
2. What is the activity? (malware, unauthorized access, exfiltration, DDoS)
3. When did it start? (first seen timestamp, log correlation)
4. Is it ongoing or historical?
5. What data or systems are at risk? (PII, financial, IP, infrastructure)
6. Is there any sign of lateral movement?
7. What is the blast radius? (single host or network-wide)

## 2.3 Severity

| Severity | Criteria | Action |
|---|---|---|
| SEV-1 | Active ransomware, confirmed data exfiltration, critical system down | Immediate, all hands |
| SEV-2 | Confirmed compromise, C2 communication, lateral movement | Page IR Lead now |
| SEV-3 | Suspicious behavior, policy violation, unconfirmed compromise | Analyst investigation |
| SEV-4 | Anomaly or low-fidelity alert that needs review | Queue for review |

## 2.4 Incident types

| Type | Description |
|---|---|
| Malware | Virus, ransomware, trojan, spyware, worm |
| Phishing | Credential theft, BEC, spear phishing |
| Unauthorized access | Brute force, credential stuffing, stolen credentials |
| Data breach | Confirmed exfiltration of sensitive data |
| Denial of service | DDoS, resource exhaustion |
| Insider threat | Malicious or negligent employee activity |
| Supply chain | Compromise through third-party software or a vendor |
| Cloud misconfiguration | Exposed S3 bucket, open storage, misconfigured IAM |

## 2.5 Evidence collection

Collect this before you change the affected system. **If the threat is actively spreading, isolate the host on the network first, leave it powered on, then collect.**

- [ ] Full memory dump (if there's an active compromise)
- [ ] System logs (Windows Event Logs, Syslog, auth.log)
- [ ] SIEM query exports for the relevant timeframe
- [ ] EDR process tree and telemetry
- [ ] Network flow data (NetFlow, PCAP if available)
- [ ] Email headers (for phishing)
- [ ] Browser history and artifacts (if relevant)
- [ ] Cloud audit logs (CloudTrail, Azure Activity Logs, GCP Audit)
- [ ] Timestamped screenshots of alerts and dashboards

Document chain of custody for everything: who collected it, when, from where, and how it was stored.

## 2.6 Escalation

```mermaid
flowchart TD
  A[Alert received] --> B{True positive?}
  B -- No --> C[Document as false positive, tune the rule, close the ticket]
  B -- Yes --> D{System actively compromised?}
  D -- No --> E[Assign SEV-3 or SEV-4 and investigate]
  D -- Yes --> F{Sensitive data at risk or lateral movement?}
  F -- No --> G[Assign SEV-2 and page the IR Lead]
  F -- Yes --> H[Assign SEV-1 and activate the full IR team]
```

## 2.7 Start the reporting clock

- [ ] Record the exact time the incident was discovered
- [ ] Tell Legal right away if PII, health, payment, or government data may be involved
- [ ] Check the deadlines in [Phase 1, section 1.6](01-preparation.md#16-legal-and-regulatory-prep)

---

**Next:** [Phase 3: Containment](03-containment.md) | [Back to overview](../README.md)
