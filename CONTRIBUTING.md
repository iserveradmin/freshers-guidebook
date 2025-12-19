# Contributing to Freshers Guidebook

Thanks for helping students build honest proof-of-work. This repository favors practical, specific improvements over motivational fluff.

## Ways to Contribute
- **Content fixes**: improve clarity, add India-relevant resources, or correct technical guidance.
- **New templates/examples**: add verifiable resume bullets, tickets, or outreach scripts you have actually used.
- **Localization**: mention region-specific job portals or communities along with a one-line description.
- **Proofreading**: catch typos or broken links.

## Ground Rules
1. Do not add claims like “guaranteed job” or “placement in 30 days.” Stay honest.
2. Cite sources or label advice as personal experience if it is not widely accepted.
3. Prefer free/open-source tools. If you must mention a paid product, mark it optional.
4. Screenshots or examples must hide any confidential data.
5. Follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Workflow
1. **Open an issue** describing the change. Link to the exact file and section.
2. **Fork and branch**: `git checkout -b fix/topic-name`.
3. **Write**: keep paragraphs short; use headings, bullets, and checklists so pages stay skimmable.
4. **Verify links**: run `rg "\(.*\)"` or your preferred link checker to ensure relative paths work.
5. **Submit** a PR using [`pr-templates/pull_request_template.md`](01-open-source/pr-templates/pull_request_template.md). Reference the issue and add screenshots if UX-related.
6. **Respond** to review within 7 days. If laptops die or exams hit, leave a comment so maintainers can help.

## Style Guide
- Use plain English. If you introduce jargon, define it.
- Reference Indian communities (e.g., Naukri, Internshala, TuringMinds) where appropriate, but keep advice globally relevant.
- Every learning recommendation should point to an artifact: repo, PR, blog, Loom video, etc.
- Include an “ethical boundaries / what not to do” bullet list whenever you suggest outreach or showcasing tactics.

## Local Testing
For content changes run:
```bash
rg -n "TODO" -g"*.md"
```
to ensure no placeholder text remains. For script contributions, add relevant unit tests.

## License
By contributing you agree to license your work under the [MIT License](LICENSE).
