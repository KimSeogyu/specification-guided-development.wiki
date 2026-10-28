# Design and architecture

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture-English)

**Alpha.3 compatibility:** The current release uses `sgd-build-summary-v2` and `projected-tlc`, and removes `src/resource-protocol.ts` and its specialized validator tests. The examples below retain their historical source pin. See the [alpha.3 guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English); do not treat these older APIs or summaries as the current contract.

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

**Alpha.4 additions:** This page retains its pinned source baseline. See [retained operations and contract comparison](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English) for the new v2 operation binding, controlled contract comparison, MCP response changes, and prepared artifact lifecycle.

## Connect model rules to state ownership

SGD keeps behavior rules in TLA+ and uses bindings to connect model names to code locations and types. The compiler derives transitions and Same/Clash decisions from the model, keeping the binding free of a separate transition table or equality callback.

Executable profiles evaluate actual inputs against the current state held inside generated code. Developers build their data structures and processing flow around that interface. V1 serves a different purpose: it checks explicit transition declarations and imports. Runtime state protection requires an executable owner.

## Pipeline

```text
Requirements and failure cases
  └─ TLA+ model + TLC configuration + project binding
       ├─ v1: TLC DOT → projected automaton → declaration/import checker
       ├─ v2: controlled TLC → full scalar graph → private owner
       └─ v3–v5: controlled SANY/TLC
            → semantic XML → equality/copy IR
            → symbolic orbit checks + original-action finite oracle
            → primitive owner or source-bound complete-row owner

v6: v5 row relation + v2 finite controller + TLA family metadata
    → checked composition → private fold → single-use unbound report

The same IR → Pele graphs, transition tables, offline HTML
Application integration → native typechecks/tests/CI → the next requirement change
```

From v3 onward, SGD derives input rules from SANY semantic information, preserving action arguments that the pinned TLC DOT omits. An independent oracle calls the original TLA+ actions for every configured reachable state/input combination. Orbit checking complements that comparison by exploring retained and fresh atom classes within the supported equality/copy grammar.

## Source map

| Source | Responsibility |
| --- | --- |
| `src/cli.ts`, `src/mcp.ts` | CLI and stdio MCP input/error boundaries |
| `src/compiler.ts` | Version-specific schemas; verification, backends, and output orchestration |
| `src/dot.ts`, `src/tlc.ts` | v1 projection and TLC path |
| `src/finite-tlc.ts`, `finite-dot.ts`, `finite-types.ts` | Controlled execution, full scalar graph, and executable-graph validation |
| `src/sany-xml.ts`, `symbolic-lower.ts` | Semantic UID resolution and supported-grammar lowering |
| `src/symbolic-semantics.ts`, `symbolic-witness.ts` | Orbits and finite input-oracle comparison |
| `src/symbolic-refinement.ts` | Enabled-input erasure between supplied IRs |
| `src/row-binding.ts`, `tools/rust-bindings` | Native Eq and complete-row representation analysis |
| `src/partition-contract.ts`, `partition-composition.ts` | Literal families and complete row/control contracts |
| `src/backends/` | TypeScript/Rust diagnostic, finite, symbolic, row, and partition generation |
| `src/resource-protocol.ts`, `codec-recipe.ts` | Separate abstract protocol and source-recipe APIs |
| `src/managed-output.ts`, `output-check.ts` | Owned output, recovery, and freshness diagnostics |
| `src/visualize.ts` | Pele and the offline model explorer |

## Verification and ownership have different jobs

- **TLC** checks the authored model under the selected finite configuration. Model review establishes whether it includes the required behavior.
- **Schemas and lowering** validate the supported grammar and execution choices, rejecting unsupported expressions and ambiguous transitions.
- **Generated owners** keep live state private and apply permitted transitions. Rejection preserves the previous state and revision.
- **Rust type boundaries** prevent direct construction or modification of private state. Sealed bounds restrict the accepted types. The contract requires safe callers.
- **TypeScript runtime boundaries** protect state with closures and frozen values. Module-local authentication establishes the origin of owners and rows.
- **Source checks and freshness** compare analyzed inputs, generated output, and verification records to identify changes that require regeneration.
- **Native tests** examine actual integration, encoding, state after rejection, effects, and other boundaries outside the model.

## Reading the graphs

A v1 projected edge records **at least one** permitted concrete transition. Use v2 when the contract must retain discarded guards such as `approved` or a balance constraint: v2 preserves every supported variable. Symbolic orbit labels such as `a0` represent opaque atoms within each state; their correspondence can change between states.

Pele uses dashed containment links for model placement and yellow dashed cards for self-loop observations. Count the actual state nodes when reading the graph. A separate erasure check establishes the supported relation between models.

The viewer retains every observation and the original transition table. It fits the available width on first display and resize, while retaining manual zoom for each view. Select Fit to restore automatic sizing.

Sources: [development method](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [compiler](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts), [symbolic lowering](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-lower.ts), [oracle](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-witness.ts), [Pele implementation](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/visualize.ts), [viewer regression tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/visualize-controls.test.ts).
