# How to Showcase Open Source Work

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
