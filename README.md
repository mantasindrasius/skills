# skills

Assistant skills and slash commands shared by several repos. Claude Code, Cursor and Codex read
them from a target repo's `.agents/` directory; `.claude/skills` and `.claude/commands` are
symlinks into it.

## Install or update

```sh
git clone git@github.com:mantasindrasius/skills.git
skills/install <path-to-target-repo>
```

Then review and commit the target repo's `.agents/` changes. Re-run the same command to update.

- `skills/<name>/` replaces `<target>/.agents/skills/<name>/`; `commands/<f>.md` replaces
  `<target>/.agents/commands/<f>.md`.
- `<target>/.agents/skills.lock` records the source commit and every installed path. A path the
  last install recorded that this repo no longer has is removed. A skill or command the lock does
  not record — the target repo's own — is never touched.
- `.claude/skills` and `.claude/commands` are created as symlinks when they do not exist.

**Change a skill here, never in a target repo.** A target repo's copy is overwritten by the next
install. A target repo's facts (commands, docs layout, boundaries) belong in its `AGENTS.md`;
skills and commands point there instead of restating them.

## Layout

- `commands/*.md` → slash-command entrypoints (`/plan-red`, `/green`, `/pr-wrap`, `/yolo`, …)
- `skills/*/SKILL.md` → reusable workflows
- `skills/*/references/*.md` → supporting guidance for that skill
- `skills/*/scripts/*` → scripts a skill runs (for example `cursor-subagent/scripts/cursor-agent.sh`)

## Skills

| Skill | What it is |
|---|---|
| `pr-lifecycle` | The `[wf]` workflow rows, presets, step contract, halts, summaries, and the draft → ready wrap |
| `behaviour-modifiers` | The `#tags`: `#yolo`, `#ask`, `#automerge`, `#cursor-subagent` / `#composer`, `#glm` |
| `cursor-subagent` | Offload implementation rows to the Cursor `agent` CLI (Composer or `glm-5p3-flash`) |
| `deferred-work` | File-per-item records: `docs/todo/`, `docs/code-issues/`, `docs/deferred-answers/` |
| `planning` | Planning phase, feature docs and the architecture doc |
| `pr` | How PRs are opened and described |
| `pr-stack` | Stacks of dependent PRs with the `gh stack` extension |
