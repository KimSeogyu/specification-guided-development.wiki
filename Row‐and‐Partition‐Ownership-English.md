# Row and Partition Ownership

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English)

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

V5 and v6 connect the immutable identities from v3/v4 to actual application data. V5 binds complete Rust Facts, including their equality and metadata, to the model; v6 combines row transitions into a closed fold. The result is an **unbound data report** for use before persistence, with actual file loading and writer authority connected at a separate boundary.

## The problem v5 addresses

When Fact equality excludes `received_ts`, value equality and original-data preservation need separate representations. Comparing a serialization of every field changes equality, while discarding excluded fields loses the original receipt time. V5 derives payload identity `q` from supported Rust `PartialEq::eq` and retains omitted or normalized original values in provenance `p`.

For admitted types, the binding is intended to make `q(a)=q(b)` agree with native Eq. It uses exact byte encodings with explicit field types, order, and lengths, rather than hashes, `Debug`, Unicode normalization, or JavaScript Number conversion. The supported Kline quotient, for example, groups only schemas 1 and 2 into one payload class while preserving the original schema in provenance.

The binding classifies every field as payload, provenance, or both. Each model update must copy a complete incoming row, a complete old row, or both initial sentinels together. The binding check rejects updates that combine payload and provenance from different origins.

## Rust row owners

Include the generated adapter as a private module in the audited application and connect its separate primitive authority crate. The example shows how code within this boundary supplies a complete row and reads the result.

```rust
let mut owner = adapter::FactOwner::<KlineFact>::new();
let effect = owner.write(incoming_row)?;
let stored = owner.stored();
let rejected = owner.rejected();
let snapshot = owner.read();
```

`FactOwner<T>` uses a sealed bound restricted to analyzed concrete Facts, preserving the representation and equality established by the adapter rather than accepting arbitrary `T: Eq` implementations. The adapter completes encoding, cloning, complete-row selection, and source-action identification before committing the primitive preparation bound to the original owner. Only audited owned-field moves remain after commit.

`WriteEffect` passes through the original model action IDs. Omitting a separate Same/Clash outcome mapping keeps callers from redefining generated policy; the model relation and native behavior tests establish each action’s business meaning.

## TypeScript complete-row DTOs

The `rawFields` object below must contain **every original representation field** of the corresponding Fact. Build it from the generated package’s types and the [native fixture](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/parangsae/crates/collector/src/funding_codec_tests.rs). This snippet illustrates API usage; supplying those fields makes it runnable.

```ts
const row = createKlineFactRow(rawFields);
const owner = createKlineFactOwner();
const result = owner.write(row);
const { stored, rejected, state } = owner.read();
```

The row factory validates and copies exact own data properties into a frozen token. It represents i64 as `bigint`, u32 as an integer Number within range, and enums as admitted variant names. Invalid representations or accessors raise `TypeError` (`ROW303`), which callers handle separately from the `write` result union. The owner accepts only tokens authenticated for its Fact and module instance, rejecting copies, forgeries, cross-Fact tokens, and foreign-module tokens.

`write` returns `{ok:true,effect,receipt}` on success or `{ok:false,reason,state}` on failure. DTO validation covers the audited representation, with equality and encoding agreement for values admitted by native types. The DTO representation can be broader than the values accepted by Rust `Symbol::new`, Qty, Amount, and other constructors. Application input validation must also account for those preconditions.

Sources: [v5 TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-typescript.ts), [v5 Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-rust.ts), [row-binding validation](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding.ts), [native row tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/row-backends.test.ts).

## v6 closed partition folds

V6 checks the v5 row relation, v2 finite controller, and separate literal TLA family metadata to generate the fold. Private row owners deliver their actual transition observations to the private aggregate controller. Key functions, equality decisions, controller events, receipts, and writer callbacks therefore stay outside the public fold arguments.

Each family key contains one to three distinct raw i64 payload fields in a defined order. Symbol uses an exact string payload, and time uses an exact i64 payload; nonnegative microseconds divided by `86_400_000_000` yield the UTC day index. The fold checks that every baseline and incoming row belongs to the same symbol and day. Resource binding must then connect that data group to the selected file and dataset.

Rust consumes the closed fold result once to obtain a report, which the native caller handles by variant. This example shows the branches directly instead of relying on an application-specific `inspect` function.

```rust
let closed = adapter::fold_partition(baseline, incoming)?;
let report = closed.into_report()?;
match report {
    adapter::UnboundPartitionReport::Write { rows, counts, .. } => { /* Handle data. */ }
    adapter::UnboundPartitionReport::Noop { rows, counts, .. } => { /* Handle data. */ }
    adapter::UnboundPartitionReport::Refused { original, conflicts, counts, .. } => {
        /* Handle the original rows and every conflict observation. */
    }
}
```

TypeScript uses a function per Fact and a single-use frozen handle.

```ts
const row = createFundingFactRow(rawFields);
const folded = foldFundingFact({ baseline, incoming: [row] });
if (!folded.ok) throw new Error(folded.reason);
const consumed = folded.value.intoReport();
if (!consumed.ok) throw new Error(consumed.reason);
const report = consumed.value; // kind: Write | Noop | Refused
```

TypeScript accepts dense own-data arrays without holes, accessors, or extra properties. Private authentication and consumption tracking reject copied or forged handles, invalid receivers, and repeated consumption. Rust expresses the same single-use contract by consuming the value in `into_report(self)`.

## Aggregation semantics

| Result | Returned data |
| --- | --- |
| `Write` | Complete trial rows in signed i64 tuple-key order |
| `Noop` | The exact original baseline, including order and duplicates |
| `Refused` | The original baseline, every stored/rejected conflict pair in encounter order, and inserted=0 |

When baseline keys repeat, the last row’s owner wins, but this replay does not contribute to incoming counts. Each incoming Same or repeated Clash remains a separate observation, even when state does not change. A Refused result retains the complete unchanged count and resets inserted to zero, keeping provisional insertions out of the returned result.

Counts use overflow-checked u64 arithmetic, represented as bigint in TypeScript. A TypeScript group is `{symbol,dayIndex:bigint}` or `null`. A failure in any row, group, counter, control, close, or consume check discards the entire private trial without returning a successful report.

The finite controller covers observations and the close/consume sequence, while generated runtime code and native tests cover map, batch, and count behavior. The output receipt identifies this data-processing scope with `storageAuthority:false`; the roadmap describes the remaining collection-proof and storage boundaries.

Sources: [v6 guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-fold.md), [composition](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-composition.ts), [family contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-contract.ts), [TS fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-typescript.ts), [Rust fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-rust.ts), [TS tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-typescript.test.ts), [Rust tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-rust.test.ts).
