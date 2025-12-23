# ADR-001: Architecture Style

## Status
Accepted

## Context
The system needs to support multiple domains such as orders, fulfillment, inventory, delivery, and procurement, while remaining simple to operate during early stages.

## Decision
We chose a modular monolith architecture.

## Rationale
- Clear domain separation inside a single deployment
- Easier debugging and deployment
- Strong transactional consistency
- Avoids premature microservice complexity

## Alternatives Considered
- Microservices: rejected due to operational overhead
- Serverless: rejected due to long-running workflows

## Consequences
The system can later be split into services if scale requires it, without major redesign.