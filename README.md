# AI Coding Agent Skills (Karpathy & Ponytail Inspired)

Most coding agents fail in predictable ways once you use them on real repositories. They burn tokens reading files they do not need, invent library methods from memory, leave duplicate helpers and dead code behind, break unrelated files, and write tests that pass without checking anything real.

These skills are written independently around those developer pain points for Claude Code, Cursor, Antigravity, OpenAI Codex, OpenCode, GitHub Copilot, Windsurf, Cline, and Kiro. Each file is short enough to load without wasting context, while `minimal-senior-engineer` blends ideas from Karpathy's coding observations and Ponytail's minimalism.

## Skills

### Planning & Context Hygiene
- `investigate-and-plan-first`: Read the relevant code before editing anything, keep changes scoped to the ask, and avoid endless self-review loops.
- `stay-out-of-the-dumb-zone`: Search with `rg` or `grep` before opening files, read only the lines you need, skip lockfiles and giant logs, and stop after two failed fix attempts.
- `challenge-unsafe-assumptions`: Warn clearly and oppose flawed requests when an instruction is technically wrong, unsafe, or contradictory, explain why, and propose the safe path before editing.
- `minimal-senior-engineer`: Combines Karpathy coding discipline with Ponytail minimalism so agents ask before guessing, take the simplest working path, keep diffs surgical, and never cut safety or tests.
- `checkpoint-and-fresh-handoff`: Output a 3-line checkpoint before significant edits, follow a numbered todo checklist, and write a 3–4 line `PROGRESS.md` handoff for a fresh thread after 2 failures, 4+ edited files, or scope expansion.

### Code Cleanliness & Dependencies
- `reuse-and-report-dead-code`: Search for existing helpers before writing new ones, avoid dumping everything into one giant file, and report any dead code you spot to the human with file and line numbers.
- `verify-versions-and-dependencies`: Check `requirements.txt`, `package.json`, or `pip show` before writing imports, verify real method signatures, and do not install heavy packages for trivial tasks.
- `clean-naming-and-logging`: Use short descriptive names, shallow readable logic, clear parameter comments, useful step logs without decorative banner lines, and no emojis.

### Debugging & Reliability
- `fast-root-cause-debugging`: Take the shortest path to reproduce and trace the real root cause instead of masking symptoms, then search the codebase for all sibling instances before finishing.
- `fail-loud-never-fake`: Never return dummy data, silent default values, or fake success when an API, database, or config fails; fail loudly with clear errors.
- `safe-git-and-error-handling`: Avoid destructive git or file commands, keep secrets out of code, never swallow exceptions silently, and validate bad inputs early.

### APIs, Scale & Security
- `multi-user-api-design`: Design APIs for concurrent multi-user traffic using atomic updates, idempotency, bounded pagination, timeouts, N+1 prevention, rate limiting, and user/tenant isolation.
- `api-security-and-bot-protection`: Verify JWT signatures/claims, enforce ownership checks, validate Turnstile/reCAPTCHA server-side, validate inputs strictly, set security headers and HTTPS, and return generic client errors.
- `external-api-calls-and-rate-limits`: Set timeouts, bound parallel workers, share rate limiters honoring `429`/`Retry-After`, retry only transient errors with backoff, reuse sessions, and checkpoint batches.

### Verification & Documentation
- `real-tests-and-verification`: Reproduce bugs before fixing them, never weaken assertions or mock the function under test, and run the test suite after the final edit.
- `report-only-observed-facts`: Report only file paths, line numbers, code behavior, and command outputs directly observed in the session, and mark anything inferred or unchecked.
- `proper-code-and-docs`: Document only built behavior, verify commands/flags/env vars against real files, write in plain concrete language, and keep README/API docs in sync.
- `natural-writing-no-ai-slop`: Remove AI buzzwords, significance inflation, filler phrases, decorative dividers, em-dash overuse, emojis, and chatbot artifacts from docs and comments.

## Install and Setup

### Universal Install (`skills.sh`)

```bash
npx skills add Ganesh-Dark/ai-coding-agent-skills
```

### Claude Code (Plugin)

```text
/plugin marketplace add Ganesh-Dark/ai-coding-agent-skills
/plugin install ai-coding-agent-skills@ai-coding-agent-skills
```

Or copy `skills/*` into `.claude/skills/` (project) or `~/.claude/skills/` (global).

### Antigravity, OpenAI Codex, and OpenCode

All three read the `.agents/skills/` standard natively:

- **Project-level:** Copy `skills/*` into `.agents/skills/` (and optionally copy `AGENTS.md` to your project root).
- **Global:** Copy `skills/*` into `~/.agents/skills/`.
- **Plugin Manifests:** This repository also includes `.antigravity-plugin/plugin.json` (Antigravity), `.codex-plugin/plugin.json` (OpenAI Codex), and `.agents/plugins/marketplace.json`.
- **OpenCode:** Copy `skills/*` into `.opencode/skills/` (project) or `~/.config/opencode/skills/` (global), or use `.agents/skills/`.

### Cursor, GitHub Copilot, Windsurf, Cline, and Kiro

- **Cursor:** Copy `.cursor/rules/coding-agent-skills.mdc` into your project's `.cursor/rules/` folder, or copy `skills/*` into `.cursor/skills/`.
- **GitHub Copilot:** Copy `.github/copilot-instructions.md` into your project's `.github/` folder.
- **Windsurf:** Copy `.windsurf/rules/ai-coding-agent-skills.md` into your project's `.windsurf/rules/` folder.
- **Cline:** Copy `.clinerules/ai-coding-agent-skills.md` into your project's `.clinerules/` folder.
- **Kiro:** Copy `.kiro/steering/ai-coding-agent-skills.md` into your project's `.kiro/steering/` folder.

### Shared Setup Across All Tools (Linux / macOS)

If you use both `.agents/skills/` (Antigravity, Codex, OpenCode, Cursor) and Claude Code, symlink them from one place:

```bash
mkdir -p ~/.agents/skills ~/.claude/skills
cp -r skills/* ~/.agents/skills/
for d in ~/.agents/skills/*/; do
  name=$(basename "$d")
  [ -e ~/.claude/skills/"$name" ] || ln -s ~/.agents/skills/"$name" ~/.claude/skills/"$name"
done
```

## Why Skills Alone Are Not Enough

`SKILL.md` files are soft guardrails, not hard enforcement. Above ~100k context, attention degrades and models can anchor on their own recent mistakes instead of earlier rules. To keep agents reliable:

- **One task per thread:** Start a fresh conversation for each new task, or compact early around ~50–60% context instead of waiting until the window is full.
- **Use checkpoints and `PROGRESS.md`:** On multi-step work, pause to verify each step and save a short 3–4 line `PROGRESS.md` before handing off to a new thread.
- **Pair skills with deterministic tools:** Enforce hard rules with linters (`ruff`, `eslint`), type checkers (`mypy`, `tsc`), tests (`pytest`), `git diff`, and tool hooks (scripts never forget at 100k tokens).
- **Never argue in a broken thread:** If the agent ignores rules or fails twice, stop immediately, undo bad edits with `git restore`, and restart cleanly in a new thread.
- **Give small, concrete inputs:** Point to exact file paths, line ranges, and filtered error traces instead of pasting huge logs or whole files.
- **Review `git diff` yourself:** Treat AI edits like a fast junior developer's PR and verify the code before committing.

## Credits

- `minimal-senior-engineer` is a simplified blend of [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (by `multica-ai` / `forrestchang`, based on Andrej Karpathy's observations) and [ponytail](https://github.com/DietrichGebert/ponytail/blob/main/AGENTS.md) (by `DietrichGebert`, "lazy senior dev mode").
