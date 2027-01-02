# Design

## Context

See `proposal.md` — Why. The accepted product brief is `docs/product/local-profiles-and-cross-vault-views.md`; this change implements only its identity foundation.

The current code already has the required cryptographic building blocks: `bip39` 24-word mnemonics from 32-byte entropy, HKDF-SHA256, Ed25519, and Flutter secure storage. `UserServiceImpl` derives one vault-local key from one vault-bound seed, while `OnboardingServiceImpl` bootstraps and restores that identity. `UserRegistry` currently makes the owner user's `publicKey` double as the trusted owner key; the merged prerequisite has already normalized its envelope to the shared development marker. No profile, generation, or recovery-receipt implementation exists.

The implementation supports one active profile with multiple simultaneous vault contexts. Concurrent profile sessions and process isolation belong to #46, multiwindow behavior to #47, and aggregate projections/source editing to their own changes; they must not be pulled into this identity change.

## Goals / Non-Goals

**Goals:**

- Reuse `cryptography` and existing secure storage with deterministic, independently reproducible vectors; select the BIP39 implementation through standard-vector comparison.
- Introduce one profile root secret and explicit owner/membership/recovery key roles.
- Make current development registry provenance and generation data canonical and signed.
- Adapt current onboarding without preserving legacy behavior or doing the later session refactor.

**Non-Goals:**

- Recovery receipt, trusted-transfer, and transition file formats, which belong to #2 after the profile recovery-signing key exists.
- Operational rotation, owner replacement, re-root, later participant renaming, and identity-merge UI or request flows (#52/#53 and their follow-up changes).
- Concurrent profile sessions, multiwindow behavior, persistent profile vault catalogs, aggregate views, or calendar formats.
- New cryptographic primitives, a libsodium migration, Dart SDK/native-build upgrades, device authorization keys, or legacy compatibility shims.

## Decisions

### 1. Profile root secret and local metadata

A profile has a random local `profileId`, public local metadata including a person-facing local display name, and a 32-byte master secret. The `profileId` namespaces local storage only; it is not a vault or public global identity. The display name is local presentation, not a public synchronization identity. Restoring a phrase creates a local profile with a fresh, independently generated `profileId` and restores the same master secret. The phrase neither restores nor determines the local `profileId`. For the same vault ID and generation inputs, the restored profile derives the same public keys as the original profile.

Public profile metadata lives in the operating-system user's Noetec application data. It includes the local display name and a non-secret backup-acknowledgment flag, both local and never synchronized. A new profile starts unacknowledged and remains blocked from first-vault creation across restarts until the user confirms the phrase backup. Successful phrase restoration sets the flag immediately: entering the phrase is the backup acknowledgment, with no second reveal flow. The last selected local profile ID is separate non-secret OS-user application preference state, not vault registry or per-vault membership-file state.

The local display name is not synchronized as profile metadata, but vault creation and initial enrollment copy its current value as the default for a separate vault-scoped participant `name`, with no second mandatory naming step. The user may edit the prefilled value before creating the initial user record or join request. The copied or edited vault name is independent afterward: editing it does not rename the local profile, later local-profile renames do not rewrite signed registry records, and existing-membership restoration uses the verified registry's name rather than reinitializing it. Renaming an already established vault membership remains necessary product follow-up but is outside this change.

Ordinary startup resolves the last selected profile before any automatic vault opening and does not request its phrase again. Switching profiles uses the selected profile's retained secure-storage slot. Deleting the selected profile clears its stale last-selected value, selects another retained profile when one exists, and otherwise opens profile onboarding. This change does not introduce a persistent profile vault catalog; existing vault location/recent state is not described as profile-owned catalog state. A runtime open-vault session registry is ephemeral coordination state, not a persistent catalog.

A single serialized profile-lifecycle coordinator orders switching, deletion, and in-flight onboarding/key-use operations across all open vault contexts. Each operation is bound to its originating profile/context generation and vault context and cannot complete into a newly selected profile or another vault. Switching first prevents new operations in the old profile, completes or cancels in-flight work in every open vault without crossing contexts, confirms every unsaved branch and writer/outbox recovery state is durable, closes all active vault contexts, and clears runtime identity and derived-key providers. Only then does the new profile become active. If close, flush, or teardown of any vault context fails, switching stops before changing the active profile; the old profile and all recoverable local state remain selected. This is the minimum single-active-profile/multi-vault lifecycle, not the multi-profile/process refactor from #46.

The master secret is stored as 32 bytes encoded for a new profile-scoped `ISecureKeyStore` slot. The existing vault-seed, reverse seed-to-vault binding, and independently persisted vault-private-key slots are removed rather than migrated.

Before application implementation, compare the existing `bip39` package with `bip39_mnemonic` against published standard BIP39 vectors, exact 32-byte entropy/24-word round trips, and strict invalid-phrase behavior. Prefer `bip39_mnemonic` when those checks pass and retain `bip39` otherwise, recording the choice and evidence in the profile identity reference. The selected package converts the 32-byte entropy to and from a 24-word mnemonic. No BIP39 passphrase or separate BIP39 seed expansion is introduced: the master secret is the validated entropy itself, matching the current code's recovery model.

A new profile service owns creation, restoration, selection, secure-secret access, phrase reconstruction, and explicit local-profile/key-material deletion. `UserService` becomes the active-profile/vault membership adapter instead of the master-secret owner. Concurrent profile lifecycle is deferred to #46.

Explicitly restoring the same phrase into another local profile requires no additional duplicate-profile warning: submitting the restore flow is the consent. It creates a fresh profile ID and independent secure-storage slot without changing the original profile's slot or selection. Equal derived keys are expected only because the user explicitly supplied the same secret. A matching vault ID alone never triggers restoration, secret copying, or profile switching.

Later phrase reveal is hidden by default and requires explicit confirmation plus any configured local authentication. Copying uses a separate action and clipboard warning. Recovery phrases, master secrets, and derived private keys are excluded from logs, diagnostics, crash reports, and ordinary UI snapshots.

Before profile removal, the same serialized lifecycle boundary prevents new operations, settles or cancels in-flight work without crossing profile contexts, confirms unsaved branches and writer/outbox recovery state are durable, closes all of that profile's open vault contexts, and clears its runtime identity and derived-key providers so no loaded writer can continue signing. It neither implicitly saves nor discards unsaved edits. If close, flush, or teardown cannot confirm these outcomes, removal stops before changing metadata, selection, or secure storage. Vault folders and local writer state remain intact. There is no secret-preserving forget-only path: confirmed removal always means `delete local key material` for the selected local profile.

`delete local key material` requires its own confirmation and a loss-of-access warning scoped to that local profile; it must not imply global erasure or vault revocation. After closing the active context and before changing profile state, it persists a minimal non-secret `key-material-erasure-pending` record identifying the target local slot. If that record cannot be persisted, deletion aborts before metadata, pending-enrollment, selection, or secret changes. The pending record is not a selectable profile and grants no signing authority. Deletion then removes public metadata, pending-enrollment state, profile-list entry, and selection before attempting secure-secret erasure. If metadata or selection removal fails, erasure is not attempted and the secret remains. If metadata removal succeeded but selection failed, the outcome is not successful deletion, and a stale selected ID is reconciled to another retained profile or onboarding on startup or retry before automatic vault opening.

A pending target is never automatically activated. Secure-erasure failure is reported as incomplete deletion with retained key material, not successful deletion or a user-selected forget-only outcome. Startup or profile security retains and offers reconciliation/retry until the target slot is erased and remaining metadata/selection cleanup completes; successful completion removes the pending record without recreating an ordinary profile. Interruption after secret erasure but before final cleanup is reconciled idempotently and is not treated as a restorable keyless profile. No failure leaves a listed keyless profile. Successful deletion erases only the selected profile's secret. It does not delete vault folders, published memberships, or another profile's secret. Another local profile explicitly restored from the same phrase, another device, or an external phrase backup retains its existing derivation capability. For the deleted local profile, deriving those keys again requires explicit recovery-phrase restoration into a new local profile.

**Alternatives rejected:** a random key per vault with an encrypted keychain requires escrow and migration; one global Ed25519 key reused across vaults violates isolation; a random profile ID embedded in key derivation would make phrase-only restoration of the derivation root impossible.

### 2. Development derivation encoding

Use HKDF-SHA256 with a 32-byte output, then construct an Ed25519 key pair from that output seed. All derivations use:

```text
salt = UTF8("noetec.profile-identity")
info = lengthPrefixed(domain) || lengthPrefixed(argument)...
lengthPrefixed(value) = uint32BigEndian(byteLength(value)) || value
```

Arguments are bytes after canonical validation:

| Role | Domain | Arguments after domain |
|---|---|---|
| Owner | `noetec/owner-key` | canonical lowercase vault UUID as UTF-8 |
| Membership | `noetec/vault-key` | canonical lowercase vault UUID as UTF-8; generation as canonical unsigned decimal UTF-8 |
| Recovery signing | `noetec/recovery-key` | none |

Generation is an integer in `0 … 9007199254740991` (`2^53−1`), matching the canonical JSON safe-integer limit. Vault IDs must be canonical lowercase UUIDs in both registry and derivation inputs. Registry JSON uses a canonical integer number; HKDF input uses the same value as unsigned decimal UTF-8. Generation 0 is encoded as `0`; leading zeroes, negative values, fractions, exponent notation, strings, and values above the maximum are rejected. If `1 + max(...)` exceeds `9007199254740991`, allocation fails without wrapping or modifying the registry.

The recovery-signing key is profile-wide and independent of vault IDs and generations. Changing membership generation changes only the membership key; replacing the root secret changes all three roles.

The profile identity reference document includes fixed entropy, expected mnemonic, HKDF outputs, and Ed25519 public keys for every role, multiple vault IDs, generations 0 and 1, and the maximum generation. Ambiguous length-prefix inputs, non-canonical arguments, out-of-range generations, and allocation overflow have negative vectors.

Expected positive vectors are generated before application implementation by an independent Python reference using `pyca/cryptography` for HKDF, Ed25519, and fingerprints, with standard BIP39 vectors checking the mnemonic/entropy mapping and the procedure and command recorded alongside the reference. The application retains `cryptography` as its HKDF/Ed25519 library and is tested against those fixed outputs. Neither `design.md` nor the application under test is the source of its own expected values; no independent-reference tooling becomes an application dependency. A libsodium migration and Dart SDK/native-build changes are deferred to separate evaluation.

**Alternatives rejected:** string concatenation is ambiguous; deriving every role through the membership domain permits cross-role substitution; a vault-scoped recovery key does not match the accepted profile-wide transition chain.

### 3. Current development user registry

`users.json` uses the shared current development envelope marker `v: dev`. There are no independent component versions or skipped registry numbers. Device registries, streams, seals, and transactions retain their current development rules unless this change explicitly modifies them; invitation and join envelopes also use `v: dev`.

The profile identity and sync-security references are unversioned active documents. Format and algorithm identifiers remain explicit, but no numeric version matrix is introduced before the first release candidate.

The signed registry adds top-level `owner_public_key`. `owner_user_id` continues to identify the owner user record, but that record's `publicKey` is its current membership key and need not equal `owner_public_key`. Whole-file and user-record signatures use the separate owner private key. Device registries continue to use the user's current membership key.

The owner user's membership key rotates under the same generation and historical-key rules as every other membership key while `owner_public_key` remains the unchanged trust anchor. The obsolete `cannotRotateOwner` guard is removed for membership rotation; only trusted owner-key replacement remains a separate procedure. Owner membership rotation signs the user record and whole registry with the owner trust key, moves the old membership key into historical entries, and uses the new membership key for subsequent device-registry and stream signatures.

Each current user record adds a signed `derivation` object:

```json
{
  "scheme": "noetec.profile-hkdf-sha256",
  "generation": 0
}
```

The object is public metadata, not proof of key custody. Current authorization still requires the owner-signed record and permissions. Current generation is exactly `derivation.generation`; each historical key entry instead has a direct signed `generation` member alongside `publicKey` and `boundaries`. Historical boundary objects remain per-generation and are not redesigned here.

Current development vectors for historical records are deliberately partial: they fix the `publicKey`/`generation` members and prove their inclusion in canonical signing input. Any boundary object shown is an inherited illustrative fixture, not a newly fixed boundary encoding or a complete-conformance vector. The existing `Historical boundary encoding` open requirement remains unchanged.

Every membership public key is unique registry-wide across current and historical entries and remains associated with exactly one user ID and generation throughout retained registry history. A historical or revoked key cannot become current again, and rotation or re-invitation requires a previously unused public key. Because unchanged current development stream signatures do not carry generation, this invariant is required to make registry-based key-to-generation resolution unambiguous. An otherwise valid owner signature does not override the structural uniqueness rule.

Accepted historical entries are append-only across registry revisions: their user association, public key, generation, and boundaries cannot be removed or changed. Registry update and reconciliation paths with a retained last-accepted registry must compare the complete accepted historical entries against every successor and reject pruning or mutation even when the successor has valid owner signatures. Rejection leaves the last accepted registry in place.

Retained-state transition checks also cover accepted current and revoked keys. Replacing a current public key requires the old key to appear in that same user's historical entries at the same generation. Revocation retains the key in a terminal tombstone: the tombstone cannot be removed, reactivated, or reassigned. A successor that omits an accepted current or revoked key without its permitted historical transition, reuses it under another user or generation, or resurrects a revoked key is rejected with the last accepted registry preserved. Per-file uniqueness alone is not sufficient for these checks.

Historical user association is original authorization provenance. A future identity merge must retain the original historical records and streams under their source user IDs and represent the merged current identity with a separately specified alias/redirect mechanism. It must not move historical entries between user records. This change defines no merge operation.

A fresh client without a previously accepted revision cannot detect history omitted before its first received registry. It validates uniqueness and entries present in that registry, but absence of an entry is not evidence that the key was never authorized. This is an explicit verification limitation, not a claim that a truncated registry is conformant or that fresh clients have cross-revision proof.

File-level structural validation rejects missing or malformed required derivation fields, any separate derivation version member, non-canonical generation, duplicate current/historical generation within one user, duplicate membership public keys across current and historical entries or users, and an `owner_user_id` that does not resolve to a contained user record. The current development registry supports exactly derivation scheme `noetec.profile-hkdf-sha256` and has no separate derivation version member. Any other well-formed scheme makes the entire registry incompatible rather than disabling only one membership; readers and writers perform no algorithm guessing, fallback, or per-record bypass. Before the first RC, a different derivation scheme requires an explicit owner-approved change to the current development contract and remains invalid to existing readers. This strict handling is distinct from retaining additional unknown signed fields when forwarding records.

Local trust validation separately compares top-level `owner_public_key` with the vault's trusted binding. A mismatch is a trust failure, not a structurally incompatible file. Role validation rejects `owner_public_key` equality with any current or historical membership public key and rejects owner/membership signature substitution. Registry revision and parent ordering continue to govern accepted updates, while transition validation against retained state additionally rejects removal or mutation of accepted historical entries.

**Alternatives rejected:** putting the owner key in the owner membership record conflates rotation with trust replacement; optional derivation fields would produce an accidental hybrid within the current development contract; retaining numeric component versions would recreate the pre-release compatibility churn removed by the prerequisite. Embedding generation in stream or seal signatures is unnecessary once key reuse is prohibited and would expand this change into unrelated signing formats.

### 4. Owner creation and invitation

Owner bootstrap obtains two public keys from the active profile: the generation-independent owner key and generation-0 membership key. It creates the owner user record with derivation metadata and the default or optionally edited participant name defined above, signs with the owner key, pins the owner public key locally as before, and registers the initial device with the membership key.

On restoration, deriving an owner key that matches registry data does not establish trust by itself. Trusted owner-key replacement remains the separate strict procedure delivered with re-root (#53); an ordinary registry update cannot establish or replace the anchor.

The trusted invitation envelope uses the current development marker `v: dev` and names the vault ID and owner public key (`ok`). No fingerprint member is added. The intended owner fingerprint is deterministically derived from the decoded 32-byte owner public key as `SHA256:` followed by unpadded Base64url of its SHA-256 digest, and is displayed by the trusted-invitation UI for comparison. The participant receives the invitation through the user-selected trusted channel and establishes the vault/owner binding before presenting a join request. An invitation stored only beside or inside the shared vault remains untrusted folder content.

The development join request uses `v: dev` and exactly the members `v`, `vault`, `inv`, `sec`, `uid`, `name`, `derivation`, `key`, and `sig`. It is scoped to initial enrollment only: when created, `uid` is a fresh canonical lowercase UUID absent from the accepted registry, `name` is the participant display name initialized from the active local profile name unless optionally edited before request creation, and `derivation` contains exactly scheme `noetec.profile-hkdf-sha256` and generation 0. The owner does not recompute the participant's HKDF key; before a new authorization it validates the pending invitation and `sec`, fresh `uid`, non-empty `name`, exact generation-0 derivation metadata, public key, and proof. For a new enrollment, an existing `uid`, unsupported derivation scheme, nonzero generation, wrong secret, or invalid proof publishes no authorization and leaves the invitation pending; the exact-retry exception is defined below. Existing-user re-invitation and generation negotiation remain #52 scope; the current development join contract defines no `required generation` response or stale-generation retry.

The development join `sig` is one new proof-of-possession that replaces the previous canonical-JSON request signature rather than supplementing it. It retains the invitation-secret check and uses the same `lengthPrefixed` encoding as derivation, with Ed25519 over:

```text
lengthPrefixed(UTF8("noetec/join-proof")) ||
lengthPrefixed(UTF8(canonical lowercase vault UUID)) ||
lengthPrefixed(base64UrlDecode(owner_public_key)) ||
lengthPrefixed(UTF8(invitation_id)) ||
lengthPrefixed(base64UrlDecode(invitation_secret)) ||
lengthPrefixed(UTF8(canonical lowercase user UUID)) ||
lengthPrefixed(UTF8(display name)) ||
lengthPrefixed(UTF8(derivation.scheme)) ||
lengthPrefixed(canonical unsigned decimal UTF8(derivation.generation)) ||
lengthPrefixed(base64UrlDecode(participant public key))
```

This binds proof verification to the vault, owner, invitation and its secret, target user ID, display name, complete derivation metadata, and participant key. `invitation_id`, `display name`, and all strings are their exact current development wire values; keys and secret are validated in canonical current development form before decoding, with no Unicode normalization. Replaying or modifying any component fails verification; a valid proof alone still does not authorize enrollment.

The participant retains the exact pending development join request in profile-scoped local, non-synchronized pending-enrollment state until it resolves. This state contains no independent membership authority and is not `.noetec/identity.json`; trusted binding still comes from the invitation, and membership still comes only from the verified registry. Restart re-presents the same request rather than generating another UID. If the owner authorized it while the participant was away, verified-registry discovery resumes with device registration instead of another enrollment.

Successful device registration clears the pending request and its invitation secret once membership and trusted binding are durable. If interruption occurs after registration but before cleanup, restart uses the verified registry to avoid another enrollment/device registration and removes only the resolved pending state. A cancelled or rejected invitation can be cleared without creating membership. Before confirmed resolution, interruption preserves the exact request for retry and verified-registry recovery. Deleting the local profile and its key material removes its pending-enrollment state; it neither resolves the invitation nor creates membership.

Confirmation is retry-safe across the publication/bookkeeping gap. An existing UID rejects a different enrollment. Before changing invitation state, every retry passes the same vault/owner binding, pending-invitation, invitation-secret, and proof verification as a new request. Only then may the exact retry relax UID freshness and second-publication rules: its UID, name, derivation, and public key must exactly match the already published current non-revoked record. It publishes no second authorization and resolves the invitation as used; a mismatch or failed ordinary verification changes neither registry nor invitation. Thus a crash after registry publication but before invitation resolution is recoverable, while UID substitution and forged retries remain rejected. Concurrent valid retries still have one used-transition winner and never create another membership.

Owner creation and initial invitation use generation 0. The registry API enforces generation bounds and uniqueness plus registry-wide current/historical public-key uniqueness. Later increments and previously unused keys are reserved for operational rotation/re-invitation/merge flows.

### 5. Membership discovery and profile restoration

Profile restoration is separate from opening a vault. The phrase restores the profile master secret once into a newly created local profile with an independent local `profileId`. On opening a vault, the application:

1. establishes trusted owner binding through creation or trusted invitation, or already holds one from a separate permitted transfer/recovery path;
2. verifies the current development user registry under that owner key;
3. reads every current, non-revoked user record's derivation metadata and generation;
4. derives the expected membership public key for each candidate;
5. accepts the membership only when exactly one current, non-revoked record matches; zero matches means no discovered membership, while multiple matches stop with an explicit ambiguity error without choosing by registry order or writing membership/device/writer state, and initial enrollment is not started when one membership is already resolved;
6. resolves writer state before writing from local-copy evidence rather than profile or installation identity: valid retained state for the same membership continues only from its stored head and device/stream identity; a new device is registered only inside local vault creation/owner bootstrap or an explicit trusted restoration, invitation, or new-device recovery flow, and only with no writer state and no prior own stream; missing state with an existing own stream or unknown provenance and unusable state require explicit recovery; another identity's state produces an explicit conflict and is never overwritten. Raw copying writer state is unsupported: valid copied state retains its original stream identity and duplicate-writer/fork risk rather than gaining a fresh-device identity.

The raw unverified-registry lookup in the current `restoreFromSeed` flow is removed. A missing trusted binding remains an explicit recovery stop until #2 supplies receipts and manual trust. An unsupported derivation scheme makes the registry incompatible, so registry verification and membership discovery stop without guessing another algorithm or accepting unrelated records. Historical-only matches, revoked users, and public-key/generation mismatches fail closed for that local membership without writing membership or device state.

Restoring the phrase alone is not trusted vault-access recovery. On a fresh installation without a trusted owner binding, the application must not present an existing vault as a recovered membership or authorize participation merely because the profile can derive keys. This change's real trust-establishment paths are vault creation and trusted invitation; it adds no trusted transfer or receipt path. Until #2, other access requires a pre-existing trusted binding or a trusted invitation. The restored profile remains usable for key derivation and new vault creation, and the restoration UX must state this boundary without promising phrase-only recovery of previous vault access.

The new model neither creates nor reads `.noetec/identity.json`. Opening a vault resolves current membership solely from the active profile's derivation and the verified registry after establishing the local trusted owner binding; no public per-vault membership file acts as a cache or second source of authority. Pending-enrollment state stores only the exact request until resolution and cannot substitute for registry discovery. A legacy identity file is not imported or used as an implicit recovery path. Vault locations and recent-open state come from ordinary OS-user application preferences, not from `identity.json`.

### 6. Application integration with multi-vault runtime

Introduce the profile service before user/device/onboarding services in `configureDI()`. Startup resolves or creates one local profile before any automatic vault opening. A `ProfileSession` owns zero or more simultaneous `VaultSession` instances. Existing vault-open flows create or reuse a vault session under the active profile; no global single-active-vault contract is retained. Welcome/profile UI owns first-run phrase backup and restoration; profile security UI owns later phrase reveal. Vault creation no longer silently discards a newly generated mnemonic.

`UserService`, `RegistryService`, `TrustStore`, and runtime adapters become vault-session-scoped rather than global active-vault singletons. Each instance receives the active profile and its vault/binding context, and multiple instances coexist with independent registry caches, trust bindings, writers/outboxes, derived indexes, and unsaved state. Their cross-process and multiwindow ownership remains #46/#47. Profile switching and removal coordinate every session through the serialized coordinator: settle all old-profile operations, preserve local work in every vault, close all vault contexts, clear runtime identity/key providers, and only then activate another profile or remove profile state. Failure in any context aborts before that boundary. Recreating profile services does not by itself justify a new device when valid writer state for the same membership remains in that local copy.

This change adds no persistent mini-catalog, but it does add a runtime open-vault session registry. The same vault ID remains one logical security domain: a profile has at most one active writable binding for that ID, reopening the same logical binding is idempotent, and a second independent binding stops explicitly as a duplicate rather than creating another writer. Persistent path/bookmark catalogs, multi-copy processes, process locks, and broader cross-process lifecycle management remain deferred.

Onboarding compensation is rewritten around profile-derived public bindings and newly created device/registry files. A failed vault operation must not delete the profile root secret or a pre-existing membership. Cleanup must not restore the old vault-seed binding semantics.

### 7. Clean break and documentation

Add unversioned `profile-identity` and updated `sync-security` references. The latter explicitly carries over unchanged current development stream, seal, device registry, and verification rules while replacing key provenance and user-registry rules. No previous-format reader fallback, local seed-binding fallback, `identity.json` fallback, key import, or migration routine is added.

Storage whose security data cannot be decoded and verified as the current development contract is rejected as invalid or unsupported, without classifying it as a previous Noetec format. Development test fixtures are regenerated under the current development contract rather than translated. The pre-existing historical-boundary encoding limitation remains visible; this change does not claim independent complete conformance.

## Risks / Trade-offs

- **Master-secret compromise exposes every derivable generation** → Document that generation is authorization metadata, not a secrecy boundary; operational rotation is not presented as root compromise recovery. Re-root remains #53.
- **One OS user's unlocked session can reach the profile secret** → Preserve the accepted OS-user threat boundary and avoid claiming inter-profile cryptographic isolation under that user.
- **Canonical derivation or registry mistakes make devices disagree** → Generate byte-level vectors with an independent implementation before application code, then run the fixed vectors through the actual crypto and canonical JSON codecs.
- **Owner/membership separation could accidentally weaken registry verification** → Test wrong-role signatures, owner-key mismatch, generation tampering, revoked/historical matches, and unsigned metadata changes.
- **Removing legacy paths breaks many development fixtures** → Regenerate fixtures and update fakes directly; do not add compatibility branches that could become an implicit migration mode.
- **Derived secrets may remain in managed memory** → Clear temporary buffers on a best-effort basis, but make no unsupported zeroization guarantee.
- **Registry rollback can present older valid generations** → Retain existing monotonic registry protections and the no-freshness limitation; do not treat generation as a witness.
- **A fresh client cannot detect previously omitted history** → Require append-only transition checks wherever accepted state is retained, but document that first-seen registries provide no cross-revision completeness proof and that omitted entries cannot be reconstructed from their absence.
- **Per-file uniqueness misses cross-revision key reassignment** → Transition-check accepted current and revoked associations as well as historical entries; retain the last accepted registry on removal, reassignment, or resurrection.
- **Profile switching/removal can leave live writers, stale operations, or lost local work** → Serialize lifecycle operations with profile and vault context generations; confirm unsaved/recovery state in every open vault and close/clear all old contexts first, aborting on any failure before selection or metadata changes.
- **Multiple vault contexts can cross identity or writer operations** → Scope services and runtime state by profile plus vault/binding context, test simultaneous vault writes, and prohibit completion into another vault or profile.
- **Pending enrollment can lose its UID or repeat publication after interruption** → Retain the exact request locally without membership authority and allow retry completion only for an exact match to its published current record.
- **Multiple derived current records can make membership ambiguous** → Evaluate all candidates, require exactly one match, and stop without registry-order selection or writes.
- **Partial deletion can leave live writers, false erasure claims, or orphaned retained secrets** → Close and clear the context first, persist a non-secret key-material-erasure-pending record before profile-state changes, exclude pending targets from activation, report incomplete erasure honestly, and retain retry/reconciliation until cleanup completes; scope deletion to the selected local slot, not other same-phrase profiles or devices.
- **Repeated vault IDs provide no independent signature domain** → Treat the same vault ID as the same logical security domain because membership derivation uses it and current development seals do not add vault-ID binding. Enforce one active writable binding per vault ID within a profile and idempotent reopen in the runtime session registry; multi-copy process locking remains #46 scope.

## Migration Plan

There is no data migration. Release is a coordinated clean break: land current development vectors and codecs with the profile implementation, accept only valid current development security data and reject all other storage without legacy-format classification, recreate development vaults and fixtures, and verify that no legacy restore path remains. Rollback before merge uses ordinary PR review; no dual-format rollback or downgrade path is promised after adoption.

## Open Questions

Only deferrable presentation details remain: exact profile-onboarding copy, dialog layout, and which configured OS authentication prompt protects phrase reveal on each platform. These do not change the derivation, registry, security, or task contracts.
