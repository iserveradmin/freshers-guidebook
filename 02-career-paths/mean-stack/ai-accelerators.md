# AI Accelerators for MEAN Developers

## Outcome (What you will get)
- Safe approach to using AI for Angular/Node/Mongo tasks.
- Prompt samples you can adapt quickly.
- Verification checklist before shipping AI-assisted code.

## Mission (Do this now)
1. Identify two MEAN tasks to accelerate with AI (component scaffolding + API validation) (10 min).
2. Draft prompts referencing project constraints and add to doc (20 min).
3. Generate code/snippets, then manually review + run tests (60 min).
4. Add “AI assistance” note in PR/README and explain validation steps (10 min).
**Stop Condition:** At least one AI-assisted snippet shipped with manual verification + disclosure.

## Output Checklist
- [ ] Prompt bank stored in repo/workbook.
- [ ] Test logs showing manual verification.
- [ ] PR/README note documenting AI usage.

## Proof to Publish
- Share LinkedIn post “AI-assisted Angular component build” with diff screenshot.
- Log prompt + results in tracker for interviews.

## Common Mistakes
- Shipping AI code without checking Angular version compatibility.
- Accepting Mongo queries without understanding indexing.
- Pasting confidential data/designs into AI chats.
- Claiming AI-generated designs as original work.

## Deep Dive

## Use Cases
- Generate TypeScript interfaces or mock data quickly.
- Draft Angular component scaffolding or template snippets.
- Convert Figma design specs into CSS utility classes (verify output).
- Summarize complex bug threads into actionable steps.

## Prompt Templates
- "Given this JSON schema, create a Mongoose model + validation, highlight indexes needed for queries X and Y."
- "Suggest NgRx store structure for a helpdesk app with ticket, comment, user entities."
- "Explain how to optimize Angular bundle size (project uses Angular 17). Provide actionable steps."

## Verification Workflow
1. Ask AI for explanation + code.
2. Compare with official docs (Angular.dev, nodejs.org, Mongo docs).
3. Run tests + lint. Use TypeScript to enforce correctness.
4. Document in repo which sections were AI-assisted.

## Pitfalls
- AI might use deprecated RxJS operators or Angular APIs. Cross-check version compatibility.
- Generated Mongo queries can be inefficient or insecure (NoSQL injection). Review carefully.
- CSS suggestions may ignore accessibility. Test with Lighthouse + screen readers.

## Ethical Boundaries
- Do not submit AI-generated PRs without understanding them; reviewers will ask follow-ups.
- Give credit to real contributors in release notes/social posts before praising AI tools.
- When using AI for content (blogs, LinkedIn), add your own story and metrics to keep it authentic.
