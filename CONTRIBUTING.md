# Contributing to Homeoffice MVP

Thank you for your interest in contributing! This guide will help you get started.

## Prerequisites

| Tool | Minimum Version | Notes |
|------|----------------|-------|
| Docker | 24+ | [Install](https://docs.docker.com/engine/install/) |
| Docker Compose | v2 (plugin) | Bundled with Docker Desktop / `docker compose` CLI |
| Git | 2.30+ | |
| Host OS | Linux / macOS | Windows via WSL2 is supported |
| shellcheck | latest | For linting shell scripts |

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<org>/homeoffice-mvp-repo.git
cd homeoffice-mvp-repo

# 2. Create your environment file
cp .env.example .env

# 3. Fill in all required variables (domains, tokens, passwords)
#    See .env.example for documentation on each variable.
$EDITOR .env

# 4. Start the stack
docker compose up -d

# 5. Verify all services are healthy
docker compose ps
```

## Branch Naming

Use prefixed branch names to keep the history clear:

| Prefix | Purpose | Example |
|--------|---------|---------|
| `feat/` | New feature or capability | `feat/nextcloud-collabora` |
| `fix/` | Bug fix | `fix/jitsi-otp-loop` |
| `chore/` | Maintenance, dependency updates | `chore/update-keycloak-image` |
| `docs/` | Documentation only | `docs/improve-setup-guide` |

## Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/). Every commit message must use the format:

```
<type>(<scope>): <short description>
```

### Types

`feat`, `fix`, `chore`, `docs`, `ci`, `refactor`, `test`, `style`

### Scopes

Use the scope that best matches the area of change:

| Scope | Area |
|-------|------|
| `compose` | docker-compose.yml, volumes, networks |
| `mattermost` | Mattermost service configuration |
| `jitsi` | Jitsi Meet (web, prosody, JVB, jicofo) |
| `nextcloud` | Nextcloud service configuration |
| `keycloak` | Keycloak service, realm config, themes |
| `lldap` | LLDAP service configuration |
| `traefik` | Traefik reverse proxy, TLS, routing |
| `scripts` | Shell scripts in `scripts/` |
| `docs` | README, DEMO_GUIDE, CONTRIBUTING, etc. |
| `ci` | GitHub Actions, CI/CD workflows |
| `deps` | Dependency / image version updates |

### Examples

```
feat(mattermost): add SMTP relay configuration for email notifications
fix(jitsi): correct JVB advertise IP for NAT traversal
docs(compose): document volume mount paths in README
chore(deps): bump Keycloak image to 24.0.3
ci(scripts): add shellcheck step to CI pipeline
refactor(keycloak): extract realm config into separate JSON file
fix(traefik): resolve certificate renewal race condition
feat(lldap): add group-based access control for Nextcloud
```

## Pull Request Process

1. **Create a feature branch** from `main` using the naming convention above.
2. **Make your changes** — keep PRs focused on a single concern.
3. **Test locally** (see below).
4. **Push your branch** and open a Pull Request against `main`.
5. **Fill out the PR template** — describe what changed, which services are affected, and how you tested.
6. **Address review feedback** — maintain a clean commit history (squash fixups).
7. **Merge** — after approval, the PR will be squash-merged into `main`.

## Testing Changes Locally

Before opening a PR, verify your changes pass the same checks that CI runs:

### Validate Docker Compose syntax

```bash
docker compose config --quiet
# Exit code 0 = valid. Any output indicates a problem.
```

### Lint shell scripts

```bash
# Install shellcheck if you haven't already
# macOS: brew install shellcheck
# Ubuntu: sudo apt-get install shellcheck

find . -name "*.sh" -type f | xargs shellcheck --severity=warning
```

### Smoke-test the full stack

```bash
# Start all services
docker compose up -d

# Check that all containers are running/healthy
docker compose ps

# Tail logs for errors
docker compose logs -f --tail=50
```

### Verify environment variables

```bash
# Ensure .env.example stays in sync — every variable used in
# docker-compose.yml should have a documented entry in .env.example
```

## Security

Please report security vulnerabilities responsibly. See [SECURITY.md](SECURITY.md) for details.

## Code of Conduct

Be kind, be constructive, and respect each other's time. We're building something useful together.
