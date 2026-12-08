---
name: create-skill
description: "Creates one new skill under .claude/skills in the current Claude Code project, from the bundled scaffold. Use when the user asks to create a skill, add a skill, or scaffold a skill, or when they run /create-skill. Do not use to edit an existing skill, explain how skills work, or handle a one-off task that should not become a reusable skill."
compatibility: "Claude Code. Paths use CLAUDE_SKILL_DIR and CLAUDE_PROJECT_DIR."
---

# create-skill

This starter is for Claude Code. `${CLAUDE_SKILL_DIR}` is this skill's directory and `${CLAUDE_PROJECT_DIR}` is the project root. Other agents often do not set those variables. If one is empty, use this file's directory or the project root in its place.

Create one new skill in the current project. The starter files are in `${CLAUDE_SKILL_DIR}/scaffold`.

## Rules

- Put the skill at `${CLAUDE_PROJECT_DIR}/.claude/skills/<name>/`.
- `<name>` is 1-64 characters and uses only lowercase letters, numbers, and hyphens. It must not start or end with a hyphen or contain `--`. It must match the `name` field in `SKILL.md`.
- Do not use a name that contains `claude` or `anthropic`.
- Do not use `create-skill` or `example-skill`.
- Do not overwrite an existing skill folder unless the user says to.
- Keep `scripts/`, `references/`, or `assets/` only when the new skill uses them. Do not add a `templates/` folder.

## What to put in SKILL.md

- Write `description` in the third person: what the skill does, when to use it, and when not to. Agents read that text to decide whether to select the skill, and they do not see the body until after they select it, so the "Do not use" sentence has to be in the description. Name phrases a user would actually say. Stay within 1024 characters. Quote the description when it contains a colon.
- Keep the body under about 500 lines. If a section is long or only some tasks need it, move it to `references/` and point to that file from the step that needs it.
- `scripts/` is executable code. `references/` is documentation to read when a step needs it. `assets/` is templates, images, and other files used in the output. Name each file in the step that uses it.
- Add `compatibility` only when the skill needs a specific product, command, or network access.

## Steps

1. If the user has not already given them, ask for:
   - the skill name
   - what the skill does, when to use it, and when not to
   - the steps to follow
   - whether it needs `scripts/`, `references/`, `assets/`, or none of them

2. Check the name against the rules above. If `${CLAUDE_PROJECT_DIR}/.claude/skills/<name>` already exists, stop and ask before changing it.

3. Copy `${CLAUDE_SKILL_DIR}/scaffold` so the new `SKILL.md` lands at `${CLAUDE_PROJECT_DIR}/.claude/skills/<name>/SKILL.md`. Do not leave a nested `scaffold/` folder inside the new skill.

4. Replace that `SKILL.md`. The first line must be `---`. Use the description from step 1. Turn `<name>` into a short `<Title>` (`summarize-notes` becomes `Summarize notes`).

```markdown
---
name: <name>
description: "<what it does, in the third person>. Use when <triggers>. Do not use for <nearby requests>."
---

# <Title>

<steps>
```

5. If the skill does not need scripts, delete `scripts/` (including `.gitkeep`). If it does, replace `scripts/.gitkeep` with the real script and name that script in the steps. Do the same for `references/` and `references/.gitkeep`, and for `assets/` and `assets/.gitkeep`.

6. Check triggering with the description only, not the body. Write at least three requests that should select the skill and at least three nearby requests that should not. The second list must match the "Do not use" sentence. If any request lands on the wrong side, revise the description before continuing.

7. Compare one should-select request with doing that task with no skill. State the steps and the result with no skill, then what this skill changes. Tell the user the real comparison is that same request in a fresh session with the skill and a fresh session without it, because this chat already saw the draft. If nothing material changes, say so and ask the user whether to keep the skill, and wait for that answer before continuing.

8. Show the new folder tree and the finished `SKILL.md`.

9. If you added a script, run it once. If it fails, say what failed.

10. Tell the user to run `/<name>` in Claude Code from this project, or to ask in a sentence that matches the description. Ask them to try one request that should select the skill and one nearby request that should not.
