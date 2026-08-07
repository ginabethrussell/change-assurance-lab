# Scenario 001 — Establish the Initial Validation Baseline

## Purpose

Scenario 001 models the **baseline-establishment problem** that must be solved before Change Assurance Lab can support repeatable automated validation of future package changes.

Halcyon Cruises already offers two approved bundle packages:

- **Anchor**
- **Horizon**

The organization already possesses the information required to understand and implement these packages, but that information exists in **human-oriented source documents** rather than in a machine-comparable validation reference.

The goal of Scenario 001 is to transform those approved source artifacts into a controlled **Expected State v1.0** that the Change Assurance team can use as the starting baseline for future UAT and change validation.

---

## Problem Statement

Halcyon Cruises Product has approved the business definition of the Anchor and Horizon package program.

Technology / Finance has translated that business definition into an implementation mapping containing the system-level values required to configure and validate the packages, including items such as:

- package codes,
- entitlement codes,
- item IDs,
- pricing,
- component allocations,
- financial mappings,
- guest-type variants,
- purchase channels,
- and upgrade relationships.

These documents are suitable for human review and manual validation, but they are not structured for deterministic automated comparison.

The Change Assurance team therefore needs a repeatable way to convert the approved implementation mapping into a machine-comparable validation baseline while:

- preserving the original source artifacts,
- preserving traceability to authoritative values,
- distinguishing business intent from technical implementation,
- surfacing ambiguity or missing information,
- preventing unsupported values from being inferred or invented,
- and retaining human review before structured data becomes authoritative for testing.

---

## Scenario Objective

Use **AI-assisted extraction and human Assurance review** to produce an approved:

`expected-state-v1.json`

that represents the machine-comparable validation baseline for the current Anchor and Horizon package configuration.

This scenario ends when **Expected State v1.0** is approved.

Scenario 001 does **not** yet perform UAT against transaction observations or validate a new package change.

---

## Organizational Source Model

Scenario 001 preserves three distinct information layers.

```text
PRODUCT / BUSINESS DEFINITION
What has the business approved?
        ↓
TECHNOLOGY / FINANCE IMPLEMENTATION MAPPING
How is that approved behavior represented in the systems?
        ↓
ASSURANCE VALIDATION BASELINE
What exact observable values should testing expect?
```

### Product Source

The Product source is authoritative for the approved business offering.

It provides context such as:

- package names,
- package pricing,
- package benefits,
- adult/minor business rules,
- pre-cruise and onboard availability,
- upgrade paths,
- and customer-facing business expectations.

It is **not** expected to contain all technical IDs, codes, or financial mappings needed for deterministic testing.

### Technology / Finance Source

The Technology / Finance source is authoritative for the system-level implementation mapping required by Assurance.

It may contain:

- package IDs and codes,
- entitlement IDs and codes,
- item IDs,
- component prices,
- component costs,
- financial codes,
- channel-specific mappings,
- adult/minor mappings,
- upgrade versions,
- upgrade amounts,
- and other system-level expected values.

### Assurance

Assurance converts the approved implementation mapping into a structured validation baseline.

AI may help perform that conversion, but AI-generated structure is a **proposal** until reviewed and approved.

Assurance must not invent technical values that are absent from an authoritative source.

---

## Scenario Workflow

```text
APPROVED PRODUCT PACKAGE DEFINITION
                +
APPROVED TECHNOLOGY / FINANCE MAPPING
                ↓
       AI-ASSISTED EXTRACTION
                ↓
        baseline-proposal.json
                ↓
       ASSURANCE HUMAN REVIEW
                ↓
         baseline-review.json
                ↓
        APPROVED EXPECTED STATE
                ↓
         expected-state-v1.json
```

---

## Source Artifacts

### Product Package Definition

#### Product Source

- [View PDF](./product-source/Halcyon_Cruises_Product_Package_Definition_v1.0.pdf)
- [Download editable Word source](./product-source/Halcyon_Cruises_Product_Package_Definition_v1.0.docx)

This document is designed for leadership and business review.

It visually explains:

- Anchor and Horizon,
- package prices,
- beverage entitlements,
- Wi-Fi entitlements,
- specialty dining,
- shore excursion credit,
- adult/minor differences,
- and supported upgrade paths.

### Technology / Finance Implementation Mapping

- [View PDF](./technology-source/Halcyon_Cruises_Technology_Finance_Implementation_Mapping_v1.0.pdf)
- [Download editable Word source](./technology-source/Halcyon_Cruises_Technology_Finance_Implementation_Mapping_v1.0.docx)

This document translates the approved package program into human-readable implementation mappings.

It includes synthetic values such as:

- package codes,
- entitlement codes,
- item IDs,
- component pricing,
- component costs,
- upgrade codes,
- upgrade component deltas,
- and other values Assurance will eventually validate.

---

## Baseline Business Conditions

Scenario 001 must preserve the current approved package rules.

### Package Pricing

| Package |            Pre-cruise |               Onboard |
| ------- | --------------------: | --------------------: |
| Anchor  | $60 per guest per day | $65 per guest per day |
| Horizon | $90 per guest per day | $95 per guest per day |

### Upgrade Pricing

| Starting State                         | Upgrade Channel               | Expected Upgrade |
| -------------------------------------- | ----------------------------- | ---------------: |
| Anchor purchased pre-cruise at $60/day | Upgrade to Horizon pre-cruise |          $30/day |
| Anchor purchased onboard at $65/day    | Upgrade to Horizon onboard    |          $30/day |
| Anchor purchased pre-cruise at $60/day | Upgrade to Horizon onboard    |          $35/day |

The baseline must retain **purchase-channel and upgrade-channel context**. Package identity alone is not enough to determine the expected upgrade amount.

### Entitlements

#### Anchor

- Up to 10 eligible beverages per guest per day
- Maximum eligible beverage menu price: $15
- Standard Wi-Fi for 1 device
- 1 specialty dining meal per guest per voyage
- No shore excursion credit

#### Horizon

- Unlimited eligible beverages
- Maximum eligible beverage menu price: $20
- Premium Wi-Fi for up to 4 devices
- 2 specialty dining meals per guest per voyage
- $100 shore excursion credit per guest per voyage

### Minor Guests

Minor guests receive the corresponding **Zero Alcohol** beverage entitlement for the package tier.

The structured baseline must preserve separate adult and minor beverage mappings.

---

## Planned Scenario Files

```text
scenario-001-baseline/
├── README.md
│
├── product-source/
│   └── Halcyon_Cruises_Product_Package_Definition_v1.0.docx
│
├── technology-source/
│   └── Halcyon_Cruises_Technology_Finance_Implementation_Mapping_v1.0.docx
│
├── assurance-extraction/
│   └── baseline-proposal.json
│
├── assurance-review/
│   └── baseline-review.json
│
└── approved/
    └── expected-state-v1.json
```

---

## `baseline-proposal.json`

This file will represent the AI-assisted extraction of the Technology / Finance implementation mapping.

The proposal should preserve enough provenance to answer:

- What source document supplied this value?
- What section, table, or source location supported it?
- Was the value extracted directly or derived from supported source values?
- Is the mapping complete?
- Is clarification required?

The proposal should support statuses such as:

- extracted,
- ambiguous,
- missing,
- conflicting,
- clarification required.

AI must not silently fill missing implementation values.

---

## `baseline-review.json`

This file will represent human Assurance review of the AI-generated proposal.

The review should support outcomes such as:

- accepted,
- corrected,
- rejected,
- clarification required.

Where a value is corrected or clarified, the review should preserve the authoritative source used to resolve it.

Only reviewed and approved values should become part of Expected State v1.0.

---

## `expected-state-v1.json`

This file will be the first controlled, machine-comparable validation baseline.

It should contain the exact observable values required for future testing while preserving provenance to approved source information.

The baseline should support dimensions such as:

- package,
- package version,
- purchase channel,
- upgrade channel,
- guest type,
- entitlement type,
- entitlement code,
- item ID,
- financial code,
- quantity limit,
- price limit,
- per-day versus per-voyage scope,
- component selling price,
- component cost,
- and expected upgrade amount.

The final structure will be defined during the conceptual data-model and structured-output-contract work.

---

## Assurance Rules for Scenario 001

1. **Product intent and technical implementation remain distinguishable.**
2. **Technical expected values must be supported by the Technology / Finance mapping or another authoritative source.**
3. **AI output is never automatically authoritative.**
4. **Unsupported mappings must remain visible rather than being invented.**
5. **Human Assurance review is required before approval.**
6. **Material values must retain provenance to their source.**
7. **Expected State v1.0 must retain enough context to support deterministic future comparisons.**
8. **Upgrade pricing must preserve original purchase and upgrade channel context.**
9. **Adult and minor beverage variants must remain separately identifiable.**
10. **The original human-readable source documents remain part of the scenario history.**

---

## Success Criteria

Scenario 001 is complete when:

- the approved Product source document is preserved;
- the approved Technology / Finance implementation mapping is preserved;
- AI can produce a structured baseline proposal from the implementation mapping;
- missing, ambiguous, or conflicting values are surfaced;
- unsupported technical values are not invented;
- Assurance can review and correct the proposed extraction;
- material expected values remain traceable to authoritative sources;
- Anchor and Horizon pricing and entitlement rules are represented correctly;
- all supported purchase and upgrade pathways are represented correctly;
- the $35/day pre-cruise Anchor to onboard Horizon upgrade is represented correctly;
- adult and minor beverage mappings remain distinct;
- and an approved `expected-state-v1.json` is produced.

---

## Out of Scope for Scenario 001

Scenario 001 does not yet include:

- a new package change request,
- Expected State v1.1 or later,
- UAT scenario generation,
- actual or synthetic transaction observations,
- pass/fail comparison results,
- defect or exception management,
- retesting,
- final change acceptance,
- or an Assurance Record for a new change.

Those capabilities will be introduced in later scenarios after the initial baseline exists.

---

## What Comes Next

After Scenario 001 establishes Expected State v1.0, a later scenario will introduce the first package change.

That recurring workflow will begin with the current approved baseline:

```text
EXPECTED STATE v1.0
        +
NEW PRODUCT CHANGE
        +
UPDATED TECHNOLOGY / FINANCE MAPPING
        ↓
AI-ASSISTED DELTA EXTRACTION
        ↓
ASSURANCE REVIEW
        ↓
EXPECTED STATE vNEXT
        ↓
IMPACT ANALYSIS
        ↓
UAT / VALIDATION
        ↓
EVIDENCE + EXCEPTIONS
        ↓
ACCEPTANCE
        ↓
ASSURANCE RECORD
```

Scenario 001 therefore serves as the **automation-readiness foundation** for the rest of the Change Assurance Lab MVP.
