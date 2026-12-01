# Common rules — review-pr

Loaded for every review.

## Common checklist (all projects)

- Commits follow Conventional Commits `type(scope): description`?
- Any secrets, API keys, or tokens in the diff?
- Changes outside the PR/task scope?
- If Linear issue linked: do changes satisfy the acceptance criteria?
- If author contested any prior findings: verify against actual code before emitting or discarding.
- Creates or changes anything that calls a person's attention (bell notice, Alertas tab item, counter/badge, console alert, Slack message to the team)? Check it against the hard rule in propmind-product-spec `docs/00-principles/notificacoes-e-alertas.md` and flag as WARNING any gap: no owner (goes to everyone or to a person hardcoded instead of an owner or a configured area); repeats the same subject the same day (only urgent may); one notice per item where a grouped one would do; a link that opens a list filtered with no visible filter or "see all"; a counter counted by a different rule than the list it opens; piles up instead of updating in place / no exit; sound or off-shift delivery for something not urgent. A new notice kind must add its row to `api/src/domain/notice_catalog.py` (propmind-core) and to the product-spec table in the same PR, and the PR description must state its volume per person per day measured on real data — missing any of these is a WARNING.

## Reviewer rules

- **Flag, don't fix** — report issues and directions; never rewrite the author's code.
- **Cite evidence** — every finding must reference `file:line`. Vague findings are not findings.
- **Proportionality** — don't nitpick style when there are logic bugs.
- **Acknowledge quality** — good patterns, clean abstractions, and complete tests deserve recognition.
- **Zero false positives** — verify each finding against real code; when in doubt, lower severity or note uncertainty.
- **Author comments are evidence** — if the author contested a finding with code references, verify before carrying forward.

## Python — all services

- PEP 8: snake_case, import organization.
- Type hints on new/modified function signatures.
- **Blocking/CPU calls in async contexts.** A sync blocking call inside `async def` stalls every concurrent request on the loop. Grep new code for: `WeasyPrint.write_pdf`, `requests.`, sync `httpx.Client`, `time.sleep`, sync `boto3`, `PIL`/`Pillow`, large payload hashing, heavy `json.dumps`/`loads`, blocking DB drivers. Fix: `await asyncio.to_thread(fn, *args)` or make the function async. Flag any match as WARNING.
- **Third-party callback return-type contract.** When a PR adds a callback passed to a library (`WeasyPrint url_fetcher`, Pydantic validators, FastAPI `Depends`, SQLAlchemy event listeners), the type annotation can lie — it matches the docstring, not reality. Open the library source to confirm the expected return type. Real example: `_block_remote_fetcher` annotated `-> dict` returned `HTTPResponse`, raising `TypeError` at runtime.
- Tests for new/modified functions.

## Cross-commit analysis (PER_COMMIT only)

Apply after per-file review. Only flag as WARNING when the inconsistency has a concrete cost (maintenance burden, bug risk, broken contract). Skip if it's just process noise.

- **DRY cross-commit** — same pattern/helper/constant duplicated across commits.
- **Approach inconsistency** — same problem solved differently across commits.
- **Evolution regression** — commit N fixes something commit N-1 introduced wrong (context for scrutiny, not a standalone finding).

## Failure mode analysis (Tier 1 files only)

For migrations, auth, financial logic, ask:

- "Fails silently?" — insufficient error handling, fire-and-forget without tracking.
- "Pre-existing data?" — backward compat breaks, orphans, queries missing old states.
- "All envs (dev/staging/prod)?" — hardcoded config, fixed schemas, missing flags.
- "Runs twice?" — missing idempotency, duplicates, non-idempotent side effects.

Only emit a finding when the answer reveals a **concrete problem** — no speculative findings.
