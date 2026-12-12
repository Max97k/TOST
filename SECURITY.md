# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `0.2.x` | Yes |

## Reporting a Vulnerability

Please do **not** report security vulnerabilities through public GitHub issues.

Report vulnerabilities privately via GitHub Security Advisories:

- https://github.com/Max97k/TOST/security/advisories/new

## Security & Supply-Chain Scope

- Offline Windows screen OCR and Gemma/Ollama translation (`RapidOCR` + local `Ollama` runtime).
- Screenshots and OCR text remain strictly local on-device.
- Release builds verify exact pinned `requirements.txt` dependencies and publish CycloneDX 1.6 SBOMs (`*-sbom.cdx.json`) with `SHA256SUMS.txt`.
