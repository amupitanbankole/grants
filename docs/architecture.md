# System Architecture

## Product decisions

- Working name: Global Funding Platform (temporary).
- Applicants: individuals and organisations worldwide.
- Decisions: human review, then committee approval.
- Funding scope: grants, fellowships, scholarships, prizes, matching grants, recoverable grants, equity, debt, guarantees and technical assistance.
- The platform records funding administration; it does not custody applicant funds or execute transfers.

## Application architecture

Use a modular monolith in Laravel. Keep domain boundaries clear while avoiding premature microservices.

| Module | Responsibility |
|---|---|
| Identity & Access | Accounts, roles, permissions, sessions, MFA |
| Candidate & Organisation | Applicant profiles, organisations, memberships, verification |
| Programmes | Funding calls, instruments, eligibility, budgets, deadlines, countries |
| Applications | Forms, answers, documents, revisions, status history |
| Assessment | Reviewer assignment, conflicts, scoring, committee decisions |
| Awards | Agreements, conditions, approved commitments, schedules |
| Accounting | Chart of accounts, periods, journal entries and lines, reconciliations |
| Disbursement | Approval workflow, payment evidence, reconciliation |
| Projects | Milestones, reports, expenditure evidence, outcomes |
| Communications | Notifications, messages, support, email logs |
| Compliance | Consent, KYC/AML checks, audit and security events |
| Reporting | Operational, programme and financial reports |

## Key workflow

Registration → profile completion → programme discovery → eligibility check → application submission → screening → independent human assessment → committee decision → agreement → award activation → scheduled disbursement recording → project monitoring → final report and closure.

Application state and financial state must remain separate. A successful application decision does not itself create a cash balance.

## Financial integrity rules

1. An award commitment is not automatically cash received or cash held.
2. Record a disbursement only when an authorised finance user records verified evidence.
3. Record expenditure separately from disbursement.
4. Use balanced double-entry journals for posted accounting events.
5. Posted journal entries are immutable. Correct mistakes with linked reversal and replacement entries.
6. Enforce separation of duties: a person must not approve their own disbursement or journal posting.
7. Never present an internal ledger as a bank account or stored-value wallet.

Example reporting: approved award 50,000; disbursed 20,000; undisbursed commitment 30,000; reported expenditure 5,000; unspent disbursed funds 15,000. These are distinct measures.

## Technical standards

- PHP 8.3+ and Laravel 13.
- MySQL 8.0+ for development and production.
- Bootstrap 5, server-rendered Blade views, and modest JavaScript.
- Private storage for identity and application documents.
- Queue and scheduler abstractions for notifications and background work.
- Form Requests for validation, Policies/Gates for authorization, service classes for domain operations.
- Automated tests for permissions, workflow transitions, and financial invariants.
- UTC timestamps in storage; explicit currency codes and decimal precision for money.
- No secrets committed to Git. Use the local environment file and environment variables in deployment.

## Initial domain conventions

- Primary keys: unsigned big integers unless a specific integration requires UUID/ULID.
- Money: DECIMAL columns plus ISO 4217 currency code; never floating point.
- Countries: ISO 3166-1 alpha-2.
- Amounts from different currencies are never added without a documented exchange-rate conversion.
- All consequential admin and finance actions are auditable.
