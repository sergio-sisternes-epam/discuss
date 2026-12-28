# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.0] - 2026-12-29

### Added

- Added the **checkpoint** path for a dated, exhaustive point-in-time index
  of every node in the current discussion.
- Added live-loop options-as-protostars: closed sets actually offered in a
  turn are filed as forming options, with the chosen branch developed and
  unchosen options retained as potential.

### Changed

- Split checkpoint from constellation: checkpoint now routes to its own
  index path, while constellation remains the selective picture of what
  stands.
- Aligned `apm.lock.yaml` with Atlas `v0.15.0` (`08008187`) in the `atlas`
  marketplace, superseding the unreleased Atlas `v0.14.2` refresh.

## [0.5.0] - 2026-09-27

### Changed

- Live discussion memory is the confirmed Atlas of the active project or
  session (shared branch `atlas`, or a dedicated repo already registered
  there). Every turn emits an activation card that names that target.
  `atlas_target: confirmed` requires a human confirmation and a successful
  resolve. Until then the card says `unknown` and nothing is written.
  Explain-only cards say `atlas_target: none`.
- `github.com/sergio-sisternes-epam/discuss-atlas` remains this
  repository's own Atlas. No other project may mount, write, commit, push,
  or open a pull request to it. Public CI does not clone that private store.
  Its mesh entry records `strategy: dedicated`. A missing mesh strategy is
  derived: `shared` when the store id is the active origin, otherwise
  `dedicated`. Origin checks use canonical `host/owner/name`, not a raw
  remote URL.
- Getting-started cards stay `atlas_status: baseline-only` and do not add
  `atlas_reason`.
- Package description now matches the README lede.
- Source and consumer CI register the marketplace and install without a
  GitHub PAT. Public github.com consumers need no credential.

## [0.4.0] - 2026-09-13

### Added

- Added **getting-started** and **help** modules. Getting-started covers
  first-use purpose, prerequisites, companion-store setup (explained, not
  executed), speak / human narration, and the shortest useful first
  journey. Help lists every installed module with no clarification, or
  explains one named module from bundled package references. Help never
  mutates the discussion graph, mounts Atlas, or runs terminate / sprout /
  from-conversation. Optional read-only query of `discuss-atlas` only when
  that store is already resolvable **and** bundled references are
  insufficient. If that retrieval fails, limited help plus the reason.
  Baseline-only help stays complete when the bundled references answer.
  Activation cards carry user intent and `atlas_used`.
- Added GitHub issue and pull request templates.
- Added the 2026 Sergio Sisternes copyright notice to the README license
  section.

### Fixed

- Aligned **from-conversation** persist KVA with the package enum
  (`forming` | `alive`, with exit ramps via **terminate**). Help no longer
  repeats the stale `keep | expand | terminate` symbols.

### Changed

- Refreshed `apm.lock.yaml` to marketplace Atlas `v0.12.0` (`40e11c65`)
  so a normal install no longer rewrites the frozen dependency graph.
  Catalog Atlas in the 0.3.10 notes remains the previous pin.
- Restructured the root README to the family outline (why, install, use,
  modules, related, contributing, license). Extra depth stays in
  `SKILL.md` and `CONTRIBUTING.md`. README Install documents only
  `discuss@atlas`; tagged install stays in CONTRIBUTING.
- Consumer install docs now describe the public marketplace path
  (`discuss@atlas`) on github.com. Direct git tag install remains.
  Public github.com consumers do not need a PAT. The discussion store is
  All Rights Reserved knowledge, not a private GitHub dependency in
  consumer docs.
- Same-repository pull requests now run source, store, and consumer private
  gates. Fork pull requests still never receive `APM_READ_TOKEN` and must be
  reproduced on a trusted internal branch. Release readiness records
  `pr-validated` when those gates succeed.

## [0.3.10] - 2026-09-10

### Changed

- Resolved Atlas through marketplace `atlas` as `name: atlas` /
  `marketplace: atlas` (install identifier `atlas@atlas`) instead of
  marketplace `sergio-sisternes-epam`. Consumers register with
  `apm marketplace add sergio-sisternes-epam/atlas-marketplace --name atlas`.
  Catalog Atlas is `v0.11.2` (`579e809`).
- Source and consumer CI replay marketplace deps with a normal install
  and `apm audit --no-policy --no-fail-fast`. APM 0.30.0 still records
  git coordinates for marketplace plugins, so `--frozen` / `audit --ci`
  cannot pass against `_marketplace/atlas/atlas`.

## [0.3.9] - 2026-09-08

### Changed

- Resolved Atlas through marketplace `sergio-sisternes-epam` as
  `name: atlas` / `marketplace: sergio-sisternes-epam` (install identifier
  `atlas@sergio-sisternes-epam`) instead of git shorthand
  `sergio-sisternes-epam/atlas#v0.8.15`, locking catalog Atlas `v0.9.1`
  (`a1074e5`) and transitive OKF `v0.2.1` (`5246f7b`).
- Required APM CLI `0.30.0` in local setup and CI (`microsoft/apm-action`).

## [0.3.8] - 2026-09-05

### Changed

- Updated the direct Atlas dependency from `v0.8.13` to `v0.8.15`.

### Fixed

- Fetch release tag objects from the remote into an isolated
  `refs/release-tags/` namespace and run release validation against the peeled
  exact-main commit.
- Preserve `v0.3.7` as an immutable failed release attempt after its workflow
  stopped before creating a GitHub Release.

## [0.3.7] - 2026-09-04

### Added

- Added the Discuss skill for durable, agent-maintained discussion graphs,
  including speak, sprout, termination, lint, consolidation, and constellation
  paths.
- Added KVA graph rules, adversarial scenarios, and repository-owned linting.
- Added reproducible APM dependency locking, source and consumer CI, and
  exact-main release-readiness automation.

### Changed

- Migrated the discussion store from the deprecated custom mount to
  `.atlas/github.com/sergio-sisternes-epam/discuss-atlas`.
- Pinned Atlas to `v0.8.13`; Atlas owns the transitive OKF dependency.
- Updated consumer guidance to mount and resolve the private discussion store
  separately from APM package installation.

### Fixed

- Required the human-facing speak path and `speak_loaded` activation receipt.
- Clarified that the discussion store git root is the OKF root.

[Unreleased]: https://github.com/sergio-sisternes-epam/discuss/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/sergio-sisternes-epam/discuss/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/sergio-sisternes-epam/discuss/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/sergio-sisternes-epam/discuss/compare/v0.3.10...v0.4.0
[0.3.10]: https://github.com/sergio-sisternes-epam/discuss/compare/v0.3.9...v0.3.10
[0.3.9]: https://github.com/sergio-sisternes-epam/discuss/compare/v0.3.8...v0.3.9
[0.3.8]: https://github.com/sergio-sisternes-epam/discuss/compare/v0.3.7...v0.3.8
[0.3.7]: https://github.com/sergio-sisternes-epam/discuss/tree/v0.3.7
