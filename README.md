# Homebrew tap for Aperio

[Aperio](https://github.com/co3moz/aperio) is a self-hosted reverse tunnel: a
server on a public host, and clients that share what runs next to them through
it.

| | |
| --- | --- |
| `brew install co3moz/tap/aperio-client` | The client, on macOS and Linux |
| `brew install co3moz/tap/aperio-server` | The server, on macOS and Linux |
| `brew install --cask co3moz/tap/aperio` | Aperio Desktop: the client in a window, on macOS 13.3 or later |

A name with the tap in front of it is all Homebrew needs: it trusts that one
package, and nothing else here.

Apple has not notarized Aperio Desktop yet, and macOS would not open it as it is
downloaded. The cask takes the mark of a download off for that reason, and says
so when it installs.

Every release of Aperio writes these files. A change made to
them here is gone with the next one, so please open an issue or a pull request
[over there](https://github.com/co3moz/aperio), where they are made
(`tools/packaging/render-manifests.sh`).
