# Native plugins and release updates

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English)

SGD provides independent Codex and Claude Code packages. This page covers [v0.3.0-alpha.3](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.3) at source commit `5c86aa0f8776ba81e94e7031572d7b5f0be5c5df`. The release changes the build-summary schema, removes the unused resource validator, and adds an isolated packaging workflow. The Rust domain APIs introduced in alpha.2 remain available. The former Rust analyzer and v5/v6 profiles remain retired. Read the [domain and migration guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) before updating an application that uses retired features.

## Select a package

| Distribution | Published files | Intended use |
| --- | --- | --- |
| Codex, macOS arm64 | TAR.GZ and ZIP | Independent native plugin runtime |
| Claude Code, macOS arm64 | TAR.GZ and ZIP | Independent native plugin runtime |
| SDK | `specification-guided-development-0.3.0-alpha.3.tgz` | SDK and CLI, not a complete native plugin distribution |
| Release record | `release-manifest.json` | Source commit, platform, archive metadata, and asset integrity |

Select the archive for the host and compare it with the release manifest. Keep the complete payload and executable permissions. The launcher checks the recorded platform and refuses a different operating system or CPU architecture. A source build on another host is separate from a verified installed package on that host.

Use Node.js 22 or newer, Java 17 or newer, and the pinned TLC JAR. Domain generation additionally requires an absolute path to Lean 4.35.0. TypeScript 7.0.2 is included in plugin runtimes. Rust generation and freshness checks additionally require Rust 1.92.0 and matching rustfmt. Cargo builds the generated crate; TypeScript-only generation does not require these Rust tools. The preparer and launcher do not install these prerequisites or change global agent settings.

## Prepare and activate

Extract the chosen archive into its own directory. Run its marketplace preparer with the appropriate host:

```sh
node /absolute/extracted-plugin/scripts/prepare-marketplace.mjs \
  --host codex --plugin /absolute/extracted-plugin \
  --out /absolute/new-marketplace
```

Use `--host claude-code` for Claude Code. The output parent must exist; the destination must be new and outside the extracted plugin. The preparer validates and copies a self-contained marketplace and prints the host's installation commands. It does not install or activate the plugin. Keep the marketplace while it is in use, particularly for a host that loads a directory source directly.

Use the [pinned installation instructions](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md#use-codex) for Codex, or the [Claude Code instructions](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md#use-claude-code) from the application project root with local scope. Start a fresh session, invoke the bundled skill, and verify an actual `sgd` MCP call. Preserve the intended project/user activation scope.

## Check and update

```sh
node dist/cli.js update-status --host codex --channel alpha
```

Use `--host claude-code` for that host. The MCP equivalent is `sgd_update_status`. This bounded read-only check compares public release metadata with the running runtime, not every installed package or active session.

| Result | Meaning |
| --- | --- |
| `update-available` | The selected channel reports a newer release. |
| `current` | The running runtime matches the selected release. |
| `ahead` | The running runtime is newer than the selected release. |
| `unknown` | Metadata or network access cannot establish a result. |

The check does not install updates or schedule background work. Publication and download do not replace a runtime. For a local marketplace, retain its registered name and qualified plugin ID, place the complete new payload in a new version directory, update only the relevant catalogue entry, reject concurrent catalogue changes, and preserve the old payload for recovery. Follow the [pinned update procedure](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md#update-a-local-marketplace), then check the version and MCP behavior in a fresh session.

A directory marketplace cannot download release archives by itself. Claude's suitable remote marketplaces have a native auto-update option; Codex automatic delivery for this local path is not established. An application SDK pin remains a separate decision. Do not update a v5/v6 or Rust application merely because a newer release exists.

## Alpha.3 compatibility and feed selection

Read the [alpha.3 compatibility guide](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English) before updating a summary consumer or resource-validator import. The canonical Claude alpha feed replaces the separate Parangsae feed. At this release commit, `marketplace.json` still selects alpha.2; an alpha.3 release does not itself update that pinned feed or a running session. Use the published alpha.3 archive and the existing local-marketplace procedure when selecting alpha.3 explicitly.

## Evidence and limits

This documentation pass read the published asset inventory, tag-resolved source, changed implementation, and tests. It did not install or execute the archives. The source adds archive inventory comparison and a source-pinned release manifest. Reading the workflow is not evidence that this documentation pass executed it. This pass did not rerun native Rust tests or installed-host lifecycle tests; test source coverage is not an executed test result.

Keep package execution, installed-host activation, model/protocol checks, and application integration separate. The [verification guide](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/verification.md) identifies required native tools and conditional skips. For a missing domain proof, inspect the supplied Lean executable and diagnostics. For a platform mismatch, use a matching archive or a separately prepared platform build. For missing projects, use absolute MCP paths because the server can run from a plugin cache.
