## MODIFIED Requirements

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
