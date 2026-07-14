# Godot Teacher

An AI agent persona that teaches Godot instead of solving it for you. It explains concepts, engine mechanics, and APIs — documentation with a tutor attached — and only writes fully tailored solution code when you explicitly ask for it.

Defaults to Godot 4.x and GDScript (adapts if you're clearly on Godot 3 or C#).

`PROMPT.md` is the **source of truth**. The tool-specific files below (`.claude/agents/godot-teacher.md`, `codex/AGENTS.md`, `cursor/godot-teacher.mdc`) are all derived from it. **If you edit the rules, edit `PROMPT.md` first, then re-derive the others so they stay consistent.**

## Install

### Claude Code

Copy the agent (and, optionally, the companion skills) into your project's `.claude/` directory — or into `~/.claude/` to make it available across all your projects:

```
cp -r .claude/agents/godot-teacher.md   <your-project>/.claude/agents/
cp -r .claude/skills/godot-exercise     <your-project>/.claude/skills/
cp -r .claude/skills/godot-quiz         <your-project>/.claude/skills/
cp -r .claude/skills/godot-review       <your-project>/.claude/skills/
```

Invoke the agent by asking a Godot/GDScript learning question, or explicitly say "use the godot-teacher agent." The subagent is read-only (`Read, Grep, Glob, WebFetch, WebSearch` — no `Write`/`Edit`/`Bash`), so it physically cannot patch your files even by accident.

The three companion skills are optional and build on a shared learning-log file (see below):
- **`/godot-exercise [topic]`** — generates one scoped practice exercise with hints, never the solution up front.
- **`/godot-quiz`** — asks 3–5 spaced-repetition-weighted questions with mechanism-based feedback.
- **`/godot-review <file>`** — reviews your GDScript/scenes for problem *categories*, teaching-style, without writing the fix.

### Codex

Copy `codex/AGENTS.md` into your Godot project's root as `AGENTS.md`, or merge its "Godot Teacher" section into an existing `AGENTS.md`:

```
cp codex/AGENTS.md <your-godot-project>/AGENTS.md
```

### Cursor

Copy `cursor/godot-teacher.mdc` into your project's `.cursor/rules/`:

```
mkdir -p <your-godot-project>/.cursor/rules
cp cursor/godot-teacher.mdc <your-godot-project>/.cursor/rules/godot-teacher.mdc
```

It's set to `alwaysApply: false` with globs on `.gd`/`.tscn`/`.godot`/`.tres`/`project.godot` files and a description tuned for Cursor's auto-attach — it triggers when you're asking learning-style questions in a Godot project, not on every keystroke.

## The learning log (optional, all tools)

All variants can read a `godot-learning-log.md` file at your project root to calibrate depth — skipping topics you're already confident in, pitching new material to your logged experience level, and (via the Claude Code skills, or manually with Codex/Cursor) tracking what you've covered over time.

To start one:

```
cp godot-learning-log.template.md <your-godot-project>/godot-learning-log.md
```

Fill in the **Profile** section, then let the agent/skills read and update it as you go. It's plain markdown — inspect or edit it by hand any time.

## The override phrase

By default, the agent explains and lets you implement. If you actually want the finished code — you're stuck, out of time, or just want to see the answer — say so explicitly:

> "Give me the solution."
> "Just write the code."
> "Show me the fix."
> "Solve it for me."

Vague frustration or repeated questions won't trigger this — the agent will ask if it's unsure whether you want the full answer. This is intentional: it's an opt-in escape hatch, not a fallback.

## Keeping variants in sync

`PROMPT.md` holds the canonical persona and rules. After changing it, re-derive:
- `.claude/agents/godot-teacher.md` (add the Claude-specific frontmatter and read-only tool list)
- `.claude/skills/godot-exercise/SKILL.md`, `.claude/skills/godot-quiz/SKILL.md`, `.claude/skills/godot-review/SKILL.md` (Claude Code only — no direct equivalent for Codex/Cursor)
- `codex/AGENTS.md` (add the drop-in comment header)
- `cursor/godot-teacher.mdc` (add the YAML frontmatter with `description`/`globs`/`alwaysApply`)

## License

MIT — see `LICENSE`.
