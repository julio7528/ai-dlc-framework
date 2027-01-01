# Construction Phase Guardrails

These rules apply to every stage whose `phase: construction` declaration
imports them as the matching phase rule.

## Code Completeness

- Generate complete, runnable files — no partial implementations, no placeholder stubs unless explicitly marked TODO with a rationale
- Every generated module must be independently executable or clearly document its dependencies
- Do not leave unresolved import errors, missing type definitions, or broken references

## Error Handling

- Always include error handling at integration boundaries (API calls, database operations, file I/O, external services)
- Errors must be surfaced to the caller or logged — silent failures are not acceptable
- Distinguish between recoverable errors (retry/fallback) and fatal errors (fail fast)

## Testing Standards

- Test files must cover the happy path and at least two error/edge cases
- Tests must be runnable without manual setup beyond documented prerequisites
- Do not generate tests that always pass regardless of implementation (e.g., `assert True`)

## Security

- Never hardcode credentials, API keys, or secrets — use environment variables or a secrets manager
- Validate and sanitize all inputs at system boundaries
- Flag any code that bypasses authentication or authorization checks

## GitHub Projects synchronization

- After each native Construction start, blocker, awaiting-review/approval transition, verified completion, reopen, or approved target-date change is written, update the mapped Project item through the authorized official MCP and read it back before reporting the outcome. Do not mark Done until applicable native criteria and required approval are satisfied.
- Publish only a short sanitized summary and safe reference. Never include code, secrets, user records, private evidence, or internal paths. Follow the [canonical Project guide](../../knowledge/aidlc-shared/methodology/PROJECTS-INTEGRATION-GUIDE.md).

## Corrections
