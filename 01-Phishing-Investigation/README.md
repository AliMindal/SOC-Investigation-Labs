# Lab 01 — Phishing Email Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Investigation type | Simulated SOC investigation |
| Analyst | Ali Osman |
| Attack category | Credential phishing |
| Classification | True positive |
| Recommended severity | High |
| Incident status | In progress |

## 2. Investigation Objective

Investigate a reported phishing email, identify malicious indicators, determine the attack scope, assess potential account compromise, and recommend appropriate containment and remediation actions.

## 3. Initial Email Triage

The suspicious email impersonated Microsoft 365 Support and attempted to persuade recipients to verify their account credentials.

### Identified Indicators

- Suspicious sender domain.
- Urgent language in the subject.
- Generic recipient greeting.
- Threat of account suspension within 24 hours.
- Suspicious destination URL.
- Microsoft 365 brand impersonation.

The initial assessment identified credential harvesting as the likely attack objective.

## 4. Email Authentication Analysis

| Authentication | Result |
|---|---|
| SPF | Pass |
| DKIM | Pass |
| DMARC | Fail |

The DMARC failure indicated an authentication alignment issue with the visible From domain.

The Return-Path and Reply-To domains also differed from the From domain.

Passing SPF and DKIM alone does not establish email legitimacy. Legitimate third-party email providers may also use different sending domains, so additional evidence was required.

## 5. Attack Scope

| Metric | Count |
|---|---:|
| Targeted employees | 12 |
| Emails delivered to inboxes | 8 |
| Quarantined emails | 4 |
| Employees who clicked the URL | 2 |
| Employees with observed high-risk sign-ins | 1 |

Simulated URL sandbox analysis confirmed that the destination contained a fraudulent Microsoft 365 login page.

## 6. Incident Timeline

| Time | Observed activity |
|---|---|
| 09:15 | Employee A clicked the phishing URL |
| 09:18 | Employee B clicked the phishing URL |
| 09:22 | Employee A recorded a successful high-risk sign-in from an unfamiliar country |

## 7. Findings and Impact

Employee A was prioritized for investigation because the successful high-risk sign-in indicated potential account compromise.

Employee B remained at risk of credential theft despite having no observed suspicious sign-in in the supplied evidence.

The remaining six recipients with delivered emails were potentially exposed.

Credential theft and unauthorized account access could not be conclusively established from the available evidence.

The phishing alert was classified as a true positive.

## 8. Recommended Remediation

- Investigate and contain Employee A's potentially compromised account.
- Reset affected credentials where appropriate.
- Revoke active sessions.
- Enforce MFA through Conditional Access.
- Investigate Employee B's identity activity.
- Remove malicious emails from affected mailboxes.
- Block the malicious URL.
- Monitor related alerts and suspicious activity.

## 9. Relevant Microsoft Security Solutions

- Microsoft Defender for Office 365
- Microsoft Defender XDR
- Microsoft Entra ID Protection
- Microsoft Safe Links
- Microsoft Entra Conditional Access

## 10. MITRE ATT&CK Mapping

- T1566.002 — Phishing: Spearphishing Link

## 11. Lessons Learned

- Passing SPF and DKIM does not guarantee email legitimacy.
- Clicking a phishing URL does not confirm credential theft.
- Suspicious sign-ins require further investigation.
- Incident response must address the entire attack scope.
- Password resets should be accompanied by appropriate session revocation.
- Analysts must distinguish confirmed evidence from assumptions.

## 12. Lab Disclaimer

This investigation was completed using fictional evidence in a guided SOC training simulation during my Microsoft SC-200 certification preparation.

The analysis and investigation decisions were performed as a learning exercise with mentor feedback.

No live Microsoft Defender tenant was accessed, and no remediation actions were executed against real accounts or systems.
