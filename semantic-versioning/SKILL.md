---
name: semantic-versioning
description: Choose, validate, compare, and apply Semantic Versioning 2.0.0 releases from public API compatibility evidence. Use when deciding a MAJOR, MINOR, or PATCH bump, handling 0.y.z or prerelease versions, checking precedence, planning deprecations, recovering from an incorrect release, or preparing a software release.
---

# Semantic Versioning 2.0.0

## Purpose

Use this skill to select and explain software versions according to Semantic Versioning 2.0.0. Base every decision on the effect a change has on consumers of the declared public API.

The authoritative specification is https://semver.org/spec/v2.0.0.html. Consult it when a rule is disputed or when this skill does not settle a case.

## Core rule

A normal version has the form:

```text
MAJOR.MINOR.PATCH
```

For a stable release line:

- Increment **MAJOR** for a backward incompatible public API change. Reset MINOR and PATCH to `0`.
- Increment **MINOR** for backward compatible public API functionality. Reset PATCH to `0`.
- Increment **MINOR** when public API functionality is marked deprecated.
- Increment **PATCH** when the release contains only backward compatible bug fixes.

Use the highest-impact change in the release to select the bump. A release containing one breaking change, several features, and many fixes is still a MAJOR release.

## Workflow

### 1. Identify the release unit

Determine what is being versioned: a package, library, application, API, plugin, model, skill, or another independently consumed artifact.

If several artifacts are released independently, version each artifact according to its own public API and release history. Do not assume one repository-wide version applies to every artifact.

### 2. Establish the baseline

Find the latest released version using the strongest available evidence:

1. Package registry or release service
2. Published release notes
3. Version tags
4. Changelog
5. Version fields in manifests and metadata

Do not assume a version found in a manifest has been released. Distinguish the latest published version from a pending or development version.

### 3. Identify the public API

Determine what consumers are promised they can rely on. Depending on the artifact, the public API may include:

- Exported functions, classes, types, and modules
- HTTP endpoints, request and response schemas, status codes, and error contracts
- Command-line commands, flags, exit codes, and output formats
- Configuration keys, defaults, and validation behavior
- File formats, database schemas exposed to consumers, and migration behavior
- Events, callbacks, plugin interfaces, and extension points
- Documented behavior, compatibility guarantees, and supported platforms

Internal implementation details are not normally part of the public API. Undocumented behavior requires judgment: consider whether it was documented elsewhere, intentionally exposed, widely depended upon, or reasonably understood as supported.

### 4. Read project policy

Check for a project-specific versioning or deprecation policy before applying generic convention.

Follow a stricter project policy when it does not conflict with Semantic Versioning. If the project policy conflicts with Semantic Versioning 2.0.0, identify the conflict instead of silently calling the result SemVer-compliant.

### 5. Classify every relevant change

Classify changes by consumer impact, not by commit prefix, diff size, implementation difficulty, or the author's intention alone.

Ask these questions in order:

1. Does any change break the declared public API or require consumers to change their code, configuration, data, or deployment?
2. Does any change add backward compatible public API functionality?
3. Does any change deprecate public API functionality?
4. Are the remaining changes only backward compatible bug fixes or internal changes?

For a stable release line, a yes to question 1 means MAJOR. Otherwise, a yes to question 2 or 3 means MINOR. Otherwise, PATCH is appropriate when the release contains qualifying fixes.

Conventional Commit prefixes such as `feat:`, `fix:`, and `BREAKING CHANGE:` are useful evidence, but they do not replace inspection of the actual public API effect.

### 6. Calculate the next version

Examples:

```text
1.2.3 + breaking change  -> 2.0.0
1.2.3 + new feature      -> 1.3.0
1.2.3 + deprecation      -> 1.3.0
1.2.3 + bug fix only     -> 1.2.4
```

Include lower-impact changes in the selected release. For example, a MINOR release may also contain bug fixes, and a MAJOR release may also contain features and fixes.

### 7. Explain the decision

Report:

- Current released version
- Proposed version
- Bump type
- Highest-impact change controlling the decision
- Public API surface affected
- Important assumptions or unresolved compatibility questions
- Whether the next step is only a recommendation, editing version files, tagging, or publishing

Do not present a version as certain when the public API or latest released baseline is unknown. State the assumption that would change the result.

## Initial development: 0.y.z

Version `0.y.z` is for initial development. The public API is not stable, and anything may change.

- Start at `0.1.0` when a project has no established version.
- Increment MINOR for each subsequent initial-development release when following the Semantic Versioning FAQ literally.
- Follow a documented ecosystem or project convention for `0.y.z` when one exists, and state that convention explicitly.
- Do not claim that Semantic Versioning itself prescribes separate breaking, feature, and fix increments before `1.0.0`; it does not.

Recommend `1.0.0` when the software is used in production, has a stable public API, or has users who depend on backward compatibility. Planned future features are not a reason to delay `1.0.0`.

## Version syntax

MAJOR, MINOR, and PATCH must be non-negative integers without leading zeroes.

Valid:

```text
0.1.0
1.0.0
1.10.0
2.3.4
```

Invalid:

```text
1.2
01.2.3
1.02.3
1.2.3.4
```

`v1.2.3` is not itself a semantic version. The `v` prefix is commonly used in tags and display labels, while the semantic version is `1.2.3`. Store the unprefixed form in version fields unless the target format explicitly requires otherwise.

### Prerelease versions

Append prerelease identifiers after a hyphen:

```text
1.0.0-alpha
1.0.0-alpha.1
1.0.0-beta.11
2.0.0-rc.1
```

Rules:

- Identifiers are separated by dots.
- Each identifier contains only ASCII letters, digits, and hyphens.
- Identifiers must not be empty.
- Numeric identifiers must not contain leading zeroes.
- A prerelease has lower precedence than the associated normal version.
- A prerelease does not carry the same compatibility expectation as the normal release.

Use prereleases for alpha, beta, and release-candidate builds leading to a planned normal version.

### Build metadata

Append build metadata after a plus sign:

```text
1.0.0+build.5
1.0.0-rc.1+exp.sha.5114f85
```

Rules:

- Identifiers are separated by dots.
- Each identifier contains only ASCII letters, digits, and hyphens.
- Identifiers must not be empty.
- Build metadata is ignored when determining precedence.
- Do not use build metadata to imply that one build is newer or higher precedence than another.

### Validation expression

Use this regular expression for syntax validation:

```text
^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-((?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\.(?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\+([0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?$
```

Syntax validity does not prove that a version is the correct next release. Check release history and compatibility meaning separately.

## Precedence

Compare versions as follows:

1. Compare MAJOR numerically.
2. If equal, compare MINOR numerically.
3. If equal, compare PATCH numerically.
4. If the normal versions are equal, a version with a prerelease has lower precedence than the normal version.
5. Compare prerelease identifiers from left to right:
   - Numeric identifiers compare numerically.
   - Alphanumeric identifiers compare lexically in ASCII order.
   - Numeric identifiers have lower precedence than alphanumeric identifiers.
   - If all preceding identifiers are equal, the larger identifier set has higher precedence.
6. Ignore build metadata.

Example order:

```text
1.0.0-alpha
< 1.0.0-alpha.1
< 1.0.0-alpha.beta
< 1.0.0-beta
< 1.0.0-beta.2
< 1.0.0-beta.11
< 1.0.0-rc.1
< 1.0.0
```

Remember that `1.10.0` has higher precedence than `1.9.0` because version components compare numerically, not as strings.

## Dependency updates

Classify dependency updates by their effect on consumers:

- PATCH when the update fixes a bug and does not change the public API.
- MINOR when it adds backward compatible public API functionality.
- MAJOR when it makes the public API backward incompatible or requires consumer changes.

Also consider whether the dependency is exposed through public types, configuration, runtime requirements, supported platforms, or observable behavior. A nominally internal dependency can still create a breaking change if consumers must change how they build, deploy, or run the software.

## Deprecation

When deprecating public API functionality:

1. Update the documentation to identify the deprecated functionality.
2. Provide a replacement or migration path when one exists.
3. Ship at least one MINOR release containing the deprecation.
4. Remove the functionality only in a later MAJOR release.

Do not remove public API functionality in a MINOR or PATCH release merely because it was previously marked deprecated. Removal is still a breaking change.

## Released versions are immutable

Once a version has been released, do not modify its contents.

If a mistake is found, publish a corrected version with a new version number. Do not silently replace release artifacts, move a published tag, or reuse a version for different contents.

### Accidental breaking change in a MINOR release

When a backward incompatible change is accidentally released as MINOR:

1. Fix the problem promptly.
2. Publish a new MINOR release that restores backward compatibility when practical.
3. Document the offending version.
4. Inform affected users.

### Accidental breaking change in a PATCH release

Use judgment based on consumer impact. Restoring the documented behavior may be correct, but if a large audience has already adapted to the accidental behavior, a MAJOR release may communicate the change more honestly.

Explain the tradeoff. Do not hide a breaking change behind a smaller bump.

## Applying a version bump

When asked only which version to use, recommend the version without editing files.

When asked to apply a bump:

1. Inspect all version-bearing files, including manifests, metadata, documentation examples, changelog headings, and release configuration.
2. Prefer the project's release tooling over manually editing generated files.
3. Preview the change or use a dry run when supported.
4. Update the changelog with breaking changes, deprecations, migration steps, features, and fixes in clearly separated sections.
5. Verify that every intended location contains the new version.
6. Run relevant tests or validation commands when available.
7. Show the resulting diff or summarize exactly what changed.

Calculating or applying a version bump does not by itself authorize committing, tagging, pushing, publishing, or creating a release. Perform those actions only when the user explicitly requests them.

## Decision examples

### Breaking API change

Current version: `1.4.2`

Change: Remove a documented configuration option and require a replacement.

Decision: `2.0.0`, because consumers must change their configuration.

### Backward compatible feature

Current version: `1.4.2`

Change: Add an optional parameter while preserving all existing calls and behavior.

Decision: `1.5.0`, because the public API gains functionality without breaking existing consumers.

### Deprecation

Current version: `1.4.2`

Change: Mark an endpoint deprecated but continue supporting it.

Decision: `1.5.0`, because deprecation requires at least a MINOR bump.

### Bug fix

Current version: `1.4.2`

Change: Correct an incorrect result so the implementation matches its documented contract.

Decision: `1.4.3`, because the release contains only a backward compatible bug fix.

### Mixed release

Current version: `1.4.2`

Changes: Add a feature, fix three bugs, and remove a public function.

Decision: `2.0.0`, because the breaking removal controls the bump.

## Output template

Use this structure when recommending a release version:

```text
Current version: 1.4.2
Proposed version: 1.5.0
Bump: MINOR

Reason:
- Added backward compatible public API functionality: <feature>.
- No breaking public API changes were found.
- Included bug fixes do not require a separate PATCH release.

Assumptions:
- <Any assumption about the public API or release baseline.>

Next step:
- <Recommendation only, edit version files, tag, or publish, according to the request.>
```

## Guardrails

- Do not choose a bump from commit messages alone when the actual changes can be inspected.
- Do not call an internal refactor breaking without evidence of consumer impact.
- Do not call a change non-breaking merely because it was intended as a bug fix.
- Do not use PATCH for a new public feature.
- Do not use MINOR for a breaking public API change in a stable release line.
- Do not modify or reuse a released version.
- Do not treat build metadata as precedence.
- Do not treat a `v` prefix as part of the semantic version.
- Do not publish, tag, push, or release unless explicitly instructed.
- State uncertainty when the public API, compatibility effect, or latest released version cannot be established.
