
<div align="center">

# PPP DIGITAL

### Digital Membership, Organization & Leadership Platform

**Tertib organisasi. Terlindungi datanya. Terukur layanannya.**

[![Platform](https://img.shields.io/badge/Platform-PPP%20Digital-0B6B53?style=for-the-badge)](https://github.com/gunaracorp/pppdigital)
[![Focus](https://img.shields.io/badge/Focus-Membership%20%7C%20KTA%20%7C%20Academy-245A78?style=for-the-badge)](#01-product-at-a-glance)
[![Governance](https://img.shields.io/badge/Design-Privacy--First-805AD5?style=for-the-badge)](#08-trust-security--privacy)

**Repository:** [gunaracorp/pppdigital](https://github.com/gunaracorp/pppdigital)  
**Product:** [pppdigital.id](https://pppdigital.id) · **Business ecosystem:** [JE-P3 / pppbisnis.com](https://github.com/gunaracorp/pppbisnis)

</div>

---

> PPP Digital is the digital service platform for PPP membership, organizational operations, member services, education and cadre development, and candidate-administration workflows. It makes authorized processes easier to access, easier to verify and easier to audit—while protecting the privacy and rights of members.

## 01 · Product at a glance

PPP Digital is not the JE-P3 marketplace and is not a commercial lead-generation system. It serves the party's authorized organizational workflows.

| Domain | Platform capability |
|---|---|
| Membership | Registration, contact verification, duplicate review, approval and member services |
| Digital KTA | Card issuance, QR validation, renewal, suspension, revocation and reissue |
| Organization | Authorized hierarchy, territorial administration, assignments and activity records |
| Academy | Education, learning progress, assessment, attendance and certificates |
| Candidate administration | Document checklist, deadline tracking, completeness review and administrative readiness |
| Governance | Role-based access, audit trail, complaints, support, reporting and continuity |

**Product promise:** one accountable digital service for each authorized member and organizational role—not a collection of disconnected forms.

## 02 · The two-platform model

PPP Digital and JE-P3 are connected initiatives with different purposes, operators, data domains and financial boundaries.

| PPP Digital | PPP Business / JE-P3 |
|---|---|
| Party membership and organization | Open business and export ecosystem |
| KTA and member services | Merchant, producer and cooperative services |
| Education and cadre development | Business and export academy |
| Candidate-document administration | Village commodity intelligence and export operations |
| Party governance and audit | Commercial contracts, orders, logistics and settlements |

A person may independently participate in both platforms, but membership status is not a commercial qualification. JE-P3 access, buyer allocation, price, commissions and business opportunities must never depend on political affiliation, campaign activity or electoral support. Data sharing is purpose-limited, separately authorized and revocable where applicable.

## 03 · Core user journeys

### A. Member registration and verification

Draft → Submitted → Contact verified → Administrative review → Approved / Rejected / Needs correction → Active

Every decision records the authorized actor, timestamp, reason, evidence reference and audit event. Duplicate detection supports human review; it must not automatically deny a legitimate applicant.

### B. Digital KTA

Eligible → Issued → Active → Renewal due → Renewed / Suspended / Revoked / Reissued

KTA QR codes use an opaque, signed and revocable reference. They must not expose NIK, date of birth, phone number, address, identity-document images or membership history. Public validation returns only the minimum information needed to confirm card validity.

### C. Learning and cadre development

Enrolled → Learning → Assessment → Completed → Certificate issued

Learning records belong to the learner. Course completion is not an automatic candidate endorsement or political ranking.

### D. Candidate administration

Application → Checklist → Documents submitted → Completeness review → Legal/administrative verification → Correction → Ready for authorized decision → Closed

The platform organizes documents and deadlines. It does not select candidates, replace party decision-makers, predict voter behavior or automate political judgments. Applicable internal rules and election regulations must be reviewed by authorized legal personnel and maintained as versioned sources.

## 04 · Product principles

1. **Legitimate authority:** every approval and privileged action has an accountable owner.
2. **Privacy by design:** collect only necessary data for a clearly stated purpose and lawful basis.
3. **Fair process:** applicants can correct records, understand status and access support.
4. **Separation of duties:** submission, review, approval, security administration and audit are distinct responsibilities.
5. **Traceability:** sensitive changes create durable audit events.
6. **Accessibility:** mobile-first, low-bandwidth friendly, readable and usable by members with different digital skills.
7. **No political inducement:** no vote buying, supporter scoring, voter profiling or benefits conditioned on electoral support.
8. **No commercial cross-use by default:** party membership data is not a JE-P3 marketing list.

## 05 · User roles

Role definitions must be mapped to the currently valid AD/ART, official organizational decisions and delegated authority. Illustrative roles include:

- Member / applicant
- Membership verifier
- Local organizational operator
- Regional organizational operator
- Central organizational operator
- Academy instructor / learner-support officer
- Candidate-administration reviewer
- Legal/compliance reviewer
- Privacy officer / data protection contact
- Security administrator
- Independent auditor / oversight role
- Platform administrator

Authorization must be enforced server-side with least privilege and organizational-scope checks. Hiding a button in the browser is not access control.

## 06 · Logical product architecture

    Member & Applicant Experience ─┐
    Organization Operations ───────┼── PPP Digital Application
    Academy & Candidate Services ──┘             │
                                                  ├── Identity & Access Control
                                                  ├── Membership Domain
                                                  ├── KTA & QR Validation
                                                  ├── Learning Domain
                                                  ├── Candidate Administration
                                                  ├── Audit & Reporting
                                                  └── PPP Digital Data Store
                                                           │
                          Explicit, purpose-limited consent │
                                                           ▼
                                                JE-P3 Integration Gateway
                                                           │
                                                           ▼
                                                  PPP Business / JE-P3

This is a logical target architecture, not a claim that every component is already implemented. The actual framework, database, authentication provider, hosting and deployment model must be confirmed through a repository and environment audit before implementation decisions are locked.

## 07 · Build sequence

| Stage | Priority | Outcome |
|---|---:|---|
| Foundation | P0 | Repository audit, authority matrix, data map, product boundary and threat model |
| Member MVP | P0 | Registration, contact verification, review queue, member profile and lifecycle |
| KTA MVP | P0 | Card generation, private QR validation, revoke and reissue |
| Organization | P1 | Territory-scoped roles, organization directory and operator workflows |
| Academy | P1 | Course catalog, progress, assessment, attendance and certificates |
| Candidate administration | P2 | Versioned checklist, deadlines, evidence and readiness workflow |
| Scale & assurance | P2 | Performance, accessibility, DR, independent security review and analytics |

**Do not build every module at once.** Complete and test the member/KTA workflow before broadening the application.

## 08 · Trust, security & privacy

Minimum controls before production:

- Document data controller/processor roles, purpose, lawful basis, recipients and retention.
- Maintain a data inventory, classification, privacy notice and data-subject request workflow.
- Enforce MFA for privileged users, secure sessions, rate limits and least-privilege access.
- Protect files with private object storage, malware scanning and expiring download URLs.
- Encrypt data in transit and at rest; protect secrets with a managed secret store.
- Log privileged reads and writes without copying sensitive payloads into logs.
- Use synthetic data in development and staging.
- Test backup restoration, incident response and account recovery.
- Conduct security testing and privacy review before each material release.

**Never commit:** PATs, API keys, passwords, private keys, production environment files, real member data, KTP/passport images, production database dumps or unredacted support records.

## 09 · Repository map

    pppdigital/
    ├── README.md
    ├── docs/
    │   ├── README.md
    │   ├── PRODUCT_BOUNDARY.md
    │   ├── MVP_BACKLOG.md
    │   ├── SECURITY_PRIVACY_BASELINE.md
    │   ├── INTEGRATION_CONTRACT.md
    │   ├── ROADMAP_16_WEEKS.md
    │   └── DOCUMENT_REGISTER_39.md
    └── references/
        └── README.md

The map describes the intended documentation layout. Source-code folders should be added only after the repository audit confirms the current application structure.

## 10 · Documentation & delivery

Start with the [documentation index](docs/README.md):

- [Product boundary and workflows](docs/PRODUCT_BOUNDARY.md)
- [MVP backlog and exit gates](docs/MVP_BACKLOG.md)
- [Security and privacy baseline](docs/SECURITY_PRIVACY_BASELINE.md)
- [JE-P3 integration contract](docs/INTEGRATION_CONTRACT.md)
- [16-week delivery roadmap](docs/ROADMAP_16_WEEKS.md)
- [39-document register](docs/DOCUMENT_REGISTER_39.md)

Each controlled document should carry an owner, approver, version, effective date, classification, source of truth and review date.

## 11 · Product status

| Area | Status |
|---|---|
| Product boundary | Defined as target direction |
| Logical workflows | Initial specification |
| MVP backlog | Prioritized for discovery |
| Legal/authority mapping | Requires approved PPP source documents and legal review |
| Repository implementation | Pending technical audit |
| Production readiness | Not yet certified |

Status labels describe documentation maturity; they are not claims of production capability.

## 12 · Working agreements

- Work in small, reviewable pull requests.
- Never overwrite an unknown production convention without inspection.
- Add migrations and tests with schema changes.
- Document API and permission changes.
- Keep secrets and real personal data out of Git.
- Require product-owner and technical review for scope changes.
- Treat legal requirements as versioned sources with an owner and review date.

---

<div align="center">

**PPP DIGITAL**  
*One trusted digital service for membership, organization and leadership development.*

**Governance first · Privacy always · Service by design**

</div>

## Documentation

The working specifications are maintained in [docs/](docs/README.md):

- [Product boundary and operating model](docs/PRODUCT_BOUNDARY.md)
- [MVP backlog and acceptance gates](docs/MVP_BACKLOG.md)
- [Security and privacy baseline](docs/SECURITY_PRIVACY_BASELINE.md)
- [Candidate-administration guardrails](docs/CANDIDATE_ADMINISTRATION_GUARDRAILS.md)
- [JE-P3 integration contract](docs/INTEGRATION_CONTRACT.md)
- [16-week roadmap](docs/ROADMAP_16_WEEKS.md)

The cross-platform concept paper is maintained canonically in the [JE-P3 repository](https://github.com/gunaracorp/pppbisnis/blob/main/docs/04_WHITEPAPER_CONCEPT_PAPER_PPP_UNIVERSE.md). PPP Digital retains its own mandate, member data and governance controls.
