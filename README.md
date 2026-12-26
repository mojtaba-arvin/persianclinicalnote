# PersianClinicalNote

**Persian-language clinical documentation support for capturing consultation context, structuring physician visit notes and follow-up information, and preserving source provenance for clinician review.**

PersianClinicalNote is an early product concept for making clinical documentation easier to organize and review in Persian-language care settings. Its documented scope is deliberately narrow: consultation context, physician visit notes, follow-up information, and traceability from a note back to the information supplied for review.

This repository currently contains the inherited engineering baseline and product-discovery documentation. It does **not** establish that a clinical application, transcription system, AI model, EHR integration, or production workflow has been implemented or clinically validated.

## The problem space

Clinical encounters produce context, observations, decisions, and follow-up details that need to be recorded in a form a clinician can review. Persian-language documentation adds product questions around terminology, script direction, mixed Persian/Latin text, dates, and the way clinicians express shorthand. Those questions require research with intended users; this repository does not assume that a particular workflow or language-processing capability already works.

## Product concept

The concept has four connected areas:

1. **Consultation context** — capture the information that explains the encounter and gives the note its context.
2. **Physician visit notes** — organize visit information into a clinician-reviewable note structure.
3. **Follow-up information** — keep follow-up details associated with the relevant encounter documentation.
4. **Source provenance** — make the origin of supplied information visible so a clinician can review what supports each part of a note.

These are product goals, not a claim that these capabilities are implemented. The clinician remains responsible for reviewing and determining the accuracy and suitability of any clinical record.

## Intended audience

The accepted concept points to physicians and clinicians who review visit documentation. The exact roles, specialties, care settings, and day-to-day workflow have not yet been validated. Patient-facing access, administrative roles, and organizational workflows are not currently defined.

## Scope and boundaries

- The product is about documentation support, not diagnosis, triage, treatment selection, or autonomous clinical decisions.
- No speech recognition, ambient recording, automatic transcription, summarization model, coding engine, or medical knowledge base is established by the current evidence.
- No EHR, practice-management, laboratory, pharmacy, or health-information exchange integration is established.
- No privacy architecture, retention policy, hosting model, regulatory status, security certification, or clinical validation result is claimed.
- No real patient information should be placed in public Issues, pull requests, commits, examples, or test fixtures. Use synthetic, non-identifying examples while data-handling requirements remain undecided.

## Persian-language product questions

Persian-language support is part of the product concept, but implementation details remain open. Discovery should establish the required Persian script and right-to-left behavior, handling of mixed Persian and Latin text, clinical vocabulary and abbreviations, calendar and numeral conventions, and how clinicians correct or preserve original wording. None of these should be presented as solved until tested with representative users and data.

## Explore the documentation

- [Product overview](docs/product-overview.md)
- [Capability scope and non-goals](docs/capability-scope.md)
- [Evidence and provenance model](docs/evidence-and-provenance.md)
- [Hypothesized user journeys](docs/user-journeys.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Product positioning](docs/project-positioning.md)
- [Product documentation index](docs/product-documentation-index.md)

## Project status

<escape>**Status: product discovery and documentation.**</escape> The repository's engineering baseline, tests, and automation are inherited repository infrastructure; they are not evidence that the clinical product itself is implemented. Product claims should be updated only when supported by reviewed requirements, implementation, and relevant validation evidence.

## Repository engineering reference

This repository was initialized from a reusable engineering template. Its inherited template documentation is preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md), with the original template positioning at [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md). Repository agent guidance and the canonical Agent Skills catalog remain available in [AGENTS.md](AGENTS.md) and [.agents/skills/README.md](.agents/skills/README.md). The inherited repository-native Pending Work contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md).

The template reference describes repository engineering infrastructure only; it is not part of the clinical product's feature set.
