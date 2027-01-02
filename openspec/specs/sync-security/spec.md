# sync-security Specification

## Purpose

Defines vault users and permissions, vault-scoped user keys, signed device registries, invitations, key rotation, segment-seal authentication, HLC drift warnings, owner trust, monotonic state, and verification failures for Noetec sync. Transaction and merge algorithms belong to the `sync-transactions` capability.

Status: ACCEPTED. Readers and writers accept only the current development contract; all other data is invalid or unsupported without legacy-version classification, migration, fallback, or source modification.

The formal normative document is `openspec/reference/sync-security.md`; section numbers cited below (for example "§4.2") refer to it. Requirements use RFC 2119 and RFC 8174 meanings.

Known open point: the concrete encoding of historical key boundaries is not yet fixed and MUST be fixed before independent implementations claim complete conformance (see "Historical boundary encoding").

Explicit limitation: the current development contract provides no freshness guarantee. See "No freshness guarantee".

## Requirements

### Requirement: Untrusted shared folder
The system SHALL treat the shared sync folder as untrusted: its contents may be read, modified, deleted, replaced, delayed, or rolled back. Private keys and local trusted state are outside this threat model. Details: reference/sync-security.md §1.

#### Scenario: Folder tampering
- **GIVEN** a shared sync folder whose contents were modified by a third party
- **WHEN** a reader processes the folder
- **THEN** only changes that pass signature and authorization verification are applied

### Requirement: Private key protection
Private keys MUST remain in secure local storage and MUST NOT be published to the shared folder or unprotected files. Details: §1.

#### Scenario: Key never in shared folder
- **WHEN** the system creates or stores a user private key
- **THEN** the key is kept in secure local storage
- **AND** it is not written to the shared sync folder or to unprotected files

### Requirement: Only authorized signed changes are applied
The system SHALL apply only signed changes from authorized users and registered devices. Missing or invalid security data MUST NOT weaken this requirement. Details: §1.

#### Scenario: Missing security data
- **GIVEN** a change whose required registry or signature is missing or invalid
- **WHEN** a reader evaluates it
- **THEN** the change is not applied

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

### Requirement: Signature scope limits
Signatures SHALL authenticate the signed bytes and their user-key holder only. They MUST NOT be treated as proof of physical device origin, delivery, freshness, completeness, or availability, and the protocol SHALL NOT provide content confidentiality. Details: §1.

#### Scenario: Signed content is readable
- **GIVEN** a correctly signed segment
- **WHEN** someone with access to the shared folder reads it
- **THEN** its content is not confidential
- **AND** the signature does not establish which physical device wrote it

### Requirement: No witnesses and accepted rollback risk
The system SHALL NOT use witnesses. A new or reset device MAY accept an outdated correctly signed history when every available shared copy has been consistently rolled back; deleting the derived index carries the same accepted risk. Details: §1, §8.

#### Scenario: Consistent rollback on a fresh device
- **GIVEN** a new device with no prior local state
- **AND** every available shared copy is consistently rolled back to an older correctly signed state
- **WHEN** the device syncs
- **THEN** it MAY accept that outdated history

### Requirement: Retained local state prevents regression
While local state is retained, already applied transactions and cached monotonic positions SHALL prevent regression to older state. Details: §1, §8.

#### Scenario: Older head offered
- **GIVEN** a reader that has applied transactions up to a newer head of a stream
- **WHEN** the shared folder presents an older head of that stream
- **THEN** the reader does not regress to the older state

### Requirement: No freshness guarantee
The system SHALL NOT guarantee detection of unwitnessed truncation, whole-stream deletion, or consistent whole-folder rollback for a reader without prior local state or after deletion of its derived index. There are no witness fields, cross-stream freshness references, dangling-witness exclusions, or witness-derived page flags. Details: §8.

#### Scenario: Whole-stream deletion
- **GIVEN** a reader without prior local state for a stream
- **WHEN** the entire stream has been deleted from the shared folder
- **THEN** the system provides no guarantee of detecting the deletion

### Requirement: One key pair per user per vault
Each user SHALL have one current Ed25519 key pair per vault, shared by that user's devices. Keys MUST NOT be reused between vaults. Public keys are 32 bytes and signatures 64 bytes, encoded as Base64url without padding. Details: §2.

#### Scenario: Same user in two vaults
- **GIVEN** a person who is a user in two vaults
- **WHEN** keys are created for each vault
- **THEN** each vault has a distinct key pair

#### Scenario: Encoding
- **WHEN** a public key or signature is serialized
- **THEN** it is a 32-byte or 64-byte Ed25519 value respectively
- **AND** it is encoded as Base64url without padding

### Requirement: Owner key is the root of trust
The owner user key SHALL be the vault root of trust, and the owner SHALL authorize users by signing their public keys and permissions. There MUST be no public participation mode. Details: §2.

#### Scenario: Unauthorized participant
- **GIVEN** a user key not signed by the owner in the user registry
- **WHEN** it contributes to the vault
- **THEN** the contribution is not accepted

### Requirement: User keys sign; devices have no keys
User keys SHALL sign segment seals and the signer's own device registry. Devices MUST NOT have independent authorization keys or device-key certificates; a device is a `deviceId` plus a signed registry record, and a physical device used by several users has a separate device ID for each user. Details: §2.

#### Scenario: Shared physical device
- **GIVEN** one physical device used by two users
- **WHEN** both register it
- **THEN** each user has a separate `deviceId` for it in that user's registry

### Requirement: Stream identity
A stream SHALL be the ordered pair `(userId, deviceId)`, and `deviceId` SHALL be unique only within its user. Details: §2.

#### Scenario: Same deviceId under two users
- **GIVEN** two users that each have a device with the same `deviceId`
- **WHEN** streams are identified
- **THEN** they are different streams because their `userId` differs

### Requirement: Canonical identities
User and device IDs MUST be canonical lowercase UUIDs, and the canonical stream string SHALL be `<userId>--<deviceId>` with exactly one separator. Parsers MUST reject ambiguous or noncanonical identities. Details: §2.

#### Scenario: Uppercase UUID
- **WHEN** a parser receives an identity with an uppercase UUID or a stream string with other than exactly one separator
- **THEN** it rejects the identity

### Requirement: Owner key establishment
The owner key SHALL be established locally at vault creation or through a trusted invitation. Shared contents MUST NOT automatically establish or replace it, and trusted owner-key state is vault-scoped and MUST NOT be synced. Details: §2.

#### Scenario: Shared folder offers a different owner key
- **GIVEN** a vault with a locally trusted owner key
- **WHEN** shared contents present a different owner key
- **THEN** the trusted owner key is not replaced

### Requirement: Owner key replacement is a separate procedure
Replacing the trusted owner key SHALL require a separate trusted vault procedure and MUST NOT occur through an ordinary user-registry update.

#### Scenario: Registry update changes owner key
- **WHEN** an ordinary user-registry update carries a different owner public key
- **THEN** the trusted owner key is not replaced

### Requirement: Vault creation
Vault creation SHALL establish the owner user, a vault-specific owner key, an initial active device, a signed user registry, and a signed device registry. Details: §3.1.

#### Scenario: New vault
- **WHEN** a vault is created
- **THEN** the owner user, owner key, initial active device, signed user registry, and signed device registry exist

### Requirement: Device active before contribution
A device MUST be active in the accepted device registry before its contributions are accepted. Details: §3.1, §7.

#### Scenario: Unregistered device writes
- **GIVEN** a device not active in the accepted device registry
- **WHEN** it publishes a stream
- **THEN** its contributions are not accepted

### Requirement: User invitation flow
Inviting a user SHALL follow this order: the owner creates an individual invitation for one participant; the participant receives it by QR code and establishes a trusted binding to the vault and owner public key; the participant presents a vault-specific public key and proves possession of its private key; the owner confirms and publishes signed authorization with permissions; the participant registers an initial device before contributing. Details: §3.2.

#### Scenario: Successful enrollment
- **GIVEN** an owner-created individual invitation
- **WHEN** the participant binds to the vault, proves key possession, the owner confirms, and the participant registers a device
- **THEN** the participant may contribute with the granted permissions

### Requirement: Invitation alone does not authorize
An invitation alone MUST NOT authorize participation, and used or cancelled invitations MUST NOT authorize another enrollment. QR encoding, request transport, and concurrent confirmation are implementation-defined subject to these outcomes. Details: §3.2.

#### Scenario: Reused invitation
- **GIVEN** an invitation that was already used or cancelled
- **WHEN** another enrollment attempts to use it
- **THEN** no authorization results

#### Scenario: Unconfirmed invitation
- **GIVEN** a participant holding an invitation the owner has not confirmed
- **WHEN** the participant contributes
- **THEN** the contribution is not accepted

### Requirement: Additional user device
An additional device of an existing user SHALL obtain the user's private key and trusted vault binding through an authorized transfer or recovery procedure, SHALL NOT require new owner authorization, and the user MUST register the device before it contributes. Details: §3.3.

#### Scenario: Second device
- **GIVEN** a user with an authorized key
- **WHEN** the user transfers the key to a new device and registers it
- **THEN** the device may contribute without new owner authorization

### Requirement: No independent device revocation
A copied user key SHALL grant the same user permissions, and independent cryptographic device revocation MUST NOT be assumed to exist. Removing a device ID is insufficient after compromise; recovery requires a verified user-key replacement. Details: §3.3.

#### Scenario: Key copied
- **GIVEN** a user key held by two devices
- **WHEN** a device ID is removed from the registry
- **THEN** the other holder of the key still has the user's permissions until the key is replaced

### Requirement: Stream storage path
Each registered device SHALL write only its own vault-wide stream under `.sync/streams/<userId>--<deviceId>/`, and the stream pair in the path MUST match the signed seal. Page paths are not signed and have no effect on stream identity. Details: §4.1.

#### Scenario: Path and seal mismatch
- **GIVEN** a segment under a stream directory whose pair differs from the stream identity verified from its content
- **WHEN** a reader verifies it
- **THEN** it is rejected

### Requirement: Seal-level signatures only
Individual transactions and blocks SHALL NOT carry separate signatures; one user key signs the segment seal covering their exact bytes. Details: §4.1.

#### Scenario: Transaction without own signature
- **GIVEN** a transaction inside a segment with a valid seal
- **WHEN** it is verified
- **THEN** no per-transaction signature is required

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

### Requirement: No Unicode normalization in signing path
The signing path SHALL NOT apply NFC or any other Unicode normalization. Two stored segments differing only in the normalization form of user content are different histories, and a seal computed over one MUST NOT verify over the other. Details: §4.3.

#### Scenario: Different normalization forms
- **GIVEN** two segments whose user content differs only in Unicode normalization form
- **WHEN** the seal of one is checked against the other
- **THEN** verification fails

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

### Requirement: User record contents
Each user record SHALL contain `userId`, display `name`, `publicKey`, `historicalKeys`, `permissions`, `updatedAt`, nullable `removedAt`, and a record signature. The owner record MUST exist and match the locally trusted owner key. Details: §5.

#### Scenario: Owner record mismatch
- **GIVEN** a user registry whose owner record key differs from the locally trusted owner key
- **WHEN** a reader verifies it
- **THEN** it is not accepted

### Requirement: Permissions vocabulary
Permissions SHALL contain only write or administrative capabilities; transport read access is not a cryptographic user permission. Unknown permissions MUST NOT grant authority. Details: §5.

#### Scenario: Unknown permission
- **GIVEN** a user record with a permission the reader does not know
- **WHEN** an operation is authorized
- **THEN** the unknown permission grants nothing

### Requirement: User revocation tombstone
A non-null `removedAt` SHALL be a revocation tombstone. Details: §5.

#### Scenario: Removed user
- **GIVEN** a user record with non-null `removedAt`
- **WHEN** that user attempts a new contribution
- **THEN** it is not accepted

### Requirement: Authorization for new contributions
New contributions SHALL require an authorized current user key and permission for the operation. Historical verification follows key history rather than current active status alone. Details: §5, §6.

#### Scenario: Missing permission
- **GIVEN** an authorized current user key lacking the permission for an operation
- **WHEN** it contributes that operation
- **THEN** the contribution is not accepted

### Requirement: Historical keys and boundaries
`historicalKeys` SHALL record previously authorized keys and the accepted history boundaries of their closed vault-wide streams. A boundary MUST identify an unambiguous sequence and segment/seal head, not merely a timestamp or page path. Details: §6.

#### Scenario: Timestamp-only boundary
- **WHEN** a boundary identifies only a timestamp or page path
- **THEN** it is not a valid historical boundary

### Requirement: Key rotation outcomes
On rotation, the owner SHALL authorize the new current key and record the old key in `historicalKeys`; every affected stream SHALL be closed at an explicit accepted sequence and final segment boundary; new contributions MUST use the new key and newly registered device IDs. Details: §6.

#### Scenario: Rotation
- **WHEN** the owner rotates a user's key
- **THEN** the old key is in `historicalKeys` with closed-stream boundaries
- **AND** subsequent contributions use the new key with new device IDs

### Requirement: Old key cannot extend closed history
Previously accepted history SHALL remain verifiable, and the old key MUST NOT extend a closed stream or create alternative history outside its accepted boundary. Details: §6.

#### Scenario: Old key writes after rotation
- **GIVEN** a closed stream of a rotated key
- **WHEN** a segment signed by the old key extends it past the boundary
- **THEN** the extension is not accepted
- **AND** history within the boundary remains verified

### Requirement: Rotation procedure is implementation-defined
The exact replacement and recovery procedure MAY be implementation-defined but MUST produce the signed authorization results of key rotation; current authorization SHALL use the new registry and key, and revocation MUST NOT destroy previously accepted history. Details: §6.

#### Scenario: Revocation
- **GIVEN** a revoked user key
- **WHEN** previously accepted history is read
- **THEN** it is still verifiable

### Requirement: Historical boundary encoding
The concrete historical-boundary encoding is an open part of this contract and MUST be fixed before independent implementations claim complete conformance. Details: §6.

#### Scenario: Conformance claim
- **GIVEN** an independent implementation
- **WHEN** it claims complete conformance
- **THEN** the historical-boundary encoding has been fixed in this contract

### Requirement: Device registry file
`.sync/devices/<userId>.json` SHALL be one user-signed JSON object per authorized user containing `v` equal to `dev`, revision, parent, `userId`, device records, and whole-file signature. Details: §7.

#### Scenario: Registry signature
- **WHEN** a device registry is verified
- **THEN** it verifies under that user's authorized current key

#### Scenario: Device registry development marker
- **WHEN** a device registry is encoded or decoded
- **THEN** its `v` member is the string `dev`
- **AND** any other marker is invalid or unsupported without migration

### Requirement: Device record contents
Each device record SHALL contain `deviceId`, display `name`, `addedAt`, `updatedAt`, nullable `removedAt`, and a record signature, and device IDs MUST be unique within that user. Details: §7.

#### Scenario: Duplicate deviceId
- **GIVEN** a device registry with two records of the same `deviceId`
- **WHEN** it is verified
- **THEN** it is not valid

### Requirement: Device registry is a strict allowlist
New contributions MUST NOT be applied unless their stream pair is active in the accepted verified registry. Missing, invalid, unknown, or revoked authorization SHALL suspend new contributions while local data and unsaved changes remain preserved. Details: §7.

#### Scenario: Revoked device
- **GIVEN** a device with non-null `removedAt`
- **WHEN** it publishes new transactions
- **THEN** they are not applied
- **AND** local data and unsaved changes are preserved

### Requirement: Registry revision ordering
Registry updates SHALL advance `revision` and `parent`. Older state MUST NOT silently replace accepted newer authorization, and conflicting updates MUST NOT automatically grant authority or undo revocation. Details: §7.

#### Scenario: Rolled-back registry
- **GIVEN** an accepted registry at a newer revision
- **WHEN** an older revision is presented
- **THEN** it does not replace the accepted state

### Requirement: Device registry does not prove origin
The registry SHALL identify declared devices, not physical origin; any holder of the current user key can declare and sign as one of that user's devices. Details: §7.

#### Scenario: Key holder declares device
- **GIVEN** a holder of a user's current key
- **WHEN** they sign as another device of that user
- **THEN** the system cannot distinguish it from the physical device

### Requirement: History verification before dependent changes
Readers MUST verify transaction parents and stream sequence links before applying dependent changes. Base references, not HLC, establish causality. Details: §8.

#### Scenario: Missing predecessor
- **GIVEN** a transaction whose parent or sequence link cannot be verified
- **WHEN** a reader processes it
- **THEN** dependent changes are not applied

### Requirement: Monotonic remote head cache
The derived index MAY cache `(lastVerifiedSeq, content identity)` per remote stream, where content identity is segment id, first sequence, covered length, and the SHA-256 of the domain-separated exact covered prefix of the verified head, never a raw file digest. While local state is retained, incoming older heads MUST NOT replace newer local state. Details: §8.

#### Scenario: Older head
- **GIVEN** a cached newer verified head
- **WHEN** an older head arrives
- **THEN** local state is not replaced

### Requirement: Fork detection
The same sequence with a different content hash SHALL be a fork and SHALL suspend acceptance of that stream. The active-to-sealed transition of one logical prefix carries identical bytes and signature and MUST be treated as a role change, not a fork. Details: §8.

#### Scenario: Divergent content
- **GIVEN** two heads with the same sequence and different content hashes
- **WHEN** a reader sees both
- **THEN** acceptance of that stream is suspended

#### Scenario: Active becomes sealed
- **GIVEN** an active segment and a sealed segment with identical bytes and signature
- **WHEN** a reader sees both
- **THEN** it is not a fork

### Requirement: Cached positions are not a security boundary
Cached monotonic positions SHALL NOT be treated as an independent security boundary after the derived index is deleted. Details: §8.

#### Scenario: Index deleted
- **GIVEN** a deleted derived index
- **WHEN** a reader rebuilds from the shared folder
- **THEN** previously cached positions are not relied on to reject older heads

### Requirement: Local writer state
The local writer's own sequence and head SHALL be irreplaceable writer state outside the derived index, and the writer MUST continue only from that head. Loss of this state requires a new device ID and a new stream rather than reuse of old sequence numbers. Details: §8.

#### Scenario: Writer state lost
- **GIVEN** a device that lost its own sequence and head state
- **WHEN** it resumes writing
- **THEN** it uses a newly registered device ID and a new stream
- **AND** it does not reuse old sequence numbers

### Requirement: Verification order
Before applying state, a reader SHALL, in this order: (1) verify the user registry under the trusted owner key; (2) verify required device registries under authorized current user keys; (3) verify segments; (4) check authorization; (5) report HLC drift; (6) check causal parents and schemas. Steps 3-6 are detailed in the following requirements. Details: §9.

#### Scenario: Registry verified first
- **GIVEN** a segment whose user registry does not verify
- **WHEN** a reader processes the vault
- **THEN** the segment is not applied

### Requirement: Segment verification step
Verification step 3 SHALL verify segment structure, the exact covered length, the seal signature over the exact covered prefix bytes, stream identity, and the sequence range. Details: §9.

#### Scenario: Wrong covered length
- **GIVEN** a segment whose covered length does not match its content
- **WHEN** a reader verifies it
- **THEN** verification fails

### Requirement: Authorization, drift, and causality steps
After segment verification a reader SHALL check user, device, key history, and operation permissions (step 4), report excessive HLC drift without excluding the transaction from merge (step 5), and check causal parents and transaction schemas before merge (step 6). Details: §9.

#### Scenario: Unauthorized operation
- **GIVEN** a verified segment containing an operation the user lacks permission for
- **WHEN** a reader checks permissions
- **THEN** the operation is not applied

### Requirement: Rejection of invalid segments
A malformed or unverifiable sealed segment SHALL reject that segment and any dependent stream suffix. An invalid active segment, including one with an invalid active seal, SHALL NOT be applied; this suspends acceptance of that active segment. Details: §9.

#### Scenario: Bad sealed segment
- **GIVEN** a stream with a sealed segment that fails verification
- **WHEN** a reader processes the stream
- **THEN** that segment and all later dependent segments are rejected

#### Scenario: Bad active segment
- **GIVEN** an active segment whose seal is invalid
- **WHEN** a reader processes it
- **THEN** the active segment is not applied

### Requirement: Rejected changes have no effect
Rejected changes MUST NOT influence merge-state or local HLC. Details: §9.

#### Scenario: Rejected future-dated change
- **GIVEN** a rejected transaction with a far-future HLC
- **WHEN** the reader updates its local HLC
- **THEN** the rejected transaction does not influence it

### Requirement: Failure reporting and source preservation
Failures MUST be reported with source and reason. Rejection MUST NOT rewrite, truncate, or delete source files. Details: §9.

#### Scenario: Rejection
- **WHEN** a segment is rejected
- **THEN** a report with source and reason is produced
- **AND** the source files are unchanged

### Requirement: Unknown signed fields retained
Unknown signed fields MUST be retained when forwarding signed records. Details: §9.

#### Scenario: Forwarding a record with unknown field
- **GIVEN** a signed record with a field the system does not know
- **WHEN** the record is forwarded
- **THEN** the unknown field is retained

### Requirement: HLC drift warning rule
Readers SHALL warn when `transaction.hlc.physicalMs > localTime + warningThreshold`, where `localTime` is the reader's wall clock in Unix milliseconds. The default `warningThreshold` is 60 000 ms and it is vault-scoped local state that MUST NOT be synced. Details: §9.1.

#### Scenario: Future-dated transaction
- **GIVEN** a transaction whose physicalMs exceeds local time plus 60 000 ms
- **WHEN** a reader evaluates it
- **THEN** a clock-integrity warning is reported with stream, transaction, and the excessive timestamp

### Requirement: Drift does not exclude history
A transaction above the drift bound and its affected content SHALL remain visible and be applied under ordinary merge rules. Drift MUST NOT exclude a stream suffix, leave causal descendants pending, or change merge-state, so that all readers converge regardless of local clocks. Details: §9.1.

#### Scenario: Future-dated transaction with descendants
- **GIVEN** a future-dated transaction and its causal descendants
- **WHEN** a reader merges
- **THEN** all are applied under ordinary merge rules and none is pending because of drift

### Requirement: Own timestamps exempt from drift warning
The local device's own stream and registry timestamps SHALL be exempt from the drift warning. Details: §9.1.

#### Scenario: Own stream
- **GIVEN** a timestamp in the reader's own stream above the bound
- **WHEN** drift is evaluated
- **THEN** no warning is reported
