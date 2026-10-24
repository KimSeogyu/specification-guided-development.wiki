# Generated APIs

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English)

Generated APIs **provide no public path that commits a disallowed state into the owner**. They do not use per-state typestate to make every disabled call unrepresentable at the type level. For example, `send('Submit')` can compile. If the current state disables the call, the owner rejects it. The owner preserves state and revision.

## v2 finite state

| TypeScript | Rust |
| --- | --- |
| `createApprovalMachine()` | `ApprovalMachine::new()` |
| `isApprovalMachine(value)` | Concrete owner type in a separate crate |
| `machine.read()` | `machine.read()` |
| `machine.send('Approve')` | `machine.send(Event::Approve)` |

TypeScript returns `{ok:true,event,before,after}` on success and `{ok:false,reason,state}` on failure. The reasons are `disabled`, `unknown-event`, and `revision-exhausted`. Rust returns `Result<Receipt,TransitionError>`. `Event::model_name()` and `Event::from_model_name()` map events to and from their original model labels.

Snapshot JSON contains `model`, `modelRevision`, `nodeId`, a decimal-string `revision`, and tagged `values`. The owner also preserves integer model values as decimal strings. It does not depend on JavaScript Number precision. A successful self-loop also increases the revision. The owner rejects dispatch at the u64 maximum.

The TypeScript owner keeps its node and revision in a closure. It freezes the facade, methods, receipts, and snapshots. `is<ClassName>` uses a module-local `WeakSet` to authenticate the owner. A structurally identical object or Proxy does not become the original owner. A boundary that receives owners from elsewhere must actually use this authentication.

Rust owner fields are private. There is no raw-state constructor, mutable state reference, `Clone`, `Deserialize`, or restore API. A snapshot is an owned copy. The generated crate's `forbid(unsafe_code)` does not prohibit unsafe code in a separate consumer crate. The contract requires safe Rust callers.

Sources: [TS finite generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-typescript.ts), [Rust finite generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-rust.ts), [TS tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/owned-typescript.test.ts), [Rust tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/owned-rust.test.ts).

## v3 action selection from actual input

Build the [Fact example](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-merge/project.json). Then use its TypeScript package as follows.

```ts
import { createFactMachine } from './dist/machine.js';
const facts = createFactMachine();
facts.send('A'); // Insert: stored A
facts.send('B'); // Clash: stored A, rejected B
facts.send('C'); // Clash: stored A, rejected C
facts.send('A'); // Same: preserve all model values
const snapshot = facts.read();
```

Rust also uses `FactMachine::new()` and `send("A")`. The caller does not select an action name. `send('Same')` supplies a payload identity named `Same`. The generated guards select the action.

Inputs are immutable Unicode string identities. The owner distinguishes the model's scalar string `"none"` from a data atom named `none`. It uses `kind:"string"` and `kind:"data"`, respectively. Data also carries a domain tag. This is not an arbitrary Eq callback over user objects.

A successful receipt preserves `action`, `before`, `after`, and `updates`. `updates` records assignment origins: a literal, an input, or an old-state variable. A symbolic snapshot has no `nodeId`. TypeScript uses an `ok` union. Rust uses `Result`.

## v4 separate payload and provenance

```ts
import { createFactEnvelopeMachine } from './dist/machine.js';
const facts = createFactEnvelopeMachine();
facts.send('A', 'r1'); // Insert
facts.send('B', 'r2'); // Clash
facts.send('B', 'r3'); // Clash: update the latest rejected provenance
facts.send('A', 'r4'); // Same: preserve the existing complete state
```

The final model retains stored A/r1 and rejected B/r3. Rust uses primitive arguments in the same order, such as `send("A", "r1")`. The symbolic IR's `inputs` determines the order. The API has a fixed argument count of 2–3. TypeScript checks the argument count and primitive representation at runtime as well. The owner does not combine identical strings from different domains into one atom.

## Preparation and commit

Generated v3/v4 owners provide `read`, `prepare`, and `send`. `send` performs private preparation and commit together.

```ts
const prepared = facts.prepare('B', 'r5');
if (prepared.ok) {
  // prepared.receipt is the proposed result. The owner has not changed yet.
  const result = prepared.commit();
  // This commit closure is bound to the original owner and revision.
}
```

Discarding a TypeScript preparation does not change state. The owner rejects a consumed preparation with `consumed-preparation`. If the owner has advanced, it rejects an old preparation with `stale-preparation`. Other reasons are `invalid-input`, `disabled`, `ambiguous`, and `revision-exhausted`. A public receipt by itself is not a commit token.

Rust's `prepare(&mut self, ...)` returns a `PreparedTransition<'_>` that borrows the owner. Read the proposed receipt with `receipt()`. Consume the preparation with `commit(self)`. Rust restricts conflicting access to the owner while the borrow remains active. Preparation does not provide atomicity for external effects. Commit accepts no application callback.

Sources: [Symbolic TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-typescript.ts), [symbolic Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-rust.ts), [prepared-owner regression tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/prepared-owners.test.ts), [product-input tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/product-input-backends.test.ts).

## The v1 checker is a different kind of API

```ts
transition("Open", "Submit", "Submitted");
```

The checker checks whether the graph contains the triple in this declaration. It is not a v2-or-later owner API and does not connect handler effects or actual runtime state. The Rust transition-only checker accepts a function call or a macro form containing the same three literals. Use a function call when both checkers examine the same file. The dependency profile restricts opaque macros.

```sh
node OUT/typescript/checker.mjs --root /absolute/app src/orders.ts
cargo run --manifest-path OUT/rust/Cargo.toml -- \
  --root /absolute/app src/orders.rs
```

The checked scope is the explicitly supplied files and supported syntax. TypeScript internal imports use native TS module resolution, but external packages and unresolved bare packages remain outside the internal boundary. Rust analyzes supported `use`/`mod` constructs. It does not perform full Rust name resolution. Use `crate`, `self`, or `super` qualification for local dependencies. Import rules do not prove runtime call order.

Next: [Row and partition ownership](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English), [guarantees and limitations](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English).

Sources: [v1 compiler contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/compiler.md), [TS checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/typescript.ts), [Rust checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/rust.ts).
