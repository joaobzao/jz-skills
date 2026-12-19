# jz-skills

Personal Claude Code plugin marketplace.

## jz-workflow

Injects `plugins/jz-workflow/WORKFLOW.md` at every session start: it routes
[superpowers](https://github.com/obra/superpowers) and mattpocock-skills into one workflow that
starts with `/grill-with-docs`. Requires both plugins installed.

## Install

```shell
claude plugin marketplace add ~/Documents/dev/jz-skills   # or <github-user>/jz-skills once pushed
claude plugin install jz-workflow@jz-skills
```

Edit `WORKFLOW.md`, then `claude plugin marketplace update jz-skills` to pick up changes.

## Adding skills

Put each skill in `plugins/jz-workflow/skills/<name>/SKILL.md`.
