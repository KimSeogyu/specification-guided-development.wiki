# Source and Resource Profiles

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles-English)

**Alpha.3 compatibility:** The current release uses `sgd-build-summary-v2` and `projected-tlc`, and removes `src/resource-protocol.ts` and its specialized validator tests. The examples below retain their historical source pin. See the [alpha.3 guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English); do not treat these older APIs or summaries as the current contract.

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

SGD analyzes row representations, project source, codecs, and resource protocols as distinct units. This page covers the v5 whole-row analyzer and the separate library/helper APIs available alongside CLI project versions 1–6. Use each result’s profile and scope to assemble the evidence needed for integration; the roadmap describes the remaining work on actual storage authority.

## Scope of Rust whole-row analysis

The v5 analyzer follows production-library modules, local path dependencies, imports, and re-exports through the `syn` AST. It analyzes supported Eq conjunctions, finite u32 quotients, owned primitive fields, unit enums, one-field wrappers, and exact getters. Timestamp macro support validates a restricted template and inspects the expansion AST to establish the actual representation.

This profile targets source whose field classification and immutability it can establish. It rejects unsupported Eq, unclassified fields, shared mutable values, custom Clone/Drop, shadowed traits/primitives/macros, conditional bound items, and opaque implementation-producing macros. Getter chains contain at most four methods, with derived Copy required for consuming getters. Production-library analysis excludes literal test/Kani conditions; broader target, feature, and effect coverage remains an integration requirement.

The compiler excludes only the exact managed adapter, primitive-library, and manifest paths, preventing old output from becoming its own source input during regeneration. Original module hooks, manifests, and local Cargo configuration remain inputs, and a bound type resolving through excluded output fails analysis. This narrowly scoped exclusion avoids staleness loops while preserving checks on the surrounding source.

## Closed source scope

```sh
cargo build --locked --release --manifest-path tools/rust-bindings/Cargo.toml
tools/rust-bindings/target/release/sgd-rust-bindings source-scope --root /absolute/app
```

The `source-scope` command checks library, binary, integration-test, example, and bench targets discovered by `cargo metadata --offline --locked` against a small unconditional Rust language. It follows function re-exports and immutable aliases to their actual identities, allowing a local function named `write` while rejecting a path to `std::fs::write`. Every loaded function body and import participates, including unused functions. If you set `CARGO_TARGET_DIR`, adjust the executable path above accordingly.

This closed analysis scope excludes registry dependencies, feature/conditional views, build scripts, and procedural macros. The profile also rejects custom type/trait/receiver dispatch, callbacks, closures, mutable bindings, and unsafe code. It also rejects documentation attributes and comments because doc tests can create executables outside Cargo metadata’s target inventory. Admitting the complete current Parangsae source requires additional profiles for constructs beyond this small language.

A successful report records `rust-source-scope-v1`, scope `all-discovered-targets-unconditional-closed-source`, and `storageAuthority:false`. Before returning, the analyzer rechecks target discovery, source bytes, and absence probes; failures use `TLC308`. The roadmap distinguishes these rechecks from an atomic filesystem snapshot.

## Native codec recipes

The `rust-codec-recipe-v1` profile extends v5 getter analysis to examine the actual behavior of decoding constructors. It binds a selected Fact, codec module, encoder/decoder leaves, plain wire type, and literal physical-column descriptor. Every column, native field, and wire field must have exactly one mapping.

```sh
cargo run --locked --manifest-path tools/rust-bindings/Cargo.toml -- codec-recipe \
  --root tests/fixtures/rust-codec-recipe/parangsae \
  --binding tests/fixtures/rust-codec-recipe/codec-binding.json
```

Constructor analysis uses the actual resolved type, signature, and body. Supported recipes currently cover exact scalar identity, one-field tuple wrapping, and the current ASCII Symbol validation algorithm. Admission depends on that implementation rather than a name such as `new`; unsupported constructors, dispatch, conditional items, callbacks, and additional helper bodies fail analysis.

The Funding fixture preserves nine physical fields, including the original receipt time omitted by Eq. Independent physical-field tests expose paired encoder/decoder mistakes that a round trip could hide. Because coordinated changes to the descriptor and both leaves can define a different source format, integration must also check compatibility with actual existing Parquet files.

| Route | API |
| --- | --- |
| Rust library | `analyze_codec_recipe(root, binding_path)` → `CheckedCodecRecipe`; `report()`, `recheck()` |
| TypeScript library | `analyzeCodecRecipe({application,binding})`; `recheckCodecRecipe({report})` |
| Helper CLI | `codec-recipe --root APP --binding JSON` |

TypeScript recheck uses private context attached to the exact report object returned by the original analysis. Keep that object for rechecks: JSON serialization/parsing or a copy cannot restore the live capture. Recipe reports identify scope `selected-codec-and-native-constructor-closure` and `storageAuthority:false`, with `TLC309` for errors.

Cargo discovery supplies a `discovered-targets-only` inventory, while body analysis separately covers the selected codec and constructors. Default-registry prerequisites and global configuration, caches, toolchain, and platform form the stated trusted environment. The new captured-input route does not reuse existing generated-output exclusions, leaving a controlled expected-source boundary to establish before resource-output bootstrap and regeneration.

Sources: [Rust helper reference](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tools/rust-bindings/README.md), [codec guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codec-recipes.md), [codec TS API](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/codec-recipe.ts), [fixture binding](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/codec-binding.json), [codec tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/codec-recipe.test.ts).

## Mixed inputs and abstract resource protocols

The library’s `lowerSymbolicModel({... ,profile:'protocol'})` produces symbolic IR v3 for combined opaque identities and finite scalar inputs. A finite domain contains 1–64 values of one scalar kind. Native TypeScript represents these as string/Boolean/bigint literal unions, while Rust generates an enum for each finite input position.

An abstract owner from this route changes model state according to observations supplied through `send(resource,event)`. For example, `present` is an abstract input from the caller. Authenticating it as a real file-load result requires a native resource owner to produce the observation internally from the selected operation.

- v1 binding: `validateResourceProtocol` / `validateResourceProtocolSource`
- v2 observed-outcome binding: `validateObservedResourceProtocol` / `validateObservedResourceProtocolSource`
- Coverage is `required-before-write` or `independent`.

`validateResourceProtocol` and `validateObservedResourceProtocol` check required source predicates together with the complete reachable relation. The `Source` variants check predicates only and return no relation evidence. Bindings map variable roles, excluding writer callbacks, source allowlists, and arbitrary action tables. Run controlled SANY/TLC and the original-action oracle first to establish source evidence, then apply these validators.

## Write outcomes and failure observations

Observed Write v2 distinguishes four terminal observations.

| Result | phase | writeOutcome | Confirmed replacement count |
| --- | --- | --- | --- |
| Success | Done | Replaced | 1 |
| Failure before replacement invocation | Failed | NotReplaced | 0 |
| Unknown result after invocation | Failed | Indeterminate | 0 |
| Subsequent failure after confirmed replacement | Failed | Replaced | 1 |

The zero in `Indeterminate` records **zero confirmed replacements**. Because the result is uncertain, callers must not assume unchanged bytes or a safe retry. `Replaced` retains the successful replacement observation, while power-loss durability requires a separate contract. A native resource owner must produce these observations from the selected operation and prepare fallible transitions and counts before the effect.

Both validators currently return abstract evidence with `storageAuthority:false` through library APIs, leaving the existing project schemas and `sgd` build/MCP interfaces unchanged. Selected File ownership, actual writers, and crash recovery belong to the remaining open/decode, baseline, coverage, and sink integration work in the roadmap.

Sources: [Resource-protocol implementation](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/resource-protocol.ts), [resource guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/resource-protocol.md), [source/law tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-protocol-laws.test.ts), [outcome tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcomes.test.ts), [native trace tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcome-backends.test.ts).
