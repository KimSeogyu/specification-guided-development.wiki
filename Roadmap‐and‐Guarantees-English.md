# Guarantees, Limitations, and Roadmap

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English)

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

## Implementation direction

SGD’s implementation direction is to **let generated code own protected state and data, with permitted APIs controlling access to each next state**. Current executable profiles provide this structure for one live object and for closed data folds. Making every invalid application path statically unrepresentable requires the same ownership model across actual source, resource, and effect boundaries.

The central design concern is who can create and own state, inputs, rows, folds, and resources. Hashes, receipts, and freshness checks support this structure by detecting drift between analyzed sources and generated output. Each stage identifies the API that grants the next authority, together with any remaining alternative call paths. Closing those paths requires ownership changes as well as checks.

## Implemented guarantees and scope

| Implementation | Current guarantee scope | Separate integration obligations |
| --- | --- | --- |
| v1 diagnostics | Supported declarations/imports in supplied files | Actual runtime state and guards |
| v2 full owner | Transitions of one live object retaining every supported scalar | Persistent entity identity, reset prevention |
| v3/v4 symbolic owner | Dispatch on actual inputs under the admitted equality/copy grammar | Arbitrary TLA+, mutable objects/custom equality |
| v5 row binding | Live relation between audited native Eq and complete rows | Every constructor precondition, all-target IO closure |
| v6 closed fold | Generated runtime for row/control observations, counts, ordering, and refusal | Actual loaded-file, writer, or transaction authority |
| Source-scope | A small closed Rust language across discovered targets | General Rust admission, complete current Parangsae coverage |
| Codec recipe | Selected codec/constructor closure and captured inputs | Existing Parquet compatibility, a generated File owner |
| Resource protocol | Required source predicates and the abstract accepted/disabled relation | Actual open/rename, durability, safe retry |

The execution contract assumes a trusted JavaScript realm and unchanged generated module, or safe Rust callers with the stated toolchain and dependency trust. Malicious changes to generated source or global intrinsics require separate deployment and runtime controls. Source-scope and codec rechecks detect ordinary changes between analysis stages, but do not create an atomic filesystem snapshot.

## Supported grammar and generation requirements

V2 preserves strings, Booleans, and integers whose scalar kinds remain stable across reachable states. Executable generation requires one initial state and a deterministic successor for each state/action pair. It rejects compound state, model values, parameterized executable actions, multiple initial states, and ambiguous successors. Model-only inspection can retain some nondeterminism for visualization.

V3/v4 use a restricted grammar for equality, membership, Boolean guards, and literal/input/old-state copying. Arbitrary arithmetic, ordering, cardinality, mutable payloads, and CHOOSE require another modeling approach or a profile extension. The same applies to recursive or operator-valued helpers, compound state, and general fairness/liveness. A check that reaches its variable, action-case, orbit, or input-case limit fails rather than returning partial success.

Current symbolic limits are 12 root variables, 256 normalized action cases, and 10,000 orbits. Product/mixed orbit checking, the oracle, and erasure also have a limit of 250,000 attempted input cases. The pinned source references define the detailed grammar and each profile’s additional file and AST limits.

## Reading verification evidence

Read verification evidence according to the role of each layer.

- **Finite models and symbolic relations:** TLC checks the configured two-atom finite instance, while equality/copy orbit checks cover equivalent input cases within the supported grammar. The orbit argument and differential tests remain distinct from a machine-checked compiler correctness proof.
- **Relations between models:** `refine` compares the supplied IR’s initial and full projected states, enabled/disabled inputs, and action classification. Original source/TLC provenance and the actual application adapter require their own evidence. `parent` and dashed containment links show model placement; refinement uses a separate check.
- **Execution and observations:** `prepare` stages an atomic commit of owner state, while database and file transactions belong to the integration contract. A successful no-change action still records an observation and increments revision, so state stutters remain visible.
- **Collections and storage:** The v6 finite controller covers observations, closure, and consumption; generated runtime code and native tests cover map, batch, and count behavior. A mathematical proof for arbitrary-size collection implementations and authority over actual loaded files and writers remain separate work.
- **Failed external operations:** An uncertain Write result supports neither an unchanged-bytes assumption nor a safe retry. `Replaced` records a successful observation; power-loss durability requires an additional contract.

## Production integration status

The latest [production-goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md) records integration of the v6 fold and required source/model verifier for four collector Facts in Parangsae main. It also records an SDK dependency-maintenance cycle at the pinned SHA. This moves the work from SDK examples into actual application integration. Live collector operation, stored data, and trading readiness remain separate operational validation areas.

Physical paths, loading, and writer/log dispatch currently remain ordinary application code. The next implementation connects the selected dataset/symbol/day and actual baseline origin to private native resource identity, static codec/writer ownership, and coverage-before-write. It must also close bypass paths through additional targets, aliases, and alternative sinks.

## Next implementation steps

1. Bind actual selected File open/decode operations and the baseline to generated authority.
2. Connect the unbound fold to actual replacement, diagnostics, and coverage. Restrict bypass writers and sinks.
3. Establish the controlled expected-source boundary for codec-output bootstrap and regeneration.
4. Define persistent identity, restart, effect atomicity, isolation, and durability contracts where required.
5. Demonstrate sustainable maintenance through repeated actual Parangsae feature additions, requirement changes, and defect fixes.
6. Complete host acceptance through a full installed-Codex development loop and activation checks in the existing Desktop session.

Evidence now covers the staged finite-model workflow through installed Claude and installation/MCP operation through both plugins. It also records import/source-profile repairs and a failed attempt, showing the current workflow with its required interventions. Remaining maintenance scenarios will evaluate single-pass reliability and sustainable adoption across the application.

## Release additions: alpha.4

[Alpha.4](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English) adds a v2 synchronous retained-payload boundary and public controlled v3/v4 contract comparison. The comparison uses a supplied baseline; independent baseline selection, a preservation gate, and native application-wide authority remain unestablished. Ordinary return-time payload retention is separate from deep immutability, crash durability, or business-level retry safety.

This addition uses `2fc9b5247e003425bd7a161af8210e35d2643bfe`. The profile discussion above retains its historical source baseline. MCP consumers must also account for summary-by-default responses and typed TLC failure diagnostics.

## Updating these documents

Use the latest `production-goal.md` together with actual schemas, generators, and tests to establish current status. `implementation-plan.md` records the initial prototype, while `production-plan.md` and some profile guides retain pending-integration wording from earlier milestones. Keeping that history separate makes it possible to describe both the implemented v6 fold and unfinished storage authority accurately.

Record the source SHA, actual release scope, checks executed, and evidence inspected with each update. Associate CI results with their exact commit so earlier successful runs remain distinct from verification of the new version.

Sources: [Current goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md), [finite contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [symbolic contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/symbolic-owned.md), [product contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/product-inputs.md), [partition design](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-authority-design.md), [native pilot](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md), [verification history](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md).
