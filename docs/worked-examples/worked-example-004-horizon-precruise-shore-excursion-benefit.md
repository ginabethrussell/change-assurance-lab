# Worked Example 004 — Horizon Pre-Cruise Shore Excursion Benefit

## Purpose

This worked example tests the Change Assurance Lab conceptual data model against an entitlement whose **guest-facing benefit is per voyage**, while its package financial allocation is expressed **per day**.

The example also tests whether the model can support a future or real-world rule in which the Shore Excursion Benefit amount varies by voyage length without changing the underlying entitlement definition.

This example uses:

**Horizon → Pre-Cruise → Shore Excursion Benefit**

The Scenario 001 synthetic source defines one fixed Shore Excursion Credit of `$100` per eligible guest per voyage. The worked example does **not** invent voyage-length thresholds that are not present in the synthetic source. Instead, it identifies voyage length as an applicability dimension the model must be capable of supporting when an authoritative source defines such variation.

---

## Source Artifacts

### Product Package Definition

- **Document ID:** `HC-PROD-PKG-001`
- **Title:** Halcyon Cruises Package Program Definition
- **Version:** `1.0`
- **Status:** Leadership Approved
- **Effective Date:** `1 May 2026`

Relevant business rules:

- Anchor includes no shore excursion credit.
- Horizon includes a `$100` shore excursion credit per eligible guest per voyage.
- Dining and shore excursion benefits are per voyage rather than per day.

The Product source uses the term **Shore Excursion Credit**. Within the Change Assurance Lab data model, the broader logical entitlement is referred to as the **Shore Excursion Benefit**.

### Technology / Finance Implementation Mapping

- **Document ID:** `HC-IMP-MAP-001`
- **Title:** Halcyon Cruises Package Implementation Mapping
- **Version:** `1.0`
- **Status:** Approved for Configuration & UAT
- **Effective Date:** `1 May 2026`

Relevant source sections:

- Section 1 — Package Variants / Channel Setup
- Section 2B — Entitlement / System Mapping — Dining & Shore
- Section 3 — Component Selling Price / Day Allocation
- Section 4 — Component Cost / Day Allocation
- Section 8 — Validation / Implementation Call-Outs

---

## Source Facts

### Package Offering Facts

| Source Attribute | Source Value |
|---|---|
| Package variant | Horizon Pre-Cruise |
| Package code | `PKG-HOR-PC` |
| Channel code | `CH-PC` |
| Package selling price | `$90` per day |
| Description | Horizon purchased before voyage |

### Shore Excursion Benefit Implementation Facts

| Source Attribute | Source Value |
|---|---|
| Source component label | Shore |
| Source entitlement version | Horizon Shore Credit |
| Entitlement code | `ENT-SHX-HOR` |
| Item ID | `51010` |
| Posting code | `POST-SHX-HOR` |
| Benefit value / scope | `$100/voyage` |
| Guest | All |

### Shore Excursion Component Financial Facts

For the Horizon Pre-Cruise Package Offering:

| Source Attribute | Source Value |
|---|---:|
| Shore selling-price allocation | `$15` per day |
| Shore cost allocation | `$7` per day |

The Technology / Finance source explicitly distinguishes the `$100` guest entitlement from the `$15/day` package allocation.

The `$100` value describes the **guest-facing Shore Excursion Benefit per voyage**.

The `$15/day` and `$7/day` values describe the **package component financial allocation and cost** used for implementation and financial comparison.

---

## Model Walkthrough

### 1. Package Definition

The stable business package is the existing **Horizon** Package Definition.

```text
Package Definition
Name: Horizon
```

The Shore Excursion Benefit does not create a separate package definition.

---

### 2. Package Offering

The applicable sellable configuration is **Horizon Pre-Cruise**.

```text
Package Offering
Package: Horizon
Offering: Horizon Pre-Cruise
Package Code: PKG-HOR-PC
Purchase Channel: CH-PC
Selling Price: $90/day
Effective Date: 1 May 2026
```

This offering establishes the commercial context for the component financial allocations.

---

### 3. Package Component

The Horizon package includes a **Shore Excursion** component.

```text
Package Component
Package: Horizon
Component: Shore Excursion
```

The Package Component establishes that the Shore Excursion Benefit is included in the Horizon package.

Anchor does not include this component as an entitled benefit in Scenario 001.

---

### 4. Entitlement Definition

The logical benefit is represented as the **Shore Excursion Benefit**.

```text
Entitlement Definition
Name: Shore Excursion Benefit
Category: Shore Excursion
Guest Classification: All
```

The Entitlement Definition answers:

> What business benefit is this?

The source-specific phrase **Shore Excursion Credit** describes the form of the benefit in Scenario 001. The model-level term **Shore Excursion Benefit** allows the logical entitlement to remain stable if future configurations vary in value or implementation.

---

### 5. Entitlement Instance

Scenario 001 defines one approved Horizon Shore Excursion Benefit configuration.

```text
Entitlement Instance
Entitlement: Shore Excursion Benefit
Package Context: Horizon
Entitlement Version: Horizon Shore Credit
Benefit Amount: $100
Benefit Basis: Per Voyage
Guest Type: All
Effective Date: 1 May 2026
```

The Entitlement Instance answers:

> Which approved configured form of the Shore Excursion Benefit applies?

The `$100` amount belongs to the guest entitlement instance because it defines the amount of benefit available to the guest per voyage.

It should not be confused with the package's per-day financial allocation.

---

### 6. Component Allocation

The Horizon Pre-Cruise Shore Excursion financial allocation is represented separately.

```text
Component Allocation
Package Offering: Horizon Pre-Cruise
Package Component: Shore Excursion
Selling-Price Allocation: $15/day
Cost Allocation: $7/day
```

This separation is required because the two sets of values have different meanings and different measurement bases:

```text
Guest-facing entitlement
$100 per voyage

versus

Package financial allocation
$15 selling allocation per day
$7 cost allocation per day
```

The model must preserve both without attempting to treat one as a direct substitute for the other.

---

### 7. System Definition

As in the prior worked examples, `HC-IMP-MAP-001` provides implementation identifiers but does not explicitly identify the application in which those identifiers should be observed.

Therefore:

```text
System Definition
Status: Unresolved from current source
```

No application name is inferred.

---

### 8. System Expectation

The Technology / Finance source defines the following implementation values:

```text
Entitlement Code: ENT-SHX-HOR
Item ID: 51010
Posting Code: POST-SHX-HOR
Expected Benefit Scope: $100/voyage
```

These values form the technical representation of the Horizon Shore Excursion Benefit.

Until an authoritative source identifies the target application, the values remain implementation mappings with unresolved system attribution.

---

### 9. Applicability Scope

Scenario 001 explicitly supports the following applicability conditions:

```text
Package: Horizon
Purchase Channel: Pre-Cruise
Guest Type: All
Effective From: 1 May 2026
```

The synthetic source does **not** define different Shore Excursion Benefit values by voyage length.

Therefore the current Scenario 001 instance does not populate a voyage-length restriction:

```text
Voyage Length: No restriction defined in Scenario 001
```

Other unsupported dimensions also remain unresolved:

```text
Ship Class: Not specified
Specific Ship: Not specified
Currency: Not explicitly specified
Target System: Not specified
```

---

## Voyage-Length Applicability Pattern

The broader assurance use case requires the model to support Shore Excursion Benefit values that may differ based on voyage length.

This does not require a new Entitlement Definition.

Instead, one logical Shore Excursion Benefit may have multiple Entitlement Instances distinguished by applicability.

Conceptually:

```text
Entitlement Definition
Shore Excursion Benefit
        │
        ├── Entitlement Instance A
        │   Voyage Length: short-duration range
        │   Benefit Amount: source-defined value
        │
        ├── Entitlement Instance B
        │   Voyage Length: medium-duration range
        │   Benefit Amount: source-defined value
        │
        └── Entitlement Instance C
            Voyage Length: long-duration range
            Benefit Amount: source-defined value
```

The exact voyage-length bands and amounts must come from an authoritative source. They must not be inferred by Assurance or AI.

This finding means **voyage length or duration should be supported as an Applicability Scope dimension**, even though Scenario 001 currently has only one fixed synthetic amount.

---

### 10. Source References

Material assertions retain provenance to the source that establishes each value.

Conceptually:

```text
Horizon includes Shore Excursion Credit
  → HC-PROD-PKG-001, Horizon package benefits

$100 per eligible guest per voyage
  → HC-PROD-PKG-001, Horizon Shore Excursion Credit
  → HC-IMP-MAP-001, Section 2B

Package Offering
  → HC-IMP-MAP-001, Section 1

Implementation identifiers
  → HC-IMP-MAP-001, Section 2B

Component Allocation — Selling Price
  → HC-IMP-MAP-001, Section 3

Component Allocation — Cost
  → HC-IMP-MAP-001, Section 4
```

The machine-readable Source Reference structure will be defined later in the structured-output contract.

---

## Relationship View

```text
Package Definition
Horizon
    │
    └── Package Offering
        Horizon Pre-Cruise
        PKG-HOR-PC / CH-PC / $90 per day
             │
             └── Package Component
                 Shore Excursion
                    │
                    ├── Component Allocation
                    │   $15 selling allocation / day
                    │   $7 cost allocation / day
                    │
                    └── Entitlement Definition
                        Shore Excursion Benefit
                        Guest: All
                             │
                             └── Entitlement Instance
                                 Horizon Shore Credit
                                 $100 per voyage
                                      │
                                      └── System Expectation candidate
                                          ENT-SHX-HOR
                                          Item 51010
                                          POST-SHX-HOR
                                          Target system unresolved
```

---

## Comparison of Benefit Value and Component Allocation

| Expected-State Concept | Value | Basis | Meaning |
|---|---:|---|---|
| Shore Excursion Benefit | `$100` | Per voyage | Guest-facing available credit |
| Shore selling-price allocation | `$15` | Per day | Package financial allocation |
| Shore cost allocation | `$7` | Per day | Package component cost |

This example demonstrates why the model must retain both the **amount** and its **basis / period**.

A value of `$100/voyage` and a value of `$15/day` cannot be compared or substituted without understanding what each represents.

---

## Model Findings

### 1. Benefit value and financial allocation are different expected-state facts

The guest receives a `$100` Shore Excursion Benefit per voyage.

The Horizon Pre-Cruise package separately assigns `$15/day` of selling-price allocation and `$7/day` of cost to the Shore Excursion component.

These values belong at different layers of the model.

### 2. Measurement basis must be explicit

The model must distinguish values expressed:

- per day,
- per voyage,
- or potentially by another approved basis.

The numeric amount alone is insufficient.

### 3. Voyage length belongs in Applicability Scope

A Shore Excursion Benefit can remain one stable Entitlement Definition even when the approved benefit amount varies with voyage length.

Different voyage-duration bands should resolve to different Entitlement Instances or rules rather than create separate logical benefit definitions.

### 4. Scenario 001 should not invent voyage-length tiers

The current Halcyon Cruises source defines one fixed `$100/voyage` amount.

The baseline should preserve that approved value exactly.

Voyage-length-dependent values should only be populated when a future synthetic or authoritative source explicitly defines the thresholds and amounts.

### 5. Package absence is also meaningful expected state

Anchor does not include a Shore Excursion Benefit in Scenario 001.

The expected-state model must ultimately be capable of distinguishing:

```text
No entitlement expected
```

from:

```text
Entitlement expected with a zero value
```

Those states may produce different assurance outcomes.

### 6. The current model largely passes this representative case

No new core entity is required.

The example does identify two model requirements that should be explicit:

1. **Applicability Scope must support voyage length or duration.**
2. **Financial and entitlement values must preserve their measurement basis**, such as per day or per voyage.

---

## Reusable Walkthrough Pattern Confirmation

This example continues to support the established modeling pattern:

```text
1. Identify the stable Package Definition.
2. Resolve the Package Offering.
3. Identify the Package Component.
4. Resolve the logical Entitlement Definition.
5. Resolve the applicable Entitlement Instance.
6. Keep guest-facing benefit values separate from Component Allocations.
7. Preserve the basis or period of each numeric value.
8. Resolve the System Expectation.
9. Apply only source-supported Applicability Scope dimensions.
10. Preserve Source References and flag unsupported variation rather than infer it.
```

---

## Next Representative Case

The next useful walkthrough is:

**Anchor Pre-Cruise → Horizon Pre-Cruise Upgrade**

That case can test:

- source and target Package Offerings,
- Upgrade Rule relationships,
- package-level price differential,
- component-level selling-price and cost deltas,
- and preservation of acquisition and upgrade channel context.
