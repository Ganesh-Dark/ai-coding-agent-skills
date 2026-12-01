---
inclusion: always
---

# Kiro Steering: AI Coding Agent Skills

Follow these rules across all coding, debugging, and refactoring tasks:

1. **Investigate before editing:** Read callers, tests, and related files first. Ask if the request is ambiguous. Keep diffs scoped strictly to what was asked.
2. **Keep context small:** Search with `rg` or `grep` before opening files. Read only needed line ranges. Skip lockfiles, `node_modules`, build outputs, and full server logs. Stop after two failed fix attempts.
3. **Write minimal code:** Skip unrequested features and abstractions. Reuse existing repo helpers, standard library features, or installed dependencies before writing new code or adding packages.
4. **Report dead code:** Clean up unused imports or variables created by your own edits. If you spot pre-existing dead code, report its exact file and line numbers to the user without deleting it unasked.
5. **Verify installed versions:** Check `requirements.txt`, `pyproject.toml`, `package.json`, or `pip show` before using third-party libraries. Never guess APIs or mix v1/v2 syntax.
6. **Keep git and error handling safe:** Never run destructive git/file commands without approval. Never hardcode secrets or swallow errors (`except: pass`). Validate `None`, empty, and invalid inputs at function entry.
7. **Verify with real tests:** Reproduce a bug before fixing it. Never weaken assertions or mock the function under test. Re-run tests after the final edit and report exact counts.
8. **Document properly:** Preserve unrelated comments, document functions and parameters clearly, update stale comments, and keep README/API docs in sync with behavior changes.
9. **Report only observed facts:** State only file paths, line numbers, code behavior, and command results directly observed in this session; mark anything inferred or unchecked.
10. **Debug root cause and all copies:** Reproduce and trace the shortest path to the real root cause instead of masking symptoms, then search the repo for all sibling instances before finishing.
11. **Fail loud, never fake:** Never insert dummy data, silent config defaults, or fake `200 OK` returns when an API, database, or config fails; surface the real error.
12. **Design APIs for multi-user traffic:** Use atomic updates/idempotency for concurrent writes, bound queries with pagination and timeouts, avoid N+1 loops, and enforce rate limits and user/tenant isolation.
13. **Protect APIs, auth, and bots:** Verify JWT signatures/claims (`verify`, not `decode`), enforce resource ownership checks, validate Turnstile/reCAPTCHA server-side, and never weaken CORS, CSRF, or TLS.
14. **Challenge unsafe assumptions:** Warn clearly when a request is technically wrong, unsafe, or contradictory; explain why and propose the safe approach before editing.
15. **Keep naming and logging clean:** Use short descriptive names, shallow readable logic, clear parameter comments, and useful step logs without decorative banner lines.
16. **Write naturally without AI slop:** Strip AI buzzwords, inflation, filler phrases, decorative comment dividers, em-dash overuse, and chatbot artifacts from docs and comments.
17. **Call external APIs safely:** Set timeouts, bound parallel workers with shared rate limiting (`429`/`Retry-After`), retry only transient errors with backoff, reuse connections, and checkpoint large batches.
18. **Checkpoint and hand off cleanly:** Before significant edits, output a 3-line check (`Read relevant code/files?`, `Clarified scope with user?`, `Change limited to ask only?`) and stop if any is `No`; use a todo checklist and write a 3–4 line `PROGRESS.md` for a fresh thread after 2 failures, 4+ files, or scope expansion.

