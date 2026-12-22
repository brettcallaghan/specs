---
title: "<Component Name>"
entity_name: <Component Name>        # the element, as diagrams draw it
technology: <language, framework or package type>
                                     # optional; the technology line drawn on
                                     # diagrams — omit WHEN not meaningful
description: <What it owns>. Change it to <kinds of change>.
                                     # the brief description, shown on diagrams;
                                     # see "Write the description for triage"
slug: component-<component-name>
type: component-blueprint
status: draft
kind: <standard | pattern>           # see instructions below
contracts_consumed: []               # contract slugs this component depends on
source_paths: []                     # repo-relative source roots; required
                                     # WHEN status is active; never overlaps
                                     # a sibling's
test_paths: []                       # repo-relative test roots; required
                                     # WHEN status is active
---

<!--
Template: Component Blueprint
Source: Architecture documentation framework.

Load before authoring
  - `shared/c4-standards.md`: how the framework applies C4 — the module
    level, element declarations, edge ownership, and diagram placement.
  - `shared/blueprint-content-standards.md`: what a blueprint states, and
    the blueprint audit. A quoted rule name below, such as "Name owners,
    not neighbors", is the heading of a rule there.
  - `shared/design-principles-guide.md`: the universal design principles.
  - `shared/design-principles-components-guide.md`: patterns for composing
    code.
  Skip the design principles guides for an edit that doesn't change the
  element's design.

Sections (complete each, then delete its instruction block)
  - Responsibility
  - Interface
  - Design
  - Pattern guidance
  - Cross-cutting Standards
  - Change guidance
  - Key decisions
  - Open questions
  - References

Purpose
  Document one COMPONENT: an internal building block of a SINGLE host,
  with a defined interface and — as a leaf — no internal components of
  its own. The host is the element whose Components roster declares it:
  a container, or a module with internal components. A component changes
  in lockstep with its host: it is NOT vended or versioned independently.
  It is the unit of change within its host.

  WHEN a unit is shared or vended across containers on their own
  schedules (so versioning and compatibility become concerns), OR it has
  internal components of its own, it is a MODULE — use a module blueprint.
  The dividing line is the same one the framework draws for contract
  visibility: does it cross a boundary of independent change? See
  `shared/c4-standards.md`.

Reader profile (apply with the tech-writer skill)
- Reader: an engineer or agent changing this component inside its host.
- Knows: the host container or module, not this component's internals.
- Wants: its responsibilities, its interface, and the change guidance feature
  work must respect.
- Budget: one focused read.
- Tone: matter-of-fact and exact. Name the file or type a rule depends on
  and link it; don't describe what the code shows
  ("Leave to the code what it states" and
  "Point the interface at its definition"). Decisions and their
  alternatives belong in ADRs.

When to use — the trigger is the promotion predicate
  A component earns its own blueprint WHEN it has an interface other
  components depend on AND enough internal behavior that a change to it
  is a self-contained unit of work — a seam an agent can reason about
  locally — AND it can be documented so as to stand alone. A component
  that cannot be described context-independently should stay an entry
  (with a record block) in its host's Components section, not
  become a blueprint.

  WHEN you promote an entry, lift its record block into this frontmatter,
  rewrite its description in the triage form, and replace the entry in
  the host with a link, as the host's template describes.

  kind:
  standard — the default: an internal component of one host (a
             pricing calculator, a token verifier, a form validator).
  pattern  — a component type built repeatedly to the same design, where
             the blueprint governs how each new instance is built and is
             authoritative for every instance's conformance (one
             blueprint for "data-source adapter", many adapters).

When NOT to use
  - A unit shared or vended across containers (versioning becomes a
    concern), OR one with internal components of its own → that is a
    module; use a module blueprint.
  - A component that cannot be described context-independently, or a
    trivial one (glue, a single helper, no defined interface) — an entry
    with a record block in the host's Components section is enough.
  - A capability with runtime elements of its own (a service, a worker,
    a queue) — that is a container or system (container blueprint /
    system blueprint).
  - A package published to a registry. It is a public module; use a
    module blueprint.
  - A unit with parts that each need their own interface or change
    guidance. It is a module; use a module blueprint.

Edges
  The host's blueprint owns this component's edges to its siblings;
  point to it ("Name owners, not neighbors").

Keep the blueprint near 250 lines ("Keep a Component Blueprint near 250 lines").

Lifecycle migration
  WHEN a component becomes shared across containers (an internal module)
  or published to a registry (a public module), THEN it has become a
  module: author a module blueprint and fold this content into it,
  marking this one retired (superseded_by the module).
  WHEN a component gains internal components of its own, THEN it has
  likewise become a module — the same migration applies.
  WHEN a component gains runtime elements of its own (a service, a
  worker, a queue), THEN it has become a container or system: author the
  appropriate blueprint, mark this one retired, and point superseded_by
  at the successor.

Slug format
  component-<component-name>, lowercase kebab-case.
  Example: component-token-verifier

Status vocabulary
  draft | ready-for-review | approved | active | retired

This is a living document — update it when the component changes. Remove
all HTML comment blocks after completing each section. WHILE status is
draft, the Open questions section MAY contain open questions or the
literal text "None."; remove the section when the document leaves
draft.
-->

# <Component Name>

## Responsibility

<!--
One paragraph on why this component exists. Source and test roots go in the
source_paths and test_paths frontmatter, not in the body.
-->

### Owns

<!--
The responsibilities and data this component is the sole authority for.
-->

### Hides

<!--
The design decision likely to change that no other element may depend
on. Required, and "none" is not an answer: an element that hides no
decision is a candidate to merge into a neighbor.
-->

### Does not own

<!--
Each excluded responsibility, with its owner's [[slug]]
("Name owners, not neighbors"), each in its own paragraph.
-->

<Excluded responsibility> — [[<owner-slug>]] owns it.

### Composed into

<!--
The host container or module, and how this component is composed into it.
-->

[[<host-slug>]] — <how it is composed into the host>; see it for this
component's relationships.


## Interface

<!--
What the host's other components may depend on. An interface
consumed ACROSS containers is a contract on a shared unit: that unit is a
module, not a component (module blueprint), and its interface may warrant
a contract document.
-->

### Surface

<!--
The path or symbol that defines the interface
("Point the interface at its definition").
-->

`<path or symbol>`

### Provides

<!--
List the postconditions the host's other components rely on, in EARS.
Follow "Point the interface at its definition" and "Cite, don't copy,
another document's rules". A behavior the product's users observe belongs to the
FRD, not here ("Leave behavior to the FRD").
-->

The component SHALL <postcondition consumers rely on>.

The component SHALL NOT <thing consumers must not have to defend
against>.

### Requires

<!--
The abstractions and contracts this component depends on, with their
preconditions, in EARS. Name an abstraction or a contract, never a sibling
component: edges belong to the host ("Name owners, not neighbors").
-->

WHEN <operation> is called, <abstraction or [[contract-<name>]]> SHALL
<precondition this component depends on>.

## Design

<!--
How the component is built to stay sound as it changes.
-->

### Patterns and principles

<!--
Each pattern the component follows, including entries all of its code
follows, such as Make Illegal States Unrepresentable. Draw on the
universal guide and the components guide. Name each pattern with one
progenitor and its topic, its roles mapped to this component's types, and
the present need it serves. Follow it with what it rules out, as an invariant
("Name each pattern with its progenitor, constraint, and need").
-->

<Pattern> (<progenitor>, <topic>) — <roles mapped to this component's
types>; <the present need it serves>.

### Invariants

<!--
EARS statements that hold across all operations, each ending "Enforced
by: <test, check, lint, or review only>" ("Say what enforces each invariant").
Where a statement needs a reason, put "Rationale:" between the statement
and "Enforced by:" ("Keep a statement and its reasons together").
-->

The component SHALL <invariant that holds across all operations>.
Rationale: <why the rule exists, only where a reader would otherwise
misapply or remove it>.
Enforced by: <test, check, lint, or review only>.

### Extension points

<!--
Where the component is designed to grow, the intended way in, and the
wrong way to extend it. If it has none, write "None: <why it is closed>"
("State where the element grows").
-->

<Where it grows> — <the intended way in>. Not by <the wrong way to
extend it>.

## Pattern guidance

<!--
kind: pattern only — delete this section otherwise.

Authoritative instructions for building a new instance of this component
type. Write conformance rules in EARS so an instance can be reviewed
against them, and keep a registry of instances.

WHEN an authoritative pattern document already exists outside the
framework (a pre-existing architecture or tenets doc), this blueprint
MAY wrap it rather than rewrite it: declare the pattern, its instances,
and conformance gates here, and reference the existing document (by
repo-relative path, per `shared/cross-document-references-standards.md`) as the detailed
specification.

-->

### Building a new instance

<!--
Building a new instance follows the extension point in Design. Refer to it
rather than repeating it.
-->

See the extension point in Design.

### Conformance

<!--
The rules every instance meets, in EARS.
-->

Every instance SHALL <structural or behavioral rule all instances meet>.

Every instance SHALL NOT <divergence that would break the pattern>.

### Instances

<!--
One paragraph per instance: where it lives and how it differs
("Give each pattern instance one line").
-->

**<InstanceName>** — `<path>`; <how it differs>.

## Cross-cutting Standards

<!--
Standards this component complies with, by reference. Platform choices
that apply everywhere are mentioned in prose or standards docs, never
modeled as elements on this component's diagrams — see
`shared/c4-standards.md`.
-->

This component SHALL comply with [[<standard-slug>]]: <one-line scope>.

## Change guidance

<!--
Rules for feature work touching this component: the constraints a
feature blueprint — and the planning agent downstream of it — must
respect when changing this component. Write normative rules in EARS.

This section carries ARCHITECTURAL constraints: lockstep-update rules,
layering boundaries, regeneration obligations. Invariants go in Design.
It is not a task list or a commands reference — reference the
repository's build and contributor docs for procedure rather than
duplicating them (duplication
drifts). Constraints that span multiple elements belong in a cross-
cutting requirements document, not here.
-->

WHEN <a kind of change is made>, <the artifacts that must change
together> SHALL be updated in the same change.

### Anti-patterns

<!--
Each a wrong change that caused a real defect, and the defect it caused.
Delete the subsection when there is none; don't invent one.
-->

<The wrong change> — <the defect it caused>.

### Verification gates

<!--
The gates in two groups ("Verify isolation tests always"), each gate in
its own paragraph. CI and downstream agents still run the full suite.
Feature Blueprints map their AC coverage "Verified by" column onto these
gates.
-->

#### Verify always

<!--
The isolation tests under test_paths, as runnable targets (test paths,
ids, or task names).
-->

#### Verify conditionally

<!--
Each wider suite, with the change that requires it, such as "WHEN the
public interface changes, run the integration suite."
-->

WHEN <condition>, run <the wider suite that condition requires>.

## Key decisions

<!--
One paragraph per significant decision: restate the outcome and reference
the ADR. The trade-off analysis lives in the ADR, not here.
-->

[[adr-<nnn>]] — <one-line statement of the decision>.

## Open questions

<!--
Optional, draft only. Track unresolved questions while the document is
a draft. WHEN a question is resolved, fold the answer into the relevant
section (or, for an architecture decision, record it as an ADR) and
delete it here. WHILE status is draft, the section MAY instead state the
literal text "None." (no checkbox) — the absence of questions is
information. Remove the whole section when the document leaves draft.
-->

- [ ] <open question> — <what is blocked on it, who decides>

## References

<!--
Optional. What a reader needs next, one paragraph each: [[slug]] for
documents in this corpus, a URL for anything outside it. Limit it to the
host, Contracts, ADRs, and guides ("Name owners, not neighbors"). Don't
list sibling elements or FRDs. Remove the section when there is nothing to
cite.

C4 mapping rules and diagram conventions are in this skill's
`shared/c4-standards.md`. Read it while authoring, but do not cite it
here: it is not a document in your corpus.
-->

[[<host-slug>]] — the container or module this component is composed into
