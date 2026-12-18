## Why

Asking `grill-me` to save the full session transcript failed on 2026-12-05 (YNAB session) with "API Error: Opus 5.5's safeguards flagged this message … Details: [reasoning_extraction]" (req_011ChjgPpCmdH9Qi9uAVjTQK). Both transcript templates tell the agent to write down "the agent's own internal reasoning/notes between turns". That reads as a request to reproduce hidden reasoning, so the safeguard blocks it and the user gets only the conclusions.

## What Changes

- Remove the "agent's own internal reasoning/notes between turns" block from `skills/grill-me/templates/grill-me-session.md` and `skills/grill-me/templates/grill-me-session-section.md`.
- Replace it with an optional **aside** block: a note the agent actually wrote in chat during the session (for example "checked the code instead of asking"), copied from the visible conversation.
- Clarify the "Full session transcript" step in `skills/grill-me/SKILL.md`: the transcript is built only from the visible conversation (questions, recommended answers, user answers, asides said in chat), never from hidden reasoning.
- Bump the plugin version so the installed copy picks up the fix.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `grill-me`: adds a requirement that a saved full transcript contains only the visible conversation.

## Impact

- `skills/grill-me/SKILL.md` (save step wording)
- `skills/grill-me/templates/grill-me-session.md`, `skills/grill-me/templates/grill-me-session-section.md`
- `.claude-plugin/plugin.json` (version 0.2.0 → 0.2.1)
- Transcripts saved earlier are not touched.
