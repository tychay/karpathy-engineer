# grill-me

## Purpose

A single, context-free interview skill that stress-tests a plan, design, or decision one question at a time, then delivers the result in chat or as a saved file.
## Requirements
### Requirement: grill-me is a single, unforked skill
The `grill-me` skill SHALL be implemented as one skill file with no mode axis (coding vs non-technical) and no output-mode branching in its own control flow. It SHALL NOT be split into a separate entry/mechanics pair unless a concrete failure case in real use demonstrates the split is needed.

#### Scenario: User invokes grill-me for any topic
- **WHEN** a user or calling skill invokes `grill-me` regardless of whether the topic is a coding task or a non-technical decision
- **THEN** the same skill file and question mechanics run, with phrasing generic enough to fit either case

### Requirement: grill-me is context-free
The `grill-me` skill SHALL NOT persist session records by default, and SHALL NOT hardcode a suggestion to invoke any specific downstream skill (e.g. `/opsx:propose`). Persistence and next-step chaining are the responsibility of whatever skill or workflow invoked `grill-me`.

#### Scenario: A coding-oriented caller wants to chain into opsx:propose
- **WHEN** `karpathy-engineer` (or any other orchestrating skill) calls `grill-me` as part of a coding-goal workflow
- **THEN** the orchestrating skill, not `grill-me` itself, decides to suggest or invoke `/opsx:propose` afterward

#### Scenario: A caller wants the session persisted
- **WHEN** a workflow needs a durable record of the grilling exchange
- **THEN** the calling context handles persistence (e.g. a research-discuss document, a plan file) as its own step; `grill-me` does not write to a dedicated session-storage location on its own

### Requirement: grill-me offers delivery options at session end
When a grilling session concludes, `grill-me` SHALL deliver the result by its "When To Stop" logic: in plan mode the plan itself is the deliverable; otherwise it SHALL state the number of ladder questions asked. With zero ladder questions it SHALL deliver the "End with" content in chat only. With one or more it SHALL always ask whether to save the session and, if yes, whether as conclusions only or as the full session transcript, written to a location of the user's choosing. It SHALL NOT skip this ask on its own judgment.

#### Scenario: Session ends outside of plan mode with ladder questions asked
- **WHEN** a grilling session reaches a stopping condition outside plan mode after one or more ladder questions
- **THEN** `grill-me` states the ladder question count and asks whether to save the session: no, conclusions only, or full session transcript

#### Scenario: Session ends with no ladder questions
- **WHEN** a session ends after only framing or calibration, with no ladder question asked
- **THEN** `grill-me` delivers the "End with" content in chat and does not ask to save

#### Scenario: Session ends in plan mode
- **WHEN** a grilling session concludes while plan mode is active
- **THEN** the plan is the deliverable and `grill-me` does not ask to save

### Requirement: grill-me declares its trigger phrases in frontmatter
The `grill-me` skill's SKILL.md SHALL declare a `triggers:` frontmatter array containing its known invocation phrases (e.g. "grill me", "stress-test this", "challenge my plan", "interview me"), consumed by this plugin's trigger-map generator.

#### Scenario: A user says a declared trigger phrase
- **WHEN** a user's prompt contains one of `grill-me`'s declared trigger phrases
- **THEN** the plugin's `UserPromptSubmit` hook directs the model to invoke `grill-me`, independent of whether the model would have noticed the phrase in the skill's prose description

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

