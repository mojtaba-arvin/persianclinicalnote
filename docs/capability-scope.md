# Capability scope and boundaries

## Evidence-backed concept areas

| Area | Product intent | Current implementation status |
|---|---|---|
| Consultation context | Capture context associated with a clinical consultation. | Concept only; no application implementation established. |
| Physician visit notes | Structure information into visit-note form for clinician review. | Concept only; no note schema or editor established. |
| Follow-up information | Record follow-up details in relation to visit documentation. | Concept only; workflow and data model not established. |
| Source provenance | Preserve where supplied information originated for clinician review. | Concept only; no provenance schema or UI established. |

## In scope for discovery

- Clinician documentation needs and review practices.
- The relationship between encounter context, note content, and follow-up information.
- Source attribution and correction workflows.
- Persian-language terminology, right-to-left presentation, and mixed-script requirements.
- Privacy, access, retention, audit, and integration requirements that must be resolved before handling real patient information.

## Explicit non-goals at this stage

The following are not established product capabilities and must not be inferred from the repository name or concept:

- Diagnosis, differential diagnosis, triage, risk scoring, or treatment recommendations.
- Autonomous creation, approval, signing, or modification of clinical records.
- Speech capture, ambient listening, audio recording, speech-to-text, or automatic transcription.
- A particular LLM, medical model, inference provider, or automated summarization pipeline.
- EHR, hospital information system, laboratory, pharmacy, billing, or claims integrations.
- Clinical coding, prescription generation, decision support, or patient monitoring.
- Production deployment, clinical validation, regulatory clearance, security certification, or compliance attestation.

## Safety and data boundary

The current repository is public. Do not commit patient-identifiable or otherwise confidential clinical information to Issues, pull requests, source files, fixtures, logs, screenshots, or documentation. Use synthetic examples only. Before real-data use is considered, requirements for lawful basis, consent where applicable, access control, data minimization, retention, deletion, auditability, hosting, and incident response must be designed and reviewed.

## Claim discipline

Use "planned", "hypothesized", or "to be validated" for discovery items. Use "implemented" only when code and tests demonstrate the behavior. Use "clinically validated" or compliance-related language only when appropriate independent evidence exists and is published.
