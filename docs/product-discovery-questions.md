# Product discovery questions

These questions identify decisions that remain open. They are not requirements already accepted and must not be treated as implementation instructions until validated.

## Users and setting

- Which clinician roles are the first intended users?
- Which specialties, care settings, and encounter types should be considered first?
- Is the product intended for an individual clinician, a practice, or a larger organization?
- Which language(s) are used in actual notes, including mixed Persian and Latin terminology?

## Documentation workflow

- What consultation context must be captured, and at what point in the encounter?
- Which visit-note structures are used today? Do they vary by specialty or organization?
- What does follow-up information mean in each target workflow?
- Which content must remain verbatim, and which may be reorganized?
- Who reviews, edits, signs, or finalizes the record?

## Persian-language behavior

- Which Persian script conventions, spelling variants, and clinical terms are expected?
- Is right-to-left layout required throughout, and how should mixed Persian/Latin content behave?
- Which calendar, date, time, and numeral conventions are used?
- How should abbreviations, transliterations, and specialty-specific vocabulary be handled?
- What accessibility and keyboard-input requirements matter in clinical settings?

## Provenance and review

- What counts as an acceptable source for each note element?
- Should source excerpts, full documents, or metadata be retained?
- How are clinician edits and future machine-assisted transformations distinguished?
- How should conflicting, incomplete, or uncertain source information be displayed?
- What review and correction history is required?

## Privacy, security, and governance

- What data classifications and legal obligations apply in each intended jurisdiction?
- What lawful basis, consent, access-control, retention, deletion, audit, and incident-response requirements apply?
- Where may data be processed and stored?
- Which third parties, if any, may process data, and under what contractual controls?
- What security and privacy review must precede any use of real patient data?

## Integration and operations

- Are integrations required, and which systems are actually used by target users?
- What identity, availability, backup, recovery, and support expectations apply?
- What deployment model is acceptable?
- What evidence would be required before a pilot or clinical use could be considered?

## Validation

- Which measurable usability outcomes matter, and how can they be assessed without overstating clinical impact?
- Who is qualified to review terminology and note quality?
- What failure modes require the product to stop and request clinician intervention?
- What evidence would justify moving from concept to a defined implementation scope?
