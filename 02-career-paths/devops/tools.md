# DevOps Tools Stack

## Core
- **OS**: Linux (Ubuntu, Fedora) or WSL2 on Windows. Learn shell built-ins, systemctl, journald.
- **Editors**: VS Code + Dev Containers, Neovim (optional). Add YAML/Markdown lint extensions.
- **Version Control**: Git CLI, GitHub CLI, GitKraken (optional paid) if you prefer GUI.

## Containers & Orchestration
- **Docker** / **Podman** (free) for local builds.
- **Kind** or **k3d** for local Kubernetes clusters.
- **Helm**, **Kustomize** for manifests.

## Infrastructure & Config
- **Terraform**, **Pulumi** (free tiers), **Ansible**, **Packer**.
- Optional paid: Terraform Cloud (free tier available), Pulumi Team plan if collaborating.

## CI/CD
- Free: GitHub Actions, GitLab CI, CircleCI free credits.
- Optional: Harness, Buildkite (paid) – mention as stretch tools but keep docs accessible.

## Observability
- **Prometheus**, **Grafana**, **Loki**, **Tempo** for tracing.
- **OpenTelemetry** SDKs for instrumentation.
- Optional paid: Datadog, New Relic (student credits available). Label them optional.

## Security
- **Trivy**, **Gitleaks**, **Snyk** (free tier) for scanning.
- **OPA/Conftest**, **Kyverno** for policy enforcement.

## Collaboration
- Slack/Discord OSS communities, GitHub Discussions.
- Documentation: MkDocs, Docusaurus, Notion (free personal). Keep data mirrored in repo.

## Hardware Budget Tips
- 8GB RAM laptop works if you use remote dev (GitHub Codespaces free hours, Railway dev machines) or lightweight k3s clusters.
- Use Spot instances sparingly. Always shut down cloud resources nightly.

## Ethical Boundaries
- Never run auto-scaling scripts against free-tier limits without monitoring.
- Label optional paid tools clearly so juniors don’t feel forced to spend.
- Do not share company scripts/config in public repos.
