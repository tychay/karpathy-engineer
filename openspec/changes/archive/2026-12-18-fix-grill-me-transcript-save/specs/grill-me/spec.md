## ADDED Requirements

### Requirement: grill-me full-transcript save contains only the visible conversation
When the user chooses to save the full session transcript, `grill-me` SHALL build it only from what was visible in the chat: each question as asked, its recommended answer, the user's answer verbatim, optional asides the agent wrote in chat during the session, and the closing "End with" content. The templates and save instructions SHALL NOT ask the agent to write down its internal or hidden reasoning, thinking, or notes it did not show the user.

#### Scenario: Full transcript saved after a session with ladder questions
- **WHEN** a session asked one or more ladder questions and the user picks "full session transcript"
- **THEN** `grill-me` writes a file that contains the questions, recommended answers, verbatim user answers, and closing callout, and the save completes without a safeguard refusal

#### Scenario: Agent investigated instead of asking
- **WHEN** during the session the agent told the user in chat that it checked something instead of asking (for example "read the code, skipping that question")
- **THEN** the transcript MAY include that chat note as an aside, copied from the chat, and SHALL NOT add reasoning that was never shown

#### Scenario: Templates contain no hidden-reasoning prompt
- **WHEN** `templates/grill-me-session.md` or `templates/grill-me-session-section.md` is read
- **THEN** neither contains wording that asks for the agent's internal reasoning, thinking, or private notes
