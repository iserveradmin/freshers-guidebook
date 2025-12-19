# DevOps Portfolio Checklist

## Must-Have Artifacts
- [ ] GitHub repo showing IaC (Terraform/Ansible) with README + architecture diagram.
- [ ] CI/CD pipeline screenshot or status badge demonstrating automated tests/deploys.
- [ ] Monitoring dashboard screenshot (Grafana) + alert rule snippet.
- [ ] Runbook/postmortem PDF/Markdown describing an incident response.
- [ ] Live demo or recorded walkthrough of deploying to a cluster (k3s/kind/cloud).

## Supporting Evidence
- [ ] Blog post or LinkedIn article summarizing a pipeline or chaos test.
- [ ] PRs to infra-focused OSS repo (linked in [proof tracker](../../05-workbook/proof-tracker.md)).
- [ ] LinkedIn Featured links to top repo + Loom video.
- [ ] Resume bullets referencing metrics (“reduced build time 40%”).

## Hygiene
- [ ] Secrets handled via `.env.example` and instructions for `.env`.
- [ ] Logs sanitized before sharing.
- [ ] README includes cost estimates and constraints.
- [ ] Repository uses license + contribution guidelines.

## Ethical Boundaries
- Do not fake production incidents. If simulated, label clearly.
- Never share client-specific infra diagrams without permission.
- Avoid linking private dashboards—use screenshots with sensitive data redacted.
