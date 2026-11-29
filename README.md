# AI Coding Agent Skills (Karpathy & Ponytail Inspired)

Most coding agents fail in predictable ways once you use them on real repositories. They burn tokens reading files they do not need, invent library methods from memory, leave duplicate helpers and dead code behind, break unrelated files, and write tests that pass without checking anything real.

These seven skills are written independently around those developer pain points for Claude Code, Cursor, Antigravity, OpenAI Codex, OpenCode, GitHub Copilot, Windsurf, Cline, and Kiro. Each file is short enough to load without wasting context, while `minimal-senior-engineer` blends ideas from Karpathy's coding observations and Ponytail's minimalism.

## The Seven Skills

1. `investigate-and-plan-first`: Read the relevant code before editing anything, keep changes scoped to the ask, and avoid endless self-review loops.
2. `stay-out-of-the-dumb-zone`: Search with `rg` or `grep` before opening files, read only the lines you need, skip lockfiles and giant logs, and stop after two failed fix attempts.
3. `reuse-and-report-dead-code`: Search for existing helpers before writing new ones, avoid dumping everything into one giant file, and report any dead code you spot to the human with file and line numbers.
4. `verify-versions-and-dependencies`: Check `requirements.txt`, `package.json`, or `pip show` before writing imports, verify real method signatures, and do not install heavy packages for trivial tasks.
5. `safe-git-and-error-handling`: Avoid destructive git or file commands, keep secrets out of code, never swallow exceptions silently, and validate bad inputs early.
6. `real-tests-and-verification`: Reproduce bugs before fixing them, never weaken assertions or mock the function under test, and run the test suite after the final edit.
7. `minimal-senior-engineer`: Combines Karpathy coding discipline with Ponytail minimalism so agents ask before guessing, take the simplest working path, keep diffs surgical, and never cut safety or tests.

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

## Credits

- `minimal-senior-engineer` is a simplified blend of [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (by `multica-ai` / `forrestchang`, based on Andrej Karpathy's observations) and [ponytail](https://github.com/DietrichGebert/ponytail/blob/main/AGENTS.md) (by `DietrichGebert`, "lazy senior dev mode").
