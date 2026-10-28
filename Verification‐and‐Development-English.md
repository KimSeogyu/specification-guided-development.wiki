# Verification and Development

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English)

**Alpha.3 compatibility:** The current release uses `sgd-build-summary-v2` and `projected-tlc`, and removes `src/resource-protocol.ts` and its specialized validator tests. The examples below retain their historical source pin. See the [alpha.3 guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English); do not treat these older APIs or summaries as the current contract.

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

**Alpha.4 additions:** This page retains its pinned source baseline. See [retained operations and contract comparison](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English) for the new v2 operation binding, controlled contract comparison, MCP response changes, and prepared artifact lifecycle.

## From model changes to application verification

The workflow turns requirements into a model, connects the generated contract to the actual state owner, and verifies native behavior. Use the same sequence for new features and requirement changes.

1. **Define the protected boundary.** Record the state, actual owner, input provenance, permitted effects, and excluded code paths.
2. **Model successful and failed cases.** Represent different guards as distinct states, even when their phase matches. Write invariants that expose incorrect behavior.
3. **Select the supported profile.** Use v1 for declarations and imports, or the applicable executable profile for runtime state protection.
4. **Run TLC and generation.** For symbolic profiles, use `build` to include orbit checks and the original-action oracle.
5. **Connect the API to the actual owner.** Review separate handwritten state, caller-selected actions, and constructor or writer paths that could bypass it.
6. **Exercise rejected inputs.** Verify state preservation for disabled transitions, forged rows, stale preparations, and wrong groups.
7. **Verify native behavior and freshness.** Use builds and tests for handlers and external IO, and freshness checks for generated artifacts.
8. **Regenerate from the changed source.** Repeat generation and verification after changes to the model or binding.

Determine whether the failure comes from an implementation defect, a missing model requirement, or a genuine requirement change. Fix the applicable source. Record corrections, manual interventions, and costs as maintenance evidence.

## Basic local verification

```sh
npm ci
node scripts/fetch-tlc.mjs
export TLA2TOOLS_JAR="$PWD/.runtime/tla2tools.jar"
npm run check
npm run build
```

`npm run check` runs TypeScript type checking, the Node test suite, Rust binding tests, and the Codex-host **protocol test**. The protocol test covers host communication; the separate host procedures below exercise the installed agent's development workflow.

Set `TLA2TOOLS_JAR` to include conditional TLC integration tests. Record pass, fail, and skip results with the commit and JAR used for the run. The test map below identifies the reproduction points for each feature.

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

`tools/rust-bindings/tests/` contains more mutation tests for the native source analyzer. Their mutated inputs and expected diagnostics show which violations the analyzer detects.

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

Copied-cache tests verify independent package operation. Installed-host checks cover discovery, login, tool permissions, and the complete development workflow. Procedures and recorded results appear in the [native plugin guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/plugins.md), [host verification guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codex-host-verification.md), and [native pilot record](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md).

## CI configuration

At the pinned SHA, the `ci` workflow prepares Node 24, Java 17, and stable Rust on Ubuntu. It then performs these operations:

- Locked npm installation
- TLC download
- `npm run check`
- Build
- Ingestion verification
- Partition verification
- Plugin packaging and verification

The separate `native-rust` workflow runs on Ubuntu and Windows. It checks helper formatting and runs locked tests. It also runs the actual native Funding codec fixture and all-target Clippy.

For a PR, review the run results for its exact head SHA alongside this workflow configuration.

## Plugin delivery model

The Codex and Claude Code packages have separate manifests, skills, MCP configurations, and runtimes. The packaging process includes the CLI, production dependencies, and a native helper for the host. Each installed package contains an independent runtime. Its launcher verifies that the runtime matches the host platform and architecture.

Prepare packages with `node plugins/package.mjs`. Use `--archive-out` to create archives. Installation is a separate step that applies the user's agent configuration.

Public alpha archives target macOS arm64; prepare other platforms on the host that will run them. Review the archive's release and source revision before use.

Sources: [repository contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/AGENTS.md), [development method](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [package scripts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/package.json), [CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/ci.yml), [native CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/rust-source.yml), [verification history](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md), [plugin packaging](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/plugins/package.mjs).
