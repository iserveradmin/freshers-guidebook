# DevOps Roadmap

## Outcome (What you will get)
- 16-week phased roadmap with artifacts after each phase (lab repo, IaC stack, observability suite, GitOps pipeline).
- Clarity on prerequisite skills + time expectations.
- Checklist for documenting progress in proof tracker.

## Mission (Do this now)
1. Read through the four phases below and pick a realistic end date for each (20 min).
2. Map every phase to one artifact (repo, doc, dashboard) and log in tracker (20 min).
3. Create GitHub Project board with columns per phase and add issues from roadmap (30 min).
4. Share roadmap screenshot + commitments on LinkedIn for accountability (15 min).
**Stop Condition:** Roadmap board + tracker entries ready with deadlines + artifacts.

## Output Checklist
- [ ] Roadmap board screenshot (GitHub Projects/Notion).
- [ ] Tracker entries referencing artifacts per phase.
- [ ] Public announcement linking to roadmap board.

## Proof to Publish
- Add roadmap summary slide in portfolio (“DevOps journey plan”).
- Update README with timeline + artifact list; link from tracker.

## Common Mistakes
- Treating roadmap as reading list—each phase must end with real artifact.
- Switching stacks mid-phase due to FOMO.
- Forgetting to log blockers/constraints; honesty helps mentors guide you.

## Deep Dive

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
