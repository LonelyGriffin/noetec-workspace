# Spec Delta

## Purpose

Defines operating-system-user-local Noetec profiles, their single recoverable master secret, recovery-phrase custody, deterministic derivation of distinct vault and recovery keys, and simultaneous vault-scoped runtime contexts.

## ADDED Requirements

### Requirement: Create a local profile
The system SHALL create a Noetec profile with a random local profile ID and a new 32-byte master secret. Profiles SHALL be scoped to the operating-system user and SHALL NOT be treated as security boundaries within that user. A profile SHALL have a person-facing local display name for selection, not a global public synchronization identity.

#### Scenario: Profile created
- **WHEN** a user creates a Noetec profile
- **THEN** a new profile ID and 32-byte master secret are created
- **AND** the profile is available only through that operating-system user's local Noetec state
- **AND** its local display name is available for profile selection

### Requirement: Default vault participant names from the local profile
Vault creation and initial enrollment SHALL use the active local profile's display name as the initial participant display name without a second mandatory naming step. Before the initial user record or join request is created, the user MAY edit that value for that vault only. The resulting vault participant name and local profile name SHALL remain independent. Later renaming of an established vault membership is outside this change.

#### Scenario: Default participant name is accepted
- **GIVEN** an active local profile with display name `Personal`
- **WHEN** the user creates a vault or starts initial enrollment without editing the prefilled participant name
- **THEN** the initial user record or join request uses `Personal` as the participant display name
- **AND** no second mandatory name entry is required

#### Scenario: Default participant name is edited before publication
- **GIVEN** an active local profile with display name `Personal`
- **WHEN** the user changes the prefilled participant name to `P. Ivanov` before creating the initial user record or join request
- **THEN** that vault's initial user record or join request uses `P. Ivanov`
- **AND** the local profile display name remains `Personal`

#### Scenario: Local profile is renamed after enrollment
- **GIVEN** a vault participant name was initialized from the local profile display name
- **WHEN** the local profile display name is changed later
- **THEN** the existing signed vault user record is not rewritten

#### Scenario: Existing membership is restored
- **GIVEN** a restored profile resolves an existing membership whose local profile display name differs from the registry participant name
- **WHEN** membership discovery completes
- **THEN** the participant display name comes from the verified registry
- **AND** it is not reinitialized from the local profile display name

### Requirement: Select and reopen a local profile
The system SHALL persist the last selected profile ID locally and reopen it on ordinary startup without requesting its recovery phrase. Profile selection SHALL resolve before automatic vault opening, and switching SHALL use the selected profile's secure-storage slot. Removing the selected profile SHALL clear its stale selection.

#### Scenario: Last selected profile reopens
- **GIVEN** profile A was selected when the application closed
- **WHEN** the application starts again
- **THEN** profile A becomes active without another recovery-phrase entry
- **AND** any automatic vault opening uses profile A

#### Scenario: Selected profile is removed
- **GIVEN** selected profile A and another retained profile B
- **WHEN** A's key material is deleted
- **THEN** A's last-selected value is cleared
- **AND** B becomes selected

#### Scenario: Last retained profile is removed
- **GIVEN** profile A is the only retained local profile
- **WHEN** A's key material is deleted
- **THEN** A's last-selected value is cleared
- **AND** profile onboarding is shown

### Requirement: Profile supports multiple open vault contexts
An active profile SHALL support multiple simultaneous vault contexts with independent vault-scoped trust, registry, runtime identity, writer/outbox, derived-index, and unsaved state. Operations SHALL NOT cross vault contexts. A profile SHALL have at most one active writable binding per vault ID; reopening the same binding SHALL be idempotent.

#### Scenario: Two vaults are open simultaneously
- **GIVEN** an active profile with memberships in vaults V1 and V2
- **WHEN** both vaults are open
- **THEN** their trust, registry, writer/outbox, derived-index, and unsaved state remain independent
- **AND** both can derive keys and perform vault operations under the same active profile

#### Scenario: Operation does not cross vaults
- **GIVEN** simultaneously open vault contexts V1 and V2
- **WHEN** an operation bound to V1 completes
- **THEN** it writes no identity, writer, registry, or unsaved state into V2
- **AND** V2 remains open

#### Scenario: Close one vault context
- **GIVEN** simultaneously open vault contexts V1 and V2
- **WHEN** V1 closes safely
- **THEN** V2 remains open with its writer and unsaved state intact

#### Scenario: Reopen an existing binding
- **GIVEN** an active writable binding for vault ID V
- **WHEN** the same logical binding is opened again
- **THEN** the existing vault context is reused without another writer or device

#### Scenario: Duplicate vault ID binding
- **GIVEN** an active writable binding for vault ID V
- **WHEN** a second independent writable binding for V is requested in the same profile
- **THEN** opening stops explicitly as a duplicate
- **AND** no second writer is created

### Requirement: Profile lifecycle operations are serialized
Switching and removal SHALL be serialized with profile operations across every open vault. Old-context work SHALL stop or finish without crossing profile or vault contexts. Before activation or profile-state changes, the system SHALL preserve every vault's unsaved and writer/outbox recovery state, close all vault contexts, and clear runtime keys without implicit save/discard. Any failure SHALL abort before selection, metadata, or secret changes.

#### Scenario: Switch profiles without a phrase
- **GIVEN** retained profiles A and B with independent secure-storage slots and two open vault contexts for A
- **WHEN** the user switches from A to B
- **THEN** all A vault contexts are closed and runtime identity and derived-key providers are cleared before B becomes active
- **AND** B becomes active using its own retained secret without recovery-phrase entry
- **AND** A's secret and profile metadata remain unchanged

#### Scenario: Switch teardown fails
- **GIVEN** selected profile A with two open vault contexts and another retained profile B
- **WHEN** closing either A vault context, preserving its local work, or clearing runtime key providers fails during a switch
- **THEN** the switch stops before B becomes active
- **AND** A remains selected with its secret and profile metadata unchanged

#### Scenario: Old profile operation completes after a switch
- **GIVEN** an onboarding or key-use operation bound to profile A and vault V1 is in flight when switching to B begins
- **WHEN** that operation finishes or is cancelled during the serialized switch
- **THEN** it does not write state or establish identity in B or another vault context

#### Scenario: Active context cannot close safely
- **GIVEN** a selected profile with unsaved work or publication-recovery state in any open vault and a confirmed removal request
- **WHEN** flush, close, or runtime-key teardown fails or cannot confirm durable preservation
- **THEN** removal stops before changing profile metadata, selection, or secure storage
- **AND** unsaved edits and writer/outbox recovery state are not implicitly saved or discarded

### Requirement: Present and confirm the recovery phrase
For a newly created profile, the system SHALL encode the master secret as a 24-word BIP39 recovery phrase, explain its recovery scope, and require backup acknowledgment before the first vault is created. The acknowledgment SHALL persist in local, non-synchronized profile state across restarts. Successful recovery-phrase restoration SHALL satisfy it without a second reveal-and-acknowledgment flow.

#### Scenario: First vault before backup acknowledgment
- **WHEN** a user attempts to create a new profile's first vault before acknowledging the recovery-phrase backup
- **THEN** vault creation does not proceed

#### Scenario: Backup acknowledged
- **WHEN** the user acknowledges the displayed recovery-phrase backup
- **THEN** the profile may create its first vault
- **AND** the acknowledgment remains recorded after application restart

#### Scenario: Restart before backup acknowledgment
- **GIVEN** a new profile whose backup has not been acknowledged
- **WHEN** the application restarts and the user attempts to create its first vault
- **THEN** vault creation remains blocked

#### Scenario: Backup satisfied by restoration
- **WHEN** a user successfully restores a profile by entering its valid recovery phrase
- **THEN** no second phrase reveal and backup acknowledgment is required
- **AND** the restored profile may create its first vault

### Requirement: Restore a profile's cryptographic identity from its recovery phrase
The system SHALL create a local profile and restore the same 32-byte master secret from a valid recovery phrase. The local profile ID SHALL be generated independently and SHALL NOT be restored from or derived from the phrase. For the same derivation inputs, the restored profile SHALL produce the same owner, membership, and recovery-signing public keys as the original profile. An invalid phrase SHALL NOT create or modify a profile.

#### Scenario: Same phrase on another device
- **GIVEN** an original profile with a valid recovery phrase
- **WHEN** the user restores that phrase into a new local profile on another device
- **THEN** the restored master secret equals the original master secret
- **AND** the new local profile ID is generated independently rather than recovered from the phrase
- **AND** the same derivation inputs produce the same owner, membership, and recovery-signing public keys

#### Scenario: Invalid phrase
- **WHEN** a user submits an invalid recovery phrase
- **THEN** restoration fails without creating or modifying profile state

### Requirement: Profile phrase restoration does not restore trusted vault access
Restoring a profile phrase SHALL NOT by itself establish a trusted owner binding, present an existing vault as a recovered membership, or authorize contributions to it. Trusted vault participation SHALL require an already established trusted binding, a separate trusted invitation, or a trusted transfer/recovery procedure supplied outside this change.

#### Scenario: Existing vault without trusted binding
- **GIVEN** a profile restored from its recovery phrase and an existing vault without a locally trusted owner binding
- **WHEN** the user attempts to open that vault using only the restored profile phrase
- **THEN** the system does not establish trust from shared contents or present the vault as a recovered membership
- **AND** no membership, device, or registry state is written for that vault
- **AND** the restored profile and its key-derivation capability remain available

### Requirement: Protect the profile master secret
While a profile's local key material is retained, its master secret SHALL remain recoverable in operating-system secure storage and SHALL NOT be written to a vault, shared folder, or unprotected file. Vault private keys SHALL be derived in memory from it rather than independently persisted.

#### Scenario: Inspect vault files after key use
- **WHEN** vault owner or membership keys have been derived and used
- **THEN** neither the master secret nor a derived private key appears in vault or shared-folder files

### Requirement: Reveal the recovery phrase explicitly
The system SHALL allow an unlocked profile whose local key material is retained to reveal its original recovery phrase only after explicit confirmation and any configured local authentication. Revealing SHALL NOT rotate keys.

#### Scenario: Reveal phrase
- **WHEN** the user completes the required confirmation in profile security settings
- **THEN** the original recovery phrase is displayed without changing the master secret or derived keys

#### Scenario: Automatic display
- **WHEN** profile security settings are opened
- **THEN** the recovery phrase is not displayed without the explicit reveal action

### Requirement: Recovery secrets stay out of diagnostics
Recovery phrases, master secrets, and derived private keys MUST NOT appear in logs, diagnostics, crash reports, or ordinary UI snapshots. Clipboard export SHALL require a separate user action and warning.

#### Scenario: Reveal and copy phrase
- **WHEN** a user reveals the recovery phrase and chooses the copy action
- **THEN** the secret is not emitted to application diagnostics
- **AND** a clipboard warning is shown before export
- **AND** clipboard export occurs only through that action

### Requirement: Derive distinct key roles
The system SHALL derive owner, membership, and recovery-signing keys under distinct derivation domains. A key from one role MUST NOT be accepted for another role.

#### Scenario: Cross-role substitution
- **WHEN** a derived membership key is presented as an owner or recovery-signing key
- **THEN** role validation rejects the substitution

### Requirement: Derive vault keys deterministically
The owner key SHALL use the master secret and vault ID without a generation. The membership key SHALL additionally use the registry generation. The same inputs SHALL reproduce the same keys on every device.

#### Scenario: Restore an owner key
- **WHEN** the same profile derives an owner key for the same vault on two devices
- **THEN** both derivations produce the same key pair

#### Scenario: Change membership generation
- **WHEN** the same profile derives membership keys for one vault at generations 0 and 1
- **THEN** the membership key pairs differ
- **AND** the owner key remains unchanged

#### Scenario: Different vaults
- **WHEN** the same profile derives membership keys for two vault IDs at the same generation
- **THEN** the key pairs differ

### Requirement: Derive a profile recovery-signing key
The system SHALL derive the recovery-signing key under its own profile-level domain, independently of vault membership generations. The key SHALL change only when the profile root secret is replaced.

#### Scenario: Membership rotation
- **WHEN** a membership generation advances without replacing the profile root secret
- **THEN** the recovery-signing key remains unchanged

### Requirement: Discover profile membership
The system SHALL derive public keys identified by a verified registry's derivation metadata and match current, non-revoked records. Exactly one match SHALL resolve membership; zero matches SHALL leave it unresolved. No global public user ID SHALL be required. The system SHALL NOT create or read `.noetec/identity.json` or treat local public state as membership authority or a legacy recovery path.

#### Scenario: Legacy identity file is not a recovery path
- **GIVEN** an existing vault containing a legacy `.noetec/identity.json` and a profile opening that vault
- **WHEN** the system resolves the profile's membership
- **THEN** it uses only profile derivation and the verified registry
- **AND** it does not read the legacy file to establish membership or trust
- **AND** it does not create or update `.noetec/identity.json`

#### Scenario: Current membership found
- **WHEN** a restored profile opens a vault whose verified current user record identifies its derivation and generation
- **THEN** the derived public key resolves that user record and its user ID

#### Scenario: Unknown derivation scheme
- **GIVEN** an otherwise well-formed current development registry whose candidate record for the restored profile has an unsupported derivation scheme
- **WHEN** registry verification and automatic membership discovery evaluate that record
- **THEN** the registry is rejected as incompatible
- **AND** discovery stops without guessing another derivation, falling back to another algorithm, or accepting unrelated records from that registry

#### Scenario: Historical or revoked key only
- **WHEN** a derived key matches only a historical or revoked authorization record
- **THEN** the system does not authorize new contributions from that record

### Requirement: Membership discovery rejects ambiguity
Multiple current matches SHALL stop with an explicit ambiguity error without registry-order selection or membership, device, or writer-state writes. The system SHALL NOT initiate initial enrollment after exactly one current membership has been resolved.

#### Scenario: Multiple current memberships match
- **GIVEN** a verified registry with different current non-revoked user records whose derivation metadata identifies different generations of the same profile secret
- **WHEN** membership discovery derives keys for those records
- **THEN** more than one current record matches the profile
- **AND** discovery stops with an explicit ambiguity error instead of choosing a record by registry order
- **AND** no membership, device, or writer state is written

#### Scenario: Enrollment is not started for an existing membership
- **GIVEN** verified-registry discovery has resolved exactly one current membership for the active profile
- **WHEN** the user opens that vault
- **THEN** the system uses that membership and does not initiate initial enrollment for another user record

### Requirement: Profile secrets are not shared implicitly
Each local profile SHALL have an independent secure-storage namespace. Explicitly submitting a recovery phrase to restore another local profile is the required user confirmation; no additional duplicate-profile warning is required. A matching vault ID SHALL NOT implicitly restore a phrase, copy secret material, or switch profiles.

#### Scenario: Same phrase explicitly restored into another profile
- **GIVEN** an existing local profile A and an explicit restore action using the same recovery phrase
- **WHEN** the user submits the phrase to create local profile B
- **THEN** B receives an independently generated profile ID and secure-storage slot
- **AND** A's slot and selection state remain unchanged
- **AND** equal derivation inputs in A and B produce equal keys because the phrase was explicitly restored

#### Scenario: Same vault ID in two profiles
- **GIVEN** two profiles with local state for the same vault ID but no explicitly shared recovery phrase
- **WHEN** either profile derives vault keys
- **THEN** each derivation reads only its own profile's secure-storage slot
- **AND** no secret material is copied between profiles merely because the vault IDs match

### Requirement: Profile removal stops active key use
Before key-material deletion removes a profile, the system SHALL close all its open vault contexts and clear runtime identity and derived-key providers. After successful deletion, the removed profile SHALL NOT sign or publish new contributions. Other profiles' contexts and key material SHALL remain unaffected.

#### Scenario: Delete key material with active vaults
- **GIVEN** a selected profile with two active vaults and derived private keys loaded by their writers
- **WHEN** the user confirms `delete local key material`
- **THEN** all vault contexts are closed and runtime key providers are cleared before the secret is erased
- **AND** a subsequent write attempt in either vault does not sign or publish a contribution
- **AND** the vault folders and their local writer states remain intact

### Requirement: Delete local profile key material explicitly
Only `delete local key material` SHALL remove the selected local profile and erase its master secret after confirmation and a local loss-of-access warning. There SHALL NOT be a secret-preserving forget-only flow. Deletion SHALL remove profile metadata and pending-enrollment state without a listed keyless profile and SHALL NOT affect vault folders, published history or memberships, other profiles' secrets, or same-phrase devices and backups.

#### Scenario: Delete local key material
- **GIVEN** a local profile with a master secret and existing published memberships
- **WHEN** the user confirms `delete local key material` for that profile from profile security
- **THEN** the selected profile's master secret is erased from secure storage
- **AND** the profile-list entry, public metadata, and pending-enrollment state are removed without leaving a keyless profile
- **AND** no invitation secret or key-material-erasure-pending record remains in that local profile state
- **AND** other profiles' secrets, vault folders, and published memberships remain intact
- **AND** the deleted local profile cannot derive its previous keys again unless the phrase is explicitly restored into a new local profile

#### Scenario: Another profile has the same phrase
- **GIVEN** local profiles A and B explicitly restored from the same phrase with independent secure-storage slots
- **WHEN** key material is deleted for A
- **THEN** A's slot is erased and its runtime context remains unable to sign
- **AND** B's slot and ability to derive the same keys remain unchanged
- **AND** deletion is not reported as global erasure or membership revocation

### Requirement: Key-material deletion fails without keyless profiles
Deletion SHALL remove metadata and selection before erasure. If either fails, the secret SHALL remain and erasure SHALL NOT be attempted. If metadata was removed but selection failed, the outcome is not success and stale selection SHALL be reconciled on startup or retry. Erase failure after both SHALL be reported as incomplete deletion with retained key material, not success. No failure SHALL leave a listed keyless profile.

#### Scenario: Profile metadata removal fails
- **GIVEN** a confirmed key-material deletion whose open vault contexts have been closed
- **WHEN** profile metadata or selection removal fails
- **THEN** secure-secret erasure is not attempted
- **AND** the master secret remains in secure storage
- **AND** the failure is not reported as successful deletion

#### Scenario: Selection removal fails after metadata removal
- **GIVEN** profile metadata was removed during confirmed key-material deletion but selection removal failed
- **WHEN** deletion stops before secure-secret erasure
- **THEN** the outcome is not reported as successful deletion
- **AND** the master secret remains in secure storage
- **AND** stale selection is reconciled to another retained profile or onboarding on startup or retry before automatic vault opening

#### Scenario: Secure-secret erasure fails after profile removal
- **GIVEN** profile metadata and selection were removed during a confirmed key-material deletion
- **WHEN** secure-secret erasure fails
- **THEN** the outcome is reported as incomplete deletion with retained key material, not successful deletion
- **AND** the profile remains absent from the ordinary profile list
- **AND** the retained secret remains in its profile-scoped secure-storage slot
- **AND** its key-material-erasure-pending record remains available for retry

### Requirement: Incomplete key-material erasure remains retryable
Confirmed deletion SHALL persist a minimal non-secret `key-material-erasure-pending` record identifying the target local slot before changing profile state. The record SHALL NOT be a selectable profile or grant signing authority and SHALL survive until erasure and cleanup complete. A pending target SHALL NOT be automatically activated; startup or profile security SHALL provide reconciliation and retry.

#### Scenario: Pending record cannot be persisted
- **GIVEN** a confirmed deletion whose open vault contexts have been closed
- **WHEN** the key-material-erasure-pending record cannot be persisted
- **THEN** deletion stops before metadata, selection, pending-enrollment, or secret changes

#### Scenario: Pending target is not activated
- **GIVEN** an incomplete deletion with a retained secret and a key-material-erasure-pending record
- **WHEN** the application restarts
- **THEN** the target is not activated or used for automatic vault opening
- **AND** reconciliation retries erasure or offers an explicit retry in profile security

#### Scenario: Retry completes erasure
- **GIVEN** a retained target secret and its key-material-erasure-pending record
- **WHEN** a later erasure retry succeeds
- **THEN** remaining metadata and selection cleanup is reconciled
- **AND** the pending record is removed
- **AND** no ordinary profile entry is recreated

#### Scenario: Interruption occurs after secret erasure
- **GIVEN** the target secret was erased but interruption occurred before final cleanup
- **WHEN** startup or profile security reconciles the pending record
- **THEN** the absence of the secret is not treated as a restorable profile
- **AND** remaining metadata, selection, and pending-record cleanup completes without another profile enrollment
