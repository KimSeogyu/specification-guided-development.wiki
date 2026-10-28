# SGD 0.3 alpha 2: Rust domains

[한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902) · [Home](https://github.com/KimSeogyu/specification-guided-development/wiki/Home-English)

## Purpose and release identity

SGD `v0.3.0-alpha.2` adds Rust domain generation to controlled finite TLA+ models. It supports asynchronous effect ports and a synchronous owner that keeps a concrete payload until extraction. It does not restore the former Rust analyzer or the v5/v6 collector profiles. Keep those older application dependencies separately pinned.

This page describes public repository **1431237867**, release **426467900**, published **2026-10-28 09:28:31 UTC**. Its tag resolves to commit `8f0a435896b11e74ef03c81a8ee4e9905d9d12a4`. See the [release](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.2) and [pinned domain guide](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/docs/domain-code.md#rust).

## Private ownership and permitted operations

The generated Rust owner stores its machine and ports privately. Callers use ordinary `PublicEvent` values and named operation methods; they cannot construct operation-start or completion events through the public event conversion. Central transition guards admit the model's allowed edges. This structure removes direct state mutation and caller-selected completion paths rather than relying on a count of checks.

An async operation mutably borrows its owner. It commits the start transition before invoking its port, then selects success or failure from the port's actual `Result`. A refused operation does not invoke the port. `Completed` preserves the original result; `CompletionRejected` preserves the observed outcome when internal completion fails. The snapshot exposes copied modeled state rather than a mutable handle to the machine. See the [generator](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/src/backends/domain-rust.ts).

| API | Purpose |
| --- | --- |
| `Ports` and the async domain | Execute an asynchronous port while mutably borrowing the owner. |
| `SyncPorts` and the sync domain | Store a payload from construction and lend a shared payload reference to each synchronous port. |
| `payload()` | Borrow the retained payload without extracting it. |
| `into_parts(self)` | Consume the owner and extract its payload, ports and final snapshot. |

The synchronous port also receives separate operation input and mutable access to its port implementation, which can contain a one-shot writer. On ordinary refusal, success and failure, the owner retains the payload. The operation result carries the actual outcome and a snapshot.

## Bind modeled residency and build

Use a v2 finite-owned project with `binding.domain`. Set `targets` to `["rust"]` or `["typescript", "rust"]`; this Rust target does not support the separate retained or symbolic profiles. Keep the model and configuration beside the project file. Run the usual TLC/Lean build, then build the dependency-free Rust 2021 crate with:

```sh
cargo build --manifest-path generated/rust/Cargo.toml
```

Rust generation and freshness checks require Rust **1.92.0** and matching rustfmt. The formatter selects matching direct tools or an installed pinned rustup toolchain; it does not change the default toolchain. Node.js 22 or later, Java 17 or later, pinned TLC, and Lean **4.35.0** remain prerequisites. See [tool selection](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/src/rust-format.ts) and [plugins](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English).

For a synchronous owner whose live payload residency is modeled, add this field inside `binding`:

```json
"rust": { "retainedVariable": "resident" }
```

The named variable must be Boolean and true in every reachable graph state. The build rejects other valuations or kinds. With this binding the generated Rust API omits the non-retaining async owner, so callers cannot choose that construction path. This describes one live Rust owner's residency, not payload contents or application-wide ownership. A simultaneous TypeScript target does not acquire this Rust payload binding.

## Evidence and limits

TLC checks the configured finite model; Lean checks its numeric transition graph and a retained-owner reference protocol. The [Lean module](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/proofs/domain/RetainedProtocol.lean) models pure callbacks and mathematical extraction, not native Rust linearity. The [artifact checker](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/src/rust-domain-artifact.ts) compares generated structure with graph/binding data and a fixed formatted source shape. These checks complement private ownership; they do not formally prove the emitter, checker, formatter, Rust compiler or native implementation.

The [Rust domain tests](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/tests/rust-domain.test.ts), [artifact tests](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/tests/rust-domain-artifact.test.ts), and [retained proof tests](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/tests/retained-domain-proof.test.ts) cover success, failure, refusal, retained payload, dropped futures, rejected facade imports and altered generated artifacts. This Wiki update inspected those sources; it did not execute native Rust tests or install release archives.

Dropping a started async future or a panic can leave an owner pending. The profile supplies no cancellation recovery, persistence, crash recovery, effect atomicity or eventual completion. Shared payload references can still contain interior-mutability fields. Panic, abort, caller drop, unsafe code and external effects are outside ordinary-return retention. Neither finite-model evidence nor these API constraints establish economic validity or make all bugs impossible.

## Existing illustrations and migration

No illustrated TLA+ model or Pele renderer changed between alpha.1 and alpha.2. Existing [Pele diagrams](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English) retain their original model/tool pins; they do not depict this Rust payload contract. No new diagram is claimed. Static SVG cannot provide the exploration available in interactive HTML. Pele and Graphviz are distinct renderers.

The [alpha.1 guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%901%E2%80%90English) remains a historical account of that release. The new Rust domain is not an automatic migration of its removed SDK profiles. A release also does not replace an application's dependency pin or an already running plugin session.
