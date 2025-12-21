# How to Showcase Open Source Work

## Outcome (What you will get)
- Resume/LinkedIn patterns for referencing PRs with metrics.
- Portfolio section blueprint linking repos, demos, and reviews.
- Examples of strong bullets you can adapt.

## Mission (Do this now)
1. Export list of your past 3 OSS contributions (PR links, issues, reviews) (10 min).
2. Write at least two bullets using formula below including metrics + proof (30 min).
3. Update LinkedIn Featured + Experience entries referencing contributions (30 min).
4. Add “Open Source” section to resume/portfolio pointing to PR numbers (30 min).
**Stop Condition:** Resume + LinkedIn + portfolio each list at least one OSS proof link.

## Output Checklist
- [ ] Updated resume snippet screenshot.
- [ ] LinkedIn Featured card screenshot.
- [ ] Portfolio section with PR numbers.

## Proof to Publish
- Post carousels or text thread “How I show OSS on resume” linking to repo/PR.
- Add artifacts to tracker/resume template for future updates.

## Common Mistakes
- Using vague statements (“Contributed to many repos”).
- Listing contributions without proof/links.
- Claiming maintainer titles without being added to org.
- Forgetting to note context (docs/test vs feature) and metrics.

## Deep Dive

## Resume Section Template
```
Open Source
- Hoppscotch (TypeScript, Nuxt) – Implemented offline request queue, reducing failure retries by 40%. Added Cypress test + Storybook docs. PR #547
- ToolJet (Node, React) – Added GitHub Actions caching and secret scanning, cutting CI time from 12m to 6m. PR #2133
```

### Crafting Strong Bullets
| Element | Example |
| --- | --- |
| Problem | "CI pipeline took 12 minutes" |
| Action | "added matrix builds, cache, secret scanning" |
| Result | "reduced to 6 minutes" |
| Proof Link | `PR #2133`, `https://github.com/tooljet/tooljet/pull/2133` |

Use numbers when possible (even approximate). Mention tests, docs, or metrics improved.

## LinkedIn & Portfolio
- **Featured Section**: add PR links + Loom walkthrough. Example title: `Contributed workflow caching to ToolJet (CI sped up 50%)`.
- **Experience Entry**: if you contributed for several weeks, add a short role: `Community Contributor – Appwrite (Remote)` with bullet(s) referencing issues/PRs.
- **Portfolio Projects Page**: embed GitHub Insights charts, highlight reviewers’ quotes, include command snippets.
- **Blog Posts**: publish deep dives on Hashnode/dev.to with tags (#opensource, #devops). Link from resume.

## GitHub Profile
- Pin the repo + add description like `"PR: Added SMS OTP verification, docs. Reviewed by @maintainer"`.
- Create `FEATURES.md` or `CONTRIBUTIONS.md` summarizing upstream patches.
- Use release badges or GitHub Discussions to explain involvement.

## Sample PR Description Template
See [pr template](pr-templates/pull_request_template.md). Always include:
- Motivation (“prevents form submission errors when phone number shorter than 10 digits”).
- Approach (“refactored validation util + added unit tests”).
- Screenshots/logs.
- Checklist (tests/lint/docs).

## What Not To Do
- Do not list “Maintainer” unless the project added you to the org.
- Avoid vague statements like “Contributed to 50+ repos.” Quality beats quantity.
- Never paste code you did not write in portfolio/resume.
- Stop claiming closed/abandoned PRs as wins. Explain context honestly (“Draft PR, awaiting maintainer feedback”).
