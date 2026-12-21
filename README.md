# DrupalSpec

Reusable OpenSpec base for custom Drupal modules, custom themes, and complete
Drupal projects.

After forking this repository, adapt `openspec/config.yaml` to define the project
type, supported Drupal core versions, and scope. Its shared guidance applies only
to the components involved in the project; it does not require module-, theme-,
or site-specific structures that are not needed.

## What is OpenSpec?

[OpenSpec](https://openspec.dev/) is a spec-driven development tool that helps
developers and AI coding assistants agree on requirements before implementing
changes. Requirements live in version-controlled Markdown files instead of
existing only in chat history.

Each change has its own proposal, requirements, technical design, and
implementation tasks. Review these artifacts before implementation. Once the
change is implemented and verified, archive it and merge its requirements into
the main specifications.

OpenSpec does not install Drupal, generate a complete Drupal application, or
replace coding standards checks and automated tests.

## Repository structure

- [`openspec/config.yaml`](openspec/config.yaml): shared project guidance and
  artifact-specific rules.
- `openspec/specs/<capability>/spec.md`: the current agreed requirements.
- `openspec/changes/<change-name>/`: planning artifacts and requirement changes
  for work in progress.
- `openspec/changes/archive/`: completed changes and their planning history.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md): development
  instructions for GitHub Copilot.

Specification and change directories are populated as the project evolves.

## Initial setup after forking

Run terminal commands from the root of your fork.

### 1. Install the CLI

For the npm installation, use Node.js 22.20.0 or later:

```bash
npm install -g @fission-ai/openspec@latest
openspec --version
```

See the [official installation guide](https://openspec.dev/docs/installation)
for other installation methods and current prerequisites.

### 2. Adapt the project guidance

Update [`openspec/config.yaml`](openspec/config.yaml) with:

- The project type: custom module, custom theme, complete Drupal project, or a
  combination.
- Supported Drupal core versions.
- The project scope and any project-specific constraints.

Keep [`.github/copilot-instructions.md`](.github/copilot-instructions.md) aligned
with these decisions. The default guidance requires English project artifacts,
Drupal coding standards, complete PHPDoc and JSDoc, and translation catalogs.

Every custom module or theme must include `translations/<machine_name>.pot`,
even when it has no translatable strings yet. Update its catalog whenever its
translatable strings change, preserving contexts, plurals, placeholders, and
source references. Catalogs must contain only their owning component's strings.
Future specifications and tasks must include the applicable catalog updates and
synchronization checks.

### 3. Configure the coding assistant

For GitHub Copilot with skills stored in the project:

```bash
openspec init --tools github-copilot --scope project
```

This fork already contains OpenSpec configuration. Use initialization to
configure your assistant integration, not to discard the project's existing
guidance. Review generated changes before committing them.

For another supported assistant, run `openspec init` interactively and select
the appropriate integration.

Verify that OpenSpec recognizes the project:

```bash
openspec list --json
```

## Working on a change

There are two command interfaces:

- **Terminal commands** start with `openspec` and inspect or manage project files.
- **Assistant skills** run in the coding assistant's chat, not in the terminal.
  The examples below use `/openspec-...`. Invocation syntax depends on the
  assistant; asking it to use the named skill in plain language also works.

Use a descriptive kebab-case change name, such as `add-editorial-workflow`.

### 1. Explore the idea (optional)

In the assistant chat:

```text
/openspec-explore
```

Describe the problem, constraints, and affected Drupal components. This step
helps clarify requirements without starting implementation.

### 2. Propose the change

In the assistant chat:

```text
/openspec-propose add-editorial-workflow
```

Provide the intended behavior and scope. The assistant prepares the proposal,
specification changes, design, and tasks under the change directory.

Review the artifacts before approving implementation. Check Drupal
compatibility, access control, caching, translations, documentation, and testing
requirements. Include affected modules, themes, or site-level components.

In the terminal, inspect progress and validate the planning artifacts:

```bash
openspec status --change add-editorial-workflow
openspec validate add-editorial-workflow --strict
```

If requirements change, ask the assistant to revise the plan:

```text
/openspec-update-change add-editorial-workflow
```

Review and validate the revised artifacts before continuing.

### 3. Implement the approved tasks

In the assistant chat:

```text
/openspec-apply-change add-editorial-workflow
```

The assistant works through the tasks and records their completion. Implementation
must include applicable documentation, tests, and POT catalog updates.

### 4. Verify the result

Run the project's applicable coding standards checks and automated tests.
The exact commands depend on the tooling configured in your fork; this base does
not prescribe a Composer, PHPUnit, PHP_CodeSniffer, or ESLint setup.

Also check the change artifacts:

```bash
openspec status --change add-editorial-workflow
openspec validate add-editorial-workflow --strict
```

OpenSpec validation checks specification structure and consistency; it does not
prove that the implementation satisfies the requirements or passes Drupal tests.
Review the actual behavior, task completion, documentation, and affected
translation catalogs before archiving.

### 5. Archive the completed change

In the assistant chat:

```text
/openspec-archive-change add-editorial-workflow
```

The archive workflow merges the change's specification updates into the main
specifications and moves the completed change into `openspec/changes/archive/`.
Review the resulting changes before committing.

For workflows without an assistant, the terminal also supports
`openspec archive add-editorial-workflow`. Prefer the archive skill when working
with an assistant.

## Useful terminal commands

```bash
openspec list
openspec list --specs
openspec show add-editorial-workflow
openspec validate --all --strict
openspec --help
```

Run commands referring to `add-editorial-workflow` only while that change exists
as an active change. Replace the example name with your own.

## Updating OpenSpec

If installed through npm, upgrade the CLI and refresh the assistant skills:

```bash
npm install -g @fission-ai/openspec@latest
openspec update --dry-run
openspec update
```

Review the preview before applying the update, then review the generated files.
Refreshing skills is different from changing the project's functional
requirements.

## Further reading

- [Official documentation](https://openspec.dev/docs)
- [Quickstart](https://openspec.dev/docs/quickstart)
- [CLI reference](https://openspec.dev/docs/cli)
- [Supported coding assistants](https://openspec.dev/docs/supported-tools)
