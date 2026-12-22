<!-- GENERATED COPY — DO NOT EDIT.
     Source of truth: specs/standards/blueprint-content-standards.md
     Regenerate with: scripts/sync-shared-references.sh
     Edit the source, then re-run that script. -->

---
title: Blueprint Content Standards
description: What an architecture blueprint states and what it leaves to the
  code, the FRD, Contracts, Standards documents, ADRs, and the host
  blueprint, plus the audit an author runs on every edit
slug: blueprint-content-standards
type: standards
status: active
---

# Blueprint content standards

## Contents

- Rules for every architecture blueprint
- Rules for Component and Module Blueprints
- Blueprint audit — the checklist to run on every edit and before
  `ready-for-review`
- References

An architecture blueprint holds what the code can't say: an element's
responsibility, the decision it hides, its interface guarantees, its
invariants, and where it is designed to grow ([[adr-032]]). Everything else
stays with its owner. The code owns implementation detail. The FRD owns
behavior and acceptance criteria ([[adr-033]]). Contracts, Standards
documents, and ADRs own the rules they state. The host blueprint owns how
sibling elements interact ([[adr-009]]).

Each section heading names the blueprints its rules apply to. Templates and
skills cite a rule by its heading and don't restate it.

---

## Rules for every architecture blueprint

### State only what must stay true

A blueprint SHALL NOT state counts, versions, member lists, or line numbers
of code under its `source_paths`.

**Rationale:** Facts change with the code and nothing updates the blueprint.
Rules are enforced or reviewable.

---

### Leave to the code what it states

A blueprint SHALL NOT state a fact or a behavior that code or comments
under its `source_paths` or `test_paths` state, such as an algorithm, a
threshold, an error code, an accepted input, or an edge case. An invariant
is a rule, not a behavior, even when a test checks it.

A blueprint SHALL name a path or symbol only where one of its own rules
depends on it, or where a reader changing the element couldn't otherwise
find the code a rule governs. It names a repository-relative path or symbol
in backticks (`src/planner.rs`, `CodeBackend`), never a URL or a line
number.

**Rationale:** Derivable text costs the reader twice, once to read it and
once to doubt it, and it buries the rules. A behavior a test pins is already
stated where it is checked; a copy in prose is checked by nothing. A link
for every fact turns the blueprint into an index of the code, which drifts
as the facts did. A backticked path or symbol is a name that a tool can
resolve against the source tree.

---

### Point the interface at its definition

The Interface section SHALL point to the defining type or export map. It
SHALL name a member only to state a guarantee that a caller can't learn from
the member's signature, its doc comment, its tests, or a cited Contract,
Standards document, or ADR.
WHEN a guarantee holds across members, the blueprint SHALL state it once,
not once per member.

**Rationale:** Generated API docs are the member reference. For a parser or
a validator, almost no behavior shows in the signature, so a signature-only
test would let the Interface section list a guarantee for every rule.

---

### Leave behavior to the FRD

A blueprint SHALL NOT restate FRD behavior or list implemented features or
acceptance criteria. It SHALL NOT cite an AC id except as the reason for
a rule.

**Rationale:** Two owners of one behavior diverge, and the FRD is the copy
that tests cite. Element-to-AC traceability comes from test citations
([[ac-traceability-standards]]).

---

### Say what enforces each invariant

Each invariant SHALL end with "Enforced by:" naming a test, a check, a lint,
or "review only". A named test SHALL check the invariant it is cited for.

**Rationale:** Readers know which rules to trust and which to verify. "Review
only" marks a missing test, and a test that checks something else hides one.

---

### Keep a statement and its reasons together

WHEN a statement has a rationale or an "Enforced by:" line, the blueprint
SHALL place them directly after the statement, in this order: the
statement, its rationale, then "Enforced by:". No other statement SHALL come
between them.

**Rationale:** A reason separated from its rule is read as belonging to its
neighbor, and moves without it when the rule is edited.

---

### Cite, don't copy, another document's rules

A blueprint SHALL NOT restate a rule that a Contract, a Standards document,
or an ADR states. It SHALL cite the rule with a wikilink to the rule's
heading (`[[slug#heading]]`), or by slug and the rule's identifier.

**Rationale:** An author writing a blueprint that implements a Contract
tends to copy the Contract's grammar, limits, and formats into Provides. The copy is the one readers
find first and the one nothing updates.

---

### State a shared rule once

WHEN two elements share a rule, the blueprint of the element that enforces it
SHALL state the rule, and the other blueprint SHALL link to it.

**Rationale:** One rule stated in two places is information leakage in prose:
the copies diverge.

---

### Write the description for triage

The `description` property SHALL take the form "<what it owns>. Change it to
<kinds of change>."

**Rationale:** Agents choose elements from `specs list`, which shows the
description.

---

### Name owners, not neighbors

A blueprint SHALL name the owner of each responsibility it excludes. It SHALL
NOT describe interactions with sibling elements. Its References section SHALL
list only the host, Contracts, ADRs, and guides.

**Rationale:** Edges belong to the host's blueprint, and they drift when
restated ([[c4-standards]]).

---

### Name each pattern with its progenitor, constraint, and need

A blueprint SHALL name each pattern it adopts with one progenitor, the source
and the topic within it, as the universal guide ([[guide-design-principles]])
or the level guide for the blueprint's C4 level names it. A pattern the guides
don't list SHALL be named with the one source that fixes the meaning the
blueprint intends, and its topic. For each pattern, the blueprint SHALL
state:

- The constraint the pattern implies and what it rules out, as an EARS
  invariant that ends with "Enforced by:"
  ([[#Say what enforces each invariant]]).
- The present need it serves: an existing variation, an FRD criterion, or a
  stated extension point. An anticipated need doesn't qualify.

**Rationale:** A name alone drifts: "Decorator" is also Python syntax, and
"Repository" is confused with a data access object. One progenitor and its
topic fix the meaning; a second progenitor reintroduces the ambiguity. The
constraint is what a reviewer or a check can verify. The need keeps a pattern
from being adopted for its own sake.

---

### State where the element grows

A blueprint SHALL state where its element is designed to grow and the wrong
way to extend it, or state that the element has no extension points and why.

**Rationale:** Code shows a seam's mechanism. It doesn't show that the seam
is the intended way in.

---

### Verify isolation tests always

The Verification gates SHALL list isolation tests from `test_paths` under
Verify always. They SHALL list wider suites under Verify conditionally, each
with the condition that requires it.

A System Blueprint lists its system-level suites under Verify always.

**Rationale:** Isolation tests are fast and point at the broken element. The
condition says when the slow suite is owed.

---

## Rules for Component and Module Blueprints

### Promote a component that has its own invariants

WHEN a component has an invariant that its host blueprint doesn't state, the
component SHALL have its own Component Blueprint.

**Rationale:** An invariant needs a Design section and an "Enforced by:"
line, and a host's Components entry has room for neither. Left in the entry,
the invariant is either dropped or restated in prose nobody checks.

---

### Own a disjoint branch of the source tree

WHILE status is `active`, a Component or Module Blueprint SHALL declare
`source_paths` and `test_paths`. Its `source_paths` SHALL NOT overlap a
sibling's.

**Rationale:** A file maps to one blueprint, so parallel work on siblings
never touches the same files.

---

### Give each pattern instance one line

In a pattern blueprint (`kind: pattern`), each instance SHALL get one line:
where it lives and how it differs.

**Rationale:** An instance's mechanics are in its code.

---

### Keep a Component Blueprint near 250 lines

A Component Blueprint SHOULD stay near 250 lines. Past that, cut it or split
the component.

**Rationale:** A budget prompts the audit. It's advice only, because length
can't measure quality.

---

## Blueprint audit

Run this audit on an architecture blueprint before you set it to
`ready-for-review`, and on every edit to one, whatever its status. For an
edit, run step 1 on the whole document and the other steps over the lines
the edit adds or changes.

Record a change in a blueprint as the rule, guarantee, or invariant it adds,
never as a description of the change. A change that adds none leaves the
blueprint unchanged.

The steps:

1. Run `specs check <path>` and fix what it reports.
2. Classify each statement as a rule, a rationale, a fact, a behavior, a
   copy, or an edge. A copy is a statement, SHALL statements included,
   that a doc comment, a test, a Contract, a Standards document, or an ADR
   already makes. An invariant is a rule, not a copy, even when a test
   checks it. Keep the rules, and keep each rationale with the rule it
   explains. Delete each fact. Replace each copy of a rule from a Contract,
   a Standards document, or an ADR with a citation, and delete each other
   copy. Move each behavior to the FRD, and leave each edge to
   the host's blueprint.
3. Apply every rule in each section whose heading covers the blueprint.
4. Confirm that the extension points and an "Enforced by:" note on each
   invariant exist. Open each test an "Enforced by:" note names, and confirm
   that it checks that invariant. In a Component or Module Blueprint, confirm
   the Hides section too.
5. Confirm that every section the template requires is present, and that
   every backticked path names a tracked file.
6. For each named pattern, ask what breaks if you remove it. Remove a pattern
   whose removal breaks nothing the blueprint states.

---

## References

- [[adr-032]] — blueprints state rules, not code facts
- [[adr-033]] — behavior belongs to the FRD
- [[adr-009]] — parents own the edges among their children
- [[adr-011]] — blueprints declare targeted verification gates
- [[c4-standards]] — the C4 levels, and where edges and scope statements live
- [[ac-traceability-standards]] — how tests cite acceptance criteria
- [[adr-034]] — design principles come from curated guides by C4 level
- [[guide-design-principles]] — the design questions behind these rules, and
  the guide for each C4 level
