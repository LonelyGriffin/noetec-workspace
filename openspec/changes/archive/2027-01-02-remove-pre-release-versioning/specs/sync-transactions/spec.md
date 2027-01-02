# Spec Delta

## MODIFIED Requirements

### Requirement: Transaction envelope
A transaction SHALL carry `format` (`noetec.transaction`), `v` (`dev`), `stream`, `seq`, `txId`, `hlc`, `parents`, and `changes`. Unknown optional envelope fields SHALL be retained. Details: §3.

#### Scenario: Envelope shape
- **GIVEN** a transaction at seq 42
- **WHEN** it is serialized
- **THEN** it has the envelope members defined in reference §3
- **AND** its `v` member is the string `dev`

### Requirement: Permanent tombstone retention
Tombstones and their bases SHALL be retained permanently under the current development contract. Details: §4, §13.

#### Scenario: Old tombstone
- **GIVEN** a tombstone from long ago
- **WHEN** merge-state is compacted or rebuilt
- **THEN** the tombstone and its bases are still present

### Requirement: Policy must match schema
A transaction's declared policy MUST match the identified schema. Complete schema and conversion-mapping declarations SHALL be available to every applying reader. Conflicting, incomplete, or unknown required declarations SHALL make the change unsupported. Details: §6.

#### Scenario: Mismatched policy
- **GIVEN** a change declares `LWW` for a property whose schema says `conflict`
- **WHEN** it is validated
- **THEN** the change is unsupported

#### Scenario: Declarations differ without a revision number
- **GIVEN** two readers whose required schema or conversion declarations differ
- **WHEN** one reader evaluates a change requiring those declarations
- **THEN** the difference is detected from the complete declarations rather than a numeric schema or mapping version
- **AND** unsupported semantics are not applied partially

### Requirement: No cold repacking in version 1
Cold repacking that changes sealed bytes is outside the current development contract and requires a separate protocol; readers MUST NOT silently rewrite existing segments. Details: §8.

#### Scenario: Reader and sealed bytes
- **GIVEN** a sealed segment
- **WHEN** a reader processes it
- **THEN** the stored bytes are not rewritten

### Requirement: Full retention in version 1
The system SHALL retain the complete transaction history and all tombstones. Nothing authorizes history deletion; retention epochs, GC, rebootstrap horizons, and partial replication require a separate contract. Details: §13.

#### Scenario: Old history
- **GIVEN** old transactions
- **WHEN** storage pressure exists
- **THEN** history is not deleted under this contract

## ADDED Requirements

### Requirement: Only the current development contract
Readers and writers SHALL support only the current development contract. Other histories, sessions, or writer-state schemas MUST NOT be translated, migrated, mixed, or partially accepted; checkpoints are outside this contract. Details: §13.

#### Scenario: Data outside the current contract
- **GIVEN** data that does not satisfy the current development contract
- **WHEN** a reader encounters it
- **THEN** it is rejected as invalid or unsupported without legacy-version classification or migration
- **AND** no part is combined with current-contract streams

## REMOVED Requirements

### Requirement: No compatibility with sync v2
**Reason**: Numeric development-version compatibility is replaced by one mutable current development contract.
**Migration**: No data migration; unsupported development history and state are recreated rather than translated.

## RENAMED Requirements

- FROM: `No cold repacking in version 1`
  TO: `No cold repacking`
- FROM: `Full retention in version 1`
  TO: `Full retention`
