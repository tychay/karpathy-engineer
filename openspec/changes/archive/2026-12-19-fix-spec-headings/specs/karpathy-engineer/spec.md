## MODIFIED Requirements

### Requirement: Every bucket defines a verification lever
A bucket SHALL NOT be considered fully spec'd until it has an explicit verification lever (evaluation criteria) and a checkpoint for user review, in addition to the implementation plan itself.

#### Scenario: A bucket's plan lacks explicit success criteria
- **WHEN** `karpathy-engineer` reaches Phase 3 for a bucket and no verification lever has been defined
- **THEN** it is not considered fully spec'd, and `karpathy-engineer` must define the lever (with the user, via `grill-me` if needed) before proceeding to Phase 4
