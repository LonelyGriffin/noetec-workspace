# Spec Delta

## MODIFIED Requirements

### Requirement: Whole-file object identity
An object SHALL be the complete original byte sequence of one file using SHA-256. The logical identity is `(algorithm, hash)` where `algorithm` is `sha256` and `hash` is the full 64-character lowercase hexadecimal digest of the exact object bytes. Details: §1.

#### Scenario: Identity of a file
- **GIVEN** a file
- **WHEN** it is stored as an object
- **THEN** its identity is `sha256` plus the 64-character lowercase hex digest of its exact bytes

#### Scenario: One byte changed
- **GIVEN** an object and a file differing by one byte
- **WHEN** identities are compared
- **THEN** they are different objects

### Requirement: Indefinite retention
Objects SHALL be retained indefinitely, and current-state reachability alone MUST NOT be used to delete an object because historical transactions may still reference it. Details: §6.

#### Scenario: Unreferenced in current state
- **GIVEN** an object no longer referenced by the current state but referenced by history
- **WHEN** cleanup runs
- **THEN** the object is not deleted

### Requirement: Out-of-scope storage features
Chunking, pack files, destructive GC, and encryption-aware content hashing SHALL be outside the current development contract. Details: §6.

#### Scenario: Large file
- **WHEN** a large file is stored under the current development contract
- **THEN** it is stored as one whole-file object without chunking

### Requirement: Algorithm versioning
Each reference SHALL identify its hash algorithm explicitly. A different hash algorithm or chunked representation SHALL require an algorithm-specific contract. Readers MUST NOT infer the algorithm from hash length or accept a truncated digest. Details: §7.

#### Scenario: Truncated digest
- **GIVEN** a reference with a shortened digest
- **WHEN** a reader parses it
- **THEN** it is rejected and not accepted as another algorithm

### Requirement: Stored bytes are original bytes
Objects SHALL store the original bytes without an application-mandated compression or encryption envelope; compression or encryption requires a separate encoding profile. Details: §7.

#### Scenario: Stored bytes
- **WHEN** an object is stored
- **THEN** the stored bytes equal the original file bytes

## RENAMED Requirements

- FROM: `Algorithm versioning`
  TO: `Algorithm identification`
