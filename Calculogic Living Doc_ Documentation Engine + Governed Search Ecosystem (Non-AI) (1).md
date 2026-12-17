# **Calculogic Living Doc: Documentation Engine \+ Governed Search Ecosystem** 

**Status:** Living Document (draft)  
 **Last updated:** 2026-02-07  
 **Core constraint:** No LLMs, no embeddings/vector search, no machine learning required. Classical IR \+ rules only.

---

## **0\. Purpose**

Define a documentation engine for Calculogic that can start small (a doc modal/drawer and doc registry) and later grow into a unified, governed discovery system across:

* Official documentation

* User documentation

* Public knowledge databases (user-made)

* Configurations \+ configuration documentation

* Public forms/quizzes and optionally public results (with strict privacy controls)

* Step-by-step processes, decision flows, resource trails, trace logs

The system must support: **trust tiers, visibility controls, facets/filters, deterministic weighting, controlled vocabulary (definitions \+ concepts), pragmatic tags, and closed-circuit engagement signals**—all without “AI.”

---

## **1\. Definitions**

### **1.1 Terms**

* **Artifact:** Any searchable object (doc page, config, form, knowledge entry, process log, etc.).

* **Doc Node:** A documentation artifact (page/section/block) with stable IDs and structured content.

* **Concept:** A canonical meaning unit in the glossary/definitions system.

* **Alias:** Alternative term(s) that map to a concept or canonical phrase.

* **Pragmatic Tag:** A tag indicating intent/use-mode (how-to, reference, troubleshooting, example, comparison, etc.).

* **Trust Tier:** Source credibility classification (official, trusted, community, unreviewed).

* **Closed Circuit Signals:** Engagement signals generated inside Calculogic (views, saves, uses, exports) used for ranking.

---

## **2\. Non-Goals (Explicit)**

* No LLM assistance for retrieval, ranking, summarization, or interpretation.

* No embeddings, no vector search, no neural re-rankers.

* No “auto-understanding” of arbitrary text beyond deterministic rules.

* No user-controlled numeric weights (users can contribute terms/definitions/keywords, not ranking math).

---

## **3\. Core Design Principles**

1. **Stable IDs everywhere**  
    All doc/UI hooks point to stable `docId` \+ optional `anchorId`.

2. **Typed artifacts, unified discovery**  
    Everything is searchable through one engine, but “verticals” (Docs, Configs, Knowledge, Forms, Results) are just facets \+ presets.

3. **Governed vocabulary, user-extendable safely**  
    Users can add keywords/aliases/definitions within strict limits and scoped impact; global authority remains curated.

4. **Deterministic relevance**  
    Ranking is transparent: keyword relevance \+ field boosts \+ concept matches \+ trust/quality \+ engagement \+ structure boosts.

5. **Structure is the advantage**  
    The system explicitly indexes “process shape” (steps, criteria, examples), enabling search for “things that show their work.”

6. **Privacy by design**  
    Public results are opt-in, field-gated, redacted, and searchable only where explicitly allowed.

---

## **4\. System Overview**

### **4.1 Components**

* **Doc Registry**: maps `docId -> docNode(s)` with metadata

* **Doc Store**: where doc content lives (bundled JSON, remote, plugin-provided, user-provided)

* **Doc Resolver**: resolves best doc match given `docId` \+ context

* **Doc UI Layer**: modal/drawer/full page renderer \+ TOC \+ related links

* **Definitions/Glossary Module**: concepts, aliases, definitions, relationships

* **Search Indexer (later)**: ingests artifacts into classical IR index (BM25/inverted index)

* **Facet \+ Ranking Engine (later)**: deterministic scoring \+ filters

* **Governance \+ Moderation**: limits, review queues, trust promotion, abuse controls

* **Telemetry (closed circuit)**: track views/saves/uses with anti-gaming rules

---

## **5\. Data Model**

### **5.1 Common Artifact Metadata (applies to everything)**

`{`  
  `"artifactId": "string",`  
  `"artifactType": "doc_page | doc_section | tooltip | config | config_doc | knowledge_article | form | quiz | result_public | process_log | resource_list | glossary_term",`  
  `"title": "string",`  
  `"summary": "string",`  
  `"tags": ["string"],`  
  `"keywords": ["string"],`  
  `"conceptIds": ["concept:..."],`  
  `"intentTags": ["howto", "reference", "troubleshoot", "example", "comparison", "overview"],`  
  `"audienceTags": ["beginner", "advanced", "builder", "runtime", "export", "admin"],`  
  `"sourceTier": "official | trusted | community | unreviewed",`  
  `"visibility": "public | unlisted | private",`  
  `"status": "draft | stable | deprecated",`  
  `"scope": {`  
    `"scopeType": "global | workspace | project | plugin | user",`  
    `"scopeId": "string"`  
  `},`  
  `"version": "string",`  
  `"createdAt": "ISO",`  
  `"updatedAt": "ISO"`  
`}`

### **5.2 Doc Node Structure**

Doc nodes should be structured blocks (preferred) so you can index and boost specific parts later.

`{`  
  `"docId": "docs.builder.logic.overview",`  
  `"anchorId": "optional",`  
  `"meta": { "...Common Artifact Metadata..." },`  
  `"content": {`  
    `"headings": [`  
      `{ "id": "h1", "level": 1, "text": "Logic Overview" }`  
    `],`  
    `"blocks": [`  
      `{ "type": "p", "text": "..." },`  
      `{ "type": "callout", "style": "note", "text": "..." },`  
      `{ "type": "steps", "steps": [`  
        `{ "title": "Define inputs", "text": "...", "keywords": ["inputs"], "conceptIds": ["concept:inputs"] }`  
      `]},`  
      `{ "type": "code", "language": "js", "text": "..." },`  
      `{ "type": "glossaryRef", "conceptId": "concept:visibility" }`  
    `]`  
  `}`  
`}`

### **5.3 Glossary / Definitions (Concept System)**

`{`  
  `"conceptId": "concept:visibility",`  
  `"term": "Visibility",`  
  `"aliases": ["public/private", "sharing level", "exposure"],`  
  `"definition": "Controls who can view or discover an artifact...",`  
  `"related": [`  
    `{ "type": "broader", "conceptId": "concept:publishing" },`  
    `{ "type": "related", "conceptId": "concept:permissions" }`  
  `],`  
  `"sourceTier": "official | trusted | community | unreviewed",`  
  `"visibility": "public | unlisted | private",`  
  `"status": "draft | stable | deprecated",`  
  `"scope": { "scopeType": "global | workspace | project | user", "scopeId": "..." },`  
  `"version": "string",`  
  `"createdAt": "ISO",`  
  `"updatedAt": "ISO"`  
`}`

---

## **6\. Documentation UI Specification (MVP → Growth)**

### **6.1 MVP: Doc Drawer/Modal**

**Recommended default:** right-side drawer (builder-friendly).

**Minimum features**

* Title \+ close

* Optional subtitle/summary

* Scrollable content

* Anchored open: `openDoc({docId, anchorId})` scrolls to anchor

* Internal doc links (`DocLink`) open inside drawer

* Stable `docId` contract

**Optional early wins**

* “On this page” TOC for headings

* Copy button for code blocks

* Callout styles: note/warn/tip

### **6.2 Context-Aware Opening**

When opening docs from a UI element, include context (for analytics \+ future routing):

`{`  
  `"docId": "...",`  
  `"anchorId": "...",`  
  `"context": {`  
    `"uiArea": "builder.logic",`  
    `"controlId": "logicRuleEditor",`  
    `"projectType": "form | quiz | kb",`  
    `"mode": "edit | view"`  
  `}`  
`}`

---

## **7\. Search System (Later Add-On) — Still Non-AI**

### **7.1 Retrieval Method**

* Classical IR: **inverted index \+ BM25**

* Query operators supported:

  * fielded search: `title:`, `tags:`, `type:`, `concept:`

  * boolean: AND/OR/NOT

  * phrase: `"exact phrase"`

  * proximity: `"phrase"~10`

  * ranges: `date:2025-01-01..2026-01-01`

### **7.2 Facets/Filters (First-Class)**

* artifactType (docs/configs/forms/results/knowledge/process)

* sourceTier (official/trusted/community/unreviewed)

* visibility (public/unlisted/private)

* status (draft/stable/deprecated)

* intentTags (howto/reference/troubleshoot/example/…)

* “Has process” flags:

  * hasSteps

  * hasDecisionCriteria

  * hasWorkedExamples

  * hasResourceList

### **7.3 Deterministic Ranking Formula (Conceptual)**

Final score is a controlled blend:

* **Text relevance**

  * BM25 on title/headings/tags/body with strong field boosts

  * phrase/proximity bonuses

* **Concept matching**

  * boost if artifact has matching `conceptIds`

* **Trust/quality**

  * small, transparent bias based on `sourceTier` \+ `status`

* **Engagement**

  * unique views/saves/uses with time decay and anti-gaming

* **Structure boosts**

  * boost when matches occur in step titles, criteria blocks, examples

Users can override defaults via facets like “include unreviewed,” “prefer community,” or “neutral trust bias.”

---

## **8\. Semantics \+ Pragmatics Without AI**

### **8.1 Semantics: Controlled Vocabulary \+ Concepts**

* Primary mechanism: query term → concept match (exact or alias)

* Secondary: curated synonym expansions (optional, low-weight)

* No inference: if it’s not in the vocab, it’s just treated as text

### **8.2 Pragmatics: Intent Routing via Rules**

Detect query cues deterministically:

* `how to`, `guide`, `tutorial` → boost `intentTags:howto`

* `definition`, `meaning`, `what is` → boost glossary/reference

* `vs`, `compare` → boost comparison artifacts

* `example`, `template` → boost examples/templates/forms

This is routing \+ boosting, not “understanding.”

---

## **9\. User Contributions (Keywords/Definitions) — Limits \+ Governance**

### **9.1 What Users May Add**

* keywords/tags on their own artifacts

* alias suggestions to existing concepts (scoped)

* new concept proposals (scoped, low-impact until reviewed)

* definitions (length-limited)

* relationships (optional; review-gated)

### **9.2 What Users May NOT Add**

* numeric weights

* global ranking overrides

* bypass trust/visibility

* mass-alias injection without review

### **9.3 Impact Scoping Rules (Recommended)**

* **Personal scope (default):** affects only user’s own search and content

* **Workspace/project scope:** affects collaborators

* **Public/global:** only after review or trusted status

### **9.4 Promotion Without ML (Deterministic)**

A contribution can “graduate” based on rules:

* used by ≥ N unique users

* attached to ≥ M distinct artifacts

* exists ≥ X days unflagged

* passed validation checks

* optionally approved by trusted reviewer

---

## **10\. Closed-Circuit Engagement Signals (Non-AI)**

### **10.1 Signals**

* view (unique \+ total)

* save/favorite

* use (e.g., imported config, instantiated form, executed run)

* export

* share/link follow-through

### **10.2 Anti-Gaming Rules**

* weight unique users \> repeated actions

* caps per user per period

* rate limiting

* decay functions (recent activity matters more)

* ignore obviously automated bursts

### **10.3 Trust-Aware Engagement**

Optionally track separate engagement by trust:

* “trusted engagement” (from trusted roles) as a small boost

* never let engagement fully override relevance \+ trust defaults

---

## **11\. Public Results Search (Safety Requirements)**

If you index any public form/quiz results, enforce:

* **explicit opt-in** at submission time

* per-field visibility settings:

  * `searchable_public`, `display_public`, `private_only`, `never_store`

* redaction:

  * block obvious PII patterns

  * user-editable public excerpt

* content warnings \+ reporting

* ability to revoke sharing (results removed from public index)

Search only what’s marked searchable.

---

## **12\. “Process Discovery” as a First-Class Feature**

To enable “find a story/game form that contains step-by-step problem-solving,” you must store and index process structure.

### **12.1 Standard Process Block**

`{`  
  `"type": "process",`  
  `"goal": "Decide a book title",`  
  `"steps": [`  
    `{ "title": "Generate candidate titles", "text": "...", "criteria": ["tone", "theme"], "exampleRefs": ["..."] },`  
    `{ "title": "Filter by constraints", "text": "...", "criteria": ["length", "genre clarity"] }`  
  `],`  
  `"resources": [`  
    `{ "label": "Public title databases", "url": "..." }`  
  `],`  
  `"keywords": ["book titles", "naming", "brainstorming"],`  
  `"conceptIds": ["concept:naming", "concept:constraints"]`  
`}`

### **12.2 Facets Enabled by Structure**

* has steps

* has criteria

* has examples

* has resources

* “shows work” (a composite flag if ≥ 2 of the above)

---

## **13\. Phased Roadmap**

### **Phase 0 — Doc Hooks \+ Minimal Modal**

* Global doc actions: `openDoc/closeDoc`

* Drawer/modal renderer

* Basic doc registry with stable IDs

* Inline doc links

### **Phase 1 — Structured Docs \+ Glossary Foundation**

* block-based docs

* concept system (definitions \+ aliases)

* pragmatic tags on docs

* scope \+ trust metadata

### **Phase 2 — Search MVP (Docs Only)**

* BM25 index over docs

* field boosts

* facets: intentTags, sourceTier, status

* conceptId boosting (exact/alias lookup)

* “Docs” vertical UI

### **Phase 3 — Unified Artifact Search**

* configs \+ config docs

* public knowledge entries

* forms/quizzes (templates)

* process logs / trace logs

* vertical presets (Docs/Configs/Knowledge/Forms/Processes)

### **Phase 4 — Optional Public Results (Only if safe)**

* opt-in public excerpt model

* per-field searchability

* strict moderation/anti-abuse pipeline

---

## **14\. Implementation Checklist (MVP → Search-Ready)**

### **Must-have now (even before search)**

* stable `docId` \+ `anchorId`

* doc nodes stored as structured blocks or at least with headings extractable

* `keywords[]`, `intentTags[]`, `conceptIds[]` fields present (even if unused)

* `sourceTier`, `visibility`, `status`, `scope`

### **Nice-to-have now**

* consistent heading IDs for anchors

* a minimal glossary store (even if tiny)

* doc-to-concept linking support (`glossaryRef` blocks)

### **Avoid early**

* committing to one rigid markdown format without a migration plan

* letting user vocab affect global results immediately

---

## **15\. Open Design Constraints (Keep Living)**

* How deep should scope go? (user → workspace → project → global)

* What qualifies as “trusted” and how is it granted/revoked?

* What are the default trust biases for ranking, and how visible are they to users?

* What is the “minimum safe” public-results share format?

---

## **16\. Appendix: Suggested Minimal API Surface**

> **Status update (Dec 2026):** in the Calculogic_React_App repo, the docs surface shipped as a content drawer, not a modal. The global actions are `openContent({contentId, anchorId})` and `closeContent()`, and published content resolves through content providers. The names in this section are the original design terms.

### **Doc system**

* `openDoc({docId, anchorId?, context?})`

* `closeDoc()`

* `resolveDoc(docId, anchorId?, context?) -> DocNode | NotFound`

### **Glossary system**

* `lookupConcept(termOrAlias) -> conceptId?`

* `getConcept(conceptId) -> Concept`

* `suggestAlias(conceptId, alias, scope) -> pending`

* `suggestConcept(term, definition, scope) -> pending`

### **Search (later)**

* `search(query, filters, sort, page) -> results`

* `getFacets(query, filters) -> facetBuckets`

