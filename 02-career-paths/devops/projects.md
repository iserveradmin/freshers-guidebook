# DevOps Projects

| Project | Scope | Acceptance Criteria | Proves | Est. Time |
| --- | --- | --- | --- | --- |
| Local SRE Lab | Containerize 3-tier app with Docker Compose, add health checks | `docker compose up` works; README with troubleshooting | Container orchestration, health monitoring | 1 week |
| Infra-as-Code Starter | Provision VPC + EC2 + RDS on AWS Free Tier via Terraform (or Localstack) | Terraform plan/apply with remote state, outputs documented | IaC fundamentals, cloud networking | 1.5 weeks |
| CI/CD Pipeline | GitHub Actions pipeline with lint, tests, Docker build, deploy to Render/railway | Passing badge + deployment logs linked | Pipeline design, artifact promotion | 1 week |
| Observability Stack | Deploy Prometheus + Grafana + Loki, dashboard app metrics | Dashboard JSON + screenshot + alert rule file | Monitoring, metrics literacy | 1.5 weeks |
| GitOps Demo | K3s cluster + ArgoCD syncing manifests from repo | Argo app screenshot + sync history + rollback demo | Declarative deployments, GitOps mindset | 2 weeks |
| Chaos Drill | Simulate pod/node failures with LitmusChaos, document impact | Chaos experiment YAML + postmortem blog | Reliability thinking, failure analysis | 1 week |
| Cost Watchdog | Lambda/Cloud Function that reads billing API and posts alerts to Slack/Discord | Scheduler + alert screenshot + tests | Automation, API usage | 1 week |
| Secret Scanner | Build GitHub Action using Trivy or Gitleaks to scan repos | Action marketplace listing or README instructions | Security ops, compliance | 1 week |
| Multi-Region Backup | Script to replicate S3 bucket or DB snapshots across regions | Cron/log output + verification steps | Disaster recovery, scripting | 1.5 weeks |
