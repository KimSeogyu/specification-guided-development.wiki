# Project schema

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema-English)

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

**Alpha.4 additions:** This page retains its pinned source baseline. See [retained operations and contract comparison](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English) for the new v2 operation binding, controlled contract comparison, MCP response changes, and prepared artifact lifecycle.

Project JSON selects specification files, generation targets, and code bindings. TLA+ holds transition policy, while JSON records the correspondence between the model and code. Each version's strict schema validates this configuration.

The compiler resolves `spec`, `config`, `application`, and referenced project paths relative to their project JSON. A v5 source manifest uses the application root as its base.

## Selecting a version

| Version | Required structure | Purpose and constraints |
| --- | --- | --- |
| 1 | `name`, `spec`, `config`, `stateVariable`, `targets`, `binding` | Projection onto one nonempty string state; optional `parent` is for visualization |
| 2 | `profile:"finite-owned"`, `name`, `spec`, `config`, `targets`, `binding.className` | Full scalar state and named, unparameterized actions |
| 3 | `profile:"symbolic-owned"`, otherwise the same outer fields as v2 | One input from an opaque domain |
| 4 | `profile:"symbolic-owned"`, otherwise the same outer fields as v2 | Two or three independent opaque domains, fixed argument order |
| 5 | `profile:"row-owned"`, `name`, `spec`, `config`, `application`, `targets`, `binding` | `binding.row` connects Rust Facts to payload/provenance pairs |
| 6 | `profile:"partition-fold"`, `name`, `application`, `targets`, `models`, `binding` | References row/control/families instead of top-level `spec/config` |

`targets` contains at least one of `typescript` and `rust`. Generated class names use alphanumeric characters and start with an uppercase letter. V5/v6 default to `rustCrateMode:"standalone"`. Select `workspace` to omit the nested workspace declaration from the generated Cargo manifest.

## v1 diagnostic bindings

```json
{
  "version": 1,
  "name": "Order",
  "spec": "Order.tla",
  "config": "Order.cfg",
  "stateVariable": "state",
  "targets": ["typescript", "rust"],
  "binding": { "kind": "transition", "function": "transition" }
}
```

For dependency checks, replace the binding as follows. Map each projected state exactly once. Code paths are relative to the application root that you supply to the checker. The compiler rejects parent traversal.

```json
{
  "kind": "dependency",
  "modules": {
    "Handler": ["src/handler"],
    "Service": ["src/service"],
    "Gateway": ["src/gateway"]
  }
}
```

TLA+ edges determine permitted imports between modules; imports within the same mapped module remain permitted. Dependency decisions use source and target modules independently of action names. The `parent: {"model":"Architecture","state":"Service"}` setting supplies the containment position for visualization.

## v3 and v4 inputs

The v3 [Fact project](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-merge/project.json) uses `version:3`; the v4 [Envelope project](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-envelope/project.json) uses `version:4`. Input names, domains, and order come from the bounded binders in TLA+ `Next`.

```tla
Next ==
  \E v \in Values, provenance \in Receipts:
    \/ Insert(v, provenance)
    \/ Same(v, provenance)
    \/ Clash(v, provenance)
```

V4 actions receive the complete binder list directly in declaration order. Give each configured domain at least two distinct untyped model atoms, with separate elements across domains. The compiler rejects shared domains and dependent ranges as unsupported configurations.

## v5 row binding

V5 uses `binding.row.version:1` and `profile:"rust-whole-row-v1"`.

- `source.manifest`: the Cargo manifest within the application
- `source.module`: the `crate::...` path of definitions to analyze
- `source.facts[]`: each Fact's `name`, public `rustPath`, and explicit `metadata` field list
- `model.payloadInput`, `model.provenanceInput`: the two inputs of the v4 model
- `model.pairs`: exactly two complete-row state roles of the form `{name,payload,provenance}`

A row update takes payload and provenance together from the same incoming or old-state row. Mixed origins fail binding validation. Generated results use the original TLA+ action IDs, so the schema excludes a separate `outcomes` mapping. See the [row-owned guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/row-owned.md) for a complete configuration and [row-binding-types.ts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding-types.ts) for the schema.

## v6 composition

```json
{
  "version": 6,
  "profile": "partition-fold",
  "name": "FactPartition",
  "application": "../..",
  "targets": ["typescript", "rust"],
  "models": {
    "row": { "project": "fact-write.json" },
    "control": { "project": "partition-control.json" },
    "families": { "spec": "PartitionFamilies.tla", "operator": "PartitionFamilies" }
  },
  "binding": { "className": "FactPartitionMachine", "rustCrateMode": "workspace" }
}
```

Reference a v5 row project for the same application and a v2 control project. A separate literal TLA definition declares each family's key, symbol, time, and dataset vocabulary. The supported calendar is `utc-micros-nonnegative-day-v1`. See [row and partition ownership](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English) for the concrete restrictions.

## Project and IR version mapping

- Project v1 uses a projected automaton with `version:1`.
- The v2 graph also has `version:1`. Its `kind:"exact-finite"` field identifies the graph type.
- Project v3 uses symbolic IR v1; v4/v5 use symbolic IR v2.
- Mixed opaque/finite inputs use the library lowering `profile:"protocol"` and symbolic IR v3. Supported project versions remain v1–v6.
- V6 uses a partition plan combining a row symbolic relation with finite control.

Sources: [v1 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/types.ts), [v2 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/finite-types.ts), [symbolic schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-types.ts), [v5 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding-types.ts), [v6 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-types.ts), [version dispatch](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts).
