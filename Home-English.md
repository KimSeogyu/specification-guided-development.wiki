# Specification Guided Development technical guide

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Home) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Home-English)

SGD generates TypeScript or Rust domain code from controlled TLA+ models. It runs TLC, checks the finite operation protocol with Lean, and generates a domain object that owns its state and uses injected ports for application effects. The object admits an operation through the model and selects completion from the port's actual fulfillment or rejection.

This guide's current release is [v0.3.0-alpha.3](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.3), published on 2026-10-28 at source commit `5c86aa0f8776ba81e94e7031572d7b5f0be5c5df`. It changes the build-summary schema and removes the unused resource-protocol validator. The Rust domain target introduced in alpha.2 remains available for v2 finite-owned projects with `binding.domain`. Project schemas v1 through v4 retain their TypeScript targets; the earlier Rust analyzer and v5 row and v6 partition profiles remain retired.

## Start here

| Purpose | Read |
| --- | --- |
| Read summary-schema and resource API compatibility changes | [0.3 alpha.3 compatibility guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English) |
| Understand the new domain, migration, and proof boundary | [0.3 alpha.2 Rust domain guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) |
| Choose and update the package for your agent | [Native plugins](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English) |
| Reproduce a domain build with TLC and Lean | [Pinned source quickstart](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/README.md#generate-a-typescript-domain) |
| Configure ports and operation bindings | [Pinned domain contract](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/domain-code.md) |
| Check changes and generated behavior | [Pinned verification guide](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/verification.md) |
| Evaluate the separate pure-core experiment | [Bend evaluation](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/bend-evaluation.md) |

## Current structure and scope

State stays inside the generated domain rather than in caller-owned mutable fields. The public API excludes internal start and completion actions. Dynamic guards select allowed transitions, while pending-state isolation and revision reservation prevent overlapping or caller-forged completion within the live object. Injected adapters perform real effects; their fulfillment or rejection determines the modeled result.

| Profile | Role |
| --- | --- |
| v1 source checks | Diagnose declared transition edges and module dependencies. This is not a private state owner. |
| v2 finite-owned | Own the complete supported finite state. The domain binding adds injected ports and a checked finite operation protocol. Rust supports async ports and a synchronous owner that retains a payload. |
| v3 symbolic-owned | Support one opaque input domain through validated equality/copy relationships. |
| v4 symbolic-owned | Keep independent opaque inputs and payload/provenance distinctions. |

Rust generation requires Rust 1.92.0 and its matching rustfmt. The async owner uses `Ports`; the synchronous owner uses `SyncPorts` and retains its payload until consuming extraction. `binding.rust.retainedVariable` ties that residency to a Boolean that is true in every reachable model state and excludes the non-retaining async owner.

Lean checks finite protocols, not the TypeScript or Rust emitters, artifact checker, formatters, language runtimes, or external adapter implementation. Ownership is per live object. Persistence, crash recovery, physical-effect correctness, effect atomicity, and application-wide coverage require separate evidence. The Bend experiment generates a pure core; it is not a private live owner, async driver, or installed-plugin target.

## Earlier guides and diagrams

The earlier compiler-profile guides remain available at their canonical URLs to reproduce pinned examples. They are historical documentation, not the current support matrix. Their earlier Rust, row, partition, and retired roadmap instructions do not describe the new Rust domain target in 0.3.0-alpha.2. Keep an older SDK pinned until an affected application has a deliberate migration plan.

- [Earlier quickstart](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart-English), [design](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture-English), [project schema](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema-English), and [generated APIs](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English).
- [Earlier row and partition ownership](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English), [source and resource profiles](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles-English), [verification](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English), [output troubleshooting](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting-English), and [historical guarantees and roadmap](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English).
- [0.2 alpha.4 integration](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English) retains its own source pin.
- [Pele model diagrams](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English) retain their original model and renderer source. Version 0.3.0-alpha.1 removed the checked-in viewer files, but the immutable historical links remain reproducible. No new diagram is claimed for this release.

Plugin release numbers and project schema versions are different. Publishing a release does not update an application's SDK pin or an existing agent session.

## Terms used in the current and historical guides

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
