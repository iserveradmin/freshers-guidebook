# Programmer Projects

## Outcome (What you will get)
- 9 project ideas covering services, tooling, data pipelines, and performance.
- Acceptance criteria + proof requirements for each.
- Understanding of what each build signals to employers.

## Mission (Do this now)
1. Pick one systems project and one developer-tooling project for next sprint (10 min).
2. Create tickets with acceptance criteria + metrics you will capture (20 min).
3. Schedule builds on roadmap/tracker with deadlines (10 min).
4. Ship artifact, add tests/docs, and publish measurements (ongoing).
**Stop Condition:** Two project tickets ready with outputs + due dates.

## Output Checklist
- [ ] Issues/tickets referencing acceptance criteria + proof.
- [ ] Tracker entries linking to repo/demo/blog.
- [ ] Performance/impact metrics recorded.

## Proof to Publish
- Add benchmarks, profiling charts, or CLI recordings to README + LinkedIn.
- Share “What it proves” bullet as resume entry referencing repo link.

## Common Mistakes
- Building only CLI toys without tests/docs.
- Skipping error handling/observability.
- Not publishing benchmarks/logs so improvements are unverifiable.

## Deep Dive

| Project | What you will build | Acceptance Criteria | Proof to Publish | What it proves | Est. Time |
| --- | --- | --- | --- | --- | --- |
| Feature Flag Service | REST API to toggle flags per app/env with SDK | CRUD endpoints, auth, audit log, CLI client, Docker deploy | Repo/demo, screenshot of toggling, test results | API design, persistence, testing discipline | 1.5 weeks |
| Background Job Runner | Queue (Redis/Kafka) + workers for emails/reports | Retry strategy, DLQ, metrics dashboard, graceful shutdown | Metrics screenshot, worker log, README runbook | Concurrency, resilience, monitoring | 1.5 weeks |
| Rate Limiter Library | Middleware with token bucket + Redis store | Configurable buckets, stress test report, README integration guide | Benchmark table + code sample, test output | Algorithmic thinking, optimization | 1 week |
| Distributed Cache | Cache layer with replication + TTL + failover | Integration tests, failover demo, instrumentation metrics | Demo video, metrics dashboard, README architecture | Systems knowledge, replication | 2 weeks |
| CLI Productivity Tool | Cross-platform CLI automating workflow (Go/Rust/Python) | Package/release artifacts, help docs, tests, versioning | Release assets screenshot, README snippet, sample usage GIF | Developer empathy, packaging | 1 week |
| Data Pipeline | Ingest CSV/JSON to DB + analytics API | Scheduler, transformation logic, unit/integration tests, dashboards | Dashboard screenshot, sample query output, test logs | Data engineering basics, API design | 1.5 weeks |
| Code Search Web App | Index Git repos and expose search API + UI | Delta updates, query examples, hosted demo, rate limiting | Demo link, GIF of search, architecture note | Search, indexing, UI integration | 2 weeks |
| Plugin/SDK Contribution | Build SDK for public API (Razorpay/GitHub) | Published package (npm/pip/crates), docs, versioning | Package page screenshot, docs link, sample usage | Developer tools, distribution | 1 week |
| Performance Tracker | Profiling suite comparing algorithms or libraries | Benchmark harness, charts, write-up of findings, CI job | Chart image, blog link, CI output screenshot | Performance analysis, storytelling | 1 week |
