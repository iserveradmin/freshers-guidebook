# AI Accelerators for DevOps

## Outcome (What you will get)
- Safe workflow for using AI to assist with scripts, YAML, and runbooks.
- Prompt bank ready for daily automation tasks.
- Checklist to document AI usage ethically.

## Mission (Do this now)
1. List three DevOps tasks you’ll automate with AI this week (CI config, Terraform review, postmortem draft) (10 min).
2. Craft prompts referencing constraints and copy them into README or shared doc (20 min).
3. Run generated output in sandbox cluster/repo; annotate what you changed manually (45–60 min).
4. Document AI usage in PR/README and log verification steps (15 min).
**Stop Condition:** At least one AI-assisted artifact shipped with verification + disclosure.

## Output Checklist
- [ ] Prompt bank added to repo/workbook.
- [ ] Annotated diff showing manual fixes.
- [ ] README/PR note describing AI assistance + validation.

## Proof to Publish
- Share LinkedIn post “How I used AI to speed up Terraform script” including before/after diff.
- Add prompt + validation log to tracker.

## Common Mistakes
- Shipping AI-generated YAML without running `kubectl apply --dry-run` or tests.
- Pasting secrets/logs into AI chats.
- Claiming AI output as entirely yours; always disclose.
- Copying licensing text blindly—verify compatibility.

## Deep Dive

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
