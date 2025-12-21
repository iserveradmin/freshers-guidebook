# DevOps Tools Stack

## Outcome (What you will get)
- Prioritized list of tools to install/configure (free before paid).
- Documentation habit for configs/dotfiles.
- Awareness of ethical guardrails (no pirated software, disclose optional tools).

## Mission (Do this now)
1. Copy tool categories below into spreadsheet or README table (10 min).
2. Mark each tool as `Ready`, `Install`, or `Optional` and note hardware needs (20 min).
3. Install/configure missing essentials (Git, Docker, Terraform, Prometheus) this week (1–2 hrs).
4. Publish setup instructions/dotfiles repo and share screenshot/video (30 min).
**Stop Condition:** Audit complete, critical tools installed, documentation committed.

## Output Checklist
- [ ] Tool audit table committed.
- [ ] Dotfiles/setup script repo link.
- [ ] Public post outlining stack + cost.

## Proof to Publish
- Add “Current Tool Stack” section to proof stack README.
- Record Loom showing terminal + dashboards; link in tracker.

## Common Mistakes
- Installing everything without learning use cases.
- Hiding optional paid tools so others think purchases are required.
- Forgetting to log hardware/internet constraints.
- Using cracked software which breaks trust immediately.

## Deep Dive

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
