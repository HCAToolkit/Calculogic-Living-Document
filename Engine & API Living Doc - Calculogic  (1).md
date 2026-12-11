# Foundational and Repo-Specific Concern system

This document governs all front-end and interaction logic across Calculogic’s ecosystem. It treats the interface as its own concern layer within the larger Calculogic Repository collection.

# 0\. Universal Foundation (Applies to every repo)

### 0.A Terminology Note – Metaphorical Layer Model

The concern terms Build, Logic, Knowledge, Results, and Style are metaphorical programming concerns, not literal framework layers or file types.

They describe what a part of the system is responsible for, not how or in what technology it is written.

| Term | Metaphorical meaning | Typical manifestation |
| ----- | ----- | ----- |
| Build | The structural definition – what exists and where it lives. | JSX/TSX markup, HTML structure, component skeletons. |
| Logic | The behavior layer – how state changes, how users interact. | Hooks, stores, event handlers, routing, validation. |
| Knowledge | The informational reference – what names, labels, or constraints mean. | Constants, schemas, localization files, documentation maps. |
| Results | The derivative or output – what the system produces or reports. | Rendered summaries, exports, analytics views. |
| Style | The visual expression – how something looks or feels within its concern. | CSS, theme tokens, transitions. |

Purpose: This model provides a semantic separation of responsibilities across any language or stack (React, PHP, Python, etc.).

A repo may implement these concerns with different file types (.tsx, .css, .ts, .json, etc.), but the conceptual boundaries remain identical.

All subsequent references to Build, Logic, Knowledge, Results, and Style in this document use this metaphorical model, regardless of implementation language or repository.  
---

## 0.1 Canonical Flow

Build → Logic → Knowledge → Results

Style is contextual, not a top-level stage: Build → Style, Results → Style.

Reasoning: Creation precedes behavior; behavior is informed; outcomes are derived. Style modifies appearance of what already exists in its stage.

## 0.2 Purity Per Layer

* Build: Structure only (containers, anchors, slots). No state, no data fetch.

* Logic: State, interaction, orchestration. No layout, no copy decisions.

* Knowledge: Labels, lexicon, schemas, constraints, a11y copy. No rendering or behavior.

* Results: Derived output, analytics, exports. No mutation of source state.

* Style (contextual): Visual treatment and non-structural spacing for the current stage only.

## 0.3 Directionality & Attachment

* Directional dependencies: Build → (Style/Logic) → Results, Knowledge informs all. No upward references.

* Attachment-only: Non-source layers attach to declared anchors; they do not create or reorder structure.

* Monotonic diffs: downstream layers may add presentation or data but may not reorder, remove, or reshape structures created by Build.

## 0.4 Cross-Cutting Extensions (Apply inside the layers above)

* DnD: Handles/zones declared in Build; lifecycle/constraints in Logic; a11y copy in Knowledge; visuals in Style; finalized order viewable in Results.

* Accessibility: Keyboard parity, focus order, and WAI-ARIA roles/announcements; copy in Knowledge; visuals in Style; behavior in Logic.

* Routing/Deep-Linking: Logic only; no structural mutation.

* Autosave/Sync: Logic orchestration; copy in Knowledge; confirmations in Results; visuals in Style.

* Error/Empty/Loading: Behavior in Logic; copy in Knowledge; visuals in Style.

* Theming/Tokens: Style-scoped; no structural effects.

* i18n/L10n: Knowledge-managed strings/units; never embedded in Logic.

* Performance: ≤200 ms transitions; transform/opacity animations; ≤16 ms/frame interaction targets.

* Telemetry (read-only): Results displays metrics only; no behavioral feedback loops.

## 0.5 Minimal Provenance (for any concern entry)

Record a title, one-sentence description, and provenance pointer to this doc section (e.g., “Foundation §0.2”). No additional schema is required here.

Terminology bindings: When this document references “anchors,” it means stable public selectors (e.g., data-anchor="…") created by Build and targeted by other concerns.  
---

# 1\. Repo Scope Declaration (This Repository)

Repository: Interface

Scope: All front-end and interaction logic for Calculogic. Treats the interface as its own concern layer within the larger Calculogic collection. Inherits Universal Foundation §0 without modification.

---

# 2\. General Concerns (Interface Repository)

## 2.1 Build

Definition: Presentation of structure and/or input structure; declares anchors, containers, slots, and (if applicable) drop topology (zones and allowed positions).

May: Create DOM structure, expose data-anchor hooks.

May not: Hold state machines, fetch data, decide copy.

Minimal entry:

* Title: Build

* Description: Declares interface structure, anchors, and drop topology; no behavior.

* Provenance: Foundation §§0.2–0.3

## 2.2 Build → Style

Definition: Stylization of declared structure/input; non-structural spacing, color, typography, motion discipline.

May: Theme tokens, padding/margins inside declared regions, focus/hover states.

May not: Create new regions, reorder layout, inject behavior.

Minimal entry:

* Title: Build Style

* Description: Visual styling of Build structures; no structural changes.

* Provenance: Foundation §0.2

## 2.3 Logic

Definition: Interaction/state (routing, validation, DnD lifecycle, debounce, undo/redo).

May: Orchestrate drag/drop, selection, navigation; maintain UI state; enforce constraints.

May not: Create layout; embed copy.

Minimal entry:

* Title: Logic

* Description: State and interaction orchestration (incl. DnD); no layout or copy.

* Provenance: Foundation §§0.2, 0.4

## 2.4 Knowledge

Definition: Internal documentation maps, labels, lexicon, schemas, constraints, a11y strings, i18n.

May: Provide display text, units, formats, ARIA announcements, constraint schemas.

May not: Render UI; manage runtime state.

Minimal entry:

* Title: Knowledge

* Description: Lexicon, schemas, constraints, and a11y copy; no rendering/behavior.

* Provenance: Foundation §0.2

## 2.5 Results

Definition: Presentation of output structure: summaries, tables, charts, exports.

May: Render derived data; show diffs/audits of committed state.

May not: Mutate source state; perform business logic beyond local formatting.

Minimal entry:

* Title: Results

* Description: Derived outputs and exports; read-only w.r.t. source state.

* Provenance: Foundation §0.2

## 2.6 Results → Style

Definition: Styling of output visuals (cards, rows, charts) with non-structural spacing and visual encodings.

May: Theme outputs; highlight changes.

May not: Add regions; introduce interactions not provided by Logic.

Minimal entry:

* Title: Results Style

* Description: Visual styling of output presentations; no structural/behavioral changes.

* Provenance: Foundation §0.2

---

# 3\. Concern Interaction Rules (Interface)

1. Tabs: Fixed order Build → Logic → Knowledge → Results.

2. Hover discovery: Only for tabs with sub-views (Build, Results); keyboard/touch equivalents required.

3. Breadcrumbs: Inside an active tab use Tab/ → SubView/; clicking the tab name returns to the tab’s default sub-view.

4. DnD:

   * Build declares handles/zones/slots.

   * Logic manages lifecycle/constraints/undo.

   * Knowledge holds ARIA phrases and constraint schemas.

   * Style reflects state classes (dragging/over/invalid) without structural changes.

   * Results reflects committed order/history.

---

# 4\. Acceptance Checklists

## 4.1 Build

* Anchors present; default render works without Logic.

* Drop topology (if any) declared; no side effects.

## 4.2 Logic

* Keyboard/mouse/touch parity; Esc cancels; undo/redo consistent.

* No layout creation or copy decisions; transitions ≤ 200 ms; transform/opacity only; target 16 ms/frame during interactions.

## 4.3 Knowledge

* All strings, units, and ARIA announcements externalized.

* Constraint schemas resolvable; no hard-coded labels in Logic.

## 4.4 Results

* Outputs deterministic from current state; exports reproducible.

* No mutation of source state.

## 4.5 Style (Build/Results)

* Non-structural spacing and theming only; WCAG-compliant contrast/focus.

* Visual states driven by classes/data-states set by Logic.

---

# 5\. Versioning & Provenance

* Treat §0 Universal Foundation as a charter; changes require a version bump and summary note.

* Each concern entry includes a title, one-sentence description, and provenance pointer (e.g., “Interface Doc §2.1”).

* Code headers should reference the corresponding section:

/\*  
 \* Concern: Build  
 \* Repo: Interface  
 \* Spec: Interface Doc §2.1 (Foundation §§0.2–0.3)  
 \*/  
---

# 6\. Ready-to-Fill Stubs (Examples)

2.1.1 Tab Navigation — Build  
Title: Tab Navigation  
Description: Top-level movement across tabs with hover previews and in-tab breadcrumb.  
Provenance: §2.1, Foundation §§0.2–0.3

2.1.2 Tab Navigation — Build Style  
Title: Tab Navigation Style (Build)  
Description: Visual styling for tab row and breadcrumb in Build; non-structural.  
Provenance: §2.2

2.3.1 Tab Navigation — Logic  
Title: Tab Navigation Behavior  
Description: Hover/focus preview; route on click; header click returns to default.  
Provenance: §2.3, Foundation §0.4 (Routing, A11y)

# 7\. Pitfalls (Common Failure Modes)

## 7.1 Cross-Concern Leaks

* Logic in Build/Style: Event handlers, validation, or state hooks inside .tsx that defines structure, or CSS that encodes behavior.

* Copy in Logic: Hard-coded labels, ARIA strings, or messages inside stores/handlers.

* Layout in Logic: Reordering DOM or injecting containers from event handlers instead of Build.

* Structure in Style: Creating new regions (e.g., grids) that weren’t declared by Build.

## 7.2 Directionality Breaks

* Upward references: Lower layers importing and mutating “higher” concerns.

* Results mutating state: “Quick edits” in Results that bypass Logic’s constraints and history.

## 7.3 DnD Anti-Patterns

* Undeclared zones/handles: Drag targets that aren’t defined by Build anchors.

* No keyboard parity: Pointer-only DnD without focus/announce flows.

* Layout thrash: Drag visuals causing reflow; not using transforms.

## 7.4 Accessibility / i18n Gaps

* ARIA hard-coded in TSX/Logic: Missing centralization in Knowledge.

* Hover-only discovery: No focus/touch equivalents for menus/previews.

* Mixed locales: Strings embedded across files instead of Knowledge.

## 7.5 Performance / Motion Issues

* Long transitions: \>200ms on core interactions.

* Janky frames: Recalculating layout on drag/scroll instead of transform/opacity.

* Coupled renders: Logic updates causing unrelated subtree rerenders.

---

# 8\. Compliance Checklists

## 8.1 Per-Concern Compliance

### Build

* Declares structure/anchors/slots (and DnD zones/handles if applicable).

* No state management, data fetch, or event handlers.

* Default render works with Logic disabled.

### Build → Style

* Only visual theming and non-structural spacing.

* No new layout regions or reordering.

* Motion ≤ 200ms; transform/opacity only.

### Logic

* Owns interaction/state (routing, validation, DnD lifecycle).

* No layout creation or copy decisions.

* Keyboard/mouse/touch parity; Esc cancels; undo/redo consistent.

* Drag visuals set via state classes (no direct DOM reshaping).

### Knowledge

* All labels/help/ARIA/i18n strings centralized here.

* Constraint schemas (DnD rules, validation) defined here.

* No rendering or runtime state.

### Results

* Renders derived outputs/exports only; no writes to source state.

* Deterministic outputs; exports reproducible.

* Diffs/audits visible (if applicable).

### Results → Style

* Themes outputs; highlights changes non-structurally.

* No interactive behavior added; no new regions.

## 8.2 Cross-Cutting Extensions

### DnD

* Build: data-anchor for drag-handle / drop-zone declared.

* Logic: start/over/cancel/commit lifecycle; constraints enforced; 16ms frame target.

* Knowledge: ARIA announcements \+ constraint schema present.

* Style: is-dragging / is-over / is-invalid classes styled only.

* Results: Committed order/history visible; no mutation during view.

### Accessibility

* Focus order, roles, labels, announcements covered.

* Hover discovery has keyboard/touch equivalents.

* Contrast and focus states meet WCAG.

### Routing / Deep-Linking

* Route changes handled in Logic; no structural mutation.

* Breadcrumb rules consistent; tab header returns to default sub-view.

### Autosave / Sync

* Orchestrated in Logic; non-blocking UI.

* Copy in Knowledge; confirmations/alerts surfaced (Results if needed).

### Performance

* Transitions ≤ 200ms; no layout thrash on interaction.

* Render scope minimized; memoization where appropriate.

---

# 9\. PR Review Rubric (Quick Audit)

* Boundary check: Files import only what their concern allows (e.g., Build does not import stores; Style does not import Knowledge directly).  
* Anchors present: Build exposes stable data-anchor for cross-layer attachment.

* Strings centralized: No user-visible text or ARIA in Logic/TSX—must come from Knowledge.

* State discipline: Results is read-only; Logic owns all interaction and persistence flows.

* DnD parity: Keyboard \+ pointer flows; ARIA announcements verified.

* Motion/perf: Animations compliant; interaction frames smooth.

---

# 10\. Enforcement Hooks (Optional)

* ESLint rules: forbid Knowledge imports in Style; forbid store imports in Build.

* Unit tests: Results renders remain pure (snapshot/prop-based).

* A11y tests: Axe/Playwright checks for roles, labels, focus traps.

* Perf tests: Interaction traces for drag/scroll.

### 11\. Foundational Consistency Clause

All repositories in the Calculogic ecosystem inherit, and must comply with, the Universal Foundation (§0) and Metaphorical Layer Model (§0.A). Repository-specific documents may extend or specialize their General Concerns, but cannot redefine the fundamental flow, purity, or directionality principles outlined here. This ensures consistent interpretation of concerns and long-term maintainability across the ecosystem.

Document Status: Living technical specification — changes to §0 require multi-repo alignment and version bump.

### **A) Engine & API (Living)**

* 1\. Manifest & AST: Catalog vs. Composition; invariants; idempotence.

* 2\. Init & Execution Order: dependsOn, topo sort, lifecycle hooks.

* 3\. Storage & API: persistence model, auth, RLS, sync with editor.

* 4\. Observability: drift detection, status surface, auto-doctoring.

* 5\. Versioning/Lineage: immutable versions, snapshots, rollbacks.

* 6\. Portability: target-agnostic outputs, adapter boundary.

* 7\. SDK Surface: runtime API signatures (load/evaluate/lookup).  
* 8\. Cost & Tiering: cost classes, quotas/units, job lanes, retention/TTL, caching policy.

---

## **Boundaries between the docs**

* Interface doc \= how authors build and what the editor guarantees.

* Engine/API doc \= how the AST runs, stores, and reports.

* Plugins doc \= how third parties extend atoms/adapters/exporters safely.

# How the engine works

The MVP engine runtime interprets Calculogic IR (serialized as JSON) using the Atomic Catalog and plugin registries, producing a safe view model the Interface can render with atomic components, while executing logic in a capability-restricted sandbox during published form/quiz runs and results viewing.

## **Calculogic Engine & Builder – Implementation Overview**

### **0\. Relationship: Builder Interface ↔ Engine**

* Builder Interface

  * A visual editor that creates and edits JSON IR (the Configuration objects).

  * Users drag, drop, and configure fields; the Builder emits and updates structured JSON.

* Engine

  * Reads the JSON IR produced by the Builder.

  * Validates it against the rules (schema \+ invariants).

  * Makes it executable inside the Builder (live behavior, preview, calculations).

  * Can export either:

    * Canonical JSON (IR) for storage/sharing, or

    * Code/structures for a specific target language/runtime (e.g. TypeScript \+ React, or other languages later).

In short: the Builder is the IR editor, and the Engine is the IR validator \+ runtime \+ compiler.

---

## **Phase 1 – Data Model: JSON Intermediate Representation (IR)**

The first step is to encode Calculogic’s logic as a strict, machine-checkable data model.

1. Configuration schema

    Implement a JSON schema for a single Configuration object.

    Each Configuration has six root concerns:

   * build          – structural layout and nodes (containers \+ atoms)

   * BuildStyle      – styling / layout for the Build concern (Build/Style)

   * logic          – the Logic (Workflow) concern

   * knowledge      – shared data, traits, constants, maps

   * results        – derived outputs, scores, summaries

   * ResultsStyle    – styling / layout for Results (Results/Style)

2. The schema enforces:

   * Required/optional fields per concern.

   * Allowed node types (containers, atoms, references).

   * Basic type checks for properties.

3. ID conventions & namespaces

    Implement strict, namespaced ID rules for all entities:

   * Atoms: e.g. atom::checkbox.base, atom::text.title

   * Containers: e.g. ctr::section.intro, ctr::group.motivations

   * Knowledge entries: e.g. kb::traits.empathy, kb::scale.likert5

   * Logic blocks: e.g. logic::if.motivationSelected, logic::compute.scoreE1

4. Requirements:

   * IDs must be globally unique within a Configuration.

   * IDs must follow predictable patterns so tools can filter by prefix (e.g. atom::).

5. Cloning & origin tracking

    Implement cloning logic for when the Builder Interface instantiates an atomic component from a catalog:

   * When the user selects an atomic template:

     * Create a new instance with a new unique id.

     * Preserve originId referencing the original template.

   * This allows:

     * Backtracking: knowing which template an instance came from.

     * Safer upgrades/migrations later (comparing originId to updated templates).

---

## **Phase 2 – Core Primitives: MVP Atomic Catalog**

The engine needs to understand a minimal, expressive set of atomic primitives that cover UI, Logic, and Knowledge.

1. UI atoms (Build / BuildStyle)

    Implement the base UI primitives that map cleanly to HTML-ish structures:

   * ui.container, ui.section, ui.group

   * ui.text, ui.heading, ui.label

   * ui.checkbox, ui.radio, ui.select, ui.input (etc.)

   * Layout-related properties (alignment, order, etc.) that can be styled via BuildStyle.

2. These atoms define the structural “what and where” that build.tsx (and BuildStyle styling) will eventually render.

3. Logic atoms (Logic concern)

    Implement the functional primitives that form the base of logic:

   * logic.state – state variables.

   * logic.if / logic.switch – branching.

   * logic.compute – computed values / expressions.

   * logic.on – event-driven hooks (on change, on submit, etc.).

4. These are the building blocks that compile into an executable logic module (e.g. logic.ts) and run inside a sandbox.

5. Knowledge atoms (Knowledge concern)

    Implement primitives for shared, reusable data:

   * kb.const – single constant values.

   * kb.list – ordered lists of items.

   * kb.map – key/value lookups and mappings.

6. These aggregate into knowledge (often exported as knowledge.json or equivalent) and are referenced by Logic and Results.

---

## **Phase 3 – Engine Invariants & Sandbox**

This phase encodes the non-negotiable rules of how Calculogic works internally.

1. Deterministic order

   * The visual order of nodes in Build is the authoritative sequence.

   * The engine enforces that:

     * All other concerns (BuildStyle, logic, knowledge, results, ResultsStyle) follow the Build ordering for any node that has a representation in multiple concerns.

     * Reordering in Build propagates to these concerns deterministically.

   * No other concern is allowed to redefine or contradict structural order.

2. Cross-concern link contracts

    Implement the rules that define how concerns reference each other (but do not mutate each other):

   * Build is canonical for structure.

   * Logic references Build nodes (e.g. “validation for field atom::input.name”), but never mutates Build’s structure.

   * Results references Build \+ Knowledge (e.g. “summary card uses values from these fields and these kb maps”).

   * BuildStyle and ResultsStyle reference Build/Results for styling only.

3. Examples:

   * Marking a field “required” in Build sets a flag that Logic can use to generate or check validation logic—but Build remains the source of truth; Logic doesn’t rewrite Build.

4. Scope safety & resolution rules

    Implement a scope resolution system for references:

   * Inner scope → outer scope → global Knowledge.

   * The engine enforces:

     * Which entities can be referenced from where (e.g. a Logic block can reference its own container’s state, then parent containers, then global Knowledge).

     * Prohibitions like “no sibling mutation” (a node can’t arbitrarily mutate its sibling’s state unless explicitly allowed by a contract).

5. Security sandbox for Logic

    Implement a safe runtime for Logic execution (inside the Builder preview and eventual runtime):

   * Logic runs in an allow-list sandbox:

     * Only approved functions and operations are available.

     * Dangerous APIs (eval, direct DOM access, unrestricted fetch, etc.) are blocked.

   * Implementation detail (e.g. Web Worker, VM, or other isolation) can vary, but the contract is:

     * Logic is pure/controlled and cannot escape into arbitrary host environment behavior.

---

## **Phase 4 – Exporter / Compiler**

Finally, the engine needs to turn the IR into useful artifacts for storage and execution.

1. Compilation pipeline

    Implement a deterministic pipeline that:

   * Takes a validated Configuration IR (with six concerns).

   * Flattens and processes containers/atoms as needed.

   * Produces one or more export targets, such as:

     * A web target (e.g. build.tsx, build.css, logic.ts, knowledge.json, results.tsx, results.css).

     * Future targets (other languages, CLI builds, SDKs), using the same IR.

2. The core rule: IR is the single source of truth, and exports are pure functions of IR.

3. Metadata emission

    As part of export, the engine:

   * Reads metadata fields (name, description, notes, lineage, originId, etc.).

   * Emits them into the target as:

     * Comments in code (for human-readable context), or

     * An adjacent metadata block (for tools).

   * This ensures exported artifacts are self-documenting and traceable back to IR.

4. Validation gate before export/publish

    Implement a final “gate” that must pass before a Configuration can be:

   * Published within the Builder, or

   * Exported to a runtime/language target.

5. This gate can include:

   * Security checks:

     * Template escaping rules.

     * Sanitizers for user-generated content.

   * Accessibility checks:

     * Minimum color contrast for critical UI elements.

     * Labels required for interactive inputs.

   * Structural checks:

     * No broken references (e.g. Logic still pointing to a deleted field).

     * No ID collisions or schema violations.

6. Export/publish only happens if the Configuration passes these checks.

---

This gives you a clear, Calculogic-aligned engine plan:

* Builder Interface \= JSON IR editor.

* Engine \= IR validator \+ rules enforcer \+ sandboxed runtime \+ multi-target compiler.

* Both share the same Configuration IR and concern model (Build, BuildStyle / Build/Style, Logic, Knowledge, Results, ResultsStyle / Results/Style).

# Cost & Tiering (Operational Contract)

### **8.0 Purpose**

This section defines how the Engine/API surface classifies and controls resource usage (compute, storage, bandwidth) in a way that:

* Preserves headless determinism and the “IR-first” model.  
   Engine & API Living Doc \- Calcu…  
* Keeps expensive operations (especially export/compile) safe, queueable, and predictable.  
   Engine & API Living Doc \- Calcu…  
* Enables free-tier sustainability and paid-tier value **without** embedding pricing into the spec.

This is a normative operational contract: it defines what the Engine/API MUST enforce, and what clients (Interface/WP/SDKs) MUST assume.

---

### **8.1 Cost Classes (Relative)**

All Engine/API operations MUST be tagged with a **Cost Class**. Cost Classes are relative (no dollars) and exist solely to support quotas, scheduling, and observability.

**Cost Class A — Read/Load (Cheap)**

* Examples: load configuration metadata, load published version by id, fetch catalog/registry entries, fetch compiled view-model (cache hit).  
* SHOULD be aggressively cacheable when keyed by immutable identifiers (version id, content hash).  
   Engine & API Living Doc \- Calcu…

**Cost Class B — Validate/Normalize (Low–Moderate)**

* Examples: schema validation, invariant validation, canonicalization/normalization, reference integrity checks.  
* This aligns with the engine’s role: “validates it against the rules (schema \+ invariants)” and supports preview/calculations.  
   Engine & API Living Doc \- Calcu…

**Cost Class C — Evaluate (Moderate)**

* Examples: running Logic in a capability-restricted sandbox for published runs/results viewing; preview evaluation in builder mode.  
* MUST run under sandbox constraints (capability allow-list) and MUST be resource-bounded.  
   Engine & API Living Doc \- Calcu…

   Engine & API Living Doc \- Calcu…

**Cost Class D — Export/Compile (Expensive)**

* Examples: compilation pipeline runs, multi-target exports, codegen, packaging artifacts, emitting metadata blocks, generating downloadable bundles.  
* MUST be gated by final validation and typically MUST be executed via job queue (see §8.4).  
   Engine & API Living Doc \- Calcu…

---

### **8.2 Units and Quotas (Plan-Agnostic)**

The Engine/API MUST enforce usage limits via **Units**, which are an abstract accounting mechanism independent of pricing.

* Each request MUST produce an **accounting stamp**:  
  * `costClass` (A/B/C/D)  
  * `unitsCharged`  
  * `accountId` / `projectId` / `configId` / `versionId` (as applicable)  
  * `requestId` (for observability correlation)  
* The engine MAY define multiple unit ledgers:  
  * `units.read`  
  * `units.validate`  
  * `units.evaluate`  
  * `units.export`  
* Quotas MUST be enforceable at minimum by:  
  * per-account (default)  
  * per-project (optional)  
  * per-IP / per-token (abuse control)

**Normative requirement**

* A request that would exceed quota MUST return a deterministic, machine-parseable error (not a partial/undefined result).  
* Export/Compile operations MUST fail closed when over quota (no partial artifact publication).

---

### **8.3 Validation Modes and When They Apply**

The Interface may run soft validation locally, but the Engine remains authoritative for publish/export.

**8.3.1 Draft Validation (Non-blocking)**

* The engine SHOULD support two validation modes:  
  1. **Quick Validate**: schema \+ direct invariants \+ local reference integrity.  
  2. **Full Validate**: deep invariants, cross-concern contracts, scope safety rules, and any “publish-grade” checks.  
      Engine & API Living Doc \- Calcu…  
* Draft validation MUST return structured diagnostics (see §8.6).

**8.3.2 Publish/Export Gate (Blocking)**  
A final validation gate MUST be enforced before publish or export.

Engine & API Living Doc \- Calcu…

* The gate MUST include at least:  
  * structural integrity (no broken references; no id collisions; schema valid)  
* The gate MAY include:  
  * security checks (escaping/sanitization)  
  * accessibility checks (labels/contrast)  
     Engine & API Living Doc \- Calcu…  
* Publish/export MUST NOT proceed if the gate fails.  
   Engine & API Living Doc \- Calcu…

---

### **8.4 Job Model and Priority Lanes (For Cost Class D)**

Export/Compile operations SHOULD be executed through a job system.

**8.4.1 Job Requirements**

* A Cost Class D request MUST be representable as a job with:  
  * `jobId`  
  * `jobType` (export/compile/codegen)  
  * `versionId` or `draftHash` (immutable input reference)  
  * `requestedTargets` (web target, future targets, etc.)  
     Engine & API Living Doc \- Calcu…  
  * `status` (queued/running/succeeded/failed/canceled)  
  * `artifactRefs` (on success)

**8.4.2 Priority Lanes**

* The engine MAY support multiple lanes (e.g., standard vs priority).  
* Lane assignment MUST NOT change determinism; it only changes scheduling.  
* Concurrency MUST be bounded per account and per lane.

**8.4.3 Determinism Clause**  
Exports MUST remain pure functions of validated IR, independent of lane, timing, or host.

Engine & API Living Doc \- Calcu…

---

### **8.5 Artifact Retention (Storage Cost Control)**

Because exports can generate large artifacts, retention MUST be specified.

* The engine MUST support an artifact TTL policy per artifact type:  
  * code bundles (zip)  
  * canonical IR snapshots  
  * compiled view models (if persisted)  
* TTL MAY vary by plan/tier but MUST be enforced uniformly and transparently.  
* The engine SHOULD support content-addressed storage or deduplication where feasible (same input → same artifact identity).

---

### **8.6 Diagnostics Contract (Shared UI \+ Engine Language)**

The engine MUST return diagnostics in a stable, structured form suitable for:

* UI “problems” panels  
* publish/export gate failure messages  
* logs/observability

**Diagnostic fields (minimum)**

* `severity`: info \| warning \| error \| fatal  
* `code`: stable identifier (machine-readable)  
* `message`: human-readable  
* `path`: pointer to the exact config location (node id / concern / JSON path)  
* `isBlocking`: boolean (blocking for publish/export gate)  
* `source`: engine  
* `ruleRef`: optional reference to spec section / rule id

This aligns with the engine’s role as validator \+ rules enforcer across concerns.

Engine & API Living Doc \- Calcu…

---

### **8.7 Caching and “Gets Cheaper Over Time”**

The Engine/API SHOULD get cheaper per user over time through deterministic reuse.

**8.7.1 Cache Keys**

* Anything derived from immutable inputs SHOULD be cacheable by:  
  * `versionId`, or  
  * `canonicalHash` of normalized IR

**8.7.2 Recommended Cache Targets**

* compiled view models for rendering (Class A/B boundary)  
* compiled evaluation graphs / resolved dependency graphs (Class C)  
* export outputs/artifacts (Class D) where legal and safe

**8.7.3 Publish-time Precompute**  
Since publish is already gated by final validation, the engine MAY precompute and cache:

* render models  
* compiled graphs  
* export-ready intermediate structures  
  …to reduce later evaluation/export costs.  
   Engine & API Living Doc \- Calcu…

---

### **8.8 Cross-References (How the Engine Works)**

This section is operational; the engine behaviors it depends on are defined elsewhere:

* Engine runtime role (validator \+ runtime \+ compiler):  
   Engine & API Living Doc \- Calcu…  
* Sandbox evaluation contract (published runs/results viewing):  
   Engine & API Living Doc \- Calcu…

   Engine & API Living Doc \- Calcu…  
* Exporter/Compiler pipeline \+ “exports are pure functions of IR”:  
   Engine & API Living Doc \- Calcu…  
* Final validation gate before publish/export:  
   Engine & API Living Doc \- Calcu…

The interface repo validator may serve as a foundation for part of the engine’s future validation pipeline, particularly for deterministic structure/order validation and provenance-aligned checks.

* Codebase/dev context

  * Checks repo files, comments, provenance, NL/C alignment, and concern placement.

  * Runs via npm scripts / CI.

Future engine integration would focus on validating deterministic ordering, concern classification boundaries, and canonical export/publish preconditions.

Yes — and that’s exactly the right thing to be obsessed with.

What you’re describing is not “just good docs.” It’s spec-first determinism:

* docs define the canonical rules

* validators enforce those rules

* automation scales enforcement

* the headless engine executes the same rules

* imports/exports become reproducible instead of “best effort”

That is the correct foundation for Calculogic.

## **Why your concern is the right one**

If documentation is ambiguous, then:

* validators become subjective

* automation becomes fragile

* imports need heuristics

* exports drift over time

* two devs (or two AI runs) can produce different results from the “same” intent

If documentation is deterministic, then:

* validators become straightforward

* automation becomes reliable

* the engine can normalize inputs into a canonical form

* export/import round trips can be tested and trusted

That’s the force multiplier.

## **The key shift (and you’re already moving this way)**

Treat docs as having two layers:

### **1\) Explanatory layer (human-readable)**

Why this exists, intent, examples, rationale.

### **2\) Normative layer (machine-enforceable)**

Exact grammar, ordering rules, allowed values, invariants, required fields, conflict rules.

The second layer is what powers validators and the engine.

Your CCPP direction already shows this mindset (especially the parts that:

* define allowed comment types

* define required fields

* define exact formats

* explicitly mark draft/optional behavior

* preserve authoritative anchors)

That is deterministic thinking.

## **What “deterministic documentation” means in practice**

To make docs validator-ready and engine-ready, each rule should answer these without interpretation:

* What is required?

* What is optional?

* What is forbidden?

* What is the exact format?

* What is the canonical order?

* What happens on invalid input?

* What is the migration path for old versions?

* Which source is authoritative if two sources disagree?

If a human reviewer has to “infer intent,” the validator will eventually need a heuristic. Heuristics are where determinism starts leaking.

---

## **The 5 determinism layers you’ll want locked down**

## **1\) Lexical determinism (tokens / naming / casing)**

Make strings parseable and unambiguous.

Examples:

* IDs (cfg-buildSurface)

* concern names (Build, Logic, Knowledge, etc.)

* file naming grammar

* case rules

* separators (-, \_, ::)

* reserved words

This is the easiest validator win and high ROI.

---

## **2\) Structural determinism (order / hierarchy / addressing)**

This is the big one for Calculogic.

Define:

* parent/child relationships

* allowed child types per parent

* stable ordering rules

* address grammar (even if draft)

* uniqueness scope (global, per-file, per-config)

* insertion rules (append? ordered by anchor? explicit index?)

This directly powers:

* deterministic exports

* deterministic imports

* stable diffs

* reliable rebuilds

---

## **3\) Semantic determinism (meaning / constraints / invariants)**

This is where “looks valid” becomes “is valid.”

Examples:

* required invariants

* allowed combinations

* mutually exclusive options

* lifecycle states

* dependency rules

* fallback behavior

This is what makes the headless engine trustworthy.

---

## **4\) Process determinism (workflow / update order)**

You’re already doing this well.

Examples:

* NL first

* code \+ docs updated in same change

* reconciliation passes

* health checks

* compliance audits

* draft vs authoritative labeling

This prevents drift between spec and implementation.

---

## **5\) Serialization determinism (import/export / canonicalization)**

This is the future engine-critical layer.

Define now (even if partially):

* canonical key order

* canonical array order

* normalization steps before save/export

* version field requirements

* migration behavior

* error taxonomy

* whether export preserves user order vs canonical order

* hash/checksum scope (optional but powerful)

This is what makes “same artifact → same export” true.

---

## **What I’d consider the core deterministic pipeline for your future headless engine**

### **Import pipeline (deterministic)**

1. Parse

2. Validate shape

3. Version detect

4. Migrate to current schema

5. Normalize/canonicalize

6. Validate invariants

7. Compile/resolve

8. Emit canonical internal representation

### **Export pipeline (deterministic)**

1. Start from canonical internal representation

2. Normalize again (idempotent)

3. Serialize with canonical ordering

4. Emit schema version \+ metadata

5. Optionally emit deterministic hash

That gives you:

* reproducibility

* round-trip testing

* stable artifacts

* reliable diffs

---

## **The most important thing to prevent ambiguity in docs**

Use normative language consistently:

* MUST \= required

* MUST NOT \= forbidden

* SHOULD \= recommended, exceptions allowed

* MAY \= optional

And define “authoritative source” explicitly in each domain.

Example pattern:

* “NL section IDs are authoritative for CCPP synchronization.”

* “Structural addresses are supplemental until draft closure.”

* “Examples are illustrative unless marked normative.”

* “Placeholder names are non-authoritative.”

You’ve already started doing this kind of boundary protection, which is excellent.

---

## **A subtle but huge win in your current approach**

Your instinct to eliminate ambiguity in documentation before validators is exactly what makes this bigger than a codebase routine.

It means your validators won’t be “lint rules.”

They’ll be spec conformance checks.

That’s a much stronger foundation, and it’s what lets the same rules eventually govern:

* docs

* code comments

* builder-produced artifacts

* headless engine imports

* exports

* migrations

Same logic, different surfaces.

---

## **What this becomes (and why it matters)**

If you keep pushing this the way you’re describing, Calculogic ends up with:

* deterministic authoring

* deterministic validation

* deterministic storage

* deterministic transformation

* deterministic export/import

That’s not just “organized.”

That’s the basis of a reproducible system-building platform.

And yes — that is exactly the kind of thing that turns validators/automation into a force multiplier instead of a maintenance burden.

