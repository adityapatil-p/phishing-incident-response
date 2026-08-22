# Lessons Learned

> **SIMULATED INCIDENT — This post-incident review is based on a fictional phishing scenario. All findings and recommendations are hypothetical.**

---

## Post-Incident Review

**Incident ID:** IR-2026-0822-001
**Review Date:** Day +5 (Simulated)
**Attendees:** SOC Lead, IR Lead, IT Operations, IAM, Email Security, Management
**Format:** Blameless post-incident review

---

## What Went Well

| Area | Observation |
|------|-------------|
| Detection | SIEM "Impossible Travel" rule detected the anomaly within 1 minute of attacker login |
| Triage | SOC analyst validated the alert and contacted the user within 5 minutes |
| Containment | Account disabled and sessions revoked within 5 minutes of incident declaration |
| Communication | User interview confirmed compromise quickly; manager was supportive |
| Scope control | Limited to one compromised account; no lateral movement confirmed |
| Eradication | Password reset, MFA verification, and mailbox review completed within 1 hour |
| Recovery | User restored to normal operations same day with minimal disruption |
| Evidence preservation | Logs exported and hashed before any system changes |

---

## What Could Be Improved

| Area | Gap | Impact |
|------|-----|--------|
| Email filtering | Phishing email bypassed spam filter | Attack reached the user |
| MFA enforcement | MFA not enforced on VPN for this user | Attacker gained VPN access with stolen password only |
| User awareness | User clicked link without reporting to security first | Credentials were exposed |
| Detection speed | 20 minutes elapsed from email receipt to alert | Attacker had time to access file share |
| Monitoring | No automated alert for VPN login from new geographic region (pre-existing rule was not tuned) | Alert fired but could have been faster |
| Password policy | User's password was reused across personal and work accounts (suspected) | Compromised credential worked on VPN |

---

## Root Causes

| Root Cause | Contributing Factor | Category |
|------------|---------------------|----------|
| Phishing email bypassed email security gateway | Spoofed domain had valid DNS records; no DMARC enforcement on receiving side | Technical |
| MFA not enforced on VPN | User had legacy exception from pre-MFA rollout; exception never revoked | Process |
| User clicked phishing link | Urgency tactics in email; user did not verify with security team | Human |
| Attacker gained VPN access | Stolen password + no MFA = single factor authentication | Technical |
| Attacker accessed file share | VPN gave broad network access; no micro-segmentation | Architecture |

---

## Detection Improvements

| Improvement | Purpose | Priority |
|-------------|---------|----------|
| Tune impossible travel rule for faster alerting | Reduce time from compromise to detection | High |
| Add VPN login from new country as standalone alert | Faster detection of geographic anomalies | High |
| Implement real-time phishing email IOC matching | Block known phishing infrastructure faster | Medium |
| Add user agent anomaly detection | Detect browser/device changes on authentication | Medium |
| Deploy mailbox rule change alerts | Detect unauthorized forwarding immediately | Medium |

---

## Response Improvements

| Improvement | Purpose | Priority |
|-------------|---------|----------|
| Automate account disablement on high-severity identity alerts | Reduce containment time | High |
| Create phishing-specific playbook with pre-approved actions | Faster, more consistent response | High |
| Implement automated IOC blocking across firewall/proxy/DNS | Immediate indicator containment | Medium |
| Add phishing email quarantine automation | Remove campaign emails from all mailboxes faster | Medium |
| Pre-stage credential reset workflows | Faster eradication | Low |

---

## User Awareness Improvements

| Improvement | Purpose | Priority |
|-------------|---------|----------|
| Phishing awareness training for all employees | Reduce click rates on phishing emails | High |
| Simulated phishing exercises (monthly) | Test and reinforce training | High |
| Establish "Report Phishing" button in email client | Make reporting easy and fast | High |
| Share anonymized incident summaries with employees | Build awareness without blame | Medium |
| Create quick-reference guide for identifying phishing | Practical, accessible guidance | Medium |

---

## Future Prevention

| Category | Recommendation | Priority |
|----------|----------------|----------|
| MFA | Enforce MFA on ALL remote access (VPN, RDP, web apps) — no exceptions | Critical |
| Email Security | Implement DMARC, DKIM, SPF on organization's domain; enforce strict policy | High |
| Email Security | Deploy advanced phishing protection (link rewriting, attachment sandboxing) | High |
| Access Control | Implement micro-segmentation — VPN users should not have broad file share access | High |
| Password Policy | Enforce unique password requirements; check against breach databases | High |
| Conditional Access | Deploy risk-based conditional access (new device, new location = step-up auth) | High |
| Monitoring | Expand SIEM coverage for identity-based attacks | Medium |
| Endpoint | Ensure EDR is deployed on all endpoints with real-time protection | Medium |
| Incident Response | Conduct tabletop exercises quarterly | Medium |

---

## Action Items

| ID | Action | Owner | Deadline | Status |
|----|--------|-------|----------|--------|
| AI-001 | Enforce MFA on VPN for all users | IAM | Day +14 | Assigned |
| AI-002 | Deploy "Report Phishing" button | Email Security | Day +14 | Assigned |
| AI-003 | Tune impossible travel SIEM rule | SOC | Day +7 | Assigned |
| AI-004 | Conduct phishing awareness training | Security Awareness | Day +30 | Assigned |
| AI-005 | Review and revoke legacy MFA exceptions | IAM | Day +14 | Assigned |
| AI-006 | Implement micro-segmentation for VPN | Network | Day +60 | Assigned |
| AI-007 | Deploy DMARC on organization domain | Email Security | Day +30 | Assigned |
| AI-008 | Schedule quarterly tabletop exercise | IR Team | Day +30 | Assigned |

---

## Summary

This simulated incident demonstrated that phishing remains an effective initial access vector, especially when MFA is not enforced. The response was effective — detection was fast, containment was thorough, and recovery was smooth. The key takeaway is that **MFA is the single most impactful control** against credential-based attacks. Additionally, email filtering improvements and user awareness training would reduce the likelihood of successful phishing.

---

> **Reminder:** This lessons learned report is based on a fictional incident. No real systems were affected.