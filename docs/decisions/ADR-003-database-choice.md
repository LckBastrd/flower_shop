# ADR-003: Database Choice

## Status
Accepted

## Context
The system manages transactional data such as orders, inventory, and deliveries that require strong consistency.

## Decision
We use PostgreSQL as the primary database.

## Rationale
- ACID guarantees
- Relational modeling fits domain well
- Mature tooling and ecosystem

## Alternatives Considered
- MongoDB: weaker consistency guarantees
- DynamoDB: complex modeling and operational cost

## Consequences
PostgreSQL provides reliability and flexibility for future growth.