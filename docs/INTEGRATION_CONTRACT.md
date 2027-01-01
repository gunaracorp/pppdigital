# PPP Digital ↔ JE-P3 Integration Contract

**Version:** 1.0 | **Default:** no cross-platform data sharing

## 1. Purpose

Permit a person to independently link accounts or access an approved shared service without combining membership and commercial databases.

## 2. Integration principles

1. Separate data stores, controllers, policies and administrative roles.
2. Account linking is optional and purpose-specific.
3. Exchange minimum identity assertions only.
4. Do not export political affiliation, membership status, office, candidacy, campaign or internal organization attributes to JE-P3.
5. Do not import merchant, buyer, order or revenue data into political-member profiles for political decisions.
6. Consent and other legal bases must be documented; consent is not a substitute for every legal obligation.
7. Revocation and unlinking must be supported where appropriate.
8. All requests must be authenticated, authorized, scoped, logged and versioned.

## 3. Allowed minimal claims (subject to legal review)

- Pairwise opaque account identifier.
- Verified contact status if required for authentication and explicitly authorized.
- Display name only where strictly necessary.
- Account-link status and timestamp.

## 4. Disallowed claims

- Political affiliation or membership category.
- Candidate status, party office, campaign contribution or support history.
- Voter/constituent attributes or political opinions.
- Internal membership notes, identity documents or membership database exports.

## 5. API and event contract

Use OAuth 2.1 / OpenID Connect patterns where feasible, with narrow scopes, PKCE for public clients, short-lived tokens, audience restriction, key rotation and explicit versioning. No direct database-to-database connection. No unbounded bulk sync. Include correlation ID, idempotency key, timestamp, actor, scope and audit reference.

## 6. Operational governance

Each platform appoints a product owner, security owner, privacy contact and incident contact. Joint changes require review by both owners. A cross-platform incident triggers containment in both systems, but each owner remains accountable for its own data domain.
