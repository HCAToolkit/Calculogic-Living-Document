# Calculogic Living Documents

This repository holds the working, professional copies of the Calculogic living documents. Each one began as a Google Doc. The Google Docs stay unchanged as the personal baselines, and edits happen here, where Git history makes every change easy to review and revert.

The implemented documentation lives in each product repository (for example `calculogic-validator/doc` and `Calculogic_React_App/doc`). When a living document and an implemented doc disagree about what exists today, the product repository is the authority for current behavior, and the living document keeps the design intent.

## Documents

| Document | What it covers | Google Doc baseline |
|---|---|---|
| [Interface (Builder)](./Interface%20%28Builder%29%20Living%20Doc%20-%20Calculogic%20%20%281%29.md) | The Builder interface: concerns, tabs, configurations, docs surface and generated code shape | Interface (Builder) Living Doc, last edited Oct 27, 2026 |
| [Engine & API](./Engine%20%26%20API%20Living%20Doc%20-%20Calculogic%20%20%281%29.md) | The headless engine and its API | Engine & API Living Doc, last edited Feb 27, 2026 |
| [Plugins & Adapters](./Plugins%20%26%20Adapters%20Living%20Doc%20-%20Calculogic%20%20%281%29.md) | Plugins, adapters and how they extend the engine | Plugins & Adapters Living Doc, last edited Feb 10, 2026 |
| [Documentation Engine + Governed Search](./Calculogic%20Living%20Doc_%20Documentation%20Engine%20%2B%20Governed%20Search%20Ecosystem%20%28Non-AI%29%20%281%29.md) | The documentation engine, glossary and governed search | Documentation Engine + Governed Search Living Doc, last edited Feb 10, 2026 |
| [Database (Community & Domain Panels)](./Calculogic%20Database%20Living%20Document%20%281%29.md) | Currently the Community Knowledge & Domain Panel System (community content, domain panels, moderation) | Calculogic Database Living Document, last edited Nov 21, 2025 |
| [Validator](./Calculogic%20Validator%20Living%20document%20%282%29.md) | The Validator: slices, structural addressing, naming, tree and linguistic foundation | Calculogic Validator Living document |
| [Validator vision and strategy summary](./Calculogic%20Validator%20%E2%80%94%20Vision%2C%20Architecture%2C%20and%20Development%20Strategy%20Summary.md) | A consolidated summary of the Validator's vision and development strategy | None (repository only) |

Living documents that are still only in Google Docs: WordPress Integration & Identity Bridge, All forms, All Concepts, the Living AI Session & Development Handoff, and the Other Living Documents plan.

## Shared files

- [Concern system charter](shared/concern-system-charter.md): the concern-system charter that the Engine & API and Plugins & Adapters docs share and link to.
- [Diagrams](diagrams/README.md): a picture of where a design decision lives (this repo) and where shipped behavior is checked (the product repos), with the Google Docs as personal baselines.

## Status notes

Short blockquotes that start with **Status update (Dec 2026)** mark places where a product repository has moved past what a section describes. They point to the current authority and leave the original wording in place.

## Known issues for later passes

These are recorded here rather than fixed, because each one changes structure or wording:

- **Interface charter:** the Engine & API and Plugins & Adapters docs now link to the shared concern system charter. The Interface (Builder) doc still opens with its own, different version of it.
- **Database doc title:** the file is named for the database, but its content is the Community Knowledge & Domain Panel System.
- **Conversation leftovers:** several docs end with pasted conversation text. In the Validator doc it follows the "Everything after this is currently unimportant" marker, and the Engine & API tail holds unique determinism material worth keeping.
- **Escaped code blocks:** headings, lists, tables, bold and dividers typed into the Google Docs now render as Markdown here. Code fences and inline code are still escaped (`\`\`\``), mostly in the Validator doc, because the export wrapped many fences in bold, so fixing them changes formatting, not just backslashes.
- **File names:** names carry export suffixes such as `(1)` and `(2)` and double spaces.
