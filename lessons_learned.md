# Lessons Learned: IR-2026-001

| Field | Detail |
|---|---|
| **Incident ID** | IR-2026-001 |
| **Incident Type** | Phishing-Led Account Compromise (AiTM session theft) |
| **Final Severity** | High |
| **Project** | IR-OPS: Incident Response Operations |
| **Version** | 1.2 |
| **Classification** | Internal - Training Exercise |

---

## 1. Executive Summary

A fictional employee at Nexora Solutions received a phishing email posing as a security notification. The link led to an adversary-in-the-middle (AiTM) login page that relayed the employee's credentials and MFA approval to the real sign-in service and captured the session token.

Using the stolen session, the attacker signed in from an unfamiliar country and created a malicious inbox rule. Identity monitoring raised an impossible-travel alert five minutes later. The SOC contained the account 58 minutes after the attacker's first sign-in, removed the attacker's access, and restored the account about three hours after the compromise.

**Note:** This is a tabletop exercise. All findings, timings and outcomes are simulated and are based on the incident timeline in `incident_timeline.csv`. They do not represent a live security incident.

---

## 2. Root Cause Analysis

### Primary Root Cause

A phishing email reached the employee's inbox and led them to an AiTM page. The push/SMS-based MFA did not stop the attack because the approval was relayed in real time and the resulting session token could be reused from another location.

### Contributing Factors

| Factor | Finding |
|---|---|
| Email security | The phishing message passed the email gateway and was delivered at 09:12 |
| Authentication | MFA method was relayable; no phishing-resistant authentication |
| Session protection | Stolen session token was accepted from an unfamiliar country and device |
| Security awareness | Employee clicked the link 19 minutes after delivery and entered credentials |
| Monitoring | Alert was raised in 5 minutes, but triage began only when the employee reported at 10:05 |
| Mailbox controls | Attacker created an inbox rule at 09:49 without any alert |

---

## 3. Incident Metrics

Calculated from `incident_timeline.csv` (all times UTC, 2026-03-12).

| Metric | Result |
|---|---|
| Email delivery to employee click | 19 minutes |
| Credential submission to attacker sign-in | 14 minutes |
| Attacker sign-in to alert raised | 5 minutes |
| Alert raised to incident opened | 18 minutes |
| Incident opened to escalation to IR Lead | 10 minutes |
| Compromise confirmed to Security Manager notified | 35 minutes |
| Attacker sign-in to account disabled (dwell time) | 58 minutes |
| Malicious inbox rule created to removed | 1 hour 41 minutes |
| Attacker sign-in to account restored | 3 hours 3 minutes |

---

## 4. Response Evaluation

### What Worked Well

- Identity monitoring detected the unusual sign-in within 5 minutes.
- The employee reported the email promptly after noticing it.
- Evidence was preserved (10:40) before any containment change (10:45).
- Tokens were revoked in addition to the password reset, so the attacker's session could not persist.
- The phishing email was searched for and removed from all mailboxes.
- Proxy and DNS logs were checked to find other users who visited the URL.
- Escalation stayed within the 30-minute and 1-hour targets.

### What Did Not Work

- The email gateway delivered the phishing message.
- MFA did not prevent the compromise.
- The alert sat for 18 minutes before an incident was opened.
- The malicious inbox rule was created without triggering an alert and stayed active for more than 1.5 hours.
- The account stayed under attacker access for 58 minutes before containment.

### Capability Assessment

| Response Area | Assessment | Basis |
|---|---|---|
| Detection | Partially effective | Alert in 5 minutes, but 18-minute triage gap |
| Analysis | Effective | Scope, rules and other users identified |
| Containment | Needs improvement | 58 minutes of attacker access |
| Eradication | Effective | Rule removed, app consents reviewed, root cause identified |
| Recovery | Effective | Identity verified, MFA re-registered, monitoring started |
| Documentation | Effective | Timeline, evidence IDs and role assignments recorded |

---

## 5. Security Gaps and Recommendations

### 5.1 Email Security

**Gap:** The phishing message passed email filtering.

- Strengthen anti-phishing and URL detection policies.
- Review SPF, DKIM and DMARC configurations.
- Add look-alike domain monitoring for the organization's brand.

### 5.2 Identity and Access Management

**Gap:** Relayable MFA and unrestricted session reuse allowed the account takeover.

- Enforce phishing-resistant MFA (FIDO2 / passkeys) where supported.
- Add conditional access policies (device compliance, location, risk-based sign-in).
- Enable token protection or short session lifetimes for sensitive applications.
- Review session management and token revocation capabilities.

### 5.3 Security Monitoring

**Gap:** The alert was not triaged quickly, and mailbox rule creation was not monitored.

- Set a triage target for high-severity identity alerts (for example within 10 minutes).
- Alert on new inbox rules, forwarding changes and unusual mailbox access.
- Centralize authentication and email logs.

### 5.4 Employee Security Awareness

**Gap:** The employee entered credentials on a convincing fake page.

- Run periodic phishing awareness training that covers AiTM login pages.
- Add a one-click "Report Phishing" button in the mail client.
- Run controlled phishing simulations.

---

## 6. Corrective and Preventive Actions

| ID | Recommended Action | Linked Gap | Priority | Owner Role | Timeframe | Success Metric | Status |
|---|---|---|---|---|---|---|---|
| CAP-01 | Improve email filtering and anti-phishing policies | 5.1 | High | IT / Identity Administrator | Short-term | Reduced phishing delivery rate in tests | Proposed |
| CAP-02 | Enforce phishing-resistant MFA | 5.2 | High | IT / Identity Administrator | Medium-term | 100% of privileged accounts migrated | Proposed |
| CAP-03 | Add conditional access and token protection | 5.2 | High | IT / Identity Administrator | Medium-term | Sign-ins from unknown devices blocked or challenged | Proposed |
| CAP-04 | Set alert triage SLA for high-severity identity alerts | 5.3 | High | SOC Analyst | Short-term | Triage within 10 minutes | Proposed |
| CAP-05 | Alert on new inbox rules and forwarding changes | 5.3 | High | SOC Analyst | Short-term | Alert within 5 minutes of rule creation | Proposed |
| CAP-06 | Review connected application permissions | 5.2 | Medium | IT / Identity Administrator | Medium-term | Quarterly review completed | Proposed |
| CAP-07 | Add one-click phishing report button | 5.4 | Medium | IT / Identity Administrator | Short-term | Report rate and time-to-report tracked | Proposed |
| CAP-08 | Conduct phishing awareness training and simulations | 5.4 | Medium | Security Manager | Medium-term | Reduced click rate in simulations | Proposed |
| CAP-09 | Improve incident escalation documentation | 5.3 | Medium | Incident Response Lead | Short-term | Escalation times recorded for every incident | Proposed |
| CAP-10 | Run periodic tabletop exercises | All | Medium | Incident Response Lead | Long-term | At least two exercises per year | Proposed |

These actions are proposed improvements. Implementation and effectiveness must be tracked separately.

---

## 7. Lessons Learned

1. **MFA is not enough on its own.** The attacker bypassed MFA by relaying the approval and stealing the session token, so phishing-resistant MFA and session controls are needed.
2. **A password reset does not remove attacker access.** Active sessions and refresh tokens stayed valid until they were revoked.
3. **Fast detection is wasted without fast triage.** The alert came within 5 minutes, but 18 more minutes passed before an incident was opened.
4. **Mailbox rules need monitoring.** The inbox rule was created at 09:49 and stayed active until 11:30.
5. **Preserve evidence before remediation.** Logs were exported at 10:40, before the account was disabled at 10:45.
6. **Employees need a simple way to report.** The employee's report drove the investigation, and a one-click button would make reporting faster.
7. **Defenses need to cover people and technology.** The email gateway, MFA type and user awareness all failed in the same attack chain.

---

## 8. Framework Mapping

### NIST SP 800-61 Rev. 2 Phases

| Phase | Result in this exercise |
|---|---|
| Preparation | Existing SOC and escalation process; gaps in alerting and MFA |
| Detection and Analysis | Detected in 5 minutes; 18-minute triage gap |
| Containment, Eradication and Recovery | Contained in 58 minutes; fully restored in about 3 hours |
| Post-Incident Activity | This report and the CAP list |

### MITRE ATT&CK Techniques Observed (Simulated)

| Technique | ID |
|---|---|
| Phishing: Spearphishing Link | T1566.002 |
| Adversary-in-the-Middle | T1557 |
| Valid Accounts: Cloud Accounts | T1078.004 |
| Email Collection | T1114 |
| Email Hiding Rules | T1564.008 |

---

## 9. Improvement Roadmap

### Short-Term

- Tune email filtering and anti-phishing policies.
- Set the 10-minute alert triage target.
- Add alerts for inbox rules and forwarding changes.
- Deploy the one-click phishing report button.

### Medium-Term

- Roll out phishing-resistant MFA.
- Implement conditional access and token protection.
- Run phishing awareness training and simulations.
- Review application permissions.

### Long-Term

- Run tabletop exercises at least twice a year.
- Track detection and response metrics against targets.
- Integrate threat intelligence into monitoring.
- Review and update the incident response playbook after each exercise.

---

## 10. Final Assessment

This exercise shows how a phishing-led account compromise that bypasses MFA can be investigated and contained through a structured response. Detection was quick, evidence handling followed the playbook, and recovery was clean. The main weaknesses were relayable MFA, slow alert triage and unmonitored mailbox rules.

**Priority recommendations, in order:**

1. Enforce phishing-resistant MFA (CAP-02, CAP-03).
2. Shorten alert triage time and add inbox rule alerts (CAP-04, CAP-05).
3. Strengthen email filtering and user reporting (CAP-01, CAP-07).

---

## 11. Related Documents

- [README.md](README.md) (Project Overview)
- [scenario.md](scenario.md) (Incident Scenario)
- [response_procedure.md](response_procedure.md) (Response Procedures)
- [incident_timeline.csv](incident_timeline.csv) (Incident Timeline)
- [lessons_learned.md](lessons_learned.md) (Lessons Learned and Post-Incident Report)

---

**Document Status:** Tabletop Exercise - Analysis Completed  
**Incident Reference:** IR-2026-001  
**Project:** IR-OPS (Incident Response Operations)  
**Author:** Neelkumar Shrimali  
**Version:** 1.2  
**Last Updated:** December 2026
