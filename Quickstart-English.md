# Quickstart

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart-English)

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

The Approval example models submission after approval. Its v2 full-state owner retains both `phase` and `approved`, so the same `phase="New"` can permit or reject `Submit`.

## Prerequisites

Use Node.js 22 or later for the source checkout, with Java and the pinned `tla2tools.jar` for TLC. The Rust example also requires Cargo. CI uses Node 24 and Java 17; TypeScript and its unstable native API use **exactly 7.0.2**.

```sh
git clone https://github.com/KimSeogyu/specification-guided-development.git
cd specification-guided-development
git checkout 67514ec9be6ac1279f6060c5c33dc74f54557923
npm ci
node scripts/fetch-tlc.mjs
export TLA2TOOLS_JAR="$PWD/.runtime/tla2tools.jar"
npm run build
```

The `fetch-tlc.mjs` helper downloads the pinned JAR and verifies its integrity. The compiler accepts that prepared file as input. If you use an existing JAR, select one that matches the controlled profile's exact pin.

## Model and project

The [actual model](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/Approval.tla) starts with `phase="New", approved=FALSE` in `Init`. `Approve` changes the Boolean, enabling `Submit` to move to `Submitted`. The `Wait` action then provides a terminal self-loop. The [configuration](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/Approval.cfg) checks `TypeOK` and `ApprovedBeforeSubmission`.

```json
{
  "version": 2,
  "profile": "finite-owned",
  "name": "Approval",
  "spec": "Approval.tla",
  "config": "Approval.cfg",
  "targets": ["typescript", "rust"],
  "binding": { "className": "ApprovalMachine" }
}
```

```sh
node dist/cli.js build --project examples/approval/project.json \
  --jar "$TLA2TOOLS_JAR" --out .runtime/approval
node dist/cli.js inspect --ir .runtime/approval/automaton.json
node dist/cli.js visualize --ir .runtime/approval/automaton.json \
  --out .runtime/approval/view
```

Open `.runtime/approval/view/index.html` to inspect the concrete states with both variables. Use an empty output directory for the first generation. Keep application source in a separate location.

## Run TypeScript

```sh
npm install --prefix .runtime/approval/typescript
npm run build --prefix .runtime/approval/typescript
node --input-type=module <<'JS'
import { createApprovalMachine } from './.runtime/approval/typescript/dist/machine.js';
const machine = createApprovalMachine();
console.log(machine.send('Submit'));  // disabled; state and revision unchanged
console.log(machine.send('Approve')); // success
console.log(machine.send('Submit'));  // success
console.log(machine.send('Wait'));    // a successful self-loop also increments revision
console.log(machine.read());
JS
```

The first `Submit` preserves the current state and returns a rejection; the call after `Approve` succeeds. The owner updates `approved` through its transitions, while `read()` returns an independent snapshot.

## Integrate Rust

Read `.runtime/approval/rust/README.md` for the generated package name and path-dependency alias. Configure those values in a separate consumer. The example below uses the alias `authority`.

```rust
#![forbid(unsafe_code)]
use authority::{ApprovalMachine, Event};

fn main() {
    let mut machine = ApprovalMachine::new();
    assert!(machine.send(Event::Submit).is_err());
    machine.send(Event::Approve).unwrap();
    machine.send(Event::Submit).unwrap();
    let snapshot = machine.read();
    println!("{snapshot:?}");
}
```

The following command checks the generated owner crate. Run the consumer's build and tests separately to verify its integration.

```sh
cargo check --manifest-path .runtime/approval/rust/Cargo.toml
```

## Check for changes

```sh
node dist/cli.js build --project examples/approval/project.json \
  --jar "$TLA2TOOLS_JAR" --out .runtime/approval --check
```

`--check` repeats validation and generation from current inputs, then compares the result with existing owned output in read-only mode.

For a requirement change, update the model and invariants first. Review the differences before regenerating without `--check`. Keeping the model as the policy source makes later generation reproducible.

Next: [Generated APIs](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English), [Project Schema](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema-English), [Verification and Development](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English).

Sources: [Approval project](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/project.json), [finite guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-typescript.ts), [Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-rust.ts), [TLC helper](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/scripts/fetch-tlc.mjs).
