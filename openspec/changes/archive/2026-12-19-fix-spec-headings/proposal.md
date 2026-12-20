## Why

`openspec validate --specs` fails for `karpathy-coder` and `karpathy-engineer`: both main specs start straight at `### Requirement:` with no `# <name>` title, `## Purpose`, or `## Requirements` heading, so OpenSpec cannot see their requirements and a later delta against them could not be archived. The `grill-me` spec got the same fix in 85ec70c. That spec also still says session-end delivery offers a `research-discuss` document, while `skills/grill-me/SKILL.md` now offers no / conclusions only / full session transcript.

## What Changes

- Add the `# <name>` title, a `## Purpose` paragraph, and the `## Requirements` heading to `openspec/specs/karpathy-coder/spec.md` and `openspec/specs/karpathy-engineer/spec.md` (same layout as `grill-me` and `skill-trigger-enforcement`). Requirement text is unchanged.
- Reword the `karpathy-engineer` "Every bucket defines a verification lever" requirement to use SHALL (same meaning); once the headings let OpenSpec parse the spec, validation flags it for lacking SHALL/MUST.
- Update the `grill-me` "delivery options at session end" requirement to match SKILL.md: plan mode ends at the plan; no ladder questions means chat only; one or more means a mandatory save ask with no / conclusions only / full session transcript.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `grill-me`: delivery-options requirement rewritten to match current SKILL.md.
- `karpathy-coder`: headings only (direct edit; a delta spec cannot add a Purpose section).
- `karpathy-engineer`: headings (direct edit) plus the verification-lever requirement reworded to use SHALL, meaning unchanged.

## Impact

- `openspec/specs/karpathy-coder/spec.md`, `openspec/specs/karpathy-engineer/spec.md`, `openspec/specs/grill-me/spec.md`
- No skill, hook, or plugin-version change.
