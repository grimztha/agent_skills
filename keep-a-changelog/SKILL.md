---
name: keep-a-changelog
description: Create and maintain a human-readable CHANGELOG.md following Keep a Changelog 1.1.0. Use when starting a changelog, adding Unreleased entries, preparing release notes, converting commits or pull requests into notable changes, documenting deprecations or security fixes, marking yanked releases, or auditing an existing changelog.
---

# Keep a Changelog 1.1.0

## Purpose

Use this skill to create and maintain a curated changelog that helps people understand the notable differences between releases.

A changelog is a chronologically ordered list of notable changes for each version of a project. It is written for humans, not machines.

The authoritative guideline for this skill is https://keepachangelog.com/en/1.1.0/. Consult it when a formatting or classification question is not settled here.

## Guiding principles

- Write for users and contributors who need to understand what changed and why it matters.
- Include an entry for every released version.
- Group the same types of changes together.
- Make versions and sections linkable when the hosting platform supports links.
- Put the latest version first.
- Display the release date for every released version.
- Mention Semantic Versioning only when the project actually follows it.
- Keep the changelog consistently updated so readers can treat it as a reliable source of truth.

## File name and location

Name the file `CHANGELOG.md` unless the project already has an established equivalent such as `HISTORY`, `NEWS`, or `RELEASES`.

Place it where users and contributors can easily find it, normally at the project root. For a monorepo or independently released packages, follow the project's established structure and keep each changelog with the artifact it describes.

When editing an existing changelog, preserve its established voice and structure unless the user asks to migrate it to Keep a Changelog format. Correct clear guideline violations without rewriting unrelated history.

## Standard structure

Use this structure for a new changelog:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- New export command for generating monthly reports.

## [1.1.0] - 2026-12-31

### Added

- Saved filters for the reports page.

### Fixed

- Report totals no longer include cancelled orders.

## [1.0.0] - 2026-11-15

### Added

- Initial public release.

[Unreleased]: https://example.com/project/compare/v1.1.0...HEAD
[1.1.0]: https://example.com/project/compare/v1.0.0...v1.1.0
[1.0.0]: https://example.com/project/releases/tag/v1.0.0
```

Remove the Semantic Versioning sentence when the project does not follow Semantic Versioning. Replace example repository links with the project's real links, or omit link references when no suitable public comparison or release URL exists.

Do not invent a repository URL, release date, version, tag, or comparison range.

## Change categories

Use only these six category headings, in this order when more than one is present:

1. `Added` for new features.
2. `Changed` for changes in existing functionality.
3. `Deprecated` for features that will be removed in a future release.
4. `Removed` for features removed in this release.
5. `Fixed` for bug fixes.
6. `Security` for vulnerability fixes or security-relevant changes.

Omit categories that contain no entries for that version. Do not leave empty category headings.

Do not invent additional categories such as `Breaking`, `Performance`, `Documentation`, `Internal`, or `Dependencies` when following this format. Place the change in the closest of the six categories and explain its impact in the entry.

Mark a breaking change clearly inside its category when readers might otherwise miss it:

```markdown
### Removed

- **Breaking:** Removed the legacy `format` option. Use `output_format` instead.
```

## Classifying changes

Classify each notable change by its effect on users:

- Use `Added` when users gain a capability that did not exist before.
- Use `Changed` when existing behavior, defaults, interfaces, requirements, or workflows change.
- Use `Deprecated` when functionality still works but is scheduled or intended for removal.
- Use `Removed` when functionality is no longer available.
- Use `Fixed` when incorrect behavior is corrected.
- Use `Security` when a vulnerability is addressed or a change materially affects security posture.

When more than one category could apply, choose the category that best communicates the user-facing consequence. Avoid duplicating the same change under multiple headings unless separate consequences genuinely need separate entries.

Examples:

- A new command belongs under `Added`.
- A changed default belongs under `Changed`, even if the new default is intended as an improvement.
- An option that still works but will be removed belongs under `Deprecated`.
- An option that no longer works belongs under `Removed`.
- A crash caused by invalid input belongs under `Fixed` when the correction restores expected behavior.
- A dependency update that patches a vulnerability belongs under `Security`; explain the affected component without exposing unnecessary exploit details.

## Deciding what is notable

Include changes that affect how people use, operate, integrate with, upgrade, or depend on the project. Pay special attention to:

- New, changed, deprecated, or removed functionality
- Breaking changes and required migration steps
- Behavior, default, configuration, format, or compatibility changes
- Bug fixes users may have encountered
- Security fixes
- Platform, runtime, dependency, or support-policy changes with user impact
- Performance changes that materially affect users

Usually omit noise such as merge commits, formatting-only edits, test-only changes, internal renames, routine refactoring, and documentation corrections with no user impact.

Do not omit an important change merely because it was implemented internally. If users can observe the effect or must act during an upgrade, document it.

Apply the inclusion standard consistently. A changelog that records only some important changes can mislead readers into believing unlisted behavior did not change.

## Writing entries

Write entries for people deciding whether and how to upgrade.

Each entry should:

- Describe the notable difference, not every implementation step.
- Name the affected feature, command, option, interface, or workflow.
- Explain the user-visible effect when it is not obvious.
- Include migration or replacement instructions for breaking, deprecated, and removed functionality.
- Be understandable without reading the commit history.
- Avoid internal ticket shorthand unless it is linked and meaningful to readers.
- Avoid marketing claims that do not explain what changed.

Prefer clear, specific statements:

```markdown
### Changed

- Report exports now use UTC timestamps by default. Set `export_timezone`
  to preserve the previous local-time behavior.
```

Avoid vague or commit-like entries:

```markdown
### Changed

- Update export logic.
- Refactor timestamp handling.
- Merge pull request #482.
```

Consolidate related commits and pull requests into one entry when they produce one notable user-facing change. Split entries when users need to understand separate effects or take separate actions.

Links to issues, pull requests, advisories, or migration guides may support an entry, but the entry itself should still communicate the important change.

## Maintaining Unreleased

Keep an `Unreleased` section at the top, above the latest release.

Add notable changes to `Unreleased` as they are made so readers can see what may appear in the next release and maintainers do not have to reconstruct the release from history later.

Use the same six categories inside `Unreleased`. Omit empty categories.

Do not assign `Unreleased` a version number or release date before the release is actually made.

When work is reverted before release, remove or revise its `Unreleased` entry so the section describes the current unreleased state rather than abandoned work.

## Preparing a release

When preparing a changelog for a release:

1. Confirm the version number and actual release date.
2. Review the `Unreleased` entries for accuracy, completeness, duplication, and correct categories.
3. Check recent commits, pull requests, issues, and release scope for notable changes missing from `Unreleased`.
4. Move the release entries from `Unreleased` into a new version section directly below a fresh empty `Unreleased` heading.
5. Format the heading as `## [VERSION] - YYYY-MM-DD`.
6. Keep versions in reverse chronological order, latest first.
7. Update comparison links for `Unreleased` and the new version when links are used.
8. Verify that deprecations, removals, breaking changes, migration steps, and security fixes are easy to find.
9. Do not tag, publish, push, or create a release unless the user explicitly asks for those actions.

Example transition:

Before release:

```markdown
## [Unreleased]

### Added

- Saved filters for the reports page.

## [1.0.0] - 2026-11-15
```

After release:

```markdown
## [Unreleased]

## [1.1.0] - 2026-12-31

### Added

- Saved filters for the reports page.

## [1.0.0] - 2026-11-15
```

## Dates

Use ISO 8601 calendar dates in `YYYY-MM-DD` format:

```markdown
## [1.1.0] - 2026-12-31
```

Do not use ambiguous regional formats such as `12/31/2026` or `31/12/2026`.

Use the actual release date. If the date is not known, ask for it or leave a clearly marked placeholder only when drafting. Never invent a release date to complete the format.

## Version headings and links

Use bracketed version headings so they can be linked:

```markdown
## [Unreleased]
## [1.1.0] - 2026-12-31
## [1.0.0] - 2026-11-15
```

When the project host supports comparison links, define them at the bottom of the file:

```markdown
[Unreleased]: https://example.com/project/compare/v1.1.0...HEAD
[1.1.0]: https://example.com/project/compare/v1.0.0...v1.1.0
[1.0.0]: https://example.com/project/releases/tag/v1.0.0
```

Adapt tag names and URL patterns to the project's real repository. A version heading may omit the `v` prefix even when the corresponding Git tag uses it.

Verify that every reference link points to the intended version or comparison range. Update the `Unreleased` comparison after each release.

## Deprecations, removals, and breaking changes

Make upgrade risk painfully clear.

For a deprecation, state:

- What is deprecated
- What should be used instead
- When or in which version removal is planned, if known

For a removal or breaking change, state:

- What no longer works
- What replaces it
- What users must change before or during upgrade

A reader should be able to upgrade to a version that announces a deprecation, remove the deprecated usage, and then upgrade to the version where the removal occurs.

If nothing else is documented, document deprecations, removals, and breaking changes.

## Security entries

Place vulnerability fixes under `Security`.

State the affected component and the practical effect of the fix. Link to a security advisory when one is available and safe to publish.

Do not include exploit instructions or sensitive details that would put users at risk before they can upgrade. Follow the project's disclosure policy when one exists.

Do not hide a security fix under `Fixed` or `Changed` when readers need to recognize its urgency.

## Yanked releases

Keep yanked releases in the changelog. A yanked release was pulled because of a serious bug, security issue, or similar problem, and readers need to know it existed.

Mark it in the version heading:

```markdown
## [0.0.5] - 2014-12-13 [YANKED]
```

Explain under the appropriate category why the release was yanked and which version users should use instead, when that information is known and safe to publish.

## Generating entries from commits or pull requests

Do not copy a commit log or pull-request list directly into the changelog. Commit history documents implementation steps and often contains merges, obscure titles, reverts, and internal noise. A changelog documents the noteworthy difference between releases.

When source material consists of commits, pull requests, issues, or diffs:

1. Identify the version range or unreleased scope.
2. Inspect the actual changes rather than relying only on titles.
3. Group related work into user-facing changes.
4. Remove merges, reverts that cancel unreleased work, formatting, tests, and internal noise unless they have notable user impact.
5. Classify each remaining change into one of the six categories.
6. Rewrite entries in clear language for users.
7. Flag uncertain impact, missing migration details, and possible breaking changes instead of guessing.
8. Cross-check deprecations, removals, security fixes, and compatibility changes against the source material.

Automated release-note generators may provide a draft or checklist, but review and curate the result before treating it as a changelog.

## Changelog versus hosted release notes

Keep the changelog in the project so it remains portable and discoverable outside any single hosting service.

Hosted release notes may summarize or link to the relevant changelog section. Avoid maintaining two divergent sources of truth. When both exist, decide which one is authoritative and keep the other consistent with it.

Do not assume a generated hosted release page replaces `CHANGELOG.md`.

## Rewriting and correcting history

Improve an existing changelog when releases or notable changes are missing, entries are unclear, or a breaking change was not documented.

When correcting history:

- Add missing versions in reverse chronological order.
- Use verified release dates.
- Preserve accurate historical information.
- Clarify deprecations, removals, breaking changes, and yanked releases.
- Avoid silently deleting inconvenient or embarrassing entries.
- Distinguish a documentation correction from a change to the software itself.

Do not fabricate historical entries when the underlying release information cannot be verified. Mark uncertainty for the maintainer to resolve.

## Auditing an existing changelog

When asked to review or fix a changelog, check:

- The file is easy to find and normally named `CHANGELOG.md`.
- The introduction identifies the format and states Semantic Versioning adherence only when true.
- `Unreleased` is at the top.
- Every released version has an entry.
- Versions are latest first.
- Every released version displays a `YYYY-MM-DD` date.
- Only the six standard categories are used.
- Categories appear in the standard order and empty categories are omitted.
- Entries are curated for humans rather than copied from commit logs.
- Notable changes are included consistently.
- Deprecations, removals, breaking changes, and migration steps are prominent.
- Security fixes are under `Security`.
- Yanked releases remain listed and marked `[YANKED]`.
- Version headings and comparison links resolve to the intended releases.
- Entries explain user impact without requiring readers to inspect commits.

Report problems with the affected version or section and propose corrected text. Edit the file only when the user asks for changes or the task clearly authorizes editing.

## Complete category example

The following example shows all six categories. Real releases should include only categories that contain entries.

```markdown
## [2.0.0] - 2026-12-31

### Added

- Saved filters for the reports page.

### Changed

- Report exports now use UTC timestamps by default.

### Deprecated

- The `legacy_export` command is deprecated. Use `export` instead.

### Removed

- **Breaking:** Removed the `format` option. Use `output_format` instead.

### Fixed

- Report totals no longer include cancelled orders.

### Security

- Fixed a session handling vulnerability in the reports API.
```

## Output expectations

When creating a changelog, provide the complete file content or write `CHANGELOG.md` in the requested location.

When adding entries, show the exact section changed and explain any classification judgment that was not obvious.

When preparing release notes from existing material, identify:

- Version and release date used
- Source range reviewed
- Entries added, moved, merged, or omitted
- Breaking, deprecated, removed, and security changes
- Missing information or uncertain classifications

Do not claim a release was published merely because its changelog section was prepared.

## Guardrails

- Do not dump commit logs into the changelog.
- Do not invent versions, dates, links, features, fixes, or migration paths.
- Do not omit deprecations, removals, breaking changes, or security fixes.
- Do not use ambiguous regional date formats.
- Do not leave empty category headings.
- Do not add nonstandard categories when following Keep a Changelog 1.1.0.
- Do not claim Semantic Versioning adherence unless the project follows it.
- Do not delete yanked releases from history.
- Do not treat hosted generated release notes as a portable changelog.
- Do not tag, publish, push, or release unless explicitly instructed.
- Preserve established project conventions when they do not conflict with the guideline.
