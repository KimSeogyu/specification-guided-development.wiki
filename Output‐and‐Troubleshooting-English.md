# Output and Troubleshooting

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting-English)

## CLI and MCP

Use `node dist/cli.js` in a source checkout. Use `sgd` for the installed CLI.

| Command | Required arguments | Meaning |
| --- | --- | --- |
| `build` | `--project --jar --out` | Validate v1–v6 and generate diagnostics/authority; optional `--check` |
| `model` | `--project --jar --out` | Model-only output for v1–v5; the compiler rejects v6 |
| `compile` | `--project --dot --out` | Imported DOT for v1 only; optional `--check` |
| `inspect` | `--ir` | Read typed IR |
| `visualize` | One or more `--ir`, plus `--out` | Generate offline Pele output |
| `refine` | `--abstract --concrete --binding --out` | Check erasure between supplied symbolic IRs; optional `--check` |
| `mcp` | None | Run the stdio server |

The MCP tools are `sgd_model`, `sgd_build`, `sgd_compile`, `sgd_inspect`, `sgd_visualize`, and `sgd_refine`. Supply absolute paths because the server may run from a cache. `sgd_visualize.ir` is an array. **MCP `sgd_refine` returns a read-only result without `out/check`.** The CLI's `refine` writes the managed file `refinement.json`. Keep the two interfaces separate.

`model` does not complete authority validation. Model-only v3–v5 does not perform orbit checks, the input oracle, or Rust row binding. To inspect a v6 composition, run `model` on its referenced row project. Run `model` separately on its control project. `compile --dot` rejects v2–v6 with `TLC206`.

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

Not every profile generates every file listed above. Visualization separately produces `index.html`, `structure.svg`, `structure.mmd`, and `models.json`. Keep generated source output separate from view output. This separation makes their purposes easier to identify.

## Safe regeneration

Use an empty directory for the first generation. The compiler refuses a nonempty unmanaged directory. It also refuses to overwrite an existing file that the previous inventory does not own. Regeneration updates owned files. It removes owned files that are no longer necessary. This removal includes checkers after a target removal or a change to model-only output. This inventory is not a list of application files to check.

`--check` compares exact generated-source bytes and stable artifact/receipt fields. It does not compare all bytes of TLC logs or the variable fields of execution receipts. An input change can leave the generated-source bytes unchanged. A change in other stable evidence must still fail the check.

## Detailed TLC104 diagnostics

Current main includes the `sgd-stale-output-v1` diagnostic from [#19](https://github.com/KimSeogyu/specification-guided-development/pull/19). Existing alpha archives keep their earlier behavior until you upgrade them.

| Field | Contents |
| --- | --- |
| `differences` | Inventory additions/removals, missing files/content changes, stable receipt changes, and invalid receipts |
| `sourceInventories` | Changes to application paths or model modules recorded in known row plans/receipts |
| `generatedSources` | `unchanged`, `changed`, `incomplete`, or `not-generated` status and individual file lists |
| `nextAction` | Review the differences, then explicitly rerun normal generation |

The CLI writes a JSON error and optional `diagnostic` to stderr. It exits with code 2. MCP retains its JSON text error and `isError:true`. `dist/compiler.js` exports `StaleOutputError` and `StaleOutputDiagnosticSchema` for library consumers.

If a previous receipt is invalid or missing, the diagnostic reports `previous-unavailable`. It does not guess the source inventory. Recorded paths are labels. The diagnostic does not open those paths to read new source.

Equal bytes in generated source do not establish semantic equivalence. They also do not permit a receipt-only refresh. A failed check does not update output.

## Recover interrupted generation

The compiler uses an exclusive lease in `.sgd-output.lock` to control cooperating generators. It records before/after bytes in `.sgd-transaction.json` for interruption recovery.

On Linux/macOS, normal generation checks host, boot, PID namespace, and process start identity. Recovery can proceed only when those checks confirm that the previous owner is inactive.

`--check` does not replay a journal. Do not delete a lock just because it is old. Manual inspection is necessary for these conditions:

- Edited bytes
- Symlinks
- Unrelated files
- Unclear process identity
- A different host or boot
- An unsupported platform

If you cannot verify the state, use a separate output directory. Keep the existing material.

This is a process-termination recovery contract on a trusted local filesystem. The compiler does not publish all files as one atomic snapshot. The contract does not establish power-loss durability. It does not establish recovery of application data.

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

The generated v1 checker uses exit code 0 for a pass. It uses code 1 for a violation. It uses code 2 for invalid input or source syntax. The compiler CLI separately uses exit code 2 for errors.

Do not use `context canceled` during shutdown of the native TS API as the only result indicator. Read the JSON diagnostics. Read the exit status. If parser dependencies are missing, install the dependencies from the generated `typescript/package.json`.

Sources: [CLI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/cli.ts), [MCP](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/mcp.ts), [managed output](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/managed-output.ts), [stale diagnostics](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/output-check.ts), [recovery contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/managed-output.md), [output tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-check.test.ts), [recovery tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-recovery.test.ts).
