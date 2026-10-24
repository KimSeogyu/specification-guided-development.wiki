# Row and Partition Ownership

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English)

The immutable identities in v3/v4 do not automatically establish actual Fact equality or metadata preservation. V5 connects native row representations to the model. V6 combines results across rows in a closed fold. Both stages are **separate from storage-writer authority**.

## The problem v5 addresses

If actual Fact equality excludes `received_ts`, comparing serialized versions of every field changes the contract. Discarding fields that equality omits loses the original receipt time. V5 derives payload identity `q` from supported Rust `PartialEq::eq`. Provenance `p` retains original values that equality omits or normalizes.

For admitted types, the intended law is that `q(a)=q(b)` agrees with native Eq. The encoding uses typed, ordered, length-delimited exact bytes. The encoding does not use a hash, `Debug`, Unicode normalization, or conversion through JavaScript Number to define equality. The supported Kline quotient treats only schemas 1 and 2 as one payload class. Provenance retains the original schema.

The binding must classify every field as payload, provenance, or both. Model updates must also copy a complete incoming row, a complete old row, or both initial sentinels together. Mixing payload and provenance from different origins fails.

## Rust row owners

Include the generated adapter as a private module in the audited application. Connect the separate primitive authority crate. The example shows the integration inside that private-module boundary.

```rust
let mut owner = adapter::FactOwner::<KlineFact>::new();
let effect = owner.write(incoming_row)?;
let stored = owner.stored();
let rejected = owner.rejected();
let snapshot = owner.read();
```

`FactOwner<T>` has a sealed bound that admits only the analyzed concrete Facts, not an arbitrary `T: Eq`. The adapter completes encoding, cloning, complete-row selection, and source-action identification before commit. It then commits the primitive preparation for the original owner. Only audited owned-field moves remain after commit.

`WriteEffect` preserves actual source action IDs. There is no configuration for arbitrarily mapping Same or Clash to another result. Action names alone do not establish business meaning. The model relation and native behavior tests remain necessary.

## TypeScript complete-row DTOs

Below, `rawFields` means an object containing **every original representation field** of the corresponding Fact. Check the types from the generated package. Check the actual [native fixture](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/parangsae/crates/collector/src/funding_codec_tests.rs). This is not a runnable example with arbitrarily omitted fields.

```ts
const row = createKlineFactRow(rawFields);
const owner = createKlineFactOwner();
const result = owner.write(row);
const { stored, rejected, state } = owner.read();
```

The row factory throws `TypeError` (`ROW303`) for an invalid representation. It does not return the result union that `write` uses. i64 uses `bigint`, u32 uses an integer Number within range, and enums use admitted variant names. The factory copies exact own data properties into a frozen token. It rejects accessors. An owner accepts only rows authenticated privately for that Fact and module instance. The owner rejects copied, forged, cross-Fact, and foreign-module tokens.

`write` returns `{ok:true,effect,receipt}` on success and `{ok:false,reason,state}` on failure. The DTO validates the audited representation. It does not implement every constructor precondition of Rust `Symbol::new`, Qty, Amount, or other native types. Distinguish equality/encoding agreement for values admitted by native types from the DTO's broader representation range.

Sources: [v5 TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-typescript.ts), [v5 Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-rust.ts), [row-binding validation](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding.ts), [native row tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/row-backends.test.ts).

## v6 closed partition folds

V6 validates the v5 row relation, a v2 finite controller, and separate literal TLA family metadata together. Callers supply no key function, equality relation, controller event, receipt, or writer callback. Generated code delivers the actual observations from private row owners to the private aggregate controller.

Each family's key contains 1–3 distinct, ordered raw i64 payload fields. The symbol is an exact string payload, and time is an exact i64 payload. The supported calendar computes a UTC day index by dividing nonnegative microseconds by `86_400_000_000`. Every baseline and incoming row must have the same exact symbol and day. This checks consistency within the supplied data. It does not bind the data to an actual selected file or dataset.

The example shows the Rust API. The native caller handles the report rather than relying on an application-specific `inspect` function.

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

TS batch arrays must be dense own-data arrays without holes, accessors, or extra properties. Authentication rejects copied or forged handles and invalid receivers. The handle rejects a second attempt to consume it. Rust's `into_report(self)` consumes the value. Both results are unbound data, not filesystem permissions.

## Aggregation semantics

| Result | Returned data |
| --- | --- |
| `Write` | Complete trial rows in signed i64 tuple-key order |
| `Noop` | The exact original baseline, including order and duplicates |
| `Refused` | The original baseline, every stored/rejected conflict pair in encounter order, and inserted=0 |

A duplicate baseline key keeps the last owner. Replay does not contribute to incoming counts. Incoming Same and repeated Clash actions count as separate observations even if they leave the state unchanged. Refused retains the complete unchanged count. Provisional insertions do not escape.

Counts use checked u64 arithmetic. TS represents them as bigint. A TS group is `{symbol,dayIndex:bigint}` or `null`. Any failure in a row, group, counter, control, close, or consume check discards the entire private trial. No successful report escapes.

**The finite controller does not mathematically prove the implementation of arbitrary-size maps, batches, or counters.** Generated code and native tests support a separate contract for the collection runtime. The output receipt records `storageAuthority:false`.

Sources: [v6 guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-fold.md), [composition](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-composition.ts), [family contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-contract.ts), [TS fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-typescript.ts), [Rust fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-rust.ts), [TS tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-typescript.test.ts), [Rust tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-rust.test.ts).
