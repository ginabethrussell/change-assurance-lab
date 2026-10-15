# Worked Example 001 — Anchor Pre-Cruise Adult Beverage

## Purpose

This worked example tests the Change Assurance Lab conceptual data model against one representative vertical slice from the Scenario 001 Technology / Finance implementation mapping.

The goal is **not** to manually create the full expected-state baseline. The goal is to verify that the model can represent an authoritative source case without losing context, duplicating unrelated facts, or inventing unsupported values.

This example uses:

**Anchor → Pre-Cruise → Adult Beverage**

The same walkthrough pattern can later be tested against additional representative cases before the structured extraction contract is finalized.

---

## Source Artifacts

### Technology / Finance Implementation Mapping

- **Document ID:** `HC-IMP-MAP-001`
- **Title:** Halcyon Cruises Package Implementation Mapping
- **Version:** `1.0`
- **Status:** Approved for Configuration & UAT
- **Effective Date:** `1 May 2026`

Relevant source sections:

- Section 1 — Package Variants / Channel Setup
- Section 2A — Entitlement / System Mapping — Beverage & Wi-Fi
- Section 3 — Component Selling Price / Day Allocation
- Section 4 — Component Cost / Day Allocation
- Section 8 — Validation / Implementation Call-Outs

### Product Package Definition

The Product source remains authoritative for the business meaning of the Anchor package and its beverage benefit. This worked example focuses primarily on how the approved Technology / Finance values map into the conceptual expected-state model.

---

## Source Facts

The Technology / Finance source provides the following facts relevant to this example.

### Package Offering Facts

| Source Attribute | Source Value |
|---|---|
| Package variant | Anchor Pre-Cruise |
| Package code | `PKG-ANC-PC` |
| Channel code | `CH-PC` |
| Package selling price | `$60` per day |
| Description | Anchor purchased before voyage |

### Adult Beverage Implementation Facts

| Source Attribute | Source Value |
|---|---|
| Component | Beverage |
| Entitlement version | Anchor Adult |
| Entitlement code | `ENT-BEV-ANC-A` |
| Item ID | `21010` |
| Posting code | `POST-BEV-ANC` |
| Limit / scope | `10/day` |
| Maximum eligible menu price | `$15` |
| Guest | Adult |

### Beverage Component Financial Facts

For the Anchor Pre-Cruise package variant:

| Source Attribute | Source Value |
|---|---:|
| Beverage selling-price allocation | `$22` per day |
| Beverage cost allocation | `$12` per day |

The Technology / Finance source defines these allocations at the **package variant + component** level. It does not state that separate beverage allocations apply to the Adult and Zero Alcohol entitlement versions.

---

## Model Walkthrough

### 1. Package Definition

The stable business package is represented as a **Package Definition**.

```text
Package Definition
Name: Anchor
```

This entity represents the Anchor package itself and does not contain the pre-cruise-specific package code or selling price.

---

### 2. Package Offering

The pre-cruise configuration is represented as a **Package Offering** associated with the Anchor Package Definition.

```text
Package Offering
Package: Anchor
Offering: Anchor Pre-Cruise
Package Code: PKG-ANC-PC
Purchase Channel: CH-PC
Selling Price: $60/day
Effective Date: 1 May 2026
```

The Package Offering holds values that apply specifically to the sellable pre-cruise form of Anchor.

---

### 3. Package Component

The Anchor package includes a **Beverage** component.

```text
Package Component
Package: Anchor
Component: Beverage
```

The Package Component establishes package membership independently from the financial allocation or system-specific representation.

For this first example, the exact relationship between the general Beverage Package Component and guest-specific beverage entitlement definitions remains a point to validate when the Minor / Zero Alcohol example is modeled.

---

### 4. Entitlement Definition

The logical benefit being evaluated in this vertical slice is the adult beverage entitlement.

```text
Entitlement Definition
Name: Adult Beverage
Category: Beverage
Guest Classification: Adult
```

The Entitlement Definition answers:

> What business benefit is this?

It does not contain the package-channel financial allocation or application-specific codes.

---

### 5. Entitlement Instance

The Technology / Finance source identifies an approved Anchor-specific adult beverage configuration.

```text
Entitlement Instance
Entitlement: Adult Beverage
Package Context: Anchor
Entitlement Version: Anchor Adult
Limit: 10/day
Maximum Eligible Menu Price: $15
Effective Date: 1 May 2026
```

The Entitlement Instance answers:

> Which approved configured form of the logical entitlement applies?

At this stage, the instance retains the behavioral configuration supported by the source.

---

### 6. Component Allocation

The Anchor Pre-Cruise Beverage financial allocation is represented separately from the Entitlement Instance.

```text
Component Allocation
Package Offering: Anchor Pre-Cruise
Package Component: Beverage
Selling-Price Allocation: $22/day
Cost Allocation: $12/day
```

This separation is important because the source defines these values at the Package Offering + Beverage Component level rather than at the Adult Beverage entitlement level.

The same financial allocation may therefore support more than one guest-specific beverage entitlement unless a source explicitly establishes different allocations.

---

### 7. System Definition

The conceptual model includes a **System Definition** so that different applications can have different expected representations of the same approved entitlement or financial activity.

However, `HC-IMP-MAP-001` does **not** name a specific application for the entitlement code, item ID, and posting code in Section 2A.

Therefore this worked example must not invent a system name.

```text
System Definition
Status: Unresolved from current source
```

This is a useful modeling result: a later structured extraction must either:

1. receive an authoritative system attribution from another source, or
2. preserve these implementation values as system-level mappings whose target system is not yet specified.

---

### 8. System Expectation

The source provides implementation values that are candidates for a **System Expectation**:

```text
Entitlement Code: ENT-BEV-ANC-A
Item ID: 21010
Posting Code: POST-BEV-ANC
```

The values are authoritative implementation values, but the current source does not identify the application in which each value should be observed.

Until the system attribution is resolved, the expected-state process should preserve the values and their provenance without inventing an application association.

---

### 9. Applicability Scope

The example establishes several applicability conditions directly from the source:

```text
Package: Anchor
Purchase Channel: Pre-Cruise
Guest Type: Adult
Effective From: 1 May 2026
```

Other applicability dimensions supported by the conceptual model are **not populated unless the source establishes them**.

For example:

```text
Ship Class: Not specified
Specific Ship: Not specified
Currency: Not explicitly specified
Target System: Not specified
```

The source displays monetary values using `$`, but the worked example does not infer an ISO currency code that the source does not explicitly state.

---

### 10. Source References

Each material assertion should retain provenance to the relevant Technology / Finance source section.

Conceptually:

```text
Package Offering
  → HC-IMP-MAP-001, Section 1

Entitlement Instance
  → HC-IMP-MAP-001, Section 2A

Component Allocation — Selling Price
  → HC-IMP-MAP-001, Section 3

Component Allocation — Cost
  → HC-IMP-MAP-001, Section 4

System Mapping Values
  → HC-IMP-MAP-001, Section 2A
```

The exact machine-readable Source Reference format will be defined later in the structured-output contract.

---

## Relationship View

```text
Package Definition
Anchor
    │
    └── Package Offering
        Anchor Pre-Cruise
        PKG-ANC-PC / CH-PC / $60 per day
             │
             └── Package Component
                 Beverage
                    │
                    ├── Component Allocation
                    │   $22 selling allocation / day
                    │   $12 cost allocation / day
                    │
                    └── Entitlement Definition
                        Adult Beverage
                             │
                             └── Entitlement Instance
                                 Anchor Adult
                                 10/day
                                 $15 max menu price
                                      │
                                      └── System Expectation candidate
                                          ENT-BEV-ANC-A
                                          Item 21010
                                          POST-BEV-ANC
                                          Target system unresolved
```

---

## Model Findings

This walkthrough supports several current modeling decisions.

### 1. Package Definition and Package Offering should remain separate

The Anchor package is stable, while the pre-cruise package code, channel, and selling price belong to a specific sellable offering.

### 2. Component Allocation should remain separate from Entitlement Instance

The source defines Beverage selling-price and cost allocations by package variant, not by adult/minor entitlement version.

For Anchor Pre-Cruise:

```text
Beverage selling allocation = $22/day
Beverage cost allocation    = $12/day
```

These values should therefore not be duplicated onto the Adult Beverage entitlement unless a source establishes that they are guest-specific.

### 3. Guest-specific technical entitlement variants must remain distinguishable

The Technology / Finance source defines a distinct Anchor Adult beverage implementation. The Minor / Zero Alcohol example should be tested next to determine whether Adult Beverage and Zero Alcohol Beverage are best represented as separate Entitlement Definitions, Entitlement Instances, or another variant relationship.

### 4. System attribution cannot be invented

The implementation source provides entitlement, item, and posting codes but does not name a target application.

The data model must support this information without falsely assigning it to a specific system.

### 5. Currency cannot be inferred solely from the `$` symbol

The model supports currency as an applicability and financial dimension, but the current source does not explicitly identify an ISO currency.

The structured extraction should preserve this as an unresolved or unspecified attribute unless another authoritative source supplies it.

---

## Reusable Walkthrough Pattern

For each representative source case, apply the following pattern:

```text
1. Identify the stable business concept.
2. Identify the applicable Package Offering.
3. Identify the included Package Component.
4. Identify the logical Entitlement Definition.
5. Identify the configured Entitlement Instance.
6. Separate financial values into Component Allocation.
7. Separate application-specific observable values into System Expectation.
8. Identify all applicability conditions explicitly supported by the source.
9. Preserve Source References for material expected values.
10. Flag missing, ambiguous, or unsupported dimensions instead of inferring them.
```

This pattern should be tested against additional representative cases before it becomes the basis for the machine-readable extraction contract.

---

## Next Representative Case

The next useful walkthrough is:

**Anchor → Pre-Cruise → Zero Alcohol Beverage (Minor)**

That case will test whether the current relationship between Package Component, Entitlement Definition, and Entitlement Instance correctly represents guest-type substitution without duplicating shared financial allocations.
