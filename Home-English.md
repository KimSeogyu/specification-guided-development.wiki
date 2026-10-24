# Specification Guided Development technical documentation

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Home) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Home-English)

Specification Guided Development (SGD) **connects behavior rules in TLA+ to TypeScript and Rust implementations**. The toolchain checks models within its supported profiles, then generates state owners and source checks. Application code uses the generated interface to change protected state.

Executable profiles keep that state inside generated owners, which select transitions from the current state and input. The row and partition profiles extend this mechanism to native Rust Facts and batches of complete rows.

## Reading guide

| Goal | Documentation |
| --- | --- |
| Go from a model to an executable API in approximately ten minutes | [Quickstart](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart-English) |
| Understand the design and the checks at each compiler stage | [Design and architecture](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture-English) |
| Select a version and JSON configuration | [Project schema](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema-English) |
| Use the generated TypeScript and Rust owners | [Generated APIs](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English) |
| Work with actual Facts and collections of rows | [Row and partition ownership](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English) |
| Understand Rust analysis, codecs, and abstract resource support | [Source and resource profiles](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles-English) |
| Follow the change, test, and CI workflow | [Verification and development](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English) |
| Manage generated output and diagnose failures | [Output and troubleshooting](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting-English) |
| Distinguish implemented guarantees from missing ones | [Guarantees and roadmap](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English) |

## Project terms

| Term | Meaning in this Wiki |
| --- | --- |
| Owner | A generated object that stores protected state and exposes permitted transition methods. |
| Binding | Data that maps model names to code locations or types. |
| Profile | A supported set of model constructs, source constructs, and guarantees. |
| IR | An intermediate representation that the compiler uses between stages. |
| Transition receipt | An observation of a proposed or completed transition. |
| Provenance | Information about origin. It can describe source files, tools, or metadata that accompanies a row. |
| Fold | A generated operation that processes baseline rows and incoming rows. |
| Oracle | An independent comparison that calls the original TLA+ actions. |
| Orbit | States that differ only through the renaming of opaque atoms. |
| Erasure | A mapping from a concrete model to an abstract model that retains the required behavior. |
| Freshness check | A comparison between stored output and new stable artifacts from the current inputs. |
| Storage authority | Control over loading and changing an actual resource. |

## Supported profiles

| Project | Purpose | Core input | Generated result |
| --- | --- | --- | --- |
| v1 | Transition-declaration and module-dependency diagnostics | A TLC graph projected onto one string variable | TS/Rust checker |
| v2 `finite-owned` | Full finite-state ownership | Concrete states retaining every supported scalar variable | Private state with `read`/`send` |
| v3 `symbolic-owned` | One opaque data input | SANY equality/copy relation | An owner that selects actions from actual input |
| v4 `symbolic-owned` | Independent payload/provenance inputs | Two or three distinct nominal domains | Fixed-arity API and complete state |
| v5 `row-owned` | Complete actual Rust Fact rows | Audited Eq, getters, metadata, and a v4 relation | Sealed Rust row owner / authenticated TS DTO |
| v6 `partition-fold` | Closed collection fold | v5 rows + v2 control + literal family metadata | A single-consumption **unbound** report |

Library and helper APIs support mixed opaque/finite inputs, abstract resource protocols, closed Rust source scope, and native codec recipes. These APIs operate separately from project versions v1–v6. The [roadmap](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English) describes integration work for loading, writers, restarts, and complete source coverage.

## Source baseline and versions

This Wiki describes `main` at **`67514ec9be6ac1279f6060c5c33dc74f54557923`**, dated 2026-10-24. Every source link identifies that exact SHA. Project JSON versions (v1–v6), symbolic IR versions (v1–v3), and the npm/plugin version (`0.2.0-alpha.1`) are separate version sequences.

Since the macOS arm64 `v0.2.0-alpha.1` release, the source has added stale-output diagnostics in [#19](https://github.com/KimSeogyu/specification-guided-development/pull/19). It has also added automatic Fit in [#20](https://github.com/KimSeogyu/specification-guided-development/pull/20). This guide includes both changes; installed archives retain the behavior of their release.

Sources: [README](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/README.md), [production goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md), [compiler entry point](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts), [package version and scripts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/package.json).


## Generated model diagrams

The [Pele model diagrams](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English) show the committed Architecture and Order examples. Each diagram identifies its model and source revision.
