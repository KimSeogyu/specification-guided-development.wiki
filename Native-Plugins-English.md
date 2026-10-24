# Native plugins and release updates

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English)

SGD packages its runtime for Codex and Claude Code so each host can use the same modeling tools. Release **v0.2.0-alpha.3** adds a read-only release check and a Claude Code ZIP package. This page describes the published release at commit `35bdcce5e5acf8abc9d29dc269e315f728457642`.

## Published packages

The [alpha.3 release](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.3) supplies complete **macOS arm64** packages:

| Host | Published archive formats |
| --- | --- |
| Codex | TAR.GZ |
| Claude Code | TAR.GZ and ZIP |

The release also supplies `release-manifest.json`. Select the package for the intended host and platform, and check it against that manifest before installation. The package includes its runtime, dependencies, hidden host manifests, and native Rust analyzer. Keep the complete payload and executable permissions when moving it.

The source packager can create TAR.GZ and ZIP outputs. Published assets determine which combinations are available for this release. Windows Rust CI and a source packaging option alone do not establish native installation support on another platform.

## Check for a newer release

From a built alpha.3 source checkout:

```sh
node dist/cli.js update-status --host codex --channel alpha
```

Use `--host claude-code` for Claude Code. The equivalent MCP call is:

```json
{
  "tool": "sgd_update_status",
  "arguments": { "host": "codex", "channel": "alpha" }
}
```

`stable` selects stable releases. `alpha` selects supported numeric alpha releases and stable promotions. The check compares the **running SGD runtime version** with public GitHub release and manifest metadata.

| Result | Meaning |
| --- | --- |
| `update-available` | The selected channel has a newer version. Check archive availability separately. |
| `current` | The running version matches the selected release. |
| `ahead` | The running version is newer than the selected release. |
| `unknown` | The available metadata or network response cannot establish a result. Continue the modeling task. |

The result separately reports whether an archive exists for the current platform and architecture. Archive verification is labeled `manifest-metadata-only`: the check reads metadata rather than downloading and inspecting archive contents. It prefers ZIP for Claude Code and TAR.GZ for Codex when both valid formats are available.

Requests have bounded time, response size, redirects, and pagination. Network failure, rate limiting, incomplete data, and invalid metadata return `unknown` without an automatic retry. Check `kind` in the JSON result; an operational `unknown` can still be a successful CLI invocation. The native Skills request one check per conversation when the tool is available, with one notice for a newer release.

## Updating an installed plugin

The release check leaves installations and host settings unchanged. Update delivery remains a separate operation through the host's native plugin workflow. A directory marketplace first needs the complete new payload and an updated catalogue; its auto-update setting cannot fetch a new SGD archive by itself.

For an existing installation, preserve its registered marketplace name, qualified plugin ID, project activation, and unrelated settings. Keep the prior payload for recovery. The [source installation guide](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/docs/plugins.md#update-an-existing-local-marketplace) describes the version-directory and catalogue workflow. Its examples still name alpha.2; select the actual intended release and matching manifest rather than copying those version strings unchanged.

After an authorized update, check the runtime loaded by a fresh host session and its MCP tools. Installed inventory, an existing Desktop session, the application's SDK dependency pin, and the runtime serving a tool call can have different versions. For the tested Codex add workflow, user-level enablement can change temporarily, so scope restoration is part of the installation procedure. The bundled preparer does not perform that restoration.

## Evidence and remaining work

This Wiki update inspected the release record, tag, source, tests, and hosted CI results. It did not install packages or execute the checker. The release-linked [core checks](https://github.com/KimSeogyu/specification-guided-development/actions/runs/40094824621) and [Rust checks](https://github.com/KimSeogyu/specification-guided-development/actions/runs/40094824573) passed for PR head `b5d745165e74526d9ea371293ad04178c86c1d7d`.

The release notes report matching ZIP/TAR payloads and fresh validation of the same archive bytes after an earlier standalone-preparation failure. They retain that failure and its unobserved cause. Remote marketplace delivery, migration from directory sources, background automatic installation, and current serving versions in existing sessions still require their own evidence.

The compiler profiles and Pele rendering did not change between alpha.2 and alpha.3. Existing [model diagrams](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English) therefore retain their recorded model and rendering revision.

Sources: [release](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.3), [update checker](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/src/update-status.ts), [MCP entry point](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/src/mcp.ts), [packager](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/plugins/package.mjs), [checker tests](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/tests/update-status.test.ts).
