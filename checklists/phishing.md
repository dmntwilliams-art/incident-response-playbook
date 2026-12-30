# Phishing Response Checklist

Speed matters. Act before stolen credentials are used.

## First 15 minutes

- [ ] Get the original email as an `.eml` or `.msg` file. Don't click any links
- [ ] Identify who received it: targeted or a broad campaign
- [ ] Find out if anyone clicked the link or opened the attachment
- [ ] Pull the headers (sending IP, reply-to, SPF/DKIM/DMARC results)
- [ ] Analyze it in a sandbox (ANY.RUN, Hybrid Analysis, or VirusTotal)
- [ ] Quarantine the email from all inboxes. Keep a copy as evidence

> **Careful:** files uploaded to public sandboxes can be seen by others. Don't upload anything with sensitive data. Search by hash first.

## Investigation

**Email**

- [ ] Sender address and domain: spoofed or lookalike
- [ ] Reply-to address: different from the sender
- [ ] Where links redirect (defang before sharing)
- [ ] Attachment hash checked against VirusTotal
- [ ] Originating IP and authentication results
- [ ] Domain and IP checked against threat intel feeds

**Recipients**

- [ ] Full recipient list from the email gateway
- [ ] Who clicked (proxy or web filter logs)
- [ ] Who opened the attachment (EDR telemetry)
- [ ] Who submitted credentials

**Impact**

- [ ] Were credentials entered on a phishing page?
- [ ] Was an attachment opened, and did anything run?
- [ ] Any post-click activity: download, macro, C2 callback?
- [ ] Is this a business email compromise (BEC) attempt?

## Containment

**If credentials were entered**

- [ ] Reset passwords on affected accounts
- [ ] Revoke all active sessions (SSO, Microsoft 365, VPN)
- [ ] Turn on MFA if it's off, and check for MFA devices the attacker added
- [ ] Check for forwarding rules, delegates, OAuth app grants, and unusual sent items
- [ ] Review account activity from the time of the click onward

**If an attachment ran**

- [ ] Isolate the endpoint through EDR
- [ ] Escalate to malware response
- [ ] Pull the EDR process tree
- [ ] Check for lateral movement from the host

**For every phishing incident**

- [ ] Block the sender domain and IP at the email gateway
- [ ] Block the URL at the web proxy and DNS filter
- [ ] Block the file hash in EDR
- [ ] Report the URL to Google Safe Browsing and Microsoft

## Eradication

- [ ] Malicious emails removed from all inboxes
- [ ] Malware removed (if it ran)
- [ ] Compromised accounts secured
- [ ] All IOCs blocked
- [ ] Email gateway rules updated for similar campaigns

## Communication

- [ ] Affected users told what to look for
- [ ] Organization-wide alert sent if it was a broad campaign
- [ ] Management told if sensitive accounts were targeted
- [ ] Email security vendor notified if applicable
- [ ] Legal notified if PII or credentials were compromised

## Improvements

- [ ] Add DNS filtering for newly registered domains
- [ ] Use the campaign in security awareness training
- [ ] Review SPF, DKIM, and DMARC policies
- [ ] Move high-risk users to phishing-resistant MFA (FIDO2 or passkeys)

## Resources

- [VirusTotal](https://www.virustotal.com/): file and URL analysis
- [ANY.RUN](https://any.run/): interactive malware sandbox
- [MXToolbox](https://mxtoolbox.com/): email header analysis
- [URLScan.io](https://urlscan.io/): safe URL scanning
- [PhishTank](https://phishtank.org/): community phishing database

---

[Back to overview](../README.md)
