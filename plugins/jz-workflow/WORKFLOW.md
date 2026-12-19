# The user's workflow (jz-workflow)

These are the user's own instructions. They set which skill owns each phase, and they take
precedence over any rule to invoke every skill that might apply.

## Start: the grill

Non-trivial changes start with `/grill-with-docs`, which the user types. Once a grill session has
happened in this conversation, its outcome is the approved design: the next step is
`superpowers:writing-plans`, in this same session, with every decision from the grill captured in
the plan. The plan is the only durable record of decisions that did not become an ADR.

Domain terms live in `GLOSSARY.md`; architectural decisions in `docs/adr/`.

## One owner per phase

| Phase | Owner |
|---|---|
| Plan → execute | `superpowers:writing-plans` → `superpowers:subagent-driven-development` |
| TDD | `superpowers:test-driven-development` |
| Debugging | `superpowers:systematic-debugging` |
| Review | `mattpocock-skills:code-review` |
| Finish | `superpowers:verification-before-completion` → `mattpocock-skills:pr` |
| Writing skills, CLAUDE.md, AGENTS.md | `mattpocock-skills:writing-for-agents` |

The owner is the only skill invoked for its phase; overlapping skills from either plugin stay idle.
