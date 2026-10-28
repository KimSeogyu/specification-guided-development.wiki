# SGD 0.3 alpha 3: response compatibility and release packaging

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English)

## What changed

SGD `v0.3.0-alpha.3` changes the build-summary format, removes the separate resource-protocol validators, and adds an isolated release-packaging workflow. The TypeScript and Rust domain APIs introduced earlier remain the starting point for domain generation. This release does not restore the retired Rust analyzer or v5/v6 project profiles.

This guide describes public repository **1431237867**, release **426545041**, published **2026-10-28 10:49:55 UTC**. Its tag resolves to commit `5c86aa0f8776ba81e94e7031572d7b5f0be5c5df`. See the [published release](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.3) and [changes from alpha.2](https://github.com/KimSeogyu/specification-guided-development/compare/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4...5c86aa0f8776ba81e94e7031572d7b5f0be5c5df).

## Update summary consumers

`sgd_model` and `sgd_build` still return a summary by default. Its schema identifier is now `sgd-build-summary-v2`, not `sgd-build-summary-v1`. For projected v1 models, the verification check kind is now `projected-tlc`, not `legacy-tlc`. Its scope remains `observed-possible-transitions`; the new name does not strengthen the evidence.

Update exact schema and check-kind comparisons before replacing a runtime. Do not accept an unknown response by silently discarding its scope. Consumers that need the complete automaton can request `detail: "full"` or use `sgd_inspect`. CLI `model` and `build` results and the SDK `buildProject()` API retain their complete IR response. `buildProjectReport()` provides both the automaton and summary.

Sources: [summary schema](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/src/build-report.ts), [compiler checks](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/src/compiler.ts), [MCP tools](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/src/mcp.ts), and [summary test source](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/tests/build-report.test.ts).

## Check resource-library imports

The release removes `src/resource-protocol.ts`, its guide, and the separate validator tests. The removed module provided `validateResourceProtocol`, `validateResourceProtocolSource`, `validateObservedResourceProtocol`, and `validateObservedResourceProtocolSource`, together with their binding schemas and types. Applications that import these APIs must retain a compatible SDK until they have an explicit migration plan. Generic input lowering is not a drop-in replacement for their source obligations or relation checks.

The library still supports mixed opaque and finite inputs through `lowerSymbolicModel` with `profile: 'protocol'`. This route produces symbolic IR version 3 with two or three named inputs, including at least one opaque identity and one finite scalar input. Finite domains contain 1–64 distinct values of one scalar kind. The interpreter distinguishes finite values from opaque identities even when their text matches. This is a library profile, **not a project accepted by `sgd build`**. It does not establish native file or resource authority.

Sources: [mixed-input scope](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/product-inputs.md#mixed-opaque-and-finite-inputs), [retained backend test source](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/tests/resource-outcome-backends.test.ts), and [release comparison](https://github.com/KimSeogyu/specification-guided-development/compare/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4...5c86aa0f8776ba81e94e7031572d7b5f0be5c5df). The historical [source and resource guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles-English) retains its earlier source pin.

## Select the archive, not an assumed feed version

The release provides independent native plugin packages and an SDK archive. Follow [Native plugins](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English) to select a host package, retain the previous payload, and verify the runtime after activation.

At the **alpha.3 tag**, the canonical Claude alpha `marketplace.json` still points to the **alpha.2** archive. The separate `parangsae-marketplace.json` is removed. Do not infer that this tag-pinned feed installs alpha.3, or that a feed update migrates an application SDK. A live feed can move independently after the tag. Verify its selected archive and the running version separately; publication does not reload an existing session.

Sources: [tag-pinned catalogue](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/marketplaces/claude-code/alpha/darwin-arm64/marketplace.json) and [plugin procedure](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md).

## Packaging and verification boundaries

The new packaging workflow runs on a separate macOS runner. Its source checks the requested version and source commit, builds archives, compares extracted plugin inventories with the prepared payloads, checks the extracted runtime version, and writes archive hashes and source identity into a manifest before creating a draft prerelease. These checks address package correspondence. They do not prove the generated application or its external effects.

This documentation review inspected [workflow source](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/.github/workflows/package-release.yml), changed implementation, and test source. It did not run the workflow, install archives, or execute native tests. Workflow intent and test source are not observed test results.

The [alpha.2 Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) still explains async `Ports`, synchronous payload-owning `SyncPorts`, and the retained-variable boundary. Rust 1.92.0 and matching rustfmt can be available directly or through rustup; alpha.3 clarifies this existing selection behavior. TLC checks a configured finite model, and Lean checks the finite operation protocol. The emitter, artifact checker, formatter, native compiler, external effects, and application integration remain separate trust boundaries. Reference proofs do not verify the production Rust backend.

No new model diagram is introduced here. The renderer change replaces explanatory wording about projected graphs; it does not add a new modeled behavior. Existing [model visualizations](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English) retain their original source and tool pins. Static SVG and interactive HTML remain distinct outputs.
