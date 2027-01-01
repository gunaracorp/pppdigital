# PPP Digital — Security & Privacy Baseline

**Version:** 1.0 | **Applies to:** design, development, test, operations and support

## 1. Data governance

Classify information as Public, Internal, Confidential or Highly Restricted. Member identity documents, national identifiers, credentials, access tokens, sensitive case notes and authentication secrets require the highest protection. Define the purpose, lawful basis, data controller/processor roles, recipients, retention and deletion for each processing activity.

## 2. Minimum controls

- MFA for all privileged roles; phishing-resistant methods preferred.
- Least privilege and server-side authorization.
- Organizational/territory scope enforced on every record query and mutation.
- Short-lived sessions, secure cookies, CSRF protection and rate limits.
- Encryption in transit and at rest; managed secret storage.
- Private object storage; expiring signed URLs; malware scanning.
- No production member data in local development or demo.
- Audit logs for sensitive reads, writes, exports, approvals and access changes.
- Security event monitoring and documented escalation.
- Tested backup restoration and disaster recovery.
- Dependency scanning, secret scanning, code review and penetration testing before production.

## 3. QR/KTA security

QR values must be opaque, non-sequential and revocable. Avoid embedding personal data. Validation endpoints must reveal minimum status information, be rate-limited and resist enumeration. Provide immediate card revocation and reissue.

## 4. Privacy lifecycle

At collection: give a clear notice and collect only what is needed. During processing: enforce role and purpose limits. For sharing: document recipients and legal basis; use contracts where needed. At end of purpose: delete or de-identify according to an approved retention schedule, legal hold and applicable obligations.

## 5. Breach response

Maintain a response plan covering detection, triage, containment, evidence preservation, legal assessment, required notifications, affected-person communication, remediation and lessons learned. Assign incident commander, technical lead, legal/privacy lead and communications owner.

## 6. Supplier and processor controls

Due diligence, security addendum, subprocessor list, incident notice, audit rights, return/deletion of data, cross-border transfer assessment and termination support are required where relevant.

## 7. Prohibited practices

- Hard-code secrets or commit .env files.
- Copy real membership lists into issue trackers or AI prompts.
- Use member data for commercial targeting by default.
- Expose personal information through public KTA QR endpoints.
- Let administrators edit or erase audit history without protected correction records.
- Use a production database dump in a demo environment.

## 8. Legal alignment

The baseline must be reviewed against Indonesia's Personal Data Protection Law (UU 27/2022), applicable electronic-system rules, party internal rules and current guidance. Legal review is required; this document is a technical control baseline, not legal advice.
