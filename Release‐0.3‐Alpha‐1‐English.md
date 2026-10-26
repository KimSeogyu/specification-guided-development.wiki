# SGD 0.3 alpha 1

[한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%901) · [Home](https://github.com/KimSeogyu/specification-guided-development/wiki/Home-English)

## Purpose and release identity

SGD `v0.3.0-alpha.1` adds TypeScript domain generation for asynchronous ports and removes Rust generation and the dependent row and partition profiles. Review the migration requirements before replacing an application’s SDK. Publishing a release does not update an existing agent session or application dependency.

This page describes public repository **1431237867**, release **424448049**, published **2026-10-26 15:54:02 UTC**. The tag resolves directly to commit `cff213dab3df15ef5ca4e172d49ef1e9c99960f7`. Source links below remain pinned to that commit. See the [published release](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.1).

## A private domain with injected ports

A domain binding maps existing TLA+ actions to methods and injected ports on a private state owner. It adds no policy or transitions. The generated domain keeps its machine in a closure and exposes ordinary events and operation methods. Public `send()` excludes operation start and completion events through both TypeScript types and runtime checks. The generated package exposes the domain facade, not a package subpath for its internal machine. See the [domain guide](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/docs/domain-code.md) and [facade generator](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/src/backends/domain-typescript.ts).

An operation commits its start transition before it calls the port. It refuses without calling the port if the model disables the start or if two revision increments are unavailable. Each operation owns its pending states. Only its start action can enter those states, and only its success or failure action can leave them. Completion must reach a non-pending state. These restrictions prevent reentrant calls and competing operations from starting another effect on the same pending owner. The [binding validator](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/src/domain-validation.ts) rejects overlapping roles and invalid protocols.

Actual port fulfillment selects success. Rejection or a synchronous throw selects failure. Business fields in the returned value do not select transitions: a fulfilled object whose `kind` is `failure` still represents fulfillment. Results preserve original values and errors, including `undefined`. If internal completion unexpectedly fails, `completion-rejected` retains the observed outcome.

Ports must be own, function-valued data properties. The factory rejects accessors and inherited methods and captures each function once. Later property replacement does not change an existing domain. Bind a method explicitly if it requires `this`. The facade, methods, result wrappers, and state snapshots are frozen; application payloads remain separate.

## Build and migrate

Use Node.js 22 or later, Java 17 or later, the pinned TLC JAR, and Lean **4.35.0** for domain generation. The domain example uses project version 2 with the `finite-owned` profile. Its build command supplies both `--jar` and `--lean`; installed packages expose the command through `sgd build`. TypeScript **7.0.2** is required for generation and included in the plugin runtimes. The published complete plugin archives target macOS arm64. Follow the [pinned installation guide](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/docs/plugins.md).

Current project versions are **v1 through v4**, with **TypeScript** as the generation target. Rust generators and the Rust analyzer are removed, together with the dependent v5 whole-row and v6 partition profiles. The [target tests](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/tests/targets.test.ts) explicitly reject Rust targets and retired versions. Keep an older SDK for applications that use these profiles until migration is complete. No Rust toolchain or Cargo is required by this release.

## Evidence and limits

Source inspection confirms separate validation, generation, and proof stages. TLC checks the configured finite model. Lean proves the serial operation contract for its numeric graph, including unique completion successors and exclusive pending-state entry. Read the [Lean protocol](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/proofs/domain/DomainProtocol.lean) and [proof runner](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/src/domain-proof.ts). This proof does not establish correctness of the TypeScript emitter, JavaScript runtime, external adapters, or application model.

The [native tests](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/tests/domain-typescript.test.ts) cover actual outcomes, spoofed events, reentrancy, port capture, types, and revision boundaries. The [integration test](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/tests/domain-compiler.test.ts) requires real TLC and Lean and skips when their paths are absent. This Wiki review inspected those sources but did not execute them. The release publisher reports passing required PR CI, copied-plugin checks, independently extracted archive checks, and generated TypeScript execution; those are publisher-reported results, not new executions by this review.

The contract covers one memory-only object in a trusted JavaScript runtime with unchanged generated code. Each factory call creates another owner. Payload fields are not cloned, deeply frozen, or validated. Port fulfillment does not establish atomic or durable external effects. Persistence, crash recovery, cancellation, timeout, automatic retry, and eventual completion remain outside this profile. A port that never settles leaves its operation pending.

## Separate Bend experiment

The [Bend experiment](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/docs/bend-evaluation.md) runs from a source checkout, not as an installed-plugin target. Bend 2.0.39 uses a BendTT kernel built with Lean 4.34.0, separate from the domain checker. Its finite transition laws do not create private ownership: callers can construct states directly. JavaScript FFI inputs require separate validation. It makes no production scalability claim.

No new Pele output is presented here. Existing historical diagrams retain their original model and tool scope; they are not evidence for this new domain implementation.
