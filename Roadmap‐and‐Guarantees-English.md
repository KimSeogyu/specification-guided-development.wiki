# Guarantees, Limitations, and Roadmap

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English)

## The most important distinction

**Preventing a rule-breaking state transition from being committed inside an owner** is different from **making every invalid application path statically unrepresentable**. SGD currently provides restricted executable profiles for the first goal. Work continues on actual source, resource, and effect boundaries for the second goal.

Adding hashes, receipts, or checkers of checkers does not by itself close that gap. The central questions concern ownership and authority. Who creates and owns actual state, inputs, rows, folds, and resources? Which APIs alone obtain the next authority? Freshness is a supporting mechanism that checks whether this structure has drifted from its sources.

## What can be claimed today

| Implementation | Exact guarantee scope | Guarantees that do not follow |
| --- | --- | --- |
| v1 diagnostics | Supported declarations/imports in supplied files | Actual runtime state and guards |
| v2 full owner | Transitions of one live object retaining every supported scalar | Persistent entity identity, reset prevention |
| v3/v4 symbolic owner | Dispatch on actual inputs under the admitted equality/copy grammar | Arbitrary TLA+, mutable objects/custom equality |
| v5 row binding | Live relation between audited native Eq and complete rows | Every constructor precondition, all-target IO closure |
| v6 closed fold | Generated runtime for row/control observations, counts, ordering, and refusal | Actual loaded-file, writer, or transaction authority |
| Source-scope | A small closed Rust language across discovered targets | General Rust admission, complete current Parangsae coverage |
| Codec recipe | Selected codec/constructor closure and captured inputs | Existing Parquet compatibility, a generated File owner |
| Resource protocol | Required source predicates and the abstract accepted/disabled relation | Actual open/rename, durability, safe retry |

TypeScript assumes a trusted realm and unchanged generated module. Rust assumes safe callers and the stated toolchain/dependency trust. The contract does not claim that an executable owner stops malicious changes to generated source or global intrinsics.

## Unsupported means rejected

V2 supports only strings, Booleans, and integers whose scalar kinds remain stable. Executable generation rejects compound state, model values, parameterized executable actions, and multiple initial states. It also rejects distinct successors for one state/action pair. Model-only inspection may retain some nondeterminism.

V3/v4 use a restricted grammar centered on equality, membership, Boolean guards, and literal/input/old-state copying. Arbitrary arithmetic, ordering, cardinality, mutable payloads, CHOOSE, recursive or operator-valued helpers, compound state, and general fairness/liveness are outside the profile. Limits apply to variables, action cases, and orbit/input cases. The checker fails at a limit rather than reporting partial success.

The current general symbolic limits are 12 root variables, 256 normalized action cases, and 10,000 orbits. Product/mixed orbit checking, the oracle, and erasure also apply a limit of 250,000 attempted input cases. Read the pinned source references for the detailed grammar. Check each profile's separate file/AST limits.

## Do not conflate models and implementations

- TLC's two-atom finite instance and the equality/copy orbit argument are distinct evidence.
- The orbit argument and differential tests are not a machine-checked correctness proof of the compiler.
- `refine` checks the supplied IR's initial and full projected states, enabled/disabled inputs, and action classification. Original source/TLC provenance and the actual application adapter are separate requirements.
- `parent` containment and dashed diagram links are not refinement.
- `prepare` prepares an owner's atomic state commit. It is not a database or file transaction.
- A successful no-change action is an observation and increments revision. A state stutter must not be erased as if no observation occurred.
- An unknown outcome after a failed Write does not mean unchanged bytes. A recorded `Replaced` does not establish power-loss durability either.

## Current position against the production goal

The latest [production-goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md) at the pinned SHA records integration in Parangsae main. This includes the v6 fold for four collector Facts and the required source/model verifier. The record also documents an SDK dependency-maintenance cycle. This is progress beyond examples contained only in the SDK. This Wiki explains that record. It does not claim new verification of Parangsae's live collector, stored data, or trading readiness.

The same record states that actual physical paths, loading, and writer/log dispatch remain unbound application code. The next boundary covers the selected dataset/symbol/day and actual baseline origin. It also covers private native resource identity, static codec/writer ownership, and coverage-before-write. It must close paths through additional targets, aliases, and alternative sinks.

## Unfinished work

1. Bind actual selected File open/decode operations and the baseline to generated authority.
2. Connect the unbound fold to actual replacement, diagnostics, and coverage. Restrict bypass writers and sinks.
3. Establish the controlled expected-source boundary for codec-output bootstrap and regeneration.
4. Define persistent identity, restart, effect atomicity, isolation, and durability contracts where required.
5. Demonstrate sustainable maintenance through repeated actual Parangsae feature additions, requirement changes, and defect fixes.
6. Complete remaining host acceptance. This includes a full development loop through installed Codex and activation checks in the existing Desktop session.

Evidence covers the installed-Claude staged finite-model workflow and installation/MCP operation through both plugins. The record also retains import/source-profile repairs and a failed attempt. Do not turn that evidence into a claim of single-pass reliability or complete application adoption.

## Updating these documents

Prioritize the latest `production-goal.md` and the actual schemas, generators, and tests. `implementation-plan.md` records the initial prototype. `production-plan.md` and pending-integration wording in some profile guides contain earlier milestone context. Do not describe the implemented v6 fold as absent. Do not describe abstract resource support as completed storage authority.

For each update, revise the source SHA, actual release scope, checks executed, and evidence only inspected. Do not reuse a previous CI success as evidence for a new commit without the corresponding verification.

Sources: [Current goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md), [finite contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [symbolic contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/symbolic-owned.md), [product contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/product-inputs.md), [partition design](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-authority-design.md), [native pilot](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md), [verification history](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md).
