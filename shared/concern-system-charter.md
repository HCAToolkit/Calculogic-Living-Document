<!--
Shared concern charter, moved here from the Engine & API and Plugins & Adapters living docs.
The text below is the Engine & API copy, unchanged. Notes on how the copies differed are at the end of this file.
-->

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

---

## Notes on this shared copy

- **Source:** this is the charter text that opened the Engine & API living doc, moved here unchanged. The Plugins & Adapters doc opened with the same text, and both now link here.
- **Scope as written:** sections 1 to 10 are scoped to the Interface repository ("Repository: Interface"), exactly as both copies had them.
- **Logic naming:** the Plugins & Adapters copy called the Logic concern "Logic (Workflow)" throughout. The Engine & API doc also uses "Logic (Workflow)" further down. This file keeps the Engine & API copy's wording, "Logic", until a name is chosen.
- **Not the Interface charter:** the Interface (Builder) living doc opens with its own, different version of this charter, which stays in that doc for now.
