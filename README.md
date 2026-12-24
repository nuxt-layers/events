# Events

*Developed with AI assistance under the Nuxt Layers development protocol (the *Development protocol* entry in [RESOURCES.md](RESOURCES.md)).*

Events is the authoritative source for organised activities: what is planned, when, where, what the programme is, who may see it and what has changed.

This repository contains the target contract and declarations only, without implementation or release.

## Capabilities

- One-off, multi-day, all-day, online, physical and hybrid events, with drafts, publication and withdrawal.
- Recurring series with daylight-saving rules, exceptions and stable occurrence identities.
- Programmes, sessions and parallel tracks.
- Event-specific limits, conditions and closures.
- Rescheduling, postponement and cancellation with separately tracked effects on Booking, Attendance and others.
- JSON, iCalendar and CSV exchange, measures and optional external authority.
- Optional HTTP interface and accessible calendar and organiser screens over the same operations.

It does not record attendance, reserve places, certify venues, take payment or decide access.

## Requirements and integration

The host supplies PostgreSQL, identity and access, time, identifiers, configuration, audit, diagnostics and event transport, and further providers for the modes it selects. It composes Events once through `composeEvents` and, for Nuxt, extends the optional layer. [CONTRACT.md](CONTRACT.md) gives the exports, bindings, settings, operations, permissions and screens, and says how to build against test substitutes. Declared dependencies are in [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json); toolchain versions are in [toolchain.json](toolchain.json).

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [RESOURCES.md](RESOURCES.md) · [CHANGELOG.md](CHANGELOG.md) · [LICENSE](LICENSE)
