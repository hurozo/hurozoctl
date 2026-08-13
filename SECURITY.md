# Security policy

Do not report vulnerabilities in a public issue. Use GitHub's private
vulnerability reporting for this repository or contact `security@hurozo.com`.

Include the affected `hurozoctl` version, operating system, capsule digest, and
minimal reproduction. Never include customer cloud credentials, administrator
tokens, signed temporary URLs, or private infrastructure state.

Hurozo signs the checksum manifest for each release. Treat a missing or invalid
signature or checksum mismatch as a security incident and do not execute the
binary. macOS archives use deterministic ad-hoc code signatures and are not
Apple-notarized; Windows archives are not Authenticode-signed.
