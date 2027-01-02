# Spec Delta

## MODIFIED Requirements

### Requirement: No unsigned or legacy acceptance mode
The system MUST NOT provide an unsigned or legacy acceptance mode, and a valid signature alone MUST NOT authorize participation. Readers and writers SHALL accept only data satisfying the current development contract; all other data is invalid or unsupported without legacy-version classification, migration, or source modification. Details: Status section; §1.

#### Scenario: Invalid or unsupported storage
- **GIVEN** storage whose security data does not satisfy the current development contract
- **WHEN** a reader attempts to open it
- **THEN** it is rejected as invalid or unsupported without identifying a legacy format
- **AND** its source files are not modified

#### Scenario: Valid signature without authorization
- **GIVEN** a segment with a valid signature from a key that is not an authorized current or accepted historical user key
- **WHEN** a reader verifies it
- **THEN** the segment is not accepted

### Requirement: No freshness guarantee
The system SHALL NOT guarantee detection of unwitnessed truncation, whole-stream deletion, or consistent whole-folder rollback for a reader without prior local state or after deletion of its derived index. There are no witness fields, cross-stream freshness references, dangling-witness exclusions, or witness-derived page flags. Details: §8.

#### Scenario: Whole-stream deletion
- **GIVEN** a reader without prior local state for a stream
- **WHEN** the entire stream has been deleted from the shared folder
- **THEN** the system provides no guarantee of detecting the deletion

### Requirement: Seal signing input
The seal signature SHALL be Ed25519 over `UTF8("noetec.segment\0") || exact transaction prefix bytes`, never over a re-serialization of the seal object and never Unicode-normalized. Details: §4.2.

#### Scenario: Signing input
- **WHEN** a seal is created for a covered prefix
- **THEN** the signed bytes are the domain-separator string followed by the exact covered prefix bytes

### Requirement: Seal binds covered bytes
Stream identity, segment identity, active/sealed role, sequence range, and covered length SHALL be derived from the verified transactions, the directory, the file name, and the verified content, and MUST NOT be restated inside the seal. The transaction content hash is computed over the same byte string. Details: §4.2.

#### Scenario: Derived metadata
- **WHEN** a reader verifies a seal
- **THEN** stream identity comes from the verified transactions and directory
- **AND** segment identity and role come from the file name
- **AND** sequence range and covered length come from the verified content

### Requirement: Stored seal envelope
The stored seal SHALL be `{"kind":"seal","format":"noetec.segment-seal","v":"dev","signature":"…"}` with shared canonical JSON: fixed known-member order, no whitespace, shared escaping, and safe integers only. Details: §4.3.

#### Scenario: Seal serialization
- **WHEN** a seal is stored
- **THEN** it has exactly the members kind, format, v, and signature in fixed order without whitespace
- **AND** v is the string `dev`

### Requirement: User registry file
`.sync/users.json` SHALL be one owner-signed JSON object containing `v` equal to `dev`, registry revision, parent revision, owner user ID, user records, and whole-file signature. The owner signs the whole registry and every user record. Details: §5.

#### Scenario: Registry signed by non-owner
- **GIVEN** a `.sync/users.json` not verifying under the trusted owner key
- **WHEN** a reader verifies it
- **THEN** it is not accepted

#### Scenario: Registry development marker
- **WHEN** a user registry is encoded or decoded
- **THEN** its `v` member is the string `dev`
- **AND** any other marker is invalid or unsupported without migration

### Requirement: Device registry file
`.sync/devices/<userId>.json` SHALL be one user-signed JSON object per authorized user containing `v` equal to `dev`, revision, parent, `userId`, device records, and whole-file signature. Details: §7.

#### Scenario: Registry signature
- **WHEN** a device registry is verified
- **THEN** it verifies under that user's authorized current key

#### Scenario: Device registry development marker
- **WHEN** a device registry is encoded or decoded
- **THEN** its `v` member is the string `dev`
- **AND** any other marker is invalid or unsupported without migration
