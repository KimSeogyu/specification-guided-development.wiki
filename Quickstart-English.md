# Quickstart

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart-English)

This example uses `approved` to determine whether the model permits `Submit`. The phase can stay at `phase="New"` in both cases. The example uses a v2 full-state owner, not a v1 projection.

## Prerequisites

A source checkout requires Node.js 22 or later. A real TLC run also requires Java and the pinned `tla2tools.jar`. The Rust example requires Cargo. CI uses Node 24 and Java 17. The project pins TypeScript to **exactly 7.0.2**. This pin also applies to its unstable native API.

```sh
git clone https://github.com/KimSeogyu/specification-guided-development.git
cd specification-guided-development
git checkout 67514ec9be6ac1279f6060c5c33dc74f54557923
npm ci
node scripts/fetch-tlc.mjs
export TLA2TOOLS_JAR="$PWD/.runtime/tla2tools.jar"
npm run build
```

The explicit helper `fetch-tlc.mjs` downloads the pinned JAR. The helper also checks its integrity. The compiler itself does not download the JAR automatically. An existing JAR must also match the controlled profile's exact pin.

## Model and project

The [actual model](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/Approval.tla) starts with `phase="New", approved=FALSE` in `Init`. `Approve` changes the Boolean. `Submit` moves to `Submitted` only when `approved=TRUE`. `Wait` is a terminal self-loop. The [configuration](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/Approval.cfg) checks `TypeOK` and `ApprovedBeforeSubmission`.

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

Open `.runtime/approval/view/index.html` to inspect the full concrete states. The output directory must be empty for the first generation. Do not put application source in that output directory.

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

The API does not let a caller directly assign `approved=true`. A change to a snapshot cannot change the owner's state.

## Integrate Rust

Read the generated `.runtime/approval/rust/README.md` for the actual package name and path-dependency alias. Configure a separate consumer with these values. Configure the `authority` alias for this example. Use the following code in that consumer.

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

Use the following command to check the Rust crate for the generated owner. Build the consumer separately. Test the consumer separately.

```sh
cargo check --manifest-path .runtime/approval/rust/Cargo.toml
```

## Check for changes

```sh
node dist/cli.js build --project examples/approval/project.json \
  --jar "$TLA2TOOLS_JAR" --out .runtime/approval --check
```

`--check` validates the current inputs again. It generates output from those inputs. Then it compares the result with the owned output. It does not update managed files.

When a requirement changes, first update the model and invariants. Review the differences. Explicitly regenerate without `--check`. Do not edit generated code directly to make a check pass.

Next: [Generated APIs](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English), [Project Schema](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema-English), [Verification and Development](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English).

Sources: [Approval project](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/project.json), [finite guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-typescript.ts), [Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-rust.ts), [TLC helper](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/scripts/fetch-tlc.mjs).
