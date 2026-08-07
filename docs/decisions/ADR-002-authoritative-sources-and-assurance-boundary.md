# ADR-002: Separate Business Intent, Implementation Mapping, and Assurance Baseline

- **Status:** Accepted
- **Date:** 2026-08-07

## Context

Change Assurance Lab models assurance over business-system changes.

During early MVP design, the workflow initially assumed that an unstructured business change could be converted directly into a structured expected state for testing.

That assumption does not adequately represent how many business-system changes are implemented.

A Product or Business team may approve a human-readable definition describing:

- what is being sold or changed,
- pricing,
- included benefits,
- eligibility,
- effective dates,
- populations,
- and business-facing rules.

However, those business definitions may not identify the exact system values Assurance needs for deterministic validation.

Technology, Finance, configuration owners, or other implementation stakeholders may subsequently translate the approved business definition into:

- package IDs,
- item IDs,
- entitlement codes,
- financial codes,
- configuration values,
- channel mappings,
- guest-type mappings,
- upgrade relationships,
- and other observable system behavior.

These implementation details may themselves be maintained in human-oriented documents that are practical for manual configuration and review but inconvenient for automated test comparison.

Assurance requires a machine-comparable validation baseline, but it should not invent implementation details that have not been supplied by an authoritative source.

This creates three distinct information layers:

**Business / Product Definition → Technology / Finance Implementation Mapping → Assurance Validation Baseline**

## Decision

Change Assurance Lab will model these three layers separately.

### 1. Business / Product Definition

The Business or Product owner is authoritative for approved business intent.

This source may define:

- offering or product scope,
- pricing,
- benefits,
- eligibility,
- effective dates,
- business rules,
- and customer or user populations.

The Product source may inform Assurance scope and provide business provenance, but it is not assumed to contain all technical values required for system validation.

### 2. Technology / Finance Implementation Mapping

Technology, Finance, configuration owners, or other authorized implementation stakeholders are authoritative for the system-level translation of approved business intent.

Implementation information may include:

- IDs,
- codes,
- configuration values,
- financial mappings,
- channel behavior,
- guest or customer type mappings,
- and expected system-level relationships.

Change Assurance Lab will not require a specific document type for this information.

A real organization may use:

- functional requirements,
- configuration specifications,
- spreadsheets,
- solution designs,
- Jira stories,
- SharePoint,
- Confluence,
- or another approved implementation artifact.

### 3. Assurance Validation Baseline

Assurance is responsible for creating and maintaining the structured representation used for validation.

The Assurance baseline identifies the exact observable values testing should expect.

Assurance may use AI to:

- extract implementation mappings,
- normalize human-readable information,
- identify potential changes,
- compare mapping versions,
- surface missing information,
- and propose structured rules.

AI-generated structure must be reviewed before it becomes an approved expected-state version.

## AI Authority Boundary

AI is a structuring and analysis aid, not an authoritative implementation source.

AI must not silently invent unsupported:

- package IDs,
- item IDs,
- entitlement codes,
- financial codes,
- posting mappings,
- configuration values,
- prices,
- or business rules.

When an expected technical value cannot be supported by an authoritative source, the system should represent the information as:

- missing,
- ambiguous,
- conflicting,
- or clarification required.

Human review does not authorize arbitrary invention either. Missing implementation information should be resolved through the appropriate authoritative owner.

## Baseline Establishment Consequence

The MVP requires a Step 0 initialization process:

```text
APPROVED PRODUCT / BUSINESS DEFINITION
                ↓
TECHNOLOGY / FINANCE TRANSLATION
                ↓
APPROVED HUMAN-READABLE IMPLEMENTATION MAPPING
                ↓
ASSURANCE AI-ASSISTED STRUCTURING
                ↓
ASSURANCE REVIEW
                ↓
APPROVED EXPECTED STATE v1.0
```

The Product source remains linked for provenance.

The implementation mapping is the primary authoritative source for the exact technical values represented in the Assurance baseline.

## Recurring Change Consequence

For subsequent changes:

```text
APPROVED BUSINESS CHANGE
        ↓
UPDATED IMPLEMENTATION MAPPING
        ↓
AI-ASSISTED STRUCTURED DELTA
        ↓
ASSURANCE REVIEW
        ↓
EXPECTED STATE vNEXT
        ↓
IMPACT ANALYSIS AND VALIDATION
```

Assurance may become aware of a Product change earlier, but deterministic validation expectations cannot be finalized until the necessary implementation mapping is available.

## Consequences

### Positive

- Organizational responsibilities remain clear.
- Product teams are not expected to supply technical test mappings.
- Assurance does not become the source of implementation design.
- AI has a well-defined and controlled role.
- Missing mappings are visible instead of being silently inferred.
- The expected-state baseline remains traceable to authoritative source information.
- Business intent and technical implementation can be compared for completeness.
- Different organizations can use different implementation-document formats without changing the assurance model.
- The Lab better represents real modernization from human-oriented references to automated comparison.

### Tradeoffs

- Assurance cannot always complete expected-state setup as soon as a business change is announced.
- The workflow depends on implementation mappings being sufficiently complete and authoritative.
- Additional provenance must be maintained between business sources, implementation sources, and structured assurance data.
- Organizations with unclear ownership of implementation mappings may require process clarification before automation can be effective.
- AI cannot eliminate the need for human review or authoritative clarification.

## Design Implications

The conceptual data model should distinguish at least:

- Business Source Artifact
- Implementation Mapping Artifact
- AI / Assurance Extraction
- Expected-State Version
- Expected Rule
- Change
- Evidence
- Assurance Record

Expected rules should retain provenance to the source that supports the value.

Where appropriate, a rule may also reference the Product source that establishes its business context.

## Alternatives Considered

### Allow Assurance to Derive Technical Expected Values Directly From Product Documentation

**Rejected.**

Product documentation may describe business intent without defining system-level identifiers, mappings, or financial behavior. Allowing Assurance or AI to manufacture those details would weaken control ownership and reduce reliability.

### Require Product to Provide Automation-Ready Technical Mapping

**Rejected.**

This would place implementation responsibilities on a business function that may not own or understand the affected technical representation.

### Treat the Technology Mapping as the Final Assurance Baseline

**Rejected.**

Human-oriented implementation references may still contain visual layouts, notes, repeated information, or structures unsuitable for deterministic automation. Assurance still needs a controlled, normalized representation for comparison.

### Require a Functional Requirements Document

**Rejected.**

The framework should specify the information required, not prescribe a universal artifact format. Different organizations use different implementation processes and tools.

## Future Review

Revisit this decision if implementation experience demonstrates that:

- the implementation mapping and Assurance baseline can safely be generated from the same authoritative structured source;
- organizational ownership differs materially in a target environment;
- or provenance between business intent and implementation mapping requires additional first-class objects.

Any future change should preserve the principle that **technical expected values must be supported by an authoritative source and remain traceable through the assurance lifecycle**.
