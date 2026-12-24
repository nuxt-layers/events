# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

Events is the domain capability that owns organised activities: events, occurrences, series, programme and sessions, visibility, publication, event-specific restrictions, change history, associations, coordination status, provider mappings, import and export. It does not own participants or presence (Attendance), reservations (Booking), venue suitability (Facility, Asset), place facts (Location), identity or access (IAM), policy or procedures (Policy, Workflow), commerce, timers, delivery or connectors. The design (entry *Events conceptual design* in [RESOURCES.md](RESOURCES.md)) and [CONTRACT.md](CONTRACT.md) are the records from which code is built.

### Contract obligations

- Change [CONTRACT.md](CONTRACT.md) with any public change, and keep [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json) in agreement with it.
- Keep the Booking-facing facet types and method signatures compatible.
- Do not assume a provider export beyond its published contract; keep the mappings under *Provider and consumer reconciliation* current.

### Implementation rules

- Keep the core framework-independent; Nuxt HTTP and presentation are optional parts using the same service.
- All time and calendar rules go through Clock; never use host date arithmetic or the system clock.
- PostgreSQL is mandatory; no in-memory or file substitute.
- Commit state, history, operation receipt, coordination items, evidence intent and outbox atomically; report uncertain outcomes as `unknown`.
- Never mutate a partner's records or report a partner's success as an Events success.
- Test substitutes stay under `testing` and refuse operational configuration.

### Conventions and verification

Versions are in [toolchain.json](toolchain.json). Use `server/`, `shared/` and `app/`; no `src/`. British English. Verification is defined under *Acceptance and verification* in [CONTRACT.md](CONTRACT.md).
