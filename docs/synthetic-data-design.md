# Change Assurance Lab
## Synthetic Data Design

## 1. Purpose

The initial Change Assurance Lab scenario uses a **fictional cruise-package program** to model a realistic change-assurance problem without reproducing any proprietary cruise-line systems, data, package definitions, identifiers, or controls.

The synthetic design deliberately preserves the kinds of complexity that make cruise-package testing valuable:

- multiple package tiers,
- per-day pricing,
- pre-cruise and onboard purchase channels,
- package upgrades,
- adult and minor entitlement differences,
- beverage quantity and price limits,
- connectivity entitlements,
- dining entitlements,
- shore-excursion credit,
- financial and system identifiers,
- prerequisite guest state,
- downstream transaction behavior,
- and evidence-driven acceptance.

The MVP begins with **Step 0: Baseline Establishment**.

The organization already has approved packages. Product documents the business offering in a human-friendly format. Technology / Finance translates that definition into a human-readable implementation mapping. Assurance then uses AI-assisted structuring and human review to create the machine-comparable **Expected State v1.0**.

The first baseline scenario stops at Expected State v1.0. A later synthetic change will exercise the recurring change workflow.

---

## 2. Fictional Organizational Setting

The fictional cruise organization sells bundled onboard entitlements.

### Product / Business

Product owns the approved package definition and leadership-facing business rules.

The Product artifact is designed for people to understand and approve. It is not intended to be an automation-ready validation reference.

### Technology / Finance

Technology, Finance, or configuration owners translate the approved Product definition into implementable system mappings.

The mapping may contain:

- package IDs,
- item IDs,
- entitlement codes,
- financial codes,
- guest-type mappings,
- purchase-channel mappings,
- upgrade paths,
- expected configuration relationships,
- and other system-level values required for testing.

The exact document type is intentionally generic. A real organization might use:

- a functional requirements document,
- configuration workbook,
- solution design,
- Jira stories,
- Confluence,
- SharePoint,
- or another approved implementation artifact.

### Assurance / UAT

Assurance does not create the technical mappings.

Assurance uses the approved implementation mapping to determine the exact observable values expected during testing.

AI may assist by converting a human-readable mapping into structured comparison data, but unsupported implementation values must remain unresolved until an authoritative source supplies them.

---

## 3. Step 0 Baseline Flow

```text
LEADERSHIP-APPROVED PRODUCT DEFINITION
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

The Product source remains linked to the baseline for business provenance and completeness review.

The implementation mapping is the primary authoritative source for the system values Assurance will compare during testing.

---

## 4. Synthetic Package Program

The fictional cruise line offers two package tiers:

- **Anchor** — basic package
- **Horizon** — upgraded package

All values below are synthetic.

### Pricing

| Package | Pre-cruise price | Onboard price |
|---|---:|---:|
| Anchor | $60 per guest per day | $65 per guest per day |
| Horizon | $90 per guest per day | $95 per guest per day |

Pricing is calculated per guest per voyage day.

### Upgrade Paths

The expected upgrade amount depends on both the package already purchased and the channel/timing of the upgrade.

| Starting package and channel | Upgrade channel | Target package price | Expected upgrade amount |
|---|---|---:|---:|
| Anchor purchased pre-cruise at $60/day | Pre-cruise | Horizon at $90/day | $30/day |
| Anchor purchased onboard at $65/day | Onboard | Horizon at $95/day | $30/day |
| Anchor purchased pre-cruise at $60/day | Onboard | Horizon at $95/day | $35/day |

This is a deliberate modeling requirement:

> **Package identity alone is insufficient to determine the expected upgrade amount. Acquisition and upgrade channel context must be retained.**

The structured baseline should preferably derive an upgrade amount from controlled source and target pricing rules rather than rely only on a hard-coded package-to-package differential.

---

## 5. Package Entitlements

### Overview

| Entitlement | Anchor | Horizon |
|---|---|---|
| Beverage | Up to 10 eligible beverages per day; max eligible menu price $15 each | Unlimited eligible beverages; max eligible menu price $20 each |
| Wi-Fi | Standard connectivity for 1 device | Premium connectivity for up to 4 devices |
| Specialty dining | 1 specialty dining meal per voyage | 2 specialty dining meals per voyage |
| Shore excursion credit | None | $100 credit per guest per voyage |

### Beverage Rules

#### Anchor

- Up to 10 eligible beverages per guest per day.
- Maximum eligible menu price is $15 per beverage.
- A beverage above the daily quantity limit is not covered by the package and becomes an incremental guest charge.
- A beverage above the eligible menu-price ceiling is not covered by the package and becomes an incremental guest charge.

#### Horizon

- Unlimited eligible beverages.
- Maximum eligible menu price is $20 per beverage.
- A beverage above the eligible menu-price ceiling is not covered by the package and becomes an incremental guest charge.

### Adult / Minor Beverage Difference

Adults and minors receive different beverage entitlements.

- Adult guests receive the standard beverage entitlement associated with the package tier.
- Minor guests receive the corresponding **Zero Alcohol** beverage entitlement.
- Quantity and eligible-price rules remain tied to the package tier unless a future approved change specifies otherwise.

This creates four conceptual beverage entitlement states:

- Anchor Adult Beverage
- Anchor Zero Alcohol Beverage
- Horizon Adult Beverage
- Horizon Zero Alcohol Beverage

The actual synthetic entitlement IDs and codes will be defined in the Technology / Finance implementation mapping rather than in the Product source document.

### Wi-Fi

#### Anchor
- Standard connectivity.
- One device per eligible guest.

#### Horizon
- Premium connectivity.
- Up to four devices per eligible guest.

### Specialty Dining

#### Anchor
- One specialty dining meal per eligible guest per voyage.

#### Horizon
- Two specialty dining meals per eligible guest per voyage.

### Shore Excursion Credit

#### Anchor
- No shore excursion credit.

#### Horizon
- $100 shore excursion credit per eligible guest per voyage.

The implementation mapping will define the synthetic code or item representation used by systems for this credit.

---

## 6. Purchase and Upgrade Scenarios Required by the Baseline

The baseline must support the following acquisition pathways.

### Direct Pre-cruise Purchase

- Anchor purchased pre-cruise at $60/day.
- Horizon purchased pre-cruise at $90/day.

### Direct Onboard Purchase

- Anchor purchased onboard at $65/day.
- Horizon purchased onboard at $95/day.

### Pre-cruise Upgrade

- Anchor purchased pre-cruise at $60/day.
- Upgraded pre-cruise to Horizon at $90/day.
- Expected differential: $30/day.

### Onboard Upgrade of an Onboard Purchase

- Anchor purchased onboard at $65/day.
- Upgraded onboard to Horizon at $95/day.
- Expected differential: $30/day.

### Onboard Upgrade of a Pre-cruise Purchase

- Anchor purchased pre-cruise at $60/day.
- Upgraded onboard to Horizon at $95/day.
- Expected differential: $35/day.

The cross-channel $35 upgrade is intentionally included because it requires the expected-state model to retain prior purchase context.

---

## 7. Product Source Artifact

### File

Planned repository location:

```text
sample-data/
└── scenario-001-baseline/
    └── product-source/
        └── current-package-definition.docx
```

### Purpose

The Product document represents the leadership-approved business definition supplied upstream of implementation.

It is intentionally:

- visually organized,
- easy for people to review,
- business-focused,
- and not automation-ready.

It may contain:

- headings,
- descriptive prose,
- comparison tables,
- callouts,
- pricing summaries,
- entitlement summaries,
- upgrade diagrams,
- and explanatory notes.

It should not contain fictional technical identifiers merely for the convenience of Assurance.

### Information Expected from Product

Product may define:

- Anchor and Horizon positioning,
- package prices,
- onboard price differences,
- included benefits,
- beverage rules,
- adult/minor business rules,
- Wi-Fi benefits,
- dining benefits,
- shore credit,
- supported purchase channels,
- supported upgrade paths,
- and business-effective rules.

### Information Product Is Not Expected to Define

The Product document does not need to define:

- package system IDs,
- item IDs,
- entitlement codes,
- financial codes,
- posting codes,
- configuration relationships,
- or system-specific validation fields.

Those belong to implementation mapping.

---

## 8. Technology / Finance Implementation Mapping

### Planned File

```text
sample-data/
└── scenario-001-baseline/
    └── technology-source/
        └── package-implementation-mapping.docx
```

### Purpose

The Technology / Finance implementation mapping translates the approved Product package definition into the system-level values needed to configure and validate the implementation.

The artifact should still be **human-oriented**. It may use visual tables, grouped sections, repeated labels, and notes that work well for manual setup or manual validation but are inconvenient for deterministic automation.

This creates the manual-to-structured problem the Lab is intended to solve.

### Synthetic Mapping Categories

The mapping should define fictional values for categories such as:

#### Package Representation

- package ID,
- package code,
- channel,
- price per day,
- guest applicability.

#### Entitlement Representation

- benefit type,
- entitlement ID,
- entitlement code,
- adult/minor variant,
- quantity,
- price ceiling,
- scope such as per day or per voyage.

#### Financial Representation

- synthetic item ID,
- synthetic financial code,
- expected amount or calculation basis,
- expected transaction category,
- any synthetic offset or related entry needed for the demonstration.

The MVP does not need to reproduce a real cruise line's complete posting architecture.

The financial structure only needs enough complexity to demonstrate:

- expected item/code validation,
- missing expected records,
- unexpected records,
- incorrect amounts,
- and future mapping changes.

#### Upgrade Representation

- source package,
- original purchase channel,
- source price,
- upgrade channel,
- target package,
- target price,
- expected upgrade amount,
- resulting entitlement set.

#### Guest-Type Mapping

- adult entitlement code,
- minor Zero Alcohol entitlement code,
- common entitlements shared across guest types.

### Authority Rule

If a technical mapping is absent from the approved implementation source, AI and Assurance must not invent it.

The structured proposal should identify the missing field and require clarification.

---

## 9. Assurance Extraction

### Planned File

```text
sample-data/
└── scenario-001-baseline/
    └── assurance-extraction/
        └── baseline-proposal.json
```

### Purpose

This file represents the AI-assisted conversion of the approved human-readable implementation mapping into structured data suitable for review and automated comparison.

The extraction should preserve:

- source artifact reference,
- source section or row reference where practical,
- extracted value,
- rule type,
- package,
- guest type,
- channel,
- scope,
- and extraction status.

It should also support:

- missing authoritative value,
- ambiguity,
- potential conflict,
- and reviewer comment.

### AI Boundary

AI may normalize supported source information.

AI must not invent:

- IDs,
- codes,
- prices,
- mappings,
- financial relationships,
- or other unsupported expected values.

---

## 10. Assurance Review

### Planned File

```text
sample-data/
└── scenario-001-baseline/
    └── assurance-review/
        └── baseline-review.json
```

### Purpose

The review record captures human validation of the AI-generated baseline proposal.

It should be capable of documenting:

- accepted extraction,
- corrected extraction,
- rejected extraction,
- clarification required,
- authoritative source used to resolve a question,
- reviewer note,
- and review status.

Only reviewed and approved information should become part of Expected State v1.0.

---

## 11. Approved Expected State v1.0

### Planned File

```text
sample-data/
└── scenario-001-baseline/
    └── approved/
        └── expected-state-v1.json
```

### Purpose

Expected State v1.0 is the controlled machine-comparable validation baseline.

It should represent the exact values Assurance expects to observe, while retaining provenance back to the authoritative implementation source.

The baseline should support:

- package pricing,
- purchase channel,
- upgrade channel,
- guest type,
- voyage duration where required,
- entitlement codes,
- quantity limits,
- eligible-price limits,
- per-day versus per-voyage scope,
- item IDs,
- financial codes,
- and expected records.

It should not collapse context that is required to calculate the correct expected result.

For example, an upgrade rule must be capable of distinguishing:

```text
Anchor pre-cruise → Horizon pre-cruise = $30/day
Anchor onboard    → Horizon onboard    = $30/day
Anchor pre-cruise → Horizon onboard    = $35/day
```

---

## 12. Planned Repository Structure

```text
sample-data/
└── scenario-001-baseline/
    ├── product-source/
    │   └── current-package-definition.docx
    │
    ├── technology-source/
    │   └── package-implementation-mapping.docx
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

A later recurring-change scenario may extend the structure:

```text
sample-data/
└── scenario-002-change-001/
    ├── product-source/
    ├── technology-source/
    ├── assurance-extraction/
    ├── impact-analysis/
    ├── observations/
    ├── evidence/
    ├── exceptions/
    └── assurance-record/
```

---

## 13. Baseline Design Tests

The Step 0 design should be considered successful when:

1. The Product document can be understood without technical system knowledge.
2. The Technology / Finance mapping supplies the technical values needed for validation.
3. The implementation mapping remains realistic for human use rather than being pre-optimized for automation.
4. AI can propose structured data from the mapping.
5. Missing or ambiguous values can be surfaced.
6. AI cannot silently invent unsupported mappings.
7. A human can review and approve the structured proposal.
8. Expected State v1.0 can support deterministic validation.
9. Each material expected value can be traced back to an authoritative source.
10. Upgrade pricing remains correct across pre-cruise and onboard acquisition paths.

---

## 14. What Comes After Step 0

The first baseline scenario intentionally stops after approval of Expected State v1.0.

The next scenario will introduce a new synthetic package change and test the recurring process:

```text
CURRENT EXPECTED STATE v1.0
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
UPSTREAM VALIDATION
        ↓
IMPACT ANALYSIS
        ↓
REQUIRED-STATE VALIDATION
        ↓
DOWNSTREAM VALIDATION
        ↓
EVIDENCE / EXCEPTIONS
        ↓
ACCEPTANCE
        ↓
ASSURANCE RECORD
```

The specific first change should be designed only after the baseline and its technical mapping are internally consistent.
