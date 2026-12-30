![Incident Response Playbook. Six phases, mapped to current NIST guidance.](assets/banner.png)

# Incident Response Playbook

A practitioner-built incident response (IR) playbook for security analysts, IR teams, and SOC leads. It uses the six-phase SANS incident handling model and maps each phase to NIST SP 800-61 Rev. 3 and the NIST Cybersecurity Framework (CSF) 2.0.

## Start here

| If you're dealing with... | Go to |
|---|---|
| Encrypted files or a ransom note | [Ransomware checklist](checklists/ransomware.md) |
| A suspicious email or a clicked link | [Phishing checklist](checklists/phishing.md) |
| A compromised or misused account | [Unauthorized access checklist](checklists/unauthorized-access.md) |
| Anything else | [Phase 2: Identification](phases/02-identification.md) |

## Lifecycle

```mermaid
flowchart LR
  A[Preparation] --> B[Identification] --> C[Containment] --> D[Eradication] --> E[Recovery] --> F[Lessons Learned]
  F --> A
```

| Phase | Covers | NIST CSF 2.0 function |
|---|---|---|
| [1. Preparation](phases/01-preparation.md) | Team readiness, tools, contacts | Govern, Identify, Protect |
| [2. Identification](phases/02-identification.md) | Detection, triage, classification | Detect, Respond |
| [3. Containment](phases/03-containment.md) | Short-term and long-term containment | Respond |
| [4. Eradication](phases/04-eradication.md) | Root cause removal | Respond |
| [5. Recovery](phases/05-recovery.md) | Restoration and validation | Recover |
| [6. Lessons Learned](phases/06-lessons-learned.md) | Post-incident review | Identify (Improvement) |

**Why six phases?** NIST SP 800-61 Rev. 3 replaced Rev. 2 in April 2025 and organizes incident response around the CSF 2.0 functions. This playbook keeps the six SANS phases because they give responders a clear order of work, and maps them to the current NIST guidance.

## Severity levels

| Severity | Label | Description | Response time |
|---|---|---|---|
| SEV-1 | Critical | Active breach, data exfiltration, ransomware | Immediate |
| SEV-2 | High | Confirmed compromise, lateral movement detected | Under 1 hour |
| SEV-3 | Medium | Suspicious activity, policy violation | Under 4 hours |
| SEV-4 | Low | Anomaly flagged, investigation needed | Under 24 hours |

## Templates

- [Incident ticket](templates/incident-ticket.md)
- [Executive summary](templates/executive-summary.md)

## Tools referenced

| Category | Tools |
|---|---|
| SIEM | Splunk, Microsoft Sentinel, QRadar |
| EDR | CrowdStrike, SentinelOne, Microsoft Defender |
| Threat intelligence | VirusTotal, MISP, OpenCTI |
| Network analysis | Wireshark, Zeek, Suricata |
| Forensics | Velociraptor, FTK, Autopsy |

## Before you use this

Replace every `[placeholder]`, and have legal counsel confirm the reporting deadlines that apply to your organization. This is a starting point, not legal advice.

## References

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [SANS Incident Handler's Handbook](https://www.sans.org/white-papers/33901/)

See [CHANGELOG.md](CHANGELOG.md) for revisions.

## Ownership

Copyright © 2026 Diamante Williams ([dmntwilliams-art](https://github.com/dmntwilliams-art)). All rights reserved. You're welcome to read it and learn from it. Ask before republishing it.
