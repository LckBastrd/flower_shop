# ADR-002: API Paradigm

## Status
Accepted

## Context
The system serves multiple frontend clients and operational users and needs a simple, secure API.

## Decision
We use REST APIs.

## Rationale
- Simple and widely understood
- Easy to secure with JWT
- Works well with multiple clients

## Alternatives Considered
- GraphQL: added complexity not justified for MVP
- gRPC: not suitable for browser-based clients

## Consequences
REST allows rapid development and clear API contracts.