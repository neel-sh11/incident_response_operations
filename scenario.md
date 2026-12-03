# Incident Scenario: Phishing-Led Account Compromise

## 1. Incident Overview

| Field | Detail |
|---|---|
| **Incident ID** | IR-2026-001 |
| **Incident Type** | Credential Compromise / Account Takeover |
| **Severity** | High (Provisional) |
| **Status at Scenario Start** | Under Investigation |
| **Environment** | Fictional corporate IT environment (Nexora Solutions) |
| **Affected Asset** | Employee corporate email account |
| **Detection Source** | Identity and Authentication Monitoring (alert: "Sign-in from new country / impossible travel") |
| **Framework Alignment** | NIST SP 800-61 Rev. 2, MITRE ATT&CK |

### Summary

A corporate employee received a phishing email disguised as an official account security notification. The email contained a link to a fraudulent login page built to capture corporate credentials and session data.

The employee entered their credentials on the fake page. The attacker then used the captured session to access the employee's mailbox. The organization's identity monitoring system flagged the sign-in as anomalous, and the employee separately reported the suspicious email to the SOC.

The Security Operations Center (SOC) opened an incident response investigation to determine the scope of the compromise, contain unauthorized access, and restore account security.

---

## 2. Incident Background

The organization uses centralized identity management and multi-factor authentication (MFA) to protect employee accounts.

In this scenario, the phishing page acted as an adversary-in-the-middle (AiTM) proxy. It relayed the employee's login and MFA approval to the real sign-in service and captured the resulting session token. This allowed the attacker to access the account without needing to pass MFA again.

This shows that MFA reduces risk but does not remove it, and that social engineering can bypass technical controls.

The investigation examines:

- The original phishing email.
- The fraudulent URL and its characteristics.
- Authentication logs and suspicious sign-in activity.
- Potential unauthorized access to corporate resources.
- Possible data exposure or account misuse.

---

## 3. Initial Indicators

All values below are fictional and use reserved example domains and documentation IP ranges.

| Indicator | Fictional Value |
|---|---|
| Sender address | `security-notice@nexora-support[.]example` |
| Email subject | "Action Required: Verify Your Account Within 24 Hours" |
| Spoofed brand | Nexora Solutions IT Security |
| Malicious URL (defanged) | `hxxps://secure-login[.]nexora-support[.]example/verify` |
| Credential submission | Employee entered corporate credentials on the fake page |
| Suspicious sign-in time | 2026-03-12 09:47 UTC |
| Source IP | `203.0.113.45` (documentation range) |
| Source geolocation | Country not previously seen for this user |
| Account behavior | Mailbox access and new inbox rule created after sign-in |

**Note:** These are scenario indicators, not verified forensic findings.

---

## 4. Incident Timeline (Fictional)

| Time (UTC) | Event |
|---|---|
| 09:12 | Phishing email delivered to the employee's inbox |
| 09:31 | Employee clicked the link and opened the fake login page |
| 09:33 | Employee submitted credentials and approved the MFA prompt |
| 09:47 | Attacker signed in from an unfamiliar country using the captured session |
| 09:52 | Identity monitoring raised an "impossible travel" alert |
| 10:05 | Employee reported the suspicious email to the SOC |
| 10:10 | SOC analyst opened incident IR-2026-001 and began triage |

---

## 5. Potential Business Impact

The compromised account may expose the organization to:

- Unauthorized access to corporate email.
- Exposure of confidential communications.
- Business email compromise (BEC).
- Internal phishing distribution from a trusted account.
- Unauthorized access to connected services (SSO applications, file storage).
- Potential data leakage.

The actual impact must be established through investigation.

---

## 6. Incident Response Objectives

The response team must:

1. **Detection and Analysis:** Confirm whether the employee account was compromised.
2. **Detection and Analysis:** Identify the source and characteristics of the phishing email.
3. **Detection and Analysis:** Review authentication records and establish the scope of unauthorized access.
4. **Containment:** Limit the incident and prevent further unauthorized activity (disable or reset the account, revoke active sessions, block the malicious domain).
5. **Eradication:** Remove attacker access and address the root cause (malicious inbox rules, rogue app consents, remaining tokens).
6. **Recovery:** Restore the affected account securely.
7. **Post-Incident Activity:** Document findings and recommend preventive controls.

---

## 7. Framework Mapping

### NIST SP 800-61 Incident Response Phases

| Phase | Application in this scenario |
|---|---|
| Preparation | Existing SOC, logging, escalation process |
| Detection and Analysis | Alert triage, email and log analysis, scoping |
| Containment, Eradication and Recovery | Session revocation, credential reset, rule cleanup, account restoration |
| Post-Incident Activity | Lessons learned, final report, control recommendations |

### MITRE ATT&CK Techniques (Reference)

| Technique | ID |
|---|---|
| Phishing: Spearphishing Link | T1566.002 |
| Adversary-in-the-Middle | T1557 |
| Valid Accounts: Cloud Accounts | T1078.004 |
| Email Collection | T1114 |
| Email Hiding Rules | T1564.008 |

---

## 8. Investigation Scope

The investigation covers:

- Affected employee identity.
- Corporate email environment.
- Authentication and access logs.
- Suspicious URLs and email artifacts.
- Potentially affected connected services.
- Possible data exposure.

The investigation does not assume that data was accessed, modified, or exfiltrated without supporting evidence.

---

## 9. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| SOC Analyst | Triage alerts, analyze email and logs, document findings |
| Incident Response Lead | Coordinate response, make containment decisions, own escalation |
| IT / Identity Administrator | Disable accounts, revoke sessions, reset credentials, block domains |
| Affected Employee | Report the email, provide timeline details, follow recovery steps |
| Security Manager | Approve major response decisions, receive status updates, handle stakeholder communication |

---

## 10. Scenario Assumptions

For this tabletop exercise:

- The organization has a functioning SOC.
- Authentication logs are available.
- The employee reports the suspicious email.
- The security team can disable accounts and revoke active sessions.
- The organization has an established incident escalation process.
- All identities, organizations, events, and indicators are fictional.

---

## 11. Expected Outcomes

By the end of the exercise, the response team should have:

- [ ] Confirmed whether account compromise occurred.
- [ ] Determined the extent of unauthorized activity (mailbox access, rules, forwarding, connected apps).
- [ ] Preserved relevant evidence (original email, headers, sign-in logs, URL details).
- [ ] Contained and remediated the incident.
- [ ] Restored normal account operations securely.
- [ ] Produced a documented post-incident report with preventive recommendations.

---

## 12. Related Documents

- [README.md](README.md) (Project Overview)
- [scenario.md](scenario.md) (Incident Scenario)
- [response_procedure.md](response_procedure.md) (Response Procedures)
- [incident_timeline.csv](incident_timeline.csv) (Incident Timeline)
- [lessons_learned.md](lessons_learned.md) (Lessons Learned and Post-Incident Report)

---

**Document Classification:** Internal - Training Exercise  
**Project:** IR-OPS (Incident Response Operations)  
**Author:** Neelkumar Shrimali  
**Version:** 1.2  
**Last Updated:** December 2026
