# Verification and Development

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English)

## The change workflow

1. **Define the boundary first.** Identify the protected state, its actual owner, input provenance, permitted effects, and excluded code paths.
2. **Model successful and failed cases.** Do not merge states with different guards merely because their phase is the same. Write invariants that fail for an incorrect implementation.
3. **Select a supported profile.** Do not treat unsupported source as partial success. Do not use a v1 projection as runtime authority.
4. **Run TLC.** Run the checks for generated output. A symbolic profile needs a `build` that also completes orbit checks and the original-action oracle.
5. **Connect generated APIs to the actual authority boundary.** Check for separate handwritten state. Check for actions that callers select. Check for constructors or writers that bypass the boundary.
6. **Check forbidden cases first.** Disabled transitions, forged rows, stale preparations, wrong groups, and similar failures must not change state.
7. **Run native builds.** Run native tests. Run freshness checks. Even when the model and generated code agree, handlers and external IO need separate checks.
8. **Repeat the same loop for requirement changes.** Do not use edits to generated policy as exceptions to the method.

Determine whether the failure comes from an implementation defect, a missing model requirement, or a genuine requirement change. Fix the applicable source. Record corrections, manual interventions, and costs as maintenance evidence.

## Basic local verification

```sh
npm ci
node scripts/fetch-tlc.mjs
export TLA2TOOLS_JAR="$PWD/.runtime/tla2tools.jar"
npm run check
npm run build
```

`npm run check` runs TypeScript type checking, the Node test suite, Rust binding tests, and the Codex-host **protocol test**. The last item is a test script. It is not a trial through an actual Codex CLI host with an active login. The documentation task did not use the user's computer or an actual agent CLI.

Some integration tests run TLC only when `TLA2TOOLS_JAR` is present. These tests can skip TLC when the variable is absent. Do not report a skip as successful model checking.

This test inventory describes procedures and coverage from the pinned source. The documentation task did not run the full suite again.

## Test map

| Area | Representative files and checks |
| --- | --- |
| v1 diagnostics | `typescript.test.ts`, `rust.test.ts`, `compiler.test.ts`: permitted, forbidden, and unsupported syntax; source spans |
| Full finite state | `finite-*.test.ts`, `owned-*.test.ts`: complete valuations, controlled inputs, native privacy, complete state/action decisions |
| Symbolic | `symbolic-*.test.ts`: semantic UIDs, original-action oracle, guards, stuttering, ambiguity, regeneration |
| Independent inputs | `product-*.test.ts`: domain separation, tuples, complete provenance, native parity |
| Preparation/rows | `prepared-owners.test.ts`, `row-*.test.ts`: stale/reused preparations, exact row copying, source Eq, forged DTOs |
| Partitions | `partition-*.test.ts`: controller laws, grouping, duplicate baselines, every conflict/count, single consumption |
| Resources/codecs | `resource-*.test.ts`, `protocol-input-profile.test.ts`, `codec-recipe.test.ts`: abstract relations, failure observations, constructor/source closure |
| Output/UI | `output-check.test.ts`, `output-recovery.test.ts`, `visualize*.test.ts`: difference diagnostics, termination recovery, graphs/zoom |
| Plugins | `plugins.test.ts`, packaging/native-delivery tests, and `scripts/verify-plugins.mjs`: independent runtimes, MCP, native artifacts |

`tools/rust-bindings/tests/` contains more mutation tests for the native source analyzer. The counterexamples that the tests reject and their scope matter more than the number of tests.

## Extended reproduction commands

```sh
npm run demo
npm run verify:ingestion
npm run verify:partition
npm run plugins:package
npm run plugins:verify
```

- `demo`: real TLC, positive and negative v1 TypeScript/Rust examples, and a combined graph
- `verify:ingestion`: architecture/behavior bindings and native tests applied to the same application source
- `verify:partition`: the finite controller and intended invariant/action-property counterexamples
- Plugin package/verify: independent package runtimes and workflows from copied caches

A successful test in a copied cache does not establish successful operation in an installed host. Host checks separately cover discovery, login, tool permissions, and the complete development loop. For those separate host procedures, read the [native plugin guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/plugins.md), [host verification guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codex-host-verification.md), and [native pilot record](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md).

## Checks actually defined in CI

At the pinned SHA, the `ci` workflow prepares Node 24, Java 17, and stable Rust on Ubuntu. It then performs these operations:

- Locked npm installation
- TLC download
- `npm run check`
- Build
- Ingestion verification
- Partition verification
- Plugin packaging and verification

The separate `native-rust` workflow runs on Ubuntu and Windows. It checks helper formatting and runs locked tests. It also runs the actual native Funding codec fixture and all-target Clippy.

A workflow definition does not establish that every remote run passed for the current commit. For a PR, inspect check results for the exact head SHA.

## Plugin delivery model

The Codex and Claude Code packages have separate manifests, skills, MCP configurations, and runtimes. The packaging process includes the CLI, production dependencies, and a native helper for the host. An installed package does not depend on a neighboring source checkout. Its launcher rejects a runtime for a different platform or architecture.

Prepare the packages from source with `node plugins/package.mjs`. Use `--archive-out` to create archives. Preparation does not install the plugin. Preparation does not change the user's global agent configuration.

Public alpha archives target macOS arm64. Other platforms require preparation on the applicable host. First check the difference between a public archive and the latest source.

Sources: [repository contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/AGENTS.md), [development method](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [package scripts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/package.json), [CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/ci.yml), [native CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/rust-source.yml), [verification history](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md), [plugin packaging](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/plugins/package.mjs).
