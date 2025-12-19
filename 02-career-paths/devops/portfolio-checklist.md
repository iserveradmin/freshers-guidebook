# DevOps Portfolio Checklist

## Outcome (What you will get)
- Non-negotiable artifact list that proves you can run infra reliably.
- Tracker-friendly checklist showing progress + gaps.
- Reminders to keep hygiene (secrets, costs) and ethics intact.

## Mission (Do this now)
1. Copy the checklist below into your repo or workbook (5 min).
2. Audit each box and mark ✅ (done), 🚧 (in progress), or ❌ (missing) with target date (20 min).
3. For ❌ items, create GitHub issues and schedule them on roadmap/tracker (20 min).
4. Share sanitized screenshot of checklist status on LinkedIn for accountability (10 min).
**Stop Condition:** Every row has a status + owner, and missing items are scheduled.

## Output Checklist
- [ ] Checklist file committed or shared publicly.
- [ ] GitHub issues/tickets created for missing proofs.
- [ ] Public accountability post.

## Proof to Publish
- Add checklist screenshot to [Proof Hub](../../PROOF/README.md).
- Mention “Portfolio checklist ✅ for CI/IaC/Observability/Runbooks” in resume summary.

## Common Mistakes
- Claiming “production ready” without dashboards/tests to show for it.
- Sharing secrets/logs accidentally; always sanitize.
- Leaving README without cost constraints or licensing info.
- Publishing runbooks with real client data; keep simulations clearly labeled.

## Deep Dive

### Must-Have Artifacts
- [ ] GitHub repo showing IaC (Terraform/Ansible) with README + architecture diagram.
- [ ] CI/CD pipeline badge or screenshot demonstrating automated lint/test/deploy.
- [ ] Monitoring dashboard screenshot (Grafana) + alert rule snippet.
- [ ] Runbook/postmortem doc describing an incident response.
- [ ] Live demo or recorded walkthrough of deploying to a cluster (k3s/kind/cloud).

### Supporting Evidence
- [ ] Blog/LinkedIn article summarizing pipeline or chaos test.
- [ ] PRs to infra OSS repos (linked in [proof tracker](../../05-workbook/proof-tracker.md)).
- [ ] LinkedIn Featured links to top repo + Loom video.
- [ ] Resume bullets referencing metrics (“reduced build time 40%”).

### Hygiene
- [ ] `.env.example` + secrets instructions included.
- [ ] Logs/screens sanitized before sharing.
- [ ] README lists cost estimates + constraints.
- [ ] Repo includes license + contribution guide.

### Ethical Boundaries
- Label simulations clearly; no fake incidents.
- Never share client-specific diagrams without permission.
- Use screenshots instead of private dashboards; blur sensitive info.
