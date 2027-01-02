# Spec Delta

## MODIFIED Requirements

### Requirement: Historical attachment objects survive reference deletion
Deleting a current reference to an object SHALL NOT authorize deletion of historical objects. Retention rules SHALL follow `content-addressed-blobs`.

#### Scenario: Reference removed
- **GIVEN** an object referenced by current content and by history
- **WHEN** the current reference is deleted
- **THEN** historical objects are not deleted
