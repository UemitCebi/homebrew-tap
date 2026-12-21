# UemitCebi/homebrew-tap

Homebrew tap for [cocon](https://github.com/UemitCebi/cocon), a self-hosted
workflow automation server and CLI for engineers and their AI agents.

## Install

```sh
brew install uemitcebi/tap/cocon
cocon version
```

Or tap once, then use the short name:

```sh
brew tap uemitcebi/tap
brew install cocon
```

Upgrade with `brew upgrade cocon`, remove with `brew uninstall cocon`.

Works on macOS and Linux (amd64 and arm64). The cask installs the prebuilt
`cocon` binary from the
[GitHub release](https://github.com/UemitCebi/cocon/releases). On macOS it
removes the quarantine flag on install, because the binaries are signed with
cosign rather than notarized by Apple. To verify a release's checksums and
signature yourself, see
[Verifying a release](https://github.com/UemitCebi/cocon/blob/main/docs/guides/install-cli.md#verifying-a-release).

Other ways to install (`install.sh`, release archives incl. Windows,
`go install`) are in the
[install guide](https://github.com/UemitCebi/cocon/blob/main/docs/guides/install-cli.md).

## Contents

| Path             | What                                     |
| ---------------- | ---------------------------------------- |
| `Casks/cocon.rb` | The `cocon` CLI, one version per release |

## How this repository is updated

Don't edit it by hand. Each stable cocon release (tag `v*`) runs GoReleaser
in the cocon repository, and GoReleaser commits the updated
`Casks/cocon.rb` here as *cocon release bot*. Pre-releases
(`v0.2.0-rc.1`) are not published to the tap.

Report issues with cocon or its cask in the
[cocon repository](https://github.com/UemitCebi/cocon/issues).

## License

The cask definitions here are generated release metadata. cocon itself is
licensed under AGPL-3.0-only (engine) and Apache-2.0 (SDK); see the
[cocon repository](https://github.com/UemitCebi/cocon).
