# sync-transactions Specification

## Purpose

Defines vault-wide saved transactions, state-based field values, structure and ordering, segmented streams, end seals, and transport-independent synchronization under the current development contract. User keys, authorization, signature verification, and drift warnings belong to the `sync-security` capability; blob content addressing belongs to `content-addressed-blobs`.

Status: ACCEPTED. Future server or P2P transports are not current implementation coverage.

The formal protocol text (JSON shapes, formulas, byte layouts, algorithms, conformance list) is in `openspec/reference/sync-transactions.md`, which keeps the original section numbers. Each requirement below points to the section holding its details. The keywords MUST, MUST NOT, SHOULD, and MAY have their RFC 2119 and RFC 8174 meanings; examples illustrate shape and do not override explicit requirements.

## Requirements

### Requirement: Saved transaction as atomic unit
The system SHALL treat a saved transaction as the atomic unit of history, which MAY affect several blocks and pages. A transaction MUST NOT be treated as a keystroke record, global vault lock, file-path operation, or independently signed block operation. Details: reference/sync-transactions.md §1.

#### Scenario: Cross-page change
- **GIVEN** a save that moves a block between pages and updates references
- **WHEN** it is recorded
- **THEN** it is one transaction covering all affected blocks and pages

### Requirement: Deterministic convergent merge
For the same verified transaction set and schemas, every reader MUST obtain the same merge-state regardless of delivery order. Merge MUST be deterministic, commutative, associative, and idempotent. Local wall-clock time and drift warnings MUST NOT change the result. Details: reference/sync-transactions.md §1.

#### Scenario: Different delivery order
- **GIVEN** two readers receive the same verified transactions in different orders
- **WHEN** both finish merging
- **THEN** their merge-states are identical

#### Scenario: Clock drift
- **GIVEN** a transaction carries a drift warning
- **WHEN** it is merged
- **THEN** the merge result is unchanged by the warning or local wall-clock time

### Requirement: No partial application of unsupported semantics
Unsupported required semantics MUST NOT be applied partially or guessed. Details: reference/sync-transactions.md §1, §3.

#### Scenario: Unsupported semantics
- **GIVEN** a transaction requires semantics the reader does not support
- **WHEN** the reader processes it
- **THEN** it applies no part of the transaction and does not guess a meaning

### Requirement: Convergence over the accepted set
Convergence guarantees SHALL hold for the same accepted set. A transaction deterministically rejected because its base versions are already covered (for example a conflict resolution whose base does not cover every competing version at the applying reader) MAY be applied on one device and absent on another until delivery catches up; the displayed outcome after full delivery converges and readers never diverge on the same accepted set. Details: §1.

#### Scenario: Resolution with incomplete base
- **GIVEN** a resolution whose base does not cover every competing version at reader A but does at reader B
- **WHEN** delivery completes at both
- **THEN** the displayed outcome converges
- **AND** readers never diverge on the same accepted set

### Requirement: Stream and transaction identities
A stream ID SHALL be the canonical pair `<userId>--<deviceId>`. A transaction ID SHALL be `(streamId, seq)` with `seq` a positive integer unique within the stream, starting at 1 and incrementing by exactly one. It MAY be encoded as a canonical string for wire use. Details: §2.

#### Scenario: Sequence numbering
- **GIVEN** a new stream
- **WHEN** its first and second transactions are written
- **THEN** they have `seq` 1 and 2

### Requirement: Value version identity and base references
A value version SHALL be globally identified by `(transactionId, changeIndex)`. A base reference SHALL identify one or more previous value versions. HLC is used for drift warnings and deterministic tie-breaking and MUST NOT substitute for base references. Details: §2.

#### Scenario: Version identity
- **GIVEN** a change at index 0 of transaction `(s, 7)`
- **WHEN** later changes reference it as a base
- **THEN** it is identified by `(s/7, 0)` and not by its HLC

### Requirement: Strict transaction JSON encoding
Transactions SHALL be JSON objects. Unknown members MUST be preserved in stored signed bytes and when forwarding. Readers MUST reject duplicate keys, invalid UTF-8, unsafe numbers, malformed identities, and type-confused known members. Details: §2.

#### Scenario: Duplicate key
- **GIVEN** a transaction object containing a duplicate key
- **WHEN** a reader parses it
- **THEN** the reader rejects it

#### Scenario: Unknown member
- **GIVEN** a transaction with an unknown member
- **WHEN** it is stored or forwarded
- **THEN** the member is preserved in the signed bytes

### Requirement: Transaction envelope
A transaction SHALL carry `format` (`noetec.transaction`), `v` (`dev`), `stream`, `seq`, `txId`, `hlc`, `parents`, and `changes`. Unknown optional envelope fields SHALL be retained. Details: §3.

#### Scenario: Envelope shape
- **GIVEN** a transaction at seq 42
- **WHEN** it is serialized
- **THEN** it has the envelope members defined in reference §3
- **AND** its `v` member is the string `dev`

### Requirement: Causal parents
The first transaction of a stream SHALL reference no previous stream transaction. Later transactions MUST reference their own predecessor and MAY reference direct remote causal parents. Missing required parents SHALL leave the transaction pending and MUST NOT permit partial application. Details: §3.

#### Scenario: Missing remote parent
- **GIVEN** a transaction referencing a remote parent not yet delivered
- **WHEN** it arrives
- **THEN** it stays pending and none of its changes apply

### Requirement: Change uniqueness within a transaction
`changes` SHALL contain creation, field values, structural changes, deletions, conflict resolutions, and blob references. An empty change array is valid only for an explicitly defined protocol marker. A transaction MUST contain at most one change per `(blockId, field)` value and at most one placement change per block. Details: §3.

#### Scenario: Duplicate field change
- **GIVEN** a transaction with two changes to the same `(blockId, field)`
- **WHEN** it is validated
- **THEN** it is invalid

### Requirement: Whole-transaction validation and application
Before application a reader MUST validate the whole transaction, its signature coverage, authorization, causal dependencies, and schema. All changes SHALL then apply as one merge operation; a validation or application failure SHALL affect the whole transaction, not an accepted subset. A drift warning MUST NOT prevent application. Details: §3.

#### Scenario: One invalid change
- **GIVEN** a transaction with one valid and one invalid change
- **WHEN** a reader validates it
- **THEN** none of its changes are applied

### Requirement: Unsupported required change kinds and policies
An unknown required change kind or unsupported required policy SHALL make the transaction unsupported, and it MUST NOT be partially applied. Details: §3.

#### Scenario: Unknown required change kind
- **GIVEN** a transaction containing an unknown required change kind
- **WHEN** it is processed
- **THEN** the whole transaction is unsupported and not applied

### Requirement: Block creation
A creation change SHALL establish a globally unique block ID, its initial `type`, placement, content, and properties. A page SHALL be created as a block of type `page` under the virtual vault root. One transaction MAY create related parents and children. Details: §4.

#### Scenario: Page creation
- **GIVEN** a new page
- **WHEN** it is saved
- **THEN** a creation change makes a `page` block under the virtual vault root

### Requirement: Idempotent duplicate creation
A repeated creation with the same ID and identical creation state SHALL be an idempotent duplicate. Details: §4.

#### Scenario: Redelivered creation
- **GIVEN** a block was created with state S
- **WHEN** the same creation with identical state S arrives again
- **THEN** it is ignored as a duplicate

### Requirement: Identity conflict on differing creation
Different creation state for the same global block ID SHALL be an identity conflict. Readers MUST NOT silently rename either block or apply a winner, and SHALL report the conflicting creations and leave them for explicit recovery. Details: §4.

#### Scenario: Colliding creations
- **GIVEN** two creations with the same block ID and different state
- **WHEN** both are merged
- **THEN** an identity conflict is reported
- **AND** neither block is renamed and no winner is chosen

### Requirement: Identity conflict record
The identity-conflict record SHALL retain every creation state plus, per family field and version ID, the version's base; value payloads MUST NOT be duplicated into merge-state, and explicit recovery reads content from the verified journal. The record SHALL be a pure function of the transaction set, independent of which versions still held values in memory, so every reader derives the identical record. Details: §4.

#### Scenario: Record derived identically
- **GIVEN** two readers detect the same collision after different delivery orders
- **WHEN** each builds the record
- **THEN** the records are identical and contain no value payloads

### Requirement: Immutable block IDs and copying
Block IDs SHALL be immutable and retired IDs MUST NOT be reused. Copying a block or subtree SHALL assign fresh IDs, and copy-internal references SHALL target the copies. Details: §4.

#### Scenario: Subtree copy
- **GIVEN** a subtree whose blocks reference each other
- **WHEN** it is copied
- **THEN** every copied block has a fresh ID and internal references point to the copies

### Requirement: Type conversion
`type` SHALL be an independently versioned value with the `conflict` policy. An explicit one-to-one conversion SHALL preserve the block ID, and concurrent conversion to different types SHALL produce a conflict. A conversion is valid only when its content and property mapping is defined. Details: §4.

#### Scenario: Concurrent conversions
- **GIVEN** two devices convert the same block to different types concurrently
- **WHEN** both are merged
- **THEN** a type conflict is produced

#### Scenario: Undefined mapping
- **GIVEN** a conversion without a defined content and property mapping
- **WHEN** it is validated
- **THEN** it is not valid

### Requirement: Per-block deletion
A deletion SHALL retire exactly one block and carry only the block ID, the placement versions the deleter saw, and the delete version. Deleting a subtree or page SHALL be expressed as one independent delete change per block, all inside one transaction. Details: §4.

#### Scenario: Subtree deletion
- **GIVEN** a block with three descendants is deleted
- **WHEN** the transaction is written
- **THEN** it contains four independent delete changes in one transaction

### Requirement: Concurrent additions to deleted subtrees
Concurrent additions to a deleted subtree MUST NOT be silently retired: a concurrent edit, move, or new child inside the subtree SHALL produce a conflict rather than silent deletion of the concurrent work. Details: §4.

#### Scenario: Concurrent child addition
- **GIVEN** device A deletes a subtree while device B adds a child inside it
- **WHEN** both are merged
- **THEN** a conflict is produced and the new child is not silently deleted

### Requirement: Tombstone retains all competing deletes
A block's tombstone SHALL record every competing delete version (sorted; the smallest by numeric version order is primary) plus the union of the deleter bases. Overlapping concurrent deletes SHALL merge by this pure union and never by delivery order. Details: §4.

#### Scenario: Delete after keep-alive resolution
- **GIVEN** a keep-alive resolution and a concurrent delete delivered after it
- **WHEN** the delete is merged
- **THEN** the delete is retained in the tombstone and not lost

### Requirement: Keep-alive resolution covers all competing deletes
An explicit structural resolution that keeps a block alive MUST cover every competing delete version it overrides. While some competing deletes are acknowledged and others are not, the retirement SHALL stay contested and be derived as a conflict. Details: §4.

#### Scenario: Partially covered deletes
- **GIVEN** two competing deletes and a resolution covering only one
- **WHEN** merge-state is derived
- **THEN** the retirement remains contested as a conflict

### Requirement: Permanent tombstone retention
Tombstones and their bases SHALL be retained permanently under the current development contract. Details: §4, §13.

#### Scenario: Old tombstone
- **GIVEN** a tombstone from long ago
- **WHEN** merge-state is compacted or rebuilt
- **THEN** the tombstone and its bases are still present

### Requirement: Field-level state values
Block data SHALL be divided into `content`, `type`, individual `props.<key>` values, and structure. A field change SHALL carry `kind`, `blockId`, `field`, `base`, `version`, `value`, and `policy`; `value` is the complete new state of the field, not a textual patch. Details: §5.

#### Scenario: Property change
- **GIVEN** a user changes `props.status` to `doing`
- **WHEN** the change is written
- **THEN** it carries the complete new value `doing`, a version, and the previous version as base

### Requirement: Only changed fields receive versions
Unchanged fields MUST NOT receive a new version. The writer SHALL determine changed fields by comparison with its editor/save base. Details: §5.

#### Scenario: One field edited
- **GIVEN** a block where only content changed since the save base
- **WHEN** it is saved
- **THEN** only the content field receives a new version

### Requirement: Classification of incoming values
For each value a reader SHALL classify the incoming version as fast-forward (every current competing version is covered by the incoming base, so it replaces them), already covered (already present or covered by history, ignored idempotently), or concurrent (neither history covers the other, so the field policy applies). Details: §5.

#### Scenario: Fast-forward
- **GIVEN** an incoming base covering all current competing versions
- **WHEN** the value arrives
- **THEN** it replaces them

#### Scenario: Concurrent
- **GIVEN** neither value history covers the other
- **WHEN** the incoming value arrives
- **THEN** the field policy is applied

### Requirement: Causality is not inferred from HLC or missing bases
HLC ordering alone MUST NOT classify a value as causally newer. A missing or unknown base MUST NOT be treated as fast-forward. Details: §5.

#### Scenario: Newer HLC, unknown base
- **GIVEN** an incoming value with a later HLC and a base unknown to the reader
- **WHEN** it is classified
- **THEN** it is not treated as fast-forward

### Requirement: Merge-state records resolutions identically
Field versions, unresolved alternatives, and equivalence relationships SHALL be part of merge-state. Once a deterministic resolution is recorded, it MUST be identical on every reader. Details: §5.

#### Scenario: Recorded resolution
- **GIVEN** a deterministic resolution recorded on one reader
- **WHEN** another reader merges the same set
- **THEN** it records the identical resolution

### Requirement: Compact merge-state retention
Merge-state SHALL carry values only for current heads; a covered (non-head) version SHALL retain only its version ID, base, and merge policy, its value payload never stored (the canonical snapshot marks it `evicted`, never a stand-in value), and no classification rule SHALL read it back. The verified journal is the only full history. Details: §5.

#### Scenario: Covered version
- **GIVEN** a version covered by a later one
- **WHEN** merge-state is snapshotted
- **THEN** the version is marked `evicted` with no value payload
- **AND** classification of later deliveries does not need its value

### Requirement: Placement versions and transaction summaries in merge-state
Placement versions SHALL keep their structural payloads (`parent`/`order`) even when covered. An applied transaction SHALL be recorded in merge-state only as a compact summary (stream, sequence, HLC key, causal parents, change count, and a content hash for same-ID-different-content fork detection), never with its changes. The causal metadata DAG still grows with history. Details: §5.

#### Scenario: Applied transaction
- **GIVEN** a transaction is applied
- **WHEN** merge-state records it
- **THEN** only the compact summary is stored and not its changes

### Requirement: Explicit content conflict resolution
A content conflict SHALL be resolved only by an explicit user resolution saved as an ordinary transaction, whose base MUST identify every version the user resolved. No automatic three-way merge SHALL be part of the saved merge protocol; a visual comparison tool MAY help produce the resolution. Details: §5.1.

#### Scenario: Resolving a conflict
- **GIVEN** two concurrent content versions
- **WHEN** the user saves a resolution
- **THEN** its base identifies both versions

### Requirement: Equivalent versions
When a resolution and another concurrent version have exactly equal values under the shared canonical domain comparison, they SHALL be equivalent. Readers MUST retain that equivalence so a later edit based on either equivalent version is classified identically. Equivalence MUST NOT rewrite the resolution or its base and MUST NOT be inferred from similarity. Details: §5.1.

#### Scenario: Exactly equal values
- **GIVEN** a resolution and a concurrent version with exactly equal values
- **WHEN** a later edit is based on either
- **THEN** it is classified identically in both cases

#### Scenario: Merely similar values
- **GIVEN** two values that are similar but not exactly equal
- **WHEN** they are compared
- **THEN** no equivalence is inferred

### Requirement: Repeated conflict after resolution
When a resolution's value differs from a concurrent version, the two SHALL form a new conflict, resolved again only by an explicit user operation. Details: §5.1.

#### Scenario: Differing resolution
- **GIVEN** a resolution and a concurrent version with different values
- **WHEN** they are merged
- **THEN** a new conflict exists that requires explicit resolution

### Requirement: Content values never discarded by LWW
`content` SHALL be one complete rich-text value using the shared block/inline schema. Concurrent content values SHALL be retained with their common base for visual resolution, and LWW MUST NOT discard a concurrent user content edit. Details: §6.

#### Scenario: Concurrent content edits
- **GIVEN** two concurrent content edits
- **WHEN** merged
- **THEN** both are retained as a conflict with their common base

### Requirement: Property merge policies
Each built-in property schema SHALL declare one policy: `conflict` (preserve concurrent values), `LWW` (select by the total order of version HLC, stream ID, transaction ID, and change index), or a named specialized policy with complete deterministic semantics. User-defined properties without a specialized schema SHALL use `conflict`. Details: §6.

#### Scenario: LWW tie
- **GIVEN** two concurrent values under LWW with equal HLC
- **WHEN** they are ordered
- **THEN** stream ID, transaction ID, and change index break the tie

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

### Requirement: Initial values and clearing
The initial version of a property, type, or content value SHALL have an empty base. Clearing a value SHALL be different from deleting its property or block. Details: §6.

#### Scenario: Clear versus delete
- **GIVEN** a property value is cleared
- **WHEN** it is saved
- **THEN** the property still exists and has a cleared value, not a deletion

### Requirement: Independent placement versions
Placement SHALL be versioned independently of content and scalar properties and carry `kind`, `blockId`, `parent`, `orderKey`, `base`, and `version`. A block SHALL have at most one applied structural parent; reference/query occurrences MUST NOT create placements. Independent placements MAY merge automatically only when the result is unambiguous. Details: §7.

#### Scenario: Reference occurrence
- **GIVEN** a block referenced from another page
- **WHEN** the reference is saved
- **THEN** no placement is created

### Requirement: Structural conflicts
Concurrent placements of the same block, delete/modify, delete/move, and any result creating a cycle MUST be represented as a structural conflict unless the schema defines a uniquely determined automatic result. A reader MUST NOT pick a winner by arrival order or local device identity. Details: §7.

#### Scenario: Concurrent moves
- **GIVEN** two devices move the same block to different parents
- **WHEN** both are merged
- **THEN** a structural conflict is represented
- **AND** no winner is chosen by arrival order or device identity

#### Scenario: Cycle
- **GIVEN** concurrent moves that would create a cycle
- **WHEN** merged
- **THEN** a structural conflict is represented

### Requirement: Structural conflict display and resolution
Where a unique common base exists, its unambiguous placement SHALL remain the displayed base state while the conflicting candidates are retained. A structural conflict SHALL be resolved by an explicit transaction whose base covers all resolved versions. Details: §7.

#### Scenario: Conflict with common base
- **GIVEN** a structural conflict with a unique common base
- **WHEN** it is displayed
- **THEN** the base placement is shown and the candidates are retained

### Requirement: Order keys
Order keys SHALL be non-empty UTF-8 strings from a restricted schema, compared by canonical byte order and then by transaction ID. IEEE floats MUST NOT be used. Equal keys on different blocks SHALL be ordered deterministically and are not by themselves a conflict. Details: §7.

#### Scenario: Equal order keys
- **GIVEN** two sibling blocks with equal order keys
- **WHEN** they are ordered
- **THEN** transaction ID breaks the tie and no conflict is raised

### Requirement: Order-key rebalancing is explicit
Rebalancing order keys SHALL require an explicit transaction and MUST NOT be a reader-local normalization. Details: §7.

#### Scenario: Crowded keys
- **GIVEN** order keys have become long
- **WHEN** a reader materializes them
- **THEN** it does not rewrite them locally

### Requirement: Stream directory layout
A stream directory SHALL be `.sync/streams/<userId>--<deviceId>/` and contain at most one current active segment and any number of immutable sealed segments. `state.json` SHALL be a mutable discovery hint and not proof. Details: §8.

#### Scenario: State hint
- **GIVEN** a `state.json` that disagrees with segments
- **WHEN** a reader verifies the stream
- **THEN** the verified segments govern and `state.json` is only a hint

### Requirement: Segment file format
A segment SHALL be UTF-8 JSONL with LF endings, one JSON object line per transaction, ending with exactly one minimal seal object serialized with the shared canonical JSON codec. Blank lines and trailing records after the seal are invalid. The same logical prefix MUST serialize to the same stored bytes. Details: §8.

#### Scenario: Trailing record
- **GIVEN** a segment with a record after the seal
- **WHEN** it is read
- **THEN** it is invalid

### Requirement: Sealed segment immutability and contiguity
Each sealed segment SHALL be immutable. Segmentation and file naming MUST NOT change logical transaction IDs or sequence, and sequence ranges MUST be contiguous within and between segments. Details: §8.

#### Scenario: Gap between segments
- **GIVEN** segments whose sequence ranges leave a gap
- **WHEN** a reader verifies the stream
- **THEN** the gap is treated as a coverage gap

### Requirement: No hash chain between segments
Order between segments SHALL be established by stream identity plus contiguous signed sequence ranges alone; there is no hash chain between segment files, and readers MUST NOT maintain one. Details: §8.

#### Scenario: Ordering segments
- **GIVEN** several sealed segments of a stream
- **WHEN** a reader orders them
- **THEN** it uses sequence ranges and not a previous-segment hash

### Requirement: No cold repacking
Cold repacking that changes sealed bytes is outside the current development contract and requires a separate protocol; readers MUST NOT silently rewrite existing segments. Details: §8.

#### Scenario: Reader and sealed bytes
- **GIVEN** a sealed segment
- **WHEN** a reader processes it
- **THEN** the stored bytes are not rewritten

### Requirement: Terminal seal record
Each segment SHALL terminate in the single seal record defined by `sync-security` §4.2–§4.3. The covered prefix SHALL consist of every transaction line including its LF terminator. `coveredBytes` and `contentHash` SHALL be derived from the verified file rather than stored in the seal. The seal envelope, signing input, canonical serialization, and exact-byte authentication rules SHALL follow `sync-security`; this capability defines the record's position and segment lifecycle. Details: §9.

#### Scenario: Terminal seal
- **GIVEN** a stored segment with transaction lines
- **WHEN** its terminal record is verified
- **THEN** it follows the seal definition in `sync-security`
- **AND** the covered prefix contains every transaction line with its LF terminator

### Requirement: Exactly one end seal in active segments
An active file SHALL hold exactly one end seal. Adding a transaction logically replaces the old seal with the new transaction line and a fresh seal covering all transactions of the active segment. Details: §9.

#### Scenario: Appending a transaction
- **GIVEN** an active segment with a seal
- **WHEN** a transaction is appended
- **THEN** the file again holds exactly one seal, covering all transactions

### Requirement: Closing a segment keeps the same bytes
A sealed segment MUST NOT change. Closing (active→sealed) SHALL be a publication step only: the sealed file carries the same bytes and same signature as the active file for one logical prefix, with no re-signing and never a fork. Active→sealed SHALL be a role of the file name, not a flag inside the seal. Details: §9.

#### Scenario: Finalization
- **GIVEN** an active segment with a valid seal
- **WHEN** it is closed
- **THEN** the sealed file has identical bytes and signature
- **AND** no new cryptographic operation occurs

### Requirement: Empty segments
The system SHALL follow the contract rule that an empty segment SHOULD NOT be published. Details: §9.

#### Scenario: No transactions
- **GIVEN** a segment with no transactions
- **WHEN** publication is considered
- **THEN** it is not published

### Requirement: Non-atomic suffix writes and outbox
A single suffix write MUST NOT be assumed atomic. The owner SHALL durably store enough outbox information to reconstruct the active segment before changing shared state. If an old/new guarantee is required, the writer SHALL use temp-file publication and atomic rename on the same filesystem. Details: §9.1.

#### Scenario: Atomic replacement needed
- **GIVEN** a writer requiring an old/new guarantee
- **WHEN** it publishes
- **THEN** it writes a temp file and atomically renames it on the same filesystem

### Requirement: Recovery after partial write
After a partial write, the owner SHALL reconstruct the exact transaction bytes, rehash, reseal, and republish its active segment. A reader MUST NOT repair, truncate, or delete the source. Details: §9.1.

#### Scenario: Torn active segment
- **GIVEN** an owner crashed mid-write
- **WHEN** it restarts
- **THEN** it reproduces the exact published bytes from the outbox, reseals, and republishes

#### Scenario: Reader sees torn file
- **GIVEN** a reader sees a partially written segment
- **WHEN** it fails verification
- **THEN** the reader does not repair, truncate, or delete it

### Requirement: Seal and segment verification on read
A reader SHALL verify the seal shape, exact covered length, seal signature over the exact covered prefix bytes, stream identity, and sequence range. A sealed segment with an invalid seal SHALL be rejected. An invalid active segment MUST NOT be applied, and previously verified local state and sealed segments SHALL be retained. Details: §9.2.

#### Scenario: Invalid active segment
- **GIVEN** an active segment with an invalid seal
- **WHEN** a reader processes it
- **THEN** it is not applied and previously verified state is retained

### Requirement: No unsigned suffix or skipped records
Readers MAY cache verification by exact source digest. They MUST NOT apply an unsigned suffix or skip a malformed transaction and continue with dependent records. Details: §9.2.

#### Scenario: Malformed transaction
- **GIVEN** a malformed transaction in a segment
- **WHEN** a reader processes it
- **THEN** it does not skip it and apply later dependent records

### Requirement: Single stream classifier
Stream-level classification (active growth, sealed spanning finalization, rotation twins, stale deliveries, gaps, and forks) SHALL use one algorithm shared by incremental synchronization, state rebuild, and full materialization. The segment codec SHALL be only a strict parser and signature verifier and never a second classifier. Details: §9.2.

#### Scenario: Same delivery, different paths
- **GIVEN** the same stream delivery
- **WHEN** processed by incremental sync and by full materialization
- **THEN** it is classified identically

### Requirement: Cached stream head identity
The derived index MAY store for every remote stream the verified head as `lastVerifiedSeq, segmentId, firstSeq, contentHash, coveredBytes, isActive`, where `contentHash` is the SHA-256 of the domain-separated exact covered prefix. These are cache entries and hints, not independent trusted state. A raw file digest MUST NOT be a signing input or stream-head identity and MAY be used only as transport/revision digest. Details: §10.

#### Scenario: Raw digest
- **GIVEN** a raw file digest
- **WHEN** a stream head identity is recorded
- **THEN** the digest is not used as the head identity

### Requirement: Regression and fork handling
While local derived state is retained, a lower sequence MUST NOT regress local state, and the same sequence with a different content hash SHALL be a fork and suspend that stream. The active→sealed transition of one logical prefix carries identical bytes and signature and is a role change, never a fork. Details: §10.

#### Scenario: Same sequence, different hash
- **GIVEN** a cached head at a sequence
- **WHEN** a delivery has the same sequence with a different content hash
- **THEN** it is a fork and the stream is suspended

#### Scenario: Stale delivery
- **GIVEN** a delivery with a lower sequence
- **WHEN** it is processed
- **THEN** local state does not regress

### Requirement: Accepting higher sequences
A higher sequence of the same segment SHALL be accepted only through the exact-prefix proof: identical segment id and first sequence, with previously covered bytes hashing to the cached content identity. A higher sequence in a new segment SHALL be accepted through the contiguous signed sequence range alone. Details: §10.

#### Scenario: Active growth
- **GIVEN** a cached head and a longer same-segment delivery whose prefix hashes to the cached identity
- **WHEN** it arrives
- **THEN** it is accepted

#### Scenario: Altered prefix
- **GIVEN** a same-segment delivery whose prefix does not hash to the cached identity
- **WHEN** it arrives
- **THEN** it is not accepted through the prefix proof

### Requirement: Idempotent re-application
Already applied transaction IDs SHALL be idempotent and MUST NOT replace newer state. Details: §10.

#### Scenario: Redelivered older transaction
- **GIVEN** an applied transaction superseded by newer state
- **WHEN** it is delivered again
- **THEN** newer state is not replaced

### Requirement: Index loss is a cache reset
Loss of the derived index SHALL be a reset of cached knowledge. A reset device MAY accept an older correctly signed shared history, as `sync-security` permits. Details: §10.

#### Scenario: Deleted index
- **GIVEN** the derived index was deleted
- **WHEN** an older correctly signed history is delivered
- **THEN** the device MAY accept it

### Requirement: Durable writer state
The owner's last sequence and head are irreplaceable local writer state and MUST NOT be stored only in the rebuildable index. The durable own head SHALL record its content identity, never a raw file digest. Details: §10.

#### Scenario: Index rebuilt
- **GIVEN** the derived index is deleted
- **WHEN** the owner writes next
- **THEN** its sequence and head come from durable writer state

### Requirement: Writer state loss
If writer state is lost, the device MUST NOT continue the old stream; it SHALL obtain a new `deviceId` and start a new stream from sequence 1. Details: §10.

#### Scenario: Lost writer state
- **GIVEN** a device lost its writer state
- **WHEN** it needs to write
- **THEN** it takes a new `deviceId` and starts at sequence 1

### Requirement: Ordinary synchronization
Ordinary synchronization SHALL exchange stream heads, transfer missing valid segments, and incrementally merge their transactions. Any future server or P2P transport MUST use the same logical transactions and seals even if framing differs. There SHALL be no `seen` fields, witness evaluations, or remote-stream exclusions. Details: §10.

#### Scenario: Future transport
- **GIVEN** a server transport with different framing
- **WHEN** it carries history
- **THEN** it carries the same logical transactions and seals

### Requirement: Cached-frontier read filter
An ordinary sync round MUST NOT re-read sealed history that cannot change the merge outcome. With a cached position, only the cached head's segment (under any file role) and later segments SHALL be fetched and verified; sealed files below it are skipped, and a stream without a cached position is read in full. This one filter is shared with warm-restart catch-up, and fork, gap, and finalization protections are unchanged. Details: §10.

#### Scenario: Warm round
- **GIVEN** a cached head in segment 5
- **WHEN** a sync round runs
- **THEN** segments 1–4 are not verified and segment 5 and later are

### Requirement: Full listing fallback
When a peer's listing contains nothing at or above the cached frontier, the reader SHALL fall back to the full listing so the delivery is classified honestly (stale/gap) instead of silently skipped. Details: §10.

#### Scenario: Listing below frontier
- **GIVEN** a peer listing with only segments below the cached frontier
- **WHEN** the round runs
- **THEN** the full listing is read and classified as stale or gap

### Requirement: Cold bootstrap by full replay
The cold bootstrap and catch-up path SHALL verify every segment file of the locally mirrored `.sync` area and replay the full accepted history through the deterministic materialization rules. Fresh devices, devices with deleted or discarded derived index, and devices whose cached state cannot be proven consistent SHALL use it, and it MUST always be able to rebuild the full state. Unsaved editing branches SHALL remain attached to their original versions. Details: §11.

#### Scenario: Fresh device
- **GIVEN** a device with no derived index
- **WHEN** it bootstraps
- **THEN** it verifies all segments and replays the full history

### Requirement: Warm restart from compact cache
A warm restart SHALL NOT replay covered history. The derived index caches compact merge-state (current heads with provenance, placements, creation/identity state, tombstones, identity conflicts, schemas, verified stream frontiers); historical version metadata and transaction summaries are NOT cached and come from the journal on demand. Details: §11.

#### Scenario: Warm bind
- **GIVEN** a consistent cache
- **WHEN** the device restarts
- **THEN** it restores cached state without replaying covered history

### Requirement: Warm cache restore conditions
The device SHALL restore cached state only when it was merged under the same schema set and covers every cached verification position (and the durable own head) contiguously. It SHALL then verify through the same single stream reader only the cached head segments (including a legal active→sealed finalization) and bytes above cached frontiers; sealed segments below a cached head MUST NOT be read. Details: §11.

#### Scenario: Schema set changed
- **GIVEN** a cache merged under a different schema set
- **WHEN** the device binds
- **THEN** the cache is not restored

### Requirement: Cache failure fails closed
Any missing, corrupt, foreign-format, schema-mismatched, or inconsistent cache, including a delivery that tops out below a cached frontier or contradicts it, SHALL fail closed to cold full replay, which reports coverage gaps. The cache is never a second authority; deleting it SHALL be safe and MUST NOT touch writer state or unsaved branches. Details: §11.

#### Scenario: Corrupt cache
- **GIVEN** a corrupt cache
- **WHEN** the device binds
- **THEN** it runs cold full replay
- **AND** writer state and unsaved branches are untouched

### Requirement: Incremental sync advances frontier
Incremental synchronization SHALL advance the verified frontier transaction by transaction, fetching, verifying, and merging only history newer than cached positions. Details: §11.

#### Scenario: Warm device sync
- **GIVEN** a warm device and new remote transactions
- **WHEN** a round runs
- **THEN** only the newer history is fetched, verified, and merged

### Requirement: Atomic incremental index update
Between rebuilds the derived index SHALL update incrementally: an applied transaction set rewrites only affected blocks' data, including a changed structure's displayed subtree, and atomically commits the corresponding integrity-verified merge-state cache updates, optionally with cached stream positions. Historical summaries are not cached. Details: §11.

#### Scenario: Update failure
- **GIVEN** an incremental update fails midway
- **WHEN** the update is rolled back
- **THEN** derived data, state cache, and positions all remain unchanged together

### Requirement: Index rebuildability
Full-table rebuilds SHALL remain for bind, recovery, and gap heal, and the whole index SHALL stay fully rebuildable from the journal. Details: §11.

#### Scenario: Rebuild
- **GIVEN** the index is discarded
- **WHEN** it is rebuilt
- **THEN** it is derived entirely from the journal

### Requirement: Durable save chain order
Writers MUST durably record the outbox entry (transaction and affected set) and own head before publishing to shared state, in order: (1) outbox and own head in `.noetec/state.sqlite`; (2) required content-addressed blobs; (3) transaction and seal appended to the `.sync` stream; (4) idempotent merge-state apply and derived index update (`.noetec/cache/index.sqlite`); (5) outbox and recovery records cleared and publication marked complete. Details: §12.

#### Scenario: Normal save
- **GIVEN** a save
- **WHEN** it runs
- **THEN** it follows outbox+own head, blobs, journal, merge+index, complete

### Requirement: Recovery after journal publication
After step 3 a crash MAY leave merge-state or the index behind the journal. Recovery SHALL resume from the durable outbox and journal and complete steps 4–5 idempotently, without losing or duplicating the transaction. Details: §12.

#### Scenario: Crash after journal append
- **GIVEN** a crash between journal publication and index update
- **WHEN** the device restarts
- **THEN** it finishes merge/index updates and cleanup idempotently

### Requirement: Completion reporting
A save SHALL be reported fully completed only after merge-state and derived index are updated and local recovery/outbox records are cleared. An intermediate failure after journal publication SHALL be reported as recovery pending, not as loss or an ordinary successful save. Details: §12.

#### Scenario: Index update failed
- **GIVEN** the journal is published but index update failed
- **WHEN** the result is reported
- **THEN** it is recovery pending

### Requirement: Atomicity determined from signed segments
A file-sync observer of `.sync` MUST use verified signed segments and transactions, not file observation order, to determine transaction atomicity. Details: §12.

#### Scenario: Files observed out of order
- **GIVEN** a file-sync tool delivers files in arbitrary order
- **WHEN** the reader determines atomicity
- **THEN** it relies on verified signed segments

### Requirement: Full retention
The system SHALL retain the complete transaction history and all tombstones. Nothing authorizes history deletion; retention epochs, GC, rebootstrap horizons, and partial replication require a separate contract. Details: §13.

#### Scenario: Old history
- **GIVEN** old transactions
- **WHEN** storage pressure exists
- **THEN** history is not deleted under this contract

### Requirement: Conformance - value merge tests
Tests MUST cover independent field edits, fast-forward, stale and concurrent values; explicit content resolution, exact-value equivalence, and descendants based on equivalent versions; repeated conflicts after a resolution with a different concurrent value; and merge commutativity, associativity, idempotence, and convergence. Details: §14.

#### Scenario: Test classes exist
- **GIVEN** the test suite
- **WHEN** reviewed against §14
- **THEN** each listed value-merge class has tests

### Requirement: Conformance - lifecycle and structure tests
Tests MUST cover creation, conversion, copy, per-block subtree deletion, and global identity collisions, plus structural conflicts, order-key ties, cycles, and delete/modify/move. Details: §14.

#### Scenario: Test classes exist
- **GIVEN** the test suite
- **WHEN** reviewed against §14
- **THEN** each listed lifecycle and structure class has tests

### Requirement: Conformance - seal tests
Tests MUST include exact-byte seal vectors (any change to any covered byte, including a Unicode normalization change, invalidates the signature; the seal is deterministic), the legal active-to-sealed transition with identical bytes and signature, and deterministic reseal with canonical stored seal bytes. Details: §14.

#### Scenario: Test classes exist
- **GIVEN** the test suite
- **WHEN** reviewed against §14
- **THEN** seal vectors, finalization, and reseal tests exist

### Requirement: Conformance - stream and recovery tests
Tests MUST cover growth, sealed spanning finalization, rotation twins, stale heads, missing middle segments, and same-sequence forks classified identically through incremental sync and full materialization; partial active writes, torn delivery, and crash recovery reproducing exact published bytes from the outbox. Details: §14.

#### Scenario: Test classes exist
- **GIVEN** the test suite
- **WHEN** reviewed against §14
- **THEN** each listed stream and recovery class has tests

### Requirement: Conformance - bootstrap, completion, and transfer tests
Tests MUST cover cold bootstrap by full replay of the verified local journal with incremental rounds advancing the cached frontier; crash recovery between journal publication and derived-state completion without losing or duplicating the transaction; and real file-based envelope transfer. Future server/P2P transports require their own conformance evidence before implementation coverage is claimed. Details: §14.

#### Scenario: Test classes exist
- **GIVEN** the test suite
- **WHEN** reviewed against §14
- **THEN** each listed bootstrap, completion, and transfer class has tests

#### Scenario: New transport
- **GIVEN** a proposed server or P2P transport
- **WHEN** implementation coverage is claimed
- **THEN** it has its own conformance evidence

### Requirement: Only the current development contract
Readers and writers SHALL support only the current development contract. Other histories, sessions, or writer-state schemas MUST NOT be translated, migrated, mixed, or partially accepted; checkpoints are outside this contract. Details: §13.

#### Scenario: Data outside the current contract
- **GIVEN** data that does not satisfy the current development contract
- **WHEN** a reader encounters it
- **THEN** it is rejected as invalid or unsupported without legacy-version classification or migration
- **AND** no part is combined with current-contract streams
