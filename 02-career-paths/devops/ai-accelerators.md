# AI Accelerators for DevOps

## Principles
- **Co-pilot, not autopilot**: use AI to draft scripts/config, but verify in sandbox before merging.
- **Traceability**: mention in README/PR if AI generated config (“Generated with GPT-4, reviewed manually”).
- **Security-first**: never paste secrets/logs from production into prompts.

## Useful Prompts
- "Generate a GitHub Actions workflow for Node + Playwright with matrix builds (ubuntu-latest, windows-latest)."
- "Explain how to optimize Terraform state locking for S3 backend."
- "Draft a postmortem template for a 502 outage." (Check [05-workbook/templates](../05-workbook/templates/project-writeup-template.md) first.)

## Safe Workflow
1. Describe context + constraints + desired artifact.
2. Ask AI for plan/checklist.
3. Implement manually; paste snippets for review, not for direct execution.
4. Run tests/linters locally. Validate commands line by line.
5. Document what was AI-assisted.

## Pitfalls
- AI sometimes invents non-existent CLI flags. Cross-check official docs.
- Config drift: generated YAML may not align with repo’s formatting. Use formatters (`yamlfmt`, `terraform fmt`).
- Licensing: AI may regurgitate GPL code. Keep prompts high-level to reduce risk.

## Examples of Smart Use
- Use ChatGPT/Copilot to convert manual steps into Ansible tasks.
- Summarize Kubernetes logs into human-readable bullet points.
- Generate monitoring alert descriptions or Slack notification templates.

## Ethical Boundaries
- Don’t ship AI-generated code you don’t understand. Interviewers will ask follow-up questions.
- Avoid using AI to write fake experience stories for resume/LinkedIn.
- Credit open-source maintainers/mentors before AI in shout-outs.
