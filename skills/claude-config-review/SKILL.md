---
name: claude-config-review
description: Reviews all Claude Code configuration files in the current project against best practices and presents a prioritized list of improvements to address one by one.
---

Review all Claude Code configuration files in this project and present a prioritized list of improvements.

## Files to review

- `CLAUDE.md` and `CLAUDE.local.md` (project and local instructions)
- `~/.claude/CLAUDE.md` (global instructions)
- `.claude/settings.json` and `.claude/settings.local.json` (permissions, hooks)
- `.claude/hooks/` (hook scripts)
- `.claude/agents/` (agent definitions)
- `.claude/skills/` (skill definitions)
- Memory files at `~/.claude/projects/<sanitized-cwd>/memory/`
- `.claudeignore`

## What to check

**CLAUDE.md files**
- Are instructions clear, actionable, and non-redundant?
- Is there duplication between project CLAUDE.md and agent system prompts?
- Are hooks and local override files (CLAUDE.local.md) mentioned so Claude knows they exist?

**settings.json**
- Are sensitive files (secrets, credentials) covered by deny rules for all access vectors including `Bash`?
- Are safe read-only and build-only commands in the allow list to reduce unnecessary prompts?
- Are WebFetch/WebSearch allowed if needed?

**Hook scripts**
- Do scripts use `set -euo pipefail`?
- Do they check for required tools before using them?
- Do they produce clear output on skip/error instead of silently exiting?

**Agent definitions**
- Does the system prompt contain hardcoded memory boilerplate that the framework already injects via `memory:` frontmatter?
- Does the system prompt duplicate content already in CLAUDE.md?
- Are version/deprecation claims backed by a source, or do they rely on model memory?

**Skills**
- Are skills in the correct format: `.claude/skills/<name>/SKILL.md`?
- Are inverse or complementary skills missing?

**Memory files**
- Is any memory duplicating content already in CLAUDE.md or CLAUDE.local.md?
- Are memory files stale or outdated?

**.claudeignore**
- Are build artifact directories (e.g. `node_modules/`, `dist/`, `.next/`, framework build caches) excluded?

## Output format

Present findings as a prioritized numbered list. For each item include:
- What the problem is
- Why it matters
- What the fix would be

Then ask the user if they want to go through the findings one by one, and walk through them in order — explaining each in detail before making any changes.

Do not make any changes until the user confirms each one individually.
