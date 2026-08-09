# hurozoctl

This is the public, binary-only distribution repository for the official
Hurozo command-line interface. Proprietary source and private build metadata
are intentionally not published here.

## Install with Homebrew

```bash
brew install hurozo/hurozoctl/hurozoctl
```

## Direct download

Download the archive for your platform plus `SHA256SUMS` and
`SHA256SUMS.sigstore.json` from the same versioned GitHub Release. Verify the
signed manifest before checking the selected archive:

```bash
cosign verify-blob \
  --bundle SHA256SUMS.sigstore.json \
  --certificate-identity-regexp '^https://github\.com/hurozo/hurozoctl-build/\.github/workflows/release\.yml@refs/heads/main$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS
grep " hurozoctl_${VERSION}_${OS}_${ARCH}\\.tar\\.gz$" SHA256SUMS |
  shasum -a 256 -c -
```

For Windows amd64, use the `.zip` asset and verify its exact line with
`Get-FileHash -Algorithm SHA256` after verifying the Sigstore bundle.

## AWS, Azure, and Google Cloud Shell

Cloud Shell users do not need administrator access. Set the exact release
version, select the Linux archive matching `uname -m`, verify it as above, and
install it into the user-owned path:

```bash
VERSION=0.1.0
OS=linux
case "$(uname -m)" in
  x86_64) ARCH=amd64 ;;
  arm64|aarch64) ARCH=arm64 ;;
  *) echo "unsupported architecture" >&2; exit 1 ;;
esac
ASSET="hurozoctl_${VERSION}_${OS}_${ARCH}.tar.gz"
BASE="https://github.com/hurozo/hurozoctl/releases/download/v${VERSION}"
curl -fLO "${BASE}/${ASSET}"
curl -fLO "${BASE}/SHA256SUMS"
curl -fLO "${BASE}/SHA256SUMS.sigstore.json"
# Run the Sigstore and selected-archive checks from Direct download here.
mkdir -p "$HOME/.local/bin"
tar -xzf "$ASSET"
install -m 0755 "hurozoctl_${VERSION}_${OS}_${ARCH}/hurozoctl" "$HOME/.local/bin/hurozoctl"
```

Keep `$HOME/.local/bin` on `PATH`, then use the cloud identity already active
in that Cloud Shell session. `hurozoctl` does not download or execute
Terraform, OpenTofu, or provider binaries.

## Compatibility

| Surface | Contract |
|---|---|
| Platforms | macOS arm64/amd64, Linux arm64/amd64, Windows amd64 |
| Capsule envelope | `capsule.hurozo.com/v1` |
| Native deployment manifest | `deployment.hurozo.com/v1` |
| CLI ↔ Deployment Center | Each signed capsule declares and enforces its exact minimum and maximum CLI versions |

`hurozoctl capsule verify` rejects untrusted signatures, incompatible versions,
and capsule metadata outside the embedded trust policy.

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
