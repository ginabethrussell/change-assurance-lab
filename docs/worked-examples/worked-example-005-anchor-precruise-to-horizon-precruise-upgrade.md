# Worked Example 005 — Anchor Pre-Cruise to Horizon Pre-Cruise Upgrade

## Purpose

This worked example tests the Change Assurance Lab conceptual data model against a package upgrade path rather than a direct package entitlement.

The example uses:

**Anchor Pre-Cruise → Horizon Pre-Cruise**

The goal is to determine whether the model can represent:

- a source Package Offering;
- a target Package Offering;
- an approved Upgrade Rule;
- an implementation upgrade code;
- package-level selling-price and cost deltas;
- component-level selling-price and cost deltas;
- acquisition and upgrade channel context;
- and source provenance.

This walkthrough also tests whether **Upgrade Component Delta** should become an explicit Core Definition in the conceptual data model.

---

## Source Artifacts

### Product Package Definition

- **Document ID:** `HC-PROD-PKG-001`
- **Title:** Halcyon Cruises Package Program Definition
- **Version:** `1.0`
- **Status:** Leadership Approved
- **Effective Date:** `1 May 2026`

Relevant business rule:

> The upgrade charge equals the applicable Horizon target price less the price already paid for Anchor. Purchase and upgrade channel context must be retained.

The approved pre-cruise upgrade path is:

| Starting State | Upgrade Action | Anchor Price | Horizon Target | Expected Upgrade |
|---|---|---:|---:|---:|
| Anchor purchased pre-cruise | Upgrade to Horizon pre-cruise | `$60/day` | `$90/day` | `$30/day` |

### Technology / Finance Implementation Mapping

- **Document ID:** `HC-IMP-MAP-001`
- **Title:** Halcyon Cruises Package Implementation Mapping
- **Version:** `1.0`
- **Status:** Approved for Configuration & UAT
- **Effective Date:** `1 May 2026`

Relevant source sections:

- Section 1 — Package Variants / Channel Setup
- Section 3 — Component Selling Price / Day Allocation
- Section 4 — Component Cost / Day Allocation
- Section 5 — Package Variant Margin Reference
- Section 6 — Upgrade Version Mapping
- Section 7 — Upgrade Component Delta / Day
- Section 8 — Validation / Implementation Call-Outs

---

## Source Facts

### Source Package Offering

| Source Attribute | Source Value |
|---|---|
| Package variant | Anchor Pre-Cruise |
| Package code | `PKG-ANC-PC` |
| Channel code | `CH-PC` |
| Selling price | `$60/day` |
| Cost | `$28/day` |

### Target Package Offering

| Source Attribute | Source Value |
|---|---|
| Package variant | Horizon Pre-Cruise |
| Package code | `PKG-HOR-PC` |
| Channel code | `CH-PC` |
| Selling price | `$90/day` |
| Cost | `$45/day` |

### Upgrade Mapping

| Source Attribute | Source Value |
|---|---|
| Upgrade code | `UPG-ANCPC-HORPC` |
| Source variant | `PKG-ANC-PC` |
| Target variant | `PKG-HOR-PC` |
| Selling delta | `$30/day` |
| Cost delta | `$17/day` |

### Upgrade Component Deltas

| Component | Selling Delta / Day | Cost Delta / Day |
|---|---:|---:|
| Beverage | `$8` | `$4` |
| Wi-Fi | `$7` | `$3` |
| Dining | `$0` | `$3` |
| Shore Excursion | `$15` | `$7` |
| **Total** | **`$30`** | **`$17`** |

---

## Model Walkthrough

### 1. Source Package Definition and Offering

The upgrade begins from the existing **Anchor** Package Definition and its **Anchor Pre-Cruise** Package Offering.

```text
Package Definition
Anchor

Package Offering
Anchor Pre-Cruise
Package Code: PKG-ANC-PC
Channel: CH-PC
Selling Price: $60/day
Cost: $28/day
```

The source offering is significant because the price already paid by the guest is part of the approved upgrade calculation.

---

### 2. Target Package Definition and Offering

The target is the existing **Horizon** Package Definition and its **Horizon Pre-Cruise** Package Offering.

```text
Package Definition
Horizon

Package Offering
Horizon Pre-Cruise
Package Code: PKG-HOR-PC
Channel: CH-PC
Selling Price: $90/day
Cost: $45/day
```

The model must reference the specific target offering rather than only the Horizon Package Definition.

---

### 3. Upgrade Rule

The approved transition is represented as an **Upgrade Rule**.

```text
Upgrade Rule
Upgrade Code: UPG-ANCPC-HORPC
Source Offering: Anchor Pre-Cruise
Target Offering: Horizon Pre-Cruise
Source Acquisition Channel: Pre-Cruise
Upgrade Channel: Pre-Cruise
Selling Delta: $30/day
Cost Delta: $17/day
Effective Date: 1 May 2026
```

The Upgrade Rule answers:

> Given this exact source offering and target offering, what financial change is expected?

The rule must retain both source acquisition context and target upgrade context.

A generic rule such as:

```text
Anchor → Horizon = $30/day
```

would be insufficient because another approved path, Anchor Pre-Cruise → Horizon Onboard, has a `$35/day` selling delta.

---

### 4. Package-Level Selling Delta

The Product source defines the upgrade charge as target Horizon price less the Anchor price already paid.

For this path:

```text
Horizon Pre-Cruise selling price: $90/day
Anchor Pre-Cruise selling price:  $60/day
                                ----------
Expected selling delta:            $30/day
```

The Technology / Finance source independently provides the approved `$30/day` upgrade selling delta.

This means the baseline can preserve both:

- the explicitly approved upgrade delta; and
- the source and target offering values from which the delta can be reconciled.

The model should not rely only on a generic package-to-package differential.

---

### 5. Package-Level Cost Delta

The Technology / Finance source also defines the cost impact of the upgrade.

```text
Horizon Pre-Cruise cost: $45/day
Anchor Pre-Cruise cost:  $28/day
                         -------
Expected cost delta:      $17/day
```

The `$17/day` value is also explicitly present in the Upgrade Version Mapping.

This provides a second reconciliation path between Package Offerings and the Upgrade Rule.

---

### 6. Upgrade Component Deltas

The Technology / Finance source decomposes the package-level upgrade into component-level changes.

```text
Upgrade Component Delta
Upgrade Rule: UPG-ANCPC-HORPC
```

#### Selling-price deltas

```text
Beverage:        +$8/day
Wi-Fi:           +$7/day
Dining:           $0/day
Shore Excursion: +$15/day
                 --------
Total:           +$30/day
```

#### Cost deltas

```text
Beverage:        +$4/day
Wi-Fi:           +$3/day
Dining:          +$3/day
Shore Excursion: +$7/day
                 --------
Total:           +$17/day
```

These values are not merely explanatory notes. They are approved implementation expectations that may be useful for deterministic validation.

---

### 7. Reconciliation to Component Allocations

The component upgrade deltas can also be reconciled to the source and target Package Offering allocations.

#### Selling-price allocation reconciliation

| Component | Anchor Pre-Cruise | Horizon Pre-Cruise | Difference |
|---|---:|---:|---:|
| Beverage | `$22` | `$30` | `$8` |
| Wi-Fi | `$18` | `$25` | `$7` |
| Dining | `$20` | `$20` | `$0` |
| Shore Excursion | `$0` | `$15` | `$15` |
| **Total** | **`$60`** | **`$90`** | **`$30`** |

#### Cost allocation reconciliation

| Component | Anchor Pre-Cruise | Horizon Pre-Cruise | Difference |
|---|---:|---:|---:|
| Beverage | `$12` | `$16` | `$4` |
| Wi-Fi | `$7` | `$10` | `$3` |
| Dining | `$9` | `$12` | `$3` |
| Shore Excursion | `$0` | `$7` | `$7` |
| **Total** | **`$28`** | **`$45`** | **`$17`** |

The explicit Upgrade Component Delta table and the underlying Package Offering allocations reconcile exactly in Scenario 001.

---

### 8. Upgrade Component Delta as a Model Entity

This example supports treating **Upgrade Component Delta** as an explicit conceptual entity.

An Upgrade Component Delta represents the approved financial change for one Package Component when moving from a source Package Offering to a target Package Offering.

Conceptually:

```text
Upgrade Rule
UPG-ANCPC-HORPC
    │
    ├── Beverage Delta
    │   Selling: +$8/day
    │   Cost: +$4/day
    │
    ├── Wi-Fi Delta
    │   Selling: +$7/day
    │   Cost: +$3/day
    │
    ├── Dining Delta
    │   Selling: $0/day
    │   Cost: +$3/day
    │
    └── Shore Excursion Delta
        Selling: +$15/day
        Cost: +$7/day
```

The entity should reference:

- the Upgrade Rule;
- the Package Component;
- the selling-price delta;
- the cost delta;
- the measurement basis;
- and Source Reference(s).

---

### 9. Why the Zero Selling Delta Still Matters

Dining has a `$0/day` selling-price delta but a `$3/day` cost delta.

That is a meaningful expected-state fact.

The model should therefore distinguish:

```text
Component participates in upgrade with zero selling delta
```

from:

```text
Component is absent from the upgrade mapping
```

A zero value is not the same as no record.

This is similar to the distinction identified in Worked Example 004 between an absent entitlement and an entitlement with a zero value.

---

### 10. Entitlement Changes Across the Upgrade

The financial upgrade rule does not replace the entitlement model.

Moving from Anchor to Horizon also changes the configured entitlements associated with several package components.

Examples include:

- Anchor Beverage → Horizon Beverage;
- Anchor Wi-Fi → Horizon Wi-Fi;
- Anchor Specialty Dining → Horizon Specialty Dining;
- no Anchor Shore Excursion Benefit → Horizon Shore Excursion Benefit.

Those entitlement changes remain represented through the existing Package Component, Entitlement Definition, Entitlement Instance, and System Expectation relationships.

The Upgrade Rule describes the **transition and financial deltas**. It should not duplicate the entire target entitlement configuration.

---

### 11. Applicability Scope

This upgrade path is explicitly constrained by acquisition and upgrade context.

```text
Source Package: Anchor
Source Acquisition Channel: Pre-Cruise
Source Offering: PKG-ANC-PC

Target Package: Horizon
Upgrade Channel: Pre-Cruise
Target Offering: PKG-HOR-PC

Transaction Type: Upgrade
Effective From: 1 May 2026
```

Other dimensions remain unspecified unless supported by an authoritative source:

```text
Guest Type: Not restricted by this upgrade rule
Ship Class: Not specified
Specific Ship: Not specified
Currency: Not explicitly specified
Target System: Not specified
```

Guest type may affect the entitlement instances that resolve after the upgrade, but it does not change this package-level financial upgrade rule in Scenario 001.

---

### 12. System Definition and System Expectation

The Technology / Finance source supplies an implementation upgrade code:

```text
UPG-ANCPC-HORPC
```

However, the source does not identify a specific application in which this code is observed.

Therefore:

```text
System Definition
Status: Unresolved from current source
```

The upgrade code should be preserved as an approved implementation identifier associated with the Upgrade Rule without inventing a target application.

If later authoritative sources define application-specific upgrade postings, transaction codes, or row structures, those can be represented as System Expectations related to the Upgrade Rule.

---

### 13. Source References

Material assertions in this example retain provenance to the relevant business and implementation sources.

Conceptually:

```text
Upgrade calculation rule
  → HC-PROD-PKG-001, Package Business Rules

Approved Anchor Pre-Cruise → Horizon Pre-Cruise path
  → HC-PROD-PKG-001, Approved Upgrade Paths

Source and target Package Offerings
  → HC-IMP-MAP-001, Section 1

Source and target total cost
  → HC-IMP-MAP-001, Section 5

Upgrade code and package-level deltas
  → HC-IMP-MAP-001, Section 6

Component-level selling and cost deltas
  → HC-IMP-MAP-001, Section 7

Requirement to preserve upgrade context
  → HC-IMP-MAP-001, Section 8
```

The machine-readable Source Reference structure will be defined later in the structured-output contract.

---

## Relationship View

```text
Package Definition                     Package Definition
Anchor                                 Horizon
    │                                      │
    ↓                                      ↓
Package Offering                       Package Offering
Anchor Pre-Cruise                      Horizon Pre-Cruise
PKG-ANC-PC                             PKG-HOR-PC
$60 sell / $28 cost                   $90 sell / $45 cost
    │                                      ▲
    │                                      │
    └──────────── Upgrade Rule ────────────┘
                  UPG-ANCPC-HORPC
                  Selling Delta: $30/day
                  Cost Delta: $17/day
                         │
                         ├── Beverage
                         │   +$8 sell / +$4 cost
                         │
                         ├── Wi-Fi
                         │   +$7 sell / +$3 cost
                         │
                         ├── Dining
                         │    $0 sell / +$3 cost
                         │
                         └── Shore Excursion
                             +$15 sell / +$7 cost
```

---

## Reconciliation View

```text
SOURCE OFFERING
Anchor Pre-Cruise
$60 sell / $28 cost
        │
        │
        ├── approved Upgrade Rule
        │      +$30 sell / +$17 cost
        │
        ↓
TARGET OFFERING
Horizon Pre-Cruise
$90 sell / $45 cost
```

Component totals independently reconcile to the same upgrade values:

```text
Selling component deltas
8 + 7 + 0 + 15 = 30

Cost component deltas
4 + 3 + 3 + 7 = 17
```

---

## Model Findings

### 1. Upgrade Rule should connect Package Offerings, not only Package Definitions

The expected upgrade amount depends on the exact source and target offerings.

Scenario 001 contains both:

```text
Anchor Pre-Cruise → Horizon Pre-Cruise = $30/day
```

and:

```text
Anchor Pre-Cruise → Horizon Onboard = $35/day
```

Package identity alone is therefore insufficient.

### 2. Source acquisition context must be retained

The model must preserve the price and channel of the package already purchased.

An upgrade cannot be resolved solely from the target package and upgrade channel.

### 3. Upgrade Component Delta should become a formal Core Definition

The Technology / Finance source explicitly defines component-level selling-price and cost deltas.

These values:

- are separately authoritative;
- reconcile to package-level upgrade totals;
- preserve the financial explanation of the upgrade;
- and may later support component-level validation.

This example provides enough evidence to promote **Upgrade Component Delta** from a relationship concept to a formal Core Definition in `data-model.md`.

### 4. Explicit and derived upgrade values can coexist

Scenario 001 provides both:

- explicit approved upgrade deltas; and
- source/target financial values from which the deltas can be calculated.

The expected-state model should retain the authoritative explicit values while allowing deterministic reconciliation against the underlying offerings and component allocations.

The calculated value should be a validation of the mapping, not a replacement for the approved source value.

### 5. Zero delta is distinct from absence

Dining has no selling-price increase but does have a cost increase.

Therefore:

```text
Selling Delta = 0
```

must be representable as an explicit expected value.

It should not be omitted as though Dining does not participate in the upgrade mapping.

### 6. Upgrade Rule should not duplicate target entitlement configuration

The upgrade changes the guest from Anchor configuration to Horizon configuration, but the target entitlements are already modeled elsewhere.

The Upgrade Rule should capture the transition and its financial effects while referencing the existing source and target offerings.

### 7. The current model passes the upgrade case with one refinement

The existing `UpgradeRule` concept is appropriate.

The main refinement supported by this walkthrough is to add **Upgrade Component Delta** as a formal Core Definition and relationship:

```text
UpgradeRule 1 → many UpgradeComponentDeltas
```

---

## Proposed Core Definition Addition

The following definition can be added to `data-model.md` after **Upgrade Rule**.

```markdown
### Upgrade Component Delta

An **Upgrade Component Delta** represents the approved financial change associated with an individual Package Component when moving from the source Package Offering to the target Package Offering defined by an Upgrade Rule.

An Upgrade Component Delta may contain expected values such as:

- selling-price delta,
- cost delta,
- currency,
- measurement basis, such as per day,
- and other component-level financial changes required for assurance.

An Upgrade Rule may contain one or more Upgrade Component Deltas.

A zero-valued delta is retained when the source explicitly establishes that a component participates in the upgrade mapping without a change to that particular financial value.
```

---

## Reusable Walkthrough Pattern Confirmation

The upgrade case requires a related but distinct modeling path from the entitlement examples:

```text
1. Identify the source Package Offering.
2. Identify the target Package Offering.
3. Preserve source acquisition and target upgrade channel context.
4. Identify the approved Upgrade Rule.
5. Preserve the explicit package-level selling and cost deltas.
6. Identify component-level Upgrade Component Deltas.
7. Reconcile package-level deltas to source and target offering values.
8. Reconcile component delta totals to the package-level Upgrade Rule.
9. Keep target entitlement configuration in the existing entitlement model.
10. Preserve Source References and unresolved system attribution.
```

This pattern can be applied to the other approved upgrade paths without manually redesigning the model.

---

## Next Step

The five worked examples now exercise the major Scenario 001 modeling patterns:

1. Adult Beverage — guest-specific entitlement with financial allocation;
2. Minor Beverage — alternate entitlement sharing the same financial allocation;
3. Wi-Fi — entitlement shared across guest types;
4. Shore Excursion Benefit — per-voyage benefit with separate per-day financial allocation and voyage-length applicability support;
5. Upgrade — source/target offering context with package-level and component-level financial deltas.

The next step is to consolidate the findings into the Entity Relationships and Expected-State Modeling Pattern sections of `data-model.md`, then use the validated conceptual model to design the machine-readable baseline proposal schema.
