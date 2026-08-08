# Change Assurance Lab Data Model

## Purpose

The Change Assurance Lab data model defines how approved business and technology expectations are represented in a structured, machine-comparable form for assurance activities.

The model is designed to support the transformation of authoritative source artifacts into an approved expected state that can later be compared with observed system behavior.

The data model does not reproduce the layout of source documents. Instead, it identifies the underlying business concepts, configuration instances, applicability conditions, expected values, system-specific representations, and source references required to determine what a system **should** produce for a given assurance scenario.

Scenario 001 establishes the initial portion of this model using the synthetic Halcyon Cruises package and entitlement domain.

## Modeling Principles

### Separate business concepts from configured and system-specific representations

A business concept should have a stable identity even when its financial allocation, technical configuration, or application-specific representation varies.

For example, **Adult Beverage** represents a logical entitlement. The financial value assigned to that entitlement may vary by package offering or operating context, while the codes, posting structures, or other values used to represent the entitlement may vary by application.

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
- guest type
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

For example, given a package, entitlement, guest type, ship or ship class, currency, purchase channel, effective date, and target system, the expected-state model should be able to identify the applicable business configuration, financial allocation, and system-specific expected representation.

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

- Adult Beverage
- Minor Beverage
- Wi-Fi
- Dining
- Shore Excursion Benefit

The entitlement definition describes **what the benefit is**, independent of differences in its financial or technical implementation.

### Entitlement Instance

An **Entitlement Instance** represents an approved configured form of an Entitlement Definition under specific applicability conditions.

An Entitlement Instance establishes which configuration of a logical entitlement applies for a particular operating context.

Multiple Entitlement Instances may refer to the same Entitlement Definition when the approved configuration differs by ship class, ship, currency, package, channel, effective period, guest type, or another relevant dimension.

Financial values associated with the entitlement are represented through Component Allocations, while application-specific expected values are represented through System Expectations.

### Package Component

A **Package Component** represents the relationship between a Package Definition or Package Offering and an Entitlement Definition.

It establishes that a particular entitlement is included as part of a package configuration.

A Package Component may be associated with one or more Entitlement Definitions when the component is fulfilled through different entitlements under different applicability conditions.

### Component Allocation

A **Component Allocation** represents the approved financial allocation associated with a Package Component under defined Package Offering and applicability conditions.

A component allocation may contain expected values such as:

- component selling-price allocation
- component cost
- currency
- allocation basis, such as per day or per voyage
- other financial values required for assurance

Component Allocations are modeled separately from Entitlement Instances because financial allocations may vary by package offering, purchase channel, currency, ship context, or other conditions without changing the underlying entitlement identity or technical configuration.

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

### Applicability Scope

An **Applicability Scope** defines the conditions under which an expected-state instance, allocation, expectation, or rule applies.

Applicability may be constrained by dimensions such as ship class, specific ship, currency, package, purchase channel, guest type, transaction type, target system, or effective dates.

Applicability is modeled separately from the underlying business definition so that a stable concept can support multiple context-dependent configurations.

### Upgrade Rule

An **Upgrade Rule** represents the approved relationship between a source package or offering and a target package or offering.

An upgrade rule may define expected commercial, financial, entitlement, or system behavior associated with the transition.

### Source Reference

A **Source Reference** connects a structured expected-state assertion to the authoritative source artifact that supports it.

A source reference provides provenance for the expected value or rule and may identify the source artifact together with a relevant section, table, row, or other locator.

Source references allow assurance results to explain not only **what was expected**, but also **why that expectation is authoritative**.

## Expected-State Modeling Pattern

```
Package Definition
    ↓
Package Offering
    ↓
Package Component
    ↓
Entitlement Definition
    ↓
Entitlement Instance
    ├── Component Allocation
    └── System Expectation(s)
           ↓
       Source Reference(s)

```

## Worked Examples

Representative source walkthroughs are maintained separately to validate the conceptual model against Scenario 001 source artifacts.

These examples are used to test whether the model can represent source facts without ambiguity, duplication, or unsupported inference.

Current examples:

- [Worked Example 001 — Anchor Pre-Cruise Adult Beverage](./worked-examples/worked-example-001-anchor-precruise-adult-beverage.md)
- [Worked Example 002 — Anchor Pre-Cruise Minor Beverage](./worked-examples/worked-example-002-anchor-precruise-minor-beverage.md)
