# Specification Guided Development technical documentation

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Home) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Home-English)

Specification Guided Development (SGD) **connects TLA+ rules to generated state owners and source checks in TypeScript and Rust**. Executable profiles do more than compare declarations with the specification. They keep protected state private. The application can change that state only through the permitted API. It cannot directly construct or change that state.

The current implementation does not remove every invalid application path. SGD provides generated live objects and closed data folds. Work remains to control actual file loading, writers, restarts, and all source paths. Hashes and freshness checks help maintain these boundaries. They do not, by themselves, provide state ownership or storage authority.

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
| Transition receipt | An observation of a proposed or completed transition. It does not provide permission to write a file. |
| Provenance | Information about origin. It can describe source files, tools, or metadata that accompanies a row. |
| Fold | A generated operation that processes baseline rows and incoming rows. |
| Oracle | An independent comparison that calls the original TLA+ actions. |
| Orbit | States that differ only through the renaming of opaque atoms. |
| Erasure | A mapping from a concrete model to an abstract model that retains the required behavior. |
| Freshness check | A comparison between stored output and new stable artifacts from the current inputs. |
| Storage authority | Control over loading and changing an actual resource. An unbound report does not provide this control. |

## Supported profiles

| Project | Purpose | Core input | Generated result |
| --- | --- | --- | --- |
| v1 | Transition-declaration and module-dependency diagnostics | A TLC graph projected onto one string variable | TS/Rust checker |
| v2 `finite-owned` | Full finite-state ownership | Concrete states retaining every supported scalar variable | Private state with `read`/`send` |
| v3 `symbolic-owned` | One opaque data input | SANY equality/copy relation | An owner that selects actions from actual input |
| v4 `symbolic-owned` | Independent payload/provenance inputs | Two or three distinct nominal domains | Fixed-arity API and complete state |
| v5 `row-owned` | Complete actual Rust Fact rows | Audited Eq, getters, metadata, and a v4 relation | Sealed Rust row owner / authenticated TS DTO |
| v6 `partition-fold` | Closed collection fold | v5 rows + v2 control + literal family metadata | A single-consumption **unbound** report |

Separate library/helper APIs support mixed opaque/finite inputs, abstract resource protocols, closed Rust source scope, and native codec recipes. These APIs do not provide a new project version or a complete storage API.

## Source baseline and versions

This Wiki describes `main` at **`67514ec9be6ac1279f6060c5c33dc74f54557923`**, dated 2026-10-24. Every source link identifies that exact SHA. Project JSON versions (v1–v6), symbolic IR versions (v1–v3), and the npm/plugin version (`0.2.0-alpha.1`) are separate version sequences.

The published macOS arm64 `v0.2.0-alpha.1` packages are also distinct from the current source. This source includes the stale-output diagnostics from [#19](https://github.com/KimSeogyu/specification-guided-development/pull/19). It also includes automatic Fit from [#20](https://github.com/KimSeogyu/specification-guided-development/pull/20). These later changes do not modify existing release archives.

Sources: [README](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/README.md), [production goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md), [compiler entry point](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts), [package version and scripts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/package.json).


## Generated model diagrams

[Open the Pele model diagrams](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English). These images show stored models. They are not new verification results.
