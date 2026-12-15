# Plan a feature for agents

This guide takes one feature from requirements to an approved Feature
Blueprint that agents can implement. Each step uses a skill from the Specs plugin. For the order
the steps run in and who reviews what, see [Workflow](../explanation/workflow.md).

Before you start, install the plugin and add a `specs.toml`. See
[Install the plugin and the CLI](install.md).

## Write the FRD

1. Describe the feature to the `spec` skill:

   ```
   /spec <what the feature does, and for whom>
   ```

   The skill writes an FRD: the user story and the acceptance criteria, as
   tagged Gherkin. Each FRD describes one feature that delivers value you can
   test on its own. A sub-feature gets its own FRD instead of being nested in
   another one.

2. Review the acceptance criteria, and then set the FRD's `status` to
   `approved`.

## Document the architecture the feature touches

A Feature Blueprint maps the FRD onto architecture that's already written
down. If the systems, containers, components, or modules that the feature
changes have no blueprint yet, write them first. This track can run alongside
the FRD.

1. Describe each one to the `spec` skill. It chooses among System, Container,
   Component, and Module Blueprints.
2. Record each significant decision the design depends on as an ADR, each
   cross-cutting rule as Standards, and each interface used across a boundary
   as a Contract.

For what each type holds, see [Document types](../reference/document-types.md).

## Write the Feature Blueprint

1. Ask the `spec` skill for a Feature Blueprint for the approved FRD.

   The blueprint names the components the feature creates, updates, and
   deletes, plus contracts, sequencing, acceptance criteria coverage, and a
   definition of done. While it writes the blueprint, the skill surveys your
   issue tracker for existing issues the feature subsumes or depends on.

   Before it sets the blueprint to `ready-for-review`, the skill runs the
   readiness checks in the Feature Blueprint template, the same checks that
   must pass before implementation planning starts. It then flags two status
   changes for you to make.

2. Review the blueprint. Answer or remove everything in its Open questions
   section.
3. Set the blueprint's `status` to `approved`. Make sure that the FRD's
   `status` is `approved` or `active`.

## Implement the feature

Break the approved blueprint into Work Orders with the planning workflow your
project uses, and hand them to agents. Each Work Order follows the `spec`
skill's Work Order template and meets its Definition of Ready. Each one
updates the blueprint that owns its component along with the code and the
tests, so your architecture specs stay current after the change merges.

The last Work Order checks the definition of done: every architecture change
reached the blueprint that owns it, and every acceptance criterion is cited.
It then sets the Feature Blueprint's `status` to `retired` and runs
`retro-spec` over the implementation. The retrospective files nothing on its
own. It records its candidate issues on that Work Order for you to choose
from. To run one yourself, see [Run a retrospective](run-a-retrospective.md).
