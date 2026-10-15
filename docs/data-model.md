# Change Assurance Lab Data Model

## Purpose

The Change Assurance Lab data model defines how approved business and technology expectations are represented in a structured, machine-comparable form for assurance activities.

The model is designed to support the transformation of authoritative source artifacts into an approved expected state that can later be compared with observed system behavior.

The data model does not reproduce the layout of source documents. Instead, it identifies the underlying business concepts, configuration instances, applicability conditions, expected values, system-specific representations, and source references required to determine what a system **should** produce for a given assurance scenario.

Scenario 001 establishes the initial portion of this model using the synthetic Halcyon Cruises package and entitlement domain.

## Modeling Principles

### Separate business concepts from configured and system-specific representations

A business concept should have a stable identity even when its financial allocation, technical configuration, or application-specific representation varies.

For example, **Standard Beverage** represents a logical entitlement. The financial value assigned to that entitlement may vary by package offering or operating context, while the codes, posting structures, or other values used to represent the entitlement may vary by application.

These differences are modeled separately so that:

- the **Entitlement Definition** identifies the logical business benefit;
- the **Entitlement Instance** identifies the applicable configured form of that benefit;
- the **Component Allocation** identifies its approved financial allocation; and
- the **System Expectation** identifies how the entitlement or related financial activity should appear within a particular application.

This separation allows multiple applications to validate different representations of the same underlying approved expected state.

### Represent expected state in context

Expected values may depend on one or more applicability dimensions, including:

- package
- purchase channel
- guest classification
- voyage length
- ship class
- specific ship
- currency
- effective period
- transaction type
- source package or offering
- target package or offering
- target system

A rule or configuration should specify only the dimensions that affect its applicability. The model should not require creation of every theoretical combination of dimensions.

### Preserve source provenance

Structured expected-state values must remain traceable to the authoritative source artifacts from which they were derived.

Source provenance identifies where an expected value or rule originated and provides the evidence trail supporting its inclusion in the approved expected state.

AI-assisted extraction may interpret and structure source information, but AI output is not itself an authoritative source.

### Separate proposed interpretation from approved expected state

Information extracted from source artifacts is initially treated as a proposed interpretation.

The assurance lifecycle distinguishes between:

1. authoritative source information,
2. AI-assisted extraction and interpretation,
3. human review and disposition, and
4. approved expected state.

Only reviewed and approved information becomes part of an authoritative expected-state version.

### Support deterministic expected-state resolution

The model should allow an assurance process to determine the expected configuration for a specific operating context.

For example, given a package, entitlement, guest classification, ship or ship class, currency, purchase channel, effective date, and target system, the expected-state model should be able to identify the applicable business configuration, financial allocation, and system-specific expected representation.

The model should avoid ambiguous overlapping rules. Where exceptions or multiple applicable configurations are possible, resolution and precedence rules must produce a deterministic result.

### Model the assurance meaning, not the source-document structure

Source artifacts may organize information for human readability and may repeat the same business concept across multiple tables, rows, or sections.

The assurance model should normalize those representations into reusable concepts and context-specific instances rather than reproducing the source structure directly.

---

## Core Definitions

### Expected State

The **Expected State** is the approved, structured representation of what system behavior, configuration, financial treatment, or technical mapping should be present under defined conditions.

Expected state provides the reference against which observed system behavior can later be validated.

### Expected State Version

An **Expected State Version** is a versioned and human-approved collection of expected-state definitions, instances, rules, financial allocations, and system-specific expectations.

A new version may be created when approved source information changes.

### Package Definition

A **Package Definition** represents the stable business identity of a package.

For Scenario 001, examples include the synthetic **Anchor** and **Horizon** packages.

The package definition describes what the package represents rather than every commercial or technical configuration under which it may be sold.

### Package Offering

A **Package Offering** represents a configured or sellable form of a package under defined commercial conditions.

An offering may vary by factors such as purchase channel, currency, selling price, package code, ship applicability, or effective period.

A single Package Definition may therefore have multiple Package Offerings.

### Entitlement Definition

An **Entitlement Definition** represents the stable business identity of a benefit or component provided through a package.

Examples may include:

- Standard Beverage
- Zero Alcohol Beverage
- Wi-Fi
- Dining
- Shore Excursion Benefit

The entitlement definition describes **what the benefit is**, independent of differences in its financial or technical implementation.

### Entitlement Instance

An **Entitlement Instance** represents an approved configured form of an Entitlement Definition for a Package Component under defined applicability conditions.

An Entitlement Instance establishes which configuration of a logical entitlement applies for a particular operating context.

Multiple Entitlement Instances may refer to the same Entitlement Definition when the approved configuration differs by package component, guest classification, ship class, ship, currency, effective period, or another source-supported applicability dimension.

Purchase channel should distinguish Entitlement Instances only when an authoritative source establishes channel-specific entitlement behavior. A separate Entitlement Instance should not be created solely because the associated Package Definition has multiple Package Offerings.

Guest-facing expected values associated with the entitlement, such as quantity limits, eligible item limits, device counts, or benefit amounts, are represented through the Entitlement Instance.

Financial values associated with the package offering are represented through Component Allocations, while application-specific expected values are represented through System Expectations.

### Package Component

A **Package Component** represents a component category within a Package Definition.

It establishes whether that component is included or excluded from the package and identifies the Entitlement Definitions through which an included component may be fulfilled.

A Package Definition may contain multiple Package Components. A Package Component may be associated with one or more Entitlement Definitions when different logical entitlements apply under different applicability conditions.

A Package Component may also be explicitly represented as excluded. This allows the model to distinguish an absent guest entitlement from an explicit zero financial allocation recorded for the component.

Offering-specific selling-price and cost values are not stored on the Package Component. They are represented through Component Allocations associated with Package Offerings.

### Component Allocation

A **Component Allocation** represents the approved financial allocation associated with a Package Component under defined Package Offering and applicability conditions.

A component allocation may contain expected values such as:

- component selling-price allocation
- component cost
- currency
- allocation basis, such as per day or per voyage
- other financial values required for assurance

Component Allocations are modeled separately from Entitlement Instances because financial allocations may vary by package offering, purchase channel, currency, ship context, or other conditions without changing the underlying entitlement identity or technical configuration.

Component Allocations preserve the measurement basis of each financial value, such as per day, per voyage, or another source-defined basis.

An explicitly sourced zero allocation is a meaningful expected-state value and must be distinguished from the absence of an allocation record.

### System Definition

A **System Definition** represents an application, platform, or system in which expected behavior or data may be validated.

A system definition provides a stable identity for the system without embedding its expected values directly into the broader business or financial model.

Examples in an assurance workflow may include separate systems that generate booking-level transactions, onboard financial records, or guest-facing information.

### System Expectation

A **System Expectation** represents how an approved expected-state concept or financial activity should be expressed, recorded, or observed within a specific System Definition.

System Expectations may contain application-specific expected values such as:

- transaction or posting type
- entitlement code
- item or SSV code
- financial posting code
- category
- quantity
- expected amount
- remarks or parsed attributes
- row or posting behavior
- contra behavior
- other system-specific values required for validation

Multiple System Expectations may represent the same underlying Entitlement Instance, Package Component, Component Allocation, or other expected-state concept in different applications.

This allows the expected state to maintain a single approved business and financial foundation while supporting separate validation requirements for each system.

During proposal extraction, an authoritative implementation value may be identified before the source establishes the System Definition in which that value should be observed. In that case, the implementation value may be preserved as a proposed System Expectation with unresolved system attribution and flagged for clarification.

A system name must not be inferred solely to complete the expected-state model. System attribution should be resolved before the expectation is relied upon for application-specific validation.

### Applicability Scope

An **Applicability Scope** defines the conditions under which an expected-state instance, allocation, expectation, or rule applies.

Applicability may be constrained by dimensions such as ship class, specific ship, currency, package, purchase channel, guest classification, voyage length, transaction type, target system, or effective dates.

Applicability is modeled separately from the underlying business definition so that a stable concept can support multiple context-dependent configurations.

Applicability dimensions should be populated only when supported by authoritative source information. An omitted dimension means that the available source does not establish a constraint for that dimension; it must not be populated using an assumed default.

### Upgrade Rule

An **Upgrade Rule** represents the approved transition between a specific source Package Offering and a specific target Package Offering.

An Upgrade Rule may define package-level selling-price and cost deltas together with the acquisition and upgrade context under which the transition is valid.

Upgrade-related entitlement behavior is resolved through the normal Package Component and Entitlement Instance model rather than duplicated within the Upgrade Rule.

### Upgrade Component Delta

An **Upgrade Component Delta** represents the approved financial change for an aligned component when moving from a source Package Component to the corresponding target Package Component under an Upgrade Rule.

Each Upgrade Component Delta identifies the corresponding source and target Package Components so that the component-level change can be traced across the package transition.

An Upgrade Component Delta may contain expected values such as:

- selling-price delta
- cost delta
- currency
- measurement basis, such as per day
- other component-level financial changes required for assurance

An Upgrade Rule may contain one or more Upgrade Component Deltas.

An explicitly sourced zero delta is retained as an expected value and must not be interpreted as the absence of a component-level upgrade record.

### Source Artifact

A **Source Artifact** represents an authoritative or supporting document used to establish expected-state information.

A Source Artifact may identify information such as document identity, version, approval status, effective date, and its role in the assurance process.

Examples of source roles include business intent, implementation mapping, and supporting evidence.

AI-generated interpretations are not Source Artifacts unless they have independently become an approved authoritative source.

### Source Reference

A **Source Reference** connects a structured expected-state assertion to the authoritative source artifact that supports it.

A source reference provides provenance for the expected value or rule and may identify the source artifact together with a relevant section, table, row, or other locator.

Source references allow assurance results to explain not only **what was expected**, but also **why that expectation is authoritative**.

A Source Reference may support an entire entity, a specific field, or a relationship between entities.

A proposed value may be identified as directly extracted from the source or derived from authoritative source values. When a value is derived, the derivation method and supporting source inputs must remain traceable.

## Proposal-Stage Assurance Constructs

### Extraction Status

An **Extraction Status** describes the state of an AI-assisted proposed interpretation before human approval.

A proposed entity or assertion may be classified as:

- extracted
- ambiguous
- missing
- conflicting
- clarification_required

These statuses describe the proposal and are not part of the approved business meaning of the expected-state entity.

### Extraction Issue

An **Extraction Issue** records an ambiguity, missing value, source conflict, or clarification requirement identified during extraction or review.

An Extraction Issue may reference a proposed entity, field, relationship, and the Source References relevant to the issue.

Extraction Issues allow uncertainty to remain explicit rather than forcing unsupported assumptions into the proposed expected state.

## Expected-State Modeling Pattern

```
Package Definition
    ├────< Package Offering
    │           │
    │           └────< Component Allocation >──── Package Component
    │
    └────< Package Component
                 │
                 └──── 0..many Entitlement Definitions
                                  │
                                  └────< Entitlement Instance >──── Entitlement Definition
                                                   │
                                                   └────< System Expectation
                                                               │
                                                               └──── System Definition


Package Offering (source)
          │
          └────< Upgrade Rule >──── Package Offering (target)
                        │
                        └────< Upgrade Component Delta


Source Artifact
      │
      └────< Source Reference >──── Entity / Field / Relationship

```

### Package / Entitlement Resolution

For a standard package-based assurance scenario, expected state is resolved in the following order:

1. Identify the applicable **Package Definition**.
2. Resolve the applicable **Package Offering** for the commercial context.
3. Resolve the relevant **Package Component**.
4. Determine whether the component is included or excluded.
5. If the component is included, resolve the applicable **Entitlement Definition**.
6. If the component is included, resolve the applicable **Entitlement Instance** using source-supported applicability conditions.
7. Resolve the corresponding **Component Allocation** for the Package Offering when established by the authoritative source, including explicitly sourced zero allocations.
8. Resolve any applicable **System Expectations** for the target validation system.
9. Preserve the measurement basis of each expected value, such as per day, per voyage, per item, or concurrent.
10. Preserve the **Source References** supporting each material expected-state assertion.
11. Surface missing, ambiguous, conflicting, or unsupported information as proposal-stage issues rather than inferring values.

### Upgrade Resolution

For an upgrade assurance scenario, expected state is resolved in the following order:

1. Resolve the exact source **Package Offering**.
2. Resolve the exact target **Package Offering**.
3. Resolve the applicable **Upgrade Rule**.
4. Preserve the source acquisition channel and upgrade channel context.
5. Preserve the package-level selling-price and cost deltas defined by the Upgrade Rule.
6. Resolve all applicable **Upgrade Component Deltas**, including explicitly sourced zero values.
7. Reconcile component-level deltas to the package-level upgrade deltas.
8. Reconcile the package-level deltas to the source and target Package Offering values.
9. Resolve the target package's entitlement configuration through the standard Package / Entitlement Resolution path.
10. Resolve any applicable **System Expectations** for the upgrade transaction or resulting target configuration.
11. Preserve the **Source References** supporting the upgrade rule, component deltas, and resulting entitlement expectations.
12. Surface unresolved, ambiguous, or conflicting information as proposal-stage issues rather than inferring values.

## Worked Examples

Representative source walkthroughs are maintained separately to validate the conceptual model against Scenario 001 source artifacts.

These examples are used to test whether the model can represent source facts without ambiguity, duplication, or unsupported inference.

Current examples:

- [Worked Example 001 — Anchor Pre-Cruise Adult Beverage](./worked-examples/worked-example-001-anchor-precruise-adult-beverage.md)
- [Worked Example 002 — Anchor Pre-Cruise Minor Beverage](./worked-examples/worked-example-002-anchor-precruise-minor-beverage.md)
- [Worked Example 003 — Anchor Pre-Cruise Wi-Fi](./worked-examples/worked-example-003-anchor-precruise-wifi.md)
- [Worked Example 004 — Horizon Pre-Cruise Shore Excursion Benefit](./worked-examples/worked-example-004-horizon-precruise-shore-excursion-benefit.md)
- [Worked Example 005 — Anchor Pre-Cruise to Horizon Pre-Cruise Upgrade](./worked-examples/worked-example-005-anchor-precruise-to-horizon-precruise-upgrade.md)
