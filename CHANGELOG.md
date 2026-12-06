# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.8] - 2026-12-06

### Changed

- The shared suite conformance file is split by theme into
  `tests/test_suite_conformance.py` (versioning, the coverage gate, the
  Python floor) and `tests/test_suite_conformance_tooling.py` (shipped
  files, toolchain, CI), each within the 500-line file ceiling and each
  with its own canonical stamp. Every assertion is unchanged;
  `_dev_spec` is split into helpers to bring it under the complexity
  ceilings, and a new check fails if either file goes missing.
- The copy also catches up with the canonical one: the release-workflow
  check accepts a published GitHub release as well as a tag push.
- `tests/test_suite_conformance.py` and
  `tests/test_suite_conformance_tooling.py` take the current canonical
  copies from code-portfolio-compliance (`suite_conformance/`, rolled
  out with `tools/suite_rollout.py`): their docstrings and the
  self-check's failure message now say where to change them. No
  assertion changes.

## [0.0.7] - 2026-12-05

### Changed

- Version moves to `0.0.7` in lockstep with `structured-address-fix-mcp`
  0.0.7. No library code changes.
- Dependency updates folded from Dependabot: pydantic 2.14.4 and
  hypothesis 6.170.28 in `poetry.lock`; ruff 0.17.6, certifi 2026.11.20,
  filelock 4.3.3, poetry 2.5.2 and mkdocs-material 9.8.2 in the
  hash-pinned `requirements/*.txt`. The CI test and lint trees also move
  pydantic from 2.13.4 to 2.14.4, and the test tree hypothesis from
  6.156.6 to 6.170.28 (#52).
- The release SBOM tooling moves to cyclonedx-bom 9.0.2; the release
  job's `cyclonedx-py environment` command is unchanged and still emits
  CycloneDX 1.6 (#48).
- GitHub Actions: CodeQL 4.39.5, cosign-installer 4.1.4, sbom-action
  0.24.4 and scorecard-action 2.6.0 (#51).
- `requirements/build.in` raises its `certifi` floor to 2026.11.20 and
  its `filelock` floor to 4.3.2; `requirements/docs.in` raises `certifi`
  to 2026.11.20 and `mkdocs-material` to 9.8.2 (#52).

### Security

- The Suite Consistency workflow pins `actions/checkout` and
  `actions/setup-python` by commit SHA, like every other workflow here,
  which clears Scorecard's two open Pinned-Dependencies alerts.

## [0.0.6] - 2026-11-05

### Changed

- Version moves to `0.0.6` in lockstep with `structured-address-fix-mcp`
  0.0.6, which was published on 2026-10-04 while this core stayed at
  0.0.4 on PyPI. With both packages on 0.0.6 the scheduled Suite
  Consistency check agrees again, and the server no longer leads its core.
  No code changes beyond the version.

## [0.0.5] - 2026-10-03

### Changed

- Normalized dual licensing to full Apache 2.0 text and added `LICENSES/` tree.
- Added `AGENTS.md` specifying repository invariants and verification gates.
- Added `scripts/verify_versions.py` for version integrity gating.
- Synchronized version bump to `0.0.5` in lockstep with `structured-address-fix-mcp`.

### Security

- The release tooling (`requirements/build.txt`) floors `virtualenv >=
  21.14.13` (GHSA-cx6f-vjhg-g3cc and the PYSEC-2026-4011 to 4014 line; it
  pinned 21.6.1), `filelock >= 4.2.1` (GHSA-9vhv-jxww-xfm5,
  GHSA-567q-5qvw-pf92, GHSA-v4x8-3wr5-3wq8; it pinned 3.30.3), `urllib3 >=
  2.8.0` and `certifi >= 2026.10.19` (PYSEC-2026-4320); the docs tree floors
  urllib3 and certifi too. Black moves to 26.10.1 (CVE-2026-114134).
- `requirements/build.in` floors `msgpack >= 1.2.3` (CVE-2026-114613; the
  build tree pinned 1.2.1 through poetry and cachecontrol) and `certifi >=
  2026.10.23`; the docs tree floors `mkdocs-material >= 9.8.0`.
- The release SBOM job points `cyclonedx-py environment` and `pip-licenses`
  at the Poetry venv (`poetry env info --executable`). Run through `poetry
  run`, they described their own interpreter, so the SBOM listed the SBOM
  tooling instead of the runtime set.

## [0.0.4] - 2026-08-29

Adds the benchmark and drift check this repository was missing, and
keeps the pair on one version number.

### Added

- `benches/bench_address_pipeline.py` measures the three stages against
  the shape the November 2026 cutover actually has: screening first,
  fixing second. `classify` is a sub-microsecond shape test meant to run
  over the whole estate; `assess` is single-digit microseconds;
  `remediate` is tens. Two orders of magnitude apart, which is what makes
  a four-million-address portfolio tractable.
- The benchmark also records that cost rises with how broken an address
  is — remediating an unstructured address costs about three times a
  structured one. Nothing degrades pathologically, but an estate's bill
  is set by its worst addresses rather than its average.
- `scripts/check_suite_consistency.py` and a scheduled `Suite
  Consistency` workflow comparing this tree, and
  `structured-address-fix-mcp`, against PyPI.

### Changed

- Version moved to `0.0.4` in step with `structured-address-fix-mcp`.
  The two ship as a pair and are kept on one number deliberately, so the
  bump happens on both even when only one of them changed.

## [0.0.3] - 2026-08-28

### Fixed

- Findings no longer say an unstructured address "is rejected (since 14
  November 2026)". Swift deferred the structured-address cutover on 27
  August 2026 without a replacement date, so the config now exposes
  `ANNOUNCED_CUTOVER`, `BINDING_CUTOVER` (`None` while no date binds) and
  `CUTOVER_DEFERRED_ON`, and `cliff_phrase` returns the whole
  parenthetical. `NOV_2026_CLIFF` stays as a deprecated alias. Severity
  is unchanged (#20).
- The release job's hash-pinned `requirements/build.txt` now carries
  `typing-extensions`, which `anyio` needs, so `pip install
  --require-hashes` no longer refuses the file (#21).

### Changed

- The repository ships `LICENSE-APACHE` and `LICENSE-MIT` for its
  declared Apache-2.0 OR MIT licence (#16).
- The mkdocs-material documentation site is built on pull requests and
  published to GitHub Pages from `main`.
- Dependency and GitHub Actions updates (#5, #6, #11, #12, #13, #14,
  #15, #17, #18).

## [0.0.2] - 2026-07-17

### Changed

- Lockstep release with `structured-address-fix-mcp` 0.0.2. No functional
  changes to the core since 0.0.1.

## [0.0.1] - 2026-07-17

The **initial release**: the core domain model, error taxonomy, and
configuration for ISO 20022 postal-address remediation ahead of the
14 November 2026 CBPR+ / HVPS+ / T2 / CHAPS / Fedwire cliff. This is the
shared engine that `pacs008` and a thin
[`structured-address-fix-mcp`](https://github.com/sebastienrousseau/structured-address-fix-mcp)
server will build on.

### Added

- **Domain layer** (`structured_address_fix.domain`), pure Pydantic v2
  entities with zero I/O:
  - `CanonicalAddress` — the ISO 20022 `PostalAddress27` complex type,
    canonicalized and self-classifying. Field names are snake_case
    translations of the XML element names with `serialization_alias`es that
    speak ISO 20022 back out via `model_dump(by_alias=True)`; per-field maximum
    lengths are enforced as validation invariants; the model is `frozen` and
    `extra="forbid"`. A `classification` computed field returns
    `STRUCTURED` / `HYBRID` / `UNSTRUCTURED` per CBPR+ UG2026.
  - `AddressedParty` — binds a `CanonicalAddress` to its `PartyRole` and a
    JSON pointer locating its `PstlAdr` element.
  - `RiskFinding` + `FindingCode` (SAF001–SAF008) — the stable, wire-facing
    catalogue of compliance risks a policy can raise.
  - `PatchOperation` + `PatchOp` + `RemediationSuggestion` — RFC 6902-shaped,
    reversible edits that record the finding they resolve, the source
    `AdrLine` token, and the deriving heuristic's confidence, so remediation
    is fully explainable.
  - `ValidationReport` + `RemediationResult` — the read-only assessment and
    remediation envelopes.
  - Wire-facing enums: `AddressClassification`, `Severity`, `PartyRole`,
    `MessageType`, `PolicyId`.
- **Error taxonomy** (`structured_address_fix.errors`) — the
  `StructuredAddressError` base plus input, policy, remediation, and
  premium-pack-entitlement subclasses, each carrying a stable `code` and safe
  `context`.
- **Configuration** (`structured_address_fix.config`) — the load-bearing
  `NOV_2026_CLIFF` date constant and the environment-overridable
  `default_policy_id()`.
- **Supply chain** — 100% line + branch coverage gate, mypy `--strict`,
  ruff + black, bandit, interrogate 100% docstring coverage, OpenSSF
  Scorecard, CodeQL, and a release pipeline with SLSA build provenance +
  PEP 740 sigstore attestations and CycloneDX + SPDX + pip-licenses SBOMs.

### Notes

- The built-in policy rulebooks, XML adapters, per-country heuristics, and the
  `assess` / `remediate` services facade are on the v0.0.x roadmap; see
  [`ROADMAP.md`](ROADMAP.md).

[0.0.2]: https://github.com/sebastienrousseau/structured-address-fix/releases/tag/v0.0.2
[0.0.1]: https://github.com/sebastienrousseau/structured-address-fix/releases/tag/v0.0.1
