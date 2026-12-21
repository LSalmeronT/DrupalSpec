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

- [`openspec/config.yaml`](openspec/config.yaml): the authoritative source of
  detailed development guidance and artifact-specific rules.
- `openspec/specs/<capability>/spec.md`: the current agreed requirements.
- `openspec/changes/<change-name>/`: planning artifacts and requirement changes
  for work in progress.
- `openspec/changes/archive/`: completed changes and their planning history.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md): a minimal
  bridge directing GitHub Copilot to read and follow `AGENTS.md`.
- [`AGENTS.md`](AGENTS.md): the shared instruction entry point and critical
  reminders for coding assistants, directing them to the detailed OpenSpec
  guidance, including for work outside OpenSpec workflows.

Specification and change directories are populated as the project evolves.

## Choose a starting point

- [Start a new project from a fork](#start-a-new-project-from-a-fork) to use this
  repository as the base of a new module, theme, or Drupal site.
- [Adopt the base in an existing Drupal project](#adopt-the-base-in-an-existing-drupal-project)
  to add the guidance and workflow without replacing the existing repository.

Both paths use the same OpenSpec CLI and the
[change workflow](#working-on-a-change) described below.

## Prerequisites

You need Git, a supported coding assistant, and the OpenSpec CLI.

For OpenSpec CLI npm installation, use Node.js 22.20.0 or later:

```bash
npm install -g @fission-ai/openspec@latest
openspec --version
```

See the [official installation guide](https://openspec.dev/docs/installation)
for other installation methods and current prerequisites.

## Start a new project from a fork

### 1. Fork and clone the repository

On GitHub, open this repository, select **Fork**, and create the fork under your
account or organization. Choose a repository name appropriate to your project.

Clone your fork, replacing `YOUR-ACCOUNT` and `YOUR-PROJECT` with its actual owner
and name:

```bash
git clone https://github.com/YOUR-ACCOUNT/YOUR-PROJECT.git
cd YOUR-PROJECT
git remote -v
```

Confirm that `origin` points to your fork, not to this base repository. Run the
remaining terminal commands from the root of that checkout.

### 2. Adapt the project guidance

Update [`openspec/config.yaml`](openspec/config.yaml) with:

- The project type: custom module, custom theme, complete Drupal project, or a
  combination.
- Supported Drupal core versions.
- The project scope and any project-specific constraints.

Keep detailed rules in the configuration and shared entry instructions in
[`AGENTS.md`](AGENTS.md). Retain
[`.github/copilot-instructions.md`](.github/copilot-instructions.md) only as a
bridge to that shared entry point, without duplicating its instructions. The
default guidance requires English project artifacts, Drupal coding standards,
complete PHPDoc and JSDoc, and translation catalogs.

Every custom module or theme must include `translations/<machine_name>.pot`,
even when it has no translatable strings yet. Update its catalog whenever its
translatable strings change, preserving contexts, plurals, placeholders, and
source references. Catalogs must contain only their owning component's strings.
Future specifications and tasks must include the applicable catalog updates and
synchronization checks.

### 3. Configure the coding assistant

Follow the [coding assistant integrations](#coding-assistant-integrations)
section to configure GitHub Copilot, Codex, or Claude Code.

This fork already contains OpenSpec configuration. Use initialization to
configure the selected integrations, not to discard the project's existing
guidance. Review generated changes before committing them.

Verify that OpenSpec recognizes the project:

```bash
openspec list --json
```

Restart or reload the coding assistant if the new skills are not available.

### 4. Begin the Drupal implementation

Follow the [change workflow](#working-on-a-change) to propose the initial module,
theme, or site setup before implementing it. Specify the intended directory
layout, dependencies, supported Drupal versions, testing tools, and translation
catalogs in that change.

This repository is a planning and development base, not an installed Drupal
site. A standalone module or theme may need a separate Drupal installation for
testing; a complete site needs its own Drupal and Composer setup. Keep the
fork's Git history and guidance when adding the required project files.

Replace this README's generic introduction with project-specific installation
and usage instructions as the implementation takes shape. Retain the OpenSpec
workflow documentation where it remains useful.

## Adopt the base in an existing Drupal project

Do not fork this repository over an existing codebase or replace the project's
Git history. Bring over the applicable guidance instead.

### 1. Prepare the existing repository

Save any current work in a commit or another appropriate backup before changing
tooling. From your existing repository, create a dedicated adoption branch:

```bash
cd existing-drupal-project
git status --short
git switch -c chore/adopt-openspec
```

Replace `existing-drupal-project` with your repository's path. For a complete
Drupal site, work from its Git root, which may be above the Drupal document root
such as `web/` or `docroot/`. For a standalone custom module or theme, use that
component's repository root.

### 2. Merge the reusable guidance

Use the files in this base as references:

- If the project has no OpenSpec root, do not create its directories or
  configuration manually. Initialize it in step 3, then merge the relevant
  guidance from this base into the generated `openspec/config.yaml`.
- If an OpenSpec configuration already exists, merge the relevant guidance into
  it. Preserve its schema, project-specific rules, existing specifications, and
  active changes.
- Merge the applicable instructions from
  [`.github/copilot-instructions.md`](.github/copilot-instructions.md) and
  [`AGENTS.md`](AGENTS.md) into the project's corresponding instruction files.
  Create each file only if it does not already exist, and preserve any
  Claude-specific instructions when adding an import.
- Add relevant parts of this guide to the existing README without replacing its
  installation, deployment, or maintenance instructions.

Record the actual project type, supported Drupal versions, scope, and applicable
constraints. Keep the Drupal coding standards, documentation, and translation
catalog requirements in the OpenSpec configuration, and make sure the assistant
instructions direct the assistant to read and apply them instead of duplicating
them. Preserve any additional instructions specific to the existing project.
Do not copy this base's future project-specific specs, active changes, archive,
or Git metadata into the existing project.

### 3. Initialize the assistant integration

Install the CLI as described in [Prerequisites](#prerequisites), if needed.
Before initialization, back up customized assistant files and legacy OpenSpec
instructions: initialization can migrate or remove older generated files.

Run initialization from the project root selected in step 1. If this project has
no OpenSpec root, initialization creates its scaffolding and configuration;
adapt the generated `openspec/config.yaml` with the shared guidance from this
base. If the project already uses OpenSpec, preserve its existing configuration
and specifications.

Select your assistant interactively, or use one of the explicit commands in
[coding assistant integrations](#coding-assistant-integrations):

```bash
openspec init --scope project
openspec list --json
git status --short
git diff
```

If OpenSpec and the required assistant integration are already configured, skip
initialization and just inspect the project with `openspec list --json`.
For assistant-specific setup, see
[coding assistant integrations](#coding-assistant-integrations).

Review modified and newly generated files, resolve any conflicting guidance, and
reload the assistant if needed. Keep the existing Drupal code, dependencies,
configuration, and test setup intact. Do not use `--force` to resolve integration
conflicts.

### 4. Generate the initial specifications for an existing Drupal project

When adopting OpenSpec in an existing Drupal project, document its current
behavior before planning new functionality. Open the OpenSpec project root as
the workspace in an AI coding assistant that can inspect the repository. Use
its **Agent** mode, or an equivalent mode that can read project files and create
files when explicitly asked.

Set `TARGET_PATH` to the path, relative to the OpenSpec project root, that
defines the analysis scope:

- Use `.` for a standalone custom module or theme repository, or for a complete
  Drupal project when documenting the whole project.
- In a Drupal site or monorepo, use a relative path such as
  `web/modules/custom/example_module` or `web/themes/custom/example_theme` to
  document one component.

Keep the workspace and OpenSpec root at the repository root. Store the temporary
`CONTEXT.md` at this project root, alongside `openspec/`. Use the root
`README.md` as supporting context; when `TARGET_PATH` is a subdirectory, also
consult its `README.md` if present. In every case, source code is the source of
truth. The prompts work with any compatible coding assistant.

Run the following steps in order. Review the temporary context before deriving
capabilities, approve the capability structure before generating specs, and
remove the temporary context only after reviewing and validating the specs.
Before starting, check whether `CONTEXT.md` already exists at the OpenSpec
project root. Do not overwrite or delete a pre-existing file; resolve the name
conflict first.

#### 4.1 Create a temporary implementation context

Ask the assistant to inspect the selected Drupal project or component and write
a comprehensive, factual implementation analysis to `CONTEXT.md` at the
OpenSpec project root. This temporary file helps organize the analysis; it is
not an OpenSpec specification and should not be committed.

```text
Analyze the existing Drupal implementation within TARGET_PATH in this workspace
and create a temporary CONTEXT.md at the OpenSpec project root.

Inspect first-party code, project-owned configuration, assets, tests, and
documentation relevant to TARGET_PATH. Read the project-root README.md and, if
TARGET_PATH is a subdirectory, its README.md when present. Exclude Drupal core,
third-party code, vendor dependencies, generated code, and unrelated project
areas from the analysis. Describe relevant integrations with dependencies
without treating their internal implementation as project-owned behavior.

The context document must:
- Describe the project or component scope, boundaries, directory structure,
  and major Drupal components.
- Trace implemented behavior and important execution flows from entry points
  to their effects. Cite source paths relative to the workspace root and the
  relevant classes, functions, hooks, plugins, routes, themes, or services.
- Identify integrations, dependencies, configuration, data and entity usage,
  permissions and access checks, validation, error handling, side effects,
  caching, translations, and user-facing behavior where present.
- For themes, include relevant templates, libraries, assets, and rendering
  behavior. For complete sites, include interactions between project-owned
  custom components where they can be verified from the repository.
- Summarize existing tests and the behavior they cover; do not treat missing
  tests as proof that behavior does not exist.
- Clearly distinguish behavior confirmed by code from documentation claims,
  assumptions, and questions that cannot be resolved from the repository.
- Treat source code as authoritative and README files as supporting context.
- Be comprehensive but concise: describe behavior rather than copying source
  code. Do not include secrets or sensitive values.
- Be written in English.

Do not propose improvements or refactoring. Do not modify application code or
anything under openspec/. Create or modify only CONTEXT.md at the OpenSpec
project root. If that file already exists, stop and ask before replacing or
reusing it.

After writing the context, report its path, the areas inspected, and any
unverified behavior or limitations.
```

Review `CONTEXT.md` against the cited source. Correct factual errors and make
sure important uncertainties remain clearly marked before continuing.

#### 4.2 Analyze and approve the capability structure

Using the reviewed context as an index, ask the assistant to identify the
existing capabilities within `TARGET_PATH`. It must still check the source code
and must not create or modify files during this step:

```text
Analyze the existing Drupal implementation within TARGET_PATH in this workspace.
Use the project-root CONTEXT.md as an analysis aid and relevant README.md files
as supporting documentation. Verify findings against the actual source code.

Identify current functional capabilities and group them into cohesive domains
suitable for separate OpenSpec specifications.

Requirements:
- Scope the analysis to TARGET_PATH. If it is a component inside a larger site,
  do not include unrelated site features as capabilities.
- Treat project-owned source code as the source of truth. Do not treat Drupal
  core, third-party modules, vendor dependencies, or generated code as
  project-owned behavior.
- Distinguish confirmed behavior from assumptions or behavior that cannot be
  verified.
- Identify relevant business rules, routes, permissions and access checks,
  input validation, configuration, translations, error conditions, and
  component interactions where applicable.
- For themes, include relevant template rendering, libraries, assets, and
  front-end behavior. For complete sites, include cross-component behavior
  only when supported by repository evidence.
- For each proposed capability, cite paths relative to the workspace root and
  relevant functions, classes, hooks, plugins, templates, or other symbols.
- Group related behavior into the smallest practical set of cohesive
  specifications; avoid duplicate or overly broad capabilities.
- Do not propose improvements, refactoring, or behavior that is not implemented.
- Do not create, edit, or delete any files.

Return a proposed directory structure with one
openspec/specs/<capability>/spec.md per capability. For each, explain its scope,
source evidence, and any unresolved questions. The openspec/ directory is at the
OpenSpec project root.

Wait for my approval before creating or modifying any files.
```

Review the proposed capability boundaries and directory names. Correct omissions
or overlaps, resolve important questions, and explicitly approve the structure
before asking the assistant to write specs. The context file may help locate
source evidence, but it does not replace verification against the implementation.

Before creating files, check whether specifications for any proposed capability
already exist. Ask the assistant to update existing specifications instead of
creating duplicates.

#### 4.3 Create the approved specifications

Only after approving the proposed structure, ask the assistant to create the
initial specification files directly under `openspec/specs/`:

```text
Using the approved capability structure from the previous step, create or update
the initial OpenSpec specification files under openspec/specs/. Create one
spec.md file for each approved capability, using its approved directory path.

Requirements:
- Use the project-root CONTEXT.md as an analysis aid, but re-read and cite the
  relevant source code before documenting each capability.
- Document only behavior currently implemented within TARGET_PATH. Treat
  project-owned source code as authoritative and relevant README.md files as
  supporting context.
- Follow the OpenSpec spec.md format: use a Requirements section, named
  Requirement headings, and named Scenario headings.
- Write requirements as testable statements using SHALL. Write scenarios with
  explicit GIVEN, WHEN, and THEN conditions.
- Cover relevant permissions and access checks, validation rules, configuration,
  translations, error conditions, and component interactions only when
  confirmed by the implementation.
- Do not invent behavior or silently turn assumptions into requirements. List
  anything that cannot be verified in your final report instead.
- Create or edit files only under openspec/specs/. Do not modify application
  code, OpenSpec configuration, change artifacts, or other files.
- Write all specification content in English.

This is a documentation-only task. Preserve the project's existing behavior.
Before finishing, report the files created or updated, any behavior that could
not be confirmed, and confirm that no files outside openspec/specs/ were changed.
```

Creating these initial specs directly is appropriate because they record
verified existing behavior; they do not propose a functional change. Review
each new or updated file against its source evidence. `git diff` shows changes
to tracked files but not new untracked specs, so inspect their contents directly
as well:

```bash
openspec validate --specs --strict
git status --short
git diff -- openspec/specs
```

#### 4.4 Remove the temporary context file

After reviewing the generated specifications and confirming they pass
validation, remove `CONTEXT.md` at the OpenSpec project root if and only if it
was created during this workflow. Do not remove a file that existed before step
4.1. The context is an analysis aid; the durable record of existing behavior is
the reviewed `openspec/specs/` content.

Ask the assistant to remove only that temporary file, then verify the specs
remain in place and the temporary file is gone:

```text
Remove the project-root CONTEXT.md only if it was created as the temporary
context file in this workflow. Do not remove or modify any other file.
Confirm that the temporary file is gone and the OpenSpec specification files
remain unchanged.
```

You do not need to specify the entire application before using OpenSpec. Adopt
it capability by capability, then use a separate change and the
[change workflow](#working-on-a-change) for each new feature, significant fix,
or architectural update.

Check the custom modules and themes maintained by the project for missing or
outdated `translations/<machine_name>.pot` files. Include any required catalog
creation or synchronization in the relevant work; do not modify Drupal core or
third-party extensions to satisfy this base's rules.

## Coding assistant integrations

The repository uses [`AGENTS.md`](AGENTS.md) as the shared instruction entry point
for GitHub Copilot, Codex, and Claude Code. It directs assistants to read
[`openspec/config.yaml`](openspec/config.yaml), including for work outside
OpenSpec workflows. Copilot's instruction file is only a bridge to `AGENTS.md`.
Keep detailed shared rules in the configuration.

Instruction files do not install or authenticate the assistants and do not
replace installing their OpenSpec skills. Install and sign in to your chosen
assistant separately, then run its setup command below from the repository root.
The `--scope project` option keeps skills in the repository so they can be
versioned and shared.

Before initialization in an existing project, save customized instruction files
and legacy OpenSpec files: setup can migrate or remove older generated content.
Review its changes and do not use `--force` to resolve conflicts.

### GitHub Copilot

- **Instruction entry point:**
  [`.github/copilot-instructions.md`](.github/copilot-instructions.md).
- **Purpose:** give repository guidance to supported Copilot coding features,
  including GitHub Copilot in VS Code, by directing them to the shared
  [`AGENTS.md`](AGENTS.md).
- **OpenSpec setup:**

  ```bash
  openspec init --tools github-copilot --scope project
  ```

Reload the editor or start a new assistant session if skills are not discovered.
The Markdown link is a reference, not a guaranteed automatic import across all
Copilot clients. Confirm that `AGENTS.md` and the shared configuration were read;
attach them or explicitly request that the assistant read them if necessary.
In chat, ask for a workflow by name, for example:

```text
Use openspec-propose to plan a change named add-editorial-workflow.
```

### OpenAI Codex

- **Instruction entry point:** [`AGENTS.md`](AGENTS.md) at the repository root.
- **Purpose:** provide project guidance to Codex; more specific instructions
  may apply when working in directories with their own agent instruction files.
- **OpenSpec setup:**

  ```bash
  openspec init --tools codex --scope project
  ```

Start a new Codex session in the project. Invoke the skill using Codex's syntax,
or ask for it in plain language:

```text
$openspec-propose add-editorial-workflow
```

This is a chat instruction, not a shell command. See the
[Codex instruction discovery guide](https://developers.openai.com/codex/guides/agents-md)
for how repository and directory-level instructions are loaded.

### Claude Code

- **Instruction entry point:** [`AGENTS.md`](AGENTS.md) in compatible sessions.
- **Purpose:** reuse the same shared guidance without maintaining a second
  detailed rule set for Claude.
- **OpenSpec setup:**

  ```bash
  openspec init --tools claude --scope project
  ```

Claude Code v2.1.277 and later can read `AGENTS.md` directly in supported
sessions when no project `CLAUDE.md` or `CLAUDE.local.md` takes precedence.
For older versions or sessions using `CLAUDE.md`, create that file at the
repository root or add this import to an existing root-level `CLAUDE.md`,
preserving its other instructions:

```text
@AGENTS.md
```

Start a new Claude Code session and invoke the workflow in chat:

```text
/openspec-propose add-editorial-workflow
```

See [Claude Code's instruction loading rules](https://code.claude.com/docs/en/memory#agents-md)
for supported sessions and settings. This integration is for Claude Code, not
automatic repository instruction loading in the Claude web application.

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
The exact commands depend on the tooling configured in your project; this base does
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

## Further reading

- [Official documentation](https://openspec.dev/docs)
- [Quickstart](https://openspec.dev/docs/quickstart)
- [CLI reference](https://openspec.dev/docs/cli)
- [Supported coding assistants](https://openspec.dev/docs/supported-tools)
