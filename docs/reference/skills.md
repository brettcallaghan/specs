# Skills

The Specs plugin includes the following skills. Run each one as a slash
command, such as `/spec`, or let Claude choose it from what you ask for.

| Skill | Description |
|:---|:---|
| **`spec`** | Writes every [document type](document-types.md) from the framework's templates. Writes acceptance criteria in Gherkin, other requirements in [EARS](https://alistairmavin.com/ears/), and architecture in the C4 model. Chooses the right type for what you describe and doesn't create new types. Runs `specs check` and the template's checks before a document goes to a reviewer. |
| **`retro-spec`** | Runs a retrospective on the *documents* that a completed phase used. You can judge a spec's quality through the work that uses it, so this skill runs after a later phase uses the spec. It reports a ranked list of issues against your specs, and you choose which ones to file. |
| **`tech-writer`** | Drafts, revises, and audits technical documentation in your project's style guide, which is the Google developer documentation style guide unless you name another. It adds rules the style guide leaves open, a consistent voice, and a tone set by a reader profile for each document type. The `spec` skill uses it for every document it writes. It also has a reader profile for skills and other docs written only for agents. |

## Related

- [Plan a feature for agents](../how-to/plan-a-feature.md) runs `spec` from
  requirements to an approved Feature Blueprint.
- [Run a retrospective](../how-to/run-a-retrospective.md) covers `retro-spec`.
