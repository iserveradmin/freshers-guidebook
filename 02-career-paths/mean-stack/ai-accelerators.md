# AI Accelerators for MEAN Developers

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
