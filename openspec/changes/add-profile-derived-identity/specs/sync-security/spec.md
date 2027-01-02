# Spec Delta

## ADDED Requirements

### Requirement: Owner-assigned membership key generations
Each user record SHALL have an owner-assigned `derivation.generation`, initially 0. The owner SHALL allocate a new generation as one greater than every known current or historical generation for that user when authorization replaces a key.

#### Scenario: Initial membership
- **WHEN** an owner authorizes a user's initial membership key
- **THEN** the user record has `derivation.generation` 0

#### Scenario: Duplicate generation
- **WHEN** an authorization attempts to reuse a generation already present in that user's current or historical records
- **THEN** the authorization is rejected

#### Scenario: Remove and restore membership
- **WHEN** a local profile's key material is deleted and its phrase is later restored without key rotation, re-invitation after revocation, or identity merge
- **THEN** its membership generation does not advance merely because of local restoration

### Requirement: Canonical membership generation encoding
Generation SHALL be an integer from 0 through 9007199254740991 (2^53−1). JSON SHALL encode it as a canonical safe integer; derivation inputs SHALL encode the same value as unsigned decimal UTF-8 with no leading zeroes except for `0`. An operation requiring a larger generation SHALL fail without wrapping or modifying the registry.

#### Scenario: Maximum generation
- **WHEN** a key is derived or a record is encoded at generation 9007199254740991
- **THEN** JSON and derivation input represent the same maximum safe integer
- **AND** derivation uses the decimal bytes of `9007199254740991`

#### Scenario: Generation overflow
- **GIVEN** a user whose maximum known generation is 9007199254740991
- **WHEN** an operation requires the next generation
- **THEN** the operation fails without wrapping or modifying the registry

#### Scenario: Non-canonical generation
- **WHEN** a generation is negative, above the maximum, fractional, exponent-form, string-encoded, or has a leading zero in derivation input
- **THEN** the generation is rejected

### Requirement: Unambiguous membership public key authorization
Within each accepted current development user registry, every membership public key SHALL occur at most once across all current user records and historical key entries. A key SHALL be associated with exactly one user ID and one generation throughout retained registry history and MUST NOT be reauthorized after becoming historical or revoked. Registry validation SHALL reject duplicates even when owner and record signatures are otherwise valid.

#### Scenario: Historical key assigned as current
- **GIVEN** a user's membership public key recorded in `historicalKeys` at generation 0
- **WHEN** an otherwise validly signed registry assigns the same key as current at generation 1
- **THEN** the registry is rejected

#### Scenario: Historical key repeated at another generation
- **GIVEN** a membership public key already present in a historical key entry
- **WHEN** another historical entry associates that key with a different generation
- **THEN** the registry is rejected

#### Scenario: Key shared between users
- **WHEN** a membership public key appears in the current or historical authorization of more than one user
- **THEN** the registry is rejected

### Requirement: Append-only membership history across accepted revisions
Historical membership key entries SHALL be append-only across user-registry revisions. A successor SHALL retain every accepted historical entry unchanged, including its user ID, public key, generation, and boundaries. A client with retained accepted state SHALL reject removal or mutation even when signatures are otherwise valid and SHALL retain its last accepted registry.

#### Scenario: Historical entry removed and key reassigned
- **GIVEN** a client that accepted registry revision N containing historical key K for one user at generation 0 with boundary B
- **WHEN** an otherwise validly signed successor omits that historical entry and assigns K as current at generation 1
- **THEN** the successor is rejected
- **AND** the client retains registry revision N as its last accepted registry

#### Scenario: Accepted historical entry changed
- **GIVEN** a client with a retained accepted registry containing a historical membership entry
- **WHEN** a successor changes that entry's user association, public key, generation, or boundaries
- **THEN** the successor is rejected

### Requirement: Accepted current and revoked keys cannot be reassigned
Across accepted revisions, a current or revoked membership key SHALL retain its user ID and generation. Replacing a current key SHALL record it as historical under those same values; a revoked key and its tombstone SHALL remain terminal. A client with retained accepted state SHALL reject a successor that drops, reassigns, reactivates, or reuses such a key and SHALL retain its last accepted registry.

#### Scenario: Accepted current key removed and reassigned
- **GIVEN** a client that accepted registry revision N with user U's current key K at generation 0
- **WHEN** an otherwise validly signed successor omits U and assigns K to user V
- **THEN** the successor is rejected
- **AND** the client retains registry revision N as its last accepted registry

#### Scenario: Current key replaced without historical provenance
- **GIVEN** a client that accepted user U's current key K at generation 0
- **WHEN** a successor assigns U a different current key at generation 1 but does not retain K in U's historical keys at generation 0
- **THEN** the successor is rejected

#### Scenario: Revocation tombstone removed
- **GIVEN** a client that accepted a registry containing user U's revocation tombstone with key K
- **WHEN** a successor removes that tombstone or reactivates K under any user
- **THEN** the successor is rejected
- **AND** the client retains the registry containing the tombstone

### Requirement: Historical user association remains provenance
An accepted historical entry's user ID identifies its original authorization and SHALL NOT be reassigned during identity merge. A future merge SHALL preserve the original records and use separate alias or redirect semantics. This is a future-format constraint; this change does not implement or claim to verify merge behavior.

#### Scenario: Future merge contract preserves historical provenance
- **GIVEN** an accepted historical entry under user U
- **WHEN** a future identity merge makes user V the merged current identity
- **THEN** the historical entry remains under U with the same key, generation, and boundaries
- **AND** the merge does not rewrite that historical user association

### Requirement: Fresh-client history verification is limited
A client without a prior accepted revision SHALL limit its history checks to the received registry. Absence of an entry MUST NOT be treated as proof that its key was never previously authorized or that the received history is complete.

#### Scenario: Fresh client without retained history
- **GIVEN** a client with no previously accepted revision for a vault
- **WHEN** it verifies a received current development registry
- **THEN** it checks uniqueness and historical entries present in that registry
- **AND** it does not infer from an omitted historical entry that the omitted key was never previously authorized

### Requirement: Signed derivation and generation metadata
User record signatures SHALL bind the derivation scheme, public derivation metadata, `derivation.generation`, and public key. Historical key records SHALL bind their direct `generation` member alongside `publicKey` and `boundaries`.

#### Scenario: Generation tampering
- **WHEN** a signed user record's generation or derivation metadata is changed without a valid new owner signature
- **THEN** the registry record is rejected

### Requirement: Development derivation compatibility
Every current development user record SHALL use exactly derivation scheme `noetec.profile-hkdf-sha256` with generation and without a separate derivation version member. Any other well-formed scheme SHALL make the entire registry incompatible. Readers and writers MUST NOT use algorithm guessing, fallback, partial registry acceptance, or per-record bypass. Retaining additional unknown signed fields does not make an unsupported required derivation scheme acceptable.

#### Scenario: Unsupported derivation scheme
- **GIVEN** an otherwise well-formed current development registry containing a user record whose derivation scheme is not `noetec.profile-hkdf-sha256`
- **WHEN** a reader verifies the registry
- **THEN** the registry is rejected as incompatible
- **AND** no automatic derivation fallback, algorithm guessing, or per-record bypass is attempted

#### Scenario: Derivation version member is forbidden
- **GIVEN** a current development user record whose derivation contains a separate version member
- **WHEN** a reader verifies the registry
- **THEN** the registry is rejected as structurally invalid
- **AND** the version member is not interpreted as a compatibility selector

### Requirement: Invitation proof binds enrollment context
The development join `sig` SHALL be one Ed25519 proof replacing the previous request signature. Its canonical input SHALL bind `vaultId`, `owner_public_key`, `invitation_id`, `invitation_secret`, `uid`, `name`, derivation scheme/generation, and `publicKey`. A proof for any other enrollment context SHALL be rejected.

#### Scenario: Proof replayed to another invitation
- **GIVEN** a valid proof created for one invitation
- **WHEN** the same proof is presented with a different invitation ID or secret
- **THEN** proof verification fails

#### Scenario: Proof metadata changed
- **WHEN** the vault ID, owner public key, user ID, display name, derivation scheme, generation, or participant public key differs from the proof-signed values
- **THEN** proof verification fails

### Requirement: Vault ID determines the membership-key security domain
The same profile secret, vault ID, and generation SHALL produce the same membership key. Within one profile, a vault ID SHALL identify one logical vault security domain with at most one active writable binding; reopening that binding SHALL be idempotent. Segment-seal signatures do not add a separate vault-ID isolation boundary.

#### Scenario: Repeated vault ID
- **GIVEN** one profile and two claimed vault copies with the same vault ID
- **WHEN** membership keys are derived at the same generation
- **THEN** the derived keys are identical
- **AND** the copies are not treated as independent key-isolation domains

#### Scenario: Second writable binding is rejected
- **GIVEN** an active profile with a writable binding for vault ID V
- **WHEN** a second independent writable binding for V is requested
- **THEN** the request stops as a duplicate without another writer
- **AND** reopening the existing logical binding reuses its vault context

### Requirement: Pending enrollment survives restart
The participant SHALL retain the exact pending development join request in profile-scoped, local, non-synchronized state until enrollment resolves. It SHALL NOT establish membership or trusted access and SHALL NOT be stored as `.noetec/identity.json`. Restart SHALL allow the same request to be presented again; later verified authorization SHALL resume discovery and device registration without another UID or membership.

#### Scenario: Pending enrollment survives participant restart
- **GIVEN** a participant created a development join request with UID U but the owner has not confirmed it
- **WHEN** the participant restarts before presenting the request again
- **THEN** the participant presents the same request with UID U
- **AND** no replacement UID, membership, or device is created merely because of the restart

#### Scenario: Authorization completes while participant is away
- **GIVEN** a retained pending request whose UID and generation-0 key were authorized after the participant closed the application
- **WHEN** the participant receives and verifies the updated registry
- **THEN** membership discovery resolves that authorized current record
- **AND** enrollment resumes with device registration rather than another membership request

### Requirement: Pending enrollment state is cleared on resolution and removal
Pending-enrollment state SHALL be cleared after successful device registration. A cancelled or rejected invitation SHALL allow clearing without membership. Deleting a local profile and its key material SHALL remove its pending state and invitation secret. Before confirmed resolution, retry state SHALL be preserved; crash recovery SHALL use the verified registry.

#### Scenario: Successful enrollment clears pending state
- **GIVEN** a retained pending request whose membership was authorized and whose trusted binding is durable
- **WHEN** the participant's initial device registration succeeds
- **THEN** the pending-enrollment state and its invitation secret are removed

#### Scenario: Profile removal clears pending state
- **GIVEN** a local profile with a retained pending request
- **WHEN** the profile's local key material is deleted
- **THEN** its pending-enrollment state and invitation secret are removed
- **AND** no membership is created by that cleanup

#### Scenario: Unresolved enrollment preserves retry state
- **GIVEN** a pending request whose enrollment has not reached a confirmed resolution
- **WHEN** the application restarts or an earlier attempt is interrupted
- **THEN** the exact request remains available for retry
- **AND** any later authorization is confirmed only through the verified registry

#### Scenario: Cleanup is interrupted after device registration
- **GIVEN** device registration succeeded but the application stopped before clearing pending-enrollment state
- **WHEN** the participant restarts and the verified registry confirms membership
- **THEN** enrollment and device registration are not repeated
- **AND** the resolved pending state and invitation secret are removed

### Requirement: Confirmation retry preserves single enrollment
Before changing invitation state, a retry SHALL pass the same vault/owner, pending-invitation, secret, and proof checks as a new request. It SHALL complete only when `uid`, `name`, derivation, and key exactly match the published current non-revoked record, publish no authorization, and resolve the invitation as used. Any mismatch or failed check SHALL leave registry and invitation unchanged.

#### Scenario: Exact confirmation retry after partial completion
- **GIVEN** a pending invitation whose request's UID, name, generation-0 derivation, and public key exactly match its current non-revoked user record published before an interruption
- **WHEN** the owner receives that same request again
- **THEN** no additional authorization is published
- **AND** the invitation is resolved as used

#### Scenario: Confirmation retry does not match published record
- **GIVEN** a pending invitation and an existing current record for the request's UID
- **WHEN** the request's name, derivation, or public key differs from that record
- **THEN** the retry is rejected
- **AND** neither the registry nor the invitation changes

#### Scenario: Retry with invalid secret or proof
- **GIVEN** a pending invitation and a retry whose public fields match the published current record
- **WHEN** its invitation secret or proof is invalid
- **THEN** the retry is rejected
- **AND** neither the registry nor the invitation changes

### Requirement: Fresh writer state requires an explicit trusted flow
New device registration SHALL occur only through local vault creation/owner bootstrap, explicit trusted restoration, invitation, or new-device recovery. Within that flow, absent writer state with no prior own stream MAY establish a fresh device; otherwise missing state SHALL require explicit recovery rather than being assumed fresh.

#### Scenario: Initial vault creation establishes fresh writer state
- **GIVEN** a profile creating a vault without writer state or a prior own stream
- **WHEN** local owner bootstrap establishes the initial active device
- **THEN** fresh writer state is created for that device without restoration or recovery

#### Scenario: Profile restored on another device
- **GIVEN** a user with an existing device and stream, and an explicit trusted restoration flow in a fresh local copy without writer state or a prior own stream
- **WHEN** the current membership is discovered and opened on another device
- **THEN** a new device ID is registered
- **AND** the new writer starts its own stream rather than continuing the existing device stream

#### Scenario: Missing writer state does not prove a fresh device
- **GIVEN** a local copy without writer state whose own-stream history or provenance does not establish a fresh never-published device
- **WHEN** a profile resolves its current membership in that copy
- **THEN** opening for writing stops for explicit new-device recovery
- **AND** missing state is not silently recreated as a fresh device

## MODIFIED Requirements

### Requirement: Private key protection
While retained, the profile master secret MUST remain in OS-user secure storage. Derived vault private keys SHALL exist only in memory and MUST NOT be independently persisted or published. This replaces separate per-vault seed custody with one secret whose compromise exposes all derivable memberships. Profiles within one OS user are not security boundaries.

#### Scenario: Key never in shared folder
- **WHEN** the system derives or uses an owner, membership, or recovery private key
- **THEN** the profile master secret remains in secure local storage
- **AND** neither the master secret nor a derived private key is written to a shared folder or unprotected file

#### Scenario: Master secret compromise
- **GIVEN** a compromised profile master secret
- **WHEN** an attacker derives keys for authorized vault IDs and generations
- **THEN** every such derivable membership is exposed
- **AND** membership generation alone does not restore key secrecy

### Requirement: No unsigned or legacy acceptance mode
The system MUST NOT provide an unsigned or legacy acceptance mode, and a valid signature alone MUST NOT authorize participation. Current development readers and writers SHALL accept only security data that can be decoded and verified as the current development contract. Any other storage SHALL be rejected as invalid or unsupported without classification as a legacy Noetec format, migration, key import, or file modification.

#### Scenario: Invalid or unsupported storage
- **GIVEN** storage whose security data is malformed, arbitrary, or does not use the current development format
- **WHEN** a reader attempts to open it
- **THEN** it is rejected as invalid or unsupported without identifying a legacy format
- **AND** its files are not modified
- **AND** no migration, key import, or legacy acceptance path is invoked

#### Scenario: Valid signature without authorization
- **GIVEN** a segment with a valid signature from a key that is not an authorized current or accepted historical user key
- **WHEN** a reader verifies it
- **THEN** the segment is not accepted

### Requirement: One key pair per user per vault
Each user SHALL have exactly one current profile-derived Ed25519 membership key pair per vault. The current pair is identified by `derivation.generation` and shared by that user's devices; previous generations remain in `historicalKeys`. Membership keys MUST NOT be reused between vaults. Public keys are 32 bytes and signatures 64 bytes, Base64url without padding.

#### Scenario: Same user in two vaults
- **GIVEN** a person who is a user in two vaults
- **WHEN** membership keys are derived for each vault
- **THEN** each vault has a distinct key pair

#### Scenario: Encoding
- **WHEN** a public key or signature is serialized
- **THEN** it is a 32-byte or 64-byte Ed25519 value respectively
- **AND** it is encoded as Base64url without padding

### Requirement: Owner key is the root of trust
A separate vault owner key SHALL be the vault root of trust, and the owner SHALL authorize users by signing their public keys and permissions. The owner's membership key SHALL NOT be interchangeable with the owner trust key. The registry `owner_public_key` MUST differ from every current or historical membership public key. There MUST be no public participation mode.

#### Scenario: Owner membership key changes generation
- **GIVEN** owner user membership key K0 at generation 0 and separate owner trust key O
- **WHEN** the owner authorizes membership key K1 at generation 1 without owner-key replacement
- **THEN** `owner_public_key` remains O and K0 becomes historical for the owner user at generation 0
- **AND** the user record and whole registry are signed by O
- **AND** subsequent device-registry and stream signatures use K1 rather than O

#### Scenario: Membership key used as owner trust key
- **WHEN** a registry is presented as though the owner's membership key were the separate owner trust key
- **THEN** owner-key verification does not accept that substitution

#### Scenario: Owner trust key equals a membership key
- **GIVEN** an otherwise validly signed registry whose `owner_public_key` equals any current or historical membership public key
- **WHEN** a reader validates the registry
- **THEN** the registry is rejected

#### Scenario: Unauthorized participant
- **GIVEN** a user key not signed by the owner in the user registry
- **WHEN** it contributes to the vault
- **THEN** the contribution is not accepted

### Requirement: Owner key establishment
The owner key SHALL be derived from the profile secret under the owner-key domain at vault creation or established through a trusted invitation. Shared contents MUST NOT automatically establish or replace it, and trusted owner-key state is vault-scoped and MUST NOT be synced.

#### Scenario: Owner creates a vault
- **WHEN** a profile creates a vault
- **THEN** the vault owner key is derived from the profile secret and vault ID without a membership generation
- **AND** that public key becomes the locally trusted owner key

#### Scenario: Shared folder offers a different owner key
- **GIVEN** a vault with a locally trusted owner key
- **WHEN** shared contents present a different owner key
- **THEN** the trusted owner key is not replaced

### Requirement: Owner key replacement is a separate procedure
Replacing the trusted owner key SHALL require a separate trusted vault procedure and MUST NOT occur through an ordinary user-registry update. Deriving an owner key from a profile secret SHALL NOT itself establish or replace local trust.

#### Scenario: Registry update changes owner key
- **WHEN** an ordinary user-registry update carries a different owner public key
- **THEN** the trusted owner key is not replaced

#### Scenario: Derived owner key without local trust
- **GIVEN** a restored profile that can derive the owner public key named by a vault registry but has no trusted binding for that vault
- **WHEN** the profile opens the shared vault
- **THEN** derivation alone does not establish owner trust

### Requirement: Vault creation
Vault creation SHALL establish the owner user, distinct profile-derived owner and generation-0 membership keys, an initial active device, a signed user registry, and a signed device registry. The owner record's initial display name SHALL default from the active local profile name and MAY be edited before record creation without a second mandatory naming step.

#### Scenario: New vault
- **WHEN** a profile creates a vault
- **THEN** the owner trust key and owner user's membership key are distinct derived keys
- **AND** the initial membership generation is 0
- **AND** the initial active device and signed registries exist

#### Scenario: Owner participant name defaults from the profile
- **GIVEN** an active local profile with display name `Personal`
- **WHEN** the user accepts the prefilled owner participant name while creating a vault
- **THEN** the initial owner user record has display name `Personal`
- **AND** no second mandatory name entry is required

### Requirement: User invitation flow
Initial enrollment SHALL use an individual `v: dev` invitation naming vault ID and owner key, with the derived fingerprint in trusted presentation. The participant SHALL establish trusted binding and submit a `v: dev` join request containing secret, fresh `uid`, `name`, generation-0 derivation, public key, and proof. The owner SHALL validate before authorization; the participant SHALL register a device before contributing. Existing `uid` SHALL reject new enrollment.

#### Scenario: Successful enrollment
- **GIVEN** an owner-created individual invitation
- **WHEN** the participant binds to the vault and owner key, presents its secret, fresh user ID, name, generation-0 derived key, and valid proof, the owner confirms, and the participant registers a device
- **THEN** the participant may contribute with the granted permissions

#### Scenario: Participant edits the default display name
- **GIVEN** an active local profile with display name `Personal` and a valid invitation
- **WHEN** the participant changes the prefilled name to `P. Ivanov` before creating the join request
- **THEN** the request and its proof bind `P. Ivanov` as `name`
- **AND** the local profile display name remains `Personal`
- **AND** no second mandatory name entry is required

#### Scenario: Trusted presentation shows owner fingerprint
- **GIVEN** a valid development invitation whose `ok` is a canonical 32-byte owner public key
- **WHEN** its trusted presentation is displayed
- **THEN** it shows `SHA256:` followed by unpadded Base64url of the SHA-256 digest of the decoded `ok` bytes
- **AND** no fingerprint member is added to the development invitation payload

#### Scenario: Existing user or nonzero generation
- **GIVEN** a pending invitation and a new development enrollment request whose `uid` already exists or whose generation is not 0
- **WHEN** the owner validates the request and it is not an exact retry of that invitation's already published current record
- **THEN** no authorization is published
- **AND** the invitation remains pending

#### Scenario: Wrong invitation secret
- **GIVEN** a pending invitation and a request whose secret does not match it
- **WHEN** the owner validates the request
- **THEN** no authorization is published
- **AND** the invitation remains pending

### Requirement: Invitation alone does not authorize
An invitation alone MUST NOT authorize participation. A derived public key, its derivation metadata, a valid proof-of-possession, or a used or cancelled invitation MUST NOT bypass owner confirmation. QR encoding, request transport, and concurrent confirmation remain implementation-defined subject to these outcomes.

#### Scenario: Unconfirmed invitation
- **GIVEN** a participant whose derived public key appears only in an unconfirmed invitation
- **WHEN** the participant contributes
- **THEN** the contribution is not accepted

#### Scenario: Reused invitation
- **GIVEN** an invitation that was already used or cancelled
- **WHEN** another enrollment attempts to use it
- **THEN** no authorization results

### Requirement: Additional user device
A supported additional-device onboarding flow SHALL obtain the current membership private key through profile derivation or an authorized transfer, and trusted binding through an authorized transfer or recovery procedure. It SHALL register a new device before contributing and SHALL NOT require new owner authorization. Unsupported raw writer-state copying follows the local writer-state rules instead.

#### Scenario: Second device
- **GIVEN** a user whose profile can derive the authorized current membership key
- **WHEN** the profile is restored on another device, trusted vault binding is established, and a new device is registered
- **THEN** the device may contribute as the same user without new owner authorization
- **AND** it does not continue another device's stream

### Requirement: User registry file
`.sync/users.json` SHALL be one owner-signed current development JSON object with `v: dev`, registry revision, parent revision, owner user ID, the separate owner public key, user records, and whole-file signature. The owner trust key SHALL sign the registry and user records.

#### Scenario: Registry signed by non-owner
- **GIVEN** a `.sync/users.json` not verifying under the trusted owner key
- **WHEN** a reader verifies it
- **THEN** it is not accepted

#### Scenario: Owner key does not match local trust
- **GIVEN** a registry whose separate owner public key differs from the locally trusted owner key
- **WHEN** a reader verifies it
- **THEN** the registry is not accepted

### Requirement: User record contents
Each user record SHALL contain `userId`, display `name`, current membership `publicKey`, a `derivation` object with `scheme` and `generation`, `historicalKeys`, `permissions`, `updatedAt`, nullable `removedAt`, and a record signature. `owner_user_id` MUST identify an existing user record. The owner user's membership key need not equal the top-level `owner_public_key`; local trust comparison is a separate registry-reader check.

#### Scenario: Owner membership differs from owner trust
- **GIVEN** a valid registry whose owner user has a membership key distinct from the separate owner trust key
- **WHEN** a reader verifies the registry
- **THEN** the owner record is accepted without requiring those keys to match

#### Scenario: Owner record mismatch
- **GIVEN** a user registry whose `owner_user_id` does not exactly match the `userId` of any contained user record
- **WHEN** a reader verifies it
- **THEN** the registry is not accepted

#### Scenario: Missing derivation metadata
- **WHEN** a current development user record lacks required derivation scheme, public metadata, or generation, or encodes those fields with invalid types
- **THEN** the registry is rejected as structurally invalid

### Requirement: Historical keys and boundaries
`historicalKeys` SHALL record previously authorized membership public keys, their generations, and accepted history boundaries for their closed vault-wide streams. A boundary MUST identify an unambiguous sequence and segment/seal head and SHALL be associated with exactly one generation.

#### Scenario: Timestamp-only boundary
- **GIVEN** a boundary that identifies only a timestamp or page path
- **WHEN** a reader verifies it
- **THEN** it is not a valid historical boundary

#### Scenario: Boundaries at different generations
- **GIVEN** historical authorization records for different generations with distinct public keys
- **WHEN** a reader evaluates their boundaries
- **THEN** each boundary is applied only to its associated public key and generation

### Requirement: Key rotation outcomes
On rotation, the owner SHALL authorize a previously unused current membership key at the next valid generation and record the old key and generation in `historicalKeys`; every affected stream SHALL close at an explicit accepted sequence and final segment boundary. New contributions MUST use newly registered device IDs.

#### Scenario: Rotation
- **WHEN** the owner rotates a user's membership key
- **THEN** the new record has the next valid generation
- **AND** the new public key has not appeared in any current or historical membership authorization in that vault
- **AND** the old key and generation are in `historicalKeys` with closed-stream boundaries
- **AND** subsequent contributions use the new key with new device IDs

### Requirement: Rotation procedure is implementation-defined
The exact replacement and recovery procedure MAY be implementation-defined but MUST produce the signed authorization, generation, and historical-boundary results of key rotation. Current authorization SHALL use the new generation and key; revocation MUST NOT destroy previously accepted history.

#### Scenario: Procedure skips generation
- **WHEN** a proposed rotation produces new authorization without satisfying the generation and public-key allocation and uniqueness rules
- **THEN** the rotation is not accepted as conformant

#### Scenario: Revocation
- **GIVEN** a revoked user key
- **WHEN** previously accepted history is read
- **THEN** it is still verifiable

### Requirement: Local writer state
The writer's sequence, head, and device/stream identity SHALL be irreplaceable state outside the derived index. Valid state for the same membership SHALL continue only from its stored head and identity, regardless of profile ID or installation. Lost or unusable state SHALL require explicit recovery; another identity's state SHALL NOT be overwritten. Raw copying is unsupported: valid copied state retains its original stream identity and duplicate-writer/fork risk.

#### Scenario: Valid writer state continues
- **GIVEN** a local copy with valid retained writer state for the discovered current membership
- **WHEN** the profile reopens that membership
- **THEN** the writer continues only from the retained head and stored device/stream identity
- **AND** no new device is registered merely because the profile was restored

#### Scenario: Writer state lost
- **GIVEN** a device that lost its own sequence and head state
- **WHEN** it resumes writing through explicit new-device recovery
- **THEN** it uses a newly registered device ID and a new stream
- **AND** it does not reuse old sequence numbers

#### Scenario: Copied writer state retains stream identity
- **GIVEN** valid writer state copied with a local vault copy for the same discovered membership
- **WHEN** that copy is opened
- **THEN** its stored user/device and head remain the writer identity rather than a new device being inferred from the new profile or installation
- **AND** unsupported concurrent use of the copies retains the duplicate-writer and fork risk

#### Scenario: Writer state belongs to another identity
- **GIVEN** a local copy whose writer state identifies a different user or device membership
- **WHEN** a profile resolves its current membership in that copy
- **THEN** it does not overwrite the existing writer state or continue that identity's stream
- **AND** opening for writing stops with an explicit identity conflict
