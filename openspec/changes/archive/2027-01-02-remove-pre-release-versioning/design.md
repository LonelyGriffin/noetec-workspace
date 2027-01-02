# Design

## Context

See `proposal.md` — Why. Noetec is pre-alpha and its active contracts currently mix numeric envelope versions, SQLite schema numbers, versioned signing domains, schema/mapping revisions, and version-named source trees. The main normative references are `sync-security-v3.md`, `sync-transactions-v3.md`, and `content-addressed-blobs-v1.md`.

The code inventory found numeric markers in transaction/seal/registry/invitation codecs, local writer/index stores, merge-state caches, and schema declarations. Three version-named source/test trees have approximately 91 importers. Numeric markers participate in canonical signed bytes and content hashes, so this is a clean development break, not a rename-only refactor.

## Goals / Non-Goals

**Goals:**

- Make one mutable development contract the only active internal protocol target before the first RC.
- Keep explicit envelope identification where it prevents ambiguous parsing, without maintaining a component-version matrix.
- Preserve fail-closed handling of irreplaceable writer state and safe rebuild behavior for disposable caches.
- Remove version names from active code architecture and normative documentation while preserving real domain semantics.
- Make agent and contribution guidance prevent numeric version growth from returning before RC.

**Non-Goals:**

- Released-data migration, downgrade, dual readers, legacy negotiation, or a compatibility shim.
- Changing transaction merge, trust, retention, authorization, or synchronization semantics except where schema identification is simplified below.
- Removing external-standard names/versions, dependency versions, value-version IDs, registry revisions, membership generations, HLCs, UUID versions, or application package semver.
- Rewriting historical ADRs or changelog entries into a false account of what was built.
- Choosing post-RC wire versions or detailed compatibility and transition protocols.

## Decisions

### 1. One development marker, not `v1-dev`

Where a JSON envelope already needs a marker, encode exactly:

```json
"v": "dev"
```

Use this for transactions, segment seals, user/device registries, invitations, join requests, and the merge-state cache envelope. `dev` is an exact required value, not a wildcard: every envelope still undergoes strict shape and semantic validation. Other marker values make the input invalid or unsupported without identifying a legacy release.

Algorithm/format identifiers remain independent strings such as `noetec.transaction`, `noetec.segment-seal`, and `sha256`. They do not acquire numeric suffixes. The merge-state tagged-value member `{'v': value}` means “present value” and is not an envelope marker; it remains unchanged.

**Alternatives rejected:** `v1-dev` retains a fictitious numeric lineage; removing every marker would make strict envelope recognition less explicit; retaining per-component numbers preserves the churn this change removes.

### 2. Unversioned signing and derivation domains

Change active internal domains in place, for example:

```text
noetec.segment.v3\0       --> noetec.segment\0
noetec.identity.v1        --> noetec.identity
noetec/vault-key/v1       --> noetec/vault-key       (identity follow-up)
noetec/owner-key/v1       --> noetec/owner-key       (identity follow-up)
noetec/recovery-key/v1    --> noetec/recovery-key    (identity follow-up)
noetec/join-proof/v1      --> noetec/join-proof      (identity follow-up)
```

Domain separation remains mandatory; only numeric release suffixes disappear. The profile identity salt becomes `noetec.profile-identity` in the follow-up change. The derivation `scheme` identifies the algorithm suite and remains strict; its separate numeric `version` member is removed there.

Changing a domain changes derived keys, signatures, or hashes. Fixtures and trust state are recreated, never translated.

**Alternatives rejected:** retaining numeric domains until RC would leave active version policy in security-critical bytes; using one shared domain would remove necessary protocol separation.

### 3. SQLite uses zero plus structural validation

SQLite `PRAGMA user_version` cannot hold `dev`. New development writer/index databases use fixed `user_version = 0`; this value is not incremented for development schema edits.

Zero is not sufficient validation. Writer state must validate the complete required table/column order, constraints, indexes, and invariant rows needed by the current schema. Any mismatch is unusable writer state: preserve the file, stop automatic writing, and require explicit recovery. Never silently delete, recreate, or migrate it.

The derived index also validates its required structure. Because it is disposable, a mismatch may discard and rebuild the index without touching writer state, the journal, or unsaved branches. The merge-state cache envelope additionally requires `v: dev`; decode failure falls back to full verified replay.

**Alternatives rejected:** continuing to increment `user_version` preserves version churn; relying on zero without complete shape checks could accept an incompatible database; removing writer-state validation is unsafe.

### 4. Complete schema declarations replace schema/mapping revision numbers

Remove `PropertySchema.schemaVersion` and `TypeConversionMapping.mappingVersion` from the development contract. The canonical schema set compares complete declarations:

- property key;
- merge policy;
- reference behavior;
- conversion source/target;
- complete conversion semantics.

Readers with different required declarations do not share a supported schema set and must not partially apply affected changes. A semantic difference is represented by the declaration itself, not by incrementing an integer while leaving other bytes similar.

Value-version identities `(transactionId, changeIndex)`, their bases, and schema snapshots remain. They are merge data, not release format versions.

Before RC, `v: dev` plus identical declarations is not proof that caches from different builds share implementation semantics. Every change to merge semantics must update the normative description and vectors, explicitly invalidate affected development caches, rebuild derived indexes, and verify cold/warm equivalence. The tested explicit index deletion/rebuild path is used for same-declaration implementation drift; writer state is never invalidated or deleted for this reason.

**Alternatives rejected:** setting both fields to `dev` leaves redundant fields and suggests future bumping; removing schema-set comparison would allow non-convergent semantics; trusting identical declarations across builds would leave same-declaration implementation drift undetected.

### 5. Active names and references become unversioned

Rename in `repositories/noetec`:

```text
lib/systems/sync_v3_system/          --> lib/systems/sync_system/
lib/systems/stream_v3_system/        --> lib/systems/stream_system/
lib/systems/persistence_system/v3/   --> lib/systems/persistence_system/
```

Apply corresponding test/tool/integration renames and update all imports, harness names, active comments, and manual-testing paths. Do not mechanically alter value tags, fixture IDs such as `vaultId = 'v1'`, external standard names, or historical records.

Rename in `noetec-dev`:

```text
openspec/reference/sync-security-v3.md          --> openspec/reference/sync-security.md
openspec/reference/sync-transactions-v3.md      --> openspec/reference/sync-transactions.md
openspec/reference/content-addressed-blobs-v1.md --> openspec/reference/content-addressed-blobs.md
```

The profile identity follow-up uses `openspec/reference/profile-identity.md`. Preserve section anchors while removing version-qualified prose. Update every active `Details:` target, status header, architecture link, code comment, manual catalog link, and translation. Status becomes `ACCEPTED`, not `ACCEPTED (format version N)`.

### 6. Generic invalid/unsupported handling replaces legacy-version behavior

The current development contract is the only accepted contract. Arbitrary, malformed, older-development, or otherwise unsupported input receives the same external invalid/unsupported outcome without a legacy detector or migration branch. Rejection never rewrites shared source files.

Remove active compatibility-only behavior such as padded/non-URL Base64 acceptance and signed legacy invitation insertion-order acceptance. Keep strict negative tests where useful to prove that foreign input is rejected, but do not present it as a supported previous format. A leftover `identity.json` remains governed by the identity follow-up, not used as an implicit compatibility path here.

### 7. Agent and project guidance enforce the policy

Add the development-contract rule to root `AGENTS.md`, `repositories/noetec/AGENTS.md`, and `openspec/config.yaml` project context. Contribution/release documentation must state:

- change internal formats and docs in place before RC;
- do not bump or introduce numeric component versions;
- do not add migration/fallback for superseded development data;
- update fixtures, vectors, references, translations, and tests in the same coherent change;
- explicitly invalidate affected development caches and verify cold/warm equivalence whenever merge semantics change, even if declarations and `v: dev` remain identical;
- request an owner decision before introducing release versioning.

Historical ADR/changelog text may retain old names when clearly historical, but active requirements and links may not use them as the current contract.

### 8. Coordinate the identity prerequisite explicitly

Before `add-profile-derived-identity` is applied, revise its artifacts to remove security v4, the component-version table, join/invitation numeric progression, `derivation.version`, versioned domains, and versioned reference/archive tasks. Its strict unknown-scheme behavior, canonical generation, owner/membership separation, and other security semantics remain.

The prerequisite implementation and both repository PRs must complete and merge before identity application. This avoids implementing v4 code only to erase it immediately.

### 9. Post-RC compatibility direction is recorded, not implemented

The active product direction distinguishes reading old formats, activating new write semantics, and physically migrating storage. Safe additive extensions that old readers can ignore without losing convergence or security require no version bump, transition, or migration. Append-only incompatible changes may use self-describing versioned envelopes plus an authenticated capability/epoch boundary: old segments remain byte-for-byte unchanged and are verified under their original rules, while only later segments use new semantics after writers are coordinated and old clients stop.

Structural changes to stream/transaction identity or storage layout, and trust/key-derivation changes that cannot safely append a new epoch, require explicit migration with backup and coordinated writer cutover. Old history is never automatically rewritten or re-signed as a default upgrade path. This is non-normative future direction: exact release markers, capability negotiation, transition authorization, rollback protection, and mixed-device behavior require their own accepted pre-RC design.

## Risks / Trade-offs

- **Wire/domain edits invalidate signatures and hashes** → Regenerate golden bytes, signatures, content hashes, and fixtures; independently verify byte-level vectors and run complete integration tests.
- **SQLite zero can hide incompatible shapes if validation is incomplete** → Validate full required structure and invariants; writer state fails closed without deletion, while only disposable caches rebuild.
- **Removing schema/mapping numbers can miss semantic drift** → Compare complete canonical declarations and test policy, reference, and conversion-semantic mismatches; for same-declaration implementation changes, explicitly invalidate development caches and verify cold/warm equivalence rather than trusting `v: dev`.
- **A broad text sweep can corrupt unrelated version semantics** → Use an explicit exclusion inventory and manually review every match; preserve value-version IDs, present-value tags, external standards, dependencies, and historical documents.
- **Directory renames have a large import blast radius** → Perform one mechanical rename across lib/test/integration/tool, then run analyzer, lint, unit, and integration suites.
- **`dev` could be misread as accepting every development shape** → Require exact marker plus full current structure and semantics; reject everything else without fallback.
- **Temporary cross-repository documentation links can diverge** → Coordinate two PRs, verify links in both, and merge through owner review without mixing Git histories.
- **Historical references may be mistaken for active contracts** → Keep only clearly labeled historical mentions and search all active specs, architecture, comments, and manuals for stale links.

## Migration Plan

There is no data migration. Land policy/reference changes and code/fixture changes as one coherent two-repository plan with one PR per repository. Recreate development vaults, registries, signed invitations, and golden fixtures under the current development contract. Reject incompatible irreplaceable writer state without changing it; rebuild only disposable indexes/caches.

Before merge, rollback is ordinary PR review. After adoption, no dual-format downgrade is promised. `add-profile-derived-identity` remains unapplied until its artifacts are revised and this prerequisite is merged. A separate pre-RC owner decision will define release format versions and any compatibility obligations.
