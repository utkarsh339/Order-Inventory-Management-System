# Order & Inventory Management System (OIMS)

OIMS is a production-oriented Order and Inventory Management System being built with .NET to model real-world workflows for catalog management, multi-warehouse inventory, stock reservations, orders, warehouse transfers, auditability, and reporting.

## Project Goals

* Build a production-quality backend system using modern .NET.
* Apply structured SDLC practices from requirements through deployment and maintenance.
* Model inventory workflows with explicit business rules and controlled state transitions.
* Handle concurrency, transactions, idempotency, and stock consistency deliberately.
* Maintain clear architectural boundaries without introducing unnecessary complexity.

## Technology Direction

* .NET 10
* ASP.NET Core Web API
* C#
* Entity Framework Core
* SQL Server
* xUnit
* Git and GitHub
* Docker
* GitHub Actions
* Azure

## Solution Structure

* `Oims.Domain` — Core domain concepts and business invariants.
* `Oims.Application` — Application use cases and workflow orchestration.
* `Oims.Infrastructure` — Persistence and external infrastructure implementations.
* `Oims.Api` — HTTP API host and composition root.

## Current Status

Repository and solution bootstrap is in progress. The first planned implementation vertical slice is:

**Catalog — Create Product**

## Development Approach

The project follows a risk-based engineering approach:

* simple workflows remain simple,
* critical inventory workflows receive deeper concurrency and transaction analysis,
* business logic stays out of controllers,
* architecture patterns are introduced only when justified,
* tests are written alongside implementation and expanded during dedicated testing milestones.
