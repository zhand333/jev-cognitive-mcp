# AGENTS.md — jev-cognitive-mcp

## Non-Negotiable Invariants
- **Deterministic Layer-0 First**: Any rule expressible deterministically (regex, AST, allowlist, schema validation) belongs in Layer 0 (`jev_kit/guard.py::local_reflex_screen` or `jev_kit/core.py::_validate_*` / `validate_typed_answers`), never left to prompt luck.
- **Fail-Closed / No Silent Fallbacks**: Never convert network timeouts, missing confidence, absent bridge runtimes, or malformed responses into `ALLOW` or `PASS`. Always raise `JevIntegrationError` with accurate `billing_uncertain` metadata.
- **Zero Credential Egress**: All external-facing tool paths must pass through the pre-egress secret chokepoint (`contains_sensitive_credential`) and have unit tests verifying rejection before transport invocation.
- **Zero Runtime Dependencies**: Keep `jev_kit` pure Python stdlib (`dependencies = []`); dev-only tools stay under `[project.optional-dependencies].dev`.

## Shift Left (Error Prevention)
Whenever a user corrects a mistake, requests rework, or you discover a bug, regression, or test failure:
1. Fix the issue and pinpoint the root cause.
2. Establish the minimal proportional guardrail (avoid over-engineering):
   - **First**: Enforce via types, enums (`GuardAction`, `ConfidenceLevel`), strict validators, or fail-closed boundaries.
   - **Second**: Add a Layer-0 rule, JSONL replay benchmark case (`run_layer0_benchmark`), or regression test in `tests/test_jev_kit.py`.
   - **Third**: Only add a concise rule to `AGENTS.md` when mechanical enforcement is impossible.
3. Run the verification suite below and confirm it passes before concluding (if a `shift-left` skill is available, follow its checklist).

## Verification Commands
```bash
python3 -m unittest discover -s tests -v
# If dev extras (`pip install -e ".[dev]"`) are installed:
pytest -v
```
