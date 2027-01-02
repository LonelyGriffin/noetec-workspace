# Proposal

## Why

Noetec has not shipped a release or release candidate and has no released user data to preserve, but its development formats already carry several independent numeric versions across wire envelopes, cryptographic domains, local databases, source trees, and normative documents. This creates false compatibility obligations and substantial version-bump churn without providing a needed compatibility service.

## What Changes

- Establish one owner-approved policy for all internal Noetec protocols and formats before the first release candidate: each is a mutable development contract changed in place, with no numeric version bumps, independent component-version matrix, migration, downgrade, or legacy acceptance path.
- Where a JSON wire or cache envelope technically needs a format marker, use the single string value `"v": "dev"`; do not add per-component numeric versions. Keep algorithm identifiers such as `noetec.transaction`, `noetec.segment-seal`, `noetec.profile-hkdf-sha256`, and `sha256` distinct from release versions.
- For SQLite, where `PRAGMA user_version` is integer-only, use the fixed development value `0` together with strict structural/schema validation. Irreplaceable writer state still fails closed without deletion or migration; rebuildable caches may be discarded and rebuilt.
- Remove numeric schema/mapping revision fields where complete schema and conversion declarations already identify merge semantics. Do not remove value-version identities, registry revisions, membership generations, HLCs, external-standard versions, or dependency versions.
- Replace numeric transaction, seal, user/device registry, invitation, join, merge-state cache, and signing/derivation-domain markers with the development convention. Regenerate affected signatures, content hashes, golden bytes, and fixtures rather than translating existing data.
- Rename version-named source/test trees such as `sync_v3_system`, `stream_v3_system`, and `persistence_system/v3`, update imports and descriptive references, and remove active legacy compatibility branches that exist only for earlier development formats.
- Rename active normative references to unversioned paths, update accepted requirements and `Details:` links without changing their substantive synchronization, retention, or security semantics, and remove version-qualified status headings and scope wording.
- Record the policy in `AGENTS.md`, `repositories/noetec/AGENTS.md`, OpenSpec project context, contribution/release guidance, architecture, product direction, manual-testing documentation, and translations where applicable. Preserve genuinely historical ADR/changelog statements as history, not active contracts.
- **BREAKING:** existing development vaults, signed payloads, pending invitations, writer-state schemas, and caches that do not satisfy the current development contract are invalid or unsupported. Do not migrate or classify them as a supported legacy version; never delete irreplaceable writer state automatically.
- Treat this change as a prerequisite for `add-profile-derived-identity`: revise that unapplied change to target the same unversioned development convention instead of introducing security v4, join v3, or versioned derivation metadata.

## Owner Approval

Approved by the project owner on 2027-01-02 for implementation as the prerequisite to `add-profile-derived-identity`. Approval covers the planning artifacts and pre-RC development-contract policy, including the exact `v: dev` marker, fixed SQLite development marker with structural validation, source/reference renames, required cache invalidation, and the non-normative post-RC compatibility direction. It does not mark any capability `IMPLEMENTED` or authorize identity implementation before the prerequisite is merged.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `sync-security`: Replace numeric format markers and versioned signing domains with the development contract while preserving authorization, trust, verification, and failure semantics.
- `sync-transactions`: Replace numeric envelope/cache markers and version-qualified requirements, identify merge schemas by complete declarations, and generalize rejection of anything outside the current development contract.
- `content-addressed-blobs`: Remove format-version-qualified wording while preserving hash identity, algorithm-specific references, original-byte storage, and retention rules.
- `saved-synchronization`: Update normative references and remove version-qualified attachment-retention wording without changing observable synchronization behavior.

## Impact

- `noetec-dev`: four accepted capabilities, three existing versioned reference documents, active architecture/product documentation, root agent rules, OpenSpec project context, strict validation, and Markdown links.
- `repositories/noetec`: transaction/seal/registry/invitation codecs, signing and derivation domains, merge-state/schema declarations, SQLite writer/index stores, approximately 91 importers of version-named source trees, unit/integration/tool tests, golden vectors, fixtures, manual-testing and contributor/release documentation, and repository agent rules.
- Both repositories require their own coherent pull request. The prerequisite must be implemented and merged before applying the profile-derived identity change.
- No new runtime dependency or released-data migration is anticipated.
- Record a non-normative post-RC compatibility direction: safe additive changes need no version bump, transition, or migration; append-only incompatible changes use authenticated capability/epoch transitions while old history remains byte-for-byte verifiable; structural, trust, or identity changes require explicit migration. Automatic rewriting or re-signing of old history is not default behavior. Exact release markers and transition protocols remain a separate pre-RC owner decision.
