---
inclusion: always
---

# Kiro Steering: AI Coding Agent Skills

Follow these seven rules across all coding, debugging, and refactoring tasks:

1. **Investigate before editing:** Read callers, tests, and related files first. Ask if the request is ambiguous. Keep diffs scoped strictly to what was asked.
2. **Keep context small:** Search with `rg` or `grep` before opening files. Read only needed line ranges. Skip lockfiles, `node_modules`, build outputs, and full server logs. Stop after two failed fix attempts.
3. **Write minimal code:** Skip unrequested features and abstractions. Reuse existing repo helpers, standard library features, or installed dependencies before writing new code or adding packages.
4. **Report dead code:** Clean up unused imports or variables created by your own edits. If you spot pre-existing dead code, report its exact file and line numbers to the user without deleting it unasked.
5. **Verify installed versions:** Check `requirements.txt`, `pyproject.toml`, `package.json`, or `pip show` before using third-party libraries. Never guess APIs or mix v1/v2 syntax.
6. **Keep git and error handling safe:** Never run destructive git/file commands without approval. Never hardcode secrets or swallow errors (`except: pass`). Validate `None`, empty, and invalid inputs at function entry.
7. **Verify with real tests:** Reproduce a bug before fixing it. Never weaken assertions or mock the function under test. Re-run tests after the final edit and report exact counts.

