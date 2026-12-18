# Release workflows

Two reusable GitHub Actions workflows publish rolling prereleases. The caller decides when to publish: run `canary` on each merge to the default branch and `nightly` on a schedule only after the heavy tests pass. Serialize publishes per channel so two runs never move the same tag at once.

## Pin both jobs

Keep a `cliff.toml` at the root of the calling repository and at least one `vX.Y.Z` tag reachable from the build commit. Pin both workflows to the same release tag. To upgrade, review the changes and update both `uses` references together, not to a branch. No secrets need to be passed.

```yaml
name: Canary
on:
  push:
    branches: [main]
concurrency:
  group: canary
  queue: max
jobs:
  version:
    permissions:
      contents: read
    uses: dev-marzahn/release-workflows/.github/workflows/prerelease-version.yml@v1.0.0
  publish:
    needs: version
    permissions:
      contents: write
    uses: dev-marzahn/release-workflows/.github/workflows/publish-prerelease.yml@v1.0.0
    with:
      channel: canary
      app-name: Example
      built-version: ${{ needs.version.outputs.version }}
```

## Version

`prerelease-version.yml` takes no inputs. Its `version` output is `<stable>+<commits since>.<short sha>`. For example, `1.2.0+12.abc1234` means twelve commits after `v1.2.0`, the highest reachable stable version. To ship binaries, add a build job that embeds this output and uploads artifacts, then make `publish` depend on both jobs.

## Publish

`publish-prerelease.yml` has no outputs. It moves the channel tag to `github.sha` and replaces that channel's GitHub prerelease, titled for example `Example canary 1.2.0+12 (abc1234)`. The notes link to the build and compare changes since the previous publish on that channel and since the last stable tag. Both lists use the caller's git-cliff configuration.

| String input | Meaning |
| --- | --- |
| `channel` (required) | `canary` or `nightly` |
| `app-name` (required) | Name at the start of the release title |
| `built-version` | Refuse to publish if the computed version no longer matches the build. |
| `assets-artifact` | Pattern matching artifact names from this run. The workflow merges the downloads and attaches every file. Use unique, stable filenames such as `Example-canary.zip` so download links survive updates. Each asset label includes the full commit SHA. |
| `extra-notes` | Relative path to a Markdown file in that download. The workflow appends it to the notes and also attaches it. Requires `assets-artifact`. |

## Licence

[GNU GPL version 3 only](LICENSE).
