# hurozoctl

This is the public, binary-only distribution repository for the official
Hurozo command-line interface. Proprietary source and private build metadata
are intentionally not published here.

## Install with Homebrew

```bash
brew install hurozo/hurozoctl/hurozoctl
```

## Direct download

Download the archive for your platform from GitHub Releases, then verify the
published checksum and Sigstore bundle before installing it:

```bash
shasum -a 256 -c SHA256SUMS
cosign verify-blob \
  --bundle SHA256SUMS.sigstore.json \
  --certificate-identity-regexp 'github.com/hurozo/hurozoctl-build/.github/workflows/release.yml' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS
```

Supported release targets are macOS arm64/amd64, Linux arm64/amd64, and
Windows amd64. A Deployment Center capsule declares its compatible CLI range;
`hurozoctl capsule verify` rejects untrusted capsule signatures.

## Bootstrap a Deployment Center

Use the short-lived cloud identity already active in your shell:

```bash
hurozoctl login
hurozoctl install deployment-center
```

The CLI shows the exact cloud destination and a sealed plan. Applying requires
typing the complete plan digest. Hurozo does not receive or retain the cloud
credential used for bootstrap.

No open-source license is granted by this binary-distribution repository.
Use of release binaries is subject to Hurozo's applicable customer agreement.
