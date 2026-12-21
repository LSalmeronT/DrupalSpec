# Coding Agent Instructions

This repository is a reusable base for custom Drupal modules, custom themes, and
complete Drupal projects. Do not assume a specific project type.

## Shared project guidance

Before any development, review, or documentation task, read and apply
[`openspec/config.yaml`](openspec/config.yaml), especially its `context` section.
It is the authoritative source of detailed project-wide development rules,
including outside OpenSpec workflows. Apply artifact-specific `rules` when
writing the corresponding OpenSpec artifacts.

Review the relevant specifications and approved designs before implementation.
Resolve conflicting or ambiguous requirements before changing code.

Keep detailed rules in the configuration rather than duplicating them here.

## Critical reminders

- Write project artifacts in English and follow official Drupal coding standards.
- Maintain complete, accurate PHPDoc, JSDoc, and affected documentation.
- Keep each custom module's or theme's `translations/<machine_name>.pot`
  synchronized with its translatable strings.
- Use OpenSpec for new features, significant changes, and architectural changes.
- Verify relevant behavior and coding standards; report actual results and
  unavailable checks. Never claim that unexecuted tests passed.
