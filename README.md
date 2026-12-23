# Homebrew tap for Aperio

[Aperio](https://github.com/co3moz/aperio) is a self-hosted reverse tunnel: a
server on a public host, and clients that share what runs next to them through
it.

| | |
| --- | --- |
| `brew install co3moz/tap/aperio-client` | The client, on macOS and Linux |
| `brew install co3moz/tap/aperio-server` | The server, on macOS and Linux |

A name with the tap in front of it is all Homebrew needs: it trusts that one
package, and nothing else here.

Every release of Aperio writes these files. A change made here by hand is gone
with the next one, so please open an issue or a pull request
[over there](https://github.com/co3moz/aperio), where they are made
(`tools/packaging/render-manifests.sh`).
