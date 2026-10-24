# Design and architecture

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture-English)

## Reduce paths that can change state without authority

SGD keeps policy in TLA+. A binding records how model names correspond to code locations and types. A binding must not repeat permitted transitions, arbitrary Same/Clash classifications, or equality callbacks. These additions would create a second policy. That policy could differ from the model.

Executable profiles own state inside generated code. They decide if a transition is permitted from the actual current state and input. Developers choose implementation techniques, but cannot inject arbitrary protected state through the public API. V1 instead performs checks on explicit declarations or imports. If the application removes a declaration, v1 does not retain runtime protection. Keep these profiles separate.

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

From v3 onward, SGD does not guess generic input rules from DOT. The pinned TLC DOT does not preserve action arguments. Thus, the compiler lowers original actions from SANY semantic information. An independent oracle calls the original TLA+ actions and compares every configured reachable state/input combination. Orbit checking separately explores equality classes of retained and fresh atoms within the accepted equality/copy grammar.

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

- **TLC** performs model checks under the selected finite configuration. It does not add requirements that the model omitted.
- **Schemas and lowering** reject unsupported expressions and ambiguity. Unknown constructs do not become permitted transitions.
- **Generated owners** keep their own live state private. Rejected inputs change neither state nor revision.
- **Rust type boundaries** prevent direct construction or modification of private state. Sealed bounds restrict the accepted types. The contract requires safe callers.
- **TypeScript runtime boundaries** use closures, frozen values, and module-local authentication. Structural types alone do not establish object provenance.
- **Source checks and freshness** connect analyzed inputs to generated output. Equal hashes do not confer semantic equivalence or writer authority.
- **Native tests** examine actual integration, encoding, state after rejection, effects, and other boundaries outside the model.

## Reading the graphs

A v1 projected edge means **at least one** concrete transition allowed that projected edge. It does not establish that the projection retained guards such as `approved` or a balance constraint. V2 retains every supported variable. Symbolic orbit labels such as `a0` are state-local representatives, not global object IDs.

Dashed containment links in Pele show placement, not refinement. A yellow dashed transition card is a self-loop annotation, not an additional model state. Every observation and the original transition table remain present. The current main viewer automatically fits the available width on first display and resize. It retains manual zoom for each view. Select Fit to return to automatic sizing.

Sources: [development method](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [compiler](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts), [symbolic lowering](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-lower.ts), [oracle](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-witness.ts), [Pele implementation](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/visualize.ts), [viewer regression tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/visualize-controls.test.ts).
