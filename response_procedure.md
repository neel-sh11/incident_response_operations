# Incident Response Procedures

| Field | Detail |
|---|---|
| **Incident ID** | IR-2026-001 |
| **Incident Type** | Phishing-Led Account Compromise |
| **Initial Severity** | High (Provisional) |
| **Environment** | Fictional corporate IT environment |
| **Framework** | NIST SP 800-61 incident response lifecycle |
| **Project** | IR-OPS: Incident Response Operations |
| **Version** | 1.2 |

---

## 1. Purpose and Scope

This document defines the operational procedures for responding to a suspected phishing-led account compromise in a corporate IT environment.

It gives SOC analysts, incident responders, IT administrators and security management a structured response process.

The primary objectives are to:

- Identify and validate suspicious activity.
- Determine the extent of the potential account compromise.
- Preserve relevant digital evidence.
- Contain unauthorized access.
- Remove attacker access and persistence.
- Restore affected services securely.
- Document findings and improve security controls.

These procedures are designed for a fictional incident response exercise and must be adapted to an organization's actual security policies and infrastructure.

---

## 2. Incident Response Roles

| Role | Primary Responsibilities |
|---|---|
| SOC Analyst | Monitor alerts, investigate indicators, review logs, document findings |
| Incident Response Lead | Coordinate the investigation, prioritize actions, manage incident progression |
| IT / Identity Administrator | Execute approved account restrictions, credential resets and access changes |
| Security Manager | Approve major response decisions, oversee risk escalation, handle stakeholder communication |
| Affected Employee | Report suspicious activity and provide incident information |

All response actions must be assigned to an authorized individual and documented.

---

## 3. Phase One: Detection and Identification

### Objective

Identify suspicious activity, validate available indicators, and decide whether a potential security incident requires formal investigation.

### Procedures

1. Obtain the reported phishing email and record when it was received and reported.
2. Inspect the sender address, display name, email headers and message content.
3. Extract and examine embedded URLs without opening potentially malicious links directly.
4. Review available email security alerts and authentication records.
5. Identify unusual sign-in attempts, unfamiliar devices or unexpected authentication locations.
6. Compare observed activity against the employee's normal access patterns.
7. Determine whether credential submission or unauthorized access is suspected or confirmed.
8. Assign an incident ID and record the initial findings.
9. Escalate to the Incident Response Lead when incident criteria are met.

### Evidence Requirements

- Original phishing email.
- Email headers and sender information.
- Suspicious URLs and associated indicators.
- Authentication and access logs.
- Relevant security alerts.
- Employee incident report.

### Expected Outcome

A suspected incident is formally recorded, relevant evidence is identified, and the case is assigned for investigation.

---

## 4. Phase Two: Analysis and Triage

### Objective

Determine the incident's scope, severity, affected assets and potential business impact.

### Procedures

1. Identify the affected employee account and associated services.
2. Review successful and unsuccessful authentication attempts.
3. Examine sign-in timestamps, source IP addresses, device information and authentication methods.
4. Check for signs of session or token theft, such as a sign-in that succeeded with MFA from an unfamiliar device or location shortly after the employee submitted credentials (adversary-in-the-middle phishing).
5. Investigate unfamiliar sessions and unusual account activity.
6. Review mailbox rules, forwarding configurations and suspicious message activity.
7. Review Sent Items and outbound mail for internal phishing or business email compromise (BEC) attempts.
8. Examine connected applications, delegated permissions and authentication tokens where available.
9. Check for suspicious password resets or MFA configuration changes.
10. Review proxy and DNS logs to find other users who visited the malicious URL.
11. Determine whether unauthorized access is confirmed or remains unverified.
12. Assess potential exposure of corporate communications or sensitive information.
13. Update incident severity based on verified findings.

### Severity Classification

| Severity | Classification Criteria |
|---|---|
| Critical | Extensive compromise, major business disruption or significant confirmed exposure |
| High | Confirmed unauthorized account access or substantial exposure risk |
| Medium | Credible suspicious activity requiring further investigation |
| Low | Limited suspicious activity with no current evidence of compromise |

Severity must be based on evidence, business impact and organizational escalation criteria rather than assumptions.

### Expected Outcome

A documented assessment of the affected account, attack scope and appropriate response priority.

---

## 5. Phase Three: Containment

### Objective

Restrict unauthorized access and prevent the incident from spreading to other accounts or corporate resources.

### Immediate Response Actions

1. **Preserve evidence first.** Export and secure relevant authentication, email and administrative logs before making changes that could alter or overwrite them.
2. Notify the Incident Response Lead and relevant IT personnel.
3. Restrict or temporarily disable the affected account when compromise is confirmed or the risk justifies immediate action.
4. Revoke active authentication sessions.
5. Revoke compromised refresh tokens and other relevant credentials where supported.
6. Initiate an approved password reset process.
7. Review MFA methods and reset compromised authentication factors where necessary.
8. Block confirmed malicious URLs, domains and sender addresses through approved security controls.
9. Search for all recipients of the phishing email, then quarantine or remove the message from their mailboxes.
10. Identify other potentially affected accounts, including users who clicked the link.

### Containment Considerations

- Preserve evidence before actions that could destroy relevant records.
- Coordinate account restrictions with authorized IT personnel.
- Consider business continuity when restricting critical accounts.
- Record the reason, authorization, timestamp and outcome of every containment action.
- Do not assume that changing a password alone removes all attacker access.

### Expected Outcome

Unauthorized access is restricted, the immediate threat is controlled, and relevant evidence remains available.

---

## 6. Phase Four: Eradication

### Objective

Remove unauthorized access mechanisms and address the weaknesses that allowed the incident to occur.

### Procedures

1. Confirm that compromised credentials have been replaced.
2. Verify that active sessions and relevant authentication tokens have been revoked.
3. Inspect mailbox rules, forwarding settings and delegation permissions.
4. Identify and remove confirmed unauthorized configurations.
5. Review connected applications for suspicious or excessive permissions.
6. Investigate other potentially compromised accounts identified during containment.
7. Determine how the phishing email reached the employee.
8. Identify weaknesses in email filtering, identity security or employee awareness controls.
9. Apply appropriate security improvements and document the remediation.
10. Verify that known attacker access paths have been addressed.

### Expected Outcome

Known unauthorized access mechanisms are removed, identified weaknesses are addressed, and the environment is ready for secure recovery.

---

## 7. Phase Five: Recovery

### Objective

Restore the affected account and associated services to normal operation while maintaining security monitoring.

### Procedures

1. Confirm that containment and eradication are complete.
2. Verify the employee's identity through an approved process.
3. Establish new credentials under the organization's password policy.
4. Reconfigure and validate approved MFA methods.
5. Confirm that unauthorized sessions and access permissions have been removed.
6. Verify mailbox rules, forwarding configurations and connected application permissions.
7. Review recent authentication activity for recurring suspicious behavior.
8. Restore account access after security validation.
9. Monitor the account for additional suspicious activity.
10. Notify relevant stakeholders when normal operations resume.
11. Record the recovery completion time and validation results.

### Recovery Validation Checklist

- [ ] Password securely reset
- [ ] MFA configuration reviewed and verified
- [ ] Active sessions revoked
- [ ] Relevant authentication tokens revoked
- [ ] Suspicious mailbox rules investigated
- [ ] Connected application permissions reviewed
- [ ] Unauthorized access configurations removed
- [ ] Phishing email removed from all mailboxes
- [ ] No continuing suspicious activity identified
- [ ] Account access restored securely
- [ ] Post-recovery monitoring initiated

### Expected Outcome

The affected account is securely restored, business operations resume, and monitoring continues to detect any recurrence.

---

## 8. Phase Six: Post-Incident Review

### Objective

Learn from the incident and improve defenses, detection and response.

### Procedures

1. Hold a lessons-learned review with all involved roles.
2. Establish the root cause and the full attack chain.
3. Review what worked and what failed in detection, response time and communication.
4. Assess whether MFA, email filtering and awareness controls performed as intended.
5. Recommend preventive controls, for example phishing-resistant MFA (FIDO2/passkeys), conditional access policies, stronger email filtering, user awareness training and improved alerting.
6. Assign owners and due dates to each recommendation.
7. Complete the final incident report.
8. Update this playbook based on the findings.

### Expected Outcome

A completed post-incident report, assigned improvement actions, and an updated playbook.

---

## 9. Communication and Escalation

### Objective

Maintain accurate communication between response personnel and relevant stakeholders.

### Internal Communication

- SOC analysts communicate investigation findings and security alerts.
- The Incident Response Lead coordinates response activities.
- IT administrators receive authorized remediation requests.
- Security management receives severity and impact updates.
- The affected employee receives appropriate security instructions.

### Escalation Conditions

Escalate the incident when:

- Multiple employee accounts appear to be affected.
- Unauthorized access continues after containment.
- Sensitive or confidential information may have been exposed.
- Evidence indicates broader organizational compromise.
- Business operations are significantly affected.
- Legal, regulatory or contractual reporting obligations may apply.

### Example Escalation Targets (Training Exercise)

| Trigger | Target |
|---|---|
| Suspected compromise identified by SOC | Notify Incident Response Lead within 30 minutes |
| Compromise confirmed | Notify Security Manager within 1 hour |
| Sensitive data exposure suspected | Escalate immediately to Security Manager |

All external notifications must follow organizational policies and applicable legal requirements.

---

## 10. Digital Evidence Preservation

### Objective

Maintain the integrity, availability and traceability of evidence collected during the investigation.

### Evidence Handling Procedures

1. Preserve original email artifacts wherever possible.
2. Record collection timestamps, time zones and evidence sources.
3. Retain relevant original authentication and security logs.
4. Assign a unique evidence identifier to each artifact.
5. Record the individual responsible for collection.
6. Restrict evidence access to authorized personnel.
7. Document evidence transfers and handling activities.
8. Use cryptographic hashes (for example SHA-256) to verify file integrity.
9. Maintain an evidence handling record throughout the investigation.

### Evidence Register

| Evidence ID | Description | Expected Source | Collected By | Collected (UTC) | SHA-256 |
|---|---|---|---|---|---|
| EV-001 | Original phishing email | Employee report | | | |
| EV-002 | Email headers | Email security system | | | |
| EV-003 | Suspicious URL | Email investigation | | | |
| EV-004 | Authentication logs | Identity provider | | | |
| EV-005 | Mailbox configuration records | Email administration | | | |
| EV-006 | Proxy and DNS logs | Network security tools | | | |

**Evidence Status:** The items above are planned evidence sources. Actual collection, availability and integrity must be verified and recorded.

---

## 11. Incident Closure Criteria

The incident may be formally closed when:

- The investigation scope and findings are documented.
- The affected accounts and assets have been identified.
- Unauthorized access has been contained.
- Known attacker access mechanisms have been addressed.
- Recovery activities have been validated.
- Relevant evidence has been preserved.
- Stakeholder communication requirements have been completed.
- Outstanding risks have been documented and assigned.
- A post-incident review has been completed or formally scheduled.

The Incident Response Lead confirms that closure requirements are satisfied.

---

## 12. Documentation and Reporting

The response team must maintain the following records:

- Incident identification and classification.
- Initial detection and triage findings.
- Investigation notes and supporting evidence.
- Containment and eradication activities.
- Incident timeline and response timestamps.
- Communication and escalation records.
- Recovery validation results.
- Outstanding risks and remediation recommendations.
- Post-incident review findings.

All records should follow organizational documentation and retention policies.

---

## 13. Reference Framework

This playbook follows the incident response lifecycle described in **NIST SP 800-61 Rev. 2** (Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post-Incident Activity).

NIST has since published **Rev. 3**, which aligns incident response with the Cybersecurity Framework (CSF) 2.0 and treats it as part of overall cybersecurity risk management. This playbook keeps the Rev. 2 phase structure because it is clearer for an operational procedure.

Threat techniques referenced in this scenario are mapped to **MITRE ATT&CK** in the scenario document.

This is a simplified educational implementation and not a substitute for an organization's approved incident response policy.

---

## 14. Related Documents

- [README.md](README.md) (Project Overview)
- [scenario.md](scenario.md) (Incident Scenario)
- [response_procedure.md](response_procedure.md) (Response Procedures)
- [incident_timeline.csv](incident_timeline.csv) (Incident Timeline)
- [lessons_learned.md](lessons_learned.md) (Lessons Learned and Post-Incident Report)

---

**Document Classification:** Internal - Training Exercise  
**Project:** IR-OPS (Incident Response Operations)  
**Incident ID:** IR-2026-001  
**Author:** Neelkumar Shrimali  
**Version:** 1.2  
**Last Updated:** December 2026
