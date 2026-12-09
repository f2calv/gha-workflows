# Copilot Instructions

## Shared Instructions

Shared Copilot instructions, skills and prompts are maintained centrally in the [.github](https://github.com/f2calv/.github) repository, under `.github/instructions/`, `.github/skills/` and `.github/prompts/`. They are deliberately not copied into this repository, so a change there takes effect everywhere without a pull request here.

To load them, clone that repository and either add it to this VS Code workspace, or link its folders into `~/.copilot/`. Its README explains both.

If those shared files are not visible, stop and tell the user rather than guessing the conventions — this repository depends on them.

Everything below is specific to this repository.

## MAUI Fixture Package Hold

- Keep `Microsoft.Maui.Controls` on the stable 10.x line (currently `10.0.120`) while the
  fixture and the public MAUI workflow defaults target .NET 10. Version `11.0.10` fails
  with MA003 because it requires MAUI workload 11, whereas the .NET 10 target restores
  workload 10 ([compatibility failure](https://github.com/f2calv/gha-workflows/pull/139)).
- Reassess the major ceiling only in a dedicated, approved .NET 11 fixture migration with
  Android and Windows builds and SonarQube analysis passing. Preserve public `@v1`
  defaults; changing callers' default target frameworks requires separate compatibility review.

## Workflow Diagram Conventions

Beyond the shared Mermaid guidance in `markdown.instructions.md`:

- Use `flowchart` for a workflow chain or the steps of a composite action, and `graph` for action dependencies and workflow call chains.
- Use the stadium shape `([ ])` for a reusable workflow, and the rectangle `[ ]` for an action or a job.
- Reserve `## Deployment Flow` for action call chains.

## README Contents

- Keep the root `README.md` concise: identity, workflow catalogue, quick start, version selection and documentation links.
- Link every reusable workflow to `docs/<workflow-file-stem>.md`, which owns its key inputs, permissions, prerequisites, results and action dependency diagram. Cross-workflow architecture views remain in the topic guides; never duplicate diagrams in the root README.
