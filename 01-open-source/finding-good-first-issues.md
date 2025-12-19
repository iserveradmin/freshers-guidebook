# Finding Good First Issues

## Outcome (What you will get)
- Repeatable method to filter repos and avoid dead projects.
- Issue evaluation checklist ready to reuse each time you contribute.
- Awareness of India-friendly communities where you can ask clarifying questions.

## Mission (Do this now)
1. Define learning goal + target stack; write in tracker (5 min).
2. Use GitHub search + curated lists to shortlist 5 issues; record activity data per table below (30–40 min).
3. Comment on one issue with plan/timeline and wait for maintainer acknowledgement (15 min).
4. If repo looks dead, document why and pick next; share notes in tracker (10 min).
**Stop Condition:** At least one active issue claimed with plan + ETA recorded.

## Output Checklist
- [ ] Repo/issue evaluation table (activity, response time, license).
- [ ] Issue comment screenshot.
- [ ] Tracker entry linking to claimed issue and next steps.

## Proof to Publish
- Share LinkedIn/Twitter mini-thread summarizing evaluation criteria + issue you picked.
- Upload table screenshot to tracker for accountability.

## Common Mistakes
- Relying on “good first issue” label without checking activity.
- Claiming issues you cannot run/test locally.
- Ghosting maintainers after getting assigned.
- DM’ing maintainers repeatedly when issue already has instructions.

## Deep Dive

## Step 1: Define Your Learning Goal
- Match issues to your roadmap (DevOps automation, MEAN UI bug, CLI tests). Random repos = random results.
- Read [career path projects](../02-career-paths/devops/projects.md) and choose issues that prove the same skills.

## Step 2: Evaluate Repo Health
| Signal | What to Look For |
| --- | --- |
| Commit activity | Recent commits within last 30 days. |
| Issue response time | Maintainers replying or labeling issues within a week. |
| Releases/Tags | Active versioning indicates production use. |
| CONTRIBUTING.md | Clear instructions → better review process. |
| License | Permissive license (MIT, Apache) for easier reuse. |

Use `https://ossinsight.io`, GitHub topic filters (`label:"good first issue" language:TypeScript state:open`), or curated lists like [Up For Grabs](https://up-for-grabs.net/).

## Step 3: Filter Issues
1. Search: `is:issue is:open label:"good first issue" org:open-sauced`.
2. Read the entire thread. Note reproduction steps, dependencies, and blocked labels.
3. Check for existing PRs referencing the issue (`linked pull requests` panel).
4. Comment with a plan: “I’d like to tackle this by adding validation in X and updating test Y. ETA 3 days.”

## Step 4: Assess Fit
- Size: should be doable within 2–4 focused sessions.
- Dependencies: if you need paid APIs or specific hardware, skip it.
- Alignment: does the issue map to your resume bullet? Example – `Add GitHub Actions workflow for lint/test` → perfect for DevOps track.

## Example Checklist Before Claiming
- [ ] Repo active? (last commit < 30 days)
- [ ] Open issue with clear acceptance criteria
- [ ] CONTRIBUTING + CODE_OF_CONDUCT read
- [ ] You can run the project locally or via Codespaces
- [ ] You can explain how you’ll test the fix

## Additional Sources (India-Friendly)
- **FOSS United**: Indian FOSS ecosystem with maintainers on Telegram/Matrix groups.
- **TinkerHub, Script Foundation, GirlScript** communities run issue bounties during hackathons.
- **Mozilla, CNCF, Hasura, Appsmith, ToolJet, Hoppscotch** maintain active `good first issue` labels.
- **LocalGov/FOSS India** initiatives: contribute to civic-tech tools (check DataMeet, CivicDataLab).

## Ethical Boundaries
- Avoid low-effort PRs (typo fixes) just to farm contributions. Pick meaningful work after 1–2 warm-up tasks.
- If you claim an issue and cannot complete it, update the thread and unassign yourself.
- Respect repo-specific etiquette (no DMing maintainers unless they invite it).
