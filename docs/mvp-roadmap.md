# Change Assurance Lab
## MVP Roadmap

## 1. MVP Operating Model

The Change Assurance Lab MVP will demonstrate both:

1. **Baseline establishment** — creating an initial machine-comparable validation baseline from approved human-readable implementation information.
2. **Recurring change assurance** — applying an approved implementation change to the current baseline, determining test impact, validating observed results, and preserving the final assurance history.

The central organizational boundary is:

```text
PRODUCT / BUSINESS DEFINITION
What should the offering do?
        ↓
TECHNOLOGY / FINANCE IMPLEMENTATION MAPPING
How will the approved behavior be represented in systems?
        ↓
ASSURANCE VALIDATION BASELINE
What exact observable values should testing expect?
```

Assurance may use Product documentation for business context and completeness review, but deterministic expected values must be supported by an authoritative implementation source.

AI may structure authoritative source information. It must not invent missing system mappings.

---

# 2. Step 0 — Baseline Establishment

Before recurring automated assurance can begin, establish a controlled, machine-comparable representation of the current approved system behavior.

For the MVP, the fictional cruise organization already operates two approved packages. Product maintains a leadership-approved, human-oriented package definition. Technology / Finance then translates that approved definition into a human-readable implementation mapping containing the codes, IDs, financial mappings, channel logic, and other values required for implementation.

Assurance becomes materially involved once that implementation mapping exists.

```text
APPROVED PRODUCT PACKAGE DEFINITION
                ↓
TECHNOLOGY / FINANCE TRANSLATION
                ↓
APPROVED HUMAN-READABLE IMPLEMENTATION MAPPING
                ↓
ASSURANCE RECEIVES MAPPING
                ↓
AI-ASSISTED STRUCTURING
                ↓
STRUCTURED BASELINE PROPOSAL
                ↓
ASSURANCE REVIEW / CLARIFICATION
                ↓
APPROVED EXPECTED STATE v1.0
```

## Step 0 Activities

1. Preserve the approved Product source artifact for business provenance.
2. Preserve the approved Technology / Finance implementation mapping.
3. Use AI to extract supported implementation rules into a structured baseline proposal.
4. Flag ambiguous, incomplete, or unsupported information.
5. Review the proposed structured baseline.
6. Resolve missing information through authoritative sources.
7. Approve Expected State v1.0.

## Step 0 Source Responsibilities

### Product / Business

Provides the approved business definition, including concepts such as:

- package offering,
- pricing,
- benefits,
- eligibility,
- effective dates,
- guest populations,
- purchase and upgrade rules.

### Technology / Finance

Provides the implementation mapping required for system configuration and testing, such as:

- package IDs,
- item IDs,
- entitlement codes,
- financial codes,
- channel mappings,
- guest-type mappings,
- upgrade relationships,
- and expected system-level behavior.

The exact artifact may be an FRD, configuration specification, mapping workbook, solution design, Jira stories, or another approved reference.

### Assurance

Uses the approved implementation mapping to establish a structured validation baseline.

Assurance does not invent unsupported technical mappings.

**Baseline assurance question:**  
*Do we have a reviewed, traceable, machine-comparable representation of what the implemented system should do today?*

---

# 3. Recurring Change Assurance Workflow

Once Expected State v1.0 exists, recurring changes follow this workflow:

```text
UNSTRUCTURED / HUMAN-READABLE CHANGE SOURCE
        ↓
TECHNOLOGY / FINANCE UPDATED IMPLEMENTATION MAPPING
        ↓
AI-ASSISTED MAPPING STRUCTURING
        ↓
ASSURANCE REVIEW / APPROVAL
        ↓
EXPECTED-STATE DELTA + vNEXT
        ↓
UPSTREAM VALIDATION
        ↓
IMPACT ANALYSIS
        ↓
REQUIRED-STATE VALIDATION
        ↓
DOWNSTREAM / END-TO-END VALIDATION
        ↓
EVIDENCE + EXCEPTIONS
        ↓
REVIEW / ACCEPTANCE
        ↓
ASSURANCE RECORD
```

## Step 1 — Change Intake and Context

Receive and preserve the approved business change source.

Possible inputs include:

- Product change documents,
- requirements,
- release notes,
- tickets,
- emails,
- spreadsheets,
- or configuration requests.

At this point Assurance may understand the intended business change, but exact expected system values may not yet be available.

**Assurance question:**  
*What approved business change is being introduced?*

---

## Step 2 — Technology / Finance Implementation Mapping

Technology, Finance, or another authoritative implementation owner translates the approved change into the system representation required for implementation and testing.

The mapping may add or modify:

- IDs,
- codes,
- entitlement mappings,
- financial treatment,
- configuration values,
- guest-type rules,
- channel rules,
- upgrade relationships,
- or downstream behavior.

**Assurance question:**  
*How will the approved business change be represented in the affected systems?*

---

## Step 3 — AI-Assisted Mapping Structuring

Use AI to extract a proposed structured change from the approved implementation mapping.

The AI may identify:

- added mappings,
- removed mappings,
- changed values,
- affected conditions,
- dependencies,
- ambiguities,
- missing authoritative data,
- and the proposed delta from the current expected-state version.

The Product source may be used for context and completeness review.

AI output is treated as a **proposal**, not an approved source of truth.

**Assurance question:**  
*What structured delta to the current validation baseline is supported by the approved implementation mapping?*

---

## Step 4 — Assurance Review and Expected-State Versioning

An Assurance reviewer confirms, corrects, or rejects the AI-generated proposal.

Ambiguous or missing implementation values must be resolved through an authoritative source rather than inferred.

The approved delta creates the next expected-state version.

```text
Expected State v1.0
        +
Approved Mapping Delta
        ↓
Expected State v1.1
```

The workflow preserves traceability among:

- Product source,
- implementation mapping,
- AI proposal,
- reviewer changes,
- approved delta,
- prior expected state,
- and new expected state.

**Assurance question:**  
*Do we have an approved machine-comparable representation of what should now occur?*

---

## Step 5 — Upstream / Pre-Implementation Validation

Compare upstream observations with the approved expected state.

For the MVP, observations will be synthetic. In future implementations, equivalent observations could come from:

- reports,
- APIs,
- Excel or CSV exports,
- databases,
- application logs,
- ERP outputs,
- booking systems,
- or other authorized sources.

**Assurance question:**  
*Did the upstream process produce the expected result?*

---

## Step 6 — Impact Analysis and Test Scope

Use the approved expected-state delta to determine:

- what could be affected,
- which risks need to be addressed,
- which regression scenarios should be executed,
- and why each scenario was selected.

Testing should be risk-based rather than automatically exhaustive.

**Assurance question:**  
*What else could this change affect, and what therefore needs testing?*

---

## Step 7 — Required-State Validation

Before downstream testing begins, confirm that the subject being tested is correctly represented in the downstream environment.

Examples may include:

- account or guest state,
- financial records,
- entitlements,
- eligibility,
- configuration,
- or required downstream postings.

**Assurance question:**  
*Is the downstream environment in the correct prerequisite state?*

---

## Step 8 — Downstream / End-to-End Validation

Execute or evaluate the selected scenarios and compare observed downstream behavior with the approved expected state.

The general pattern is:

**Observed source event → observed downstream result → observed user/business outcome**

**Assurance question:**  
*Did the change behave correctly through the affected process?*

---

## Step 9 — Evidence and Exception Management

Associate validation conclusions with supporting evidence and create exceptions for discrepancies.

Examples include:

- missing result,
- unexpected result,
- incorrect value,
- incorrect state,
- duplicate result,
- integration discrepancy,
- mapping discrepancy,
- or unresolved requirement.

The workflow should distinguish material assurance evidence from temporary working artifacts.

**Assurance question:**  
*Can we substantiate every conclusion, and what still needs resolution?*

---

## Step 10 — Review and Acceptance Decision

Summarize:

- change scope,
- test scope,
- completed scenarios,
- validation results,
- exceptions,
- exception dispositions,
- residual risk,
- and supporting evidence.

Record the final review and acceptance decision.

**Assurance question:**  
*Is there enough assurance to accept the change?*

---

## Step 11 — Assurance Record and Change History

Create a durable Assurance Record containing or linking the material information necessary to reconstruct the accepted change later.

The retained record should make it possible to determine:

- what business change was approved,
- what implementation mapping supported it,
- what prior expected-state version existed,
- what structured delta was approved,
- what new expected-state version resulted,
- what was tested,
- what actually happened,
- what exceptions occurred,
- how exceptions were resolved,
- and why the change was accepted.

**Assurance question:**  
*Can someone reconstruct this decision later without relying on the original tester's memory?*

---

# 4. MVP Build Milestones

## Milestone 0 — Establish the Initial Validation Baseline

### Goal

Demonstrate how an organization can convert existing human-oriented implementation information into a controlled machine-comparable expected state.

### Build / Prove

- approved Product package definition,
- approved Technology / Finance implementation mapping,
- source preservation,
- source provenance,
- AI-assisted mapping extraction,
- structured baseline proposal,
- ambiguity and missing-data identification,
- human review and correction,
- Expected State v1.0,
- traceability from structured expected values to authoritative sources.

### Done When

The fictional cruise package program has an approved Expected State v1.0 representing the exact observable values Assurance should expect.

A reviewer can trace each material rule back to its authoritative source, and unsupported technical values remain visible rather than being invented.

---

## Milestone 1 — Model Recurring Change Intake and Mapping

### Goal

Demonstrate the transition from a new approved business change through implementation mapping to a proposed structured baseline delta.

### Build / Prove

- new human-readable business change source,
- updated Technology / Finance implementation mapping,
- source preservation,
- AI-assisted extraction,
- structured delta proposal,
- ambiguity identification,
- missing mapping identification,
- human review and correction,
- provenance back to source artifacts.

### Done When

A synthetic package change and its approved implementation mapping can be converted into a structured delta proposal without losing traceability or inventing unsupported values.

---

## Milestone 2 — Define Expected-State Version and Impact

### Goal

Approve the structured change to the validation baseline and derive a traceable testing scope.

### Build / Prove

- approved structured delta,
- relationship between prior and new expected-state versions,
- changed expected rules,
- impacted business or system areas,
- impact assessment,
- scenario-selection logic,
- rationale for selected scenarios.

### Done When

An approved implementation change can produce a controlled Expected State vNext and a traceable set of required test scenarios.

---

## Milestone 3 — Build the Validation Core

### Goal

Demonstrate expected-versus-observed comparison across multiple assurance stages.

### Build / Prove

- synthetic upstream observations,
- expected-versus-observed comparison,
- required-state validation,
- synthetic downstream observations,
- end-to-end validation,
- pass, fail, and exception results.

### Done When

The Lab can evaluate both correct and deliberately incorrect synthetic observations against the approved expected-state version.

---

## Milestone 4 — Evidence and Exception Management

### Goal

Make validation conclusions reviewable and discrepancies traceable.

### Build / Prove

- evidence references,
- evidence-to-result relationships,
- exception creation,
- exception categories,
- exception status,
- exception disposition,
- retesting where required,
- distinction between material evidence and temporary working artifacts.

### Done When

Every validation conclusion can be supported by evidence and every discrepancy can be traced to an exception and disposition.

---

## Milestone 5 — Review and Assurance Record

### Goal

Demonstrate that an independent reviewer can understand and reconstruct the assurance conclusion.

### Build / Prove

- assurance summary,
- test scope and completion status,
- resolved and unresolved exceptions,
- residual risk,
- reviewer decision,
- acceptance status,
- retained material evidence,
- durable Assurance Record.

### Done When

A reviewer who did not perform the testing can reconstruct:

- what the business approved,
- how Technology / Finance mapped it,
- what Assurance expected,
- what was tested,
- what happened,
- what exceptions existed,
- how they were handled,
- and why the change was accepted.

---

# 5. MVP Demonstration Scenario

The MVP uses a fictional cruise-package domain and will demonstrate two related cases.

## Part A — Baseline Establishment

The fictional cruise organization already offers two package tiers:

- **Anchor**
- **Horizon**

Product has an approved human-oriented package definition.

Technology / Finance has translated that definition into an approved implementation mapping containing synthetic system values.

Assurance uses AI-assisted structuring and human review to create **Expected State v1.0**.

This stage demonstrates the modernization problem of turning a trusted human-readable validation reference into machine-comparable expected data.

## Part B — Recurring Package Change

After Expected State v1.0 is established, a new synthetic package change will be introduced.

The recurring case should include:

- approved Product change documentation,
- updated implementation mapping,
- AI-assisted delta extraction,
- at least one ambiguity or missing mapping requiring human review,
- multiple changed expected rules,
- multiple affected scenario dimensions,
- impact-based scenario selection,
- upstream validation,
- required-state validation,
- downstream / end-to-end validation,
- deliberately seeded defects,
- evidence capture,
- exception handling,
- retesting or disposition where appropriate,
- final review,
- and an Assurance Record.

The MVP should demonstrate unsuccessful observations as well as successful results.

---

# 6. MVP Non-Goals

The MVP will not require:

- reproduction of proprietary applications,
- replication of a specific organization's testing environment,
- access to confidential production data,
- real enterprise-system integrations,
- proof of actual production-system behavior,
- AI invention of unsupported system mappings,
- a single required format for functional or configuration documentation,
- a universal regulatory retention model,
- automation of every human judgment,
- a complete enterprise change-management platform,
- or a polished enterprise user interface.

Synthetic mappings and observations demonstrate the assurance model only. They do not validate the behavior of any real production system.

---

# 7. Planned Development Order

The near-term project sequence is:

```text
MVP ROADMAP
    ↓
STEP 0 SYNTHETIC SOURCE ARTIFACTS
    ↓
CONCEPTUAL DATA MODEL
    ↓
AI STRUCTURED-OUTPUT CONTRACT
    ↓
EXPECTED STATE v1.0
    ↓
RECURRING SYNTHETIC CHANGE CASE
    ↓
OBSERVATION / EVIDENCE CONTRACTS
    ↓
ARCHITECTURE DECISION
    ↓
IMPLEMENTATION
    ↓
END-TO-END MVP DEMO
```

## Next Planned Deliverables

### Synthetic Technology / Finance Implementation Mapping

Create the human-readable implementation document that translates the approved Anchor / Horizon Product definition into synthetic system IDs, codes, mappings, and validation expectations.

### `docs/data-model.md`

Define the conceptual objects and relationships required by the workflow, including:

- business source artifacts,
- implementation mapping artifacts,
- AI extractions,
- expected-state versions,
- expected rules,
- changes,
- impacts,
- scenarios,
- observations,
- validation results,
- exceptions,
- evidence,
- decisions,
- and Assurance Records.

### AI Structured-Output Contract

Define the schema used to transform a human-readable approved implementation mapping into a structured baseline or change-delta proposal while preserving provenance and surfacing ambiguity or missing information.

### Observation and Evidence Contracts

Define the common structures through which synthetic observations—and eventually real authorized observations—can enter the assurance core.

### Architecture Decision

Select the MVP implementation approach only after the required domain model and data contracts are sufficiently understood.

---

# 8. MVP Success Definition

The MVP is successful when baseline establishment and one representative synthetic package change can be demonstrated end to end.

## Baseline Establishment Success

1. The approved Product source is preserved.
2. The approved Technology / Finance implementation mapping is preserved.
3. AI produces a structured baseline proposal from the implementation mapping.
4. AI uncertainty, missing mappings, and unsupported values can be surfaced.
5. A human can review and approve the structured proposal.
6. Expected State v1.0 is created.
7. Material expected values remain traceable to authoritative sources.

## Recurring Change Success

1. A new approved business change source is preserved.
2. An authoritative updated implementation mapping is available.
3. AI produces a structured delta proposal.
4. Unsupported or ambiguous technical values are surfaced rather than invented.
5. A human can review and approve the delta.
6. Expected State vNext is created with traceability to the prior version.
7. Impact analysis produces a justified test scope.
8. Synthetic observations can be compared against expectations.
9. Required-state and downstream validation can be performed.
10. Incorrect observations generate traceable exceptions.
11. Evidence supports validation conclusions.
12. Exceptions can be resolved, accepted, or remain visible.
13. A review and acceptance decision can be recorded.
14. A durable Assurance Record preserves the material history of the accepted change.
15. An independent reviewer can understand why the final decision was reached.

Success does not require access to a production system.
