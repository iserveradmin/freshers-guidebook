# First Pull Request Guide

## Outcome (What you will get)
- Step-by-step checklist from fork to merge request.
- Template-ready PR description with tests, screenshots, issue links.
- Confidence responding to reviews and updating commits.

## Mission (Do this now)
1. Fork repo + sync branch per guide; record commands (20 min).
2. Draft issue comment with plan + timeline before coding (10 min).
3. Implement change + run tests; capture outputs (2–4 hrs).
4. Fill PR template fully (summary, tests, screenshots, linked issues) (20 min).
5. After review, summarize changes + push updates (variable).
**Stop Condition:** PR opened with complete template + evidence, review responses logged.

## Output Checklist
- [ ] Issue comment + PR link.
- [ ] Test/CI logs stored (screenshot/text).
- [ ] Screenshots/gifs for UI changes.
- [ ] Follow-up comment summarizing review updates.

## Proof to Publish
- Post PR link + learning thread on LinkedIn (include review shout-outs).
- Add PR link + tests evidence to tracker/resume bullet.

## Common Mistakes
- Skipping templates or leaving checkboxes unchecked.
- Pushing without tests/linters.
- Resubmitting huge PRs instead of scoped fixes.
- Ignoring reviewer questions or going silent.

## Deep Dive

## Before You Start
- Fork or branch from `main` (or `develop` if repo states).
- Create an issue/comment to confirm scope.
- Run the project locally; note setup steps for your PR description.

## Step-by-Step
1. **Sync**: `git fetch upstream && git checkout main && git pull upstream main`.
2. **Branch**: `git checkout -b fix/improve-form-validation`.
3. **Implement**: follow repo coding standards (linting, tests).
4. **Test**: run relevant test suites (`npm test`, `pytest`, `go test ./...`).
5. **Commit**: `git commit -m "fix: validate phone number length"`.
6. **Push**: `git push origin fix/improve-form-validation`.
7. **Open PR**: use the template provided by repo (see [pr templates](pr-templates/)).
8. **Link Issue**: include `Fixes #123` or `Closes #123` in description for automatic linkage.

## Writing a Great PR Description
```markdown
## Summary
- enforce 10-digit validation on contact form
- show friendly error message near input

## Testing
- [x] npm test
- [x] manual check on Chrome + Firefox

## Screenshots
| Before | After |
| --- | --- |
| ![before](link) | ![after](link) |

## Notes
- Optional: will follow up with Hindi translation in #456
```

## Attach Evidence
- **Screenshots/GIFs**: highlight visual/UI changes.
- **Logs**: share relevant CLI output for infra changes.
- **Benchmark tables**: when improving performance.
- **Docs**: link to architectural decision records if created.

## Handling Reviews
- Thank reviewers, summarize what you changed, push updates.
- Use `git commit --amend` or additional commits based on project preference.
- Mark conversations "Resolved" only when addressed.

## Common Mistakes to Avoid
- Huge PRs (>400 lines) with mixed concerns. Split into smaller pieces.
- Missing tests or docs updates.
- Reformatting entire files unintentionally—set up `.editorconfig` if repo provides it.

## Ethical Boundaries
- Do not plagiarize solutions from other PRs without attribution.
- Mention if AI helped draft code, and verify manually.
- If you copied code from blogs or StackOverflow, include license-compatible attribution in comments/README.
