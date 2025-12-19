# Code Review Survival Guide

## Before Requesting Review
- Run lint/tests locally, attach output in PR.
- Self-review: comment on tricky sections, describe trade-offs.
- Add docs/changelog entries if required.

## Responding to Feedback
1. **Acknowledge**: “Thanks! Will update validation and add test covering X.”
2. **Clarify**: ask questions if feedback is unclear. Restate your understanding.
3. **Decide**: if you disagree, explain data/evidence calmly; propose experiments.
4. **Update**: push new commits, tag reviewer with summary.
5. **Document**: note learnings in README or blog to demonstrate growth.

## Etiquette
- Assume positive intent. Most maintainers are volunteers.
- Keep responses async-friendly: numbered lists, direct links to code, mention timezone if delays.
- If you need more time, comment: “University exams this week, will resume on Friday.”
- Accept that your PR might be closed. Ask for feedback, pick another issue, keep contributing.

## Turning Reviews into Proof
- Capture reviewer quotes (with permission) to mention in resume/LinkedIn: “Maintainer said: ‘Appreciate the thorough tests.’”
- Write mini retro: what you changed, what you learned, how you’ll approach future PRs.
- Reference review threads when explaining collaboration skills during interviews.

## Handling Tough Feedback
| Situation | Response Strategy |
| --- | --- |
| Style disagreement | Ask for style guide/formatter. Request clearer preference for future PRs. |
| Large refactor requested | Break into steps; ask if incremental PRs are acceptable. |
| Silent reviewers | Ping politely after 3–4 business days. Tag maintainers mentioned in CONTRIBUTING. |
| PR rejected | Thank them, note reason, and suggest documentation update to prevent future confusion. |

## Ethical Boundaries
- No pressure tactics ("pls merge urgent").
- Don’t DM maintainers unless they invited it.
- Never share private review comments publicly without consent.
