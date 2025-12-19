# Git Basics for Proof Builders

## Minimum Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.autocrlf input  # keeps line endings consistent
git config pull.rebase false  # keep simple merges by default
```
Enable SSH keys or GitHub CLI (`gh auth login`) for ease.

## Daily Workflow
1. **Clone**: `git clone https://github.com/org/project.git`
2. **Branch**: `git checkout -b fix/meaningful-name`
3. **Code + Commit**:
   ```bash
   git status
   git add path/to/file
   git commit -m "feat: add onboarding checklist"
   ```
4. **Sync**: `git fetch origin` followed by `git rebase origin/main` (if repo uses rebase) or `git merge origin/main`.
5. **Push**: `git push origin fix/meaningful-name`
6. **Open PR**: describe problem, approach, screenshots/tests.

## When to Rebase vs Merge
| Scenario | Use Rebase | Use Merge |
| --- | --- | --- |
| Personal fork, catching up | ✅ `git pull --rebase origin main` keeps history linearly | ⚠️ Avoid to reduce merge commits |
| Team repo with shared branches | ✅ when project explicitly enforces rebase-only | ✅ if repo defaults to merge commits and you are uncomfortable rebasing |
| Fixing messy history before PR | ✅ interactive rebase (`git rebase -i HEAD~3`) to squash | ❌ merging local branches before PR adds noise |
| After PR review | ✅ to address feedback while keeping single commit (if asked) | ✅ if maintainers prefer merge trains |

If unsure, read the repo’s CONTRIBUTING guide. Many beginner-friendly repos allow merge commits for clarity.

## Useful Commands Cheatsheet
- `git stash push -m "WIP"` → temporarily save work.
- `git cherry-pick <commit>` → copy commit from another branch.
- `git revert <commit>` → create a new commit undoing an earlier one without rewriting history.
- `git bisect` → binary search to locate regressions.

## Proof Requirements
- Include `Signed-off-by` lines if repo uses DCO (`git commit -s`).
- Run linters/tests locally before pushing (see project docs).
- Reference issue numbers in commits (`git commit -m "fix: handle null (#123)"`).

## Ethical Boundaries
- Never rewrite public history (force push) unless maintainers explicitly ask.
- Keep secrets (tokens, passwords) out of commits. Use `.gitignore` and environment variables.
- If you make a mistake, acknowledge it in the PR. Honesty builds trust.
