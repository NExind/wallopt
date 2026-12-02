# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :---: |
| `0.1.x` | Yes |

## Reporting a Vulnerability

Please report security issues privately through GitHub Security Advisories or by contacting the maintainer directly instead of opening a public issue with exploit details.

## Privacy & Runtime Guarantees

- `wallopt` runs 100% locally with zero telemetry, crash uploads, or background analytics.
- Animated Web/HTML wallpapers run inside isolated `wallopt-mN.localhost` WebView2 virtual origins with popup and download requests disabled.
- Source files imported into the library are never altered or deleted when optimizing or removing entries.
