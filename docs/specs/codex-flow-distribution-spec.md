
# Codex Flow Distribution System (v1)

**Status**: Draft (2025-12-26)

**Owner**: Forge Flows

**Last updated**: 2025-12-26

--- 

This spec defines how internal “flows” (proprietary processes / slash commands) are packaged and distributed for local execution on **Codex** first, while remaining portable to additional execution surfaces later.

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.1 | 2025-12-26 | Refined installation flow, clarified package placement, softened v1 safety framing, removed surface-specific update note, moved suite porting steps to plan doc | System |
| 1.0 | 2025-12-26 | Initial specification | System |

## 1. Goals

- Make flows easy to publish, discover, run, and update locally.
- Encourage crystallization of expert procedures into reusable flows.
- Keep flow authoring flexible: minimal required structure, open-ended content.
- Support frequent updates (multiple times/day) with fast rollback.
- Enforce safety for side-effecting operations via capability gating and explicit human confirmation, with a minimal v1 implementation (coarse but real) and room to tighten later.

## 2. Non-goals (v1)

- Hosted execution is out of scope for the v1 implementation (but supported conceptually). For V1, we focus on agentic processes that simulate what a person would do on a computer. 
- Full-blown enterprise governance (approvals, org-wide policy engines) is not required for v1.
- Surface-specific UX perfection across all competitors is out of scope; Codex is the first adapter.

## 3. Definitions

See `docs/ONTOLOGY.md`.

## 4. Architecture overview

The system has three layers:

1) **Flow artifacts** (surface-agnostic): Markdown files that follow a minimal contract.
2) **Packages** (distribution units): folders of flows/suites + a small manifest.
3) **Surface adapters** (execution): integrate packages into a surface (Codex v1), enforce gating, run flows, record provenance.

### Key principle
Flows are portable. Surfaces change. Adapters absorb surface-specific differences.

## 5. Flow artifact format

See `docs/specs/FLOW_CONTRACT.md`.

## 6. Package format

A package is a directory in a git repository with this shape:

For this monorepo, the proposed placement is:

```
packages/<package-name>/
```

This keeps distributable units separate from `forge-flows/` (source commands/schemas)
and `internal-flows/` (runbooks/templates).

```
packages/<package-name>/
  manifest.yaml
  README.md
  flows/
    *.md
  suites/
    <suite-name>/
      README.md
      (optional suite-level helper files)
```

### manifest.yaml (v0)

Minimal fields:

- `name`: package name
- `description`
- `surfaces`: list of intended surfaces (e.g., `["codex"]`)
- `entrypoints`: optional list of recommended user-facing commands
- `update`: policy hints (e.g., default channel)
- `security`: optional defaults (e.g., which capabilities require confirmation)

## 7. Distribution model

### Source of truth
A git repository (or a subdirectory inside an existing repo) is the canonical distribution source.

### Installation (Codex v1)
Required v1 steps:
- clone or pull the repo,
- select a package directory,
- register it in local config (or symlink-based discovery),
- expose flows via the adapter’s discovery mechanism,
- detect prerequisites and prompt setup when possible.

Future enhancements (not required for v1):
- org/team-level installers,
- guided walkthroughs,
- branding,
- flow override/preserve wizard.

### Updates
Default: **seamless auto-update**.
- A local updater periodically fetches updates (poll or on-demand) and refreshes installed packages.
- Expected cadence: multiple times/day.
- The updater keeps at least one previous revision to allow instant rollback.

### Pinning (escape hatch)
Users may pin a package to:
- a git tag,
- a commit SHA,
- or a “stable” channel.

Pinning is recommended for:
- debugging regressions,
- critical production workflows,
- demos where reproducibility matters.

## 8. Trust & safety model

### Publishing
- Anyone can publish flows by contributing to a package repo (via PR) or by creating a new package.

### Running
- Anyone can run flows.
- Side effects are controlled by **capability gating** and **mode boundaries**.

### Runtime gating
- `mode: plan` → no side effects allowed.
- `mode: act` → side effects allowed only after:
  - capabilities are declared, and
  - a human confirms for dangerous capabilities, and
  - local credentials exist for the action.

Codex adapter requirements:
- show requested capabilities before execution,
- require explicit confirmation for dangerous capabilities,
- never “auto-confirm” on behalf of the user.

## 9. Codex adapter (v1) behavior

Codex adapter responsibilities:

1) **Discovery**
- enumerate installed packages
- index flows by (id, name, tags, suite)

2) **Presentation**
- show flow name, mode, requested capabilities, and verify hook
- allow search/filter by tags/suite/package

3) **Execution**
- build a run context (repo path, working directory, optional user input)
- enforce mode boundaries
- enforce capability confirmations
- run the flow content as instructions/prompts in Codex

4) **Provenance**
- record a minimal run log:
  - flow id + package revision (commit SHA)
  - time started/finished
  - surface version
  - declared capabilities
  - verification result (pass/fail + notes)
  - evidence pointers (links, files, diffs, command output references)

Provenance can be stored locally (e.g., `.forge/runs/<timestamp>/run.json`) and optionally uploaded later.

## 10. Progressive formalization

To avoid over-regimentation, flows mature through levels:

- **L0 Scratch**: freeform content + required frontmatter
- **L1 Runnable**: adds verification hooks and minimal evidence pointers
- **L2 Distributable**: versioned, indexed, compatible across surfaces
- **L3 Governed**: policy checks, approvals, telemetry, org rules

The system must accept L0 flows but encourage promotion to higher levels over time.

## 11. Failure modes and mitigations

- **Flow drift** (content changes break expectations)
  - Mitigation: verification hooks, pinning, rollback, run logs tied to commit SHA

- **Unsafe execution**
  - Mitigation: capabilities + confirmations + mode boundaries + credential checks

- **Surface divergence**
  - Mitigation: adapters; keep flow contract surface-agnostic; add compatibility hints

- **Discoverability collapse**
  - Mitigation: tags, suites, package READMEs, indexing at install time

## 12. Implementation plan (v1)

- Define package repo layout and minimal manifest.
- Implement Codex adapter:
  - local config + discovery
  - capability gating UI/UX
  - run logging
- Implement updater:
  - pull/fetch schedule
  - fast rollback
- Ship one initial internal package with example flows + one small suite.
- Suite-specific porting steps are tracked in `specs/active/codex-flow-distribution/plan.md`.

## 13. Appendix: Example package

See `packages/forge-core-processes/`.
