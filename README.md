# Calculogic Living Documents

This repository holds the working, professional copies of the Calculogic living documents. Each one began as a Google Doc. The Google Docs stay unchanged as the personal baselines, and edits happen here, where Git history makes every change easy to review and revert.

The implemented documentation lives in each product repository (for example `calculogic-validator/doc` and `Calculogic_React_App/doc`). When a living document and an implemented doc disagree about what exists today, the product repository is the authority for current behavior, and the living document keeps the design intent.

## Documents

| Document | What it covers | Google Doc baseline |
|---|---|---|
| [Interface (Builder)](interface-builder.md) | The Builder interface: concerns, tabs, configurations, docs surface and generated code shape | Interface (Builder) Living Doc, last edited Oct 27, 2026 |
| [Engine & API](engine-and-api.md) | The headless engine and its API | Engine & API Living Doc, last edited Feb 27, 2026 |
| [Plugins & Adapters](plugins-and-adapters.md) | Plugins, adapters and how they extend the engine | Plugins & Adapters Living Doc, last edited Feb 10, 2026 |
| [Documentation Engine + Governed Search](documentation-engine-and-governed-search.md) | The documentation engine, glossary and governed search | Documentation Engine + Governed Search Living Doc, last edited Feb 10, 2026 |
| [Database (Community & Domain Panels)](database-community-and-domain-panels.md) | Currently the Community Knowledge & Domain Panel System (community content, domain panels, moderation) | Calculogic Database Living Document, last edited Nov 21, 2025 |
| [Validator](validator.md) | The Validator: slices, structural addressing, naming, tree and linguistic foundation | Calculogic Validator Living document |
| [Validator vision and strategy summary](validator-vision-and-strategy-summary.md) | A consolidated summary of the Validator's vision and development strategy | None (repository only) |

Living documents that are still only in Google Docs: WordPress Integration & Identity Bridge, All forms, All Concepts, the Living AI Session & Development Handoff, and the Other Living Documents plan.

## Shared files

- [Concern system charter](shared/concern-system-charter.md): the concern-system charter that the Engine & API and Plugins & Adapters docs share and link to.
- [Diagrams](diagrams/README.md): a picture of where a design decision lives (this repo) and where shipped behavior is checked (the product repos), with the Google Docs as personal baselines.

## File names

Files use short lowercase names with hyphens, such as `engine-and-api.md`. The Google Doc baseline column above gives each file's original Google Doc name. The Database doc's file is named `database-community-and-domain-panels.md` because its content is the Community Knowledge & Domain Panel System.

## Status notes

Short blockquotes that start with **Status update (Dec 2026)** mark places where a product repository has moved past what a section describes. They point to the current authority and leave the original wording in place.

## Known issues for later passes

These are recorded here rather than fixed, because each one changes structure or wording:

- **Interface charter:** the Engine & API and Plugins & Adapters docs now link to the shared concern system charter. The Interface (Builder) doc still opens with its own, different version of it.
- **Conversation leftovers:** several docs end with pasted conversation text. In the Validator doc it follows the "Everything after this is currently unimportant" marker, and the Engine & API tail holds unique determinism material worth keeping.
- **Unfenced code and one broken table:** a few JSON and diagram examples in the Interface (Builder) doc were never in code blocks in the Google Doc, so they show as plain text. Its Link Management Rules table is also split by a stray code fence inside the Duplicate Attempt row. Both need a judgment call on layout, not just cleanup.
