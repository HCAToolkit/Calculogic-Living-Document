## Reference scope and authority

***Use “Calculogic Validator Living Document” as planning/reference context for the validator’s registry model, Naming/Tree boundaries, surfaces, structural homes, agnostic-core meanings, semantic-family logic, validation/reporting model, and future slice ideas.***

***Treat it as living planning context, not automatic runtime truth. Prefer current repo files, specs, tests, and package scripts when assessing what is already implemented.***

# 1\. Architectural Core & Principles — The Model

**Canonical Truth vs. Derived Views:** Shared canonical entities and slice-owned entities provide stable identity within their ownership boundaries. Perspectives are derived or grouped views created from explicit relationships, normalization, resolver logic, or slice-owned interpretation.

**Storage Shape vs. Runtime Shape:** Registry data may be stored in a human-maintainable shape, but runtime logic may normalize it into deterministic lookup-ready structures.

**Policy Truth vs. Observed Evidence:** Registries define policy truth. Validator scans produce observed evidence. Observed evidence may inform future policy, but it does not become policy truth automatically.

**Definitions, Interpretations, and Findings:** Canonical entities, contextual perspectives, interpretation outcomes, and generated views are distinct kinds of information. Registries define identities and stored relationships; slice logic derives outcome assignments; slice-owned finding policy decides which outcomes become findings. Interpretations do not become canonical automatically.

**Cross-Cutting Interpretation:** Concerns and agnostic-core meanings provide reusable semantic patterns for interpreting responsibilities across Categories, Roles, Surfaces, Homes, and slice-owned contexts.

**Agnostic-core Meanings:** Reusable responsibility patterns such as structure, behavior, reference, output, and presentation.

**Contextual Meaning Resolution:** Agnostic-core meanings are the shared vocabulary used to resolve responsibility meaning across role, category, surface, home, and slice-owned context. Meaning is not determined by role name alone. A role usage resolves meaning through its full context: *role \+ category \+ surface \+ applicable overlays \+ applicable rules \+ language/profile context*. Perspectives that change interpretation context should remain traceable to the agnostic-core meaning vector resolved at their lowest meaningful grain.

**Deterministic Ownership:** Every concept should have a clear owner, such as shared canonical registry, slice-owned entity, perspective registry, resolver, slice-owned rule, shared policy, bridge contract, or reporting layer.

**Extraction Path:** Suite-level concepts should remain separable from Naming-specific, Tree-specific, and future slice-specific behavior so the validator can later support additional slices, plugins, hosts, doc-engine checks, and headless-engine validation.

---

# 2\. Canonical Entities — Shared and Slice-Owned Core Nouns

**Definition:** Stable registry or slice-owned nouns whose identity remains consistent within their ownership boundary.

## Shared Canonical Entities

**Category:** Bounded grouping of roles used for policy, validation, and responsibility organization.

**Role:** Dominant responsibility lane assigned to a file.

**Surface:** Artifact-consumption context describing how or where a file is used, such as runtime, ui-facing, tooling, docs, quality, config, data, generated, vendor, assets, examples, experimental, or ops.

**Agnostic-Core Meaning:** Shared canonical interpretive entity used to describe reusable responsibility meanings such as structure, behavior, reference, output, and presentation. Agnostic-core meanings do not replace Category, Role, or Surface identity. They provide the semantic vocabulary used to interpret those entities in context.

## Slice-Owned Canonical Entities

**Naming-owned entities:** Semantic names, semantic tokens, family roots, semantic families, family subgroups, casing styles, separator rules, and disambiguation markers used for filename interpretation.

**Tree-owned entities:** Homes, structural homes, semantic homes, folder kind, containment context, and placement context used for folder and repository-structure interpretation.

**Home:** Tree-owned folder/location concept used to determine where responsibilities are housed.

**Folder Kind:** Tree-owned classification of a folder as Structural, Semantic, or Unspecified.

**Structural Home:** Tree-owned known folder or concern home used as structural evidence during placement reasoning.

---

# 3\. Perspectives & Relationships — The Views

**Definitions:** Descriptive metadata attached to shared canonical entities, slice-owned entities, relationships, or structural homes.

**Relationships:** Explicit connections between entities, outputs, or allowed contexts.

Examples:

* Role belongs to Category.  
* Category allows Surface.  
* Structural Home aligns with Surface.  
* Surface may provide context for expected structural homes.  
* Naming provides semantic-family outputs for Tree consumption.  
* Tree consumes Naming outputs through an explicit cross-slice bridge.  
* role-category-expresses-meaning  
* role-category-surface-resolves-meaning  
* adds-meaning-overlay  
* inherits-base-meaning-from  
* surface-provides-context-meaning  
* language-profile-defines-surface-context  
* Deprecated Role maps to replacement guidance.

**Perspectives:** Grouped, derived, or management-facing views of canonical data, slice-owned data, or relationships.

Examples:

* Roles by Category.  
* Allowed Surfaces by Category.  
* Roles by Surface.  
* Structural Homes by Surface.  
* Surfaces by Structural Home.  
* Definitions by Entity.  
* Relationships by Entity.  
* Semantic Families by Root.  
* Normalized Runtime Lookup Maps.  
* Base Meanings by Role-in-Category  
* Meaning Vectors by Role-Category-Surface  
* Style Overlay Meanings  
* Meanings by Surface  
* Roles/Surfaces by Meaning  
* Agnostic-Core Trace by Perspective

**Rule:** Perspectives and relationships must remain traceable to their owning entity, resolver, registry, or slice. They should not become scattered prose or competing sources of truth.

# 2.5 Agnostic-Core Meaning Resolution Model

## Registry Purpose

Defines the structure for how meaning is resolved at the contextual relationship and perspective level, ensuring that agnostic-core meanings are a required traceable axis for interpretation. This prevents meaning from being assigned flatly to role names.

## Model Summary

**Canonical Identity Layer:**

* Role  
* Category  
* Surface  
* Agnostic-core Meaning

**Relationship Layer:**

* Role belongs to Category  
* Category allows Surface  
* Role-in-Category expresses base Meaning  
* Role-Category-Surface resolves contextual Meaning Vector  
* Style role adds Presentation overlay to a base Meaning  
* Surface may provide context meaning  
* Language profile may extend/remap surface context

**Perspective Layer:**

* Roles by Category  
* Allowed Surfaces by Category  
* Base Meanings by Role-in-Category  
* Meaning Vectors by Role-Category-Surface  
* Style Overlay Meanings  
* Meanings by Surface  
* Roles/Surfaces by Meaning  
* Agnostic-Core Trace by Perspective

## Core Distinction

• **Category, Role, and Surface** are shared canonical **policy entities**.

• **Agnostic-core Meaning** is a shared canonical **interpretive entity**.

This preserves clean ownership and ensures: *role usage resolves meaning through context* instead of *role \= meaning*.

## Concern-Core vs Concern-Style Mapping

**Concern-Core (Clean One-to-One Base Mapping):**

* build → structure  
* logic → behavior  
* knowledge → reference  
* results → output

**Concern-Style (Overlay/Mutation Layer):**

* build-style → structure \+ presentation (structure expressed through a presentation-constrained ui-facing style lane)  
* results-style → output \+ presentation (output expressed through a presentation-constrained ui-facing style lane)

---

# 4\. Specialized Policy — The Rules

**Naming Rules:** Policies for semantic names, semantic tokens, roles, categories, casing styles, separators, disambiguation, special cases, semantic-family interpretation, ambiguity flags, and split-family flags.

**Tree Rules:** Policies for folder classification, structural homes, semantic homes, unspecified homes, structural containment, semantic folder context, scatter detection, shim placement, and surface/home alignment.

**Slice-Owned Policy:** Detailed rules owned by a specific slice when they are too specific to belong in the suite-level shared registry.

**Shared Policy:** Cross-slice rules that affect more than one validator slice, such as deprecated-role handling, special-case artifact treatment, shared surface interpretation, or bridge contracts between Naming and Tree.

**Cross-Slice Current vs Target Bridge Status**

**The Naming → Tree bridge is a real ownership boundary in the living model, but the current runtime mechanism and the target registry expression should stay separate.**

**Current runtime:**

**\`\`\`text**

**Naming runs before Tree when Tree needs Naming-owned semantic evidence.**

**Naming projects bounded semantic-family observations for Tree consumption.**

**Tree consumes prepared Naming evidence through the existing runner/contributor path.**

**Current bridge behavior is code-wired and test-bounded, not yet governed by a loaded bridge registry.**

**\`\`\`**

**Current implementation anchors:**

**\`\`\`text**

**calculogic-validator/src/core/validator-runner.logic.mjs**

**calculogic-validator/naming/src/naming-semantic-family-bridge-projection.logic.mjs**

**calculogic-validator/tree/src/contributors/tree-naming-semantic-family-bridge-contributor.wiring.mjs**

**calculogic-validator/tree/src/contributors/tree-naming-semantic-family-bridge-contributor.logic.mjs**

**\`\`\`**

**Target registry shape:**

**\`\`\`text**

**relationships.registry.json may later express that Naming provides specific outputs to Tree.**

**bridgeContracts or relationship records may later describe allowed outputs, consumer rules, evidence-strength notes, and contract checks.**

**\`\`\`**

**Bridge authority rule:**

**\`\`\`text**

**Current bridge mechanism proves the ownership boundary.**

**It does not prove that bridge relationships are currently runtime-loaded registry authority.**

**Do not describe the target relationship registry as the current bridge implementation mechanism.**

**\`\`\`**

**Anti-drift rule:**

**\`\`\`text**

**Naming owns semantic-name and semantic-family interpretation.**

**Tree may consume prepared Naming outputs.**

**Tree must not silently re-derive Naming semantic-family interpretation from filenames.**

**Observed Naming outputs are evidence for the current validation pass; they do not become registry truth automatically.**

**\`\`\`**

**Bridge Rule:** A slice may consume another slice’s prepared outputs through an explicit bridge, but it must not silently re-derive or redefine that slice’s owned interpretation.

---

## Structural Addressing Helper Boundary — Suite-Consumable Shared Mechanics

Structural Addressing should expose shared helper surfaces for address mechanics that may be reused by Tree, Naming, Reporting, Lexical, NL/document tooling, Code-addressing tooling, and future comparison workflows.

These helpers should prevent each consuming slice from reimplementing address lookup, occurrence identity, parent/child traversal, sibling lookup, path-to-address matching, or addressed evidence joins.

Structural Addressing may own helpers such as:

\- building addressed occurrence lookups

\- matching addressed occurrences by path and occurrence type

\- comparing occurrence identity

\- resolving parent occurrences

\- resolving child occurrences

\- resolving sibling occurrences

\- joining slice-owned evidence to addressed occurrences

\- parsing or validating address paths

\- preserving deterministic occurrence ordering

These helpers are suite-consumable because they operate on neutral addressed evidence. They must not decide Tree placement correctness, Naming semantic-family interpretation, lexical coherence, whole-placement confidence, or final diagnostic severity.

Example helper boundary:

\`\`\`text

Structural Addressing owns:

\- occurrence identity helpers

\- address lookup helpers

\- parent/child/sibling traversal helpers

\- addressed evidence join helpers

Naming owns:

\- filename parsing

\- semantic-name interpretation

\- semantic-family interpretation

\- ambiguity and split-family interpretation

Tree owns:

\- folder-kind interpretation

\- structural-home interpretation

\- semantic-home interpretation

\- placement confidence

\- Tree advisor findings

\`\`\`

A consuming slice may use Structural Addressing helpers to stay aware of where an observed file or folder is located, but the consuming slice must interpret that location only within its own ownership boundary.

For example, Naming may consume addressed occurrence context to attach addressPath, parentAddressPath, depth, or sibling/subtree context to Naming-prepared semantic evidence. This can help Naming produce better bounded semantic evidence without making Naming responsible for Tree placement reasoning.

Tree may then consume Naming evidence and addressed occurrence evidence together through explicit bridges.

Target shape:

\`\`\`js

{

  path,

  occurrenceType,

  addressPath,

  parentAddressPath,

  depth,

  orderIndex,

  semanticName,

  semanticFamily,

  familyRoot,

  role,

  evidenceStrength

}

\`\`\`

This is a future-compatible bridge/evidence shape, not automatic current runtime truth.

### Helper Extraction Rule

Create a Structural Addressing helper when all of the following are true:

1\. at least two slices or workflows need the same address mechanic;

2\. the mechanic operates on neutral addressed evidence;

3\. the helper can be named without Tree, Naming, Lexical, or Reporting ownership leaking into it;

4\. duplicating the logic would risk drift in address matching, parent lookup, sibling lookup, or evidence joining.

Do not extract helpers merely because code looks similar. Extract them when the shared responsibility is genuinely address-owned.

# 5\. Validation & Enforcement — The Action

**Validation Flow:** Ordered validation phases such as target resolution, pre-checks, entity parsing, registry resolution, policy checks, diagnostics, and report generation.

**Error Reporting:** Diagnostic structure including code, severity, path, classification, rule reference, message, suggested fix, and supporting details.

**Exemptions and Overrides:** Mechanisms for documenting intentional deviations, legacy exceptions, migration allowances, custom registry overlays, or temporary suppressions.

**Registry Health Metrics:** Derived reporting indicators that measure policy adherence, deprecated usage, ambiguity, exception volume, unresolved classifications, registry coverage, and cross-slice consistency.

---

# 6\. Normalization Rules — The Editing Contract

Later sections should follow the ownership model defined above. Shared concepts should remain shared. Slice-owned concepts should be labeled by owning slice. Perspectives should remain traceable to entities and relationships. Derived views should not become competing truth. Observed validator evidence should not become registry policy automatically. Cross-slice consumption should happen through explicit bridge contracts, not silent re-derivation.

## **Purpose**

This document is the human-readable blueprint for the Calculogic Validator registry system.

It describes what the validator registries should contain, how registry concepts relate to each other, which concepts are shared across the suite, which concepts are owned by slices, and which prose should eventually become registry data, resolver behavior, validator logic, diagnostics, or documentation.

This document is not only explanatory prose. It is a planning layer for future registry code.

## **How to Read This Document**

Each registry section should separate four kinds of content:

### **1\. Registry Data**

Content that should eventually become JSON registry data, schema-backed registry entries, lookup tables, or registry-owned policy.

Examples:

* categories  
* roles  
* surfaces  
* definitions  
* relationships  
* allowed surfaces  
* agnostic-core meanings  
* structural homes  
* semantic-family policy inputs  
* weak or anti-pattern signals

### **2\. Implementation-Bound Logic**

Prose that describes behavior the code should eventually perform.

Examples:

* parser behavior  
* resolver behavior  
* normalization behavior  
* validation checks  
* bridge behavior between slices  
* diagnostic/report generation  
* ambiguity handling  
* evidence-strength handling

### **3\. Documentation-Only Explanation**

Human-facing explanation that should remain as prose because it explains why the model exists, how to reason about it, or how to avoid misusing it.

Examples:

* conceptual boundaries  
* examples  
* cautions  
* rationale  
* migration notes  
* developer mental-model notes

### **4\. Future / Deferred Notes**

Ideas that are valid but not immediate implementation targets.

Examples:

* future registry splits  
* future slices  
* future relationship types  
* future customization commands  
* future extraction paths

# **1\. Architectural Core & Principles — The Governing Model**

## **Registry Purpose**

Defines the governing model used by all validator registries and slices.

This section exists to prevent registry data, derived views, slice-owned interpretation, observed evidence, and runtime normalization from being confused with each other.

## **Ownership**

Shared suite-level model.

No individual slice owns this model. Naming, Tree, future Lexical, Reporting, Runner, and plugin-facing validators should inherit from it.

## **Core Principles**

### **Canonical Truth vs. Derived Views**

Shared canonical entities and slice-owned entities provide stable identity within their ownership boundaries.

Perspectives are derived or grouped views created from explicit relationships, normalization, resolver logic, or slice-owned interpretation.

A derived view may be useful and authoritative for a specific purpose, but it should remain traceable to the entity, relationship, registry, resolver, or slice that owns its meaning.

### **Storage Shape vs. Runtime Shape**

Registry data may be stored in a human-maintainable shape.

Runtime logic may normalize stored data into deterministic lookup-ready structures.

Storage shape does not need to match runtime shape.

Normalization exists to support deterministic validation. It does not create new meaning by itself.

### **Policy Truth vs. Observed Evidence**

Registries define policy truth.

Validator scans produce observed evidence.

Observed evidence may inform future policy, but it does not become registry policy automatically.

### **Definitions, Interpretations, and Findings**

The registry model distinguishes four kinds of information by what they represent and who owns them. The tiers describe ownership; they do not require each tier to be implemented as its own registry or module.

1. **Canonical entities** define stable identities: what can exist (Role, Category, Surface, Folder Kind).  
2. **Contextual perspectives** define stored relationships and context-specific meaning (Category → Role, Surface → Structural Home).  
3. **Interpretation outcomes** name the results of slice-owned reasoning: classifications, decisions, confidence levels, and detected conditions.  
4. **Generated views** derive representations from the tiers above (lookup maps, traces, documentation, reports).

Rules:

* **Definition and assignment are separate.** Registries define entity identities, stored contextual relationships, and, where registered, outcome identities. Slice logic interprets those definitions and relationships against observed occurrences. Outcome assignments are derived from that interpretation; perspective registries do not assign runtime outcomes themselves.  
* **Outcomes are not automatically findings.** A slice-owned finding policy decides whether an outcome produces a validator finding and how it is represented (code, severity, classification, message, rule reference). An outcome identity and its finding policy may be stored in one record, but they remain separate responsibilities. An outcome without an applicable finding policy remains valid and does not produce a finding; it may still be consumed by downstream reasoning or rendered in generated views that trace to it.  
* **Outcomes may be evidence across slices.** Another slice may consume an interpretation outcome only through an explicit bridge (Normalization Rules, “Cross-Slice Consumption Requires Explicit Bridges”). The producing slice keeps ownership of the reasoning; the consuming slice owns only its own interpretation of that evidence.  
* **Interpretations do not become canonical automatically.** Promoting an interpretation outcome into a canonical entity requires an explicit architectural decision. This extends “Observed Evidence Does Not Become Policy Automatically” (Normalization Rules) from observations to interpretations.  
* **Outcome registration is bounded.** Register an outcome identity when at least one condition applies: a finding policy references it; it crosses a slice bridge; a stable report or generated-view contract exposes it; or another registry references it. Otherwise it remains a slice-local value owned by the producing logic. Incidental exposure in a diagnostic trace does not by itself require registration.

### **Cross-Cutting Interpretation**

Concerns and agnostic-core meanings provide reusable semantic patterns for interpreting responsibilities across Categories, Roles, Surfaces, Homes, and slice-owned contexts.

Cross-cutting meanings and principles help interpretation. They do not replace formal registry identity.

### **Deterministic Ownership**

Every concept should have a clear owner.

Possible owners include:

* shared canonical registry  
* slice-owned entity registry  
* perspective registry  
* relationship registry  
* definition registry  
* resolver  
* slice-owned rule  
* shared policy  
* bridge contract  
* reporting layer

### **Extraction Path**

Suite-level concepts should remain separable from Naming-specific, Tree-specific, and future slice-specific behavior.

This keeps the validator ready for future slices, plugins, hosts, doc-engine checks, and headless-engine validation.

## **Prose That Should Become Registry Data**

None directly. This section governs registry design rather than defining a specific registry payload.

## **Prose That Should Become Code**

* runtime normalization must not create new meaning  
* observed evidence must not become policy automatically  
* slices must not silently redefine another slice’s owned interpretation  
* derived views must remain traceable to source entities or relationships

## **Prose That Should Stay Documentation**

* explanation of canonical truth vs. derived views  
* explanation of storage shape vs. runtime shape  
* explanation of policy truth vs. observed evidence  
* extraction-path rationale

# **2\. Shared Registry Layer**

## **Registry Purpose**

Defines the shared suite-level registry concepts that multiple slices may consume.

The shared registry layer provides common nouns, definitions, relationships, and perspective views that Naming, Tree, and future slices may use without duplicating truth.

## **Ownership**

Shared suite registry.

Slices may consume shared concepts, but they should not redefine shared canonical truth under slice-local names.

## Registry Specification Rule

This document is the source-of-truth registry specification for the validator.

When a registry concept is explained, the intended registry file and content should appear immediately with that explanation.

Shared entity registries define stable nouns. Contextual perspective registries define how those nouns relate in a specific reasoning context. Perspective views may regroup registry data for readability, validation, or runtime lookup, but they must not become competing truth.

Agnostic-core meanings belong on contextual perspectives when they clarify responsibility meaning in context. They should not be copied directly onto Category, Role, Surface, or Structural Home identity records.

Semantic Name, Semantic Family, Semantic Root, and Semantic Home are derived semantic outputs, not shared canonical registry nouns by default. They do not need agnostic-core overlays by default because their context is already semantic and derived.

“Prose That Should Become Code” may remain because runtime behavior, resolver behavior, validation behavior, diagnostics, confidence aggregation, and reporting belong in code.

“Prose That Should Become Registry Data” should be treated as pending registry coverage. Remove or collapse items only after the corresponding registry content is explicitly represented in this document.

## Core Context Pattern

Naming-side registry context: Category → Role.

Tree-side registry context: Surface → Structural Home.

Agnostic-core meanings provide comparable responsibility signals for those contextual perspectives.

Semantic alignment uses Naming-derived Semantic Name, Semantic Family, and Semantic Root against Tree-derived Semantic Home. This semantic bridge performs a similar alignment job, but it does not require agnostic-core overlays by default.

Tree may combine registry responsibility evidence, semantic alignment evidence, folder depth, nesting, sibling-file patterns, referenced-role signals, and other rules into whole-placement confidence.

---

# **2.1 Shared Canonical Entities Registry**

## **Registry Purpose**

Defines stable shared nouns used across validator slices.

## **Ownership**

Shared suite registry.

## **Canonical Entities**

### **Category**

Bounded grouping of roles used for policy, validation, and responsibility organization.

#### **categories.registry.json**

Category records own category identity, status, and definition.

Category records do not carry agnostic-core meaning vectors directly. Agnostic-core meanings belong in contextual perspectives such as Category → Role.

**Intended registry content:**

{  
  "version": "1",  
  "categories": \[  
    {  
      "category": "architecture-support",  
      "status": "active",  
      "definition": "Bounded grouping for architecture-support roles that define boundaries, wiring, contracts, command surfaces, and responsibility connection points."  
    },  
    {  
      "category": "build-system",  
      "status": "active",  
      "definition": "Bounded grouping for roles that support build pipelines, packaging, compilation, bundling, and build-oriented automation."  
    },  
    {  
      "category": "concern-core",  
      "status": "active",  
      "definition": "Bounded grouping for core concern-owned responsibility lanes such as structure, behavior, reference, and output."  
    },  
    {  
      "category": "concern-style",  
      "status": "active",  
      "definition": "Bounded grouping for style-overlay roles that mutate presentation-linked structure or output without taking over the corresponding core concern lane."  
    },  
    {  
      "category": "concurrency",  
      "status": "active",  
      "definition": "Bounded grouping for roles that coordinate asynchronous, parallel, worker, or concurrent execution responsibility."  
    },  
    {  
      "category": "configuration",  
      "status": "active",  
      "definition": "Bounded grouping for roles that define configurable settings, environment values, runtime options, or setup policy."  
    },  
    {  
      "category": "data-model",  
      "status": "active",  
      "definition": "Bounded grouping for roles that define data shapes, schemas, transfer objects, and typed structural contracts."  
    },  
    {  
      "category": "deprecated",  
      "status": "active",  
      "definition": "Bounded grouping for legacy roles retained for detection, migration guidance, compatibility checks, or historical interpretation."  
    },  
    {  
      "category": "documentation",  
      "status": "active",  
      "definition": "Bounded grouping for roles that produce human-facing specifications, policies, workflows, plans, audits, and healthcheck documentation."  
    },  
    {  
      "category": "examples",  
      "status": "active",  
      "definition": "Bounded grouping for demonstrative, tutorial, sample, or reference-example artifacts."  
    },  
    {  
      "category": "experimental",  
      "status": "active",  
      "definition": "Bounded grouping for prototypes, spikes, playground work, and exploratory artifacts with intentionally relaxed stability expectations."  
    },  
    {  
      "category": "generated",  
      "status": "active",  
      "definition": "Bounded grouping for machine-generated artifacts where generated status affects ownership, validation, or editing expectations."  
    },  
    {  
      "category": "indexing-registry",  
      "status": "active",  
      "definition": "Bounded grouping for roles that define registries, indexes, identifiers, catalogs, anchors, manifests, and reusable token references."  
    },  
    {  
      "category": "integration-adapter",  
      "status": "active",  
      "definition": "Bounded grouping for roles that adapt, map, resolve, mediate, call, or gateway across system, service, or interface boundaries."  
    },  
    {  
      "category": "localization",  
      "status": "active",  
      "definition": "Bounded grouping for roles that define locale, language, translation, internationalization, or audience-localized artifacts."  
    },  
    {  
      "category": "migration",  
      "status": "active",  
      "definition": "Bounded grouping for roles that represent migration, transition, conversion, or version-shift work."  
    },  
    {  
      "category": "networking",  
      "status": "active",  
      "definition": "Bounded grouping for roles that define transport, network exchange, communication, or protocol-facing responsibility."  
    },  
    {  
      "category": "observability",  
      "status": "active",  
      "definition": "Bounded grouping for roles that produce logging, telemetry, monitoring, measurement, or runtime visibility signals."  
    },  
    {  
  "category": "operations-support",  
  "status": "active",  
  "definition": "Bounded grouping for operational roles such as deployment, infrastructure, environment support, release movement, and repository operations."  
},  
    {  
      "category": "performance",  
      "status": "active",  
      "definition": "Bounded grouping for roles that express performance-sensitive behavior, measurement, optimization, or runtime efficiency concerns."  
    },  
    {  
      "category": "persistence",  
      "status": "active",  
      "definition": "Bounded grouping for roles that manage storage, caching, persistence, retrieval, or retained state."  
    },  
    {  
      "category": "quality-support",  
      "status": "active",  
      "definition": "Bounded grouping for roles that support validation, tests, fixtures, mocks, benchmarks, and quality evidence."  
    },  
    {  
      "category": "security",  
      "status": "active",  
      "definition": "Bounded grouping for roles that define authentication, authorization, cryptography, secrets, or protection-oriented responsibility."  
    },  
    {  
      "category": "surface-system",  
      "status": "active",  
      "definition": "Bounded grouping for roles that establish entry, host, route, or surface-level system structure."  
    },  
    {  
      "category": "tooling",  
      "status": "active",  
      "definition": "Bounded grouping for developer-facing automation, scripts, generators, CLIs, validators, and repository tooling artifacts."  
    },  
    {  
      "category": "vendor",  
      "status": "active",  
      "definition": "Bounded grouping for vendored, third-party, externally maintained, or externally sourced artifacts."  
    }  
  \]  
}

### **Role**

Dominant responsibility lane assigned to a file.

### **roles.registry.json**

{  
  "version": "1",  
  "roles": \[  
    {  
      "role": "adapter",  
      "status": "active",  
      "definition": "Integration role for adapting one interface, contract, or system shape to another."  
    },  
    {  
      "role": "anchor",  
      "status": "active",  
      "definition": "Reference role for stable addressing, linking, or anchoring within a registry or index."  
    },  
    {  
      "role": "audit",  
      "status": "active",  
      "definition": "Documentation role for review, inspection, or evaluation records."  
    },  
    {  
      "role": "auth",  
      "status": "active",  
      "definition": "Security role for authentication, authorization, session identity, or access-control responsibility."  
    },  
    {  
      "role": "benchmark",  
      "status": "active",  
      "definition": "Quality role for performance or comparison measurement artifacts."  
    },  
    {  
      "role": "boundary",  
      "status": "active",  
      "definition": "Architecture-support role for defining or protecting responsibility, module, or integration boundaries."  
    },  
    {  
      "role": "build",  
      "status": "active",  
      "definition": "Role for structure and assembly of user-visible artifacts or interface units."  
    },  
    {  
      "role": "build-style",  
      "status": "active",  
      "definition": "Style role for presentation-layer mutations of composed user-visible structure."  
    },  
    {  
      "role": "buildsys",  
      "status": "active",  
      "definition": "Build-system role for build pipeline, compilation, bundling, or build-tool automation responsibility."  
    },  
    {  
      "role": "cache",  
      "status": "active",  
      "definition": "Persistence role for cache behavior, retained computed state, or temporary storage policy."  
    },  
    {  
      "role": "catalog",  
      "status": "active",  
      "definition": "Indexing-registry role for organized reference listings or discoverable item collections."  
    },  
    {  
      "role": "cli",  
      "status": "active",  
      "definition": "Architecture-support role for command-line entrypoints or command orchestration."  
    },  
    {  
      "role": "client",  
      "status": "active",  
      "definition": "Integration role for consuming or calling an external or internal service boundary."  
    },  
    {  
      "role": "config",  
      "status": "active",  
      "definition": "Configuration role for structured options, setup policy, or configurable runtime/tooling values."  
    },  
    {  
      "role": "contracts",  
      "status": "active",  
      "definition": "Architecture-support role for shared contracts, interfaces, schemas, or behavioral agreements."  
    },  
    {  
      "role": "crypto",  
      "status": "active",  
      "definition": "Security role for cryptographic behavior, key handling, hashing, signing, or encryption responsibility."  
    },  
    {  
      "role": "deploy",  
      "status": "active",  
      "definition": "Operations-support role for deployment behavior, release movement, or environment rollout responsibility."  
    },  
    {  
      "role": "dto",  
      "status": "active",  
      "definition": "Data-model role for transfer-shaped output or structured exchange payloads."  
    },  
    {  
      "role": "entry",  
      "status": "active",  
      "definition": "Surface-system role for entrypoints into a runtime, UI, app, or execution surface."  
    },  
    {  
      "role": "env",  
      "status": "active",  
      "definition": "Configuration role for environment variables, environment-specific setup, or runtime environment contracts."  
    },  
    {  
      "role": "fixture",  
      "status": "active",  
      "definition": "Quality-support role for stable test or validation data."  
    },  
    {  
      "role": "gateway",  
      "status": "active",  
      "definition": "Integration role for mediating access to a system, service, or boundary."  
    },  
    {  
      "role": "healthcheck",  
      "status": "active",  
      "definition": "Documentation role for status, health, or readiness review artifacts."  
    },  
    {  
      "role": "host",  
      "status": "active",  
      "definition": "Surface-system role for hosting, mounting, or containing a runtime/UI/system surface."  
    },  
    {  
      "role": "i18n",  
      "status": "active",  
      "definition": "Localization role for internationalization structures, translation wiring, or language-aware runtime support."  
    },  
    {  
      "role": "ids",  
      "status": "active",  
      "definition": "Indexing-registry role for stable identifiers."  
    },  
    {  
      "role": "index",  
      "status": "active",  
      "definition": "Indexing-registry role for lookup or discovery structures."  
    },  
    {  
      "role": "infra",  
      "status": "active",  
      "definition": "Operations-support role for infrastructure shape, infrastructure policy, or environment resource structure."  
    },  
    {  
      "role": "knowledge",  
      "status": "active",  
      "definition": "Role for static reference meaning, domain reference content, or declarative support data."  
    },  
    {  
      "role": "locale",  
      "status": "active",  
      "definition": "Localization role for locale-specific messages, formatting, translation payloads, or audience-localized data."  
    },  
    {  
      "role": "logic",  
      "status": "active",  
      "definition": "Role for behavior, state, decisions, and response."  
    },  
    {  
      "role": "logging",  
      "status": "active",  
      "definition": "Observability role for emitted logs, logging behavior, or diagnostic event output."  
    },  
    {  
      "role": "manifest",  
      "status": "active",  
      "definition": "Indexing-registry role for declared inventory, package, or structural listing metadata."  
    },  
    {  
      "role": "mapper",  
      "status": "active",  
      "definition": "Integration role for transforming one data, domain, or interface shape into another."  
    },  
    {  
      "role": "migration",  
      "status": "active",  
      "definition": "Migration role for transition, conversion, version-shift, or one-time state/schema movement work."  
    },  
    {  
      "role": "mock",  
      "status": "active",  
      "definition": "Quality-support role for simulated behavior or replacement test doubles."  
    },  
    {  
      "role": "monitoring",  
      "status": "active",  
      "definition": "Operations or observability role for monitoring signals, health visibility, or operational watch behavior."  
    },  
    {  
      "role": "packaging",  
      "status": "active",  
      "definition": "Build-system role for package assembly, distribution shape, bundling output, or publishable artifact structure."  
    },  
    {  
      "role": "perf",  
      "status": "active",  
      "definition": "Performance role for performance-sensitive behavior, measurement output, or optimization evidence."  
    },  
    {  
      "role": "plan",  
      "status": "active",  
      "definition": "Documentation role for intended work, sequencing, or implementation direction."  
    },  
    {  
      "role": "policy",  
      "status": "active",  
      "definition": "Documentation role for governing rules, constraints, or decision policy."  
    },  
    {  
      "role": "provider",  
      "status": "active",  
      "definition": "Integration role for supplying a bounded capability, dependency, service, or value source to a consumer context."  
    },  
    {  
      "role": "registry",  
      "status": "active",  
      "definition": "Indexing-registry role for canonical registered data."  
    },  
    {  
      "role": "resolver",  
      "status": "active",  
      "definition": "Integration role for resolving references, lookups, routing decisions, or context mappings."  
    },  
    {  
      "role": "results",  
      "status": "active",  
      "definition": "Role for output shaping and consumer-ready result modeling."  
    },  
    {  
      "role": "results-style",  
      "status": "active",  
      "definition": "Style role for presentation-layer mutations of user-visible result output."  
    },  
    {  
      "role": "router",  
      "status": "active",  
      "definition": "Surface-system role for route, path, or dispatch behavior."  
    },  
    {  
      "role": "schema",  
      "status": "active",  
      "definition": "Data-model role for structural validation, shape definition, or data contract modeling."  
    },  
    {  
      "role": "secrets",  
      "status": "active",  
      "definition": "Security role for secret references, secret access policy, credential handling, or protected configuration."  
    },  
    {  
      "role": "settings",  
      "status": "active",  
      "definition": "Configuration role for user, system, runtime, or tool settings that tune behavior without owning behavior itself."  
    },  
    {  
      "role": "spec",  
      "status": "active",  
      "definition": "Documentation role for formal specification."  
    },  
    {  
      "role": "storage",  
      "status": "active",  
      "definition": "Persistence role for stored state, storage access, persistence contracts, or retained data behavior."  
    },  
    {  
      "role": "telemetry",  
      "status": "active",  
      "definition": "Observability role for emitted measurements, traces, metrics, or runtime visibility payloads."  
    },  
    {  
      "role": "test",  
      "status": "active",  
      "definition": "Quality-support role for executable or documented verification."  
    },  
    {  
      "role": "tokens",  
      "status": "active",  
      "definition": "Indexing-registry role for reusable lexical, design, semantic, or symbolic tokens."  
    },  
    {  
      "role": "transport",  
      "status": "active",  
      "definition": "Networking role for transport behavior, protocol exchange, message movement, or communication boundary mechanics."  
    },  
    {  
      "role": "types",  
      "status": "active",  
      "definition": "Data-model role for type definitions."  
    },  
    {  
      "role": "view",  
      "status": "deprecated",  
      "definition": "Historical role from pre-current concern split.",  
      "notes": "Manual migration required."  
    },  
    {  
      "role": "wiring",  
      "status": "active",  
      "definition": "Architecture-support role for connecting modules, dependencies, or system parts."  
    },  
    {  
      "role": "worker",  
      "status": "active",  
      "definition": "Concurrency role for asynchronous, parallel, queued, or background execution behavior."  
    },  
    {  
      "role": "workflow",  
      "status": "active",  
      "definition": "Documentation role for process, sequence, or operating procedure."  
    }  
  \]  
}

### **Surface**

Artifact-consumption context describing how or where a file is used, exposed, or consumed.

Surface may provide structural context, but Surface is not itself a folder home.

Folder-home reasoning belongs to Tree.

#### **surfaces.registry.json**

Surface records own surface identity, status, and definition.

Surface records do not carry resolved agnostic-core meanings directly. Surface context meaning is represented through relationship or perspective records. Final responsibility meaning is resolved through category \+ role \+ surface \+ structural-home context \+ overlays \+ rules.

Intended registry content:

{  
  "version": "1",  
  "surfaces": \[  
    {  
      "surface": "ui-facing",  
      "status": "active",  
      "definition": "Artifact-consumption context for visually shipped or executed user-facing product code."  
    },  
    {  
      "surface": "runtime",  
      "status": "active",  
      "definition": "Artifact-consumption context for shipped or executed internal product code."  
    },  
    {  
      "surface": "tooling",  
      "status": "active",  
      "definition": "Artifact-consumption context for developer automation such as build, lint, codegen, CLIs, migrations, validators, repository tasks, and scripts."  
    },  
    {  
      "surface": "quality",  
      "status": "active",  
      "definition": "Artifact-consumption context for tests, fixtures, mocks, benchmarks, validation artifacts, and quality-support materials."  
    },  
    {  
      "surface": "docs",  
      "status": "active",  
      "definition": "Artifact-consumption context for human-facing documentation artifacts."  
    },  
    {  
      "surface": "data",  
      "status": "active",  
      "definition": "Artifact-consumption context for structured payload artifacts consumed by runtime, tooling, quality, documentation, or registry logic."  
    },  
    {  
      "surface": "config",  
      "status": "active",  
      "definition": "Artifact-consumption context for configuration artifacts and environment-oriented setup."  
    },  
    {  
      "surface": "ops",  
      "status": "active",  
      "definition": "Artifact-consumption context for operational, infrastructure, deployment, monitoring, and CI/CD artifacts."  
    },  
    {  
      "surface": "generated",  
      "status": "active",  
      "definition": "Artifact-consumption context for machine-generated outputs where generation status is structurally important."  
    },  
    {  
      "surface": "vendor",  
      "status": "active",  
      "definition": "Artifact-consumption context for third-party, vendored, externally maintained, or externally sourced material."  
    },  
    {  
      "surface": "experimental",  
      "status": "active",  
      "definition": "Artifact-consumption context for prototypes, spikes, playgrounds, and relaxed-rule exploratory work."  
    },  
    {  
      "surface": "examples",  
      "status": "active",  
      "definition": "Artifact-consumption context for demos, tutorials, samples, and demonstrative material."  
    },  
    {  
      "surface": "assets",  
      "status": "active",  
      "definition": "Artifact-consumption context for non-code static assets and shipped resources."  
    }  
  \]  
}

### Structural Home

Registry-backed Tree-owned home/location concept used to represent recognized structural folder context.

A Structural Home is not itself a Surface. Surface describes how or where an artifact is consumed; Structural Home describes the recognized folder/home location that houses responsibilities.

A Structural Home is not the same as Semantic Home. Semantic Home is derived from folder naming and semantic alignment rather than stored as a shared canonical entity.

### **structural-homes.registry.json**

Structural Home is a registry-backed Tree-side canonical noun. It represents recognized structural folder/home context.

Structural Home is not the same as Surface. Surface describes artifact-consumption context; Structural Home describes registry-backed folder/home context.

Structural Home is not the same as Semantic Home. Semantic Home is derived from folder naming, folder depth, and semantic alignment with Naming-derived semantic name, semantic family, or semantic root outputs.

Intended registry content:

{

"version": "1",

"structuralHomes": \[

{ "structuralHome": "src", "status": "active", "definition": "Primary source or implementation home for shipped or executed code." },

{ "structuralHome": "app", "status": "active", "definition": "Application composition or framework-level app home for route, layout, host, or entry structures." },

{ "structuralHome": "doc", "status": "active", "definition": "Human-facing documentation home." },

{ "structuralHome": "tests", "status": "active", "definition": "Quality-support home for tests, fixtures, mocks, benchmarks, or validation artifacts." },

{ "structuralHome": "scripts", "status": "active", "definition": "Tooling automation home for scripts, CLIs, migrations, codegen, or repository tasks." },

{ "structuralHome": "config", "status": "active", "definition": "Configuration and environment-oriented setup home." },

{ "structuralHome": "data", "status": "active", "definition": "Structured payload, registry-data, fixture-data, or reusable data home." },

{ "structuralHome": "ops", "status": "active", "definition": "Operations, infrastructure, deployment, monitoring, or CI/CD home." },

{ "structuralHome": "assets", "status": "active", "definition": "Static asset or shipped resource home." },

{ "structuralHome": "generated", "status": "active", "definition": "Machine-generated output home where generated status is structurally important." },

{ "structuralHome": "vendor", "status": "active", "definition": "Third-party, vendored, or externally maintained material home." },

{ "structuralHome": "examples", "status": "active", "definition": "Demo, tutorial, sample, or demonstrative material home." },

{ "structuralHome": "experimental", "status": "active", "definition": "Prototype, spike, playground, or relaxed-rule exploratory home." },

{ "structuralHome": "compat", "status": "active", "definition": "Compatibility, shim, adapter, or transition-support home." }

\]

}

### **Agnostic-Core Meaning**

Shared canonical interpretive entity used to describe reusable responsibility meanings such as structure, behavior, reference, output, and presentation.

Agnostic-core meaning is not a replacement for Category, Role, or Surface identity. It is the shared vocabulary used to resolve how those entities express responsibility in context.

Agnostic-core meaning identity, status, and definition belong to agnostic-core-meanings.registry.json. Contextual perspectives, relationships, and runtime normalization own how those meanings are applied in Category → Role and Surface → Structural Home contexts.

Agnostic-core meaning definitions belong here as definition overlays. They explain the meaning entity; they do not resolve role/category/surface interpretation by themselves.

#### **agnostic-core-meanings.registry.json**

### 

{  
  "version": "1",  
  "meanings": \[  
    {  
      "meaning": "structure",  
      "status": "active",  
      "definition": "Composition, arrangement, and assembly of parts into a coherent whole."  
    },  
    {  
      "meaning": "behavior",  
      "status": "active",  
      "definition": "Actions, responses, decisions, state, and change over time."  
    },  
    {  
      "meaning": "reference",  
      "status": "active",  
      "definition": "Declarative meaning, static knowledge, reusable facts, or domain reference content."  
    },  
    {  
      "meaning": "output",  
      "status": "active",  
      "definition": "Consumer-ready result shaping."  
    },  
    {  
      "meaning": "presentation",  
      "status": "active",  
      "definition": "How information, capabilities, or deliverables are surfaced, arranged, formatted, or made usable."  
    }  
  \]  
}

# 2.2 Shared Contextual Perspective Registries

## Registry Purpose

Defines shared contextual perspectives that connect canonical registry nouns without redefining those nouns.  
Contextual perspectives are stored policy context. Generated/runtime views may flatten or regroup them, but the stored perspective remains the source for that relationship context.

## Ownership

Shared suite registry.

## category-role-perspective.registry.json

Category → Role perspective records own category-specific role membership and category-specific meaning context.  
This registry references Category, Role, and Agnostic-Core Meaning canonical entity records.  
Perspective records do not own category identity, role identity, role status, or role definitions. Runtime may join those values from canonical entity registries.  
Agnostic-core meanings belong here because this is where role meaning is interpreted in category context. The same role name may appear in more than one category, and the agnostic-core meaning vector separates contextual responsibility.  
agnosticCoreMeanings is always a meaning vector, even when it contains only one meaning. This keeps single-meaning roles, multi-meaning roles, style overlays, and future context-dependent roles compatible with the same shape.  
Intended registry content:  
{  
  "version": "1",  
  "rolesByCategory": {  
    "architecture-support": \[  
      { "role": "boundary", "agnosticCoreMeanings": \["structure"\], "guarded": true },  
      { "role": "cli", "agnosticCoreMeanings": \["behavior", "presentation"\] },  
      { "role": "contracts", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "wiring", "agnosticCoreMeanings": \["structure"\] }  
    \],  
    "build-system": \[  
      { "role": "buildsys", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "packaging", "agnosticCoreMeanings": \["structure", "output"\] }  
    \],  
    "concern-core": \[  
      { "role": "build", "agnosticCoreMeanings": \["structure"\] },  
      { "role": "knowledge", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "logic", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "results", "agnosticCoreMeanings": \["output"\] }  
    \],  
    "concern-style": \[  
      {  
        "role": "build-style",  
        "inheritsFrom": { "category": "concern-core", "role": "build" },  
        "baseMeanings": \["structure"\],  
        "overlayMeanings": \["presentation"\],  
        "agnosticCoreMeanings": \["structure", "presentation"\]  
      },  
      {  
        "role": "results-style",  
        "inheritsFrom": { "category": "concern-core", "role": "results" },  
        "baseMeanings": \["output"\],  
        "overlayMeanings": \["presentation"\],  
        "agnosticCoreMeanings": \["output", "presentation"\]  
      }  
    \],  
    "concurrency": \[  
      { "role": "worker", "agnosticCoreMeanings": \["behavior"\] }  
    \],  
    "configuration": \[  
      { "role": "config", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "settings", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "env", "agnosticCoreMeanings": \["reference"\] }  
    \],  
    "data-model": \[  
      { "role": "dto", "agnosticCoreMeanings": \["output"\] },  
      { "role": "schema", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "types", "agnosticCoreMeanings": \["reference"\] }  
    \],  
    "deprecated": \[  
      { "role": "view", "agnosticCoreMeanings": \["presentation"\], "notes": "Historical role from pre-current concern split; manual migration required." }  
    \],  
    "documentation": \[  
      { "role": "audit", "agnosticCoreMeanings": \["output"\] },  
      { "role": "healthcheck", "agnosticCoreMeanings": \["output"\] },  
      { "role": "plan", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "policy", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "spec", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "workflow", "agnosticCoreMeanings": \["behavior"\] }  
    \],  
    "indexing-registry": \[  
      { "role": "anchor", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "catalog", "agnosticCoreMeanings": \["reference"\], "guarded": true },  
      { "role": "ids", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "index", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "manifest", "agnosticCoreMeanings": \["structure", "reference"\], "guarded": true },  
      { "role": "registry", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "tokens", "agnosticCoreMeanings": \["reference"\] }  
    \],  
    "integration-adapter": \[  
      { "role": "adapter", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "client", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "gateway", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "mapper", "agnosticCoreMeanings": \["output"\] },  
      { "role": "provider", "agnosticCoreMeanings": \["behavior"\], "guarded": true },  
      { "role": "resolver", "agnosticCoreMeanings": \["behavior"\] }  
    \],  
    "localization": \[  
      { "role": "i18n", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "locale", "agnosticCoreMeanings": \["reference"\] }  
    \],  
    "migration": \[  
      { "role": "migration", "agnosticCoreMeanings": \["behavior"\] }  
    \],  
    "networking": \[  
      { "role": "transport", "agnosticCoreMeanings": \["behavior"\] }  
    \],  
    "observability": \[  
      { "role": "logging", "agnosticCoreMeanings": \["output"\] },  
      { "role": "telemetry", "agnosticCoreMeanings": \["output"\] }  
    \],  
    "operations-support": \[  
      { "role": "deploy", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "infra", "agnosticCoreMeanings": \["structure"\] },  
      { "role": "monitoring", "agnosticCoreMeanings": \["output"\] }  
    \],  
    "performance": \[  
      { "role": "perf", "agnosticCoreMeanings": \["output"\] }  
    \],  
    "persistence": \[  
      { "role": "cache", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "storage", "agnosticCoreMeanings": \["behavior"\] }  
    \],  
    "quality-support": \[  
      { "role": "benchmark", "agnosticCoreMeanings": \["output"\] },  
      { "role": "fixture", "agnosticCoreMeanings": \["reference"\] },  
      { "role": "mock", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "test", "agnosticCoreMeanings": \["behavior"\] }  
    \],  
    "security": \[  
      { "role": "auth", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "crypto", "agnosticCoreMeanings": \["behavior"\] },  
      { "role": "secrets", "agnosticCoreMeanings": \["reference"\] }  
    \],  
    "surface-system": \[  
      { "role": "entry", "agnosticCoreMeanings": \["structure"\], "guarded": true },  
      { "role": "host", "agnosticCoreMeanings": \["structure"\], "guarded": true },  
      { "role": "router", "agnosticCoreMeanings": \["behavior"\] }  
    \]  
  }  
}

## category-surface-perspective.registry.json

Category → Surface perspective records own category-specific surface allowance context.  
This registry references Category and Surface canonical entity records.  
Allowed surface policy belongs here rather than in generated documentation views.  
Intended registry content:  
{  
  "version": "1",  
  "surfacesByCategory": {  
    "architecture-support": \["runtime", "ui-facing", "tooling", "quality"\],  
    "build-system": \["tooling", "ops", "config"\],  
    "concern-core": \["ui-facing"\],  
    "concern-style": \["ui-facing"\],  
    "concurrency": \["runtime", "tooling"\],  
    "configuration": \["runtime", "ui-facing", "tooling", "config"\],  
    "data-model": \["runtime", "ui-facing", "tooling", "quality", "data"\],  
    "deprecated": \["ui-facing", "runtime", "tooling", "quality", "docs", "data", "config", "ops", "generated", "vendor", "experimental", "examples", "assets"\],  
    "documentation": \["docs"\],  
    "indexing-registry": \["runtime", "ui-facing", "tooling", "quality", "data"\],  
    "integration-adapter": \["runtime", "ui-facing", "tooling", "quality"\],  
    "localization": \["ui-facing", "runtime", "data"\],  
    "migration": \["tooling", "ops", "quality"\],  
    "networking": \["runtime", "ui-facing", "tooling", "quality"\],  
    "observability": \["runtime", "ui-facing", "tooling", "ops"\],  
    "operations-support": \["ops", "tooling"\],  
    "performance": \["runtime", "ui-facing", "tooling", "quality"\],  
    "persistence": \["runtime", "ui-facing", "tooling", "quality"\],  
    "quality-support": \["quality"\],  
    "security": \["runtime", "ui-facing", "tooling", "ops"\],  
    "surface-system": \["runtime", "ui-facing"\]  
  }  
}

# **surface-structural-home-perspective.registry.json**

Surface → Structural Home perspective records own surface-specific structural-home context.

This registry references Surface, Structural Home, and Agnostic-Core Meaning canonical entity records.

Perspective records do not own surface identity, structural-home identity, entity status, or entity definitions. Runtime may join those values from canonical entity registries.

Agnostic-core meanings belong here because this is where structural-home meaning is interpreted in surface context. The same structural home may appear under more than one surface, and the agnostic-core meaning vector separates contextual placement responsibility.

`agnosticCoreMeanings` is always a meaning vector, even when it contains only one meaning. This keeps single-meaning homes, multi-meaning homes, transition homes, and future context-dependent homes compatible with the same shape.

`signalStrength` describes how strongly the structural home supports the surface context. It is evidence for Tree placement reasoning, not automatic proof of correct placement.

Intended registry content:

{  
  "version": "1",  
  "structuralHomesBySurface": {  
    "ui-facing": \[  
      {  
        "structuralHome": "app",  
        "agnosticCoreMeanings": \["structure", "presentation"\],  
        "signalStrength": "strong"  
      },  
      {  
        "structuralHome": "assets",  
        "agnosticCoreMeanings": \["presentation", "output"\],  
        "signalStrength": "contextual"  
      },  
      {  
        "structuralHome": "examples",  
        "agnosticCoreMeanings": \["reference", "presentation"\],  
        "signalStrength": "contextual"  
      }  
    \],  
    "runtime": \[  
      {  
        "structuralHome": "src",  
        "agnosticCoreMeanings": \["structure", "behavior"\],  
        "signalStrength": "strong"  
      },  
      {  
        "structuralHome": "app",  
        "agnosticCoreMeanings": \["structure", "behavior", "presentation"\],  
        "signalStrength": "contextual"  
      },  
      {  
        "structuralHome": "compat",  
        "agnosticCoreMeanings": \["structure", "behavior"\],  
        "signalStrength": "contextual",  
        "notes": "Transition-support home. Stronger evidence requires shim, compatibility, migration, or bridge context."  
      }  
    \],  
    "tooling": \[  
      {  
        "structuralHome": "scripts",  
        "agnosticCoreMeanings": \["behavior"\],  
        "signalStrength": "strong"  
      },  
      {  
        "structuralHome": "config",  
        "agnosticCoreMeanings": \["reference"\],  
        "signalStrength": "contextual"  
      },  
      {  
        "structuralHome": "compat",  
        "agnosticCoreMeanings": \["structure", "behavior"\],  
        "signalStrength": "contextual",  
        "notes": "Transition-support home. Stronger evidence requires tooling migration, shim, script bridge, or compatibility context."  
      }  
    \],  
    "quality": \[  
      {  
        "structuralHome": "tests",  
        "agnosticCoreMeanings": \["behavior", "reference", "output"\],  
        "signalStrength": "strong"  
      },  
      {  
        "structuralHome": "data",  
        "agnosticCoreMeanings": \["reference"\],  
        "signalStrength": "contextual"  
      },  
      {  
        "structuralHome": "compat",  
        "agnosticCoreMeanings": \["behavior"\],  
        "signalStrength": "contextual",  
        "notes": "Transition-support home. Stronger evidence requires compatibility testing, shim coverage, or migration validation context."  
      }  
    \],  
    "docs": \[  
      {  
        "structuralHome": "doc",  
        "agnosticCoreMeanings": \["reference", "output"\],  
        "signalStrength": "strong"  
      }  
    \],  
    "data": \[  
      {  
        "structuralHome": "data",  
        "agnosticCoreMeanings": \["reference", "output"\],  
        "signalStrength": "strong"  
      }  
    \],  
    "config": \[  
      {  
        "structuralHome": "config",  
        "agnosticCoreMeanings": \["reference"\],  
        "signalStrength": "strong"  
      }  
    \],  
    "ops": \[  
      {  
        "structuralHome": "ops",  
        "agnosticCoreMeanings": \["structure", "behavior", "output"\],  
        "signalStrength": "strong"  
      },  
      {  
        "structuralHome": "scripts",  
        "agnosticCoreMeanings": \["behavior"\],  
        "signalStrength": "contextual"  
      },  
      {  
        "structuralHome": "config",  
        "agnosticCoreMeanings": \["reference"\],  
        "signalStrength": "contextual"  
      }  
    \],  
    "generated": \[  
      {  
        "structuralHome": "generated",  
        "agnosticCoreMeanings": \["output"\],  
        "signalStrength": "strong"  
      }  
    \],  
    "vendor": \[  
      {  
        "structuralHome": "vendor",  
        "agnosticCoreMeanings": \["reference"\],  
        "signalStrength": "strong"  
      }  
    \],  
    "experimental": \[  
      {  
        "structuralHome": "experimental",  
        "agnosticCoreMeanings": \["behavior", "reference"\],  
        "signalStrength": "strong"  
      },  
      {  
        "structuralHome": "examples",  
        "agnosticCoreMeanings": \["reference", "presentation"\],  
        "signalStrength": "contextual"  
      }  
    \],  
    "examples": \[  
      {  
        "structuralHome": "examples",  
        "agnosticCoreMeanings": \["reference", "presentation"\],  
        "signalStrength": "strong"  
      },  
      {  
        "structuralHome": "assets",  
        "agnosticCoreMeanings": \["presentation", "output"\],  
        "signalStrength": "contextual"  
      }  
    \],  
    "assets": \[  
      {  
        "structuralHome": "assets",  
        "agnosticCoreMeanings": \["presentation", "output"\],  
        "signalStrength": "strong"  
      }  
    \]  
  }  
}

## **Perspective Type**

Stored contextual perspective registries.

rolesByCategory is the stored contextual perspective shape for Category → Role.

surfacesByCategory is the stored contextual perspective shape for Category → Surface.

structuralHomesBySurface is the stored contextual perspective shape for Surface → Structural Home.

Runtime may normalize any of these shapes into flat lookup-ready records, but generated/runtime records must not become the source of truth.

## **Runtime Normalization**

Runtime may normalize grouped Category → Role records into lookup-ready role-in-category records.

Runtime may normalize grouped Category → Surface records into lookup-ready allowed-surface records.

Runtime may normalize grouped Surface → Structural Home records into lookup-ready surface-home records.

Runtime records may join status and definition from canonical registries, but perspective source records themselves do not own status or definitions.

Example normalized role record:

{  
 “role”: “logic”,  
 “category”: “concern-core”,  
 “roleStatus”: “active”,  
 “agnosticCoreMeanings”: \[“behavior”\]  
 }

Example normalized allowed-surface record:

{  
 “category”: “concern-core”,  
 “surface”: “ui-facing”,  
 “surfaceStatus”: “active”,  
 “allowance”: “allowed”  
 }

Example normalized surface-home record:

{  
 “surface”: “runtime”,  
 “structuralHome”: “src”,  
 “surfaceStatus”: “active”,  
 “structuralHomeStatus”: “active”,  
 “agnosticCoreMeanings”: \[“structure”, “behavior”\],  
 “signalStrength”: “strong”  
 }

---

## **Does Not Own**

Contextual perspective registries do not own:

* category identity  
* role identity  
* surface identity  
* structural-home identity  
* entity status  
* entity definitions  
* filename parsing  
* semantic-family derivation  
* folder classification  
* structural-home recognition  
* observed tree evidence  
* lexical token scanning  
* final role interpretation without category \+ surface \+ rules  
* final placement confidence

## **Known Alignment Notes**

roles.registry.json now covers the role ids surfaced by the expanded Category → Role perspective records.

The expanded Category → Role perspective now covers the human-readable policy roles that were previously listed manually in 2.7.

The expanded Category → Surface perspective now covers the allowed-surface policy that was previously listed manually in 2.7.

The expanded Surface → Structural Home perspective now covers the first registry-backed Tree-side parity layer.

Surface → Structural Home perspective records provide Tree-side responsibility evidence, but final placement confidence still belongs to Tree runtime interpretation.

Generated policy views must be traceable back to these stored contextual perspective registries.

---

# **2.3 Supplemental Definitions / Diagnostic Definition Guidance**

## **Registry Purpose**

Clarifies where definition text belongs after canonical entity registries have been made explicit.

Canonical entity definitions now live directly in the canonical entity records that own them.

Current definition ownership:

* `categories.registry.json` owns Category definitions.  
* `roles.registry.json` owns Role definitions.  
* `surfaces.registry.json` owns Surface definitions.  
* `structural-homes.registry.json` owns Structural Home definitions.  
* `agnostic-core-meanings.registry.json` owns Agnostic-Core Meaning definitions.

No standalone supplemental definitions registry is currently required for the base target shape.

If supplemental definitions become necessary later, they should only describe information not already owned by canonical entity records, contextual perspective records, or bridge relationship records.

## **Ownership**

Definition text follows the registry record that owns the thing being defined.

Supplemental definition guidance is shared documentation guidance, not a competing registry source.

## **Perspective Type**

Documentation guidance for definition ownership.

## **Prose That Should Become Code**

* Definition-linked metadata may support diagnostics, report messages, documentation generation, trace output, or rule references.  
* Generated views may join entity definitions from their canonical registries.  
* Generated views must not create new definition truth when rendering documentation or diagnostics.

## **Does Not Own**

This section does not own:

* entity existence  
* entity definitions  
* relationship validity  
* validation behavior  
* runtime interpretation by itself  
* contextual meaning assignment

---

# **2.4 Shared Bridge / Relationship Registries**

## **Registry Purpose**

Defines explicit bridge and cross-cutting relationships that are stable enough to be reused by registries, resolvers, validators, reports, or generated views.

Relationship registries should not duplicate richer contextual perspective registries.

## **Ownership Rule**

Category → Role policy belongs to category-role-perspective.registry.json.

Category → Surface policy belongs to category-surface-perspective.registry.json.

Surface → Structural Home policy belongs to surface-structural-home-perspective.registry.json.

Relationship registries own cross-cutting edges that do not require a richer contextual perspective shape.

---

## **Ownership**

Shared bridge relationships are suite-owned.

Slice-local relationships are owned by their slice unless they redefine shared truth.

## **relationship-types.registry.json**

Relationship type records own relation identity, status, and definition.

Intended registry content:

{

  "version": "1",

  "relationshipTypes": \[

    {

      "relation": "provides-output-to",

      "status": "active",

      "definition": "Source produces named outputs that may be consumed by the target."

    },

    {

      "relation": "consumes-output-from",

      "status": "active",

      "definition": "Source consumes named outputs produced by the target."

    },

    {

      "relation": "maps-to-replacement",

      "status": "active",

      "definition": "Deprecated, legacy, or transitional entity maps to replacement guidance."

    },

    {

      "relation": "aligns-with-surface",

      "status": "active",

      "definition": "Source context aligns with a surface context without becoming that surface."

    },

    {

      "relation": "overlaps-with",

      "status": "active",

      "definition": "Two contexts intentionally overlap without being identical."

    },

    {

      "relation": "weak-signal-for",

      "status": "active",

      "definition": "Source is weak evidence for the target and must not be treated as authoritative by itself."

    },

    {

      "relation": "anti-pattern-for",

      "status": "active",

      "definition": "Source is evidence against the target when resolver rules determine the relation applies."

    }

  \]

}

## **relationships.registry.json**

Relationship records own concrete bridge or cross-cutting edges between registered entities, slices, or externally declared contexts.

Intended registry content:

{

  "version": "1",

  "relationships": \[

    {

      "sourceType": "slice",

      "sourceId": "naming",

      "relation": "provides-output-to",

      "targetType": "slice",

      "targetId": "tree",

      "outputIds": \[

        "semanticName",

        "semanticFamily",

        "semanticRoot",

        "dominantRole",

        "referencedRoles"

      \]

    },

    {

      "sourceType": "slice",

      "sourceId": "tree",

      "relation": "consumes-output-from",

      "targetType": "slice",

      "targetId": "naming",

      "inputIds": \[

        "semanticName",

        "semanticFamily",

        "semanticRoot",

        "dominantRole",

        "referencedRoles"

      \]

    }

  \]

}

## **Perspective Type**

Bridge relationship registry.

## **Runtime Normalization**

Runtime may normalize relationship records into lookup maps by source, target, relation, or consumed output id.

Relationship lookup records must remain traceable to `relationship-types.registry.json` and `relationships.registry.json`.

## **Prose That Should Become Code**

* relationship types must be validated against `relationship-types.registry.json`  
* relationship source and target ids must resolve to known entities, slices, or explicitly external contexts  
* bridge relationships must define allowed consumed or produced outputs  
* relationship cycles may require validation when a relation type is directional  
* relationship lookup maps must not duplicate richer perspective policy

## **Does Not Own**

Relationship registries do not own:

* canonical entity definitions  
* Category → Role policy  
* Category → Surface policy  
* Surface → Structural Home policy  
* contextual meaning-vector assignment  
* validator behavior by themselves  
* final placement confidence by themselves

---

# 2.5 Shared Generated / Runtime Perspective Views

## Registry Purpose

Defines derived, generated, or runtime-normalized views of shared registry information.

Generated/runtime views are consumers of registry truth. They may group, flatten, index, summarize, or trace canonical and contextual registry records, but they must not become a competing source of policy truth.

## Ownership

Generated/runtime view ownership depends on the producer:

resolver-generated runtime view

reporting-generated view

documentation-generated view

slice-owned generated view

Canonical stored perspective registries are not defined here. Stored contextual perspectives belong in 2.2. Bridge and relationship registries belong in 2.4.

## View Types

Allowed generated/runtime view types include:

lookup map

trace view

documentation view

diagnostic view

report summary view

resolver-normalized record

## Examples

A documentation view may display roles grouped by category or allowed surfaces by category.

A runtime lookup view may flatten Category → Role perspective records into lookup-ready role-in-category records.

A diagnostic trace view may show which canonical entities, contextual perspectives, relationships, and resolver rules produced a resolved meaning vector.

## Traceability Rule

Every generated/runtime perspective must trace back to one or more of:

canonical entity registry

contextual perspective registry

relationship registry

slice-owned resolver output

observed validation evidence

Interpretation outcomes are not generated views. Their identity, assignment, and reporting rules are defined in Architectural Core & Principles, “Definitions, Interpretations, and Findings.” Generated views may render outcomes and must trace to them.

## Prose That Should Become Code

build derived lookup maps

verify generated views trace to source records

detect duplicated or competing truth

separate policy truth from observed evidence

emit trace metadata in reports when useful

## Does Not Own

Generated/runtime views do not own:

entity identity

relationship validity

role/category/surface policy

agnostic-core meaning assignment

structural-home recognition

observed evidence truth

# 2.6 Cross-Cutting Interpretation Notes

## Registry Purpose

Defines shared interpretation guidance for reusable responsibility meanings, role/category/surface interpretation, and deferred principle lenses.

This section explains how the registry model should be interpreted. It does not define a competing registry shape.

## Ownership

Shared interpretation guidance backed by the canonical entity registry, contextual perspective registries, bridge/relationship registries, and generated/runtime views.

## **Canonical Source Alignment**

Agnostic-core meaning identity and definitions belong to agnostic-core-meanings.registry.json in 2.1.

Category → Role meaning vectors belong to category-role-perspective.registry.json in 2.2.

Surface → Structural Home responsibility evidence belongs to surface-structural-home-perspective.registry.json in 2.2.

Cross-entity relationship edges belong to relationship/bridge registries in 2.4.

Generated lookup, trace, report, and documentation views belong to 2.5.

The human-readable Category / Role / Surface policy view in 2.7 is now a generated documentation view backed by 2.2, 2.4, and 2.5.

## Contextual Meaning Resolution Model

Agnostic-core meanings are shared interpretive entities used to resolve responsibility meaning when registry context changes.

Meaning should not be attached to a role name alone. A role usage resolves meaning through its full context:

role \+ category \+ surface \+ applicable overlays \+ applicable rules \+ language/profile context

Role, Category, Surface, Structural Home, and Agnostic-Core Meaning each provide stable identity. Responsibility meaning is resolved through explicit contextual perspectives, relationship edges, resolver behavior, and runtime views.

The lowest meaningful grain for contextual role interpretation is usually role-in-category. Surface-aware interpretation may later resolve at role-category-surface when the surface changes the responsibility meaning or adds an overlay.

This does not make agnostic-core meaning a replacement for Role, Category, Surface, or Structural Home. It makes agnostic-core the shared vocabulary used to explain how those entities express responsibility in context.

## Concern-Core and Style Overlay Rule

Concern-core roles express one base agnostic-core meaning in the ui-facing concern-core context:

build → structure

logic → behavior

knowledge → reference

results → output

Concern-style roles express the inherited base meaning plus a presentation overlay:

build-style → structure \+ presentation

results-style → output \+ presentation

The style lane does not create a separate foundation of meaning. It applies a presentation-constrained overlay to the corresponding concern-core lane on the ui-facing surface.

## Agnostic-Core Meaning Summary

structure: composition, arrangement, and assembly of parts into a coherent whole.

behavior: actions, responses, decisions, state, and change over time.

reference: declarative meaning, static knowledge, reusable facts, or domain reference content.

output: consumer-ready result shaping.

presentation: how information, capabilities, or deliverables are surfaced, arranged, formatted, or made usable.

These summaries are explanatory. The canonical identity and definition records remain in 2.1.

## Output vs. Presentation Boundary

Output concerns the consumer-ready result itself.

Presentation concerns how that result or capability is surfaced for consumer use.

If a change primarily affects what the consumer receives, it is output-oriented.

If a change primarily affects how the consumer encounters, uses, or perceives it, it is presentation-oriented.

## Role, Meaning, and Principle Distinction

Role is the formal registry label for the dominant responsibility lane of a file within a category and surface.

Meaning is the semantic responsibility pattern that the role expresses in context.

Principle is the evaluative lens used to interpret and validate how that responsibility is expressed.

Rules:

A role is the registered lane name.

A meaning is the abstract responsibility pattern that recurs across contexts.

A principle is the lens used to evaluate and validate that responsibility.

A role may express one or more meanings.

A meaning may be evaluated through one or more principles.

Principles do not replace roles or categories.

Meanings do not override registry policy.

## Deferred Principle Lens Candidates

Potential deferred agnostic-core principle lenses include:

behavior / decision

static reference meaning

output shaping

presentation / surfacing

ownership / lifecycle

boundary / integration

identity / addressing

configuration / tuning

persistence / exchange

observation / measurement

These are candidate interpretive lenses, not final canonical principle registry entries. They should become registry-backed only if they are reused consistently enough to support validation, diagnostics, or documentation generation.

## Role Naming Guardrail

Some roles require tighter interpretation guards because their names are semantically compressive or context-sensitive.

Guarded roles include:

provider

boundary

manifest

catalog

host

entry

For these roles, category policy, surface policy, and validator rules take precedence over broad natural-language interpretations of the role name.

provider should remain especially guarded as a semantically compressive role. It should only be allowed when the role meaning is singular enough in context and does not become a vague dependency source, ownership bucket, service bucket, or catch-all integration label.

## Prose That Should Become Registry Data

principle lens entries, but only after repeated reuse

role guardrail metadata for compressive roles if diagnostics need it

surface/context overlay records if they become stable enough

additional role-category meaning vectors not already covered by 2.2

## Prose That Should Become Code

role interpretation may consult meaning metadata

meaning metadata must not override category/surface/role policy

presentation-specific mutation remains constrained to style lanes where applicable

output vs. presentation distinction may support diagnostics or role guidance

validate that generated views do not introduce competing truth

## Prose That Should Stay Documentation

explanation of role/meaning/principle distinction

why meanings are reusable but not formal identity

examples of how meanings recur across roles and surfaces

## Does Not Own

This section does not own:

role identity

category membership

allowed surface policy

agnostic-core meaning identity or definition records

contextual meaning-vector assignments

filename validity

folder placement validity

final validation result by itself

# 2.7 Generated Category / Role / Surface Policy View

## Registry Purpose

Defines the human-readable policy view produced from shared registry sources.  
This section is now a generated/documentation-facing view contract, not an additional policy registry.

## **Source Registry Ownership Remains With**

* categories.registry.json  
* roles.registry.json  
* surfaces.registry.json  
* agnostic-core-meanings.registry.json  
* category-role-perspective.registry.json  
* category-surface-perspective.registry.json  
* surface-structural-home-perspective.registry.json  
* relationships.registry.json  
* Generated/runtime perspective rules in 2.5

## Perspective Type

Generated documentation view.  
The view may display Categories, Roles, Allowed Surfaces, meaning vectors, style overlays, guarded-role warnings, deprecation notes, and registry coverage gaps.

## Rendering Contract

A generated Category / Role / Surface policy view should show:  
Category identity and definition from categories.registry.json  
Role membership from category-role-perspective.registry.json  
Allowed surfaces from category-surface-perspective.registry.json  
Role status and definition from roles.registry.json  
Surface status and definition from surfaces.registry.json  
Agnostic-core meaning labels from agnostic-core-meanings.registry.json  
Cross-entity edges from relationships.registry.json when needed  
Warnings when a perspective role does not yet have a canonical role record  
Warnings when a category has roles but no allowed surfaces, or surfaces but no roles

## Generated View Example

For each category, the generated view may render:  
Category: concern-core  
Roles: build, logic, knowledge, results  
Allowed surfaces: ui-facing  
Meaning vector summary: build → structure; logic → behavior; knowledge → reference; results → output  
Trace: category-role-perspective.registry.json \+ category-surface-perspective.registry.json \+ roles.registry.json \+ surfaces.registry.json  
This example is documentation output. It is not the source of truth.

## Prose That Should Become Code

build generated category/role/surface documentation views  
verify generated views trace to source records  
emit missing-role-registry-entry diagnostics  
emit missing-allowed-surface diagnostics  
emit duplicated-policy-source diagnostics

## Prose That Should Stay Documentation

how to read the generated policy view  
why Category, Role, Surface, and Meaning remain separate nouns  
why generated views are not policy truth

## Does Not Own

This generated view does not own:  
category identity  
role identity  
surface identity  
role membership  
allowed-surface policy  
meaning-vector assignment  
relationship validity  
filename parsing  
semantic-family interpretation  
folder classification  
structural-home detection  
lexical scanning  
report formatting

## Remaining Alignment Notes

roles.registry.json now includes canonical records for the role ids surfaced by the expanded perspective coverage.  
The generated view is now positioned to become mechanically reproducible from registry data with no manual checklist content.

# **3\. Naming Slice Registry Blueprint**

## **Registry Purpose**

Defines Naming-owned registry concepts, filename interpretation policy, semantic-name interpretation, semantic-family outputs, ambiguity handling, and the prepared outputs Tree may consume.

Naming owns filename-derived semantic interpretation.

Tree may consume Naming outputs through an explicit bridge, but Tree must not re-derive Naming semantics from filenames.

## **Ownership**

Naming slice.

Shared Category, Role, and Surface concepts remain suite-owned even when Naming consumes them.

## **Slice-Owned Canonical Entities**

Naming-owned entities include:

* semantic name  
* semantic tokens  
* family root  
* semantic family  
* family subgroup  
* related semantic names  
* ambiguity flags  
* split-family flags  
* casing styles  
* separator rules  
* disambiguation markers

## **Definitions**

### **Semantic Name**

The semantic portion of a canonical filename.

It does not include the role segment or extension.

### **Semantic Tokens**

The normalized parts of a semantic name used for semantic-family interpretation.

### **Family Root**

The highest semantic-family anchor derived from the semantic name.

It is the broadest family identity currently recognized by Naming.

### **Semantic Family**

The main family identity derived from the semantic name.

It is more specific than the family root.

### **Family Subgroup**

An optional lower semantic grouping derived from the semantic name.

It is more specific than the semantic family.

### **Related Semantic Names**

Other semantic names observed in the same semantic family during the same Naming pass.

### **Ambiguity Flags**

Markers that show when semantic-family interpretation is not fully singular or required a heuristic boundary choice.

### **Split-Family Flags**

Markers that show when one observed family root is associated with more than one observed semantic family.

## **Intended Registry Content**

Future possible shape:

{

"version": "1",

"semanticNamePolicy": {

"canonicalPattern": "\<semantic-name\>.\<role\>.\<ext\>",

"semanticNameCase": "kebab-case",

"semanticRoleSeparator": ".",

"rolePosition": "suffix-before-extension"

},

"semanticFamilyPolicy": {

"deriveSemanticTokens": true,

"deriveFamilyRoot": true,

"deriveSemanticFamily": true,

"deriveFamilySubgroup": true,

"emitAmbiguityFlags": true,

"emitSplitFamilyFlags": true

}

}

## **Registry-Backed Language and Grammar Rules**

Connector tokens, descriptive tokens, and other semantic-name language rules are Naming-owned interpretation inputs.

Examples include:

* and  
* of  
* for  
* descriptive/modifier terms  
* domain-specific connector terms  
* down-weighted tokens  
* special interpretation tokens

These rules help Naming determine whether tokens should be treated as:

* a joined semantic unit  
* a descriptive modifier plus target semantic token  
* a broader phrase with weaker family significance  
* a token that should be down-weighted or interpreted through a special rule

Future possible shape:

{

"version": "1",

"semanticTokenPolicy": {

"connectorTokens": \["and", "of", "for"\],

"downWeightedTokens": \[\],

"descriptiveTokenRules": \[\],

"specialInterpretationRules": \[\]

}

}

## **Naming Relationships**

Naming relationships may include:

* semantic name derives semantic tokens  
* semantic tokens derive family root  
* family root may derive semantic family  
* semantic family may derive family subgroup  
* semantic family may contain related semantic names  
* ambiguity limits evidence strength  
* split-family flags identify unstable grouping evidence  
* Naming provides prepared outputs to Tree

Future possible relationship shape:

{

"version": "1",

"relationships": \[

{

"sourceType": "naming-output",

"sourceId": "semantic-family",

"relation": "may-be-consumed-by",

"targetType": "slice",

"targetId": "tree"

},

{

"sourceType": "naming-output",

"sourceId": "ambiguity-flags",

"relation": "limits-evidence-strength-of",

"targetType": "naming-output",

"targetId": "semantic-family"

}

\]

}

## **Naming Evidence Rules**

Not every semantic-family interpretation has the same strength.

A family root may be usable even when a stronger semantic-family interpretation is not.

A semantic family or family subgroup should only be treated as stronger evidence when the interpretation is singular enough to support it.

If ambiguity is present, the interpretation must remain limited.

Ambiguous interpretation must not be treated as stronger semantic-family truth than it actually is.

## **Naming Ownership Rules**

Naming owns:

* semantic-name interpretation  
* semantic-family interpretation  
* family-root interpretation  
* family-subgroup interpretation  
* ambiguity interpretation  
* split-family interpretation  
* naming validity judgments related to those outputs

Naming does not own:

* Tree folder-kind classification  
* Tree structural containment reasoning  
* Tree semantic folder context reasoning  
* Tree placement recommendations  
* shared Category, Role, or Surface truth

## **Naming Interpretation Rule**

Semantic-family meaning is determined by:

semantic name \+ naming interpretation rules \+ applicable ambiguity rules

It is not determined by token coincidence alone.

It is not determined by tree structure alone.

## **Naming Runtime Outputs**

Runtime may normalize Naming analysis into prepared outputs such as:

{

"path": "calculogic-validator/naming/src/naming-validator.logic.mjs",

"semanticName": "naming-validator",

"role": "logic",

"extension": "mjs",

"semanticTokens": \["naming", "validator"\],

"familyRoot": "naming",

"semanticFamily": "naming-validator",

"familySubgroup": null,

"ambiguityFlags": \[\],

"splitFamilyFlags": \[\]

}

## **Perspective Views**

Naming perspective views may include:

* semantic families by root  
* related semantic names by family  
* ambiguity flags by file  
* split-family flags by family root  
* normalized semantic-family outputs  
* semantic-name parse summaries  
* role parse summaries

## **Prose That Should Become Registry Data**

* semantic-name policy  
* casing styles  
* separator rules  
* role-position rules  
* connector tokens  
* descriptive token rules  
* ambiguity flag types  
* split-family flag types  
* special-case filename patterns  
* prepared output contracts

## **Prose That Should Become Code**

* parse semantic name from filename  
* parse role from filename  
* validate canonical filename shape  
* derive semantic tokens  
* derive family root  
* derive semantic family  
* derive family subgroup  
* apply connector/descriptive token rules  
* emit ambiguity flags  
* emit split-family flags  
* limit evidence strength when ambiguity is present  
* expose prepared outputs to Tree through explicit bridge

## **Prose That Should Stay Documentation**

* why semantic-family interpretation belongs to Naming  
* why Tree must not re-derive semantic families  
* why observed semantic-family truth is not registry truth  
* why token coincidence alone is insufficient

## **Does Not Own**

Naming does not own:

* folder kind  
* structural home  
* semantic home  
* structural containment context  
* placement recommendations  
* lexical token coherence  
* final architectural judgment by itself

# **4\. Naming and Tree Bridge Contract**

## **Registry Purpose**

Defines how Tree may consume Naming-owned outputs without re-owning or re-deriving filename semantics.

## **Ownership**

Shared bridge contract between Naming and Tree.

Naming owns the produced semantic outputs.

Tree owns the structural interpretation that consumes those outputs.

## **Bridge Rule**

Naming provides semantic-family interpretation.

Tree may use that interpretation when reasoning about structure.

Tree must not replace Naming’s semantic interpretation with its own filename parsing.

## **Bridge Inputs from Naming**

Tree may consume prepared Naming outputs such as:

* semantic name  
* semantic tokens  
* family root  
* semantic family  
* family subgroup  
* related semantic names  
* ambiguity flags  
* split-family flags  
* role/category/status parse outputs  
* special-case classifications

## **Tree Consumption Rules**

Tree must interpret Naming-owned semantic-family information together with:

* folder kind  
* structural containment context  
* semantic folder context  
* surface context  
* local tree context  
* broader tree context  
* applicable Tree rules

A shared semantic family does not, by itself, mean files should be grouped together structurally.

The same semantic-family material may appear in different tree contexts.

That does not automatically mean those files belong in the same structural grouping.

## **Policy Truth and Observed Truth**

The registry defines policy truth.

Naming interpretation provides observed semantic-family truth for the current pass.

Observed truth may inform later registry decisions.

Observed truth does not become registry truth automatically.

## **Target / Future Bridge Relationship Shape**

## 

## **This is a target registry expression, not the current runtime bridge mechanism.**

{  
"version": "1",  
"bridgeContracts": \[  
{  
"fromSlice": "naming",  
"toSlice": "tree",  
"providedOutputs": \[  
"semanticName",  
"semanticTokens",  
"familyRoot",  
"semanticFamily",  
"familySubgroup",  
"ambiguityFlags",  
"splitFamilyFlags"  
\],  
"consumerRules": \[  
"tree-must-not-rederive-semantic-family",  
"ambiguity-flags-limit-tree-evidence-strength",  
"semantic-family-alone-does-not-imply-structural-grouping"  
\]  
}  
\]  
}

## **Prose That Should Become Registry Data**

* bridge contract from Naming to Tree  
* list of allowed Naming outputs Tree may consume  
* bridge consumer rules  
* evidence-strength notes tied to ambiguity flags

## **Prose That Should Become Code**

* Tree receives Naming outputs through prepared metadata  
* Tree must not parse semantic family independently from filenames  
* Tree must downgrade or limit evidence when ambiguity flags are present  
* bridge outputs must be versioned or contract-checked

## **Prose That Should Stay Documentation**

* explanation of why Naming and Tree are separate reasoning lanes  
* explanation of why shared semantic family does not automatically imply grouping  
* explanation of policy truth vs. observed semantic-family truth

\# 4.5 Structural Addressing Slice / Layer

\#\# Registry Purpose

Defines the validator’s shared structural-addressing model.

Structural Addressing assigns deterministic coordinates to ordered structures so validator slices, documentation workflows, code workflows, and future comparison routines can prepare, inspect, compare, or consume structure consistently.

Structural Addressing is not limited to repository folder trees.

It may address:

\- codebase folder/file trees;  
\- natural-language documentation structure;  
\- internal code-file structure;  
\- NL-to-code comparison structure;  
\- future validator-compatible platform-exported code structures.

Structural Addressing provides pre-reasoning evidence. It prepares stable coordinates and addressed snapshots. It does not, by itself, decide placement correctness, semantic correctness, implementation correctness, whole-placement confidence, or final diagnostic severity.

\#\# Authority / Implementation Status  
This section uses concrete registry shapes to harden intended direction, but those shapes do not automatically mean the runtime already implements them.

Status labels for this section:  
\`\`\`text  
Current runtime \= behavior or names currently implemented in code.  
Current implementation anchor \= existing code that proves current behavior and may guide migration.  
Target registry shape \= intended registry content written here before implementation.  
Planned runtime \= intended future loader, command, adapter, or runtime behavior not yet implemented.  
Future/deferred \= valid later idea, not part of the active implementation path.  
Migration anchor only \= current file or registry useful for alignment but not final registry truth.  
\`\`\`

Grounding rule:  
\`\`\`text  
Do not describe target registry shapes as current runtime implementation.  
Do not describe current Tree-owned files as final shared Structural Addressing ownership.  
Do not treat future command names as existing command surfaces.  
\`\`\`

\#\# Ownership

Structural Addressing slice / shared validator layer.

Structural Addressing owns the shared address grammar, address profiles, marker strategies, lineage rules, neutral addressed snapshot contracts, and bridge outputs that other slices may consume.

Tree, Naming, Documentation/NL, Code, Lexical, Reporting, and future platform-facing workflows may consume structural-addressing outputs through explicit contracts.

Consuming slices must not silently redefine structural-addressing rules.

\#\# Core Principle

Structural Addressing uses one shared address grammar with profile-specific rules.

The same address shape may mean different things under different profiles.

Example:

\`\`\`text  
A.A.1  
\`\`\`

In a codebase tree profile, this may mean:

\`\`\`text  
root scope → first child folder → first file  
\`\`\`

In a platform-export-compatible profile, the same shape may later mean:

\`\`\`text  
main export scope → first child export group → first exported file  
\`\`\`

In an NL/document profile, a similar shape may mean:

\`\`\`text  
document scope → first major section → first list item or content block  
\`\`\`

Therefore, structural addresses must always be interpreted through their active profile and domain context.

\#\# Structural Address Grammar

A full structural address may use this general conceptual shape:

\`\`\`text  
\<domain-prefix\>:\<semantic-or-source-namespace\>@\<address-path\>  
\`\`\`

Examples:

\`\`\`text  
T:calculogic-validator@A.B.3  
NL:tree-structural-addressing@A.2.b  
C:tree-structural-addressing@A.1.B  
\`\`\`

The domain prefix identifies the addressed structure domain.

The semantic-or-source namespace identifies the document, code file, semantic subject, or structural source being addressed.

The address path identifies the deterministic structural location inside that source.

The address path is made of ordered address segments:

\`\`\`text  
A.1.a.i  
A.A.1  
A.A.1.a.01  
\`\`\`

Address profiles define which marker styles are valid at each level.

\#\# Domain Prefixes

Initial planned domain prefixes:

\`\`\`text  
T:  codebase tree / folder-file structure  
NL: natural-language or documentation structure  
C:  code-file or internal code structure  
N:  possible future Naming-owned address surface, only if needed  
\`\`\`

Rules:

\- \`T:\` is for codebase tree snapshots.  
\- \`NL:\` is for addressed natural-language/document content.  
\- \`C:\` is for addressed code-file/internal code content.  
\- \`N:\` is reserved for possible future Naming-facing structural outputs if they become useful.  
\- Platform-exported code does not automatically use \`T:\` unless the exported artifact is being inspected as a codebase tree.  
\- Platform export may reuse structural-addressing rules without reusing a specific namespace.

\#\# Definitions

\#\#\# Structural Address

A deterministic coordinate assigned to an observed occurrence inside an ordered structure.

A structural address identifies where something is within a profile-specific structure.

It does not, by itself, define what that thing means.

\#\#\# Address Domain

The kind of structure being addressed.

Examples:

\- tree / codebase folder-file structure;  
\- NL/document structure;  
\- code-file/internal code structure;  
\- NL-to-code comparison structure.

\#\#\# Domain Prefix

Short namespace prefix used to identify an address domain, such as \`T:\`, \`NL:\`, or \`C:\`.

\#\#\# Semantic or Source Namespace

The name or source identity that scopes an address.

Examples:

\`\`\`text  
tree-structural-addressing  
validator-suite-contracts  
calculogic-validator  
character-sheet  
\`\`\`

A semantic or source namespace may come from a filename, document name, semantic name, project unit, or other stable source context.

\#\#\# Address Path

The segment chain after the namespace.

Examples:

\`\`\`text  
A.1  
A.A.1  
A.2.b.i  
A.A.1.a.01  
\`\`\`

\#\#\# Address Segment

One marker in an address path.

Examples:

\`\`\`text  
A  
1  
a  
i  
01  
\`\`\`

\#\#\# Marker Strategy

A rule for generating address segments.

Potential marker strategies:

\- upper-alpha: \`A\`, \`B\`, \`C\`  
\- lower-alpha: \`a\`, \`b\`, \`c\`  
\- arabic-number: \`1\`, \`2\`, \`3\`  
\- zero-padded-number: \`01\`, \`02\`, \`03\`  
\- upper-roman: \`I\`, \`II\`, \`III\`, \`IV\`  
\- lower-roman: \`i\`, \`ii\`, \`iii\`, \`iv\`  
\- named-segment: stable literal segment when the profile explicitly allows it  
\- legal-decimal: \`1.1\`, \`1.2\`, \`1.2.1\`  
\- typed-label: \`Figure 1\`, \`Table 1\`, or similar profile-owned typed markers

\#\#\# Address Profile

A profile-specific set of rules that defines how a domain assigns structural addresses.

An address profile defines:

\- allowed domain prefix;  
\- addressed occurrence types;  
\- valid marker strategies by level;  
\- counter reset rules;  
\- lineage separator;  
\- scope-root behavior;  
\- target behavior;  
\- declared \`snapshotOutputId\` reference.

The profile may reference a bridge output id, but the bridge output contract itself belongs to the bridge outputs registry.

\#\#\# Occurrence

An observed structural item that can receive an address.

Examples:

\- folder;  
\- file;  
\- document heading;  
\- paragraph block;  
\- list item;  
\- table;  
\- code fence;  
\- module;  
\- class;  
\- function;  
\- export;  
\- internal code block.

\#\#\# Addressed Snapshot

A neutral output containing addressed occurrences for a given scope/source/profile.

Addressed snapshots are pre-reasoning evidence.

They may be consumed by Tree, NL/document tooling, code tooling, comparison tooling, reporting, or future slices, but they do not become final validation truth by themselves.

\#\#\# Domain Adapter

A profile-specific adapter that turns a domain structure into addressable occurrences.

Examples:

\- Tree adapter: folder/file occurrences.  
\- NL adapter: document headings, sections, lists, tables, prose blocks, code fences.  
\- Code adapter: modules, classes, functions, exports, internal blocks.  
\- Comparison adapter: relationships between addressed NL and addressed code.

\#\#\# Bridge Output

A prepared structural-addressing output that another slice may consume through an explicit contract.

Example:

\`\`\`text  
Structural Addressing provides addressed tree snapshot to Tree.  
Tree consumes addressed tree snapshot but owns placement interpretation.  
\`\`\`

\#\# Intended Registry Content

\#\#\# structural-addressing-marker-strategies.registry.json

Marker strategy records own marker strategy identity, status, and definition.

Intended registry content:

\`\`\`json  
{  
  "version": "1",  
  "markerStrategies": \[  
    {  
      "markerStrategy": "upper-alpha",  
      "status": "active",  
      "definition": "Alphabetic uppercase marker sequence such as A, B, C."  
    },  
    {  
      "markerStrategy": "lower-alpha",  
      "status": "active",  
      "definition": "Alphabetic lowercase marker sequence such as a, b, c."  
    },  
    {  
      "markerStrategy": "arabic-number",  
      "status": "active",  
      "definition": "Numeric marker sequence such as 1, 2, 3."  
    },  
    {  
      "markerStrategy": "zero-padded-number",  
      "status": "active",  
      "definition": "Zero-padded numeric marker sequence such as 01, 02, 03."  
    },  
    {  
      "markerStrategy": "upper-roman",  
      "status": "active",  
      "definition": "Uppercase Roman numeral sequence such as I, II, III, IV."  
    },  
    {  
      "markerStrategy": "lower-roman",  
      "status": "active",  
      "definition": "Lowercase Roman numeral sequence such as i, ii, iii, iv."  
    },  
    {  
      "markerStrategy": "named-segment",  
      "status": "active",  
      "definition": "Stable literal segment allowed only when the active address profile treats the segment as actual addressable structure."  
    }  
  \]  
}  
\`\`\`

\#\#\# structural-addressing-profiles.registry.json

Address profile records own domain-specific address rules.

Intended registry content:

\`\`\`json  
{  
  "version": "1",  
  "profiles": \[  
    {  
      "profileId": "tree-codebase",  
      "status": "active",  
      "domainPrefix": "T",  
      "definition": "Profile for addressing codebase folder/file tree occurrences.",  
      "lineageSeparator": ".",  
      "counterReset": "per-parent",  
      "occurrenceTypes": \["folder", "file"\],  
      "levelRules": \[  
        {  
          "occurrenceType": "folder",  
          "markerStrategy": "upper-alpha"  
        },  
        {  
          "occurrenceType": "file",  
          "markerStrategy": "arabic-number"  
        }  
      \],  
      "snapshotOutputId": "addressedTreeSnapshot"  
    },  
    {  
      "profileId": "nl-document",  
      "status": "planned",  
      "domainPrefix": "NL",  
      "definition": "Profile for addressing natural-language document structure.",  
      "lineageSeparator": ".",  
      "counterReset": "per-parent",  
      "occurrenceTypes": \[  
        "document",  
        "heading",  
        "section",  
        "paragraph",  
        "list-group",  
        "list-item",  
        "table",  
        "code-fence"  
      \],  
      "snapshotOutputId": "addressedNlSnapshot"  
    },  
    {  
      "profileId": "code-file",  
      "status": "planned",  
      "domainPrefix": "C",  
      "definition": "Profile for addressing internal code-file structure.",  
      "lineageSeparator": ".",  
      "counterReset": "per-parent",  
      "occurrenceTypes": \[  
        "file",  
        "module",  
        "class",  
        "function",  
        "method",  
        "export",  
        "block"  
      \],  
      "snapshotOutputId": "addressedCodeSnapshot"  
    },  
    {  
      "profileId": "nl-code-compare",  
      "status": "planned",  
      "definition": "Profile for comparing addressed NL structures against addressed code structures.",  
      "consumesProfiles": \["nl-document", "code-file"\],  
      "snapshotOutputId": "nlCodeAddressComparison"  
    }  
  \]  
}  
\`\`\`

\#\# Intended Registry: Structural Addressing and get-tree V0  
This section narrows the intended V0 registry package for Structural Addressing and \`get-tree\`.

> **Status update (Dec 2026):** `get-tree` is implemented in the calculogic-validator repo as `npm run addressing:get-tree` (with `report:addressing:get-tree:validator` for captured reports).


The goal is not to make \`get-tree\` its own addressing authority.

Core rule:  
\`\`\`text  
get-tree is a render/inspection view over the active tree-codebase Structural Addressing profile and the addressedTreeSnapshot bridge output.  
\`\`\`

\#\#\# V0 Registry Package  
The intended V0 registry package is:  
\`\`\`text  
structural-addressing-marker-strategies.registry.json  
structural-addressing-profiles.registry.json  
structural-addressing-bridge-outputs.registry.json  
structural-addressing-render-views.registry.json  
\`\`\`

These registries separate reusable marker identity, profile-owned address rules, machine-readable bridge outputs, and human-readable render views.

\#\#\# Registry Responsibility Split  
\`\`\`text  
marker strategies registry \= how marker segments are generated  
profiles registry \= how a domain/profile assigns deterministic addresses  
bridge outputs registry \= what machine-readable addressed evidence is produced and consumed  
render views registry \= how addressed evidence may be presented for inspection  
\`\`\`

This split prevents CLI, rendering, Tree adapter code, or Tree advisor code from becoming the hidden source of address rules.

\#\#\# Registry Authority Map  
Use these authority boundaries when reading or implementing the intended registry package:  
\`\`\`text  
structural-addressing-marker-strategies.registry.json  
\= owns marker strategy identities and definitions.

structural-addressing-profiles.registry.json  
\= owns profile rules, domain prefix, occurrence types, marker strategy selection, counter reset, lineage separator, and snapshotOutputId reference.

structural-addressing-bridge-outputs.registry.json  
\= owns the named machine-readable output contract, minimum snapshot fields, minimum occurrence fields, producer, primary consumer, and profileId reference.

structural-addressing-render-views.registry.json  
\= owns human-readable inspection/render settings such as get-tree format and presentation options.

relationships records  
\= reference bridgeOutputIds to describe producer/consumer relationships; they do not define the bridge output contract itself.  
\`\`\`

Field naming rule:  
\`\`\`text  
Use profileId for registry record identity and cross-registry references.  
Use bridgeOutputId for named machine-readable outputs.  
Use renderViewId for named inspection/render views.  
Use snapshotOutputId inside profile records only as the profile's declared output id reference.  
\`\`\`

\#\#\# structural-addressing-bridge-outputs.registry.json  
Bridge output records describe named machine-readable outputs prepared by Structural Addressing for consuming slices or tools.

Intended V0 registry content:  
\`\`\`json  
{  
  "version": "1",  
  "bridgeOutputs": \[  
    {  
      "bridgeOutputId": "addressedTreeSnapshot",  
      "status": "active",  
      "producer": "structural-addressing",  
      "primaryConsumer": "tree",  
      "profileId": "tree-codebase",  
      "domainPrefix": "T",  
      "definition": "Machine-readable addressed folder/file occurrence evidence prepared from the tree-codebase profile.",  
      "minimumSnapshotFields": \[  
        "snapshotOutputId",  
        "profileId",  
        "domainPrefix",  
        "sourceNamespace",  
        "scope",  
        "target",  
        "scopeRoots",  
        "occurrenceRecords"  
      \],  
      "minimumOccurrenceFields": \[  
        "address",  
        "addressPath",  
        "displayMarker",  
        "occurrenceType",  
        "name",  
        "path",  
        "parentAddressPath",  
        "depth",  
        "orderIndex"  
      \]  
    }  
  \]  
}  
\`\`\`

Bridge output records answer:  
\`\`\`text  
What addressed evidence is produced?  
Which profileId produced it?  
Which domain prefix does it use?  
Which consumer may consume it first?  
What minimum fields must exist for the output to be recognizable?  
\`\`\`

Bridge output records do not decide:  
\`\`\`text  
Tree placement findings  
Tree advisor severity  
semantic-home classification  
structural-home interpretation  
whole-placement confidence  
final diagnostics  
\`\`\`

\#\#\# structural-addressing-render-views.registry.json  
Render view records describe human-facing inspection views over existing addressed evidence.

Intended V0 registry content:  
\`\`\`json  
{  
  "version": "1",  
  "renderViews": \[  
    {  
      "renderViewId": "get-tree",  
      "status": "active-target",  
      "inputBridgeOutputId": "addressedTreeSnapshot",  
      "profileId": "tree-codebase",  
      "defaultFormat": "text",  
      "supportedFormats": \["text", "json", "both"\],  
      "definition": "Human-readable inspection view over tree-codebase addressed folder/file evidence.",  
      "presentationOptions": {  
        "showDisplayMarkers": true,  
        "showBranchGlyphs": true,  
        "showDepthIndentation": true,  
        "showScopeRoot": true,  
        "sortSource": "deterministicOccurrenceOrder"  
      }  
    }  
  \]  
}  
\`\`\`

Render view records answer:  
\`\`\`text  
Which bridge output is rendered?  
Which profileId does the view belong to?  
Which formats are allowed?  
Which presentation details are part of the view?  
\`\`\`

Render view records do not answer:  
\`\`\`text  
How addresses are assigned  
What folders mean  
Whether a file is placed correctly  
What semantic family a filename belongs to  
What Tree should report as a finding  
\`\`\`

\#\#\# get-tree Authority Boundary  
\`get-tree\` is not a separate addressing source.

\`get-tree\` may present:  
\`\`\`text  
addressed folder/file occurrences  
scope root markers  
branch glyphs  
indentation  
display markers  
paths  
optional neutral comments  
\`\`\`

\`get-tree\` must not own:  
\`\`\`text  
address grammar  
marker strategy identity  
tree-codebase profile rules  
Tree placement reasoning  
Tree advisor findings  
Naming semantic-family interpretation  
semantic-home classification  
structural-home interpretation  
final report severity  
\`\`\`

\#\#\# V0 Non-Goals  
V0 does not implement full NL structural addressing.  
V0 does not implement code-internal structural addressing.  
V0 does not implement NL-to-code comparison.  
V0 does not make Tree placement findings.  
V0 does not classify semantic homes.  
V0 does not derive Naming semantic families.  
V0 does not require the full future registry loader to exist before behavior can be aligned.  
V0 does not treat current Tree runtime file names as final Structural Addressing registry truth.

\#\#\# Implementation-Planning Guardrail  
The intended registries may be written before the full runtime registry loader exists.

V0 implementation may temporarily centralize the \`tree-codebase\`, \`addressedTreeSnapshot\`, and \`get-tree\` shapes in code, but the code should remain registry-compatible and should not scatter those assumptions across unrelated command, rendering, adapter, or advisor logic.

\#\# Target Command Implementation: get-tree V0  
This section defines the target command implementation for V0 \`get-tree\` before code is changed.

Authority status:  
\`\`\`text  
Target implementation \= intended command/runtime shape to implement next.  
Target command implementation \= intended CLI/npm/script/report-capture behavior for that target.  
Current runtime \= existing Tree occurrence/address snapshot files and validation scripts already in the codebase.  
\`\`\`

Grounding rule:  
\`\`\`text  
Do not describe the target command implementation as already implemented.  
Do not describe get-tree as a validation command.  
Do not route get-tree through Tree advisor findings or Naming semantic-family derivation.  
\`\`\`

\#\#\# Command Namespace Rule  
\`addressing:\*\` commands prepare, inspect, or render addressed evidence.

\`validate:addressing\*\` commands evaluate addressed evidence against declared contracts, profile rules, comparison rules, expected alignment rules, or validation policy.

Rule:  
\`\`\`text  
get-\* commands prepare or render addressed evidence.  
validate:\* commands evaluate addressed evidence against rules.  
\`\`\`

\#\#\# Canonical V0 get-tree Commands  
Canonical V0 inspection command:  
\`\`\`bash  
npm run addressing:get-tree \-- \--scope=validator  
\`\`\`

Canonical V0 captured inspection command:  
\`\`\`bash  
npm run report:addressing:get-tree:validator  
\`\`\`

\`get-tree\` is not named \`validate:addressing\` because V0 \`get-tree\` is an inspection/render command, not a validation command.

\#\#\# NPM Argument Forwarding Rule  
Commands that accept validator/addressing flags must use npm's argument-forwarding separator.

Correct:  
\`\`\`bash  
npm run addressing:get-tree \-- \--scope=validator  
\`\`\`

Incorrect:  
\`\`\`bash  
npm run addressing:get-tree \--scope=validator  
\`\`\`

This should follow the existing validator command convention that script flags are passed after the extra \`--\`.

\#\#\# Target Package Script Shape  
Root package target scripts should follow the existing npm command style.

Target direct script:  
\`\`\`json  
{  
  "addressing:get-tree": "node \--experimental-strip-types calculogic-validator/scripts/addressing-get-tree.host.mjs"  
}  
\`\`\`

Target captured report script:  
\`\`\`json  
{  
  "report:addressing:get-tree:validator": "calculogic-report-capture \--json \--dir ./.reports \--keep 20 \--prefix addressing-get-tree-validator \-- node \--experimental-strip-types calculogic-validator/scripts/addressing-get-tree.host.mjs \--scope=validator"  
}  
\`\`\`

Optional future captured inspection scopes may mirror the existing report pattern:  
\`\`\`text  
report:addressing:get-tree:repo  
report:addressing:get-tree:app  
report:addressing:get-tree:docs  
report:addressing:get-tree:validator  
report:addressing:get-tree:system  
\`\`\`

\#\#\# get-tree V0 Concrete Address Decisions  
V0 \`get-tree\` should use these concrete decisions unless implementation review finds an existing runtime contract that requires a different documented choice.

\`\`\`text  
The scope root is addressable.  
The scope root receives a folder display marker.  
Child address paths include the scope root address segment.  
Counters reset per parent and per occurrence type.  
Folder counters use the active folder marker strategy.  
File counters use the active file marker strategy.  
renderedTree and addressedTreeSnapshot are produced from the same occurrenceRecords.  
\`\`\`

Preferred V0 address model:  
\`\`\`text  
scope root \= A  
LICENSE \= A.1  
doc \= A.A  
doc/ConventionRoutines \= A.A.A  
\`\`\`

Avoid this model unless explicitly chosen later:  
\`\`\`text  
scope root is namespace only  
LICENSE \= 1  
doc \= A  
doc/ConventionRoutines \= A.A  
\`\`\`

Reason:  
\`\`\`text  
Making the scope root addressable preserves root occurrence evidence and makes multi-root snapshots easier to reason about deterministically.  
\`\`\`

\#\#\# get-tree V0 Output Contract  
V0 \`get-tree\` should produce two related outputs:  
\`\`\`text  
renderedTree  
addressedTreeSnapshot  
\`\`\`

Minimum \`addressedTreeSnapshot\` fields:  
\`\`\`text  
snapshotOutputId  
profileId  
domainPrefix  
sourceNamespace  
scope  
target  
scopeRoots  
occurrenceRecords  
\`\`\`

Minimum occurrence fields:  
\`\`\`text  
address  
addressPath  
displayMarker  
occurrenceType  
name  
path  
parentAddressPath  
depth  
orderIndex  
\`\`\`

Output rule:  
\`\`\`text  
renderedTree and addressedTreeSnapshot must be derived from the same occurrenceRecords.  
There should not be a separate text-only walker that can drift from the machine-readable snapshot.  
\`\`\`

\#\#\# get-tree V0 Command Boundaries  
\`get-tree\` may:  
\`\`\`text  
use scope resolution  
use target resolution  
use inclusion/exclusion behavior  
render text/json/both  
prepare addressed occurrence evidence  
produce addressedTreeSnapshot  
produce renderedTree  
\`\`\`

\`get-tree\` must not:  
\`\`\`text  
run Tree advisor  
run Naming validation  
rederive Naming semantic-family interpretation  
produce Tree placement findings  
classify semantic homes  
interpret structural homes  
produce validation severity  
claim placement correctness  
behave as validate:addressing  
\`\`\`

\#\#\# Target and Empty Selection Behavior  
Target behavior should be explicit in the implementation task and tests.

Preferred V0 behavior:  
\`\`\`text  
missing target \= usage/error result with nonzero exit  
target exists but no selected in-scope paths \= valid empty addressedTreeSnapshot with metadata  
target outside selected scope \= deterministic empty addressedTreeSnapshot with metadata explaining no selected paths  
file target \= addressed file occurrence when selected and in scope  
folder target \= addressed folder occurrence plus selected descendants when selected and in scope  
\`\`\`

If current suite-core target behavior already has a stricter established rule, the implementation task should preserve that current rule and document the reason.

\#\#\# Target Implementation Placement  
Preferred V0 implementation shape:  
\`\`\`text  
Structural Addressing owns profile-shaped constants, registry-shaped config, or future registry loading.  
Current Tree occurrence/address snapshot files remain implementation anchors.  
get-tree uses the Structural Addressing target shape.  
Tree advisor remains separate.  
\`\`\`

Avoid making \`get-tree\` a Tree advisor subcommand.

Avoid scattering \`tree-codebase\`, \`addressedTreeSnapshot\`, marker strategy choices, counter reset behavior, format choices, or report prefix assumptions across unrelated files.

\#\#\# Future Validation Command Namespace  
Future commands may use \`validate:\*\` when they produce findings, severities, invalid states, validation reports, or validation-style exit behavior.

Possible future validation commands:  
\`\`\`bash  
npm run validate:addressing \-- \--scope=validator  
npm run validate:addressing:nl \-- \--scope=validator  
npm run validate:addressing:code \-- \--scope=validator  
npm run validate:addressing:nl-code \-- \--scope=validator  
\`\`\`

Intended meanings:  
\`\`\`text  
validate:addressing \= validate structural-addressing contracts generally  
validate:addressing:nl \= validate NL/document addressing shape, determinism, required fields, and profile compatibility  
validate:addressing:code \= validate code-file addressing shape, determinism, required fields, and profile compatibility  
validate:addressing:nl-code \= validate NL-to-code alignment/comparison rules  
\`\`\`

Captured future validation reports should follow the existing report namespace pattern:  
\`\`\`bash  
npm run report:addressing:validator  
npm run report:addressing:nl:validator  
npm run report:addressing:code:validator  
npm run report:addressing:nl-code:validator  
\`\`\`

Keep \`get-tree\` separate from those validation commands:  
\`\`\`bash  
npm run report:addressing:get-tree:validator  
\`\`\`

\#\#\# Future Inspection Command Namespace  
Future inspection/evidence-preparation commands should remain under \`addressing:\*\` unless they become validation passes.

Possible future inspection commands:  
\`\`\`bash  
npm run addressing:get-tree \-- \--scope=validator  
npm run addressing:get-nl \-- \--scope=validator  
npm run addressing:get-code \-- \--scope=validator  
npm run addressing:compare-nl-code \-- \--scope=validator  
\`\`\`

Intended meanings:  
\`\`\`text  
addressing:get-tree \= render/inspect addressed codebase tree evidence  
addressing:get-nl \= render/inspect addressed NL/document structure  
addressing:get-code \= render/inspect addressed code-file structure  
addressing:compare-nl-code \= prepare comparison evidence between addressed NL and addressed code  
\`\`\`

If a future command evaluates correctness instead of preparing evidence, move it to the \`validate:addressing\*\` namespace.

\#\# Target Implementation Details: Addressing Slice V0  
This section records the implementation details that should be settled before coding the V0 Structural Addressing / \`get-tree\` slice.

\#\#\# Non-Validation CLI Path  
\`get-tree\` should share command conventions with validator scripts, but it should not become a validator runner command.

Target rule:  
\`\`\`text  
Reuse repo root resolution, scope validation, target parsing, npm argument-forwarding guard, usage-line behavior, stdout output, exit behavior, and report-capture compatibility.

Do not route get-tree through runValidatorRunnerCli, runValidatorRunner, Tree advisor, Naming validator, validator findings, validator severity, or validator report exit policy.  
\`\`\`

Implementation may introduce a small non-validation CLI helper such as:  
\`\`\`text  
addressing-cli-runner.logic.mjs  
\`\`\`

or a suite-core inspection-command helper if reuse pressure justifies it.

The helper should exist to share CLI convention, not to turn addressing inspection commands into validator runs.

\#\#\# Supported V0 Flags  
Supported V0 \`get-tree\` flags:  
\`\`\`text  
\--scope=\<scope\>  
\--target=\<path\> repeatable  
\--format=text\|json\|both  
\--help  
\`\`\`

\`--target\` should support both existing target argument forms:  
\`\`\`text  
\--target path  
\--target=path  
\`\`\`

Target paths should reuse the existing repeatable target parsing and path normalization behavior rather than defining a new parser.

Unsupported or deferred for V0:  
\`\`\`text  
\--strict  
\--validators  
\--config unless a specific implementation need appears  
\`\`\`

Reason:  
\`\`\`text  
\--strict, \--validators, and validator config behavior belong naturally to validation runner commands.  
get-tree is an inspection/evidence-preparation command for V0.  
\`\`\`

\#\#\# Format Behavior  
V0 \`--format\` behavior should be deterministic:  
\`\`\`text  
\--format=text \= human-readable renderedTree on stdout  
\--format=json \= machine-readable JSON on stdout  
\--format=both \= stable combined output containing renderedTree and addressedTreeSnapshot  
\`\`\`

Preferred \`both\` behavior:  
\`\`\`text  
Emit one JSON envelope containing renderedTree and addressedTreeSnapshot, rather than mixing prose and JSON in a way that is hard to capture or parse.  
\`\`\`

Default format:  
\`\`\`text  
text  
\`\`\`

Invalid format values should produce a usage/error result with nonzero exit.

\#\#\# NPM Forwarding Guard Support  
Because \`get-tree\` accepts \`--format\`, the npm argument-forwarding guard should recognize \`format\` as a supported flag for this command.

The guard should catch the same class of mistake as existing validator scripts:  
\`\`\`bash  
npm run addressing:get-tree \--format=json  
\`\`\`

and guide the user toward:  
\`\`\`bash  
npm run addressing:get-tree \-- \--format=json  
\`\`\`

V0 implementation should update or extend guard support so command-specific flags beyond \`scope\`, \`target\`, \`config\`, \`strict\`, and \`validators\` can be detected without broadening unrelated validator command behavior.

\#\#\# Root Script vs Package Binary  
V0 should start as root npm scripts, not a package-level binary, unless implementation review finds a clear immediate need for external package-style invocation.

Target root scripts:  
\`\`\`text  
addressing:get-tree  
report:addressing:get-tree:validator  
\`\`\`

Deferred possible binary:  
\`\`\`text  
calculogic-get-tree  
\`\`\`

Do not add a package bin in V0 just to mirror validator binaries.

\#\#\# Report Capture Compatibility  
\`get-tree\` does not need to produce a validator-style report in order to be captured.

The report-capture wrapper can capture any stdout/stderr output from the wrapped command.

Target capture rule:  
\`\`\`text  
The captured get-tree report is a captured inspection artifact, not a validator findings report.  
\`\`\`

Report prefix convention:  
\`\`\`text  
addressing-get-tree-validator  
\`\`\`

\#\#\# Preferred File Layout  
Preferred V0 structural-addressing file layout:  
\`\`\`text  
calculogic-validator/structural-addressing/  
  src/  
    structural-addressing-profile.constants.mjs  
    structural-addressing-marker-strategies.logic.mjs  
    structural-addressing-tree-codebase.logic.mjs  
    structural-addressing-render-tree.logic.mjs  
  test/  
\`\`\`

Root npm entry script:  
\`\`\`text  
calculogic-validator/scripts/addressing-get-tree.host.mjs  
\`\`\`

The root script may delegate into the Structural Addressing slice.

This keeps repo-root npm workflow conventions aligned with current validator scripts while keeping the addressing implementation out of Tree advisor ownership.

\#\#\# Implementation Reuse Rules  
Reuse these existing behaviors where applicable:  
\`\`\`text  
repository root resolution  
scope profile validation  
repeatable target parsing  
target path normalization  
npm argument-forwarding guard style  
usage/error output style  
report-capture wrapper convention  
\`\`\`

Do not reimplement these behaviors independently unless the existing helper is validator-runner-specific and would incorrectly route get-tree into validation semantics.

\#\#\# Required V0 Test Coverage  
The implementation task should include tests for:  
\`\`\`text  
valid \--scope  
invalid \--scope  
repeatable \--target  
missing \--target value  
\--format=text  
\--format=json  
\--format=both  
invalid \--format  
npm forwarding guard for \--scope  
npm forwarding guard for \--target  
npm forwarding guard for \--format  
scope root is addressable  
child paths include scope root segment  
counters reset per parent and per occurrence type  
renderedTree and addressedTreeSnapshot use the same occurrenceRecords  
get-tree does not invoke Tree advisor  
get-tree does not invoke Naming validation  
missing target behavior  
target exists but no selected in-scope paths behavior  
target outside selected scope behavior  
file target behavior  
folder target behavior  
\`\`\`

Testing rule:  
\`\`\`text  
Tests should prove get-tree is deterministic inspection/evidence preparation, not validation.  
\`\`\`

\#\#\# Implementation Anti-Drift Rule  
The main implementation risk is accidentally making get-tree either:  
\`\`\`text  
1\. a Tree advisor subcommand, or  
2\. a validator runner command with validation report semantics, or  
3\. a separate tree walker that drifts from addressedTreeSnapshot evidence.  
\`\`\`

Guardrail:  
\`\`\`text  
get-tree needs a non-validation CLI path that shares conventions with validator commands without becoming a validator command.  
\`\`\`

\#\# Address Profile Rules

\#\#\# Tree-Codebase Profile

Tree-codebase addressing is the simplest initial profile.

It addresses codebase folder/file occurrences.

Baseline rule:

\`\`\`text  
folder \= upper-alpha marker  
file \= arabic-number marker  
counter reset \= per parent  
lineage separator \= .  
\`\`\`

Example:

\`\`\`text  
T:calculogic-validator@A.A.1  
\`\`\`

Possible interpretation:

\`\`\`text  
codebase tree scope → first folder → first file  
\`\`\`

This is structural evidence only. Tree still owns folder-kind interpretation, structural-home interpretation, semantic-home interpretation, placement evidence, and whole-placement confidence.

\#\#\# NL-Document Profile

NL-document addressing addresses internal natural-language/document structure.

It may address:

\- document root;  
\- headings;  
\- numbered sections;  
\- paragraphs;  
\- list groups;  
\- list items;  
\- tables;  
\- figures;  
\- code fences.

NL-document addressing may use additional marker strategies beyond the tree-codebase profile.

Examples of document/list marker systems:

\`\`\`text  
A, B, C  
a, b, c  
1, 2, 3  
01, 02, 03  
I, II, III, IV  
i, ii, iii, iv  
1.1, 1.2, 1.2.1  
(a), (b), (c)  
(i), (ii), (iii)  
Figure 1  
Table 1  
Appendix A  
\`\`\`

NL-document addressing should preserve deterministic order and nesting without claiming that matching address shape means semantic correctness.

\#\#\# Code-File Profile

Code-file addressing addresses internal structure inside a code file.

It may address:

\- module root;  
\- imports;  
\- exports;  
\- classes;  
\- functions;  
\- methods;  
\- object sections;  
\- internal blocks;  
\- generated sections.

Code-file addressing may require language-specific or language-light adapters later.

V0 may remain language-light if full code parsing is not yet justified.

\#\#\# NL-to-Code Comparison Profile

NL-to-code comparison consumes addressed NL snapshots and addressed code snapshots.

It prepares comparison evidence between natural-language instructions/specifications and code implementation structure.

It may compare by:

\- shared semantic or source namespace;  
\- matching document/code subject;  
\- role lane when available from filenames;  
\- structural address;  
\- explicit comparison rules;  
\- future bridge metadata if implemented.

NL-to-code comparison evidence does not prove implementation correctness by itself.

It should be treated as prepared comparison evidence for later diagnostics, reports, or developer review.

\#\# Role Handling Rule

Roles may participate in platform export planning, exported filename generation, expected file ordering, Naming validation, and NL-to-code comparison.

Roles should not become structural-address path segments unless the active address profile explicitly treats the role as an actual addressable structural container.

Normal case:

\`\`\`text  
address \= A.2  
filename \= character-sheet.logic.mjs  
dominant role \= logic  
\`\`\`

Avoid overloading the address path:

\`\`\`text  
A.logic.2  
\`\`\`

unless \`logic\` is literally a structural container in the addressed artifact.

Rule:

\`\`\`text  
Address identifies position.  
Filename and Naming metadata identify semantic name and dominant role.  
Tree/Naming/Reporting interpretation decides what that position means.  
\`\`\`

\#\# Platform Export Compatibility Guardrail

The validator should remain compatible with future platform-exported code without depending on platform engine internals.

If a future platform engine exports code, that export should normalize platform-side structure into validator-compatible codebase artifacts such as:

\- canonical filenames;  
\- dominant role suffixes;  
\- expected folder/file layout;  
\- validator-supported structural-address profiles;  
\- ordinary scope and target behavior.

The validator should not require platform IR, engine runtime state, or platform-only export data in order to validate exported code.

The purpose of this guardrail is to avoid designing validator structural-addressing rules that would later reject, misread, or conflict with intentionally generated platform code.

The reverse direction, where future platform tooling may import existing code into a platform interface, is only a deferred compatibility consideration. It is not part of the current validator planning target.

\#\# Relationships

Structural Addressing may provide outputs to other slices.

Intended registry content:

\`\`\`json  
{  
  "version": "1",  
  "relationships": \[  
    {  
      "sourceType": "slice",  
      "sourceId": "structural-addressing",  
      "relation": "provides-output-to",  
      "targetType": "slice",  
      "targetId": "tree",  
      "bridgeOutputIds": \["addressedTreeSnapshot"\]  
    },  
    {  
      "sourceType": "slice",  
      "sourceId": "tree",  
      "relation": "consumes-output-from",  
      "targetType": "slice",  
      "targetId": "structural-addressing",  
      "bridgeOutputIds": \["addressedTreeSnapshot"\]  
    }  
  \]  
}  
\`\`\`

Future bridge relationships may include:

\`\`\`text  
structural-addressing → nl-document  
structural-addressing → code-file  
structural-addressing → nl-code-compare  
structural-addressing → reporting  
\`\`\`

\#\# Perspective Views  
Structural Addressing perspective views may include:  
\- address profiles by domain prefix;  
\- marker strategies by profile;  
\- occurrence types by profile;  
\- bridge outputs by consuming slice;  
\- render views by input bridge output;  
\- addressed snapshots by source namespace;  
\- structural-address evidence by target/scope;  
\- NL/code comparison pairs by semantic namespace;  
\- profile compatibility notes;  
\- generated address trace views.

Generated structural-addressing views must remain traceable to their profile registry, source adapter, observed evidence, bridge output contract, and any relationship record that declares producer/consumer linkage.

\#\# Current vs Target Name Alignment  
Current runtime names and target registry names are related, but they are not the same authority status.

Current runtime:  
\`\`\`text  
tree-occurrence-snapshot.logic.mjs prepares current Tree occurrence evidence.  
tree-structural-address-snapshot.logic.mjs prepares the current structuralAddressSnapshot-style Tree evidence envelope.  
Current structural-address evidence envelope shape: { scope, scopeRoots, occurrenceRecords }.  
\`\`\`

Target registry shape:  
\`\`\`text  
structural-addressing-profiles.registry.json defines the intended tree-codebase profile.  
structural-addressing-bridge-outputs.registry.json may define addressedTreeSnapshot as the target bridge output id for that profile.  
structural-addressing-render-views.registry.json may define get-tree as a render/inspection view over addressedTreeSnapshot.  
\`\`\`

Planned runtime:  
\`\`\`text  
A future Structural Addressing runtime may load tree-codebase as an active profile, prepare addressedTreeSnapshot as a named bridge output, and expose get-tree or related inspection commands.  
\`\`\`

Anti-drift rule:  
\`\`\`text  
Current runtime evidence supports the direction.  
It does not prove that tree-codebase, addressedTreeSnapshot, or get-tree currently exist as runtime surfaces.  
\`\`\`

\#\# Runtime Normalization

Runtime Structural Addressing may normalize registry-backed profiles into lookup-ready maps.

Possible normalized views:

\- domain prefix to profile;  
\- profile to marker strategy by level;  
\- profile to occurrence type policy;  
\- profile to snapshot output id;  
\- profileId to snapshotOutputId;  
\- bridgeOutputId to bridge output contract;  
\- renderViewId to inputBridgeOutputId;  
\- source namespace to addressed snapshot;  
\- addressed snapshot to consuming slice.

Runtime normalization does not create new addressing meaning by itself.

Registry profiles define the address policy. Adapters produce observed addressed evidence. Consuming slices interpret that evidence under their own ownership rules.

\#\# Current Runtime Alignment

Current runtime implementation already contains the first Tree-owned structural-addressing path.

Current behavior:

\`\`\`text  
suite-core target/scope resolution  
↓  
Tree occurrence snapshot  
↓  
Tree structural-address snapshot  
↓  
Tree advisor internal handoff  
\`\`\`

The current Tree occurrence snapshot produces folder/file occurrence records, scope roots, lineage segments, marker segments, and occurrence markers.

The current Tree structural-address snapshot wraps or reuses that occurrence evidence into a neutral envelope:

\`\`\`js  
{  
  scope,  
  scopeRoots,  
  occurrenceRecords  
}  
\`\`\`

Current implementation is Tree-first, but the living model should not treat all structural addressing as Tree-owned. Tree is the first concrete consumer/adapter of the broader Structural Addressing slice/layer.

\#\# Active V0 Target: Tree-Codebase Address Preparation  
This is the first active target shape for Structural Addressing planning, not a current standalone runtime surface.

It exists to prepare deterministic addressed tree evidence for a selected validator scope or target.

This target supports two related outputs:  
\- a human-readable \`get-tree\` rendered tree view;  
\- a machine-readable \`addressedTreeSnapshot\` bridge output that Tree may consume.

\`get-tree\` should be understood as an inspection/addressing view over prepared tree evidence. It is not a Tree validation command by itself.

\#\#\# Registry-Backed Inputs  
V0 tree-codebase address preparation should use the registry model already defined in this section.

Relevant intended registry inputs:  
\`\`\`text  
structural-addressing-profiles.registry.json  
structural-addressing-marker-strategies.registry.json  
structural-addressing-bridge-outputs.registry.json  
relationships records that reference bridgeOutputIds  
suite-core scope and target resolution  
validator inclusion/exclusion behavior  
\`\`\`

The intended V0 profile shape is \`tree-codebase\`.

The profile supplies:  
\`\`\`text  
domainPrefix \= T  
occurrenceTypes \= folder, file  
folder marker strategy \= upper-alpha  
file marker strategy \= arabic-number  
lineageSeparator \= .  
counterReset \= per-parent  
snapshotOutputId \= addressedTreeSnapshot  
status \= active  
\`\`\`

The purpose of using registry-backed profile data is to avoid scattering these addressing assumptions through CLI, rendering, adapter, or Tree advisor code.

\#\#\# Rendered Tree View  
The rendered tree view is the human-readable inspection artifact.

It should look like an addressed tree/listing view, where folder and file markers come from the active \`tree-codebase\` profile.

Example shape:  
\`\`\`text  
A: calculogic-validator/  
1├─ LICENSE  
2├─ README.md  
3├─ package.json  
A├─ doc/  
│  A├─ ConventionRoutines/  
│  B├─ ValidatorSpecs/  
│  C└─ Indexes/  
B├─ bin/  
│  1├─ calculogic-validate.mjs  
│  2├─ calculogic-validate-naming.mjs  
│  3└─ calculogic-validator-health.mjs  
\`\`\`

Branch glyphs, indentation, spacing, and optional comments are rendered presentation details.  
They should be derivable from the same occurrence evidence used to prepare the addressed snapshot.

Rendered comments may explain known folder purpose, but they should not become placement findings or policy truth by themselves.

\#\#\# addressedTreeSnapshot Bridge Output  
The \`addressedTreeSnapshot\` is the machine-readable companion output.

It should preserve enough neutral evidence to:  
\- reconstruct the rendered tree view;  
\- trace each occurrence back to a repository path;  
\- preserve deterministic ordering;  
\- preserve parent/child containment;  
\- let Tree reason over placement later without re-owning address assignment.

Minimum snapshot evidence should include:  
\`\`\`text  
snapshotOutputId  
profile  
domainPrefix  
sourceNamespace  
scope  
target  
scopeRoots  
occurrenceRecords  
\`\`\`

Minimum occurrence evidence should include:  
\`\`\`text  
address  
addressPath  
displayMarker  
occurrenceType  
name  
path  
parentAddressPath  
depth  
orderIndex  
\`\`\`

The exact serialized shape can be finalized during implementation, but the ownership boundary should remain stable: Structural Addressing prepares addressed occurrence evidence; Tree interprets that evidence.

\#\#\# Relationship to Tree  
Target relationship shape:  
Structural Addressing provides \`addressedTreeSnapshot\`.  
Tree consumes \`addressedTreeSnapshot\`.

Current runtime note:  
Tree currently consumes Tree-prepared occurrence and structural-address evidence through the existing Tree runtime path. The target \`addressedTreeSnapshot\` name is not yet the current runtime object/export name.

Structural Addressing may state:  
\`\`\`text  
this occurrence has this deterministic address  
this occurrence has this parent  
this occurrence has this depth  
this occurrence appears in this deterministic order  
\`\`\`

Tree owns:  
\`\`\`text  
folder-kind interpretation  
structural-home interpretation  
semantic-home interpretation  
placement evidence  
whole-placement confidence  
Tree advisor findings  
final Tree diagnostics  
\`\`\`

\#\#\# Current Runtime Alignment  
The current runtime already has pieces of this flow.

Current implementation anchors:  
\`\`\`text  
calculogic-validator/tree/src/tree-occurrence-snapshot.logic.mjs  
calculogic-validator/tree/src/tree-structural-address-snapshot.logic.mjs  
calculogic-validator/tree/src/tree-structure-advisor.logic.mjs  
calculogic-validator/tree/src/tree-structure-advisor.wiring.mjs  
\`\`\`

The living target is not to invent an unrelated \`get-tree\` system.  
The living target is to align the current occurrence/snapshot path with the intended registry-backed tree-codebase address preparation model.

\#\# Current Tree Runtime File Awareness / Transitional Inventory

The current repo already contains Tree-owned runtime files and registry files that partially express the first tree-codebase addressing path.

These files should be treated as current implementation anchors and migration inventory, not as final registry truth.

Current Tree runtime awareness should include:

\`\`\`text  
calculogic-validator/tree/src/tree-occurrence-snapshot.logic.mjs  
\`\`\`

Current producer of folder/file occurrence records, scope roots, lineage segments, marker segments, and occurrence markers.

Future alignment target: Structural Addressing tree-domain adapter input, addressed occurrence input, or prepared tree occurrence evidence.

\`\`\`text  
calculogic-validator/tree/src/tree-structural-address-snapshot.logic.mjs  
\`\`\`

Current wrapper or adapter that prepares Tree structural-address evidence from occurrence evidence.

Future alignment target: addressedTreeSnapshot output from the Structural Addressing profile/adapter layer.

\`\`\`text  
calculogic-validator/tree/src/registries/tree-known-roots-registry.logic.mjs  
calculogic-validator/tree/src/registries/\_builtin/tree-known-roots.registry.json  
\`\`\`

Current top-root recognition and normalization inputs.

Future alignment target: reconcile with structural-homes.registry.json, surface-structural-home-perspective.registry.json, folder-kind policy, semantic-home policy, and Tree-owned structural-home signal policy.

Caution: known roots should not become the final canonical structural-home model by default. They should be inventoried as current runtime evidence and migration input.

The current builtin known-roots registry includes both structural roots and custom semantic roots. That makes it useful for current target/scope behavior, but it also means the future model should distinguish structural-home registry truth from semantic-root or semantic-home recognition.

\`\`\`text  
calculogic-validator/tree/src/tree-structure-advisor.logic.mjs  
calculogic-validator/tree/src/tree-structure-advisor.wiring.mjs  
\`\`\`

Current consumer path for Tree structural evidence and advisor behavior.

Future alignment target: Tree remains the owner of folder-kind interpretation, structural-home interpretation, semantic-home interpretation, placement evidence, whole-placement confidence, and final advisor findings.

Relevant focused tests and source-awareness checks include:

\`\`\`text  
calculogic-validator/tree/test/tree-occurrence-snapshot.test.mjs  
calculogic-validator/tree/test/tree-structural-address-snapshot.logic.test.mjs  
calculogic-validator/tree/test/tree-known-roots-registry.test.mjs  
calculogic-validator/tree/test/tree-structure-advisor.test.mjs  
\`\`\`

Implementation tasks that touch Structural Addressing → Tree handoff should inspect these files before changing registry shape, adapter ownership, Tree advisor evidence, or known-root migration behavior.

Rule:

\`\`\`text  
Current Tree files may prove current behavior.  
They do not automatically define target registry truth.  
The living document should use them to plan migration, extraction, registry coverage, and runtime alignment.  
\`\`\`

\#\# Prose That Should Become Registry Data

Base registry data represented above:  
\- structural-addressing marker strategies are represented in \`structural-addressing-marker-strategies.registry.json\`.  
\- structural-addressing profiles are represented in \`structural-addressing-profiles.registry.json\`.  
\- domain prefixes, occurrence type policy, counter reset policy, lineage separator policy, snapshot output ids, and planned profile statuses are represented as fields inside \`structural-addressing-profiles.registry.json\`.  
\- bridge output contracts are represented in \`structural-addressing-bridge-outputs.registry.json\`.  
\- relationship records may reference \`bridgeOutputId\` values to express producer/consumer relationships.  
\- render view records are represented in \`structural-addressing-render-views.registry.json\`.

Remaining registry-hardening notes:  
\- profile compatibility notes may stay as perspective/reporting metadata until they need a dedicated profile field or registry.  
\- separate registries for domain prefixes, occurrence types, reset policies, or separators should only be extracted if reuse or validation pressure makes profile fields insufficient.  
\- additional bridge-output subregistries should only be extracted if \`structural-addressing-bridge-outputs.registry.json\` becomes too broad.

\#\# Prose That Should Become Code

\- load structural-addressing profiles  
\- validate marker strategies  
\- validate profile occurrence types  
\- normalize profiles into runtime lookup maps  
\- prepare addressed tree snapshot  
\- prepare addressed NL/document snapshot  
\- prepare addressed code-file snapshot  
\- compare addressed NL and addressed code snapshots  
\- validate that bridge outputs match declared contracts  
\- prevent consuming slices from redefining structural-addressing rules  
\- preserve typed target descriptors for address preparation  
\- ensure occurrence snapshot and structural-address snapshot metadata stay consistent  
\- support deterministic empty targeted runs when target exists but produces no selected in-scope paths

\#\# Prose That Should Stay Documentation

\- why structural addressing is broader than Tree  
\- why address profiles are profile-relative  
\- why the same marker shape may mean different things in different domains  
\- why structural addresses are pre-reasoning evidence  
\- why roles usually belong in filenames/metadata rather than address path segments  
\- why future platform export compatibility is a guardrail, not an engine dependency  
\- why importing code into a future platform interface is deferred

\#\# Does Not Own

Structural Addressing does not own:

\- Tree placement reasoning;  
\- Tree folder-kind classification;  
\- Tree structural-home interpretation;  
\- Tree semantic-home derivation;  
\- whole-placement confidence;  
\- Naming semantic-name parsing;  
\- Naming semantic-family derivation;  
\- Role identity;  
\- Category identity;  
\- Surface identity;  
\- Agnostic-Core Meaning identity;  
\- final validation findings;  
\- final report severity;  
\- platform engine internals;  
\- future platform IR;  
\- platform import/export runtime behavior.

Structural Addressing prepares deterministic addressed evidence.

Consuming slices decide how to interpret that evidence within their own boundaries.

\#\# Future / Deferred Notes

Future candidate commands:

\`\`\`text  
get-tree  
get-nl-addressing  
get-code-addressing  
compare-nl-code-addressing  
\`\`\`

Command intent:

\`\`\`text  
get-tree \= prepare addressed codebase tree structure  
get-nl-addressing \= prepare addressed natural-language/document structure  
get-code-addressing \= prepare addressed internal code-file structure  
compare-nl-code-addressing \= prepare comparison evidence between addressed NL and addressed code  
\`\`\`

These commands should prepare address evidence, not final correctness judgments.

Future platform export compatibility should remain a guardrail only until the platform engine exists.

Future import from code into a platform interface is deferred. The validator should avoid blocking that possibility, but it should not design or require import behavior now.

\#\# Cross-Profile Structural Addressing and Downstream Reasoning — Planning Clarification

\*\*Status:\*\* Architectural planning clarification (October 2026; ordering and CCPP points reconciled November 2026). These concepts describe intended relationships and future development directions, not runtime authority or commitments to implementation. Consult current repository specifications, tests and source code for actual capabilities. \`tree-codebase\` is the implemented address profile in the reviewed baseline. The Informative \`doc/ValidatorSpecs/cross-cutting/structural-addressing-intent-and-reconciliation.note.md\` expands the shared-foundation and declared-versus-observed positional-evidence framing without replacing the governing shared contract.

Within this section:  
\- \*\*Established intent:\*\* a decided part of the conceptual model.  
\- \*\*Proposed:\*\* a likely approach that is not yet decided.  
\- \*\*Deferred:\*\* a decision that must not be made silently during unrelated work.

\#\#\# 1\. Foundations and interpreting slices (established intent)  
\- Naming, Structural Addressing and Tree prepare evidence. Later slices reason from that evidence; the foundations do not absorb those slices' responsibilities.  
\- Structural Addressing establishes location, order, containment and structural correspondence. It never decides what an occurrence means, whether its placement is correct, or whether two occurrences express the same thing.  
\- Tree owns repository-structure interpretation.  
\- Lexical Coherence owns in-file linguistic interpretation.  
  \- It can independently interpret terminology and linguistic relationships within addressed file contents: identifiers, comments, and stated responsibilities.  
  \- Naming may supply filename- and folder-related semantic evidence through an explicit bridge, to refine or contextualize Lexical findings.  
  \- Naming does not perform in-file interpretation, and Lexical Coherence does not duplicate Naming's filename reasoning.  
\- A shared Linguistic Foundation (§4.6) remains an exploratory direction. It could give Naming, Lexical Coherence and Narrative common linguistic identities, while each slice keeps its own interpretation.

> **Status update (Dec 2026):** the Linguistic Foundation is no longer only exploratory. Its runtime and the `english` profile are current in the calculogic-validator repo since #148, and #150 added the Naming bridge. The repo's `doc/ValidatorSpecs/linguistic-foundation-shared-contract.spec.md` is the authority for what is implemented.


\#\#\# 2\. Profiles and namespaces (established intent)  
\- One shared address foundation serves several profiles, and each profile states what its addresses mean:  
  \- \`tree-codebase\`: folders and files.  
  \- code-file (proposed): occurrences inside a source file, such as top-level declarations, Containers, arbitrarily nested Subcontainers and Atomic Components, at explicitly defined granularity.  
  \- NL-document (proposed): the structure of a documentation file and its occurrences.  
\- Code and NL addresses are intended to use distinct domain/source namespaces even where positional coordinates match. The in-file declared-marker corpus investigation found no demonstrated collision requiring a new namespace slice. Serialized cross-domain representation (shared contract D3) remains deferred until a consumer needs to store or print cross-domain addresses; present evidence does not justify namespace implementation work.  
\- Language adapters supply structure. Structural Addressing produces neutral coordinates from it.  
\- Comparing NL with code is a comparison capability that consumes two profiles. Whether it also needs its own comparison profile or configuration is deferred.

\#\#\# 3\. Ordering, counting and markers

Three separate concepts, each owned by the profile (established intent):

\| Concept \| Responsibility \|  
\|---\|---\|  
\| Ordering authority \| Determines the sequence of sibling occurrences \|  
\| Counting rule \| Determines how ordinal positions are assigned within the hierarchy \|  
\| Marker strategy \| Encodes those positions into the address grammar \|

\- Ordering authority differs by profile, and is more than a sort function (established intent):  
  \- \`tree-codebase\`: intended deterministic name ordering, but the implemented unpinned \`localeCompare\` is environment-dependent; Lithuanian default locale changed generated addresses, deviating from shared contract §6.1. Ordering authority and compatibility/versioning are undecided. Code-unit order, fixed-locale collation, and fixed-locale collation with a code-unit tiebreaker remain candidates. Policy should be decided before accepting \#128's implementation plan, without assuming its implementation must land first. As implemented at the time of writing, folders and files are counted separately (folders \`A, B, …\`, files \`1, 2, …\`).  

> **Status update (Dec 2026):** this ordering question is settled. C1 (calculogic-validator #190) pins `tree-codebase` ordering to UTF-16 code-unit order (name, then occurrence type, then path) and emits `tree-codebase@1`. The `localeCompare` behavior above is now historical. See `doc/ValidatorSpecs/structural-addressing-shared-contract.spec.md` in that repo.

  \- code-file: must preserve the meaningful order and nesting of occurrences within a file. The order of statements and blocks carries meaning.  
  \- NL-document: declared document order.  
  \- Builder (future): the canonical authored sequence.  
\- \*\*Proposed:\*\* for code-file, a shared counter across siblings of every occurrence type, which preserves source order in the address itself.  
\- \*\*Established intent:\*\* canonical sibling position and occurrence type should be available as explicit evidence, not inferred by decoding a rendered marker. \*\*Current implementation:\*\* \`occurrenceType\` and snapshot-wide \`orderIndex\` are recorded, but an explicit sibling-ordinal field is not yet present. In complete addressed snapshots with parent/type/order evidence, same-type and all-sibling ordinals can be reconstructed without decoding \`displayMarker\`; filtered views may lack that evidence (shared contract §4.3). The proposed explicit sibling-ordinal field and its adoption remain deferred.  
\- \*\*Established intent:\*\* a marker change can be display formatting only, or it can change an address's canonical serialized identity. A change of the second kind invalidates existing addresses and is a versioned change, never presentation.  
\- \*\*Deferred:\*\*  
  \- the code-file marker grammar;  
  \- the meaning of lowercase segments;  
  \- the numbering policy within files;  
  \- serialization rules.

\#\#\# 4\. Kinds of identity and relationship (established intent)

These are related but never interchangeable:  
\- \*\*Structural position:\*\* where an occurrence is in one addressed snapshot. It changes when the occurrence moves.  
\- \*\*Persistent identity:\*\* what an occurrence is across edits, where the domain has such a key: for example a repository-relative path, a Builder entity ID, or a doc-engine \`contentId\`/\`anchorId\`.  
\- \*\*Snapshot identity:\*\* which addressed snapshot a position belongs to. What counts as "the same snapshot" (scope, profile, source, membership) needs a contract before any mechanism, such as a content digest, is chosen. Deferred.  
\- \*\*Configuration relationships:\*\* these connect encapsulations across files. Matching structural addresses alone do not establish them. Container 1 in one file and Container 1 in another may belong to the same Configuration, but that needs an explicit relationship or identity mechanism. This differs from the NL↔Code comparison, where matching addresses are deliberately used to \*investigate\* correspondence.

\#\#\# 5\. Comparing NL and code (established intent)

Four separate checks, each attributable to its owner:  
\- \*\*Positional alignment:\*\* two occurrences have matching structural coordinates. Owned by Structural Addressing.  
\- \*\*Correspondence:\*\* evidence establishes that the two occurrences represent related constructs. Owned by the comparison capability, using evidence from the owning slices.  
\- \*\*Ordering coherence:\*\* corresponding constructs appear in the required sequence. Owned by the comparison capability.  
\- \*\*Lexical coherence:\*\* their terminology and stated responsibilities agree under the applicable rules. Owned by Lexical Coherence.

Matching source and documentation order is evaluated under the applicable correspondence and ordering contract; not every documentation section or code occurrence requires a one-to-one counterpart.

Matching addresses do not establish matching identities. Example:  
\- Code: \`…a.1\` "Validate registry", then \`…a.2\` "Generate report".  
\- Documentation: \`…a.1\` "Generate report", then \`…a.2\` "Validate registry".

The positions align but the order is reversed. That is exactly what the comparison should report.

\#\#\# 6\. Illustrative examples (exploratory direction)

\`\`\`text  
naming-projection.logic.md:NL:A.B.1.a.a.a.1  
naming-projection.logic.mjs:C:A.B.1.a.a.a.1  
\`\`\`

These illustrate continuous structural addressing from a repository occurrence into a file's nested contents, with corresponding coordinates under distinct namespaces. Lowercase markers for internal encapsulations are a candidate. They are illustrative, not a finalized grammar. The exact syntax, the meaning of each segment, and how addresses are embedded in or referenced from files are deferred.

\#\#\# 7\. Existing conventions

The CCPP provenance markers (for example \`\[5.2.7\] cfg-name · Primitive · "…"\`) already identify numbered NL sections by position and are used in the repositories. These are many-to-one references to NL-section targets, not unique addresses assigned to code occurrences or generated \`tree-codebase\` addresses. Concern sections 3–8 use the leading digit as a concern index, but §2 Configuration Contracts is not a concern index. CCPP §3.3.1 (Informative clarification) distinguishes the NL-section reference, hierarchical type (Container/Subcontainer/Primitive), concern, semantic role or category, and catalog identity as separate dimensions. Some observed legacy annotations place role or concern labels in the hierarchical-type field; no normalization or conformance decision is implied. Catalog vocabulary and ownership remain unresolved. Mapping these existing markers to future Structural Addressing profiles remains deferred; using a marker today does not adopt it as the \`nl-document\` grammar.

# **4.6 Linguistic Foundation Slice / Layer**

## **Status**

Planning concept / future shared validator layer.

This section is not a commitment to immediate implementation. It records the intended ownership model so future work on Naming, Narrative, Lexical Coherence, documentation/NL comparison, and command-result explanation can reuse linguistic content without duplicating truth or collapsing separate slice responsibilities.

## **Registry Purpose**

Linguistic Foundation defines the validator’s shared linguistic identity and option-space model.

It provides the most confidently language-agnostic registry foundation the validator can support, plus profile mechanics for language-specific, domain-specific, and slice-specific use.

The foundation is not a full natural-language parser, grammar engine, translation system, or narrative-writing engine. Its first purpose is to provide reusable linguistic and lexical identities that other validator slices may consume through explicit profile and perspective contracts.

Initial validator use cases:

* support Narrative result explanations in deterministic English;  
* allow Narrative to produce easier-to-read command results from structured validator findings;  
* provide reusable lexical identities that Naming, Narrative, and future Lexical Coherence can reference without maintaining competing duplicate registry content;  
* support future Lexical Coherence analysis of in-file vocabulary signals;  
* preserve a future extraction path for a reusable linguistic registry/IR-like foundation.

## **Ownership**

Linguistic Foundation is a shared validator layer.

It is similar in role to Structural Addressing:

* Structural Addressing provides stable occurrence identity.  
* Linguistic Foundation provides stable linguistic/resource identity.

No individual consumer slice owns the foundation.

Naming, Narrative, Lexical Coherence, Documentation/NL tooling, Reporting, and future platform-facing workflows may consume Linguistic Foundation entries through explicit contracts.

Consuming slices must not silently redefine Linguistic Foundation identities under slice-local names.

## **Core Principle**

Linguistic Foundation owns reusable option spaces and promoted option identities.

Profiles choose which options are supported, active, compatible, defaulted, merged, omitted, inferred, or realized for a specific language, domain, slice, or purpose.

The foundation should not claim that every language uses every option. It defines currently promoted shared option identities. Profiles declare how those identities apply.

Conceptual formula:

Linguistic Foundation  
  owns shared option spaces and identity mechanics

Profiles  
  choose compatible options and realization behavior

Slices  
  use profile-resolved options for their own purpose

Example:

Foundation option:  
  reference-status.identifiable

English profile:  
  may realize identifiable reference with “the”

Narrative profile:  
  may realize a known affected path as “the file”

Naming perspective:  
  may mark reference-status as not-applicable for compressed filename labels

The same foundation option can exist without every profile or slice activating it.

## **Foundation vs Profile vs Slice**

### **Foundation owns**

Linguistic Foundation may own:

* concept identity mechanics;  
* option-space identity;  
* option identity;  
* relationship identity;  
* feature/value modeling;  
* profile compatibility mechanics;  
* support-status vocabulary;  
* realization-status vocabulary;  
* mapping contract shape;  
* lexeme identity where reusable;  
* provenance/versioning;  
* ambiguity-status vocabulary;  
* promoted language-agnostic semantic coordination concepts.

Possible cautious agnostic concepts:

* entity;  
* event;  
* action;  
* state;  
* property;  
* relation;  
* participant;  
* reference;  
* quantity;  
* time;  
* location;  
* source;  
* destination;  
* containment;  
* membership;  
* hierarchy;  
* composition;  
* dependency;  
* polarity;  
* modality;  
* support status;  
* realization strategy.

These are coordination concepts, not claims that all languages grammatically express them the same way.

### **Profiles own**

Profiles declare how foundation options apply.

Profile types may include:

* language profile;  
* technical-domain profile;  
* validator-domain profile;  
* slice perspective profile;  
* output-detail profile;  
* future narrative-writing profile.

Profiles may declare:

* supported options;  
* unsupported options;  
* not-applicable options;  
* context-inferred options;  
* merged options;  
* optional options;  
* required options;  
* defaulted options;  
* profile-local extensions;  
* deferred options;  
* unknown or not-yet-modeled options;  
* realization strategies;  
* language-specific constructions;  
* domain-specific interpretations.

### **Slices own**

Slices own their use of profile-resolved options.

Naming owns filename interpretation.

Lexical Coherence owns in-file vocabulary coherence.

Narrative owns user-facing natural-language realization of structured validator results.

Tree owns structural and semantic-home reasoning.

Reporting owns report surfaces, aggregation, and output modes.

Suite-core owns orchestration, loading order, target/scope handling, and deterministic report metadata.

## **Language-Agnostic Boundary**

The foundation should be as language-agnostic as the validator can confidently make it.

It should not hardcode English grammar as universal truth.

Avoid foundation assumptions such as:

* all languages have articles;  
* all languages use prepositions;  
* all languages mark definiteness overtly;  
* all languages require subjects;  
* all languages use English-like word order;  
* every relation is represented by a separate word;  
* every language has the same boundary between word, phrase, clause, and sentence.

Preferred model:

Foundation:  
  relation.destination

English profile:  
  may realize destination through “to”

Another language profile:  
  may realize destination through case, particle, word order, context, affix, or another strategy

English may be the first and only implemented language profile for the validator prototype because programming ecosystems commonly use English-oriented identifiers, keywords, documentation, and architecture vocabulary. That does not make English the foundation.

English is a profile.

Technical programming language is a domain profile.

Validator terminology is a validator-domain extension.

Naming, Lexical, and Narrative are slice-specific perspectives.

## **Relationship to Naming**

Naming already contains a small filename-specific linguistic system.

Naming owns:

* semantic-name parsing;  
* semantic tokens;  
* connector token behavior inside filenames;  
* descriptive token behavior inside filenames;  
* semantic roots;  
* semantic families;  
* family subgroups;  
* role boundary parsing;  
* casing and separator interpretation;  
* filename ambiguity behavior;  
* special filename interpretation rules.

Linguistic Foundation may later absorb reusable lexical identities currently present in Naming, but not Naming’s filename-specific logic.

Example:

Linguistic Foundation:  
  english.and

Naming:  
  english.and functions as a semantic-name connector in filenames

Narrative:  
  english.and functions as a phrase/clause coordinator in explanations

Lexical Coherence:  
  english.and may be down-weighted as low-information vocabulary evidence

The identity may be shared.

The interpretation remains slice-owned.

## **Reusable Registry Content Rule**

Identical registry content should not be manually duplicated across slices as competing truth.

When multiple slices need the same reusable entry identity, prefer one authoritative lexical or linguistic identity registry and slice-owned perspective registries that describe how each slice uses that entry.

A slice may temporarily seed similar content during a prototype, but the prototype must state whether the copy is:

1. independently owned and allowed to diverge;  
2. a materialized projection of another source;  
3. a temporary candidate for later shared extraction.

Reusing content does not imply reusing interpretation.

## **Naming Lexical Extraction Rule**

Linguistic Foundation may absorb reusable lexical identity from Naming when the entry is not inherently filename-specific.

Naming must retain filename-specific parsing, weighting, ambiguity, and semantic-family behavior as Naming-owned policy.

Other slices may reference the same foundation entries through their own perspective registries, but they must not inherit Naming’s connector semantics unless they explicitly consume Naming occurrence evidence.

Example:

Foundation-owned lexical identity:  
  english.of

Naming-owned perspective:  
  semantic-name relation connector

Narrative-owned perspective:  
  relation phrase marker

Lexical-owned perspective:  
  down-weighted or context-dependent token

## **Compatibility Snapshot Rule**

If a consumer slice needs to run when Linguistic Foundation is unavailable, it may use a pinned/generated compatibility snapshot.

A compatibility snapshot must declare:

* source foundation version;  
* source foundation digest;  
* generation status;  
* compatibility purpose;  
* owning consumer;  
* whether divergence is allowed.

Manual fallback duplicates should be avoided.

Bad fallback:

Try Foundation.  
If missing, silently use Naming’s old manual copy.

Preferred fallback:

Try Foundation.  
If unavailable, use a generated compatibility snapshot with source version and digest.  
Report that the compatibility snapshot was used.

The fallback is a materialized projection, not a second authority.

## **Relationship to Narrative**

Narrative is a separate validator slice.

Narrative’s first purpose is to make command results easier to read in deterministic English.

Initial flow:

structured validator finding  
↓  
Narrative semantic/explanation mapping  
↓  
English technical realization  
↓  
human-readable command result

Narrative consumes validator findings and optional cross-slice context. It does not create new validation truth.

Narrative may consume:

* source finding/result payloads;  
* Naming semantic context;  
* Tree structural/semantic-home context;  
* Lexical Coherence context when available;  
* Addressing occurrence identity;  
* Linguistic Foundation entries;  
* English technical profile entries;  
* validator-domain terminology.

Narrative produces:

* summary text;  
* explanation text;  
* suggested-action text;  
* traceable realization metadata.

Narrative owns wording, explanation composition, and output-detail profiles.

It does not own source finding truth, severity, slice evidence, or architectural judgment.

## **Relationship to Lexical Coherence**

Lexical Coherence should remain a separate future validator slice.

Lexical Coherence is an input-analysis slice.

It asks whether in-file vocabulary reinforces or blurs the ownership boundaries already formalized by Naming and Tree.

Lexical Coherence may consume Linguistic Foundation entries for reusable lexical identity, but it owns:

* in-file vocabulary extraction;  
* token evidence policy;  
* generic bucket vocabulary signals;  
* mixed semantic-family vocabulary signals;  
* catch-all / god-file lexical drift signals;  
* suppression policy for intentionally mixed surfaces;  
* lexical coherence findings.

Narrative may later explain Lexical Coherence findings, but Narrative does not perform Lexical analysis.

## **Relationship to Structural Addressing**

Structural Addressing and Linguistic Foundation are parallel shared layers.

Structural Addressing:  
  prepares deterministic occurrence identity

Linguistic Foundation:  
  prepares deterministic linguistic/resource identity

Both are pre-reasoning foundations.

Both use shared identity with profile-specific rules.

Both are consumed by slices through explicit contracts.

Neither should own the final interpretation performed by consumer slices.

Example:

Addressing identifies the occurrence.  
Linguistic Foundation identifies the reusable lexeme/relation/option.  
Naming interprets filename meaning.  
Tree interprets placement.  
Lexical interprets vocabulary coherence.  
Narrative realizes structured results as readable language.  
Reporting presents the output.

## **Suite-Core Role**

Suite-core may own orchestration around Linguistic Foundation.

Suite-core may:

* load Linguistic Foundation registry state;  
* load consumer perspective registries;  
* pass resolved foundation state to slices;  
* preserve deterministic loading and ordering;  
* include foundation versions/digests in reports;  
* route fallback behavior according to declared policy;  
* assemble Narrative input bundles from source findings and cross-slice evidence.

Suite-core must not own:

* lexical identity definitions;  
* language-specific realization rules;  
* Naming connector behavior;  
* Lexical Coherence token policy;  
* Narrative wording;  
* slice-specific interpretation.

## **Bridge and Projection Categories**

Linguistic Foundation may participate in multiple contract types.

### **Registry Reference Contract**

A consumer registry references foundation-owned entries.

Example:

{  
  "lexemeRef": "english.and",  
  "namingFunction": "semantic-name-connector"  
}

### **Materialized Projection Contract**

A consumer-local generated registry contains a projection of foundation entries for package isolation, standalone execution, or compatibility.

The projection must remain traceable to source version and digest.

### **Semantic Evidence Bridge**

A source slice passes interpreted runtime evidence about a specific occurrence.

Example:

Naming interpreted this token as a connector in this filename occurrence.

This is not the same thing as sharing a lexical entry.

### **Finding Context Bridge**

A source finding and supporting evidence are passed to Narrative so it can produce a user-readable explanation.

## **Initial Registry Content Candidates**

Possible early foundation registries:

linguistic-foundation-option-spaces.registry.json  
linguistic-foundation-options.registry.json  
linguistic-support-status.registry.json  
linguistic-realization-strategies.registry.json  
english-lexemes.registry.json  
english-function-lexemes.registry.json  
technical-domain-relations.registry.json  
validator-domain-terms.registry.json  
profile-compatibility.registry.json

Possible early option spaces:

* relation;  
* reference-status;  
* modality;  
* polarity;  
* realization-status;  
* support-status;  
* evidence-strength;  
* explanation-detail;  
* entity-kind;  
* participant-role.

Possible early English lexeme candidates:

* and;  
* of;  
* for;  
* to;  
* in;  
* under;  
* from;  
* the;  
* a;  
* an;  
* is;  
* are;  
* must;  
* should;  
* may.

Early content should stay minimal and usage-driven.

The foundation should include only entries needed by the first bounded validator use cases or entries being extracted to prevent clear duplication.

## **Initial Active Composition**

The initial validator prototype should likely compose:

Linguistic Foundation  
\+ English language profile  
\+ technical/codebase domain profile  
\+ Calculogic Validator domain extension  
\+ Naming perspective  
\+ Narrative perspective  
\+ future Lexical perspective

The first active language profile may be English only.

The first active use case should be Narrative command-result explanation, not full natural-language parsing.

## **Runtime Normalization**

Runtime Linguistic Foundation may normalize stored registry data into deterministic lookup-ready views.

Possible normalized views:

* option space to options;  
* option to profile support status;  
* profile to supported options;  
* profile to realization strategy;  
* lexeme id to surface forms;  
* surface form to candidate lexeme ids;  
* lexeme to consumer perspectives;  
* foundation entry to materialized projection consumers;  
* profile to compatibility status;  
* entry to digest/source provenance.

Runtime normalization does not create new linguistic meaning by itself.

Foundation registries define shared identity and option policy.

Profiles define compatibility and realization policy.

Consumer slices interpret those resolved entries under their own ownership rules.

## **Current Runtime Alignment**

Current runtime does not yet contain a standalone Linguistic Foundation layer.

Current Naming behavior already contains some filename-specific lexical and token interpretation.

Current Tree behavior may consume Naming semantic outputs through explicit bridge contracts.

Current Lexical Coherence is draft/future.

Current Narrative slice is not yet implemented.

The living model should not treat all linguistic work as Naming-owned merely because Naming currently contains the first bounded filename-language routines.

Naming is the first concrete filename-language consumer.

Narrative should become the first result-realization consumer.

Lexical Coherence may become the first in-file vocabulary-analysis consumer.

Linguistic Foundation is the proposed shared layer that prevents these consumers from duplicating reusable lexical identity or collapsing into one broad “language stuff” slice.

## **Does Not Own**

Linguistic Foundation does not own:

* Naming semantic-name parsing;  
* Naming semantic-family derivation;  
* Naming connector weighting;  
* Naming ambiguity handling;  
* Naming role/category/status parse outputs;  
* Tree structural-home interpretation;  
* Tree semantic-home derivation;  
* Tree placement reasoning;  
* Lexical Coherence findings;  
* Lexical Coherence token extraction;  
* Lexical Coherence catch-all/god-file judgment;  
* Narrative explanation wording;  
* Narrative sentence templates;  
* Narrative output-detail profile behavior;  
* Reporting presentation surfaces;  
* final diagnostic severity;  
* final architectural judgment;  
* full natural-language parsing;  
* translation;  
* multilingual generation;  
* narrative-writing quality analysis;  
* future platform IR.

Linguistic Foundation prepares reusable linguistic identity and option-space evidence.

Consuming slices decide how to interpret that identity within their own boundaries.

## **Prose That Should Become Registry Data**

* linguistic option spaces;  
* promoted foundation option identities;  
* support-status values;  
* realization-status values;  
* realization strategy identities;  
* language profile identities;  
* English lexeme identities;  
* English function-lexeme entries;  
* profile compatibility declarations;  
* domain profile identities;  
* technical-domain relation options;  
* validator-domain terminology;  
* slice perspective records referencing foundation entries;  
* materialized projection metadata;  
* fallback compatibility snapshot metadata;  
* bridge/projection contract declarations.

## **Prose That Should Become Code**

* load Linguistic Foundation registries;  
* validate option-space references;  
* validate profile compatibility declarations;  
* validate lexeme references from consumer perspective registries;  
* normalize foundation registries into lookup maps;  
* generate or validate compatibility snapshots;  
* detect manual duplicate authority where a projection should be used;  
* preserve source version and digest metadata;  
* pass foundation state to Naming, Narrative, and future Lexical consumers;  
* prevent consumers from silently redefining foundation identities;  
* ensure runtime normalization does not create new linguistic meaning;  
* include foundation/profile digest metadata in reports;  
* allow Narrative to consume source findings and profile-resolved terms for deterministic English realization.

## **Prose That Should Stay Documentation**

* why Linguistic Foundation is a shared layer rather than a normal finding-producing slice;  
* why English is a profile, not the foundation;  
* why reusable identity does not imply shared interpretation;  
* why Naming keeps filename-specific logic even if lexical identities move to the foundation;  
* why Narrative and Lexical Coherence should remain separate slices;  
* why compatibility snapshots must not become second sources of truth;  
* why the foundation should stay small and promotion-based;  
* why profiles choose supported/active/merged/omitted/inferred/realized options;  
* why future multilingual support is a boundary guardrail, not an immediate implementation target.

## **Future / Deferred Notes**

* Promote stable profile-local options into the foundation only after multiple profiles or slices reuse the same identity.  
* Add additional language profiles only after the English technical validator prototype proves the registry contract.  
* Consider future documentation/NL comparison using Structural Addressing plus Linguistic Foundation.  
* Consider future natural-language-to-code comparison only after addressed NL and addressed code snapshots exist.  
* Consider future narrative-writing profiles outside the validator after the result-explanation use case stabilizes.  
* Consider extracting Linguistic Foundation into a reusable package if Naming, Narrative, Lexical Coherence, and documentation tooling all consume it through stable contracts.

## **Success Standard**

The Linguistic Foundation model succeeds if:

* reusable linguistic identities have one authoritative source;  
* consumer slices keep their own interpretation policies;  
* English-only validator behavior does not become agnostic truth;  
* Narrative can explain structured findings without inventing validation truth;  
* Lexical Coherence can later analyze in-file vocabulary without depending on Narrative;  
* Naming can reuse foundation lexical entries without losing filename-specific ownership;  
* compatibility snapshots are traceable and deterministic;  
* the foundation remains small, profile-driven, and extractable.

# **5\. Tree Slice Registry Blueprint**

## **Registry Purpose**

Defines Tree-owned interpretation concepts, folder classification policy, semantic-home reasoning, containment context, weak and anti-pattern structural-home signals, and placement-confidence interpretation.

Tree owns repository-structure reasoning.

Tree does not own filename-derived semantic-family interpretation.

Tree consumes shared registry context and Naming-owned semantic outputs, but Tree remains responsible for interpreting folder structure, containment, placement evidence, and whole-placement confidence.

## **Ownership**

Tree slice.

Shared Surface and Structural Home identity records are defined in the shared registry layer.

Surface → Structural Home responsibility evidence is defined in `surface-structural-home-perspective.registry.json`.

Naming-owned semantic-family outputs remain Naming-owned even when Tree consumes them through a bridge.

Tree owns how those shared and bridge-provided inputs are interpreted during repository-structure validation.

## **Source Registry Alignment**

Tree consumes these shared registry records:

* `surfaces.registry.json`  
* `structural-homes.registry.json`  
* `surface-structural-home-perspective.registry.json`  
* `agnostic-core-meanings.registry.json`  
* `relationships.registry.json` where bridge or cross-cutting edges apply

Tree consumes these Naming-owned bridge outputs when available:

* semantic name  
* semantic tokens  
* family root  
* semantic family  
* family subgroup  
* related semantic names  
* ambiguity flags  
* split-family flags  
* dominant role  
* referenced roles

Tree must not silently re-derive Naming semantic-family interpretation from filenames.

## **Tree-Owned Interpretation Entities**

Tree-owned interpretation entities include:

* home  
* semantic home  
* folder kind  
* container identity  
* structural containment context  
* semantic folder context  
* local tree context  
* broader tree context  
* structural-home signal strength interpretation  
* weak structural-home signal  
* anti-pattern structural-home signal  
* whole-placement confidence

## **Definitions**

## **Home**

Tree-owned folder/location concept used to determine where responsibilities are housed.

Home may refer broadly to a recognized placement context. Structural Home is the registry-backed structural form. Semantic Home is the derived semantic form.

## **Folder Kind**

Tree-side classification of a folder as structural, semantic, or unspecified.

## **Structural Folder**

A folder whose primary meaning comes from a common structural or concern-oriented home rather than from semantic-family identity.

Structural-folder recognition may use `structural-homes.registry.json` and `surface-structural-home-perspective.registry.json`, but final interpretation belongs to Tree runtime reasoning.

## **Semantic Folder**

A folder whose primary meaning comes from semantic-family identity rather than from a generic structural home label.

Semantic folder interpretation depends on Tree context plus Naming-owned semantic outputs.

## **Semantic Home**

Tree-derived folder/home context created when folder structure aligns strongly enough with Naming-owned semantic name, semantic family, semantic root, or family subgroup outputs.

Semantic Home is not a shared canonical registry noun by default.

Semantic Home is derived from observed folder context, folder depth, Naming bridge outputs, and Tree interpretation rules.

## **Unspecified Folder**

A folder whose meaning is not yet strong enough to classify confidently as structural or semantic.

Unspecified does not mean invalid by itself.

Unspecified means Tree does not yet have enough policy, semantic, or local-context evidence to classify the folder strongly.

## **Container Identity**

The observed folder identity Tree uses when reasoning about whether contained files/subfolders are in a compatible home.

## **Structural Containment Context**

The parent/child structural relationship around a folder or file.

Structural containment context helps Tree decide whether a file is inside a compatible structural home, nested semantic home, transition home, or ambiguous container.

## **Semantic Folder Context**

The relationship between a folder name and Naming-owned family-root, semantic-family, or family-subgroup outputs when those outputs are available.

## **Local Tree Context**

Immediate parent, sibling, and child evidence near the current path.

## **Broader Tree Context**

Repeated patterns and higher-level containment above the local area.

## **Weak Structural-Home Signal**

A folder label or placement pattern that provides some structural evidence but is too generic, overloaded, or noisy to classify strongly by itself.

Examples may include:

* utils  
* helpers  
* common  
* misc  
* temp  
* general  
* shared when used vaguely

Weak signals should guide inspection.

They should not automatically fail the project unless stricter policy opts into that behavior.

## **Anti-Pattern Structural-Home Signal**

A folder label or placement pattern that is evidence against clean ownership when resolver rules determine the relation applies.

Anti-pattern signals are stronger than weak signals but still require context.

Examples may include:

* junk  
* old  
* misc  
* catch-all helpers  
* vague shared buckets  
* unrelated concerns grouped under one generic folder

## **Whole-Placement Confidence**

Tree-owned normalized confidence result for how strongly a file or folder fits its observed placement context.

Whole-placement confidence may combine:

* Surface → Structural Home evidence  
* Category → Role responsibility evidence  
* Naming semantic-family evidence  
* semantic-home alignment  
* folder depth  
* containment context  
* sibling patterns  
* referenced-role signals  
* weak or anti-pattern signals  
* bridge ambiguity flags  
* slice-owned Tree rules

Whole-placement confidence is not owned by any single registry record.

Registries provide evidence. Tree runtime interpretation resolves confidence.

## **Tree Policy**

Tree policy may include:

* folder-kind classification  
* structural-home recognition  
* semantic-home recognition  
* unspecified-folder handling  
* structural containment interpretation  
* semantic folder context interpretation  
* surface/home alignment  
* weak structural-home signal handling  
* anti-pattern structural-home signal handling  
* scatter detection  
* shim placement  
* transition/compat placement interpretation  
* whole-placement confidence aggregation

## **Intended Tree-Owned Registry Content**

Tree-owned registries should focus on interpretation concepts not already owned by the shared registry layer.

## **folder-kinds.registry.json**

Folder kind records own folder-kind identity, status, and definition.

Intended registry content:

{  
 “version”: “1”,  
 “folderKinds”: \[  
 {  
 “folderKind”: “structural”,  
 “status”: “active”,  
 “definition”: “Folder whose primary meaning comes from a recognized structural or concern-oriented home.”  
 },  
 {  
 “folderKind”: “semantic”,  
 “status”: “active”,  
 “definition”: “Folder whose primary meaning comes from semantic-family or semantic-root alignment.”  
 },  
 {  
 “folderKind”: “unspecified”,  
 “status”: “active”,  
 “definition”: “Folder whose meaning is not yet strong enough to classify confidently as structural or semantic.”  
 }  
 \]  
 }

## **structural-home-signal-policy.registry.json**

Structural-home signal policy records own Tree-side interpretation of weak, contextual, and anti-pattern folder signals.

This registry does not own Structural Home identity. Structural Home identity belongs to `structural-homes.registry.json`.

Intended registry content:

{  
 “version”: “1”,  
 “structuralHomeSignals”: \[  
 {  
 “folderLabel”: “utils”,  
 “signalType”: “weak”,  
 “defaultSeverity”: “info”,  
 “definition”: “Generic utility bucket signal. May indicate weak structural grouping or catch-all drift depending on context.”  
 },  
 {  
 “folderLabel”: “helpers”,  
 “signalType”: “weak”,  
 “defaultSeverity”: “info”,  
 “definition”: “Generic helper bucket signal. Should be inspected when mixed responsibilities accumulate.”  
 },  
 {  
 “folderLabel”: “common”,  
 “signalType”: “weak”,  
 “defaultSeverity”: “info”,  
 “definition”: “Generic shared-context signal. Stronger evidence requires local semantic or structural support.”  
 },  
 {  
 “folderLabel”: “misc”,  
 “signalType”: “anti-pattern”,  
 “defaultSeverity”: “warning”,  
 “definition”: “Miscellaneous bucket signal. Often indicates unclear ownership or catch-all placement.”  
 },  
 {  
 “folderLabel”: “old”,  
 “signalType”: “anti-pattern”,  
 “defaultSeverity”: “warning”,  
 “definition”: “Legacy or abandoned-context signal. Requires migration, deprecation, or compatibility interpretation.”  
 }  
 \]  
 }

## **semantic-home-policy.registry.json**

Semantic-home policy records own Tree-side rules for deriving semantic home context from folder structure and Naming bridge outputs.

This registry does not own Naming semantic-family interpretation.

Intended registry content:

{  
 “version”: “1”,  
 “semanticHomePolicy”: {  
 “consumeNamingOutputs”: true,  
 “deriveSemanticHome”: true,  
 “allowSemanticRootHome”: true,  
 “allowSemanticSubhome”: true,  
 “ambiguityLimitsEvidence”: true,  
 “semanticFamilyAloneDoesNotImplyGrouping”: true  
 }  
 }

## **Tree Interpretation Rules**

A common structural home is strong structural evidence, not automatic semantic truth.

A folder may align with:

* a known structural home  
* a semantic home  
* both structural and semantic evidence  
* neither

Structural-home recognition belongs to Tree reasoning.

Naming-owned semantic-family evidence may refine Tree interpretation, but it does not replace structural-home recognition.

Structural-home meaning is determined by:

structural home \+ surface context \+ surface-structural-home perspective \+ local context \+ applicable Tree rules

not by folder label alone.

Semantic-home meaning is determined by:

folder label \+ folder depth \+ containment context \+ Naming bridge outputs \+ semantic ambiguity rules \+ local tree context

not by folder label alone.

Tree placement meaning is determined by:

folder kind \+ structural containment context \+ semantic folder context \+ surface context \+ local tree context \+ broader tree context \+ applicable Tree rules

not by folder name alone.

## **Folder-Kind and Semantic-Home Rules**

A folder may function as a structural home, a semantic home, both, or remain unspecified.

Names like tree and naming are not structural homes by themselves.

They may function as semantic root folders when surrounding evidence supports that reading.

A semantic root folder and a narrower semantic subfolder are not the same thing.

Example:

* `tree/` may function as a Tree semantic root folder.  
* `tree/tree-structure-advisor/` may function as a narrower semantic subfolder/home when repeated local evidence supports that grouping.

In that case, `tree` in `tree-structure-advisor` does not mean “structural tree home.”

It means the folder is inside the Tree semantic root and narrows further in context.

The same token can therefore behave differently at different depths and under different parents.

## **Surface / Structural Home Rules**

Surface is a shared artifact-consumption context.

Structural Home is a Tree-side registry-backed folder/home context.

Surface and Structural Home are distinct.

Surface → Structural Home responsibility evidence belongs to `surface-structural-home-perspective.registry.json`.

Tree may use that perspective as placement evidence, but Tree still owns final placement interpretation.

A strong Surface → Structural Home signal does not automatically prove placement correctness.

A contextual signal requires supporting local, semantic, or containment evidence.

A weak or anti-pattern signal should guide inspection and may lower whole-placement confidence depending on context.

## **Naming Bridge Consumption Rules**

Tree may consume Naming outputs through an explicit bridge.

Tree may use Naming outputs to support semantic-home and placement reasoning.

Tree must not silently parse filenames to re-own semantic-family interpretation.

Ambiguity flags from Naming should limit or downgrade semantic-home evidence strength.

Split-family flags should prevent Tree from treating a semantic-family grouping as fully stable.

Referenced-role signals from Naming may support placement interpretation, but they should remain supporting evidence rather than dominant proof.

## **Runtime Normalization**

Runtime Tree logic may normalize shared registry data, Tree-owned policy, and Naming bridge outputs into lookup-ready maps.

Possible normalized views include:

* surface to structural homes  
* structural home to surfaces  
* structural home to signal strength  
* structural home to agnostic-core meaning vectors  
* folder label to weak-signal policy  
* folder label to anti-pattern policy  
* folder kind by path  
* semantic home by path  
* semantic family by semantic home  
* path to whole-placement evidence  
* path to whole-placement confidence

Normalization exists to make Tree interpretation deterministic.

Normalization does not create new meaning by itself.

## **Perspective Views**

Tree perspective views may include:

* structural homes by surface  
* surfaces by structural home  
* semantic homes by semantic family  
* semantic homes by family root  
* folder kinds by path  
* weak or ambiguous home signals  
* anti-pattern home signals  
* placement evidence by path  
* whole-placement confidence by path  
* normalized runtime lookup maps

Generated Tree views must remain traceable to their source registries, Naming bridge outputs, resolver logic, and observed evidence.

## **Prose That Should Become Registry Data**

* folder kinds  
* semantic-home policy  
* weak structural-home signals  
* anti-pattern structural-home signals  
* structural-home signal policy  
* placement-confidence level definitions, if reused across reports  
* Tree-owned diagnostic classifications, if reused across reports

## **Prose That Should Become Code**

* classify folder kind  
* evaluate structural containment context  
* evaluate semantic folder context  
* consume Naming outputs through bridge  
* distinguish structural home from semantic home  
* normalize structural-home maps from shared registry sources  
* normalize Tree-owned signal policy  
* report weak or anti-pattern homes  
* limit semantic-home evidence when Naming ambiguity is present  
* aggregate whole-placement confidence  
* prevent folder labels alone from determining meaning  
* prevent Tree from re-deriving Naming semantics

## **Prose That Should Stay Documentation**

* why structural-home recognition belongs to Tree  
* why common structural homes are evidence, not proof  
* why Surface and Structural Home remain distinct  
* why Semantic Home is derived rather than a shared canonical registry noun by default  
* why names like tree and naming are semantic folders, not structural homes by default  
* why weak signals should guide inspection before becoming failures  
* why whole-placement confidence belongs to Tree runtime interpretation

## **Does Not Own**

Tree does not own:

* semantic-name parsing  
* semantic-family derivation  
* family-root interpretation  
* family-subgroup interpretation  
* ambiguity/split-family interpretation for filenames  
* shared Category identity  
* shared Role identity  
* shared Surface identity  
* shared Agnostic-Core Meaning identity  
* final shared registry truth  
* lexical token coherence

Tree may consume Naming-owned semantic outputs through an explicit bridge, but Tree must not re-derive semantic families from filenames on its own.

Tree may consume shared Surface and Structural Home registry context, but final placement confidence belongs to Tree runtime interpretation.

# **6\. Validation & Enforcement — The Action**

## **Registry Purpose**

Defines how registry data, slice-owned interpretation, policy rules, normalized runtime views, and bridge outputs are acted on during validation.

This section describes the execution-facing layer of the registry model: how the validator moves from declared policy and observed evidence to deterministic diagnostics and reports.

## **Ownership**

Shared validation/reporting layer, with slice-owned validation behavior where appropriate.

The runner may orchestrate validation, but each slice should own its own slice-specific checks, diagnostics, and interpretation rules.

## **Validation Flow**

Validation should proceed through ordered phases.

Possible phases include:

1. Target resolution  
2. Scope resolution  
3. Pre-checks  
4. File/path discovery  
5. Entity parsing  
6. Registry resolution  
7. Runtime normalization  
8. Slice-owned interpretation  
9. Cross-slice bridge consumption  
10. Policy checks  
11. Diagnostic generation  
12. Report generation  
13. Registry health summary

## **Validation Phase Definitions**

### **Target Resolution**

Determines which files, folders, or paths the current run should evaluate.

Target resolution should respect the selected scope and targeted-run behavior.

### **Scope Resolution**

Determines the authoritative validation scope, such as repo, app, docs, validator, or system.

The selected scope remains authoritative even when target filtering is active.

### **Pre-Checks**

Performs early checks that prevent ambiguous or misleading validation runs.

Examples may include:

* missing config checks  
* invalid target checks  
* unsupported scope checks  
* npm argument forwarding guard checks  
* registry load failures

### **File/Path Discovery**

Collects candidate files and paths for validation after scope and target rules are applied.

Discovered paths should be normalized into deterministic repo-relative paths where possible.

### **Entity Parsing**

Extracts relevant entities from files, paths, filenames, or registry entries.

Examples:

* semantic name  
* role  
* extension  
* category  
* surface  
* folder kind  
* structural home  
* semantic family

### **Registry Resolution**

Loads and resolves active registry data.

Registry resolution may include:

* builtin registry loading  
* custom registry overlay loading  
* status filtering  
* relationship validation  
* definition lookup  
* allowed-context lookup

### **Runtime Normalization**

Converts stored registry shapes into deterministic runtime lookup maps.

Normalization should not create new meaning by itself.

Examples:

* rolesByCategory to flat role records  
* category to roles map  
* category to surfaces map  
* surface to categories map  
* structural home to surfaces map  
* surface to structural homes map  
* definitions by entity map  
* relationships by entity map

### **Slice-Owned Interpretation**

Each slice applies its own interpretation rules to the resolved registry state and observed evidence.

Examples:

* Naming interprets semantic names and semantic families.  
* Tree interprets folder kind, homes, and containment context.  
* Future Lexical interprets in-file token coherence.

### **Cross-Slice Bridge Consumption**

A slice may consume another slice’s prepared outputs through an explicit bridge contract.

A consuming slice must not silently re-derive or redefine the producing slice’s owned interpretation.

### **Policy Checks**

Applies registry-backed and slice-owned rules.

Examples:

* role exists  
* role is active  
* role belongs to category  
* category allows surface  
* filename shape is valid  
* semantic-family evidence is strong enough  
* folder kind is classified correctly  
* structural home aligns with surface  
* shim placement follows policy

### **Diagnostic Generation**

Creates deterministic findings from validation failures, advisory signals, suppressed signals, or health summaries.

### **Report Generation**

Aggregates diagnostics into a stable report structure.

Reports should preserve deterministic ordering, normalized paths, stable codes, and sufficient context for remediation.

### **Registry Health Summary**

Summarizes registry health, policy adherence, unresolved classifications, deprecated usage, ambiguity, exception volume, and cross-slice consistency.

## **Error Reporting**

Diagnostics should be structured consistently.

Potential diagnostic fields:

* code  
* severity  
* path  
* classification  
* rule reference  
* message  
* suggested fix  
* details  
* source slice  
* related registry entity  
* related relationship  
* normalized context  
* suppression reason

Future possible report shape:

{

"code": "NAMING\_MISSING\_ROLE",

"severity": "warning",

"path": "calculogic-validator/src/example.mjs",

"classification": "naming-policy",

"ruleRef": "FileNamingMasterList\#canonical-pattern",

"message": "Filename appears to be missing the role segment.",

"suggestedFix": "Rename to \<semantic-name\>.\<role\>.\<ext\> using an active role.",

"details": {

"semanticNameCandidate": "example",

"extension": "mjs",

"expectedPattern": "\<semantic-name\>.\<role\>.\<ext\>"

}

}

## **Severity Model**

Severity should be deterministic and policy-backed.

Potential severities:

* info  
* warning  
* error  
* critical

Severity should not be vague or AI-inferred.

It should come from rule certainty, registry policy, configured strictness, migration state, or explicit slice policy.

## **Diagnostic Classification**

Diagnostic classification should explain what kind of problem or signal was found.

Examples:

* naming-policy  
* tree-policy  
* registry-health  
* deprecated-usage  
* legacy-exception  
* ambiguity  
* weak-signal  
* anti-pattern-signal  
* bridge-contract  
* runtime-normalization  
* custom-registry-compatibility

## **Exemptions and Overrides**

Exemptions and overrides define intentional deviations from normal policy.

They may represent:

* legacy exceptions  
* migration allowances  
* custom registry overlays  
* temporary suppressions  
* intentionally mixed surfaces  
* compatibility shims  
* generated-file carveouts  
* vendor-file carveouts  
* experimental-scope carveouts

## **Exemption Rules**

Exemptions should be explicit, traceable, and bounded.

An exemption should ideally identify:

* target path or pattern  
* owning rule or diagnostic code  
* reason  
* scope  
* expiration or review condition when possible  
* whether the exemption suppresses output or downgrades severity

Suppression should not mean invisibility by default.

A report may still include suppressed or informational findings when that supports migration, auditability, or registry health.

## **Registry Health Metrics**

Registry health metrics are derived reporting indicators.

They do not create registry truth by themselves.

Potential metrics include:

* policy adherence count  
* deprecated usage count  
* ambiguity count  
* split-family count  
* unresolved classification count  
* weak home signal count  
* anti-pattern signal count  
* exception volume  
* suppression volume  
* registry coverage  
* missing definition count  
* missing relationship count  
* cross-slice bridge consistency  
* custom registry compatibility

## **Prose That Should Become Registry Data**

* diagnostic code definitions  
* severity definitions  
* classification definitions  
* exemption categories  
* suppression categories  
* registry health metric definitions  
* rule reference mappings

## **Prose That Should Become Code**

* validation flow orchestration  
* target resolution  
* scope resolution  
* registry loading  
* custom overlay resolution  
* runtime normalization  
* policy checks  
* diagnostic generation  
* report generation  
* exemption handling  
* suppression handling  
* health metric calculation

## **Prose That Should Stay Documentation**

* explanation of validation phases  
* explanation of why normalization does not create meaning  
* explanation of report-first validation behavior  
* explanation of why suppressions should remain traceable  
* explanation of derived health metrics

## **Does Not Own**

The validation/reporting layer does not own:

* shared canonical entity identity  
* Naming semantic-family interpretation  
* Tree folder-kind interpretation  
* structural-home meaning  
* lexical token meaning

It orchestrates, reports, and enforces policy, but slice-owned interpretation should remain with the owning slice.

# **7\. Normalization Rules — The Editing Contract**

## **Registry Purpose**

Defines the editing contract for this document.

This section ensures later additions preserve the registry model instead of drifting into duplicated truth, scattered prose, or unclear ownership.

## **Ownership**

Shared documentation and registry-model contract.

All sections should follow these rules unless a later section explicitly explains why a different structure is required.

## **Core Editing Rules**

### **Shared Concepts Remain Shared**

Shared concepts should remain in the shared registry layer when they are intended to apply across slices.

Examples:

* Category  
* Role  
* Surface  
* shared definitions  
* shared relationships  
* shared perspective rules  
* shared validation/reporting contracts

A slice should not duplicate shared canonical truth under a slice-local name.

### **Slice-Owned Concepts Must Be Labeled by Owner**

Slice-owned concepts should clearly identify the owning slice.

Examples:

* Naming-owned semantic name  
* Naming-owned semantic family  
* Naming-owned ambiguity flags  
* Tree-owned folder kind  
* Tree-owned structural home  
* Tree-owned semantic home  
* future Lexical-owned token signal

### **Perspectives Must Stay Traceable**

Perspectives should remain traceable to the entities, relationships, registries, resolvers, or slices that own their meaning.

Examples:

* Roles by Category should trace to Role and Category relationships.  
* Structural Homes by Surface should trace to Tree-owned Structural Homes and shared Surface relationships.  
* Definitions by Entity should trace to entity ids.  
* Normalized Runtime Lookup Maps should trace to source registry data.

### **Derived Views Must Not Become Competing Truth**

Derived views may be useful, authoritative for a purpose, or even stored directly.

However, they must not silently become a second source of truth that conflicts with canonical entities, explicit relationships, or slice-owned interpretation.

### **Observed Evidence Does Not Become Policy Automatically**

Validator scans produce observed evidence.

Observed evidence may suggest future policy changes, but developer confirmation or explicit registry policy should be required before observed patterns become stable registry truth.

Examples:

* observed semantic families  
* observed folder groupings  
* observed weak home signals  
* observed anti-pattern folders  
* observed lexical vocabulary clusters

### **Cross-Slice Consumption Requires Explicit Bridges**

A slice may consume another slice’s prepared outputs only through an explicit bridge contract.

A consuming slice must not silently re-derive or redefine another slice’s owned interpretation.

Examples:

* Tree may consume Naming semantic-family outputs.  
* Tree must not re-derive semantic families from filenames.  
* Future Lexical may consume Naming and Tree context.  
* Future Lexical must not redefine Naming semantic-family policy or Tree folder-kind policy.

### **Registry Data, Code Logic, and Documentation Should Stay Separated**

Each section should distinguish:

* Registry Data  
* Implementation-Bound Logic  
* Documentation-Only Explanation  
* Future / Deferred Notes

This keeps the document easy to translate into registry files, schemas, resolver logic, validator checks, diagnostics, tests, and human-facing docs.

### **Surface and Home Must Stay Distinct**

Surface is a shared artifact-consumption context.

Home and Structural Home are Tree-owned folder/location concepts.

Surface may relate to structural homes, but Surface should not be defined as a folder home.

### **Policy Truth and Runtime Normalization Must Stay Distinct**

Registry data defines policy truth.

Runtime normalization creates deterministic lookup-ready structures.

Normalization may reshape data for execution, but it does not create new meaning by itself.

### **Definitions Are Overlays, Not Entity Replacements**

Definitions explain entities, relationships, or policies.

Definitions do not replace the identity of the entity or relationship they describe.

### **Relationships Are Edges, Not Prose Hints**

Stable connections should become explicit relationships when they are intended to be reused by registries, resolvers, validation logic, reports, or future slices.

Examples:

* Role belongs to Category.  
* Category allows Surface.  
* Structural Home aligns with Surface.  
* Naming provides outputs to Tree.  
* Deprecated Role maps to replacement guidance.

## **Section Template for Future Additions**

Each future registry section should prefer this shape:

\#\# \<Registry or Slice Section Name\>

\#\#\# Registry Purpose

\#\#\# Ownership

\#\#\# Canonical Entities / Slice-Owned Entities

\#\#\# Definitions

\#\#\# Intended Registry Content

\#\#\# Relationships

\#\#\# Perspective Views

\#\#\# Runtime Normalization

\#\#\# Prose That Should Become Registry Data

\#\#\# Prose That Should Become Code

\#\#\# Prose That Should Stay Documentation

\#\#\# Does Not Own

\#\#\# Future / Deferred Notes

## **Prose That Should Become Registry Data**

* section template names  
* ownership categories  
* perspective types  
* relationship categories  
* diagnostic classifications if reused by tooling

## **Prose That Should Become Code**

* documentation linting rules, if the validator later validates its own registry blueprint docs  
* checks for duplicate truth across registry sections  
* checks for missing ownership labels  
* checks for undefined relationship targets  
* checks for Surface/Home wording drift

## **Prose That Should Stay Documentation**

* editing contract explanation  
* rationale for separating registry data, code logic, and documentation  
* examples of good ownership boundaries  
* examples of cross-slice bridge expectations

## **Does Not Own**

This section does not own registry policy directly.

It governs how the document should be edited and how future registry sections should be structured.

# **Everything after this is currently unimportant until said otherwise:**

# 

# **Notes and examples**

Naming registry note: Possibly later, if you find non-visual result shaping in internal runtime, you could allow `results` somewhere else too, but I would not force that right now.

# **Reference note from conversation:**

Will delete after the document is updated.

The whole thing seems to resolve into this:

## **1\. There are canonical registry nouns**

These are the stable things the registry defines directly:

Category  
Role  
Surface  
Structural Home  
Agnostic-Core Meaning

Each of those should mostly own:

identity  
status  
definition  
notes/deprecation if applicable

They should **not** each try to own full contextual interpretation by themselves.

So:

Role by itself does not fully explain responsibility.  
Structural Home by itself does not fully explain folder context.  
Surface by itself does not fully explain meaning.  
Agnostic-Core Meaning by itself does not decide validity.

They are the nouns.

## **2\. There are semantic/derived concepts**

These are important, but they are not the same kind of canonical registry noun:

Semantic Name  
Semantic Family  
Semantic Root  
Semantic Home

They come from parsing or interpretation.

Naming derives semantic name/family/root from filenames.

Tree derives semantic home from folder context.

They do **not** need agnostic-core meanings in the same way because their context is already semantic.

So the distinction is:

Agnostic-core \= responsibility meaning for registry-owned nouns.  
Semantic family/home \= semantic subject/context alignment for derived meanings.

That distinction is very strong.

## **3\. The two main contextual perspectives are parallel**

Naming-side:

Category → Role

Tree-side:

Surface → Structural Home

Both need agnostic-core meaning overlays because both are interpreting reusable registry nouns in context.

A role can exist in more than one category.

A structural home can exist under more than one surface.

So agnostic-core helps answer:

What responsibility does this role mean in this category?  
What responsibility does this structural home support in this surface?

That gives Tree something comparable.

## **4\. Tree compares responsibility evidence and semantic evidence**

Tree can reason from both channels:

Responsibility evidence:  
category \+ role \+ agnostic-core meaning vector  
surface \+ structural home \+ agnostic-core meaning vector  
referenced role signals in the semantic name  
surface-common agnostic-core meanings

Semantic evidence:  
semantic name  
semantic family/root  
semantic home  
semantic-home nesting under structural home  
folder depth  
sibling patterns

That means Tree is not just asking:

Is this role allowed here?

It is asking:

How strongly does the file’s responsibility and semantic identity fit this observed folder context?

That is the deeper model.

## **5\. Confidence is whole-placement confidence**

This also fits.

Confidence should not be only:

role confidence  
semantic confidence  
surface confidence

Those can exist internally as evidence channels, but the validator should normalize them into:

whole placement confidence

Aligned evidence increases confidence.

Weak/missing evidence lowers confidence mildly.

Conflicting evidence lowers confidence more strongly.

Multiple high-confidence aligned levels produce stronger overall confidence than only one or two high-confidence levels with a weak/conflicting third level.

So yes:

Level 1 high \+ Level 2 high \+ Level 3 high

should be stronger than:

Level 1 high \+ Level 2 high \+ Level 3 low

That makes sense.

## **6\. The living document should reflect this structure**

The document should stop acting like a brainstorming document and become a registry specification document.

The cleaner structure is:

Explain a registry concept.  
Immediately show the intended registry shape/content.  
Explain how runtime/code consumes it.  
Keep “Prose That Should Become Code” where useful.  
Only keep “Pending Registry Coverage” until the registry is actually represented.

The most important next structural correction is probably:

Add Structural Home as a canonical Tree-side registry noun.

Then define:

structural-homes.registry.json  
surface-structural-home-perspective.registry.json  
category-role-perspective.registry.json

Those two perspectives are the first big context-rich overlays.

## **The whole model in one sentence**

The validator uses **canonical registry nouns** for stable identity, **contextual perspectives** to attach agnostic-core responsibility meaning, **semantic derived outputs** to align filename/folder meaning, and **runtime evidence aggregation** to determine whole-placement confidence.

That is coherent. It also matches your ROI lens because it creates clean ownership boundaries:

Naming owns filename parsing and semantic-name/family outputs.  
Tree owns structural-home, semantic-home, depth, and placement reasoning.  
Shared registries own canonical nouns and contextual perspectives.  
Runtime/reporting owns confidence aggregation and diagnostics.

# **Customization note in convo**

Cross-reference: periodic registry and assumption review is an established practice (Vision §11). Strategy customization is exploratory and is not a current design. The notes below remain the detailed customization discussion.  
Hyphen ambiguity could be in the registry? If a custom registry uses different name case and replaces .\<role\> with \-\<role\> 

There's also an allow dot sort of thing that could also have a similar one for an allow hyphen. I believe the allow dot is around the \<semantic-name\>.\<role\>.\<ext\> thing? If so, if a dev wants to change that to \<semantic-name\>-\<role\>.\<ext\> it can keep things straight in the code?  
Does this make sense or do I have it wrong?

Thought for 19s

Yes, it makes sense, but there is one very important catch:

Changing from:

\<semantic-name\>.\<role\>.\<ext\>

to:

\<semantic-name\>-\<role\>.\<ext\>

is not just another simple “allow hyphen” toggle in the same way dot behavior works.

The reason is that . and \- do very different jobs in filenames.

With dot-separated role suffixes, the parser can usually tell boundaries clearly:

* user-profile.logic.ts  
* semantic name \= user-profile  
* role \= logic  
* ext \= ts

But with hyphen-separated role suffixes, hyphen is already heavily used inside the semantic name itself:

* user-profile-logic.ts

Now the parser has to decide:

* semantic \= user-profile, role \= logic  
* or semantic \= user, role \= profile-logic  
* or semantic \= user-profile-logic, no role match

So the issue is less “allow hyphen” and more role-boundary disambiguation.

## **What belongs in the registry**

A custom registry could absolutely model things like:

* semantic name case policy  
* role separator policy  
* whether role is suffix or some other position  
* allowed role tokens  
* allowed multi-part roles like build-style  
* interpretation priority rules

So yes, the registry can help keep things straight.

## **What should not be only a registry flag**

The actual parsing strategy cannot just be “allow hyphen \= true”.

Because once hyphen becomes the role separator, you need deterministic interpretation rules such as:

* parse from right to left  
* prefer longest matching registered role  
* only treat final hyphen segment(s) as role candidates  
* fail if more than one valid interpretation exists  
* optionally disallow semantic names that end with registered role-like patterns

That is the real hardening.

## **Why dot and hyphen are not symmetrical**

Dot is special because it is already acting as a structural filename separator.

Hyphen is different because it is already part of common semantic naming styles like kebab-case.

So:

* allow dot can be a relatively narrow filename-shape option  
* allow hyphen becomes a broader interpretation contract

## **Best mental model**

Think of this as three separate concerns:

### **1\. Filename shape policy**

What patterns are allowed?

Examples:

* \<semantic-name\>.\<role\>.\<ext\>  
* \<semantic-name\>-\<role\>.\<ext\>

### **2\. Token separator policy**

What characters may separate semantic and role?

Examples:

* .  
* \-

### **3\. Disambiguation policy**

How does the parser decide what the role is when multiple interpretations are possible?

Examples:

* longest registered role wins  
* rightmost match wins  
* ambiguous match \= error

That third part is the most important if hyphen is introduced.

## **In practice for your validator**

A strong way to model it would be something like:

* registry defines allowed filename patterns  
* registry defines separator between semantic and role  
* registry defines role vocabulary  
* interpreter code applies deterministic parsing using that registry  
* ambiguity validator reports collisions or ambiguous suffixes

So yes, your instinct is right that this could be registry-driven, but the real feature is closer to:

* separator customization  
* plus role disambiguation behavior  
* plus possibly ambiguity detection/reporting

not just a mirrored allowHyphen toggle.

## **The main danger case**

If the registry allows both:

* kebab semantic names  
* hyphen role separator  
* multi-token roles

then ambiguity grows fast.

Example:

global-header-build-style.ts

Possible reads:

* semantic global-header, role build-style  
* semantic global-header-build, role style  
* semantic global, role header-build-style if such a role existed

So this only stays safe if the interpretation contract is very explicit and deterministic.

## **Bottom line**

You do not have it wrong.

Your idea is valid, but the right framing is:

* not merely “allow hyphen”  
* but “support configurable semantic/role separators with deterministic disambiguation rules”

That would fit very naturally into the registry/spec direction you’ve been building.

I was thinking more around a different name case like NamingRoleAndCategory-contract.\<ext\>

But what you said about 

registry defines allowed filename patterns

registry defines separator between semantic and role

registry defines role vocabulary

interpreter code applies deterministic parsing using that registry

ambiguity validator reports collisions or ambiguous suffixes

was the registry idea thing. So just the part about allow hyphen was incorrect?

Thought for 14s

Yes — the registry idea was correct. The part that needed tightening was only the way allow hyphen was framed.

For your example:

NamingRoleAndCategory-contract.\<ext\>

that is a different situation from:

semantic-name-role.\<ext\>

because in NamingRoleAndCategory-contract.\<ext\> the semantic portion is not using hyphens internally as its case style. So the parser can read it much more cleanly as:

* semantic name \= NamingRoleAndCategory  
* role \= contract

In that setup, a hyphen separator is perfectly reasonable.

So the correction is:

* not “hyphen is wrong”  
* not “you can’t put this in the registry”  
* but rather: a generic allowHyphen idea is too loose by itself

What you really want is something more like:

* semanticNameCase  
* semanticRoleSeparator  
* roleVocabulary  
* allowedFilenamePatterns  
* deterministic interpretation rules

That way the registry is not saying “hyphens are allowed somewhere.”  
It is saying something more precise like:

* semantic names use PascalCase  
* role separator is \-  
* role must be one of the registered roles  
* filename shape is \<semantic-name\>-\<role\>.\<ext\>

That is much stronger and keeps the code straight.

So in your case, if a custom registry wants to support:

NamingRoleAndCategory-contract.ts

then yes, that fits the registry direction very well.

Where my earlier warning applies is when the semantic naming style itself also uses hyphens, like:

naming-role-and-category-contract.ts

Then the parser needs stronger disambiguation logic, because the same character is doing two jobs.

So the accurate version is:

* your registry-driven pattern idea makes sense  
* allow hyphen was only incorrect if it meant a vague broad toggle  
* it becomes correct again if it is modeled as a specific separator contract tied to filename pattern and interpretation rules

A cleaner name than allowHyphen would probably be something like:

* semanticRoleSeparator  
* roleDelimiter  
* semanticRoleBoundaryToken

That matches what you’re actually trying to control.

So essentially customization commands are where it could warn a user that something wouldn't work as well in the code without updating/forking the code or whatever other issues like role exists for example.

Thought for a couple of seconds

Yes — that is exactly the right place for it.

The customization commands are a natural boundary where the system can say:

* this registry change is fully supported  
* this registry change is valid data but not fully supported by current interpreter/runtime behavior  
* this registry change conflicts with existing contracts  
* this registry change would require code changes, an extension point, or a fork

That is much better than letting the user change registry data freely and only discovering breakage later in normal validation or runtime behavior.

## **Good mental model**

There are really multiple compatibility layers:

### **1\. Registry-valid**

The registry itself is structurally valid.

Example:

* separator field exists  
* role names are well-formed  
* categories are shaped correctly

### **2\. Engine-supported**

The current validator/interpreter actually knows how to honor that configuration.

Example:

* dot separator supported  
* hyphen separator not yet supported  
* custom filename pattern declared but parser only implements default pattern

### **3\. Safe-in-context**

The configuration is technically supported, but likely to create ambiguity or maintenance problems.

Example:

* separator conflicts with chosen semantic case  
* role token overlaps with common semantic suffixes  
* role names introduce disambiguation collisions

### **4\. Contract-compatible**

The configuration does not break other assumptions already present in the system.

Example:

* role exists in filenames but not in built-in registries or policy lookups  
* category removed but downstream validators still depend on it  
* interpreter expects suffix role placement but registry changed role position

## **So yes, customization commands should warn about things like**

* role does not exist  
* role exists but is inactive/deprecated  
* separator is declared but unsupported by interpreter  
* filename pattern is registry-valid but not implemented in parser  
* semantic case \+ separator combination increases ambiguity  
* customization would require extending parser/disambiguation logic  
* customization would require updating built-in registry assumptions  
* customization would require forking if no extension seam exists yet

## **Best way to frame the command results**

It helps to separate result types clearly.

For example:

* accepted — fully supported right now  
* accepted with warnings — valid, but carries ambiguity or compatibility risks  
* rejected — invalid against current contracts  
* requires implementation support — coherent idea, but engine does not yet support it

That last category is especially useful for what you are describing. It avoids flattening everything into just valid/invalid.

## **Example with your separator idea**

If a user configures:

* semantic case \= PascalCase  
* semantic/role separator \= \-  
* filename pattern \= \<semantic\>-\<role\>.\<ext\>

Then customization command could say:

* registry shape valid  
* role separator contract coherent  
* current interpreter does not support \- as semantic/role separator  
* code changes required in filename interpreter and ambiguity checks

That is much more helpful than just failing vaguely.

## **High-ROI architectural takeaway**

The customization pipeline should probably validate against two sources of truth:

* the registry contract  
* the currently implemented engine capabilities

So not just “is this registry well-formed?”  
But also:

* “can the current engine actually execute this registry safely?”

## **That suggests a useful split**

You likely want separate checks such as:

* schema validation  
  Is the customization structurally valid?  
* capability validation  
  Does the current implementation support it?  
* compatibility validation  
  Does it conflict with current built-ins, policies, or parser assumptions?  
* risk/ambiguity analysis  
  Could this create unclear filename interpretation or unstable behavior?

That would make the customization commands much stronger and future-proof.

## **In one sentence**

Yes: customization commands are exactly where the system should detect and report “this registry idea is valid in principle, but the current codebase does not support it yet without implementation changes, extension hooks, or a fork.”

# **Future Ideas**

I had a few other ideas come up for later, not now or anything, I just want to make sure I remember the ideas.

After proving noisier command results (noisiest first can give a fuller picture of how commands can minimize noise later like repo scope essentially evolved from repo to app to doc to validator to system scopes etc) we could prevent that noise by filtering it by confidence or a similar aspect. The idea is essentially a dev runs a command, that command gives the highest confidence answers first, then recommends a list of other commands with broader or different level of results if they want. They could input a choice (Like A, B, C, D etc) or type the command manually for running the command they wanted. Essentially have the validator guide the dev and let them incrementally see and learn commands by how noisy the results could potentially be. Also essentially giving the devs a “depth of results”choice. Highest confidence like an overview, highest to mid confidence, mid to lowest look, and essentially the messiest where confidence doesn’t matter. So they can control how noisy they want it. 

The compat folder part. Could have compat always be visible with at least a readme that explains what it’s for and how to use it. To check for shims and other temporary routines devs tend to do etc. It could have a command to tell in an .md report where those things were potentially found if not currently in the compat folder, or during refractors the shims or whatever else could purposefully be put in that folder. Essentially besides commands it can have its own report capture. Maybe even treat compat as its own validator slice. 

What do you think of those ideas, do they sound objectively realistic?

Yes. Both sound objectively realistic.

The first idea is especially realistic, but I would frame it as a command-orchestration and result-layering feature, not as validator truth itself. Your validator already has the right foundation for that: it is explicitly modular, report-first, scope-based, and already exposes multiple entrypoints and report capture workflows, including narrower and broader scopes like app, docs, validator, and system.   

What makes that idea strong is that it matches how developers actually work. They usually do not want “all possible noise” first. They want the most actionable, highest-signal view first, then a guided path into broader or messier views. That is very realistic.

The important caveat is this: do not make “confidence” fuzzy or AI-ish. In your ecosystem, it would be much better if confidence were deterministic and rule-derived. For example, signal strength could come from explicit factors like scope narrowness, rule certainty, naming parse success, registry certainty, or whether a finding is direct versus heuristic. That would keep it aligned with your structural style instead of turning into hand-wavy scoring.

So conceptually: very realistic.

Architecturally: realistic if treated as a guided presentation layer over stable validator outputs.

Not yet something I would prioritize over slice-boundary convergence, but definitely a real future direction.

The compat idea is also realistic, and arguably even more grounded in your current direction because your tree advisor spec already explicitly describes compat/shim health signals as an advisory diagnostic layer. It already talks about detecting shim-like files, detecting scatter, and recommending a discoverable compat surface when those files exist. 

So having a visible compat/ surface with at least a README is not a stretch at all. That is a very normal and useful pattern because it makes temporary migration infrastructure discoverable instead of invisible or scattered.

Where I would be careful is making compat its own validator slice too early.

A visible compat folder plus reports about shim-like or migration-like files is realistic now.

A dedicated compat validator slice is realistic later, but only once compat has enough distinct rule logic, report semantics, and lifecycle behavior to justify slice ownership.

Right now, based on your current architecture, compat looks more like one of these:

* a tree-advisor diagnostic domain

* a naming/tree/shared structural concern

* a report-capture/reporting surface

It becomes its own slice when it has enough independent logic that you can point to it and say, “this is no longer just a subtype of structural diagnostics; it is its own validator concern.”

So my honest read is:

The guided noise-depth / confidence-layered command flow is realistic and good.

The compat visibility/reporting idea is realistic and very aligned with your current tree-advisor direction.

The only part I would delay mentally is promoting compat into a full standalone slice before the ruleset is large enough to deserve that ownership boundary.

The strongest version of both ideas is the same pattern:

keep core validator outputs deterministic and stable, then add smarter developer guidance and discoverability layers on top.

After working on shim detection, I’m also thinking about making catch-all detection too. Would be great for refactor work.

## **Cross-Reference: Linguistic Foundation**

Lexical Coherence should remain a separate future validator slice, but it may consume Linguistic Foundation identities where useful.

Linguistic Foundation owns reusable linguistic and lexical identity.

Lexical Coherence owns in-file vocabulary coherence.

This means Lexical may reference foundation entries such as shared English lexemes, relation options, support-status values, or technical-domain vocabulary identities, but Lexical must define its own slice-owned evidence treatment for those entries.

Example:

Linguistic Foundation:

  english.and

Lexical Coherence:

  english.and \= low-information or down-weighted token evidence

Narrative:

  english.and \= phrase/clause coordinator

Naming:

  english.and \= semantic-name connector

The shared identity is reusable.

The interpretation remains slice-owned.

Lexical Coherence should not duplicate foundation lexical entries as competing truth. If local copies are needed for standalone execution or package isolation, they should be generated or pinned compatibility projections that record source foundation version and digest.

Lexical Coherence may use Linguistic Foundation for:

* reusable lexeme identities;  
* technical-domain vocabulary identities;  
* relation and modality option identities;  
* support-status and realization-status values;  
* profile compatibility metadata;  
* deterministic vocabulary normalization helpers, if later extracted.

Lexical Coherence still owns:

* token extraction from file content;  
* vocabulary evidence policy;  
* generic bucket vocabulary detection;  
* mixed semantic-family vocabulary detection;  
* catch-all / god-file lexical drift signals;  
* intentional-mix suppression policy;  
* lexical coherence findings;  
* report-only advisory output.

Lexical Coherence should not depend on Narrative for linguistic resources. Narrative may later explain Lexical findings, but Narrative does not perform lexical coherence analysis.

Preferred relationship:

Linguistic Foundation

  provides reusable linguistic / lexical identity

Naming

  provides filename semantic context

Tree

  provides structural and semantic-home context

Lexical Coherence

  analyzes in-file vocabulary coherence

Narrative

  explains Lexical findings to the user when available

This keeps Lexical Coherence aligned with the validator’s deterministic, structural, report-first direction while avoiding duplicate lexical truth across Naming, Narrative, and Lexical.

# **Lexical Coherence Validator Draft**

## **Status**

Draft only.

Recall document for future implementation once the validator suite has matured further.

This is not a commitment to immediate implementation. It is a structured record of the current concept so it can be revisited later with less rediscovery work.

---

## **1\) Purpose**

This document proposes a future validator slice focused on lexical coherence.

In this context, “lexical” means primarily word/token-based signals, not deep programming-structure analysis.

The slice would look for ambiguous ownership vocabulary, generic bucket vocabulary, and mixed semantic-family vocabulary inside file content, using formalized context from other validator slices.

Examples of lexical noise or ambiguity:

* utils

* helpers

* misc

* common

* temp

* general

* manager

* handler

* shared used vaguely rather than semantically

* comments or identifiers that imply “catch-all” or “put various things here”

The intended goal is not style policing.

The intended goal is to detect semantic-boundary blur and ownership ambiguity inside files.

---

## **2\) Why this exists**

Tree and naming can already formalize a large amount of structural meaning:

* naming formalizes semantic names, roles, categories, statuses, and special cases

* tree formalizes structure, clustering, compat/shim context, family/grouping patterns, and intentional pass-through surfaces

A lexical coherence slice would extend that foundation into file content.

Instead of asking:

* “Is this file too big?”

* “Does this file feel like a god module?”

* “Is this code too complex?”

it would ask:

* “Does the vocabulary used inside this file reinforce or blur the ownership boundary already implied by naming and tree?”

* “Is this file using generic catch-all language where stronger family/role identity is expected?”

* “Is this file lexically mixed in a way that conflicts with its role or family context?”

This keeps the idea aligned with the validator’s structural, deterministic, report-first direction rather than drifting into vague code-quality judgment.

---

## **3\) High-level concept**

The lexical coherence slice is envisioned as a cross-slice-aware validator slice, not as detection logic embedded directly in validate:all.

validate:all should remain the runner/orchestrator.

The lexical slice would be runner-adjacent in the sense that it would depend on formalized context from multiple slices, but it would still be its own slice with its own inputs, registries, findings, and report output.

### **Clean ownership model**

* naming slice owns filename semantics and role metadata

* tree slice owns structural/path/family context

* lexical slice owns in-file word/token coherence

* runner owns orchestration and aggregation

---

## **4\) Core detection philosophy**

This slice should remain focused on lexical boundary coherence, not full program semantics.

Primary question:

Does the lexical content of a file align with its formalized semantic identity and structural context?

This is stronger than a generic keyword scan, because the detection is not isolated from context.

It would not merely say:

* “this file contains the word helpers”

It would say something more like:

* “this file is semantically part of family X and role Y, but its lexical content repeatedly introduces generic bucket terms or unrelated family vocabulary that blur its ownership boundary”

---

## **5\) Inputs**

The slice would use several kinds of inputs.

### **A. Formal inputs from existing slices**

From naming:

* semantic names

* parsed roles

* role categories

* role statuses

* special-case classifications

* builtin/custom registry context

From tree:

* family/grouping context

* shared-root context

* lane/role clustering context

* intentionally mixed surfaces

* pass-through boundaries

* compat/shim-related surface context where relevant

### **B. Slice-owned lexical policy inputs**

The lexical slice should own its own registries and policy inputs.

### **C. Generated evidence inputs**

The lexical slice may generate repo-local evidence artifacts derived from current slice outputs and current repository content.

Important distinction:

* reports are observations

* registries are policy

* generated evidence is derived context

These should remain separate.

---

## **6\) Registry / artifact model**

The slice should likely use a three-part model.

### **6.1 Builtin lexical policy registry**

Shipped defaults owned by the lexical slice.

Possible contents:

* generic bucket vocabulary

* ambiguous ownership vocabulary

* suppression-capable roles/categories

* default stopwords

* tokenization rules

* identifier/comment scanning policy

* severity defaults

* lexical-family matching rules

This is the formal baseline.

### **6.2 Custom lexical policy registry**

Repo-local customization layer.

Possible contents:

* project-approved terms that would otherwise look generic

* domain-specific allowlists

* repo-specific family aliases

* approved mixed-vocabulary surfaces

* custom suppressions

* custom stopwords or ignored terms

This should mirror the broader builtin/custom registry model already being established elsewhere in the validator.

### **6.3 Generated lexical evidence manifest**

This is not policy.

This is a derived artifact generated from:

* current naming outputs

* current tree outputs

* resolved registries

* current file scan/token scan

* family vocabulary observations

* known intentional mixed surfaces

Possible contents:

* discovered semantic families

* family token sets

* role-to-expected-vocabulary hints

* intentionally mixed surfaces derived from role/tree context

* token frequency summaries

* lexical-family candidate mappings

This artifact is meant to support lexical analysis without turning observations into source-of-truth policy.

---

## **7\) Commands**

This slice could eventually support commands similar in spirit to registry customization workflows.

### **Possible future commands**

#### **validate:lexical**

Runs the lexical coherence slice using current resolved policy and generated evidence.

#### **lexical:init**

Initializes repo-local lexical customization files and seeds the first generated lexical evidence manifest.

Possible behavior:

* copies builtin custom-template files to repo-local custom area

* creates initial generated lexical evidence manifest

* records lexical registry state if needed

#### **lexical:refresh**

Refreshes generated lexical evidence from current slice outputs and current repository content.

Important:

* should refresh generated evidence

* should not silently overwrite user-owned custom policy unless explicitly requested

---

## **8\) Detection surfaces**

The slice should likely prioritize surfaces in this order.

### **Primary signals**

* identifiers

* exported names

* local symbol names where useful

* imported target names

* filenames / semantic names as contextual anchors

### **Secondary signals**

* comments

* docs inside source files

* explanatory inline prose

Comments should likely be supporting evidence, not the primary detection basis.

Reason:

* comments are noisier

* comments are more conversational

* comments are less stable than identifiers

* comments can easily produce false positives if treated too literally

---

## **9\) Example signal types**

Potential lexical signal classes:

### **A. Generic bucket vocabulary**

Identifiers or comments repeatedly use vague bucket terms:

* helpers

* utils

* misc

* common

* temp

### **B. Family-misaligned vocabulary**

A file formally belongs to one semantic family but repeatedly uses vocabulary associated with unrelated families.

### **C. Mixed lexical ownership**

A file with a narrow role or narrow family boundary lexically behaves like an aggregator or catch-all surface.

### **D. Semantic drift**

The lexical content of the file suggests it has become broader or more generic than its filename/family/role implies.

### **E. Catch-all comment language**

Comments indicate open-ended accumulation:

* “misc helpers”

* “general utilities”

* “random shared logic”

* “put common stuff here”

This should likely be lower-confidence unless reinforced by identifiers or structural context.

---

## **10\) Suppressions and carveouts**

This slice should include suppression logic similar in spirit to current shim-detection hardening.

Some files are expected to be lexically mixed because of their role.

Possible intentionally mixed surfaces:

* host

* wiring

* public entrypoint barrels

* registries

* contracts surfaces in some cases

* compat/pass-through surfaces

* maybe docs/tests/examples depending on final policy

Examples:

A host file may legitimately mention multiple related modules or families because orchestration is its job.

A wiring file may legitimately mention broader surface vocabulary because it composes dependencies.

A public barrel may legitimately expose multiple family names without being treated as lexical blur.

So the lexical slice should support bounded, explainable suppressions such as:

* role-based suppressions

* category-based suppressions

* tree-derived intentional pass-through suppressions

* shared registry-driven allowlists

* surface-aware suppression policies

Important rule:

Suppression should not mean invisibility by default.

The slice may still keep some surfaces observable while suppressing debt-style findings.

---

## **11\) Report semantics**

This slice should remain report-first.

It should emit deterministic findings and summary output like other slices.

Potential report characteristics:

* same scope vocabulary as the suite

* deterministic ordering

* path-normalized output

* stable codes

* explicit details for why lexicality was considered aligned, mixed, generic, or suppressed

Potential details fields:

* matched tokens

* signal sources (identifier, import, export, comment)

* expected family tokens

* conflicting family tokens

* generic bucket matches

* suppression reason

* resolved role/category/status

* evidence-manifest version/digest

---

## **12\) Possible finding families**

Example draft finding concepts:

* LEXICAL\_GENERIC\_BUCKET\_VOCABULARY\_PRESENT

* LEXICAL\_FAMILY\_MIXED\_SIGNAL

* LEXICAL\_ROLE\_BOUNDARY\_BLUR

* LEXICAL\_COMMENT\_CATCHALL\_SIGNAL

* LEXICAL\_INTENTIONAL\_MIX\_SUPPRESSED

* LEXICAL\_FAMILY\_COHERENCE\_OBSERVED

These names are placeholders only.

---

## **13\) Non-goals**

At least in its early form, this slice should not try to be:

* a full NLP system

* a semantic code understanding system

* a true “god module” detector based on behavior

* a complexity analyzer

* an AST-heavy architecture judge

* a comment grammar/style checker

* a self-learning validator that turns past reports into policy truth

* a tool that infers correctness of code behavior

It should stay bounded to deterministic lexical coherence signals.

---

## **14\) Relationship to a future “god module” idea**

This slice may later supplement a broader module-shape or god-module validator, but it should not be assumed to replace one entirely.

Possible future relationship:

* tree detects structural ambiguity

* naming detects filename/role ambiguity

* lexical detects in-file vocabulary ambiguity

* a much later module-shape slice, if ever justified, could detect implementation-boundary collapse using stronger structural/code signals

That future slice should remain separate if it ever exists.

---

## **15\) Language-agnostic potential**

This lexical direction has better language-agnostic potential than deep code-shape analysis.

Why:

* most languages have identifiers

* most languages have comments

* most projects have paths and filenames

* token scanning is easier to adapt cross-language than full semantic parsing

This does not make the slice fully language-independent, but it makes it much more portable than a full god-module detector.

Adapters may still be needed later for:

* identifier extraction differences

* comment syntax differences

* import/export syntax differences

But the conceptual model can remain shared.

---

## **16\) Maturity gating**

This slice should likely remain deferred until several conditions are stronger:

* naming is more mature

* tree signals are more mature

* current shim cleanup/migration work has stabilized

* registry customization patterns are more settled

* cross-slice metadata is easier to consume reliably

In other words, this is a future-facing draft, not a current priority.

---

## **17\) Current recommended direction**

When this concept is revisited, the preferred implementation direction is:

1. keep runner ownership clean

2. keep lexical analysis in its own slice

3. separate builtin policy, custom policy, and generated evidence

4. use naming/tree outputs as formal context

5. support suppression for intentionally mixed surfaces

6. stay report-only at first

7. avoid deep semantic/program-structure analysis in V0

---

## **18\) Summary**

This future slice is best understood as a lexical coherence validator:

* not a general code smell detector

* not a style checker

* not a complexity checker

* not a learning system

It is a deterministic, structural-adjacent, word/token-based slice that checks whether in-file vocabulary reinforces or blurs the ownership boundaries already formalized elsewhere in the validator suite.

---

If you want a tighter version after this, the clean filename would be:

calculogic-validator/doc/ValidatorSpecs/[lexical-coherence-validator-draft.md](http://lexical-coherence-validator-draft.md)

Lexical coherence findings are advisory candidate signals, not final architectural judgments.  
The slice is intended to surface files that merit developer inspection, especially where lexical, naming, and structural signals align on likely ownership blur or catch-all drift.  
Confirmed lexical coherence findings can be reused as refactor-planning aids.  
After developer inspection confirms a reported file is a true catch-all / god-file surface, the finding details can help identify which semantic families, ownership vocabularies, and boundary signals are mixed, making extraction planning more targeted and efficient.  
Primary ROI: reduce debt-review time by deterministically surfacing the small set of files most likely to contain catch-all or god-file drift, so developers do not need to manually inspect large portions of the repository to find likely refactor targets.

## **Input Scope Profiles and Target Filtering**

Lexical coherence should reuse the shared validator scope vocabulary and targeted-run behavior.

Supported scopes:

* repo

* app

* docs

* validator

* system

Default behavior:

* no \--scope input is equivalent to \--scope=repo

Targeted runs:

* supports \--target \<path\>

* supports \--target=\<path\>

* repeatable; union semantics when multiple targets are provided

Filtering contract:

* target filtering is applied after canonical scope discovery

* selected scope remains authoritative

* report scope remains unchanged when filtering is active

* target may be a repo-relative or absolute file/folder path

* existing targets that produce zero in-scope files are valid and should yield deterministic empty results

* nonexistent target paths are deterministic usage errors

Path normalization:

* all reported paths should be repo-relative and normalized to /

Purpose:

* broad repo-scale debt discovery

* focused lexical inspection for a subsystem, folder, or specific candidate file cluster during refactor planning

Could also include detection for potential helpers based of similar convention rules:

For your repo style, the high-ROI version is:

Create a dedicated folder when the logic has a clear owner, a clear role, and an obvious growth path.

Do not create generic catch-all shared/ folders just because two files look similar.

That fits the structure you already established: suite-core lives under src/core/\*\*, while validator-owned slices live in their own roots like naming/ and tree/. 

The pattern I’d use is:

* Suite-wide shared logic: put it under calculogic-validator/src/core/\<semantic-area\>/

* Slice-owned shared logic: put it under \<slice\>/src/\<semantic-area\>/

So for the current work, I would say:

* Yes to a suite-core CLI area, like src/core/cli/

* Yes to naming-owned areas if the duplication is real, like naming/src/cli/ and naming/src/health/

* Not yet to a generic shared/ folder inside slices

Why: shared/ hides responsibility. cli/, health/, registries/, rules/, report/, targets/, those make ownership and future extraction obvious at a glance.

My rule of thumb would be:

Create the folder when all three are true:

1. at least two modules genuinely share the concern

2. the concern has one obvious owner

3. you can predict more files joining that area later

So in your current case:

* src/core/cli/ is justified now

* naming/src/cli/ is justified now

* naming/src/health/ is justified now

* tree/src/cli/ is probably premature unless a second tree-owned CLI surface is about to exist

So the answer is yes to dedicated semantic shared areas, no to generic shared buckets. That preserves the cleanest ownership model for Calculogic.

dedicated semantic-folder approach baked in.

They assume:

* suite-wide shared CLI logic should live in calculogic-validator/src/core/cli/

* naming-owned shared CLI logic should live in calculogic-validator/naming/src/cli/

* naming-owned health logic should live in calculogic-validator/naming/src/health/

That matches the current package direction where suite-core lives under src/core/\*\* and slices own their own roots. 

Additions to add to draft:

You can drop this straight into the draft as a new section (or append to 9/12/17).

\*\*\*

\#\#\# Lexical sub-signals within one slice

The lexical coherence slice is a \*\*single slice\*\* with multiple specialized signal classes (finding families) inside it, not a set of separate “sub-slices.”

All lexical coherence findings answer the same core question:

\> Does the lexical content of a file reinforce or blur the ownership boundaries already formalized by Naming and Tree?

Within that one slice, different finding families focus on different cross-cutting themes:

\- Generic bucket vocabulary and helper drift  
\- Determinism and ordering language coherence  
\- Family-aligned vs family-misaligned vocabulary  
\- Catch‑all comments and ownership blur

Each of these is a \*\*lexical signal class\*\*, not its own slice.

\#\#\#\# Generic bucket / helper drift signals

One lexical signal class focuses on \*\*catch‑all vocabulary and helper drift\*\*, especially where it conflicts with Naming/Tree evidence.

Examples:

\- Identifiers and comments repeatedly using vague terms:  
  \- \`helpers\`, \`utils\`, \`misc\`, \`common\`, \`temp\`, \`general\`, \`manager\`, \`handler\`  
  \- \`shared\` used as a generic bucket rather than a specific semantic-family or concern lane  
\- Files whose semantic family and role (from Naming)\[1\]  
  \- suggest a narrow, well-defined responsibility  
  \- but whose in-file vocabulary reads like a shared, cross-cutting dumping ground  
\- Folders already treated by Tree as \*\*weak or anti-pattern structural-home signals\*\* (e.g. \`utils\`, \`helpers\`, \`misc\`, \`shared\`)\[1\]  
  \- where in-file vocabulary reinforces the same catch‑all behavior inside individual files

Lexical coherence does \*\*not\*\* decide folder structure or Tree policy on its own. It contributes advisory findings such as:

\- “This file’s lexical content behaves like a generic shared helper surface, but Naming and Tree classify it as a narrow semantic family/role.”  
\- “Generic helper/bucket vocabulary is accumulating in a structurally narrow context.”

These findings are intended as \*\*candidate refactor signals\*\*, especially when:

\- Naming says the file belongs to semantic family X, role Y.\[1\]  
\- Tree says the folder has a specific home, not a generic \`shared\` bucket.\[1\]  
\- Lexical content behaves like a catch‑all helper or shared surface.

\#\#\#\# Determinism and ordering language coherence

Another lexical signal class focuses on \*\*deterministic pipeline language\*\*, especially around validation, normalization, and ordering.

The validator and engine specs already treat deterministic order, normalization, and validation as foundational:\[2\]\[1\]

\- Import pipelines: parse → validate shape → normalize/canonicalize → validate invariants → compile/resolve → emit canonical internal representation.\[2\]  
\- Export pipelines: start from canonical IR → normalize (idempotent) → serialize with canonical ordering → emit versioned artifacts.\[2\]  
\- Core rules: runtime normalization must not create new meaning; registries define policy truth; observed evidence does not become policy automatically.\[2\]\[1\]

Lexical coherence can surface misaligned language such as:

\- Comments or identifiers that suggest “sort then validate” where the intended pattern is “validate then sort deterministically.”  
\- Mixed vocabulary around canonical/normalized/deterministic order that contradicts engine/validator pipeline semantics.  
\- Inconsistent wording for the same deterministic pipeline across files (e.g. \`normalizeThenValidate\` vs \`validateAndNormalize\` vs \`validateThenSortCanonical\`), especially where engine docs define a preferred sequence.\[2\]

These findings do \*\*not\*\* enforce behavior themselves. They highlight \*\*lexical drift from the deterministic model\*\*, for example:

\- “This comment/identifier sequence suggests a different validate/normalize/sort order than the engine’s canonical pipeline.”  
\- “Deterministic ordering language is inconsistent with the documented import/export pipeline in this context.”

\#\#\#\# Why these remain signals, not sub-slices

Reasons to keep these as \*\*signal families inside one lexical slice\*\* instead of separate sub-slices:

\- Ownership clarity:  
  \- The slice boundary is already a core ownership concept; each slice has its own inputs, registries, commands, and findings.\[1\]  
  \- Naming owns filename semantics; Tree owns structure; Lexical owns in-file word/token coherence.\[1\]  
  \- Splitting lexical themes into separate slices would blur that clean boundary.

\- Shared policy and evidence:  
  \- Generic bucket detection and determinism language coherence both rely on the same:  
    \- Builtin lexical policy registry (bucket vocabulary, determinism phrases, stopwords, etc.).\[1\]  
    \- Custom lexical registry for repo-specific allowlists and domain terms.\[1\]  
    \- Generated lexical evidence manifest (token sets, family vocab, role→expected vocabulary hints).\[1\]  
  \- Keeping them in one slice lets all signals share the same policy/evidence infrastructure.

\- Cross-slice context:  
  \- Both signal classes consume the same Naming and Tree outputs (roles, categories, families, structural homes, weak/anti-pattern signals, whole-placement confidence).\[1\]  
  \- One lexical slice can reuse those bridges consistently rather than duplicating cross-slice wiring.

\- Report semantics:  
  \- validate:lexical can remain one command with multiple \`LEXICAL\_\*\` finding codes:  
    \- \`LEXICAL\_GENERIC\_BUCKET\_VOCABULARY\_PRESENT\`  
    \- \`LEXICAL\_FAMILY\_MIXED\_SIGNAL\`  
    \- \`LEXICAL\_ROLE\_BOUNDARY\_BLUR\`  
    \- \`LEXICAL\_DETERMINISM\_LANGUAGE\_DRIFT\` (or similar)  
    \- \`LEXICAL\_COMMENT\_CATCHALL\_SIGNAL\`  
    \- \`LEXICAL\_INTENTIONAL\_MIX\_SUPPRESSED\`\[1\]  
  \- Deterministic ordering, scope vocabulary, path normalization, and stable codes stay consistent across all lexical findings.\[1\]

\- Non-goals and maturity:  
  \- Lexical coherence stays bounded to deterministic lexical signals, not full NLP or semantic analysis, and remains advisory/report-first.\[1\]  
  \- It complements Tree’s weak/anti-pattern structural-home signals and any future module-shape or “god module” slice, instead of replacing them.\[1\]

In short:

\- \*\*Yes\*\* to multiple lexical signal families (generic helpers, determinism language, family alignment, etc.) in one slice.  
\- \*\*No\*\* to splitting them into separate lexical sub-slices; the slice boundary remains the unit of ownership and orchestration.

If you hand this to ChatGPT later, the concrete hooks are:  
\- new \`LEXICAL\_\*\` finding families,  
\- explicit “determinism language coherence” examples tied to the engine pipeline,  
\- and the “helpers/shared” signals lined up with Tree’s weak/anti-pattern structural-home vocabulary.\[2\]\[1\]

Would you rather have this inserted as its own numbered section (e.g., “19) Lexical signal families”) or woven into 9, 12, and 17 where you already talk about signal types and non-goals?

Sources  
\[1\] Calculogic-Validator-Living-document.pdf https\://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/142915313/d4f63c3c-2409-443d-be47-978e549d6c19/Calculogic-Validator-Living-document.pdf  
\[2\] Engine-API-Living-Doc-Calculogic.pdf https\://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/142915313/8eb6a2fa-e614-4da8-8e39-cb4607a79a97/Engine-API-Living-Doc-Calculogic.pdf

Yes, it fits, and your existing draft already has a natural place for it.

The behavior you just saw is essentially a \*\*lexical–structural coherence issue in a render view\*\*: the glyphs and bars are lexical tokens that claim one structure, while the underlying \`occurrenceRecords\` encode another. That’s very close in spirit to what your draft already calls “lexical coherence” (word/token signals reinforcing or blurring ownership boundaries).

Here’s how I’d fold it in.

\#\# How it maps to the current draft

You already define lexical coherence as checking whether “the vocabulary used inside this file reinforces or blurs the ownership boundary already implied by naming and tree.” That vocabulary doesn’t have to be only English words; for Structural Addressing it includes:

\- Branch glyphs (\`├─\`, \`└─\`),    
\- Continuation bars (\`│\`),    
\- Address markers (\`A:\`, \`1:\`, etc.).  

When last‑sibling detection is wrong, those lexical tokens misrepresent structure:

\- The \*\*renderedTree text says\*\* “this is the last sibling” (lexical claim).    
\- The \*\*\`occurrenceRecords\` say\*\* “this node has later siblings at the same depth” (structural evidence).  

That’s exactly the sort of “lexical representation lying about structural truth” that your draft is concerned with.

\#\# A concrete way to add it

I’d add a small, self‑contained subsection, something like this:

\*\*\*

\*\*19) Structural-render lexical coherence\*\*

Lexical coherence does not apply only to prose identifiers and comments; it also applies to structural renderings such as tree drawings and address markers.

In the Structural Addressing context, branch glyphs, continuation bars, and display markers are lexical tokens that claim a particular parent/child/sibling structure. For example:

\- \`├─\` and \`└─\` communicate whether a node has later siblings.    
\- Vertical bars communicate whether deeper descendants are still continuing under a given ancestor.  

If these tokens are derived from incorrect structural assumptions (for example, treating the “next preorder record” as the next sibling instead of respecting subtree boundaries), the rendered tree becomes lexically incoherent with respect to the underlying \`occurrenceRecords\`. The textual tree then misleads developers about:

\- whether siblings still exist at a given depth,    
\- which branches are “open” or “closed,”    
\- and how children are grouped under a parent.  

Lexical coherence should treat such cases as signals that:

\- the rendered view is not a faithful inspection of the addressed snapshot;    
\- branch glyph logic may need correction;    
\- and any higher‑level conclusions drawn from the rendered tree require caution until the lexical/structural mismatch is resolved.

This signal class remains advisory: it does not re‑own Structural Addressing or Tree reasoning, but it can flag files or views where lexical representation of structure is likely to mislead refactor planning.

\*\*\*

That keeps it firmly in “lexical evidence about structure,” not in “Tree owns this” or “Structural Addressing owns diagnostics.” It also lines up with your other note about determinism/order language: the rendered tree must be a deterministic, faithful view over the same occurrence data, or its lexical output is suspect.

If you like that direction, I’d append it after section 18 as “19) Structural-render lexical coherence” so you preserve your existing numbering and keep all the lexical signal-family discussion clustered near the end.

Sources

Lexical coherence should account for more than consistent naming. It should include the surrounding meaning systems that make platform language reliable, searchable, and architecturally useful: lexical precision, semantics, pragmatics, ontology, taxonomy, epistemics, and pedantic distinction checks.

The goal is to determine whether terms are being used consistently, whether they preserve the correct meaning, whether that meaning holds in the current workflow, whether the concept deserves to exist as a distinct platform object, where it belongs in the concept hierarchy, how confident the system is in that interpretation, and whether the distinction is actually useful or merely over-modeled.

This matters for the platform semantic search system because search should not only match words. It should resolve concepts, aliases, boundaries, related terms, confidence levels, and architecture-relevant distinctions. A search for “validator,” “validation rule,” “checker,” or “validation result” should understand which terms are equivalent, which are related, and which must remain separate because they imply different ownership, behavior, routing, or outputs.

\#\# Candidate Roles for Consideration

\#\#\# constants  
Status: candidate / do not activate yet

Reason it came up:  
\- Structural Addressing V0 needed centralized exported values for profile ids, bridge output ids, render view ids, marker strategies, formats, and defaults.

Possible meaning:  
\- Reusable immutable symbolic values used across implementation files.

Concern:  
\- May describe implementation shape rather than dominant responsibility.  
\- May overlap with \`knowledge\`, \`config\`, \`ids\`, \`tokens\`, \`registry\`, and \`settings\`.  
\- Could become a dumping-ground role if activated too early.

Current decision:  
\- Do not add as active role for now.  
\- Prefer existing roles when the dominant responsibility is clearer:  
  \- \`knowledge\` for static/declarative reference data  
  \- \`config\` for configurable options/setup policy  
  \- \`ids\` for stable identifiers  
  \- \`tokens\` for reusable lexical/design/semantic symbols  
  \- \`registry\` for canonical registered data  
  \- \`settings\` for behavior-tuning values

# **Unrelated:** 

Needs moved to a better suited document

A: calculogic-validator/  
1├─ LICENSE  
2├─ README.md  
3├─ package.json  
A├─ doc/  
│  A├─ ConventionRoutines/             \# validator-operationalized conventions only  
│  B├─ ValidatorSpecs/                 \# specs that are package-owned (runner/tree advisor/etc.)  
│  C└─ Indexes/                        \# optional: “where to find things” maps  
B├─ bin/                               \# suite-level CLIs (entrypoints)  
│ 1 ├─ calculogic-validate.mjs  
│  2├─ calculogic-validate-naming.mjs  
│  3└─ calculogic-validator-health.mjs  
C├─ scripts/                           \# suite-level workflows (thin orchestration)  
│  1├─ validate-all.mjs  
│  2├─ validate-naming.mjs  
│  3├─ validator-health-check.host.mjs  
│  4├─ report-capture-verify.mjs  
│  5└─ report-capture-summarize.mjs  
D├─ src/                               \# suite-core only (suite-level infra \+ compat boundary)  
│ 1 ├─ index.mjs  
│  2├─ validator-config.schema.json      \# canonical validator config schema authority  
│  A├─ core/  
│  │  1├─ repository-root.logic.mjs  
│  │  2├─ npm-arg-forwarding-guard.logic.mjs  
│  │  3├─ validator-exit-code.logic.mjs  
│  │  A├─ cli/  
│  │  │  1├─ validator-cli-output.logic.mjs  
│  │  │  2├─ validator-cli-scopes.logic.mjs  
│  │  │  3├─ validator-cli-targets.logic.mjs  
│  │  │  4└─ validator-cli-usage.logic.mjs  
│  │  4├─ validator-report.contracts.mjs  
│  │  5├─ validator-report-meta.logic.mjs  
│  │  6├─ validator-runner.logic.mjs  
│  │  7├─ validator-registry.knowledge.mjs  
│  │  8├─ validator-scopes.runtime.mjs  
│  │  9├─ validator-root-files.knowledge.mjs  
│  │  10├─ source-snapshot.logic.mjs  
│  │ B └─ config/  
│  │     1├─ validator-config.contracts.mjs  
│  │     2├─ validator-config.logic.mjs  
│  B├─ registries/  
│  │  A└─ \_builtin/  
│  │     1└─ scope-profiles.registry.json  
│  C└─ compat/                         \# SHIMS ONLY (policy-bound)  
│     └─ (temporary files only)        \# e.g. old-path re-exports during refactor  
E├─ test/                              \# suite-core tests \+ suite integration tests  
│  A├─ core/                           \# runner/config/report/scope tests  
│  B├─ integration/                    \# validate-all.targets.integration, etc.  
│  C├─ fixtures/                       \# suite-wide fixtures (only if truly shared)  
│  D└─ compat/                         \# optional: tests that assert shims are tracked/overdue/etc.  
F├─ tree/                              \# tree validator scope root (mini-scope)  
│  1├─ README.md                       \# optional (what lives here)  
│  A├─ scripts/                        \# optional (suite scripts can delegate here)  
│  B├─ src/  
│  │  1├─ tree-structure-advisor.host.mjs  
│  │  2├─ tree-structure-advisor.wiring.mjs  
│  │  3├─ tree-structure-advisor.logic.mjs  
│  │  4├─ tree-structure-advisor.contracts.mjs  
│  │  5└─ tree-shim-detection.logic.mjs  
│ C └─ test/                           \# optional tree-only tests (if split from suite tests)  
G├─ naming/                            \# naming validator scope root (mini-scope)  
│  1├─ README.md                       \# optional (what lives here)  
│  A├─ scripts/                        \# optional (suite scrits can delegate here)  
│  │  1└─ validate-naming.mjs  
│  B├─ src/  
│  │  1├─ naming-validator.host.mjs  
│  │  2├─ naming-validator.wiring.mjs  
│  │  3├─ naming-validator.logic.mjs  
│  │  4├─ naming-validator.contracts.mjs  
│  │  A├─ cli/  
│  │  │ 1 ├─ naming-cli-args.logic.mjs  
│  │  │  2├─ naming-cli-runner.logic.mjs  
│  │  │ 3 ├─ naming-cli-usage.logic.mjs  
│  │  │  4└─ naming-report-builder.logic.mjs  
│  │  B├─ health/  
│  │  │  1├─ naming-health-check.logic.mjs  
│  │  │  2└─ naming-health-check.host.mjs  
│  │  C├─ registries/                  \# \*.knowledge.\*  
│  │  │  A└─ \_builtin/  
│  │  │     1├─ roles.registry.json  
│  │  │     2└─ reportable-extensions.registry.json  
│  │  D└─ rules/                       \# \*.logic.\*  
│ C └─ test/  
│     1├─ naming-validator.test.mjs  
│    2 ├─ naming-validator-scope-contract.test.mjs  
│    3 ├─ naming-missing-role.test.mjs  
│     A└─ fixtures/                    \# naming-only fixtures (if any)  
H└─ tools/  
   A└─ report-capture/  
      1├─ package.json  
      A└─ src/  
         1├─ report-capture.host.mjs  
        2 ├─ report-capture.logic.mjs  
        3 ├─ report-capture.contracts.mjs  
        4 └─ report-capture.knowledge.mjs

Readability pass on runtime boundary tests

small nit I’d note is that `toCaseRulesRuntime(...)` now owns the kebab-case regex directly

[naming-runtime-converters.logic](https://github.com/HCAToolkit/Calculogic_React_App/blob/main/calculogic-validator/naming/src/naming-runtime-converters.logic.mjs)

. That is acceptable for this bounded slice, but later you may want to decide whether the pattern constant belongs in the converter, the rule helper, or a tiny shared case-policy utility so there is one obvious home for style-to-pattern compilation. It is not a problem right now, just the next clarity question that could surface if case styles expand. I would only move it later if case-style support starts expanding enough that style-to-pattern compilation becomes its own reusable concern across multiple files or slices. Until then, extracting it earlier would likely add indirection without much return. 03/09/26  
