# Output and Troubleshooting

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting-English)

**Alpha.3 compatibility:** The current release uses `sgd-build-summary-v2` and `projected-tlc`, and removes `src/resource-protocol.ts` and its specialized validator tests. The examples below retain their historical source pin. See the [alpha.3 guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English); do not treat these older APIs or summaries as the current contract.

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

**Alpha.4 additions:** This page retains its pinned source baseline. See [retained operations and contract comparison](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English) for the new v2 operation binding, controlled contract comparison, MCP response changes, and prepared artifact lifecycle.

## CLI and MCP

SGD exposes the same compiler through CLI and MCP interfaces. Use `node dist/cli.js` in a source checkout, or `sgd` for the installed CLI.

| Command | Required arguments | Meaning |
| --- | --- | --- |
| `build` | `--project --jar --out` | Validate v1–v6 and generate diagnostics/authority; optional `--check` |
| `model` | `--project --jar --out` | Model-only output for v1–v5; the compiler rejects v6 |
| `compile` | `--project --dot --out` | Imported DOT for v1 only; optional `--check` |
| `inspect` | `--ir` | Read typed IR |
| `visualize` | One or more `--ir`, plus `--out` | Generate offline Pele output |
| `refine` | `--abstract --concrete --binding --out` | Check erasure between supplied symbolic IRs; optional `--check` |
| `mcp` | None | Run the stdio server |

MCP exposes `sgd_model`, `sgd_build`, `sgd_compile`, `sgd_inspect`, `sgd_visualize`, and `sgd_refine`. Supply absolute paths because the server can run from a cache. Pass an array of paths to `sgd_visualize.ir`.

Refine handles results differently in each interface: **MCP `sgd_refine` returns a read-only result without `out/check`**. CLI `refine` writes the managed file `refinement.json`.

Use `model` to produce IR for inspection. For v3–v5 executable authority, use `build` to include orbit checks, the input oracle, and applicable Rust row binding. Inspect a v6 composition by running `model` on its row and control projects separately. The imported-DOT command `compile --dot` serves v1 diagnostics and returns `TLC206` for v2–v6 requests.

## Main generated artifacts

| File | What to inspect |
| --- | --- |
| `automaton.json` | The distinction between projected, exact finite, and configured symbolic witness representations |
| `binding.json` | The selected code correspondence |
| `verification.json` | Sources/configuration/tools and generation scope |
| `model.dot`, `tlc.log` | The finite run's graph and execution log |
| `semantic.xml`, `symbolic-model.json` | SANY semantic information and the lowered relation |
| `orbit-proof.json` | Equality/copy orbits and accepted/disabled cases |
| `input-verification.json`, `input-oracle.dot` | Finite input comparisons against the original actions |
| `row-binding-plan.json` | Eq, codecs, all native fields, and the source inventory |
| `partition-plan.json`, `models/row`, `models/control` | The v6 composition and evidence for both models |
| `typescript/`, `rust/` | The selected profile's checker or owner |
| `.sgd-generated.json` | The compiler-owned output inventory |

The selected profile determines which files the compiler generates. Visualization separately produces `index.html`, `structure.svg`, `structure.mmd`, and `models.json`. Separate source and view output directories let you manage regeneration and documentation rendering independently.

## Safe regeneration

Use an empty directory for the first generation. Afterward, `.sgd-generated.json` identifies owned files, and the compiler protects existing files outside that inventory and nonempty unmanaged directories. Regeneration updates owned files and removes obsolete checkers after target removal or a switch to model-only output. Supply application files to the checker separately from this output inventory.

`--check` compares exact generated-source bytes and stable artifact/receipt fields, excluding TLC logs and execution-specific receipt fields. It therefore reports a change in stable evidence even when generated-source bytes remain identical.

## Detailed TLC104 diagnostics

Current main includes the `sgd-stale-output-v1` diagnostic from [#19](https://github.com/KimSeogyu/specification-guided-development/pull/19). Existing alpha archives keep their earlier behavior until you upgrade them.

| Field | Contents |
| --- | --- |
| `differences` | Inventory additions/removals, missing files/content changes, stable receipt changes, and invalid receipts |
| `sourceInventories` | Changes to application paths or model modules recorded in known row plans/receipts |
| `generatedSources` | `unchanged`, `changed`, `incomplete`, or `not-generated` status and individual file lists |
| `nextAction` | Review the differences, then explicitly rerun normal generation |

The CLI writes a JSON error and optional `diagnostic` to stderr. It exits with code 2. MCP retains its JSON text error and `isError:true`. `dist/compiler.js` exports `StaleOutputError` and `StaleOutputDiagnosticSchema` for library consumers.

An invalid or missing previous receipt produces `previous-unavailable`. The diagnostic compares path labels recorded in known artifacts without opening files at those paths.

Review all artifact differences before applying changes through normal generation. This process keeps sources, bindings, and receipts aligned. Read-only `--check` preserves existing output while you review the result.

## Recover interrupted generation

An exclusive lease in `.sgd-output.lock` coordinates generators, while `.sgd-transaction.json` records before/after bytes for interruption recovery. On Linux/macOS, normal generation verifies host, boot, PID namespace, and process start identity before recovering an inactive owner's work.

Normal generation performs recovery; `--check` reports incomplete transactions. Use process identity, rather than lock age, to decide whether recovery is safe. Inspect these conditions manually:

- Edited bytes
- Symlinks
- Unrelated files
- Unclear process identity
- A different host or boot
- An unsupported platform

If the state remains uncertain, preserve the existing material and use a separate output directory.

Recovery covers terminated cooperating generators on a trusted local filesystem, with publication performed one file at a time. Whole-output atomicity, power-loss durability, and application-data recovery require separate designs.

## Common failures

| Symptom | What to check |
| --- | --- |
| `TLC001` | Is the v1 declaration triple a permitted edge? |
| `TLC002` | Does the profile support the construct, syntax, or resolution? |
| `TLC003` | Does the model contain the direct internal dependency edge? |
| `TLC104` | Source/artifact/receipt differences, or an incomplete output transaction |
| `TLC206` | Did the command request executable authority from imported DOT? |
| `TLC305` | Row schema/Eq/field/metadata/representation boundaries; remove legacy outcomes |
| `TLC306` | v6 references/composition or the model-only restriction |
| `TLC308` | An unsupported target/body/effect in closed source scope |
| `TLC309` | Codec mappings, constructors, or captured input closure |

The generated v1 checker distinguishes pass (0), violation (1), and invalid input or source syntax (2). The compiler CLI uses exit code 2 for errors.

Read JSON diagnostics and exit status for the final result; the native TS API can print `context canceled` during shutdown. If parser dependencies are missing, install those declared in the generated `typescript/package.json`.

Sources: [CLI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/cli.ts), [MCP](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/mcp.ts), [managed output](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/managed-output.ts), [stale diagnostics](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/output-check.ts), [recovery contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/managed-output.md), [output tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-check.test.ts), [recovery tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-recovery.test.ts).
