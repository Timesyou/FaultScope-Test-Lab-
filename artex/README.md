# ARTEX combined source lab

This workspace contains the two requested ARTEX distributions as pinned Git submodules. It preserves both upstream repositories and their commit histories instead of merging incompatible application internals.

## Pinned upstreams

| Upstream | Pinned commit | Role |
| --- | --- | --- |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | `76f8125601451e5b5d2f74dfe63107075ef455ad` | Community continuation; selected main snapshot |
| [RuoJi6/ARTEX](https://github.com/RuoJi6/ARTEX) | [`89991c85ab499b094d6dd4ab8c69abea532d41fc`](https://github.com/RuoJi6/ARTEX/commit/89991c85ab499b094d6dd4ab8c69abea532d41fc) | Published v0.3.36 release commit |

RuoJi6 is pinned to the published v0.3.36 release rather than the newer unreleased main-branch snapshot. The newer main snapshot built successfully but its Go tests failed in CI, including approval-timeout, database archive/filter, and asynchronous task-state assertions. The released commit is a more defensible baseline; this workspace still reruns its own verification rather than assuming the release workflow proves every test here.

## Get both source trees

From the repository root:

```bash
git submodule update --init --recursive
git -C artex/upstream/BaaRai-ARTEX rev-parse HEAD
git -C artex/upstream/RuoJi6-ARTEX rev-parse HEAD
```

## Build and verify

Both projects use the same Go module path (`github.com/Autumn-27/artex`) but have diverged in implementation, dependencies, deployment topology, and sandboxing. They remain separate Go modules; merging their files into one module would create collisions and unreviewed behavioral changes.

The [ARTEX integration workflow](../.github/workflows/artex-integration.yml) checks each pinned commit, reports Go formatting, compiles Go packages, runs static analysis and Go tests, and builds each Next.js static frontend. Tests use a disposable PostgreSQL 16 service. Go tests run with package and in-package parallelism limited (`-p 1 -parallel 1`) to reduce cross-test database interference. CI does not scan or probe external targets.

Local prerequisites: Git with submodule support, Go 1.26.11 or newer in the 1.26 line, Node.js 22, npm, and PostgreSQL 16. Docker is required for the upstream container deployment paths.

## What “combined” means here

- One version-controlled workspace contains both complete upstream source trees.
- Both versions have one repeatable build-and-test gate.
- Original upstream code, licenses, and commit histories remain intact.
- They are not merged into one executable or one shared database. Their agent APIs, database migrations, container services, and network/sandbox implementations are not interchangeable.
- Runtime orchestration is not enabled. Running both privileged sandbox stacks on one Docker host requires a separately reviewed network, port, Docker-socket, and gateway design.

## Safety and upstream terms

This workspace is for source review, compilation, automated tests, and isolated local lab validation only. RuoJi6's upstream README explicitly restricts ARTEX to local isolated technical verification and prohibits use against live online systems or production environments, including systems the operator owns or has permission to test. This combined workspace follows that stricter restriction. Do not point either agent at public websites, third-party systems, or production infrastructure.

Both upstreams identify AGPL-3.0 licensing. Preserve their notices and review the full license and upstream terms before redistributing or hosting a modified version.
