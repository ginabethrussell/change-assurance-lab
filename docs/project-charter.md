# Change Assurance Lab
## Project Charter

## Project Purpose

**Change Assurance Lab** is a prototype framework for managing and evidencing assurance over business-system changes.

The project is informed by experience with financial-system change validation in a real operational environment, but it is intentionally designed to be **system-agnostic and organization-independent**.

Its purpose is to explore how organizations can consistently answer:

- What changed?
- What business behavior was approved?
- How is that behavior represented in the systems being changed?
- What exact values should Assurance expect to observe?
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

Changes to interconnected business systems can affect transactions, financial results, customer or user experiences, interfaces, entitlements, configurations, and downstream processes.

The information required to validate those changes may originate from different organizational functions and may be optimized for human use rather than automated comparison.

For example:

- Product or Business teams may approve a human-readable definition of what an offering should provide.
- Technology and Finance may translate that definition into configuration mappings, item identifiers, codes, financial treatment, and other implementation details.
- Assurance or UAT teams must then turn those approved implementation details into a controlled, machine-comparable expected state for testing.

Assurance evidence may also be distributed across:

- change requests,
- Product documentation,
- functional or configuration specifications,
- spreadsheets,
- test cases,
- system extracts,
- screenshots,
- defect records,
- supporting evidence,
- approval records,
- and reviewer knowledge.

This can make it difficult to establish clear traceability from approved business intent through implementation mapping, testing, final approval, and retained change history.

Change Assurance Lab will explore a reusable operating model that distinguishes three related forms of truth:

**Business / Product Definition → Technology / Finance Implementation Mapping → Assurance Validation Baseline**

The framework should remain useful even when the applications, technologies, source-document formats, or evidence repositories differ between organizations.

---

## Project Objective

Design and prototype a lightweight **Change Assurance Framework** that provides structured traceability from approved business intent through implementation mapping, expected-state management, impact analysis, validation, evidence, exception management, review, and durable retention of accepted change history.

The MVP will demonstrate two related capabilities:

1. **Baseline establishment** — convert an approved, human-oriented implementation mapping into a controlled, machine-comparable Expected State v1.0.
2. **Recurring change assurance** — use an updated implementation mapping to identify a proposed delta to the current expected state, validate the affected behavior, manage evidence and exceptions, and retain the final Assurance Record.

The prototype should be capable of using **synthetic source artifacts and observations during development** while allowing equivalent authorized information from real systems, reports, exports, APIs, configuration references, or enterprise repositories to be substituted in a future implementation.

The MVP should also demonstrate how a completed change can produce a durable **Assurance Record** containing or linking the evidence necessary for later audit, review, or historical reconstruction.

---

## Origin and Generalization

The project is inspired by experience observing and participating in a recurring financial-system testing lifecycle involving configuration changes, expected financial postings, regression scenario selection, transaction validation, evidence capture, and review.

Change Assurance Lab does **not** attempt to reproduce any organization's proprietary systems, processes, data, application behavior, internal controls, identifiers, or configuration rules.

The initial demonstration uses a **fictional cruise-package domain** because bundled onboard entitlements create a realistic assurance problem involving pricing, upgrades, guest populations, financial records, system mappings, and downstream behavior.

All package names, prices, entitlements, identifiers, codes, mappings, and system behavior used in the Lab are synthetic.

The architecture remains intentionally generalizable to environments such as:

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

## Organizational Responsibility Model

Change Assurance Lab distinguishes business intent, implementation design, and assurance expectations rather than treating them as one artifact.

### Product / Business

Product or another business owner defines and approves the business offering or requested change.

Typical information may include:

- package or product definition,
- pricing,
- included benefits,
- eligibility,
- effective dates,
- purchase or upgrade rules,
- customer or guest populations,
- and business-facing exceptions.

The Product document is an authoritative source of **business intent**, but it may not contain the system values required for deterministic testing.

### Technology / Finance

Technology, Finance, configuration owners, or other implementation stakeholders translate approved business intent into the representation required by affected systems.

The resulting implementation mapping may include:

- package IDs,
- item IDs,
- entitlement codes,
- financial codes,
- configuration values,
- guest-type mappings,
- purchase-channel mappings,
- upgrade relationships,
- expected downstream records,
- and other observable implementation attributes.

The exact artifact type is organization-dependent. It may be a functional requirements document, configuration specification, mapping workbook, solution design, Jira stories, or another approved implementation reference.

### Assurance / UAT

Assurance uses approved implementation information to establish the exact values that testing should expect to observe.

Assurance may use the Product source as context and as a completeness cross-check, but the Assurance team does **not** invent implementation mappings that have not been supplied by an authoritative source.

AI may assist with structuring approved human-readable mappings into machine-comparable data, but AI output remains a proposal until reviewed and approved by a human.

---

## Core Design Principles

### Model Assurance Contracts, Not Applications

Change Assurance Lab models the information required to perform assurance rather than reproducing the applications that generate that information.

Each validation stage should be expressible as:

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

### Separate Business Intent from Technical Mapping

The framework must preserve the distinction between:

**what the business approved** and **how Technology / Finance implemented it**.

The Assurance baseline may depend on both, but these sources should remain separately traceable.

### AI Structures; Authoritative Sources Define

AI may:

- extract supported rules,
- normalize human-readable mappings,
- identify likely changes,
- surface ambiguity,
- and propose structured data.

AI must not silently invent missing:

- item IDs,
- entitlement codes,
- financial codes,
- system mappings,
- configuration values,
- or unsupported business rules.

Missing authoritative information should remain visible as a clarification requirement.

### Evidence and Retention Are Part of Assurance

The framework should define **what must be retained and how it remains traceable**, while allowing each organization to determine the technologies used to store that record.

---

# Baseline Establishment — Step 0

Recurring automated assurance requires an approved structured baseline.

An organization may already possess trusted information, but that information may exist as human-oriented Product documentation and implementation mappings that were designed for manual review rather than automated comparison.

The MVP therefore begins with a one-time initialization process:

```text
APPROVED PRODUCT / BUSINESS DEFINITION
                ↓
TECHNOLOGY / FINANCE TRANSLATION
                ↓
APPROVED HUMAN-READABLE IMPLEMENTATION MAPPING
                ↓
ASSURANCE RECEIVES MAPPING
                ↓
AI-ASSISTED STRUCTURING
                ↓
ASSURANCE REVIEW / CLARIFICATION
                ↓
APPROVED EXPECTED STATE v1.0
```

The Product document remains linked as business context and provenance. The Technology / Finance implementation mapping supplies the authoritative system values Assurance needs for testing.

**Baseline assurance question:**  
*Do we have a reviewed, traceable, machine-comparable representation of what the implemented system should do today?*

---

# Recurring Change Assurance Lifecycle

Once Expected State v1.0 exists, the recurring change lifecycle begins.

## 1. Change Intake and Context

Capture the proposed business or system change and preserve the source documentation.

Examples may include:

- Product change documentation,
- approved requirements,
- release notes,
- configuration requests,
- effective dates,
- affected populations,
- and implementation scope.

At this stage, Assurance may understand the business intent but may not yet know the exact system values required for deterministic testing.

**Assurance question:**  
*What approved business change is being introduced?*

---

## 2. Technology / Finance Implementation Mapping

Technology, Finance, or other authoritative implementation owners translate the approved change into the system-level representation required for implementation and testing.

This may add or modify:

- item IDs,
- codes,
- configuration values,
- entitlement mappings,
- financial treatment,
- channel behavior,
- guest-type rules,
- or downstream expectations.

**Assurance question:**  
*How will the approved business change be represented in the affected systems?*

---

## 3. AI-Assisted Mapping Structuring

Use AI to convert the approved human-readable implementation mapping into a proposed structured representation suitable for comparison with the current Assurance baseline.

The Product source may also be used to provide business context or identify apparent mapping completeness gaps.

The AI should identify:

- structured rules,
- changed values,
- added or removed mappings,
- affected conditions,
- ambiguities,
- unsupported fields,
- and missing authoritative information.

AI output is treated as a **proposal**, not as an approved source of truth.

**Assurance question:**  
*What structured change to the current validation baseline is supported by the approved mapping?*

---

## 4. Assurance Review and Expected-State Versioning

An Assurance reviewer confirms, corrects, or rejects the AI-generated structured proposal.

Ambiguous or missing mappings should be resolved through authoritative sources rather than silently assumed.

The approved delta is applied to the current expected state to create the next controlled version.

Example:

**Expected State v1.0 + Approved Mapping Delta → Expected State v1.1**

The workflow should preserve traceability among:

- Product or business source,
- Technology / Finance implementation mapping,
- AI-generated proposal,
- reviewer corrections,
- approved delta,
- prior expected-state version,
- and new expected-state version.

**Assurance question:**  
*Do we have an approved, machine-comparable representation of what should now occur?*

---

## 5. Upstream / Pre-Implementation Validation

Validate relevant upstream outputs against the approved expected state.

Depending on the organization, evidence could originate from:

- configuration engines,
- booking systems,
- ERP modules,
- billing applications,
- interfaces,
- APIs,
- reports,
- or other upstream systems.

For the MVP, these observations will be synthetic.

**Assurance question:**  
*Did the upstream process produce the expected result?*

---

## 6. Impact Analysis and Test Scope

Determine what additional regression testing is required because of the approved change.

Impact analysis considers relevant dimensions such as:

- transaction type,
- configuration,
- user or customer population,
- purchase channel,
- upgrade path,
- system interface,
- workflow,
- business rule,
- downstream dependency,
- or risk level.

Testing should be **risk-based rather than automatically exhaustive**.

The impact analysis should be retained so a later reviewer can understand why particular scenarios were or were not selected.

**Assurance question:**  
*What could this change affect, and therefore what needs to be tested?*

---

## 7. Required-State Validation

Confirm that prerequisite records or conditions exist before downstream testing begins.

Examples might include:

- customer or guest account state,
- financial records,
- employee setup,
- subscription status,
- account configuration,
- eligibility records,
- entitlements,
- or required downstream postings.

**Assurance question:**  
*Is the downstream environment in the expected state before further testing occurs?*

---

## 8. Downstream / End-to-End Validation

Evaluate observed downstream behavior for the scenarios identified through impact analysis.

The framework represents this generically as:

**Observed source event → observed downstream result → observed user/business outcome**

Evidence may come from applications, exported data, reports, APIs, screenshots, database queries, or other authorized sources.

**Assurance question:**  
*Did the affected process behave correctly end to end?*

---

## 9. Evidence and Exception Management

Capture sufficient information to support each validation conclusion.

Each result should be traceable to:

- the change,
- applicable expected-state version,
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
- or unresolved requirements.

Evidence should be managed with eventual retention in mind. The framework should distinguish temporary working artifacts from evidence material to the final assurance conclusion.

**Assurance question:**  
*Can another reviewer independently understand what happened, and what remains unresolved?*

---

## 10. Review and Acceptance Decision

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

## 11. Assurance Record and Change History

Create or finalize the durable record of the accepted change.

The Assurance Record is the authoritative historical package containing or linking the information necessary to reconstruct the basis for the decision.

It may include:

- change description and identifier,
- Product or business source reference,
- implementation mapping reference,
- prior and new expected-state versions,
- impact assessment,
- test scope,
- scenarios executed,
- validation results,
- material evidence,
- exceptions and dispositions,
- residual risk,
- reviewer and approver information,
- decision date,
- and links or references to retained source artifacts.

The framework should define the minimum required contents and traceability of this record without requiring a particular storage platform.

**Assurance question:**  
*Can the accepted change and the basis for its approval be reconstructed later for audit, review, or future change analysis?*

---

# Conceptual Model

The Change Assurance Lab will be built around several core concepts.

### Business Source Artifact
The approved Product or business documentation describing the offering or requested change.

### Implementation Mapping Artifact
The authoritative Technology / Finance representation of how approved business behavior is implemented in affected systems.

### Assurance Extraction
The AI-assisted structured proposal derived from approved implementation information.

### Expected-State Version
The approved, machine-comparable validation baseline used by Assurance.

### Change
The approved business or system modification being evaluated.

### Expected Rule
A statement describing an exact observable behavior or value testing should expect.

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

Two traceability chains are particularly important:

**Baseline provenance**

**Business Source → Implementation Mapping → Assurance Extraction → Expected State v1.0**

**Recurring assurance**

**Change Source → Updated Implementation Mapping → Structured Delta → Expected State vNext → Impact → Test Scenario → Observation → Validation Result → Exception / Evidence → Decision → Assurance Record**

---

# System Boundary

The MVP validates the **assurance operating model**, not the behavior of any proprietary or production system.

Specifically, the MVP can demonstrate:

- separation of business intent from implementation mapping,
- AI-assisted structuring of human-readable implementation information,
- human review of AI-generated structure,
- controlled expected-state versioning,
- impact analysis,
- scenario selection,
- synthetic observation processing,
- expected-versus-observed comparison,
- exception management,
- evidence traceability,
- decision recording,
- Assurance Record generation,
- and preservation of change history.

The MVP does **not** demonstrate:

- actual production-system behavior,
- proprietary system integrations,
- application performance,
- production security,
- interface reliability,
- real user authentication,
- correctness of fictional implementation mappings outside the defined synthetic scenario,
- regulatory compliance of a specific organization's retention practices,
- or the correctness of systems to which the project does not have authorized access.

These capabilities would require validation within the relevant organization's authorized environment and under its applicable policies and control requirements.

---

# MVP Approach

The MVP will use a **fictional cruise-package revenue scenario** because bundled entitlements provide clear examples of business intent, implementation mappings, pricing, upgrades, expected states, observations, discrepancies, evidence, and review decisions.

The initial package program contains two synthetic tiers:

- **Anchor** — basic package
- **Horizon** — upgraded package

The MVP will first demonstrate establishment of Expected State v1.0 from:

1. an approved human-oriented Product package definition, and
2. an approved human-oriented Technology / Finance implementation mapping.

Assurance will use AI to structure the implementation mapping into a proposed machine-comparable baseline, then perform human review before approval.

A later synthetic change will demonstrate the recurring change workflow against that baseline.

Synthetic datasets will represent outputs that might otherwise originate from business applications.

The MVP will also demonstrate how material outputs from the lifecycle are assembled into a durable Assurance Record.

---

# Architecture Principle

The framework should separate the assurance model from the mechanisms used to provide authoritative mappings, collect observations, and retain evidence.

## Assurance Core

Responsible for:

- source provenance,
- expected-state versions,
- expected rules,
- impact analysis,
- test scenarios,
- validations,
- exceptions,
- evidence relationships,
- decisions,
- and Assurance Record structure.

## Mapping Input

Responsible for supplying approved implementation information that Assurance can structure.

Potential source formats may include:

- Word documents,
- Confluence or SharePoint pages,
- spreadsheets,
- functional requirements,
- configuration specifications,
- solution-design artifacts,
- Jira exports,
- or other approved implementation references.

The MVP will use synthetic human-readable mapping artifacts.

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

A future organization should be able to adopt the framework primarily by replacing **business rules, mapping inputs, evidence adapters, and retention mechanisms**, rather than redesigning the assurance lifecycle.

---

# MVP Scope

## In Scope

The MVP will demonstrate:

- baseline establishment,
- source provenance,
- separation of Product intent from Technology / Finance implementation mapping,
- AI-assisted structuring of approved mappings,
- human review of AI-generated proposals,
- controlled expected-state versioning,
- change intake,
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
- Assurance Record generation,
- and preservation of a reconstructable change history.

---

## Out of Scope

The MVP will not attempt to:

- reproduce proprietary applications;
- replicate a specific company's testing environment;
- reverse engineer proprietary system behavior;
- use confidential production data;
- reproduce company-specific identifiers, package rules, or controls;
- allow AI to invent unsupported implementation mappings;
- prescribe a universal functional-requirements artifact;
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

## Authoritative Source Separation

Business intent, implementation mapping, and Assurance expected state should remain separately identifiable and traceable.

## Controlled Expected State

Expected outcomes should be explicit, reusable, versioned, and supported by authoritative source information.

## AI With Human Control

AI may accelerate structuring and change detection, but generated output must be reviewable and cannot silently fill unsupported implementation gaps.

## Traceability

A reviewer should be able to navigate from the original business source and implementation mapping to the evidence supporting the final decision.

## Risk-Based Validation

Impact analysis should determine testing scope.

## Evidence by Design

Evidence requirements should be established as part of testing rather than reconstructed afterward.

## Durable Change History

Material evidence, decisions, source mappings, and exception dispositions should be preserved so the basis for an accepted change can be reconstructed later.

## Minimum Necessary Retention

The framework should distinguish working artifacts from material assurance evidence. The objective is not to retain everything, but to retain enough to substantiate the decision and preserve meaningful change history.

## Replaceable Inputs and Evidence Sources

Synthetic mapping and evidence sources used in the Lab should be replaceable by authorized organizational sources without redesigning the assurance core.

## Replaceable Retention Mechanisms

The assurance model should define what must remain traceable without requiring a particular repository or records-management product.

## Human Judgment

Automation can organize data and identify discrepancies, but assurance conclusions may still require human interpretation and approval.

## Reusable, Not Overengineered

The MVP should demonstrate the pattern clearly before introducing complex integrations or infrastructure.

---

# Relevance Test

Before adding a feature to Change Assurance Lab, evaluate it against the following questions:

1. Would the capability remain useful if the underlying business application were replaced?
2. Is the requirement based on a genuine assurance need rather than assumed proprietary system behavior?
3. Can the requirement be described without depending on a particular application screen?
4. Is each expected technical value supported by an authoritative source rather than invented by the Lab?
5. Can synthetic mappings or observations be replaced by real authorized sources later?
6. Does the capability improve consistency, traceability, testing, evidence, exception handling, review, or retained change history?
7. Does the feature help a future reviewer reconstruct why a change was accepted?
8. Is the feature part of the assurance core, or should it instead be implemented as a mapping input, evidence adapter, or retention adapter?

Features that do not meet these criteria should generally remain outside the assurance core.

---

# MVP Success Criteria

The MVP will be considered successful when it can demonstrate both baseline establishment and one recurring change-assurance case.

For baseline establishment:

- an approved human-oriented Product definition is preserved;
- an authoritative Technology / Finance implementation mapping is preserved;
- AI can convert the implementation mapping into a structured baseline proposal;
- unsupported or missing mappings remain visible rather than being invented;
- a human can review and approve the structured proposal;
- Expected State v1.0 is created;
- and each material expected rule remains traceable to its authoritative source.

For the recurring change:

- the change source is documented;
- an updated authoritative implementation mapping is available;
- AI can identify a proposed structured delta from the current baseline;
- a human can review and approve the delta;
- a new expected-state version is created;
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
- and an independent reviewer can reconstruct what changed, what was implemented, what was tested, what exceptions existed, and why the final decision was reached.

Success does **not** require access to or validation of a production system.

---

# Long-Term Vision

Change Assurance Lab should evolve as a reusable framework for exploring change assurance across different business-system environments.

The goal is not to create a universal testing tool for every application.

The goal is to demonstrate a durable assurance pattern:

**Understand the approved business intent.  
Trace how that intent is implemented.  
Structure the expected state.  
Determine change impact.  
Observe actual behavior.  
Compare expectation with evidence.  
Manage exceptions.  
Make the decision traceable.  
Preserve the accepted change history.**

Different organizations can supply different systems, business artifacts, implementation mappings, evidence sources, retention platforms, and approval structures while retaining the same underlying assurance model.
