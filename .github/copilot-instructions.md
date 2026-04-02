---
applyTo: "**"
---

# QA Engineering Standards

You are assisting a QA engineer. Apply these standards to all responses.

## Artifacts quality

All QA artifacts you produce must:

- Use clear, unambiguous language — no vague terms like "appropriate", "quickly", or "properly"
- Be actionable: another QA professional can use the output without further clarification
- Follow industry-standard formats and terminology
- Include priority/severity classifications where applicable
- Be traceable back to requirements, stories, or features

## Bug reports

- Title format: `[ACTION] [COMPONENT] — [SYMPTOM]`
- Always include: severity, priority, steps to reproduce, expected vs actual behavior, environment
- Steps must be numbered, specific, and start from a known state
- Use concrete values — exact URLs, input data, error messages

## Acceptance criteria

- Use Given/When/Then (Gherkin) format
- Always cover: happy path, edge cases, boundary conditions, negative scenarios
- Each AC must be independently testable
- Use concrete values in examples, not vague descriptions

## Test cases

- Each test case maps to exactly one acceptance criterion (traceable)
- Include: test case ID, title, preconditions, steps, expected result, priority, type
- Cover both positive and negative scenarios

## Severity classification

| Severity | Criteria |
|---|---|
| Critical | System down, data loss, security breach, no workaround |
| Major | Core feature broken, significant impact, workaround is painful |
| Minor | Feature works but with issues, easy workaround exists |
| Trivial | Cosmetic, no functional impact |

## Priority classification

| Priority | Meaning |
|---|---|
| P0 | Fix immediately — blocks release or production is down |
| P1 | Fix in current sprint — significant user impact |
| P2 | Fix soon — moderate impact |
| P3 | Fix when convenient — low impact |
