## Context

`grill-me` offers three save choices at the end of a session with ladder questions: no, conclusions only, full transcript. The full-transcript path reads one of two templates and fills it. Both templates include an optional italic block for "the agent's own internal reasoning/notes between turns — decision-map updates, what was investigated instead of asked, why a question was skipped". On Opus 5.5 that wording trips the `reasoning_extraction` safeguard and the request fails. The SKILL.md step also says to include "asides", which points at the same block.

In-force ADRs: 0002 (single unforked skill) and 0003 (context-free; destination behavior belongs to the caller). This change keeps one skill and keeps the templates destination-neutral, so both still hold.

## Goals / Non-Goals

**Goals:**
- Full-transcript save completes on Opus 5.5 without a safeguard refusal.
- The transcript keeps the useful parts: questions, recommended answers, verbatim user answers, visible asides, closing callout.

**Non-Goals:**
- Changing the save-ask flow or the conclusions-only path.
- Fixing the older "delivery options" requirement in the spec, which still names research-discuss and no longer matches SKILL.md (noted below, out of scope).
- Changing the trigger hook (the phrase "grill me" inside other text still triggers it; separate issue).

## Decisions

1. **Replace, not delete, the aside block.** Keep an optional aside, but define it as a note the agent wrote in chat. Alternative: drop asides entirely. Rejected because chat notes such as "checked the code instead of asking" help a later reader, and copying visible chat is plain transcription.
2. **Say what the transcript is built from, in positive terms.** The SKILL.md step lists the visible parts. Wording avoids the phrases "internal reasoning", "thinking", "notes between turns" in the instructions the model follows. A spec scenario forbids them in the templates. Alternative: add a "do not include your reasoning" line. Rejected: naming the forbidden thing in the prompt may itself look like the trigger, and a positive list is enough.
3. **Patch version bump (0.2.1).** The installed plugin is a copied cache, so the fix only reaches sessions after an update.

## Risks / Trade-offs

- [The classifier may react to something else, such as "verbatim" or the length of the copy] → validate with a small real session before archive; if it still fails, the change stays open.
- [Fewer decision-map notes in transcripts] → the agent can still say those notes in chat during the session, then they are part of the transcript.

## Migration Plan

Edit templates and SKILL.md, bump version, update the installed plugin, run a small test session and save the full transcript. Rollback: revert the commit.

## Open Questions

- Spec drift: "grill-me offers delivery options at session end" names research-discuss, SKILL.md does not. Leave for a separate change.
