# Source and Resource Profiles

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles-English)

This page describes separate capabilities beyond CLI project versions 1–6 and their boundaries. **A source-analysis report, an abstract protocol check, and actual storage authority are not the same result.**

## Scope of Rust whole-row analysis

The v5 analyzer uses the `syn` AST to follow production-library modules, local path dependencies, imports, and re-exports. It analyzes supported Eq conjunctions, finite u32 quotients, owned primitive fields, unit enums, one-field wrappers, and exact getters. For timestamp macros, it validates a restricted template. It analyzes the expansion AST rather than trusting the macro's name.

It rejects unsupported Eq, unclassified fields, shared mutable values, and custom Clone/Drop. It also rejects shadowed traits/primitives/macros, conditional bound items, opaque implementation-producing macros, and similar unsupported constructs. Getter chains have at most 4 methods. A consuming getter requires derived Copy. The production-library scope excludes literal test/Kani conditions. This is not all-target, all-feature, or effect coverage.

Controlled generated-output exclusions apply only to the exact adapter, primitive-library, and manifest paths. Original module hooks, manifests, and local Cargo configuration remain source inputs. The analyzer rejects a bound type that resolves through an excluded generated file. The exclusion prevents old generated artifacts from becoming their own inputs and causing endless staleness. It does not confer trust on an entire directory.

## Closed source scope

```sh
cargo build --locked --release --manifest-path tools/rust-bindings/Cargo.toml
tools/rust-bindings/target/release/sgd-rust-bindings source-scope --root /absolute/app
```

If you set a separate `CARGO_TARGET_DIR`, the executable path changes accordingly. This separate command checks library, binary, integration-test, example, and bench targets discovered by `cargo metadata --offline --locked` against a small unconditional Rust language. It resolves function re-exports and immutable aliases to their actual identities. It permits the name `write` but rejects a path that resolves to `std::fs::write`. It checks every loaded function body and import, including unused functions.

The initial profile rejects registry dependencies, feature/conditional views, build scripts, and procedural macros. It also rejects custom type/trait/receiver dispatch, callbacks, closures, mutable bindings, and unsafe code. It rejects documentation attributes/comments and other unsupported constructs. Documentation tests can create executables not listed by Cargo metadata. This is not a general Rust verifier that admits the complete current Parangsae source.

The result is `rust-source-scope-v1`, with scope `all-discovered-targets-unconditional-closed-source` and `storageAuthority:false`. It rechecks discovery, source bytes, and absence probes before success. It does not create an atomic filesystem snapshot. The failure diagnostic is `TLC308`.

## Native codec recipes

A v5 getter-only source plan does not establish the actual behavior of decoding constructors. `rust-codec-recipe-v1` binds a selected Fact, codec module, encoder/decoder leaves, plain wire type, and literal physical-column descriptor. Every column, native field, and wire field must participate in exactly one mapping.

```sh
cargo run --locked --manifest-path tools/rust-bindings/Cargo.toml -- codec-recipe \
  --root tests/fixtures/rust-codec-recipe/parangsae \
  --binding tests/fixtures/rust-codec-recipe/codec-binding.json
```

The checker inspects the selected native constructor's actual resolved type, signature, and body. Currently supported recipes include exact scalar identity, one-field tuple wrapping, and the current ASCII Symbol validation algorithm. The checker does not admit a function merely because its name is `new`. It rejects unsupported constructors, dispatch, conditional items, callbacks, and additional helper bodies.

The Funding fixture preserves 9 physical fields, including the original receipt omitted by Eq. Tests compare physical fields independently so paired encoder/decoder mistakes cannot hide behind a round trip alone. Coordinated changes to the descriptor and both leaves can describe a different source format. Compatibility with actual existing Parquet files remains a separate integration obligation.

| Route | API |
| --- | --- |
| Rust library | `analyze_codec_recipe(root, binding_path)` → `CheckedCodecRecipe`; `report()`, `recheck()` |
| TypeScript library | `analyzeCodecRecipe({application,binding})`; `recheckCodecRecipe({report})` |
| Helper CLI | `codec-recipe --root APP --binding JSON` |

TS recheck requires the private context associated with the exact report object created by analysis. JSON serialization/parsing or copying cannot restore the live capture. The recipe report's scope is `selected-codec-and-native-constructor-closure`. Storage authority is false. The error code is `TLC309`.

Cargo discovery's `discovered-targets-only` provides inventory evidence. It does not establish that every target body and effect meets the profile. Default-registry prerequisites and global configuration, caches, toolchain, and platform belong to the stated trusted environment. The new captured-input route does not reuse the old generated-output exclusions. The controlled expected-source boundary needed for resource-output bootstrap and regeneration remains unfinished.

Sources: [Rust helper reference](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tools/rust-bindings/README.md), [codec guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codec-recipes.md), [codec TS API](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/codec-recipe.ts), [fixture binding](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/codec-binding.json), [codec tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/codec-recipe.test.ts).

## Mixed inputs and abstract resource protocols

The library's `lowerSymbolicModel({... ,profile:'protocol'})` produces symbolic IR v3, combining opaque identities and finite scalar inputs. A finite domain contains 1–64 values of one scalar kind. Native TS generates string/Boolean/bigint literal unions. Rust generates an enum for each finite input position.

An **abstract owner** generated through this route does not open real files or authenticate writer results merely because it accepts `send(resource,event)`. A caller saying `present` is not evidence of a file load.

- v1 binding: `validateResourceProtocol` / `validateResourceProtocolSource`
- v2 observed-outcome binding: `validateObservedResourceProtocol` / `validateObservedResourceProtocolSource`
- Coverage is `required-before-write` or `independent`.

`validateResourceProtocol` and `validateObservedResourceProtocol` check both required source predicates and the complete reachable relation. The two functions whose names end in `Source` check only source predicates. They do not return relation evidence. Variable-role mappings contain no writer callback, source allowlist, or arbitrary action table. None of these functions directly runs TLC. Controlled source/oracle evidence remains separate.

## Do not overstate file state after failure

Observed Write v2 distinguishes four terminal observations.

| Result | phase | writeOutcome | Confirmed replacement count |
| --- | --- | --- | --- |
| Success | Done | Replaced | 1 |
| Failure before replacement invocation | Failed | NotReplaced | 0 |
| Unknown result after invocation | Failed | Indeterminate | 0 |
| Subsequent failure after confirmed replacement | Failed | Replaced | 1 |

The zero in `Indeterminate` means **zero confirmed replacements**, not that the file is unchanged. `Replaced` does not establish durability either. A storage boundary requires the actual native owner to produce these observations internally from its selected operation. The owner must prepare fallible transitions and counts before the effect.

Both current validator results have `storageAuthority:false`. They provide no new project schema, `sgd` resource-build command, MCP tool, selected File owner, writer, or crash recovery. The next unit is integration with actual open/decode operations, baseline, writer, coverage, and sink closure.

Sources: [Resource-protocol implementation](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/resource-protocol.ts), [resource guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/resource-protocol.md), [source/law tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-protocol-laws.test.ts), [outcome tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcomes.test.ts), [native trace tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcome-backends.test.ts).
