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
- **Or:** contact your Yaqiz vendor through the support channel named in your
  agreement.

Please include the affected version, a description of the issue, and the steps or
proof-of-concept needed to reproduce it. We aim to acknowledge a report within a few
business days, agree a severity and a remediation timeline with you, and credit
reporters who wish to be named once a fix has shipped.

## Supported versions

Security fixes are delivered in new release packages. We recommend every installation
run the latest release. The current latest release is **2.0.4**.

| Version | Supported |
| ------- | --------- |
| 2.0.x (latest) | ✅ Yes — security fixes delivered here |
| 1.1.x | ⚠️ Upgrade recommended |
| < 1.1 | ❌ No |

Upgrades are drop-in and preserve your data, license and settings:

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-<version>-images.tar.gz
```

## Resolved security issues

All issues listed below are **resolved** in the release shown. Operators on an earlier
release should upgrade to that release (or later) to be protected.

| Area | Severity | Fixed in | Status |
| ---- | -------- | -------- | ------ |
| Server-side request forgery — outbound requests (webhooks, connectors, feeds, "report from URL") could reach internal addresses | High | 1.1.10 | ✅ Resolved |
| Secrets and passwords could appear in page/API responses | Low | 1.1.10 | ✅ Resolved |
| Security response headers / HSTS not applied consistently | Low | 1.1.10 | ✅ Resolved |
| API tokens — display and one-time handling | Low | 1.1.10 | ✅ Resolved |
| Sign-in brute-force / lockout protection | Low | 1.1.10 | ✅ Resolved |
| Triage & risk-acceptance permissions enforced consistently | Low | 1.1.10 | ✅ Resolved |
| Offline-licensing integrity: clock-rollback resistance, start-up integrity check, per-installation binding | Hardening | 1.1.21–1.1.26 | ✅ Resolved |
| Directory isolation — a few form fields could reveal user/team names from other directories | Medium | 2.0.3 | ✅ Resolved |
| Security settings relaxable only by superusers (legacy API, local sign-in, min password length, idle timeout) | Medium | 2.0.3 | ✅ Resolved |
| Hardened password change, two-step verification and lockout handling | Low | 2.0.3 | ✅ Resolved |
| Rate limiting on the unauthenticated incoming-webhook endpoint | Low | 2.0.3 | ✅ Resolved |
| Advisory-enrichment downloads bounded against oversized / "zip-bomb" responses | Low | 2.0.3 | ✅ Resolved |
| API-token detail endpoint restricted to account managers | Low | 2.0.3 | ✅ Resolved |
| Licensing fails safe (view-only) when verification cannot run; clearer license/installation status; more robust date handling | Hardening | 2.0.4 | ✅ Resolved |

### Release notes

- **1.1.10** — security release remediating an independent, authenticated (grey-box)
  penetration test (one High and five Low/informational findings), plus related
  weaknesses found during remediation, with regression tests added for every item.
- **2.0.3** — security release following a review of every form in the web app; closes
  a small number of medium- and low-rated validation issues and adds tests that keep
  them closed. Recommended for every installation.
- **2.0.4** — maintenance and hardening release for licensing: license checking now
  fails safe when it cannot run, with clearer license and installation status.
  Recommended for every installation.

## Our practice

Yaqiz is reviewed through a combination of independent penetration testing and ongoing
internal security review, and ships automated security regression tests with each
release so that fixed issues stay fixed.
