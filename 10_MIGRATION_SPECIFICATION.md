# SCARB Data Migration and Reconciliation Specification

**Document ID:** SCARB-MIG-001  
**Version:** 0.1

## 1. Objective

Migrate the supplied SCARB export and associated document bytes into the normalized model without silently discarding, inventing, or rewriting business history.

## 2. Pipeline

1. Land the original workbook/file set read-only with checksum and source metadata.
2. Import each sheet into typed staging tables plus a raw row snapshot.
3. Profile types, nulls, domains, duplicates, and keys.
4. Normalize identifiers and lookup aliases using visible mapping tables.
5. Load configuration/lookups, then contracts/actions, then child records.
6. Reconstruct workflow/activity history in chronological order.
7. Migrate document metadata and actual bytes when supplied.
8. Quarantine unresolved rows.
9. Reconcile counts, keys, totals, and representative records.
10. Produce a business sign-off report.

## 3. Source inventory

All 20 sheets are in scope for analysis. The primary master is `SCAContractsMasterList`; direct child relationships include comments, status history, team members, recommendations, lines of effort, and reports. Documents also require folder/path interpretation and actual file availability.

## 4. Identity strategy

- Generate target UUIDs.
- Preserve every source identifier and source-row locator in migration mapping.
- Normalize SCA Number for matching but retain the original text.
- Never reuse a malformed SCA number as a valid target identifier without approved correction.
- Maintain `migration_id_map(source_system, source_entity, source_key, target_entity, target_id)`.

## 5. Transformation rules

- Convert Excel serial dates to UTC/date values using verified field semantics.
- Convert Boolean strings and native booleans to one canonical Boolean.
- Map status ID/title through a controlled lookup and flag mismatches.
- Separate base/option period columns into rows.
- Separate financial and reporting attributes from the action aggregate.
- Convert metadata-list columns into independent lookup types/values.
- Convert parent/child form questions while preserving ordering and help text.
- Convert required-document rules; treat question `0` as provisional global/action-term scope.
- Convert same-state status records to activity events unless approved otherwise.

## 6. Known exception classes

- MIG-E001: orphan status history (22 distinct SCA numbers observed against current master).
- MIG-E002: orphan comments (3 distinct SCA numbers observed).
- MIG-E003: malformed SCA values including `null` segments.
- MIG-E004: invalid legacy previous status `1965`.
- MIG-E005: multiple active recommendations (24 contracts observed).
- MIG-E006: lookup aliases/duplicates such as MOD/MODS and BPA/IDIQ naming variants.
- MIG-E007: document folder/path cannot resolve to action.
- MIG-E008: missing actual document bytes.
- MIG-E009: unused/blank legacy fields with unclear semantics.

Each quarantine record contains raw payload, source, error codes, proposed target, confidence, owner, disposition, and approval evidence.

## 7. Reconciliation controls

- source and target count by entity and disposition;
- distinct SCA count and uniqueness;
- child-to-parent matched/orphan counts;
- status distribution and current-state comparison;
- date and cost calculations;
- document folder/item/byte counts and hashes;
- recommendations by active/effective state;
- form questions, parent relationships, and required-document rules;
- sample end-to-end 360 records across action types and statuses;
- audit of every corrective mapping.

Reconciliation categories: Migrated, Corrected with Approval, Quarantined, Excluded by Approved Scope. Total must equal source.

## 8. Migration execution modes

- dry-run: no target business writes; produces findings.
- rehearsal: disposable target environment and full reconciliation.
- initial load: approved production baseline while legacy remains authoritative.
- delta/final cutover: freeze window and changes since baseline.
- verification/read-only legacy: target becomes authoritative after sign-off.

## 9. Acceptance

- 100% of source rows have a disposition.
- No critical orphan is silently deleted.
- Current workflow state is reconciled for every migrated active action.
- Document metadata and bytes reconcile where bytes are supplied.
- Corrective mappings have owners and approval.
- Business owner signs the reconciliation report before go-live.
