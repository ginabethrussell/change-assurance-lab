# Worked Example 003 — Anchor Pre-Cruise Wi-Fi

## Purpose

This worked example tests the Change Assurance Lab conceptual data model against a representative entitlement that is **shared across guest classifications**.

The goal is to confirm that the model does not create unnecessary Adult and Minor entitlement definitions when the approved source establishes one common entitlement for all guest classifications.

This example uses:

**Anchor → Pre-Cruise → Wi-Fi**

The example tests whether the current model can represent:

- one Package Component,
- one shared Entitlement Definition,
- one configured Entitlement Instance,
- one financial Component Allocation,
- one technical System Expectation,
- and guest applicability that includes all guests.

---

## Source Artifacts

### Product Package Definition

- **Document ID:** `HC-PROD-PKG-001`
- **Title:** Halcyon Cruises Package Program Definition
- **Version:** `1.0`
- **Status:** Leadership Approved

Relevant business rule:

The Anchor package includes Wi-Fi for **one device per eligible guest**.

The Wi-Fi benefit does not vary by guest classification in the Product definition.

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

---

## Source Facts

### Package Offering Facts

| Source Attribute      | Source Value                   |
| --------------------- | ------------------------------ |
| Package variant       | Anchor Pre-Cruise              |
| Package code          | `PKG-ANC-PC`                   |
| Channel code          | `CH-PC`                        |
| Package selling price | `$60` per day                  |
| Description           | Anchor purchased before voyage |

### Wi-Fi Implementation Facts

| Source Attribute    | Source Value    |
| ------------------- | --------------- |
| Component           | Wi-Fi           |
| Entitlement version | Anchor Standard |
| Entitlement code    | `ENT-WIFI-ANC`  |
| Item ID             | `31010`         |
| Posting code        | `POST-WIFI-ANC` |
| Usage rule          | `1 device`      |
| Guest               | All             |

### Wi-Fi Component Financial Facts

For the Anchor Pre-Cruise package variant:

| Source Attribute               |  Source Value |
| ------------------------------ | ------------: |
| Wi-Fi selling-price allocation | `$18` per day |
| Wi-Fi cost allocation          |  `$7` per day |

The Technology / Finance source defines these financial values at the **Package Offering + Wi-Fi Component** level.

---

## Model Walkthrough

### 1. Package Definition

The stable business package remains the existing **Anchor** Package Definition.

```text
Package Definition
Name: Anchor
```

No guest-specific Package Definition is required.

---

### 2. Package Offering

The applicable commercial configuration remains the existing **Anchor Pre-Cruise** Package Offering.

```text
Package Offering
Package: Anchor
Offering: Anchor Pre-Cruise
Package Code: PKG-ANC-PC
Purchase Channel: Pre-cruise
Channel Code: CH-PC
Selling Price: $60/day
Effective Date: 1 May 2026
```

The Package Offering is the same regardless of whether the guest is classified as Adult or Minor.

---

### 3. Package Component

The relevant Package Component is **Wi-Fi**.

```text
Package Component
Package: Anchor
Component: Wi-Fi
```

Unlike Beverage, the Wi-Fi component does not require separate guest-specific entitlement paths.

Conceptually:

```text
Wi-Fi Package Component
        └── Anchor Wi-Fi
            Applies to All guest classifications
```

---

### 4. Entitlement Definition

The logical business benefit is represented once.

```text
Entitlement Definition
Name: Wi-Fi
Category: Connectivity
```

The Entitlement Definition answers:

> What business benefit is this?

Because the approved source does not define a different Wi-Fi benefit for Adult and Minor guests, separate guest-specific Entitlement Definitions would introduce unnecessary duplication.

---

### 5. Entitlement Instance

The approved Anchor-specific Wi-Fi configuration is represented as one Entitlement Instance.

```text
Entitlement Instance
Entitlement: Wi-Fi
Package Component: Anchor Wi-Fi
Entitlement Version: Anchor Standard
Device Limit: 1
Guest Classification: All
Effective Date: 1 May 2026
```

The Entitlement Instance answers:

> Which approved configured form of the Wi-Fi entitlement applies?

The same instance may apply to all guests when no source rule requires a guest-specific variation.

---

### 6. Component Allocation

The Anchor Pre-Cruise Wi-Fi financial allocation is represented once.

```text
Component Allocation
Package Offering: Anchor Pre-Cruise
Package Component: Wi-Fi
Selling-Price Allocation: $18/day
Cost Allocation: $7/day
```

No Adult or Minor duplicate allocation is required.

---

### 7. System Definition

As in the previous worked examples, `HC-IMP-MAP-001` provides technical implementation identifiers but does not explicitly identify the application in which those values should be observed.

Therefore:

```text
System Definition
Status: Unresolved from current source
```

No system name is inferred.

---

### 8. System Expectation

The source provides one technical implementation mapping for Anchor Wi-Fi:

```text
Entitlement Code: ENT-WIFI-ANC
Item ID: 31010
Posting Code: POST-WIFI-ANC
```

Because the source identifies `Guest = All`, the same technical expectation applies to all guests.

The model should therefore represent one System Expectation rather than duplicating identical Adult and Minor mappings.

Until a source identifies the target application, these values remain authoritative implementation mappings with unresolved system attribution.

---

### 9. Applicability Scope

The Wi-Fi entitlement applies under the following explicitly supported conditions:

```text
Package Component: Anchor Wi-Fi
Guest Classification: All
Effective From: 1 May 2026
Commercial / Allocation Context
Package Offering: Anchor Pre-Cruise
Purchase Channel: Pre-Cruise
```

Other applicability dimensions remain unspecified unless supported by an authoritative source:

```text
Ship Class: Not specified
Specific Ship: Not specified
Currency: Not explicitly specified
Target System: Not specified
```

---

### 10. Source References

Material assertions retain provenance to the relevant source sections.

Conceptually:

```text
Anchor Wi-Fi business benefit
  → HC-PROD-PKG-001, Anchor Wi-Fi benefit

One-device rule
  → HC-PROD-PKG-001, Anchor Wi-Fi benefit
  → HC-IMP-MAP-001, Section 2A

Package Offering
  → HC-IMP-MAP-001, Section 1

Wi-Fi implementation identifiers
  → HC-IMP-MAP-001, Section 2A

Component Allocation — Selling Price
  → HC-IMP-MAP-001, Section 3

Component Allocation — Cost
  → HC-IMP-MAP-001, Section 4
```

The machine-readable Source Reference structure is defined by baseline-proposal.schema.json.

---

## Relationship View

```text
Package Definition
Anchor
    │
    ├── Package Offering
    │   Anchor Pre-Cruise
    │   PKG-ANC-PC / CH-PC / $60 per day
    │       │
    │       └── Component Allocation
    │           Wi-Fi
    │           $18 selling allocation / day
    │           $7 cost allocation / day
    │
    └── Package Component
        Wi-Fi
            │
            └── Entitlement Definition
                Wi-Fi
                    │
                    └── Entitlement Instance
                        Anchor Standard
                        1 device
                        Guest Classification: All
                            │
                            └── System Expectation candidate
                                ENT-WIFI-ANC
                                Item 31010
                                POST-WIFI-ANC
                                Target system unresolved
```

---

## Comparison with Beverage Examples

| Model Element                  | Standard Beverage          | Zero Alcohol Beverage (Minor) | Wi-Fi                   |
| ------------------------------ | -------------------------- | ----------------------------- | ----------------------- |
| Package Definition             | Anchor                     | Anchor                        | Anchor                  |
| Package Offering               | Anchor Pre-Cruise          | Anchor Pre-Cruise             | Anchor Pre-Cruise       |
| Package Component              | Beverage                   | Beverage                      | Wi-Fi                   |
| Entitlement Definition         | Standard Beverage          | Zero Alcohol Beverage         | Wi-Fi                   |
| Guest applicability            | Adult                      | Minor                         | All                     |
| Separate entitlement required? | Yes                        | Yes                           | No guest-specific split |
| Selling allocation             | Shared Beverage allocation | Shared Beverage allocation    | $18/day                 |
| Cost allocation                | Shared Beverage allocation | Shared Beverage allocation    | $7/day                  |
| Entitlement code               | Adult-specific             | Minor-specific                | Shared                  |
| Item ID                        | Adult-specific             | Minor-specific                | Shared                  |
| Posting code                   | Shared within Beverage     | Shared within Beverage        | `POST-WIFI-ANC`         |

This comparison demonstrates that the model should create separate entitlement paths only when the source establishes a meaningful difference.

---

## Model Findings

### 1. Guest classification should not automatically create separate entitlement entities

The model supports guest classification as an applicability dimension, but guest classification alone does not require separate Entitlement Definitions or Entitlement Instances.

Where the source states that the same benefit applies to all guest classifications, one shared entitlement representation is sufficient.

### 2. Applicability can explicitly represent `All`

The Wi-Fi example confirms that applicability should support a shared guest scope rather than requiring duplicated Adult and Minor records.

Conceptually:

```json
"guestClassifications": ["all"]
```

### 3. One Package Component can resolve to one shared entitlement

The Wi-Fi component provides the simpler relationship:

```text
Wi-Fi Package Component
        └── Wi-Fi Entitlement
```

This contrasts with Beverage:

```text
Beverage Package Component
        ├── Standard Beverage
        └── Zero Alcohol Beverage
```

The model therefore supports both one-to-one and one-to-many Package Component to Entitlement Definition relationships.

### 4. Financial allocation remains independent from guest classification

The `$18/day` selling-price allocation and `$7/day` cost allocation belong to the Anchor Pre-Cruise Wi-Fi component.

No guest-specific duplication is required.

### 5. Technical mappings should also avoid unnecessary duplication

Because the same Wi-Fi entitlement code, item ID, and posting code apply to all guest classifications, the System Expectation should be represented once unless another applicability dimension requires a distinct mapping.

### 6. The current model passes this representative case

No new core entity is required for the Wi-Fi example.

The case confirms that the model can represent both:

- guest-specific entitlement branching when required; and
- shared entitlement behavior when no branching is required.

---

## Reusable Walkthrough Pattern Confirmation

This example continues to support the established modeling pattern:

```text
1. Identify the stable Package Definition.
2. Resolve the applicable Package Offering.
3. Identify the Package Component.
4. Determine whether context requires one or multiple Entitlement Definitions.
5. Resolve the applicable Entitlement Instance.
6. Resolve the Component Allocation.
7. Resolve the application-specific System Expectation.
8. Preserve only applicability dimensions supported by the source.
9. Retain Source References.
10. Avoid duplicating records when the source establishes shared behavior.
```

The Wi-Fi case demonstrates that the pattern is flexible enough to represent both conditional entitlement substitution and shared entitlements without changing the core model.

---

## Next Representative Case

A useful next walkthrough is:

**Horizon → Pre-Cruise → Shore Excursion Benefit**

That case can test a component whose benefit behavior and allocation basis differ from the per-day Beverage and Wi-Fi patterns.
