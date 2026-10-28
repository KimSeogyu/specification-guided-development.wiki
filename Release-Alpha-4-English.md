# Alpha.4: retained operations and contract comparison

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English)

**Alpha.3 compatibility:** The current release uses `sgd-build-summary-v2` and `projected-tlc`, and removes `src/resource-protocol.ts` and its specialized validator tests. The examples below retain their historical source pin. See the [alpha.3 guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English); do not treat these older APIs or summaries as the current contract.

**Historical guide:** This page preserves its pinned pre-0.3 examples, not the current support matrix. The earlier Rust generator, analyzer, and v5/v6 profiles remain retired. Version 0.3.0-alpha.2 adds a separate Rust domain target; it does not restore those APIs. Keep the older SDK for the examples below and use the [current Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) for the new target.

[Version 0.2.0-alpha.4](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.4), published on 2026-10-25, adds a generated boundary that keeps the actual payload when a synchronous operation succeeds, fails, or is refused. It also exposes structural contract comparison and smaller MCP results. This guide uses release commit `2fc9b5247e003425bd7a161af8210e35d2643bfe` and supplements the older, source-pinned profile guides.

## Keep payload ownership during an operation

A state receipt alone cannot preserve a report that application code has already consumed. The retained-operation profile puts both the finite owner and the actual payload inside one generated private boundary. A synchronous callback borrows that payload. Its observed result selects the configured model action, rather than allowing the caller to claim success separately.

Use this option with a v2 `finite-owned` project. The binding uses `operation.kind: "retained-operation"`, three distinct `start`, `success`, and `failure` actions, and a Boolean `retainedVariable`. The compiler checks the finite graph and the operation contract before it generates TypeScript or Rust. The release includes a ready-to-adapt [ReportCustody model](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/examples/retained-operation/ReportCustody.tla) and [project configuration](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/examples/retained-operation/project.json).

Rust exposes `finalize(payload, writer)` with a borrowed `FnOnce(&T) -> Result<R, E>`. Its private result provides `payload()`, `status()`, and `snapshot()`; `into_parts()` explicitly transfers ownership. TypeScript uses a synchronous `{ ok: true, value }` or `{ ok: false, error }` result. Throws and invalid results select failure while retaining the payload reference. Async callbacks are unsupported; rejecting a Promise does not cancel work already started by the callback.

The owner retains the payload on ordinary return paths. If the initial model state refuses start, `finalize` retains the payload and does not call the writer. This structure removes the public consume-before-attempt path within the generated wrapper; retries still need an application contract that accounts for possible external effects. Keep the generated boundary private in the integration so callers cannot reconstruct or bypass its authority.

The release notes link this mechanism to [Parangsae PR #37](https://github.com/KimSeogyu/parangsae/pull/37). That is an application integration reference, not a Parangsae release or a general proof of storage durability.

## Compare declared contracts with a supplied baseline

The public CLI command is `check-contracts`; the MCP tool is `sgd_check_contracts`. Supply absolute paths for `project`, `baseline`, `jar`, and a separate `out` evidence directory. The candidate and baseline are contract-system projects whose supported v3/v4 models are captured through the controlled source/TLC path.

The comparison checks required symbolic properties, supplied-baseline behavior, and declared composition within the admitted grammar. Required native obligations outside that scope fail. Successful output contains a scoped summary and managed evidence, so a consumer can inspect the exact comparison instead of interpreting a generic pass as application-wide acceptance.

Normal mode publishes evidence. `check: true` compares stable artifacts and inventory without replacing managed files; its log references point to retained output. The caller remains responsible for selecting a meaningful baseline. The result leaves `independentlySelectedBaseline` and `preservationGate` unestablished. It also leaves native application authority unestablished.

See the [structural contract guide](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/structural-contracts.md) for schema, command examples, projection rules, and supported composition.

## Adapt MCP consumers

`sgd_model` and `sgd_build` now default to `detail: "summary"`. The `sgd-build-summary-v1` response lists the graph scope, completed checks, output paths, evidence freshness, and integration limits. Clients that previously consumed the complete automaton must request `detail: "full"` or call `sgd_inspect` on the emitted IR. CLI and SDK IR results remain available.

In check mode, `retained-output` evidence describes existing published logs; it does not claim a newly retained invocation log. Read the reported verification scope before using counts or paths as acceptance evidence.

## Diagnose failures and prepare output

Controlled TLC failures carry `sgd-tlc-failure-v1` diagnostics. Supported categories distinguish invariant violations, action-property violations, parse errors, and runner-owned timeouts. Unrecognized or incomplete evidence remains `unknown`. The diagnostic retains the classified cause and next action, while `counterexample.status` is `not-retained`.

Consumers that parsed the old raw error prefix should use the typed diagnostic fields. Correct a structural cause against the accepted requirement; do not weaken a required property merely to obtain a pass.

Compiler-owned Rust output now passes through one artifact-preparation path with the canonical formatter profile before freshness comparison or publication. This aligns the bytes that are compared with the bytes that are written. Captured source, DOT, XML, and log bytes remain unchanged during formatting. The recorded rustfmt version is informational; the selected style configuration and generated artifacts remain part of the check.

## Package delivery and evidence

Alpha.4 publishes complete macOS arm64 archives: Codex TAR.GZ, Claude Code TAR.GZ and ZIP, plus `release-manifest.json`. The marketplace preparer now ignores ctime-only changes while checking captured content, identity, permissions, and inventory. Its observations detect ordinary source changes; they do not create an atomic filesystem snapshot.

The Claude alpha feed files at this release commit still reference the **alpha.3 ZIP**. A new release record alone does not update a feed, an installed plugin, an application SDK pin, or a running session. Select the intended archive and its matching manifest explicitly. [Native plugins](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English) explains the delivery boundaries.

This Wiki update inspected the published release, resolved tag, source delta, schemas, and implementation. No package installation or runtime test was executed for this documentation pass. The release publisher reports copied-runtime and independently extracted-archive checks; those claims are separate from this source inspection.

## Scope and diagrams

The retained boundary covers one borrowed synchronous callback and ordinary returns. Crash durability, deep payload immutability, business-level safe retry, arbitrary application coverage, and general refinement remain separate contracts. Copied-runtime checks also leave installed-agent upgrades and background delivery to host-specific validation.

The existing Architecture and Order diagrams retain their original model and Pele source versions. Alpha.4 adds ReportCustody as a source example; this page links the actual model without presenting a hand-drawn diagram as generated output. The [model visualization guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English) retains its documented rendering scope.

## Pinned references

- [Retained-operation contract](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/retained-operation.md)
- [Artifact lifecycle](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/artifact-contract.md)
- [MCP schemas and handlers](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/src/mcp.ts)
- [Build summary schema](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/src/build-report.ts)
- [TLC failure classification](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/src/tlc-failure.ts)
- [Pinned Claude feed](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/marketplaces/claude-code/alpha/darwin-arm64/marketplace.json)
- [Alpha.3 to alpha.4 source delta](https://github.com/KimSeogyu/specification-guided-development/compare/35bdcce5e5acf8abc9d29dc269e315f728457642...2fc9b5247e003425bd7a161af8210e35d2643bfe)
