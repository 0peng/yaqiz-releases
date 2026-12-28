# Security Policy

Yaqiz is an on-premise / air-gapped vulnerability-management platform delivered as
offline release packages, each with a SHA-256 checksum. We take the security of the
product seriously and publish the status of resolved security issues here so operators
can confirm they are running a protected version.

## Reporting a vulnerability

If you believe you have found a security vulnerability in Yaqiz, please report it
**privately** — do not open a public issue or pull request, and do not disclose it
publicly until a fix is available.

- **Preferred:** use GitHub's private vulnerability reporting on this repository
  (**Security → Report a vulnerability**).

Please include the affected version, a description of the issue, and the steps or
proof-of-concept needed to reproduce it. We aim to acknowledge a report within 5
business days, agree a severity and a remediation timeline with you, and credit
reporters who wish to be named once a fix has shipped.

## Scope

### In scope

Vulnerabilities in the [latest release](#supported-versions) of Yaqiz that put data,
accounts or the server at risk. This includes:

- **Signing in:** passwords, sessions, two-step verification, LDAP, single sign-on
  (OpenID Connect and SAML) and API tokens.
- **Access control:** seeing or changing something that your role does not allow, or that
  belongs to an organization you have no access to.
- **Injection and code execution:** injecting SQL, commands or templates, running code on
  the server, making the server send requests to addresses that are not allowed (SSRF),
  or reading or changing files that an attacker should not reach.
- **The web app and the API:** uploaded scan reports and files, connectors, webhooks and
  generated reports.
- **The release package:** the container images, `docker-compose.yml` and the files in
  `deploy/`, with the Helm chart for Kubernetes.
- **SAST:** weaknesses that you found with static code analysis. Check each result
  yourself first, and tell us where it is and what an attacker could do with it. The
  rules for CSRF and XSS below still apply.

### Out of scope

Please do not send reports about the points below. If you are not sure, report the
problem privately and show its impact.

- **DoS and DDoS:** every kind of denial of service, load or stress tests, and flooding.
  Please do not test any of these.
- **CSRF (cross-site request forgery) without a proof of concept and impact:** show a
  working attack and what an attacker gains from it. A missing CSRF token alone, or CSRF
  that only signs somebody in or out, is not enough.
- **XSS (cross-site scripting) without a proof of concept and impact:** show that the
  script runs in the browser of another user (a second test account is enough), and what
  an attacker gains from it. XSS that people can only trigger against themselves
  (self-XSS) is not enough.
- **Results of other scanners,** such as network or web scanners, without your own proof
  that an attacker can use the problem against Yaqiz.
- **Recommendations without a real impact,** such as a missing header or cookie flag, TLS
  settings, or a version number that is shown.
- **Third-party components:** a known vulnerability in a library or a third-party image,
  without your own proof that an attacker can use it through Yaqiz.
- **Rights that somebody already has:** attacks by somebody who already has root access to
  the server, and what a superuser of Yaqiz is allowed to do anyway.
- **Old versions:** problems that are already fixed in the latest release. Please check
  there first. If you cannot, report the problem and name the version you tested.
- **Own changes:** problems that exist only because somebody changed the installation
  against its documentation.
- **People and places:** social engineering, phishing, spam and physical access.
- **Other services** that are not part of Yaqiz, such as GitHub, or the scanners and
  ticket systems that Yaqiz connects to.

### Rules for testing

Test only on your own installation. Use test data. If you see data of other people, stop, do not copy or change
it, and tell us in your report.

## Supported versions

Security fixes are delivered in new release packages. We recommend every installation
run the latest release.

| Version | Supported |
| ------- | --------- |
| 2.2.x (latest) | ✅ Yes — security fixes delivered here |
| 2.0.x, 2.1.x | ⚠️ Upgrade recommended |
| 1.1.x | ⚠️ Upgrade recommended |
| < 1.1 | ❌ No |

Upgrades keep your data, license and settings. Coming from 1.1.24 or older, the upgrade
stops before it changes anything when your license names no installation: install a
license for your Installation ID first
([Upgrading to 1.1.25](docs/upgrade-notes.md#upgrading-to-1125)).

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
- **2.2.4** — security release after a check of the product and of the way we build it.
  Names of other organizations stay private everywhere, the files of the package belong
  to root, the open-source parts are up to date, and every package is checked for known
  weaknesses before it is published. Recommended for every installation.

Every later release contains these fixes: an installation on **2.2.5** has them all.

## Our practice

Yaqiz is reviewed through a combination of independent penetration testing and ongoing
internal security review. Automated security regression tests run before each release,
so that fixed issues stay fixed.
