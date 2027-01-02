# content-addressed-blobs Specification

## Purpose

Defines transport-independent immutable whole-file attachment objects and their references: hash identity, storage layout, references, publication, delivery of pending objects, retention, and compatibility. Transaction semantics belong to the `sync-transactions` capability. Object semantics apply to any transport; current verified transport coverage is file synchronization only.

Status: ACCEPTED.

The formal normative document is `openspec/reference/content-addressed-blobs.md`; section numbers cited below (for example "§4") refer to it. Requirements use RFC 2119 and RFC 8174 meanings. The conformance test list is reference §8 and is covered by the "Conformance evidence" requirement.

## Requirements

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

### Requirement: Metadata is not identity
Original filename, extension, MIME, creation time, and other descriptive metadata SHALL NOT be part of identity. References with different metadata MAY identify the same object. Details: §1.

#### Scenario: Same bytes, different names
- **GIVEN** two references with different `name` and `mime` and the same bytes
- **WHEN** they are resolved
- **THEN** they identify the same object

### Requirement: Hash proves integrity only
The hash SHALL prove integrity only, not authorship, confidentiality, availability, or freshness. A signed transaction MUST bind each blob reference to its author and intended block semantics. Details: §1.

#### Scenario: Reference authorship
- **GIVEN** a blob reference in a block
- **WHEN** authorship is questioned
- **THEN** it is established by the signed transaction and not by the hash

### Requirement: Storage layout
The vault-wide object path SHALL be `.sync/blobs/sha256/<prefix>/<fullHash>`, where `prefix` is the first two lowercase hexadecimal characters of `fullHash` and the filename is the complete hash. Details: §2.

#### Scenario: Path for a hash
- **GIVEN** hash `ab12…` (64 hex characters)
- **WHEN** the object path is computed
- **THEN** it is `.sync/blobs/sha256/ab/ab12…`

### Requirement: Shared namespace
All authorized devices SHALL use the same blob namespace, and per-device duplication MUST NOT be part of object identity. Details: §2.

#### Scenario: Two devices, same object
- **GIVEN** two devices holding the same attachment
- **WHEN** both publish it
- **THEN** one object exists at one path

### Requirement: Reference shape
A typed block reference SHALL carry `algorithm`, `hash`, and `size` (all required) and MAY carry `mime` and `name`. `size` is the exact byte length of the original object; `mime` and `name` are descriptive and untrusted until the application applies its own preview/security rules. Details: §3.

#### Scenario: Reference with required members
- **GIVEN** a reference with algorithm, hash, and size
- **WHEN** it is validated
- **THEN** it is accepted as well-formed

#### Scenario: Missing size
- **GIVEN** a reference without `size`
- **WHEN** it is validated
- **THEN** it is rejected

### Requirement: Unknown reference members preserved
Unknown reference members MUST be preserved. Details: §3.

#### Scenario: Round trip
- **GIVEN** a reference with an unknown member
- **WHEN** it is read and written back
- **THEN** the unknown member is still present

### Requirement: Malformed references rejected
Readers MUST reject malformed hashes, unsafe sizes, and type-confused known members rather than guessing an object or constructing a filesystem path. Details: §2–3.

#### Scenario: Malformed hash
- **GIVEN** a reference whose hash is not 64 lowercase hex characters
- **WHEN** a reader parses it
- **THEN** it is rejected and no object is guessed

#### Scenario: Traversal in hash
- **GIVEN** a reference whose hash contains a path separator or `..`
- **WHEN** a reader validates it
- **THEN** it is rejected and no filesystem path is constructed

### Requirement: Writer publication procedure
A writer MUST read the source incrementally, write to a temporary file on the target filesystem, compute and verify the full hash and byte size, close the temporary file, and publish it with an atomic rename when supported. Details: §4.

#### Scenario: Large file
- **WHEN** a large file is published
- **THEN** it is read incrementally without requiring the whole object in memory

#### Scenario: Interrupted write
- **GIVEN** a write interrupted before verification
- **WHEN** the filesystem is inspected
- **THEN** no object appears under the final content-addressed name

### Requirement: Existing object is success
A writer SHALL treat an already existing object with the same verified identity as success. Details: §4.

#### Scenario: Object exists
- **GIVEN** an object with the same verified identity already published
- **WHEN** a writer publishes it again
- **THEN** publication succeeds without error

### Requirement: Object before transaction
A writer MUST publish the required object before publishing a transaction that references it. Details: §4.

#### Scenario: Ordering
- **WHEN** a writer saves a block referencing a new attachment
- **THEN** the object is published before the transaction

### Requirement: Readers verify before visibility
A reader or downloader MUST use the same temp/verify/publish boundary, and a partial or hash-mismatched object MUST NOT become visible under its final content-addressed name. Details: §4.

#### Scenario: Hash mismatch on download
- **GIVEN** a downloaded file whose hash differs from its claimed identity
- **WHEN** the download completes
- **THEN** it does not appear under the final name

### Requirement: Idempotent publication
Repeated publication and duplicate delivery SHALL be idempotent: two devices publishing the same valid object produce the same bytes and path. Details: §4.

#### Scenario: Concurrent publication
- **GIVEN** two devices publishing the same valid object concurrently
- **WHEN** both finish
- **THEN** a single object with identical bytes exists at the same path

### Requirement: Reference before object is pending
When a signed transaction arrives before its referenced object, the reader MUST retain the valid transaction and SHALL represent the attachment as pending or unavailable. This is not a signature failure and MUST NOT cause the transaction to be rejected or partially applied. Details: §5.

#### Scenario: Early transaction
- **GIVEN** a valid signed transaction whose object has not arrived
- **WHEN** a reader applies it
- **THEN** the transaction is retained and fully applied
- **AND** the attachment is shown as pending or unavailable

### Requirement: Availability after verification
The object SHALL become available only after its size and hash verify, and a reader MAY request it again from the shared folder, server, or peers. Details: §5.

#### Scenario: Later arrival
- **GIVEN** a pending attachment
- **WHEN** the object arrives and size and hash verify
- **THEN** the attachment becomes available

### Requirement: Missing object is an availability failure
A permanently missing object SHALL be an availability failure, and a different object MUST NOT be substituted. Details: §5.

#### Scenario: Never arrives
- **GIVEN** an object that never becomes available
- **WHEN** the reader gives up
- **THEN** it reports an availability failure
- **AND** it does not substitute another object

### Requirement: Immutable objects
Objects SHALL be immutable: editing an attachment creates a new object and a new block reference and MUST NOT modify the old object. Details: §6.

#### Scenario: Edit attachment
- **GIVEN** an attached image that is edited
- **WHEN** the edit is saved
- **THEN** a new object and reference are created
- **AND** the old object is unchanged

### Requirement: Indefinite retention
Objects SHALL be retained indefinitely, and current-state reachability alone MUST NOT be used to delete an object because historical transactions may still reference it. Details: §6.

#### Scenario: Unreferenced in current state
- **GIVEN** an object no longer referenced by the current state but referenced by history
- **WHEN** cleanup runs
- **THEN** the object is not deleted

### Requirement: Orphaned objects
Orphaned objects left by an interrupted publication MUST NOT be removed except under a future explicit retention protocol with history-wide reachability and safety rules. Details: §6.

#### Scenario: Orphan present
- **GIVEN** an orphaned object
- **WHEN** no such retention protocol exists
- **THEN** the object is retained

### Requirement: Out-of-scope storage features
Chunking, pack files, destructive GC, and encryption-aware content hashing SHALL be outside the current development contract. Details: §6.

#### Scenario: Large file
- **WHEN** a large file is stored under the current development contract
- **THEN** it is stored as one whole-file object without chunking

### Requirement: Algorithm identification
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

### Requirement: Conformance evidence
Tests MUST cover: known SHA-256 vectors and streaming versus one-shot hashing; identical content deduplication and different content separation; case-sensitive canonical paths and traversal rejection; interrupted writes and hash/size mismatches; repeated and concurrent publication; reference-before-object delivery and later recovery; preservation of historical references and unknown reference members; Windows and POSIX filesystem boundaries. Details: §8.

#### Scenario: Test suite coverage
- **WHEN** conformance is assessed
- **THEN** each listed area has tests
