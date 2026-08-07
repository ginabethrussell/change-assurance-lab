# ADR-001: Use a System-Agnostic Assurance Core

- **Status:** Accepted
- **Date:** 2026-08-07

## Context

Change Assurance Lab is intended to model a reusable approach to assurance over business-system changes.

The project is informed by experience with financial-system change validation, but it does not have access to the original proprietary applications, production environments, or internal system integrations.

Attempting to reproduce a specific application workflow would introduce several problems:

- the prototype could incorrectly assume how proprietary systems behave;
- application-specific logic could make the framework difficult to reuse elsewhere;
- synthetic testing could be mistaken for validation of real production behavior;
- changes to an organization's technology stack could require redesigning the assurance model;
- and the project could become focused on reproducing systems rather than solving the assurance problem.

The assurance requirements themselves are more durable than any individual application.

Examples include:

- identifying what changed;
- defining expected behavior;
- determining impact;
- selecting appropriate test scenarios;
- comparing expected and observed results;
- managing exceptions;
- retaining supporting evidence;
- documenting the acceptance decision;
- and preserving sufficient change history for future audit or review.

## Decision

Change Assurance Lab will use a **system-agnostic assurance core**.

The core model will represent assurance concepts independently of the applications that generate or store information.

Core objects will include:

- Change
- Expected Rule
- Impact
- Test Scenario
- Observation
- Validation Result
- Exception
- Evidence
- Decision
- Assurance Record

The primary traceability chain is:

**Change → Expected Rule → Impact → Test Scenario → Observation → Validation Result → Exception / Evidence → Decision → Assurance Record**

External systems will interact with this model through replaceable interfaces or adapters rather than being embedded in the assurance logic.

### Evidence Adapters

Evidence adapters will translate observations from external sources into the common assurance model.

Potential sources may include:

- CSV or Excel files;
- API responses;
- database queries;
- ERP or financial-system reports;
- application logs;
- test-management exports;
- or other authorized evidence sources.

For the MVP, synthetic files will represent these external observations.

### Retention Adapter

The framework will also separate the Assurance Record from the platform used to retain it.

Potential production retention mechanisms could include:

- document-management repositories;
- records-management platforms;
- change-management systems;
- test-management systems;
- object storage;
- enterprise content-management platforms;
- or version-controlled repositories where appropriate.

The MVP may use repository-based artifacts to demonstrate the retention concept, but GitHub will not be treated as the required production repository for future adopters.

## Consequences

### Positive

- The assurance lifecycle remains reusable across different organizations and technologies.
- Synthetic evidence can be used without pretending to reproduce production systems.
- Future implementations can replace synthetic inputs with authorized real-system observations.
- Changes to underlying applications should require changes primarily to adapters and business rules rather than the assurance core.
- The project remains suitable as a generalized change-assurance prototype rather than a recreation of one company's workflow.
- Assurance requirements and evidence requirements can evolve independently from system integrations.

### Tradeoffs

- The MVP will not demonstrate real production integration.
- Some application-specific validation requirements cannot be discovered or proven using synthetic data.
- Adapter interfaces may need refinement when the framework is connected to real systems.
- System-specific workflows may require additional metadata or validation rules not represented in the initial MVP.
- The abstraction must not become so generic that meaningful assurance requirements are lost.

## Constraints

The project must not claim that synthetic validation proves the behavior of a real production system.

Application-specific behavior should only be represented when it is supported by authorized information or intentionally defined as synthetic demonstration behavior.

The assurance core should avoid dependencies on:

- proprietary screen layouts;
- application-specific navigation;
- undocumented internal behavior;
- proprietary identifiers unless represented as configurable data;
- or organization-specific evidence repositories.

## Design Test

When evaluating a new feature, ask:

1. Would this capability still be useful if the underlying application were replaced?
2. Is this an assurance requirement or an implementation detail?
3. Can synthetic observations be replaced with real authorized observations without redesigning the core?
4. Does the feature belong in the assurance model, a business-rule configuration, an evidence adapter, or a retention adapter?
5. Does it improve traceability, validation, evidence, exception handling, decision-making, or retained change history?

## Alternatives Considered

### Build the MVP Around a Specific Financial-System Workflow

**Rejected.**

This could produce a more realistic demonstration of one workflow but would rely on assumptions about proprietary systems and reduce portability.

### Build Separate Assurance Logic for Each Source System

**Rejected for the MVP.**

This would tightly couple validation logic to application integrations and make cross-system traceability harder to maintain.

### Model Only a Generic Testing Workflow

**Rejected.**

A simple testing workflow would omit important assurance concepts such as controlled expected state, impact analysis, evidence retention, exception disposition, approval, and durable change history.

## Future Review

Revisit this decision if real implementation experience demonstrates that:

- important assurance requirements cannot be represented through the common model;
- adapter boundaries create excessive complexity;
- or certain system-specific capabilities need to become first-class assurance concepts.

Any such changes should preserve the goal of separating durable assurance requirements from replaceable technology implementations.
