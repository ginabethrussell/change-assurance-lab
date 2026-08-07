# Change Assurance Lab
## Project Charter

## Project Purpose

**Change Assurance Lab** is a prototype framework for managing and evidencing assurance over business-system changes.

The project is informed by experience with financial-system change validation in a real operational environment, but it is intentionally designed to be **system-agnostic and organization-independent**.

Its purpose is to explore how organizations can consistently answer:

- What changed?
- What behavior is expected?
- What could be affected?
- What needs to be tested?
- What actually happened?
- What evidence supports the result?
- What exceptions remain?
- Is the change ready to be accepted?
- What evidence should be retained, where should it be stored, and how should the history of the accepted change be preserved for future audit or review?

The project will demonstrate these concepts using synthetic and representative data rather than attempting to reproduce any proprietary system or company-specific testing environment.

---

## Problem Statement

Changes to interconnected business systems can affect transactions, financial results, customer or user experiences, interfaces, and downstream processes.

Assurance over those changes is often distributed across:

- change requests,
- configuration references,
- test cases,
- spreadsheets,
- system extracts,
- screenshots,
- defect records,
- supporting evidence,
- approval records,
- and reviewer knowledge.

This can make it difficult to establish clear traceability from the original change through testing and final approval, or to reconstruct the basis for an accepted change months or years later.

The Change Assurance Lab will explore a reusable operating model in which a change can be followed through a defined assurance lifecycle:

**Change → Expected State → Impact → Test → Observation → Validation → Exception → Evidence → Decision → Assurance Record**

The framework should remain useful even when the applications, technologies, or methods used to obtain and retain evidence differ between organizations.

---

## Project Objective

Design and prototype a lightweight **Change Assurance Framework** that provides structured traceability from a business-system change through expected behavior, impact analysis, validation, evidence, exception management, review, and durable retention of the accepted change history.

The MVP will demonstrate that this assurance model can operate independently of a specific source application.

The prototype should be capable of using **synthetic observations during development** while allowing equivalent observations from real systems, reports, exports, APIs, or other evidence sources to be substituted in a future implementation.

The MVP should also demonstrate how a completed change can produce a durable **Assurance Record** containing or linking the evidence necessary for later audit, review, or historical reconstruction.

---

## Origin and Generalization

The project is inspired by experience observing and participating in a recurring financial-system testing lifecycle involving configuration changes, expected financial postings, regression scenario selection, transaction validation, evidence capture, and review.

Change Assurance Lab does **not** attempt to reproduce any organization's proprietary systems, processes, data, application behavior, or internal controls.

Instead, the project abstracts lessons from that experience into a generalized assurance pattern that could apply to environments such as:

- accounting and ERP systems,
- billing systems,
- payment platforms,
- subscription systems,
- payroll systems,
- operational applications with financial downstream effects,
- revenue systems,
- or other interconnected business applications.

The systems may differ, but the underlying assurance questions remain similar.

---

## Core Design Principle

### Model Assurance Contracts, Not Applications

Change Assurance Lab will model the information required to perform assurance rather than reproducing the applications that generate that information.

Each assurance stage should therefore be expressible as:

**Input → Rule → Output → Evidence**

For example:

### Financial-State Validation

Observed financial-state records  
→ Compare required state with observed state  
→ Pass or exception  
→ Source observation + validation result

### Downstream Transaction Validation

Observed source transaction and downstream records  
→ Compare actual treatment with expected treatment  
→ Pass or exception  
→ Transaction evidence + validation result

This allows synthetic fixtures to be used during development while preserving the ability to replace them with authorized real-system observations in another environment.

The same principle applies to evidence storage. The assurance framework should define **what must be retained and how it remains traceable**, while allowing each organization to determine the technologies used to store that record.

---

# Change Assurance Lifecycle

## 1. Change Intake

Capture the proposed business or system change and enough context to determine what may be affected.

Examples include:

- change description,
- effective date,
- business capability affected,
- system or interface areas affected,
- configuration being changed,
- affected populations or transaction types,
- change owner,
- and source documentation.

**Assurance question:**  
*What changed?*

---

## 2. Expected State

Define the approved behavior that should exist after the change.

Expected state may describe:

- transactions,
- calculations,
- financial postings,
- configuration behavior,
- downstream records,
- customer-facing outcomes,
- eligibility rules,
- or other observable results.

Expected-state information should be versioned or otherwise associated with the applicable change so that the basis for testing can be reconstructed later.

**Assurance question:**  
*What should happen?*

---

## 3. Pre-Implementation or Upstream Validation

Validate relevant outputs produced before the change reaches downstream operational processes.

This stage is intentionally generic. Depending on the organization, evidence could originate from:

- configuration engines,
- booking systems,
- ERP modules,
- billing applications,
- interfaces,
- APIs,
- reports,
- or other upstream systems.

**Assurance question:**  
*Did the upstream process produce the expected result?*

---

## 4. Impact Analysis

Determine what additional testing is required because of the change.

Impact analysis considers relevant dimensions such as:

- transaction type,
- configuration,
- user or customer population,
- system interface,
- workflow,
- business rule,
- downstream dependency,
- or risk level.

Testing should be **risk-based rather than automatically exhaustive**.

The impact analysis should be retained as part of the change history so a later reviewer can understand why particular scenarios were or were not selected.

**Assurance question:**  
*What could this change affect, and therefore what needs to be tested?*

---

## 5. Required-State Validation

Confirm that prerequisite records or conditions exist before downstream testing begins.

This stage generalizes the concept of verifying that an entity has been correctly established in a downstream system before transactions involving that entity are tested.

Examples might include:

- customer account state,
- financial records,
- employee setup,
- subscription status,
- account configuration,
- eligibility records,
- or required downstream postings.

**Assurance question:**  
*Is the downstream environment in the expected state before further testing occurs?*

---

## 6. Downstream / End-to-End Validation

Evaluate observed downstream behavior for the scenarios identified through impact analysis.

Rather than assuming a particular application chain, the framework represents this generically as:

**Observed source event → observed downstream result → observed user/business outcome**

Evidence may come from applications, exported data, reports, APIs, screenshots, database queries, or other authorized sources.

**Assurance question:**  
*Did the affected process behave correctly end to end?*

---

## 7. Evidence and Exception Management

Capture sufficient information to support each validation conclusion.

Each result should be traceable to:

- the change,
- expected behavior,
- scenario,
- observations,
- validation result,
- evidence,
- and any exception.

Exceptions may include:

- missing results,
- unexpected results,
- incorrect values,
- incorrect state,
- integration failures,
- configuration discrepancies,
- or unresolved business-rule questions.

Evidence should be managed with eventual retention in mind. The framework should distinguish between temporary working artifacts and evidence that is material to the final assurance conclusion.

**Assurance question:**  
*Can another reviewer independently understand what happened?*

---

## 8. Review and Decision

Summarize the assurance work performed and determine whether the change is sufficiently validated.

The review should make visible:

- testing scope,
- scenarios completed,
- results,
- outstanding exceptions,
- exception dispositions,
- residual risk,
- supporting evidence,
- reviewer conclusions,
- and approval status.

**Assurance question:**  
*Is there sufficient evidence to accept the change?*

---

## 9. Assurance Record and Change History

Create or finalize the durable record of the accepted change.

The Assurance Record is the authoritative historical package containing or linking the information necessary to reconstruct the basis for the decision.

It may include:

- change description and identifier,
- applicable expected-state version,
- impact assessment,
- test scope,
- scenarios executed,
- validation results,
- material evidence,
- exceptions and their dispositions,
- residual risk,
- reviewer and approver information,
- decision date,
- and links or references to retained source artifacts.

The framework should define the minimum required contents and traceability of this record without requiring a particular storage platform.

A real organization may retain the record in a document repository, change-management platform, test-management system, version-controlled repository, records-management platform, or another approved system of record.

**Assurance question:**  
*Can the accepted change and the basis for its approval be reconstructed later for audit, review, or future change analysis?*

---

# Conceptual Model

The Change Assurance Lab will be built around several core objects.

### Change
The business or system modification being evaluated.

### Expected Rule
A statement describing expected system or business behavior.

### Impact
A relationship identifying an area potentially affected by the change.

### Test Scenario
A specific condition or pathway selected for validation.

### Observation
Information representing what actually occurred in a system or process.

### Validation Result
The comparison between expected behavior and observed behavior.

### Exception
A discrepancy or unresolved condition requiring disposition.

### Evidence
Supporting information used to substantiate an observation or validation conclusion.

### Decision
The review outcome regarding change readiness or acceptance.

### Assurance Record
The durable historical record containing or linking the material information and evidence supporting the final decision.

These objects form the primary traceability chain:

**Change  
→ Expected Rule  
→ Impact  
→ Test Scenario  
→ Observation  
→ Validation Result  
→ Exception / Evidence  
→ Decision  
→ Assurance Record**

---

# System Boundary

The MVP validates the **assurance operating model**, not the behavior of any proprietary or production system.

Specifically, the MVP can demonstrate:

- assurance lifecycle design,
- structured expected-state management,
- impact analysis,
- scenario selection,
- synthetic observation processing,
- expected-versus-observed comparison,
- exception management,
- evidence traceability,
- decision recording,
- assurance-record generation,
- and preservation of change history.

The MVP does **not** demonstrate:

- actual production-system behavior,
- proprietary system integrations,
- application performance,
- production security,
- interface reliability,
- real user authentication,
- regulatory compliance of a specific organization's retention practices,
- or the correctness of systems to which the project does not have authorized access.

These capabilities would require validation within the relevant organization's authorized environment and under its applicable policies and control requirements.

---

# MVP Approach

The MVP will use a **representative financial-system change** as its initial demonstration case because financial transactions provide clear examples of expected states, observations, discrepancies, evidence, and review decisions.

Synthetic datasets will represent outputs that might otherwise originate from business applications.

Examples may include:

- configuration records,
- expected financial postings,
- transaction observations,
- downstream financial records,
- customer-facing transaction views,
- validation evidence,
- exception records,
- and approval information.

Synthetic data should represent realistic assurance conditions without reproducing proprietary company data.

The MVP will also demonstrate how material outputs from the assurance lifecycle are assembled into a durable Assurance Record.

---

# Architecture Principle

The framework should separate the assurance model from the mechanisms used to collect and retain system evidence.

## Assurance Core

Responsible for:

- change records,
- expected rules,
- impact analysis,
- test scenarios,
- validations,
- exceptions,
- evidence relationships,
- decisions,
- and assurance-record structure.

## Evidence Adapters

Responsible for translating external observations into the common assurance model.

Potential future evidence adapters could include:

- CSV or Excel imports,
- API responses,
- SQL results,
- ERP reports,
- test-management exports,
- application logs,
- or other structured evidence sources.

During the MVP, synthetic files will act as the primary evidence adapter.

## Retention Adapter

Responsible for persisting or referencing the completed Assurance Record in an approved system of record.

Potential future implementations could include:

- document repositories,
- records-management platforms,
- change-management tools,
- test-management tools,
- object storage,
- version-controlled repositories,
- or enterprise content-management systems.

During the MVP, GitHub and repository-based artifacts may be used to demonstrate the retention concept, but GitHub is not assumed to be the correct production evidence repository for every organization.

A future organization should be able to adopt the framework primarily by replacing **business rules, evidence adapters, and retention mechanisms**, rather than redesigning the assurance lifecycle.

---

# MVP Scope

## In Scope

The MVP will demonstrate:

- change intake,
- controlled expected-state definitions,
- impact analysis,
- scenario generation or selection,
- representative financial validation,
- prerequisite-state validation,
- downstream observation comparison,
- exception management,
- evidence association,
- assurance status,
- traceability,
- review and decision recording,
- identification of material evidence,
- assurance-record generation,
- and preservation of a reconstructable change history.

---

## Out of Scope

The MVP will not attempt to:

- reproduce proprietary applications;
- replicate a specific company's testing environment;
- reverse engineer proprietary system behavior;
- use confidential production data;
- reproduce company-specific controls or procedures;
- prescribe a universal records-retention schedule;
- claim compliance with a specific regulatory framework;
- build a complete enterprise change-management platform;
- automate every form of testing;
- or claim that synthetic testing validates a real organization's production systems.

---

# Design Principles

## System Agnostic

Core assurance concepts should not depend on a particular application or vendor.

## Process Before Platform

Define the assurance requirement before deciding how technology should implement it.

## Controlled Expected State

Expected outcomes should be explicit, reusable, and associated with the applicable change or version.

## Traceability

A reviewer should be able to navigate from the original change to the evidence supporting the final decision.

## Risk-Based Validation

Impact analysis should determine testing scope.

## Evidence by Design

Evidence requirements should be established as part of testing rather than reconstructed afterward.

## Durable Change History

Material evidence, decisions, and exception dispositions should be preserved so the basis for an accepted change can be reconstructed later.

## Minimum Necessary Retention

The framework should distinguish between working artifacts and material assurance evidence. The objective is not to retain everything, but to retain enough to substantiate the decision and preserve meaningful change history.

## Replaceable Evidence Sources

Synthetic evidence used in the Lab should be replaceable by authorized real-system observations without redesigning the assurance core.

## Replaceable Retention Mechanisms

The assurance model should define what must remain traceable without requiring a particular repository or records-management product.

## Human Judgment

Automation can organize data and identify discrepancies, but assurance conclusions may still require human interpretation and approval.

## Reusable, Not Overengineered

The MVP should demonstrate the pattern clearly before introducing complex integrations or infrastructure.

---

# Relevance Test

Before adding a feature to the Change Assurance Lab, evaluate it against the following questions:

1. Would the capability remain useful if the underlying business application were replaced?
2. Is the requirement based on a genuine assurance need rather than assumed proprietary system behavior?
3. Can the requirement be described without depending on a particular application screen?
4. Can synthetic observations be replaced by real authorized observations later?
5. Does the capability improve consistency, traceability, testing, evidence, exception handling, review, or retained change history?
6. Does the feature help a future reviewer reconstruct why a change was accepted?
7. Is the feature part of the assurance core, or should it instead be implemented as an evidence or retention adapter?

Features that do not meet these criteria should generally remain outside the assurance core.

---

# MVP Success Criteria

The MVP will be considered successful when it can demonstrate an end-to-end assurance case in which:

- a change is documented;
- expected behavior is defined;
- affected areas are identified;
- appropriate scenarios are selected;
- synthetic observations are supplied;
- expected and observed results are compared;
- discrepancies are identified;
- evidence is associated with results;
- exceptions are traceable and dispositioned;
- readiness can be summarized;
- a review decision is recorded;
- material evidence can be distinguished from temporary working artifacts;
- an Assurance Record is created or assembled;
- and an independent reviewer can reconstruct what changed, what was tested, what exceptions existed, and why the final decision was reached.

Success does **not** require access to or validation of a production system.

---

# Long-Term Vision

Change Assurance Lab should evolve as a reusable framework for exploring change assurance across different business-system environments.

The goal is not to create a universal testing tool for every application.

The goal is to demonstrate a durable assurance pattern:

**Understand the change.  
Define expected behavior.  
Determine its impact.  
Observe actual behavior.  
Compare expectation with evidence.  
Manage exceptions.  
Make the decision traceable.  
Preserve the accepted change history.**

Different organizations can supply different systems, rules, integrations, evidence sources, retention platforms, and approval structures while retaining the same underlying assurance model.
