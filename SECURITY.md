# Security Policy

## Supported Versions

| Branch | Supported |
|--------|-----------|
| `main` (latest) | Yes |
| Older commits / tags | No |

Only the latest `main` branch receives security fixes. We recommend always running the most recent version.

## Reporting a Vulnerability

**Do not open a public issue for security vulnerabilities.**

Please report vulnerabilities privately using one of these methods:

1. **GitHub Security Advisories** (preferred): Go to the repository's **Security** tab and click **"Report a vulnerability"** to open a private advisory.
2. **Email**: If the Security tab is not available, contact the maintainers directly via the email listed in the repository profile.

### What to Include

- **Description**: A clear explanation of the vulnerability.
- **Affected component**: Which service or script is affected (e.g., Keycloak config, Traefik routing, shell scripts).
- **Reproduction steps**: Detailed steps to reproduce the issue.
- **Impact assessment**: What an attacker could achieve (e.g., credential leak, privilege escalation, unauthorized access).
- **Environment**: Docker version, host OS, and any relevant configuration.
- **Suggested fix** (optional): If you have a remediation in mind, we'd love to hear it.

## Response Timeline

| Stage | SLA |
|-------|-----|
| Acknowledgement | Within **48 hours** |
| Initial assessment | Within **5 business days** |
| Patch for critical issues | Within **14 days** |
| Patch for non-critical issues | Best effort, typically within 30 days |

We will keep you informed of progress and coordinate disclosure timing with you.

## Scope

### In Scope

- Docker Compose configuration vulnerabilities (exposed ports, insecure defaults)
- Secret leakage (credentials in committed files, logs, or environment)
- Service misconfiguration that enables unauthorized access
- Shell script injection or privilege escalation
- Traefik routing issues that bypass authentication
- Keycloak / LLDAP authentication or authorization flaws in our configuration
- Cross-service trust boundary violations

### Out of Scope

- Vulnerabilities in upstream images (Mattermost, Jitsi, Nextcloud, Keycloak, LLDAP, Traefik) — please report these to the respective upstream projects.
- Automated scanner output without a verified, reproducible proof of concept.
- Social engineering attacks against maintainers or users.
- Denial of service against development/test environments.
- Issues that require physical access to the host machine.

## Disclosure Policy

We follow coordinated disclosure. We ask that you:

1. **Do not** publicly disclose the vulnerability before a fix is available.
2. **Do not** exploit the vulnerability beyond what is necessary to demonstrate it.
3. **Allow** a reasonable timeframe for us to address the issue.

We credit reporters in the advisory (unless you prefer to remain anonymous).

## Security Best Practices for Contributors

- Never commit `.env` files, passwords, tokens, or private keys.
- Use `.env.example` for documentation — with placeholder values only.
- Ensure Traefik routes are protected by appropriate middleware.
- Follow the principle of least privilege for service accounts and network access.
- Review the [CONTRIBUTING.md](CONTRIBUTING.md) for testing and linting requirements.
