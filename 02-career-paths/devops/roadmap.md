# DevOps Roadmap

## Phase 1: Foundations (Weeks 1–4)
- Learn Linux basics, shell scripting, Git, networking (TCP/IP, DNS, HTTP).
- Practice container basics with Docker: build images, multi-stage builds, Compose.
- Artifact: `infra-lab` repo with shell utilities + Dockerized sample app.

## Phase 2: Infrastructure as Code (Weeks 5–8)
- Terraform basics (providers, state, variables) or Pulumi (TypeScript/Python).
- Configuration management: Ansible playbooks for provisioning.
- CI/CD: GitHub Actions pipelines with lint/test/deploy stages.
- Artifact: Deployed infrastructure stack on AWS Free Tier or Localstack with README + architecture diagram.

## Phase 3: Observability & Reliability (Weeks 9–12)
- Monitoring: Prometheus, Grafana, Loki. Collect metrics/logs.
- Alerting + runbooks, incident postmortems.
- Chaos experiments with `chaos-mesh` or `litmuschaos` on local cluster.
- Artifact: `reliability-lab` repo containing dashboards, alert rules, postmortem template.

## Phase 4: Scale & Automation (Weeks 13–16)
- Kubernetes basics: deployments, services, ingress, Helm charts.
- GitOps tools (ArgoCD, Flux) for declarative rollouts.
- Security: secrets management (Sealed Secrets, SOPS), image scanning (Trivy).
- Artifact: CI pipeline that pushes container to registry, deploys to k3s/kind, runs smoke tests.

## Continuous Habits
- Contribute to infra repos weekly (docs, automation).
- Share logs/metrics snapshots in blog posts.
- Update [portfolio checklist](portfolio-checklist.md) monthly.

## Ethical Boundaries
- Do not expose cloud credentials when sharing demos.
- Respect free-tier limits—avoid crypto mining or abusive workloads.
- When using company-like data, anonymize it before publishing dashboards.
