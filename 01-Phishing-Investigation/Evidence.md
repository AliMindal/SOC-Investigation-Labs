
# Supporting Evidence — INC-001

## Evidence Disclaimer

All evidence in this file is fictional and was supplied as part of a guided SOC investigation simulation. No real employee information or active malicious URLs are included.

## Evidence 001 — Suspicious Email

| Field | Value |
|---|---|
| Display name | Microsoft 365 Support |
| Sender | support@ms365-verification.example |
| Recipient | employee@company.example |
| Subject | URGENT: Your account will be suspended |

### Email Body

> Dear Employee,
>
> We detected unusual activity on your Microsoft 365 account.
>
> Your account will be suspended within 24 hours unless you verify your credentials immediately.
>
> Verify Your Account
>
> Thank you,
>
> Microsoft 365 Security Team

### Destination URL (Defanged)

`hxxps://ms365-verification[.]example/login`

## Evidence 002 — Email Metadata

| Field | Value |
|---|---|
| From | support@ms365-verification.example |
| Return-Path | bounce@mailer-service.example |
| Reply-To | support@account-recovery.example |
| SPF | Pass |
| DKIM | Pass |
| DMARC | Fail |
| Delivery action | Delivered |
| Delivery location | Inbox |
| Attachment count | 0 |
| URL count | 1 |

## Evidence 003 — Campaign Analysis

| Metric | Result |
|---|---:|
| Targeted employees | 12 |
| Delivered emails | 8 |
| Quarantined emails | 4 |
| Employees who clicked | 2 |

### Simulated URL Sandbox Results

- Verdict: Malicious
- Page behavior: Fraudulent Microsoft 365 login page
- Suspected objective: Credential harvesting

### Employee Activity

| Time | Employee | Activity |
|---|---|---|
| 09:15 | Employee A | Clicked malicious URL |
| 09:18 | Employee B | Clicked malicious URL |
| 09:22 | Employee A | Successful sign-in from unfamiliar country |

Employee A's sign-in risk was classified as High.

## Indicators of Compromise (IOCs)

| Type | Indicator |
|---|---|
| Sender address | support@ms365-verification.example |
| Sender domain | ms365-verification.example |
| Return-Path domain | mailer-service.example |
| Reply-To domain | account-recovery.example |
| Malicious URL | hxxps://ms365-verification[.]example/login |

All indicators are fictional. The Return-Path and Reply-To domains are suspicious contextual indicators, not independently confirmed malicious domains.

## Evidence Limitations

- Raw email headers were not supplied.
- No IP addresses or file hashes were supplied.
- Credential submission was not confirmed.
- Unauthorized account access was not conclusively established.
- No live security tools were used.

## Related Investigation

[Full Investigation Report](README.md)
