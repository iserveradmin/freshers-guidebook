# AI Accelerators for Programmers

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
