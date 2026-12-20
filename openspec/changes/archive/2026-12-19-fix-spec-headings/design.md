## Context

Two main specs were written before the repo adopted the full OpenSpec spec layout and never got their headings. OpenSpec requires `## Purpose` and `## Requirements`; without them `validate` fails and `archive` cannot merge deltas into those specs.

In-force ADRs 0001–0005 are untouched: this is spec text only.

## Goals / Non-Goals

**Goals:**
- `openspec validate --specs` passes for all four specs.
- The `grill-me` spec describes what SKILL.md actually does at session end.

**Non-Goals:**
- Changing what any `karpathy-coder` or `karpathy-engineer` requirement means (one gets SHALL wording only).
- The trigger hook firing on "grill me" inside unrelated text (separate code fix).

## Decisions

- **Headings by direct edit.** Delta specs only carry requirement blocks; a Purpose section can only be added to the main spec directly. Done as a task in this change, same as 85ec70c did for `grill-me`.
- **Purpose text** comes from the existing requirements and each SKILL.md description, not new intent.

## Risks / Trade-offs

- None meaningful; spec text only, reversible.
