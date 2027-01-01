# PPP Digital — Product Boundary & Operating Model

**Version:** 1.0 | **Date:** 2 January 2027 | **Status:** Discovery baseline

## 1. Mission

PPP Digital is the trusted digital service layer for party membership and legitimate organizational processes. It improves service access, process consistency, accountability and organizational learning. It does not decide political outcomes.

## 2. In-scope domains

| Domain | Core capabilities | Authority |
|---|---|---|
| Membership | Application, contact verification, duplicate review, approval, status and correction | Authorized membership officers |
| Digital KTA | Issuance, validation, renewal, suspension, revocation and reissue | Authorized membership officers |
| Organization | Organization directory, position/territory assignments, records and service requests | Authorized party organs |
| Academy | Learning content, enrollment, progress, assessment and certificates | Academy owner |
| Candidate administration | Document checklist, deadlines, completeness and readiness evidence | Authorized selection/verification organs |
| Governance | Audit, complaints, access reviews and service reporting | Designated governance owners |

## 3. Explicitly out of scope

- Voter profiling, voter persuasion or electoral micro-targeting.
- Automated candidate selection, ranking or endorsement.
- Vote buying, inducements or rewards for political support.
- Business commissions, buyer allocation or seller ranking.
- Bulk transfer of membership lists to JE-P3, merchants, advertisers or buyers.
- Unverified claims about candidate eligibility or legal compliance.

## 4. Member lifecycle

Draft → Submitted → Contact verified → Administrative review → Approved / Rejected / Needs correction → Active → Suspended / Resigned / Expired / Revoked.

Each state transition must record actor, time, reason code, relevant evidence reference and appeal/correction path. Duplicate matching is a review signal, not an automatic rejection decision.

## 5. KTA lifecycle and QR design

A digital KTA is a credential pointer, not a portable copy of the member database. The QR should contain an opaque random identifier or signed short-lived validation token. Public validation returns only the minimum necessary fields, such as card status and a privacy-safe display name, where approved by policy.

Never expose NIK, full birth date, phone, home address, identity document, membership history or internal notes in a QR payload or public verification endpoint. Support revocation, replacement, expiry and audit.

## 6. Candidate-administration lifecycle

Application → checklist issued → evidence submitted → completeness review → legal/administrative verification → correction window → readiness report → decision by authorized organ → record closure.

The platform records evidence and workflow. Human authorities remain responsible for interpretation, eligibility decisions, selection and approval. Rules must be versioned by election cycle and date.

## 7. Roles and separation of duties

Illustrative roles: applicant/member, verifier, local operator, regional operator, central operator, academy staff, candidate-administration reviewer, legal reviewer, privacy contact, security administrator and independent auditor.

No user should approve their own privileged access request, override a verification decision without reason, or alter an audit log. Authorization must be enforced server-side and scoped by organizational jurisdiction.

## 8. Integration boundary with JE-P3

A user may choose to create or link a JE-P3 business account. The link is optional, purpose-specific and revocable where legally applicable. Only a minimum identity assertion should be exchanged. Political membership, office, candidate status, campaign activity and internal member records must not be shared as commercial attributes.

See [INTEGRATION_CONTRACT.md](INTEGRATION_CONTRACT.md).

## 9. Required governance documents before production

- Approved authority and delegation matrix.
- Membership policy and KTA issuance policy.
- Candidate-administration rules approved by the competent party organ.
- Privacy notice, data inventory, retention schedule and data-subject request process.
- Security baseline, incident response, backup and access review.
- Operator SOP, support escalation and audit procedures.

## 10. Acceptance principles

The product is acceptable only when users can understand status, correct errors, receive support, and have actions processed by an authorized person. Accessibility, low-bandwidth behavior, privacy and auditability are first-class requirements.
