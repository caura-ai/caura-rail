# Changelog

All notable changes to `caura-rail` (PyPI) and `@caura/rail` (npm). Both
packages share version numbers and release together. Sections after 1.0.2 are
written by [release-please](https://github.com/googleapis/release-please) from the
[Conventional Commits](https://www.conventionalcommits.org/) that landed on main;
their wording can be edited in the release pull request before it merges.

## [1.2.6](https://github.com/caura-ai/caura-rail/compare/v1.2.5...v1.2.6) (2026-12-15)


### Dependencies

* bump @types/node ([a963ed8](https://github.com/caura-ai/caura-rail/commit/a963ed8f37d45f687057d9e6892a876a54855a95))
* bump the github-actions group with 3 updates ([d7912f3](https://github.com/caura-ai/caura-rail/commit/d7912f3b745f43fb082cc541cf0928c25206a477))

## [1.2.5](https://github.com/caura-ai/caura-rail/compare/v1.2.4...v1.2.5) (2026-12-10)


### Dependencies

* bump the github-actions group across 1 directory with 4 updates ([1eb6e65](https://github.com/caura-ai/caura-rail/commit/1eb6e6515fae06c3c5f93b0abb769bb7f1c56b6e))
* bump the npm-dev-minor-patch group across 1 directory with 3 updates ([a424809](https://github.com/caura-ai/caura-rail/commit/a4248092ea6507fbe3583649e2391ef81b66d8fe))

## [1.2.4](https://github.com/caura-ai/caura-rail/compare/v1.2.3...v1.2.4) (2026-11-18)


### Dependencies

* bump @opentelemetry/api ([5419be4](https://github.com/caura-ai/caura-rail/commit/5419be487a2f85b28d734d6c73870762bd0689c1))
* bump @opentelemetry/context-async-hooks from 2.12.1 to 3.1.1 ([cd786db](https://github.com/caura-ai/caura-rail/commit/cd786db0dd2a8f487aa4a482fb80d0fc46b040e1))


### Documentation

* send Rail's spans to Datadog ([350c0f7](https://github.com/caura-ai/caura-rail/commit/350c0f72c411bc41ab1172c38a38007b7f5e7c3d))

## [1.2.3](https://github.com/caura-ai/caura-rail/compare/v1.2.2...v1.2.3) (2026-11-18)


### Dependencies

* bump @opentelemetry/core from 2.12.1 to 3.1.1 ([6efedd1](https://github.com/caura-ai/caura-rail/commit/6efedd1b93dad722e3e3620a307483af7c480be0))
* bump the github-actions group with 2 updates ([2cfb2fa](https://github.com/caura-ai/caura-rail/commit/2cfb2fae0d38bde1d97df414042854e0fd5e2a6e))

## [1.2.2](https://github.com/caura-ai/caura-rail/compare/v1.2.1...v1.2.2) (2026-11-17)


### Documentation

* install the OpenTelemetry SDK and exporter for the tracing example ([e50b5fd](https://github.com/caura-ai/caura-rail/commit/e50b5fdc88f479e26f7a9566cb49fe39dbe05c7a))

## [1.2.1](https://github.com/caura-ai/caura-rail/compare/v1.2.0...v1.2.1) (2026-11-15)


### Documentation

* explain how to release with no user-visible changes ([b740191](https://github.com/caura-ai/caura-rail/commit/b74019127ef586442c7632a3a1cf6fd8bb945879))

## [1.2.0](https://github.com/caura-ai/caura-rail/compare/v1.1.0...v1.2.0) (2026-11-14)


### Features

* **typescript:** OpenTelemetry spans for turns, and W3C trace propagation ([34e8f82](https://github.com/caura-ai/caura-rail/commit/34e8f82c0aeaf3a05a8a12090fbd19d60e15bb8c))

## [1.1.0](https://github.com/caura-ai/caura-rail/compare/v1.0.2...v1.1.0) (2026-11-12)


### Features

* **python:** OpenTelemetry spans for turns, and W3C trace propagation ([4ffa637](https://github.com/caura-ai/caura-rail/commit/4ffa637ced0675747a3ab73fc06ae6baf0f4fa68))


### Dependencies

* bump @types/node from 24.13.3 to 26.6.6 ([a1788dc](https://github.com/caura-ai/caura-rail/commit/a1788dc4da8b6d9b51eb8844d0aeb6c1f71fc25f))
* bump the github-actions group across 1 directory with 7 updates ([6d90834](https://github.com/caura-ai/caura-rail/commit/6d9083488d0e2d0920ee2e4e209aa04e77603581))

## 1.0.2 - 2026-09-19

- `contracts/fixture.py` runs standalone on Windows: the idle wait no longer
  uses `signal.pause()`, which does not exist there and made `mypy` report an
  error for Windows contributors. CI now also type-checks against the Windows
  standard library.
- Both stores send a `User-Agent` header naming the SDK, its version and the
  runtime (`caura-rail-python/<version> (python/<major>.<minor>)`,
  `caura-rail-node/<version> (node/<major>)`) so a Caura server can count
  which SDK families talk to it. Nothing else is added to any request and no
  request goes anywhere new. `@caura/rail` exports `VERSION` and `USER_AGENT`;
  the Python constant is `caura_rail.store.USER_AGENT`.
- PyPI page: the `caura-rail` README now opens with the shared Caura header
  block (what Caura is, formerly MemClaw), states the Rail guarantee
  (deterministic invocation of recall and commit, fail-open, not persistence),
  marks Rail as preview, and links caura.ai, the docs, the changelog and the
  LongMemEval benchmark harness. Package metadata on PyPI and npm: summary
  starts with "Caura", shared keyword set, `Development Status :: 4 - Beta`,
  Homepage points at caura.ai and a Benchmark URL is added. No code changes.
- `examples/harborline`: a complete demo application (FastAPI + TypeScript
  intake service + web UI) built from the public documentation and verified
  against the open-source server and caura.ai.

## 1.0.1 - 2026-09-14

No behaviour changes to the libraries.

- Documented the minimum open-source server release, backend-v2.47.0, in which
  search honours the caller identity Rail asserts so agents recall their own
  private facts, and the `CAURA_VERSION` pin for self-hosted servers.
- Documented the fleet-scope policy (an agent belongs to the fleet of its first
  write), semantic deduplication, rule authoring on multi-tenant Caura, and the
  gateway warm-up on first identity resolution.
- README restyled; package READMEs gain badges and drop the client comparison.
- Live CI job runs the pinned server release instead of the `latest` image and
  verifies the running version. The docs harness runs JavaScript blocks and has
  a `--live` mode against a real backend.
- Repository governance: protected `main`, DCO and CodeQL workflows, dependency
  audit, Dependabot, PR and issue templates.

## 1.0.0 - 2026-09-08

First stable release.

- Python `Rail`, `AsyncRail`, `RestMemoryStore`, `AsyncRestMemoryStore`,
  `MemoryScope`, `Outbox`, `Telemetry`, and result types; TypeScript `Rail`,
  `RestMemoryStore`, `MemoryScope`, `Outbox`, and result types.
- Turn lifecycle: recall rules and facts, run the application's agent, extract,
  write; nothing is written when the agent fails.
- Governance rules ordered by weight ahead of facts, with optional
  `require_keystones` / `requireKeystones` enforcement and truncation detection.
- Write classification into written, deduplicated, deferred, and rejected, with a
  bounded in-memory outbox and explicit replay.
- Tenant discovery from `GET /api/v1/whoami` when no tenant is configured.
- Server limits applied client-side: `top_k` 1 to 20 and 5,000-character search
  queries.
- Default HTTP timeout of 15 seconds per request, measured against writes with
  server-side enrichment and first requests through the Caura gateway.
- Python package is fully typed (`py.typed`, strict mypy) and exports
  `MemoryStore` / `AsyncMemoryStore` protocols, `Turn` / `AsyncTurn`, and callable
  aliases. TypeScript ships declarations.
- Verified against the open-source Caura server release backend-v2.47.5, on
  Python 3.10 to 3.14 and Node.js 22 and 24. Documentation code blocks are
  executed and type-checked in CI.
