# Worked Example 002 — Anchor Pre-Cruise Minor Beverage

## Purpose

This worked example tests the Change Assurance Lab conceptual data model against a second representative vertical slice from the Scenario 001 source artifacts.

The goal is to confirm that the model can represent a guest-specific entitlement that:

- uses different technical identifiers from the adult entitlement,
- preserves the same package-tier quantity and price limits,
- shares the same Beverage component financial allocation,
- and applies only to a minor guest classification.

This example uses:

**Anchor → Pre-Cruise → Minor / Zero Alcohol Beverage**

The example also tests the relationship that one Package Component may be associated with more than one Entitlement Definition when different guest populations receive different forms of the same package benefit.

---

## Source Artifacts

### Product Package Definition

- **Document ID:** `HC-PROD-PKG-001`
- **Title:** Halcyon Cruises Package Program Definition
- **Version:** `1.0`
- **Status:** Leadership Approved

Relevant business rule:

A guest identified by the source booking/customer record as a minor receives the corresponding **Zero Alcohol** beverage entitlement rather than the adult beverage entitlement.

For the Anchor package, the Zero Alcohol entitlement preserves the Anchor beverage limits:

- up to 10 eligible beverages per guest per day;
- up to a $15 menu price per eligible beverage;
- eligible beverage set restricted to non-alcoholic items.

The Product source does not define the technical age-calculation logic. It consumes the guest classification supplied by the source observation.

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

| Source Attribute | Source Value |
|---|---|
| Package variant | Anchor Pre-Cruise |
| Package code | `PKG-ANC-PC` |
| Channel code | `CH-PC` |
| Package selling price | `$60` per day |
| Description | Anchor purchased before voyage |

### Minor Beverage Implementation Facts

| Source Attribute | Source Value |
|---|---|
| Component | Beverage |
| Entitlement version | Anchor Zero Alcohol |
| Entitlement code | `ENT-BEV-ANC-ZA` |
| Item ID | `21011` |
| Posting code | `POST-BEV-ANC` |
| Limit / scope | `10/day` |
| Maximum eligible menu price | `$15` |
| Guest | Minor |

### Beverage Component Financial Facts

For the Anchor Pre-Cruise package variant:

| Source Attribute | Source Value |
|---|---:|
| Beverage selling-price allocation | `$22` per day |
| Beverage cost allocation | `$12` per day |

The Technology / Finance source defines these financial values at the **Package Offering + Beverage Component** level. It does not define separate Adult and Zero Alcohol Beverage allocations.

---

## Model Walkthrough

### 1. Package Definition

The stable business package remains the existing **Anchor** Package Definition.

```text
Package Definition
Name: Anchor
```

No new Package Definition is created for a minor guest.

---

### 2. Package Offering

The applicable commercial configuration remains the existing **Anchor Pre-Cruise** Package Offering.

```text
Package Offering
Package: Anchor
Offering: Anchor Pre-Cruise
Package Code: PKG-ANC-PC
Purchase Channel: CH-PC
Selling Price: $60/day
Effective Date: 1 May 2026
```

The guest classification does not create a separate Package Offering because the source identifies the same Anchor Pre-Cruise package variant for both adult and minor guests.

---

### 3. Package Component

The relevant Package Component remains **Beverage**.

```text
Package Component
Package: Anchor
Component: Beverage
```

The Beverage Package Component is shared by the adult and minor entitlement paths.

Conceptually:

```text
Beverage Package Component
        ├── Adult Beverage
        └── Minor / Zero Alcohol Beverage
```

This confirms that a Package Component may be associated with more than one Entitlement Definition when applicability conditions determine which entitlement is delivered.

---

### 4. Entitlement Definition

The minor guest receives a logically distinct beverage entitlement.

```text
Entitlement Definition
Name: Zero Alcohol Beverage
Category: Beverage
Guest Classification: Minor
```

The Product source establishes that the minor entitlement is not simply the adult entitlement with a different technical code. It restricts the eligible beverage set to non-alcoholic items.

The Entitlement Definition therefore remains separately identifiable from Adult Beverage even though both Anchor variants share the same quantity and menu-price limits.

---

### 5. Entitlement Instance

The Technology / Finance source identifies the approved Anchor-specific Zero Alcohol configuration.

```text
Entitlement Instance
Entitlement: Zero Alcohol Beverage
Package Context: Anchor
Entitlement Version: Anchor Zero Alcohol
Limit: 10/day
Maximum Eligible Menu Price: $15
Guest Type: Minor
Effective Date: 1 May 2026
```

The Entitlement Instance answers:

> Which approved configured form of the minor beverage entitlement applies?

The instance carries the same Anchor quantity and price restrictions as the adult entitlement because those values are explicitly supported by the source.

---

### 6. Component Allocation

No new Minor Beverage financial allocation is created.

The existing Anchor Pre-Cruise Beverage Component Allocation applies:

```text
Component Allocation
Package Offering: Anchor Pre-Cruise
Package Component: Beverage
Selling-Price Allocation: $22/day
Cost Allocation: $12/day
```

This is intentionally the **same allocation used by the Adult Beverage path**.

The model therefore represents the relationship as:

```text
                 Anchor Pre-Cruise
                        │
                        ↓
                 Beverage Component
                        │
             Component Allocation
                 $22 sell / $12 cost
                    /          \
                   /            \
          Adult Beverage    Zero Alcohol Beverage
```

The shared allocation should not be duplicated merely because the entitlement codes and item IDs differ by guest type.

---

### 7. System Definition

As in Worked Example 001, `HC-IMP-MAP-001` provides technical implementation identifiers but does not explicitly name the application in which those identifiers should be observed.

Therefore:

```text
System Definition
Status: Unresolved from current source
```

No target system is inferred.

---

### 8. System Expectation

The minor entitlement has its own technical representation:

```text
Entitlement Code: ENT-BEV-ANC-ZA
Item ID: 21011
Posting Code: POST-BEV-ANC
```

These values differ from the Anchor Adult implementation in the entitlement code and item ID, while the posting code remains shared.

This confirms that System Expectations must be capable of preserving both:

- attributes that differ between guest-specific entitlement variants; and
- attributes that remain common across those variants.

Until a source identifies the target application, these values remain authoritative implementation mappings with unresolved system attribution.

---

### 9. Applicability Scope

The minor entitlement is selected through guest applicability.

```text
Package: Anchor
Purchase Channel: Pre-Cruise
Guest Type: Minor
Effective From: 1 May 2026
```

The Product source establishes that the source booking/customer record supplies the guest classification. The model does not need to calculate whether a guest qualifies as a minor.

Other dimensions remain unspecified unless supported by an authoritative source:

```text
Ship Class: Not specified
Specific Ship: Not specified
Currency: Not explicitly specified
Target System: Not specified
```

---

### 10. Source References

Material assertions in this example have distinct business and implementation provenance.

Conceptually:

```text
Minor substitution business rule
  → HC-PROD-PKG-001, Beverage / Minor Guests rule

Anchor quantity and menu-price limits
  → HC-PROD-PKG-001, Anchor Beverage rule
  → HC-IMP-MAP-001, Section 2A

Package Offering
  → HC-IMP-MAP-001, Section 1

Zero Alcohol implementation identifiers
  → HC-IMP-MAP-001, Section 2A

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
                        Zero Alcohol Beverage
                        Guest: Minor
                             │
                             └── Entitlement Instance
                                 Anchor Zero Alcohol
                                 10/day
                                 $15 max menu price
                                      │
                                      └── System Expectation candidate
                                          ENT-BEV-ANC-ZA
                                          Item 21011
                                          POST-BEV-ANC
                                          Target system unresolved
```

---

## Comparison with Worked Example 001

| Model Element | Adult Beverage | Minor / Zero Alcohol Beverage |
|---|---|---|
| Package Definition | Anchor | Anchor |
| Package Offering | Anchor Pre-Cruise | Anchor Pre-Cruise |
| Package Component | Beverage | Beverage |
| Entitlement Definition | Adult Beverage | Zero Alcohol Beverage |
| Guest applicability | Adult | Minor |
| Quantity limit | 10/day | 10/day |
| Maximum menu price | $15 | $15 |
| Selling allocation | $22/day | Same shared Beverage allocation |
| Cost allocation | $12/day | Same shared Beverage allocation |
| Entitlement code | `ENT-BEV-ANC-A` | `ENT-BEV-ANC-ZA` |
| Item ID | `21010` | `21011` |
| Posting code | `POST-BEV-ANC` | `POST-BEV-ANC` |

This comparison demonstrates that **shared values do not require the two entitlement paths to be collapsed into one entity**, and different system identifiers do not require duplicate financial allocations.

---

## Model Findings

### 1. One Package Component may support multiple Entitlement Definitions

The Beverage component is fulfilled through different guest-specific entitlement definitions.

For Anchor:

```text
Beverage
  ├── Adult Beverage
  └── Zero Alcohol Beverage
```

Applicability determines which entitlement path is expected.

### 2. Guest type is a resolution dimension

Guest classification is required to select the correct beverage entitlement.

The model must preserve the distinction between Adult and Minor rather than treating `ENT-BEV-ANC-A` and `ENT-BEV-ANC-ZA` as interchangeable codes.

### 3. Behavioral values may be shared across distinct entitlement instances

The Adult and Zero Alcohol Anchor entitlements both use:

```text
10 eligible beverages/day
$15 maximum eligible menu price
```

The fact that these values match does not eliminate the need for separate entitlement identities because the eligible beverage set and technical mappings differ.

### 4. Component financial allocations remain shared

The `$22/day` selling-price allocation and `$12/day` cost allocation belong to the Anchor Pre-Cruise Beverage component.

They should not be duplicated as separate adult and minor allocations unless an authoritative source explicitly defines guest-specific financial values.

### 5. Technical mappings can be partly different and partly shared

The adult and minor entitlement paths have different entitlement codes and item IDs but share the same posting code.

The System Expectation model must therefore represent expected attributes individually rather than assume that an entire system mapping either matches or differs as a unit.

### 6. The current model passes this representative case

No new core entity is required for the Minor / Zero Alcohol case.

The example does, however, confirm the relationship rule that a Package Component may be associated with multiple Entitlement Definitions under different applicability conditions.

---

## Reusable Walkthrough Pattern Confirmation

This example follows the same pattern established by Worked Example 001:

```text
1. Identify the stable Package Definition.
2. Resolve the applicable Package Offering.
3. Identify the Package Component.
4. Resolve the applicable Entitlement Definition using guest/context rules.
5. Identify the configured Entitlement Instance.
6. Reuse or resolve the applicable Component Allocation.
7. Resolve the application-specific System Expectation.
8. Preserve explicit Applicability Scope.
9. Retain Source References.
10. Flag unsupported dimensions rather than inferring them.
```

The successful reuse of the pattern across the Adult and Minor Beverage cases provides initial evidence that the model is separating business identity, guest-specific configuration, financial allocation, and technical representation at appropriate levels.

---

## Next Representative Case

A useful next walkthrough is an entitlement that is **shared across guest types**, such as:

**Anchor → Pre-Cruise → Wi-Fi**

That case can test whether the model avoids unnecessary Adult/Minor duplication when guest classification does not affect the entitlement.
