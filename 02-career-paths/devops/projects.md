# DevOps Projects

## Outcome (What you will get)
- 9 scoped projects that end with real repos, dashboards, or automations.
- Acceptance criteria ready to paste into GitHub issues.
- Proof expectations (screenshots, logs, posts) for every build.
- Understanding of what each project signals to employers.

## Mission (Do this now)
1. Pick two projects (one infra, one reliability) that fit your next sprint (10 min).
2. Create GitHub issues using acceptance criteria + proof requirements (20 min).
3. Schedule builds on roadmap board + tracker (10 min).
4. After shipping, link outputs (repo, demo, blog) back to tracker/resume (ongoing).
**Stop Condition:** Two project issues created with acceptance criteria + proof fields filled.

## Output Checklist
- [ ] GitHub issues/tickets referencing acceptance criteria + proof.
- [ ] Tracker entries linking to repo/demo/blog.
- [ ] Post-build retros recorded (weekly review).

## Proof to Publish
- Include table snippet + checkmarks in portfolio.
- Record quick Loom per project walking through repo + dashboards.

## Common Mistakes
- Trying to build everything sequentially without shipping; time-box per project.
- Skipping documentation/logs so reliability claims sound empty.
- Forgetting to mention costs/free tier usage; honesty builds trust.

## Deep Dive

| Project | What you will build | Acceptance Criteria | Proof to Publish | What it proves | Est. Time |
| --- | --- | --- | --- | --- | --- |
| Local SRE Lab | Containerize 3-tier app (web, API, DB) with Docker Compose and health checks | `docker compose up` works; health endpoints monitored; README troubleshooting | Repo link, docker compose logs screenshot, short Loom demo | Container orchestration, health monitoring | 1 week |
| Infra-as-Code Starter | Provision VPC + EC2 + RDS via Terraform/Localstack with modules | `terraform plan`/`apply` clean; remote state configured; outputs documented | Terraform plan screenshot, architecture diagram, README excerpt | IaC fundamentals, cloud networking | 1.5 weeks |
| CI/CD Pipeline | GitHub Actions pipeline with lint, tests, Docker build, deploy to Render/Railway | Workflow succeeds on main; badge visible; deploy logs linked | Workflow YAML, Actions run screenshot, deployment log link | Pipeline design, artifact promotion | 1 week |
| Observability Stack | Prometheus + Grafana + Loki monitoring sample app | Dashboard JSON committed; alert rule file; README describing metrics | Grafana screenshot, alert notification screenshot, repo link | Monitoring, metrics literacy | 1.5 weeks |
| GitOps Demo | k3s cluster managed by ArgoCD syncing manifests | Argo app screenshot; sync history; rollback walkthrough recorded | Repo + manifest link, Argo UI screenshot, Loom demo of rollback | Declarative deployments, GitOps mindset | 2 weeks |
| Chaos Drill | LitmusChaos or Chaos Mesh experiment on sample cluster | Experiment YAML; blast radius documented; postmortem blog | Chaos report screenshot, blog link, metrics before/after | Reliability thinking, failure analysis | 1 week |
| Cost Watchdog | Lambda/Cloud Function hitting billing API and posting alerts | Scheduler enabled; threshold-based alerts; tests covering API failure | Repo + IaC link, alert screenshot (Slack/Discord), test output | Automation, API integrations | 1 week |
| Secret Scanner | GitHub Action using Trivy/Gitleaks scanning repo secrets | Action published or documented; sample run showing detection; failure on secret commit | Marketplace listing or README instructions, run screenshot | Security operations, compliance mindset | 1 week |
| Multi-Region Backup | Script replicating S3 bucket/DB snapshots across regions with verification | Cron job configured; verification log; failure alerts documented | Script repo, log screenshot, README describing restore test | Disaster recovery, scripting discipline | 1.5 weeks |
