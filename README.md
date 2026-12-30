# Global Funding Platform (working title)

A worldwide funding-programme and award-management platform for individuals and organisations.

> Development working title only. This project is independent and is not affiliated with any existing funding organisation.

## Approved architecture

- Laravel (PHP) modular monolith
- MySQL 8
- Bootstrap 5
- Candidate and administration portals
- Human assessment followed by committee approval
- Worldwide applicant eligibility
- Double-entry accounting with immutable posted journals
- Award commitments kept separate from actual disbursements and recorded expenditure

The platform records financial commitments, disbursement evidence and project expenditure. It does not hold client funds, operate a stored-value wallet, or execute bank transfers.

## Development

Module 1 establishes the Laravel application foundation, environment configuration, database connection, baseline documentation and automated quality checks. See [docs/architecture.md](docs/architecture.md) and [docs/development-setup.md](docs/development-setup.md).

## Modules

1. Foundation
2. Authentication and security
3. Public website
4. Candidate management
5. Funding programme management
6. Application management
7. Assessment and approval
8. Funding awards and agreements
9. Financial accounting
10. Disbursement and project monitoring
11. Communications and reporting
12. Security testing and deployment
