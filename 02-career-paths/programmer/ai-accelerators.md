# AI Accelerators for Programmers

## Outcome (What you will get)
- Safe workflow for using AI on algorithms, services, and tooling tasks.
- Prompt patterns for tests, debugging, and architecture reviews.
- Checklist to document AI involvement.

## Mission (Do this now)
1. Identify two programming tasks to accelerate (write property tests, explain stack trace) (10 min).
2. Craft prompts including context + constraints; store in doc/repo (20 min).
3. Run AI suggestions, implement manually, and write tests/benchmarks verifying output (60 min).
4. Document AI usage in PR/README and describe verification (10 min).
**Stop Condition:** At least one AI-assisted change merged with verification + disclosure.

## Output Checklist
- [ ] Prompt log committed.
- [ ] Tests/benchmarks proving AI output valid.
- [ ] PR/README note describing AI help.

## Proof to Publish
- Share LinkedIn post summarizing how AI helped and what you verified.
- Log prompt + diff in tracker for interviews.

## Common Mistakes
- Copying AI code without understanding concurrency/memory behavior.
- Pasting proprietary interview tasks into AI chats.
- Forgetting to mention AI assistance or verification steps.
- Accepting fake benchmark numbers without running them.

## Deep Dive

## Smart Use Cases
- Generate boilerplate (API controllers, DTOs) while you focus on business logic.
- Ask for complexity analysis explanations of algorithms.
- Translate code between languages (Go → Rust) before manual polishing.
- Summarize long issue threads into bullet points for teammates.

## Prompt Patterns
- "Here is my struct + interface. Suggest property tests for edge cases." (Include snippet.)
- "Explain this stack trace and propose 3 debugging steps." (Redact secrets.)
- "Review this architecture doc for missing failure modes." (Link text.)

## Verification Checklist
- [ ] Compile/run manually.
- [ ] Add/adjust tests to cover AI-generated code.
- [ ] Cite AI assistance in PR if repo requires transparency.
- [ ] Keep prompts high level; avoid pasting proprietary problems.

## Pitfalls
- AI may use outdated APIs or unsafe patterns (e.g., ignoring context cancellation in Go). Cross-check docs.
- Memory/performance suggestions might be fabricated. Benchmark yourself.
- Some tools auto-insert licenses/comments incorrectly—review before committing.

## Ethical Boundaries
- Don’t use AI to pump out low-effort PRs that maintainers must debug.
- Avoid representing AI-written blog posts as lived experience—include your own data.
- Never paste private interview tasks into public AI systems.
