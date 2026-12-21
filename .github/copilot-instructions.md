
# GitHub Copilot Instructions

## 1. Project Overview

This repository is a reusable OpenSpec base for custom Drupal modules, custom themes, and complete Drupal projects. Do not assume a specific project type.

When adapting this base to a specific project, define the intended project type, supported Drupal core versions, and scope in `openspec/config.yaml`. Maintain compatibility with Drupal 10 and later supported versions unless requirements explicitly restrict support.

Apply these instructions to the components involved. Do not introduce module-, theme-, or site-specific structures unless needed.

All generated, modified, and reviewed code MUST comply with the official Drupal coding standards and Drupal API documentation standards.

These instructions apply to all development activities, including new features, bug fixes, refactoring, testing, code reviews, and documentation updates.

## 2. Language Requirements

- English is the mandatory language for the entire project.
- Use American English spelling consistently.
- All source code, identifiers, comments, documentation, specifications, proposals, designs, tasks, and commit messages MUST be written in English.
- All user-facing strings MUST be written in English and use Drupal's translation APIs where applicable.
- Never introduce another language into project artifacts unless explicitly required for localization.
- Use descriptive and consistent English naming conventions.

### Translation Catalogs

- Every custom module or theme MUST contain a `translations` directory with a `<machine_name>.pot` file, even if it has no translatable strings yet.
- Each POT file MUST include all translatable source strings defined within its own module or theme, including PHP, JavaScript, Twig, and Drupal YAML translation sources where applicable.
- Preserve translation contexts, plural forms, placeholders, and source references when extracting strings.
- Whenever translatable strings are added, changed, or removed, update the corresponding POT file as part of the same implementation.
- Keep catalogs scoped to their owning module or theme; do not include strings belonging to Drupal core or third-party dependencies.
- Verify that affected POT files cover all current translatable strings in their owning module or theme and contain no stale entries.
- All future OpenSpec changes MUST preserve these requirements and keep affected POT files synchronized with their source strings.

## 3. Drupal Coding Standards

- Follow the official Drupal coding standards for PHP, JavaScript, YAML, Twig, CSS, and other applicable technologies.
- Follow Drupal naming conventions for classes, methods, functions, variables, services, plugins, hooks, and configuration files.
- Respect Drupal's established architecture and extension mechanisms.
- Prefer Drupal core APIs and established patterns over custom implementations.
- Avoid deprecated APIs and ensure compatibility with all supported Drupal core versions.
- Follow PSR-4 autoloading conventions and Drupal namespace requirements.
- Use appropriate PHP type declarations compatible with Drupal APIs.
- Keep implementations simple, maintainable, reusable, and testable.

Official references:

- https://www.drupal.org/docs/develop/standards
- https://www.drupal.org/docs/develop/standards/php
- https://www.drupal.org/docs/develop/standards/javascript
- https://www.drupal.org/docs/develop/standards/documenting-your-project

## 4. PHPDoc Requirements

Complete and accurate PHPDoc documentation is MANDATORY for all applicable PHP elements.

### General Rules

- Follow Drupal's official PHP documentation standards.
- Document classes, interfaces, traits, methods, functions, properties, constants, and hooks as required by Drupal standards.
- Provide meaningful summaries describing purpose and behavior.
- Include appropriate `@param`, `@return`, `@throws`, `@var`, and other relevant annotations when required.
- Document non-obvious behavior, side effects, exceptions, and important implementation constraints.
- Use Drupal's recommended documentation conventions for overridden and inherited methods.
- Avoid redundant annotations when Drupal standards recommend omitting them.
- Never generate empty, placeholder, misleading, or outdated documentation.

### Documentation Maintenance

- PHPDoc MUST be created together with new PHP code.
- PHPDoc MUST be updated whenever the documented implementation changes.
- Changes to method signatures, parameters, return values, exceptions, or behavior MUST trigger a review of the associated PHPDoc.
- Documentation MUST accurately describe the final implementation.
- Never consider a PHP implementation complete while its required PHPDoc is missing or outdated.

## 5. JSDoc Requirements

Complete and accurate JSDoc documentation is MANDATORY for all applicable JavaScript elements.

### General Rules

- Follow Drupal's official JavaScript coding and documentation standards.
- Document functions, methods, classes, parameters, return values, callbacks, and relevant events.
- Use appropriate `@param`, `@returns`, `@throws`, `@type`, and other relevant annotations.
- Document Drupal behaviors, including their purpose and lifecycle when applicable.
- Describe important side effects and non-obvious behavior.
- Avoid redundant or unnecessary annotations.
- Never generate placeholder, misleading, or outdated documentation.

### Documentation Maintenance

- JSDoc MUST be created together with new JavaScript code.
- JSDoc MUST be updated whenever the documented implementation changes.
- Changes to function signatures, parameters, return values, callbacks, or behavior MUST trigger a review of the associated JSDoc.
- Never consider a JavaScript implementation complete while its required JSDoc is missing or outdated.

## 6. Dependency Injection and Services

- Prefer dependency injection over static service container access wherever supported.
- Avoid `\Drupal::service()`, `\Drupal::entityTypeManager()`, and similar static calls when dependency injection is available.
- Use constructor injection for services and appropriate factories or container injection patterns for Drupal plugins, controllers, and forms.
- Define custom services in the appropriate `*.services.yml` files.
- Use interfaces for injected dependencies when appropriate.
- Do not introduce unnecessary service dependencies.
- Keep service responsibilities clearly separated.
- Follow Drupal's established service container conventions.

## 7. Drupal Architecture

- Follow Drupal's recommended architecture and established practices for the modules, themes, or site-level components being developed, including theme templates, libraries, assets, configuration, and site-level dependencies where applicable.
- Use Drupal hooks, services, plugins, event subscribers, forms, routes, and entities according to their intended purposes.
- Prefer existing Drupal APIs over custom infrastructure.
- Respect Drupal's entity and field APIs.
- Use the Configuration API for deployable configuration and the State API only for appropriate environment-specific state.
- Respect Drupal's render arrays and caching architecture.
- Use cache contexts, cache tags, and max-age correctly.
- Follow Drupal's translation and localization mechanisms.
- Avoid unnecessary dependencies and tightly coupled implementations.
- Preserve backward compatibility unless a breaking change is explicitly approved.

## 8. Security and Access Control

- Follow Drupal's official security best practices.
- Validate input and escape output appropriately using Drupal APIs.
- Enforce permissions and entity access checks.
- Use Drupal's database abstraction layer and parameterized queries.
- Explicitly configure entity query access checks where required.
- Protect against XSS, SQL injection, CSRF, and unauthorized access.
- Do not hardcode passwords, API keys, tokens, or other sensitive information.
- Do not expose confidential data in logs or error messages.
- Follow Drupal's file handling and private file system security practices.

## 9. JavaScript Development

- Follow Drupal's JavaScript coding standards.
- Prefer modern JavaScript supported by the target Drupal versions.
- Use Drupal behaviors when integrating JavaScript with Drupal-rendered content.
- Use `once()` where necessary to prevent duplicate initialization.
- Avoid unnecessary jQuery dependencies.
- Use Drupal's translation mechanisms for user-facing JavaScript strings.
- Define JavaScript dependencies through Drupal library definitions.
- Keep JavaScript modular and maintainable.
- Include and maintain complete JSDoc documentation.

## 10. Testing and Code Quality

- Write automated tests for relevant functionality.
- Use Drupal's recommended testing frameworks.
- Select Unit, Kernel, Functional, or FunctionalJavascript tests according to the behavior being tested.
- Include tests for relevant edge cases, permissions, validation, and error handling.
- Use Drupal Coder and PHP_CodeSniffer to validate PHP coding standards.
- Apply both `Drupal` and `DrupalPractice` standards.
- Use ESLint configured with Drupal's JavaScript standards.
- Fix coding standard violations introduced by the implementation.
- Never claim that tests or validation tools passed unless they were actually executed.
- Report validation failures and unavailable tools explicitly.

## 11. Documentation and Maintenance

Documentation is a mandatory part of every implementation.

- Maintain PHPDoc and JSDoc continuously.
- Update README files when installation, configuration, or usage changes.
- Document public APIs, services, hooks, plugins, and important architectural decisions.
- Keep documentation consistent with the implemented behavior.
- Update affected documentation in the same change as the source code.
- Avoid unnecessary comments that merely repeat obvious code behavior.
- Prefer meaningful documentation explaining intent, contracts, constraints, and non-obvious behavior.

## 12. OpenSpec Workflow

This project uses OpenSpec for Spec-Driven Development.

- Follow the specifications and approved designs maintained in the `openspec/` directory.
- Use OpenSpec for new features, significant changes, and architectural modifications.
- Review existing specifications before modifying related functionality.
- Do not implement functionality that contradicts approved specifications.
- Identify ambiguities or conflicting requirements before implementation.
- Keep specifications synchronized with the final implementation.
- State whether each proposal affects custom modules, custom themes, site-level functionality, or a combination of these.
- Identify affected theme templates, libraries, assets, configuration, and site-level dependencies in technical designs where applicable.
- Include documentation and testing requirements in implementation tasks.
- For changes affecting translatable strings or creating modules or themes, include testable requirements and implementation tasks for creating or updating the corresponding `translations/<machine_name>.pot` files and verifying their synchronization.
- Respect all project-wide rules defined in `openspec/config.yaml`.
- Treat OpenSpec specifications as the source of truth for approved functional requirements.

## 13. Implementation Workflow

For every development task:

1. Analyze the existing implementation and relevant OpenSpec specifications.
2. Identify affected Drupal APIs, services, components, and dependencies.
3. Confirm compatibility with the supported Drupal versions.
4. Implement the requested functionality following Drupal coding standards.
5. Create or update all applicable PHPDoc and JSDoc documentation.
6. Add or update relevant automated tests.
7. Run applicable coding standards checks.
8. Execute relevant automated tests when the environment supports them.
9. Review security, permissions, caching, translations, and backward compatibility. Create or update each affected module's or theme's `translations/<machine_name>.pot` file as required, and verify that it remains synchronized with its source strings.
10. Update affected project documentation.
11. Report the implemented changes and verification results.

## 14. Definition of Done

A development task MUST NOT be considered complete unless:

- The implementation satisfies the approved requirements.
- All modified code follows Drupal coding standards.
- All required PHPDoc and JSDoc documentation is complete and accurate.
- Relevant automated tests have been added or updated.
- Applicable validation tools have been executed when available.
- No known coding standard violations introduced by the task remain unresolved.
- Security, access control, and caching have been considered.
- Every custom module or theme created by the change contains its own `translations/<machine_name>.pot` file, even if it has no translatable strings yet.
- Affected POT files include all current translatable strings from their owning module or theme, preserve contexts, plural forms, placeholders, and source references, and contain no stale or third-party entries.
- Project documentation and OpenSpec specifications are consistent with the implementation.
- Any tests or validations that could not be executed have been clearly reported.

## 15. Mandatory Principles

- Drupal coding standards are mandatory, not optional.
- Complete and accurate PHPDoc and JSDoc are mandatory.
- Documentation must evolve together with the code.
- English is the only permitted base language for project artifacts.
- Each custom module or theme must maintain its own complete and up-to-date POT catalog.
- Dependency injection is preferred wherever supported.
- Drupal core APIs take precedence over unnecessary custom solutions.
- Security, maintainability, compatibility, and testability must be considered in every implementation.
- Never report unverified work as successfully completed.
