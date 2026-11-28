---
name: setup-modern-web-guidance
description: Install the Modern Web Guidance plugin into the repo's `.claude/skills/` (never globally) with `npx modern-web-guidance@latest install` and add a `## Web frontend` section to CLAUDE.md telling agents to consult it before any HTML, CSS or client-side JS work. Use when the user asks to set up or install Modern Web Guidance. Not part of /architect; run it separately when needed.
---

Install the Modern Web Guidance plugin into the current repo only (never globally), then register it in `CLAUDE.md` so future sessions consult it before touching frontend code. A re-run reinstalls the latest version and replaces the section, so it is safe to repeat. This skill never commits; the user commits its changes.

## 1. Find the repo

Walk up from the working directory to the nearest directory containing `.git`; that is the root. If none is found, use the working directory.

Done when the root is known.

## 2. Install the plugin into the repo

The skill is installed at the repo level only, into `<root>/.claude/skills/modern-web-guidance/`, never into the user's home directory (`~/.claude/skills/`).

Check that `npx --version` succeeds. If it does not, stop and tell the user Node.js 22 or later (which ships `npx`) is required.

Note whether `~/.claude/skills/modern-web-guidance/` exists before installing, so the check below can tell a new global copy from one the user already had.

From the root (the install targets the current directory), run:

```
npx modern-web-guidance@latest install -a claude-code -y --copy
```

`install` passes these flags to the `skills` CLI it wraps: `-a claude-code` targets Claude Code's project skills directory, `-y` skips the prompts (including the scope prompt, which then defaults to the project), and `--copy` writes real files instead of symlinks, so the skill works on Windows and commits with the repo. Never add `-g` or `--global`, and never answer a scope prompt with global.

- **Exit 0**: go to the check below.
- **It still waits for input** (the shell here has no interactive stdin): tell the user to run `! npx modern-web-guidance@latest install -a claude-code -y --copy` from the root, choosing **Project** if asked for a scope, and wait until they say it finished.
- **Any other failure**: show the error output and ask "The install failed. Retry, skip the install and only update `CLAUDE.md`, or stop?" Stop ends the skill.

Then check:

- `<root>/.claude/skills/modern-web-guidance/SKILL.md` exists.
- `~/.claude/skills/modern-web-guidance/` was not created by this run. If it was, it was installed globally by mistake: tell the user, remove it only with their approval, and re-run the install from the root.

Done when the skill is in `<root>/.claude/skills/modern-web-guidance/` and no new global copy exists, or the user chose to skip the install.

## 3. Register in CLAUDE.md

Pick the target file:

- `<root>/CLAUDE.md` if it exists.
- Otherwise `<root>/.claude/CLAUDE.md` if it exists.
- Otherwise, if `<root>/AGENTS.md` exists, ask whether to add the section there or create `<root>/CLAUDE.md`.
- Otherwise create `<root>/CLAUDE.md`.

Below, `CLAUDE.md` means the target file. If it exists, keep a copy of it before editing. The block to write is `templates/claude-md-web-frontend.md` (beside this file), verbatim.

A `## Web frontend` section is a line reading exactly `## Web frontend`, outside a fenced code block, and everything after it up to, but not including, the next level-1 or level-2 heading (a line starting `# ` or `## `, not `###`) outside a fenced code block, or end of file.

Placement:

- **No `## Web frontend` section**: append the block at the end, separated from the existing content by one blank line.
- **One `## Web frontend` section**: replace it.
- **More than one**: replace the first. Show the user the others and ask whether to remove them; remove only the ones they approve.

Done when the first `## Web frontend` section in `CLAUDE.md` matches the block, and comparing against the saved copy shows every other line untouched (a newly created `CLAUDE.md` has no other lines).

## 4. Report

Tell the user in a few lines:

- Whether the plugin was installed into `<root>/.claude/skills/modern-web-guidance/` (by you or the user), or skipped. Mention any `skills-lock.json` the install wrote at the root; it records the installed version and belongs in the commit.
- Which file the `## Web frontend` section went into, and whether it was appended or replaced.
- That the section is replaced on every run, so edits to it belong in the template, not `CLAUDE.md`.
- That nothing was committed.
