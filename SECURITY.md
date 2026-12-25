# Security Policy

Yaqiz is an on-premise / air-gapped vulnerability-management platform delivered as
signed, offline release packages. We take the security of the product seriously and
publish the status of resolved security issues here so operators can confirm they are
running a protected version.

## Reporting a vulnerability

If you believe you have found a security vulnerability in Yaqiz, please report it
**privately** — do not open a public issue or pull request, and do not disclose it
publicly until a fix is available.

- **Preferred:** use GitHub's private vulnerability reporting on this repository
  (**Security → Report a vulnerability**).

Please include the affected version, a description of the issue, and the steps or
proof-of-concept needed to reproduce it. We aim to acknowledge a report within a 5
business days, agree a severity and a remediation timeline with you, and credit
reporters who wish to be named once a fix has shipped.

## Supported versions

Security fixes are delivered in new release packages. We recommend every installation
run the latest release. The current latest release is **2.2.2**.

| Version | Supported |
| ------- | --------- |
| 2.2.x (latest) | ✅ Yes — security fixes delivered here |
| 2.0.x, 2.1.x | ⚠️ Upgrade recommended |
| 1.1.x | ⚠️ Upgrade recommended |
| < 1.1 | ❌ No |

Upgrades are drop-in and preserve your data, license and settings:

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-<version>-images.tar.gz
```

### Release notes

- **1.1.10** — security release remediating an independent, authenticated (grey-box)
  penetration test (one High and five Low/informational findings), plus related
  weaknesses found during remediation, with regression tests added for every item.
- **2.0.3** — security release following a review of every form in the web app; closes
  a small number of medium- and low-rated validation issues and adds tests that keep
  them closed. Recommended for every installation.
- **2.0.4** — maintenance and hardening release for licensing, with clearer license and
  installation status. Recommended for every installation.
- **2.1.0** — feature release with one hardening: the owner team fields of assets and
  software accept only teams that the person may look up, as 2.0.3 did for people and
  teams on findings.

Every later release contains these fixes: an installation on **2.2.2** has them all.

## Our practice

Yaqiz is reviewed through a combination of independent penetration testing and ongoing
internal security review, and ships automated security regression tests with each
release so that fixed issues stay fixed.
