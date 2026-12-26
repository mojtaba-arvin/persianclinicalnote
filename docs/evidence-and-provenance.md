# Evidence and provenance

## Purpose

The accepted product concept includes preserving source provenance so a clinician can review the information associated with a clinical note. Provenance is therefore a discovery requirement, not an implemented data model.

## Questions the future design must answer

For each item of information included in a note, determine:

- What was the source: clinician-entered text, supplied document, structured input, or another approved source?
- When was it captured or supplied?
- Who supplied or edited it, and under what authenticated role?
- Was the content copied, transformed, summarized, or manually corrected?
- Can the reviewer inspect the original source or an appropriate excerpt?
- Which note version and encounter does the information relate to?
- How are corrections, conflicts, and missing source material represented?

These are design questions, not a claim that the system currently records these fields.

## Provenance principles for discovery

1. **Keep origin distinguishable.** Source material, clinician-authored text, and any future transformed text should not be silently conflated.
2. **Preserve reviewability.** A clinician should be able to understand the basis for information before deciding whether to retain it.
3. **Represent uncertainty honestly.** Missing, ambiguous, or conflicting sources should remain visible rather than being silently completed.
4. **Make edits traceable.** Future requirements should specify how corrections and note revisions are attributed and reviewed.
5. **Minimize sensitive data.** Provenance must not become an excuse to retain unnecessary source documents or duplicate patient data.

## Current status

No provenance schema, audit log, immutable history, source viewer, data-retention behavior, or source-ingestion implementation is established in this repository. Do not use real patient records in public project artifacts. Synthetic examples are the only appropriate fixtures until privacy and data-governance requirements are approved.
