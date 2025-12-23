# FlowerShop Platform — Architecture Design Package

## Overview

FlowerShop Platform is a multi-branch flower shop system that supports online ordering, bouquet fulfillment, delivery, inventory management, and supplier restocking. The platform is designed to coordinate multiple user roles and operational workflows while remaining simple enough for an MVP.

---

## Problem Summary

Traditional flower shops struggle to coordinate online orders, in-store fulfillment, delivery logistics, and inventory tracking across multiple branches. Manual processes lead to stock mismatches, delayed deliveries, and poor customer experience.

This system provides a centralized platform to manage the entire lifecycle of an order, from purchase to delivery and restocking.

---

## Users

- Customers
- Florists
- Couriers
- Suppliers

---

## Core User Flows

1. Customer places an order
2. Florist assembles bouquet
3. Courier delivers the order
4. Customer receives notifications
5. Inventory is updated
6. Low stock triggers supplier restock

---

## Requirements

### Functional
- Online ordering and tracking
- Fulfillment and delivery workflows
- Inventory tracking per branch
- Supplier restocking
- Notifications

### Non-Functional
- Role-based security
- High availability
- Asynchronous processing
- Data consistency
- Observability

---

## Architecture Summary

The system uses two frontend applications (Customer App and Ops App), a public REST API with JWT authentication, a modular monolithic backend, background workers for async tasks, and PostgreSQL as the system of record.

See diagrams in `/docs/diagrams`.

---

## Implementation Teams

MVP is built by two teams:
- Backend & Data Team
- Frontend & API Team

In Phase I, teams evolve into specialized frontend, backend, and platform teams.

---

## Risks

- Inventory drift
- Delivery delays
- Async job failures
- External API reliability