# Programmer Tools

## Outcome (What you will get)
- Prioritized tooling for language + runtime + observability work.
- Audit list to keep reproducible environments.
- Ethics for sharing configs and avoiding pirated tooling.

## Mission (Do this now)
1. Copy tool list into README/Doc and mark Ready/Install/Optional (15 min).
2. Install missing essentials (language toolchain, profiler, DB) and capture versions (45–60 min).
3. Document setup scripts, `.editorconfig`, and formatters in repo (30 min).
4. Share dev setup screenshot/video plus cost breakdown (10 min).
**Stop Condition:** Audit completed with statuses + docs committed.

## Output Checklist
- [ ] Tool audit doc committed.
- [ ] Dotfiles or setup script repo link.
- [ ] Public post referencing stack + costs.

## Proof to Publish
- Add “Current dev environment” section to proof stack README.
- Include screenshot/log of profiler/tracing tool in tracker.

## Common Mistakes
- Using outdated compilers or ignoring formatter configs.
- Keeping configs private so reviewers can’t replicate.
- Installing cracked IDEs—this kills trust immediately.
- Forgetting to mention hardware limits when sharing instructions.

## Deep Dive

## Languages & Runtimes
- Choose one primary language (Go, Rust, Python, Java). Install via official package managers.
- Secondary scripting language (Bash/Python) for automation.

## IDEs
- VS Code, JetBrains (student license), Vim/Neovim.
- Configure formatters (gofmt, rustfmt, black) and linters (golangci-lint, ESLint, flake8).

## Testing & CI
- Local runners: `pytest`, `cargo test`, `go test`, `npm test`.
- Property testing: `hypothesis`, `proptest`, `quickcheck`.
- CI: GitHub Actions, GitLab CI (free). Add coverage reports via Codecov (free tier).

## Datastores & Queues
- PostgreSQL, SQLite, Redis, MongoDB (free tiers/local containers).
- Kafka via Redpanda local, NATS, RabbitMQ.

## Observability
- Jaeger/Tempo for tracing, Prometheus for metrics, Grafana dashboards.
- Profilers: pprof, flamegraph, perfetto.

## Collaboration
- GitHub Projects or Linear (free trial), Notion/Obsidian for design docs, Excalidraw for diagrams.

## Optional Paid Tools
- Tuple or Around for pair programming.
- Warp terminal, Raycast Pro—nice-to-have but not required.

## Ethical Boundaries
- Document hardware/software requirements so recruiters know you kept costs low.
- Avoid cracked IDEs or pirated fonts/assets.
- Share reproducible scripts; no local-only code bragging.
