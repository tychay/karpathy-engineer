## 1. Templates and skill

- [x] 1.1 In `skills/grill-me/templates/grill-me-session.md`, replace the internal-reasoning block with an optional aside block: a note the agent wrote in chat, copied from the chat
- [x] 1.2 Same change in `skills/grill-me/templates/grill-me-session-section.md`
- [x] 1.3 In `skills/grill-me/SKILL.md`, reword the "Full session transcript" step to list the visible parts it is built from
- [x] 1.4 Check: no template or SKILL.md text asks for internal reasoning, thinking, or private notes (`grep -i -E 'internal|reasoning|thinking' skills/grill-me/templates`)

## 2. Release

- [x] 2.1 Bump `.claude-plugin/plugin.json` version 0.2.0 → 0.2.1
- [x] 2.2 `openspec validate fix-grill-me-transcript-save`

## 3. Validation (before commit and archive)

- [x] 3.1 Run a small test grill-me session (one or two ladder questions, foobar-level topic) and choose "full session transcript"
- [x] 3.2 Confirm the save completes with no safeguard error and the file holds every question, recommended answer, and verbatim user answer
