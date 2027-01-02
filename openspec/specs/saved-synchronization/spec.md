# saved-synchronization Specification

## Purpose
Defines observable behavior for saved synchronization: atomic visibility, preservation of unsaved work, conflict presentation, recovery, attachment availability, and local-state boundaries.

Status: ACCEPTED. Wire requirements live in the `sync-transactions` and `sync-security` capabilities (see `openspec/reference/sync-transactions.md` and `openspec/reference/sync-security.md`); attachment object rules are in `content-addressed-blobs`.

This capability owns user-visible outcomes. It delegates transaction, merge, stream-classification, seal, and blob-format rules to those capabilities rather than redefining them.

MUST and MUST NOT have their RFC 2119 and RFC 8174 meanings.

## Requirements

### Requirement: Saved changes become visible atomically and converge
Synchronization SHALL exchange saved transactions, not unsaved editor actions. A transaction affecting several pages MUST either contribute its complete result or contribute nothing. For the same verified transaction set, delivery order, duplication, and local wall-clock time MUST NOT change the final materialized state. Transaction and merge semantics SHALL follow `sync-transactions`.

#### Scenario: Duplicated and reordered delivery
- **GIVEN** the same verified set of transactions
- **WHEN** they are delivered in different orders or with duplicates
- **THEN** the final materialized state is identical

#### Scenario: Multi-page transaction is all or nothing
- **GIVEN** a transaction affecting several pages
- **WHEN** it is applied
- **THEN** either its complete result becomes visible or none of it does

### Requirement: Unsaved branches survive incoming synchronization
Unsaved local edits SHALL remain attached to the saved versions from which editing started. Incoming transactions and index rebuilds MUST NOT rebase or discard those branches. Saving a branch after a concurrent update SHALL follow the independent-field, conflict, and exact-equivalence rules of `page-editing` and `sync-transactions`.

#### Scenario: Incoming transaction during unsaved edit
- **GIVEN** a local unsaved branch based on saved version A
- **WHEN** an incoming transaction changes the same block
- **THEN** the unsaved branch stays attached to A and is not rebased or discarded

### Requirement: Future-dated content remains visible with a warning
Future-dated transactions SHALL remain visible and participate in merge. The application SHALL report the clock-integrity warning defined by `sync-security` without hiding the affected content or excluding the remaining stream.

#### Scenario: Future-dated transaction
- **GIVEN** a correctly signed remote transaction exceeds the local drift warning threshold
- **WHEN** synchronization applies it
- **THEN** the content remains visible and a clock-integrity warning is reported
- **AND** devices with different clocks obtain the same state from the same verified transaction set

### Requirement: Structural and identity conflicts remain visible
Structural, deletion, and identity conflicts SHALL remain visible for explicit user resolution rather than selecting a silent winner. Deterministic classification, tombstone contents, and resolution version coverage SHALL follow `sync-transactions`.

#### Scenario: Delete concurrent with modify
- **GIVEN** one device deletes a block and another concurrently modifies it
- **WHEN** their transactions synchronize
- **THEN** a structural conflict is produced rather than an automatic winner

#### Scenario: Delete concurrent with a keep-alive resolution
- **GIVEN** a block with competing delete versions and a resolution keeping it alive
- **WHEN** a further delete concurrent with the resolution arrives
- **THEN** the retirement remains contested until explicitly resolved

#### Scenario: Different creation state for one ID
- **GIVEN** two devices create a block with the same global ID but different creation state
- **WHEN** their transactions synchronize
- **THEN** an identity conflict is reported and no implicit rename occurs

### Requirement: Unverified deliveries do not displace verified state
Remote content SHALL become visible only after the verification required by `sync-transactions` and `sync-security`. An invalid delivery MUST NOT displace previously accepted state or cause a reader to modify the shared source.

#### Scenario: Invalid active segment
- **GIVEN** a device has accepted sealed history and a newer active segment
- **WHEN** the active segment arrives with a mismatched covered length, hash, or signature
- **THEN** the active segment is not applied and prior verified state remains
- **AND** the shared source is not modified by the reader

### Requirement: Stale and forked streams surface for recovery
While local derived state is retained, an older remote head MUST NOT replace newer verified state. A verified fork SHALL be surfaced and suspend acceptance of that stream. Legal active-to-sealed finalization SHALL NOT be presented as a fork. Exact classification SHALL follow `sync-transactions`.

#### Scenario: Stale shared head
- **GIVEN** retained local state has verified a newer remote stream head
- **WHEN** shared storage supplies an older correctly signed head
- **THEN** the device does not regress
- **AND** the inconsistency is surfaced for recovery

#### Scenario: Equal sequence with different content
- **GIVEN** a device has a verified stream head at a sequence
- **WHEN** a different verified content identity appears at the same sequence
- **THEN** a fork is reported and acceptance of that stream is suspended

#### Scenario: Legal segment finalization
- **GIVEN** a device has accepted an active segment
- **WHEN** the owner publishes the same covered content under the sealed name with identical bytes and signature
- **THEN** the sealed head is accepted without reporting a fork

### Requirement: Writer-state loss starts a new device stream
The owner's last sequence and head SHALL belong to separate irreplaceable local writer state. If that state is lost, the application SHALL require a new device ID and a new stream rather than continuing the old stream or reusing its sequence numbers. Registration and stream rules SHALL follow `sync-security` and `sync-transactions`.

#### Scenario: Lost writer state
- **GIVEN** a device previously published its stream through sequence 42
- **WHEN** its irreplaceable local writer state is completely lost
- **THEN** it does not continue that stream with reused sequence numbers
- **AND** it registers a new device ID and starts a new stream

### Requirement: Rebuild and cached catch-up produce equivalent saved state
A device SHALL be able to rebuild saved state by replaying verified local segments through the deterministic materialization path. A consistent derived merge-state cache MAY shorten this to incremental catch-up; any cache inconsistency MUST fall back to full verified replay. Neither path SHALL fabricate saved content or produce a different result from the same verified history. Bootstrap, cached-frontier, and verification rules SHALL follow `sync-transactions`.

#### Scenario: Fresh device bind
- **GIVEN** a vault whose shared journal contains several streams and a device with no local saved state
- **WHEN** the device binds
- **THEN** saved state is materialized from the verified history with no signed state payload adopted
- **AND** the rebuilt materialized pages equal the publisher's and no second welcome page or other fabricated transaction appears

#### Scenario: Corrupt merge-state cache
- **GIVEN** a derived index whose merge-state cache is corrupt
- **WHEN** the device rebuilds saved state
- **THEN** it falls back to full verified replay

#### Scenario: Consistent cache
- **GIVEN** a consistent merge-state cache
- **WHEN** the device catches up
- **THEN** only the permitted cached-frontier suffix is verified and merged
- **AND** the result equals a full verified replay

### Requirement: Attachments remain pending until verified
A transaction and its blob MAY arrive in either order. A missing but correctly referenced blob SHALL produce a pending or unavailable attachment state and retry, not a partial transaction or a substituted file. An object SHALL become available only after its full hash and size verify according to `content-addressed-blobs`.

#### Scenario: Reference before blob
- **GIVEN** a valid transaction references an object that has not arrived
- **WHEN** the transaction is applied
- **THEN** the attachment is shown as pending and the complete transaction remains valid
- **WHEN** the correct object later arrives and verifies
- **THEN** the attachment becomes available without rewriting history

### Requirement: Historical attachment objects survive reference deletion
Deleting a current reference to an object SHALL NOT authorize deletion of historical objects. Retention rules SHALL follow `content-addressed-blobs`.

#### Scenario: Reference removed
- **GIVEN** an object referenced by current content and by history
- **WHEN** the current reference is deleted
- **THEN** historical objects are not deleted

### Requirement: Save completion follows derived-state completion
The signed journal SHALL be the sole source of saved data. A fully successful save SHALL mean that the journal is durable, merge-state and the derived index are updated, and local outbox/recovery information is cleared. Journal publication alone MUST NOT be reported as a completed save.

#### Scenario: Journal published before derived-state completion
- **GIVEN** journal publication succeeded but merge-state or the derived index is not yet updated
- **WHEN** the application reports save status
- **THEN** it does not report ordinary successful completion

### Requirement: Recovery after journal publication is idempotent
An interruption after journal publication but before save completion SHALL be reported as recovery pending, neither lost data nor a completed save. Recovery SHALL resume from the durable outbox and journal, complete derived-state updates idempotently, and clear local recovery records. Publication and exact-byte recovery mechanics SHALL follow `sync-transactions` §12.

#### Scenario: Crash between journal and derived state
- **GIVEN** a crash after journal publication and before derived-state completion
- **WHEN** the application restarts
- **THEN** the state is recovery pending, not lost data or ordinary successful completion
- **AND** recovery finishes merge-state and derived-index updates idempotently before clearing the local recovery/outbox record

#### Scenario: Owner republishes after a torn write
- **GIVEN** a partial suffix write or partial transport delivery of the owner's segment
- **WHEN** the owner recovers
- **THEN** the durable outbox reproduces the exact transaction bytes and the segment is republished

### Requirement: Derived-index loss preserves irreplaceable state
Deleting or rebuilding `.noetec/cache/index.sqlite` MUST NOT destroy saved content, unsaved editing branches, conflict resolutions, or the owner's writer state. Content, conflicts, references, and merge results SHALL be rebuilt from signed history. Cached remote rollback knowledge MAY be lost.

#### Scenario: Rebuilt index
- **GIVEN** a synchronized vault with conflicts, references, and unsaved editing branches
- **WHEN** the derived SQLite index is deleted and rebuilt while writer state is retained
- **THEN** content, conflicts, references, and merge results are equivalent
- **AND** no shared history or unsaved changes are required to be rewritten

### Requirement: File synchronization exchanges only the shared sync area
Only `.sync` SHALL be exchanged by external file synchronization. The `.noetec` directory SHALL be local: `.noetec/state.sqlite` holds irreplaceable writer state and unsaved branches, while `.noetec/cache/index.sqlite` is a rebuildable cache. Private keys SHALL NOT be stored in either SQLite database. Live `pages/` JSON files SHALL be neither written nor regenerated; pages are materialized from merge state. Synchronizing the whole vault directory is outside the supported file-sync rule.

#### Scenario: No live page files
- **GIVEN** a saved vault
- **WHEN** pages are saved and materialized
- **THEN** no live `pages/` JSON files are written or regenerated

#### Scenario: Writer state is lost
- **GIVEN** `.noetec/state.sqlite` is completely lost
- **WHEN** the application starts
- **THEN** a new device identity and new stream are required

### Requirement: Signatures do not prove freshness or completeness
A new or reset device MAY receive an outdated correctly signed state if every available shared copy has been consistently rolled back. Deleting the derived index resets remote-head knowledge with the same limitation. The application MUST NOT claim that signatures prove shared freshness or completeness, and SHALL NOT introduce witness-based exclusion or witness-derived page flags. The trust-model rules SHALL follow `sync-security`.

#### Scenario: Consistently rolled-back shared copies
- **GIVEN** every available shared copy has been consistently rolled back to an older correctly signed state
- **WHEN** a new or reset device synchronizes
- **THEN** it may receive the outdated state
- **AND** the application does not claim the signatures prove freshness or completeness
