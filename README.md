# IR-OPS: Incident Response Operations

A cybersecurity incident response documentation project built around a fictional phishing-led account compromise that bypasses MFA.

![Type](https://img.shields.io/badge/type-tabletop%20exercise-blue)
![Framework](https://img.shields.io/badge/framework-NIST%20SP%20800--61-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 1. Project Overview

IR-OPS shows how a Security Operations Center (SOC) team can handle an incident from the first alert to the final report. It covers detection, analysis, containment, eradication, recovery and post-incident review, with each stage documented in a linked file.

| Item | Detail |
|---|---|
| **Scenario** | Phishing-Led Account Compromise (AiTM session theft) |
| **Incident Reference** | IR-2026-001 |
| **Environment** | Fictional corporate IT environment (Nexora Solutions) |
| **Frameworks** | NIST SP 800-61 Rev. 2, MITRE ATT&CK |

---

## 2. Incident Scenario

An employee receives a phishing email disguised as a corporate security notification. The link leads to an adversary-in-the-middle (AiTM) login page that relays the employee's credentials and MFA approval to the real sign-in service and captures the session token.

The attacker uses the stolen session to sign in from an unfamiliar country and creates a malicious inbox rule. Identity monitoring raises an impossible-travel alert, and the employee reports the email. The SOC investigates, contains the account, removes the attacker's access, restores the account securely and documents lessons learned.

The scenario shows that MFA reduces risk but does not prevent every account takeover.

---

## 3. Key Results (Simulated)

Calculated from [incident_timeline.csv](incident_timeline.csv).

| Metric | Result |
|---|---|
| Attacker sign-in to alert | 5 minutes |
| Alert to incident opened | 18 minutes |
| Attacker sign-in to account disabled | 58 minutes |
| Attacker sign-in to account restored | About 3 hours |

**Main findings:** relayable push/SMS MFA, slow alert triage, and no monitoring of mailbox rule creation.

**Top recommendation:** enforce phishing-resistant MFA (FIDO2 / passkeys) with conditional access and token protection.

---

## 4. Incident Response Lifecycle

The project follows six response phases.

| Phase | Focus |
|---|---|
| 1. Detection and Identification | Review the reported email, inspect headers and URLs, identify unusual sign-ins |
| 2. Analysis and Triage | Review authentication logs, mailbox rules and sessions, assess impact and severity |
| 3. Containment | Preserve evidence, disable the account, revoke sessions and tokens, block indicators, remove the email from mailboxes |
| 4. Eradication | Remove malicious configurations, review app permissions, identify root cause |
| 5. Recovery | Verify identity, reset credentials and MFA, restore access, monitor |
| 6. Post-Incident Review | Document lessons, recommend corrective and preventive actions |

---

## 5. Repository Structure

```text
incident_response_operations/
├── README.md
├── scenario.md
├── response_procedure.md
├── incident_timeline.csv
├── lessons_learned.md
└── LICENSE
```

| File | Description |
|---|---|
| [scenario.md](scenario.md) | Incident scenario, indicators, timeline overview, roles and objectives |
| [response_procedure.md](response_procedure.md) | Step-by-step response procedures, escalation rules and evidence handling |
| [incident_timeline.csv](incident_timeline.csv) | Simulated event timeline with phases, evidence IDs and MITRE ATT&CK techniques |
| [lessons_learned.md](lessons_learned.md) | Root cause, metrics, response evaluation, corrective actions and roadmap |
| `LICENSE` | MIT License |

### Suggested Reading Order

1. [scenario.md](scenario.md): understand the incident.
2. [incident_timeline.csv](incident_timeline.csv): follow what happened and when.
3. [response_procedure.md](response_procedure.md): see how the team responds.
4. [lessons_learned.md](lessons_learned.md): review findings and recommendations.

---

## 6. Key Security Concepts

- Phishing investigation and social engineering
- Adversary-in-the-middle (AiTM) attacks and session token theft
- Identity and access management
- Multi-factor authentication (MFA) and phishing-resistant authentication
- Authentication monitoring and impossible-travel detection
- Session and token revocation
- Email security and domain authentication (SPF, DKIM, DMARC)
- Mailbox rule and forwarding abuse
- Digital evidence preservation
- Incident severity assessment and escalation
- Root cause analysis and corrective actions

---

## 7. Framework and References

- **NIST SP 800-61 Rev. 2** provides the phase structure used in this project: https://csrc.nist.gov/pubs/sp/800/61/r2/final
- **NIST SP 800-61 Rev. 3** aligns incident response with CSF 2.0 and risk management: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- **MITRE ATT&CK** techniques are mapped in the timeline and scenario: https://attack.mitre.org

| Technique | ID |
|---|---|
| Phishing: Spearphishing Link | T1566.002 |
| Adversary-in-the-Middle | T1557 |
| Valid Accounts: Cloud Accounts | T1078.004 |
| Email Collection | T1114 |
| Email Hiding Rules | T1564.008 |

---

## 8. Project Objectives

1. Understand how phishing-led account compromise incidents are investigated.
2. Build structured incident response documentation.
3. Understand SOC and incident response roles.
4. Practice severity assessment, evidence handling and escalation.
5. Identify weaknesses in identity security and email protection.
6. Recommend practical, measurable security improvements.

---

## 9. Skills Demonstrated

| Area | Skills |
|---|---|
| Technical | Phishing analysis, authentication log investigation, identity and email security, MFA and AiTM concepts |
| Security Operations | Incident classification, escalation, containment and recovery planning, evidence handling |
| Analysis | MITRE ATT&CK mapping, response metrics, root cause analysis, post-incident review |
| Documentation | Markdown, CSV incident tracking, structured technical reporting |

---

## 10. Scope and Limitations

IR-OPS is an educational tabletop exercise based on a fictional incident.

- All identities, organizations, domains, IP addresses and events are fictional.
- The timeline, metrics and findings are simulated and are not verified forensic results.
- It is not a production SOC deployment or a live investigation.
- The procedures are simplified and should be adapted to an organization's approved incident response policy.

---

## 11. Future Improvements

- Sample authentication log analysis exercises.
- Phishing email header investigation walkthrough.
- SIEM alert investigation exercises.
- Standalone evidence log with chain of custody.
- Detection rules for inbox rule creation and impossible travel.

---

## 12. Author

**Neelkumar Shrimali**  
BCA Student | Aspiring SOC Analyst

GitHub: [neel-sh11](https://github.com/neel-sh11)

---

**Project:** IR-OPS (Incident Response Operations)  
**Version:** 1.2  
**Classification:** Educational Cybersecurity Project  
**Status:** Documentation Completed  
**Last Updated:** December 2026
