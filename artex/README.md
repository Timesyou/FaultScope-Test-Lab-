# ARTEX combined source lab

This directory combines the two requested ARTEX distributions in one reproducible workspace while preserving each upstream repository and its history as a pinned Git submodule.

## Pinned upstreams

| Upstream | Pinned commit | Role |
| --- | --- | --- |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | `76f8125601451e5b5d2f74dfe63107075ef455ad` | Community continuation; current main snapshot |
| [RuoJi6/ARTEX](https://github.com/RuoJi6/ARTEX) | `323af4e640a6ba1f6e2531d59fd2b5ef071615aa` | Original developer's maintained open-source snapshot |

The pins are intentional: a future upstream push will not silently change this workspace. Updating a pin requires an explicit submodule commit and a fresh CI run.

## Get both source trees

From the repository root:

```bash
git submodule update --init --recursive
git -C artex/upstream/BaaRai-ARTEX rev-parse HEAD
git -C artex/upstream/RuoJi6-ARTEX rev-parse HEAD
```

## Build and verify

Both projects currently use the same Go module path (`github.com/Autumn-27/artex`) but have diverged substantially in implementation, dependencies, deployment topology, and sandboxing. They must remain separate Go modules; combining their source files into one module would create collisions and unreviewed behavioral changes.

Each source tree is verified independently by [the ARTEX integration workflow](../.github/workflows/artex-integration.yml). It checks the pinned commit, Go formatting, Go compilation, static analysis, Go tests, and the Next.js static frontend build for each upstream. The workflow uses a disposable PostgreSQL 16 service for tests and does not run scans or send probes to external targets.

Local prerequisites for full builds: Git with submodule support, Go 1.26.11 or newer in the 1.26 line, Node.js 22, npm, and PostgreSQL 16. Docker is required only for the upstream container deployment paths.

## What “combined” means here

- One version-controlled workspace contains both complete upstream source trees.
- Both versions have one repeatable build-and-test gate.
- Original upstream code, licenses, and commit histories remain intact.
- They are not merged into one executable or one shared database. Their agent APIs, database migrations, container services, and network/sandbox implementations are not interchangeable.
- No runtime orchestration is enabled by this integration branch. Starting both privileged sandbox stacks on the same Docker host would require a separately reviewed network, port, Docker-socket, and gateway design.

## Safety and upstream terms

This workspace is for source review, compilation, automated tests, and isolated local lab validation only. The RuoJi6 upstream README explicitly restricts ARTEX to local isolated technical verification and prohibits using it against live online systems or production environments, including systems an operator owns or has permission to test. This combined workspace follows that stricter restriction. Do not point either agent at public websites, third-party systems, or production infrastructure.

Both upstreams identify AGPL-3.0 licensing. Preserve their notices and review the full license and upstream terms before redistributing or hosting a modified version.
