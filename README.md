# GitHub CI/CD Factory

Zentrale, tech-stack-agnostische Reusable Workflows für alle zukünftigen GitHub-Projekte.

## Enthaltene Workflows (`.github/workflows/`)

- `quality-lint.yml` – YAML- und Dockerfile-Validierung (yamllint, Hadolint)
- `security-baseline.yml` – Secret Detection (Gitleaks) & Filesystem-Scan (Trivy)
- `generic-build-test.yml` – Sprachunabhängiger Build- & Test-Runner
- `container-build.yml` – Docker Buildx, Push zu `ghcr.io` & Trivy Image-Scan
- `generic-deploy.yml` – Staging- & Produktions-Deployments mit GitHub Environments
- `standard-container-app.yml` – Master-Blueprint, der alle obigen Workflows orchestriert
