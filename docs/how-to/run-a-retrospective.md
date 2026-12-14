# Run a retrospective

A retrospective turns the friction from one phase of work into issues you can
file. The `retro-spec` skill looks at the *documents* a phase used, such as
the FRD and architecture blueprints that a Feature Blueprint was written from.
Run it after a later phase has used those documents, because that's when their
gaps show.

The skill doesn't write a file to your repository. It reports in the session,
and you choose what to file.

## Run the retrospective

1. In the session that finished the phase, run:

   ```
   /retro-spec
   ```

   The `spec` skill also offers this after it writes a document from other
   documents.

2. Read the report. It lists the phase and the documents it examined, then
   candidate issues ranked from priority 0 (critical) to 4 (backlog). Each
   candidate names its target document, the evidence it rests on, and the
   change it proposes.

   Items that didn't clear the bar are listed with the reason. Findings that
   trace back to a skill, template, or script are listed as guidance
   friction.

3. Tell the skill which candidates to file. You can file any of them, change
   their order, or file none.

The skill files each one in your project's tracker: one bead per issue if you
use beads, otherwise one issue in your tracker. Guidance friction isn't filed
in your tracker, because only whoever vends the skill, template, or script can
fix it. Report it to them.

## When nothing clears the bar

A retrospective that finds nothing says so, and names what it examined. That
tells you the documents held up, and there's nothing to file.
