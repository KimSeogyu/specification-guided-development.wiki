# Generated APIs

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English)

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

**Alpha.4 additions:** This page retains its pinned source baseline. See [retained operations and contract comparison](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English) for the new v2 operation binding, controlled contract comparison, MCP response changes, and prepared artifact lifecycle.

Generated APIs **commit only the transitions permitted for an owner’s current state and input**. Applications call these methods instead of writing protected state directly; the owner evaluates the model guards and updates state and revision together. The current profiles check transition admission at runtime rather than using per-state typestate. A call such as `send('Submit')` can therefore compile while disabled, in which case the owner rejects it and preserves state and revision.

## v2 finite state

| TypeScript | Rust |
| --- | --- |
| `createApprovalMachine()` | `ApprovalMachine::new()` |
| `isApprovalMachine(value)` | Concrete owner type in a separate crate |
| `machine.read()` | `machine.read()` |
| `machine.send('Approve')` | `machine.send(Event::Approve)` |

TypeScript returns `{ok:true,event,before,after}` on success or `{ok:false,reason,state}` on failure, with `disabled`, `unknown-event`, and `revision-exhausted` as the failure reasons. Rust expresses the result as `Result<Receipt,TransitionError>`. Its `Event::model_name()` and `Event::from_model_name()` methods convert between generated events and the original model labels.

Snapshot JSON contains `model`, `modelRevision`, `nodeId`, `revision`, and tagged `values`. Revision and integer model values use decimal strings to preserve exact values across the JavaScript Number precision boundary. Every successful transition, including a self-loop, increments revision; the owner rejects further dispatch at the u64 maximum.

The TypeScript owner stores its node and revision in a closure and freezes the public facade, methods, transition receipts, and snapshots. The module-local `WeakSet` behind `is<ClassName>` authenticates owners created by that module. Applications that receive an owner across a boundary should apply this check; structural copies and Proxies fail authentication.

The Rust owner stores private state in a separate crate and returns snapshots as independent owned copies. Its API excludes raw-state construction, mutable state references, `Clone`, `Deserialize`, and restore, restricting the paths through which a caller could inject arbitrary state. The contract requires safe Rust callers. Because the generated crate’s `forbid(unsafe_code)` applies only to that crate, consumer crates must maintain the same safety discipline.

Sources: [TS finite generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-typescript.ts), [Rust finite generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-rust.ts), [TS tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/owned-typescript.test.ts), [Rust tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/owned-rust.test.ts).

## v3 action selection from actual input

Build the [Fact example](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-merge/project.json), then use the generated TypeScript package as follows.

```ts
import { createFactMachine } from './dist/machine.js';
const facts = createFactMachine();
facts.send('A'); // Insert: stored A
facts.send('B'); // Clash: stored A, rejected B
facts.send('C'); // Clash: stored A, rejected C
facts.send('A'); // Same: preserve all model values
const snapshot = facts.read();
```

Rust uses `FactMachine::new()` to create the owner and `send("A")` to supply input. Generated guards select the action, so `send('Same')` supplies a payload identity named `Same` rather than selecting the Same action.

Inputs use immutable Unicode string identities with fixed comparison semantics. The owner distinguishes the scalar model string `"none"` from the data atom `none` using `kind:"string"` and `kind:"data"`, and attaches a domain tag to data. Arbitrary equality callbacks over user objects are outside this input representation.

A successful transition receipt contains `action`, `before`, `after`, and `updates`. The assignment origins in `updates` identify literals, inputs, and old-state variables, providing the information an adapter needs to connect complete application values. Symbolic snapshots represent model values without a `nodeId`; results use the TypeScript `ok` union or Rust `Result`.

## v4 separate payload and provenance

```ts
import { createFactEnvelopeMachine } from './dist/machine.js';
const facts = createFactEnvelopeMachine();
facts.send('A', 'r1'); // Insert
facts.send('B', 'r2'); // Clash
facts.send('B', 'r3'); // Clash: update the latest rejected provenance
facts.send('A', 'r4'); // Same: preserve the existing complete state
```

After this sequence, the model retains stored A/r1 and rejected B/r3. Rust uses the same primitive argument order, for example `send("A", "r1")`. The symbolic IR’s `inputs` determines the order and fixes the argument count at two or three. TypeScript also checks argument count and primitive representation at runtime, while domain tags keep identical strings from different domains distinct.

## Preparation and commit

Generated v3/v4 owners expose `read`, `prepare`, and `send`. Use `prepare` to inspect a proposed transition before committing it, or `send` to perform preparation and commit together.

```ts
const prepared = facts.prepare('B', 'r5');
if (prepared.ok) {
  // prepared.receipt is the proposed result. The owner has not changed yet.
  const result = prepared.commit();
  // This commit closure is bound to the original owner and revision.
}
```

A TypeScript preparation carries a commit closure bound to its original owner and revision. Discarding it leaves state unchanged; reuse returns `consumed-preparation`, and an old preparation after the owner advances returns `stale-preparation`. Other failure reasons are `invalid-input`, `disabled`, `ambiguous`, and `revision-exhausted`. The public receipt describes the proposed transition, while the preparation’s closure supplies the actual commit path.

Rust’s `prepare(&mut self, ...)` returns a `PreparedTransition<'_>` that borrows the owner. The caller inspects the proposal through `receipt()` and consumes the preparation with `commit(self)`, while Rust restricts conflicting access for the duration of the borrow. Commit updates the owner without invoking application callbacks; atomic coordination with external effects belongs to a separate integration contract.

Sources: [Symbolic TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-typescript.ts), [symbolic Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-rust.ts), [prepared-owner regression tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/prepared-owners.test.ts), [product-input tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/product-input-backends.test.ts).

## v1 declaration and dependency checkers

```ts
transition("Open", "Submit", "Submitted");
```

The v1 checker is a source-diagnostic tool that looks for the declared source/action/target triple in the graph. Applications remain responsible for connecting runtime state and handler effects. The Rust transition-only profile accepts either a function call or a macro containing the same three literals. When the same file also uses the dependency checker, choose the function form to satisfy that profile’s opaque-macro restriction.

```sh
node OUT/typescript/checker.mjs --root /absolute/app src/orders.ts
cargo run --manifest-path OUT/rust/Cargo.toml -- \
  --root /absolute/app src/orders.rs
```

Checkers examine supported syntax in the files explicitly supplied to them. TypeScript resolves internal imports through the native TS module resolver, leaving external packages and unresolved bare packages outside the internal dependency boundary. Rust analyzes supported `use`/`mod` constructs, so local dependencies should use `crate`, `self`, or `super` qualification. This analysis covers declared dependency boundaries rather than full Rust name resolution or runtime call order.

Next: [Row and partition ownership](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English), [guarantees and limitations](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English).

Sources: [v1 compiler contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/compiler.md), [TS checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/typescript.ts), [Rust checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/rust.ts).
