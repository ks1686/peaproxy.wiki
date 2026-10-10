# PeaProxy

Local multi-provider AI gateway. Current release: **v3.0.9**.

OpenAI-, Claude-, and Responses-shaped localhost endpoints, a live model catalog, a CLI, and a browser UI. Schema stays 1. v3 routing and cost behavior is in [docs/V3.md](https://github.com/ks1686/peaproxy/blob/main/docs/V3.md). The v2 request engine is in [docs/V2.md](https://github.com/ks1686/peaproxy/blob/main/docs/V2.md).

**Liability:** subscription OAuth may violate provider terms and can ban the account. PeaProxy authors are not liable. The official path is an API key. Details: [docs/OAUTH.md](https://github.com/ks1686/peaproxy/blob/main/docs/OAUTH.md).

## Install

The Homebrew cask, Scoop manifest, and AUR `peaproxy-bin` package are generated from the same tag.

Homebrew (macOS / Linux):

```bash
brew tap ks1686/tap
brew install --cask peaproxy
```

Arch, pre-compiled, x86_64 and aarch64:

```bash
paru -Sy peaproxy-bin
```

Windows, x64 and arm64:

```powershell
scoop bucket add ks1686 https://github.com/ks1686/scoop-bucket
scoop install peaproxy
```

Go. `@latest` is the highest release tag. Pin this one with `@v3.0.9`. Needs Go 1.26+.

```bash
go install github.com/ks1686/peaproxy/cmd/peaproxy@v3.0.9
```

GitHub Releases publish linux, darwin, and windows binaries (amd64 and arm64). macOS release and Homebrew binaries are Developer ID signed and notarized.

## This release

[v3.0.9](https://github.com/ks1686/peaproxy/releases/tag/v3.0.9) closes the 19 open code-scanning alerts. Local runtime probes accept http and https on loopback only. The OpenRouter quota probe accepts https, or http on loopback, and skips a URL it rejects. Inference is unchanged.

## Read next

- [README](https://github.com/ks1686/peaproxy#peaproxy)
- [Site](https://pea-pod.me/peaproxy/)
- [v3.0.9 release](https://github.com/ks1686/peaproxy/releases/tag/v3.0.9)
