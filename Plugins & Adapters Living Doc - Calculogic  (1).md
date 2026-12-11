# Foundational and Repo-Specific Concern system

This document governs all front-end and interaction logic across Calculogic’s ecosystem. It treats the interface as its own concern layer within the larger Calculogic Repository collection.

# 0\. Universal Foundation (Applies to every repo)

### 0.A Terminology Note – Metaphorical Layer Model

The concern terms Build, Logic (Workflow), Knowledge, Results, and Style are metaphorical programming concerns, not literal framework layers or file types.

They describe what a part of the system is responsible for, not how or in what technology it is written.

| Term | Metaphorical meaning | Typical manifestation |
| ----- | ----- | ----- |
| Build | The structural definition – what exists and where it lives. | JSX/TSX markup, HTML structure, component skeletons. |
| Logic (Workflow) | The behavior layer – how state changes, how users interact. | Hooks, stores, event handlers, routing, validation. |
| Knowledge | The informational reference – what names, labels, or constraints mean. | Constants, schemas, localization files, documentation maps. |
| Results | The derivative or output – what the system produces or reports. | Rendered summaries, exports, analytics views. |
| Style | The visual expression – how something looks or feels within its concern. | CSS, theme tokens, transitions. |

Purpose: This model provides a semantic separation of responsibilities across any language or stack (React, PHP, Python, etc.).

A repo may implement these concerns with different file types (.tsx, .css, .ts, .json, etc.), but the conceptual boundaries remain identical.

All subsequent references to Build, Logic (Workflow), Knowledge, Results, and Style in this document use this metaphorical model, regardless of implementation language or repository.  
---

## 0.1 Canonical Flow

Build → Logic (Workflow) → Knowledge → Results

Style is contextual, not a top-level stage: Build → Style, Results → Style.

Reasoning: Creation precedes behavior; behavior is informed; outcomes are derived. Style modifies appearance of what already exists in its stage.

## 0.2 Purity Per Layer

* Build: Structure only (containers, anchors, slots). No state, no data fetch.

* Logic (Workflow): State, interaction, orchestration. No layout, no copy decisions.

* Knowledge: Labels, lexicon, schemas, constraints, a11y copy. No rendering or behavior.

* Results: Derived output, analytics, exports. No mutation of source state.

* Style (contextual): Visual treatment and non-structural spacing for the current stage only.

## 0.3 Directionality & Attachment

* Directional dependencies: Build → (Style/Logic) → Results, Knowledge informs all. No upward references.

* Attachment-only: Non-source layers attach to declared anchors; they do not create or reorder structure.

* Monotonic diffs: downstream layers may add presentation or data but may not reorder, remove, or reshape structures created by Build.

## 0.4 Cross-Cutting Extensions (Apply inside the layers above)

* DnD: Handles/zones declared in Build; lifecycle/constraints in Logic (Workflow); a11y copy in Knowledge; visuals in Style; finalized order viewable in Results.

* Accessibility: Keyboard parity, focus order, and WAI-ARIA roles/announcements; copy in Knowledge; visuals in Style; behavior in Logic (Workflow).

* Routing/Deep-Linking: Logic (Workflow) only; no structural mutation.

* Autosave/Sync: Logic (Workflow) orchestration; copy in Knowledge; confirmations in Results; visuals in Style.

* Error/Empty/Loading: Behavior in Logic (Workflow); copy in Knowledge; visuals in Style.

* Theming/Tokens: Style-scoped; no structural effects.

* i18n/L10n: Knowledge-managed strings/units; never embedded in Logic (Workflow).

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

## 2.3 Logic (Workflow)

Definition: Interaction/state (routing, validation, DnD lifecycle, debounce, undo/redo).

May: Orchestrate drag/drop, selection, navigation; maintain UI state; enforce constraints.

May not: Create layout; embed copy.

Minimal entry:

* Title: Logic (Workflow)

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

May not: Add regions; introduce interactions not provided by Logic (Workflow).

Minimal entry:

* Title: Results Style

* Description: Visual styling of output presentations; no structural/behavioral changes.

* Provenance: Foundation §0.2

---

# 3\. Concern Interaction Rules (Interface)

1. Tabs: Fixed order Build → Logic (Workflow) → Knowledge → Results.

2. Hover discovery: Only for tabs with sub-views (Build, Results); keyboard/touch equivalents required.

3. Breadcrumbs: Inside an active tab use Tab/ → SubView/; clicking the tab name returns to the tab’s default sub-view.

4. DnD:

   * Build declares handles/zones/slots.

   * Logic (Workflow) manages lifecycle/constraints/undo.

   * Knowledge holds ARIA phrases and constraint schemas.

   * Style reflects state classes (dragging/over/invalid) without structural changes.

   * Results reflects committed order/history.

---

# 4\. Acceptance Checklists

## 4.1 Build

* Anchors present; default render works without Logic.

* Drop topology (if any) declared; no side effects.

## 4.2 Logic (Workflow)

* Keyboard/mouse/touch parity; Esc cancels; undo/redo consistent.

* No layout creation or copy decisions; transitions ≤ 200 ms; transform/opacity only; target 16 ms/frame during interactions.

## 4.3 Knowledge

* All strings, units, and ARIA announcements externalized.

* Constraint schemas resolvable; no hard-coded labels in Logic (Workflow).

## 4.4 Results

* Outputs deterministic from current state; exports reproducible.

* No mutation of source state.

## 4.5 Style (Build/Results)

* Non-structural spacing and theming only; WCAG-compliant contrast/focus.

* Visual states driven by classes/data-states set by Logic (Workflow).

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

2.3.1 Tab Navigation — Logic (Workflow)  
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

### Logic (Workflow)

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

* Logic (Workflow): start/over/cancel/commit lifecycle; constraints enforced; 16ms frame target.

* Knowledge: ARIA announcements \+ constraint schema present.

* Style: is-dragging / is-over / is-invalid classes styled only.

* Results: Committed order/history visible; no mutation during view.

### Accessibility

* Focus order, roles, labels, announcements covered.

* Hover discovery has keyboard/touch equivalents.

* Contrast and focus states meet WCAG.

### Routing / Deep-Linking

* Route changes handled in Logic (Workflow); no structural mutation.

* Breadcrumb rules consistent; tab header returns to default sub-view.

### Autosave / Sync

* Orchestrated in Logic (Workflow); non-blocking UI.

* Copy in Knowledge; confirmations/alerts surfaced (Results if needed).

### Performance

* Transitions ≤ 200ms; no layout thrash on interaction.

* Render scope minimized; memoization where appropriate.

---

# 9\. PR Review Rubric (Quick Audit)

* Boundary check: Files import only what their concern allows (e.g., Build does not import stores; Style does not import Knowledge directly).  
* Anchors present: Build exposes stable data-anchor for cross-layer attachment.

* Strings centralized: No user-visible text or ARIA in Logic (Workflow)/TSX—must come from Knowledge.

* State discipline: Results is read-only; Logic (Workflow) owns all interaction and persistence flows.

* DnD parity: Keyboard \+ pointer flows; ARIA announcements verified.

* Motion/perf: Animations compliant; interaction frames smooth.

---

# 10\. Enforcement Hooks (Optional)

* ESLint rules: forbid Knowledge imports in Style; forbid store imports in Build.

* Unit tests: Results renders remain pure (snapshot/prop-based).

* A11y tests: Axe/Playwright checks for roles, labels, focus traps.

* Perf tests: Interaction traces for drag/scroll.

### 11\. Foundational Consistency Clause

All repositories in the CalcuLogic (Workflow) ecosystem inherit, and must comply with, the Universal Foundation (§0) and Metaphorical Layer Model (§0.A). Repository-specific documents may extend or specialize their General Concerns, but cannot redefine the fundamental flow, purity, or directionality principles outlined here. This ensures consistent interpretation of concerns and long-term maintainability across the ecosystem.

Document Status: Living technical specification — changes to §0 require multi-repo alignment and version bump.

## **Terminology and Boundaries (Contract Vocabulary)**

### **Core Terms**

* ### **IR (Intermediate Representation): Calculogic’s canonical program model. It is serialized as JSON for storage/transport, but “IR” refers to the semantic structure, not the file format.** 

* ### **Atomic Catalog: the type registry / instruction set that defines allowed atom types (e.g., *ui.text*, *logic.state*) and their prop schemas.** 

* ### **Runtime (Interpreter / VM): executes IR deterministically in a capability-restricted sandbox, producing ViewModel \+ state updates \+ results.** 

* ### **Exporter (Codegen / Transpiler): converts IR into target artifacts. If it outputs source code (TSX/TS/CSS, HTML/JS, etc.), it is a transpiler (source-to-source compiler).** 

* ### **Capability Adapter: a host-provided implementation of a capability interface (storage, time, network, filesystem, etc.). This is how runtime code touches the outside world.** 

* ### **Target Implementation: a plugin-provided mapping that teaches a host how to render/execute/emit specific atom types for a given target/runtime.** 

### **Boundaries (Who loads what)**

* ### **Interface loads: *capabilities.ui* (editor widgets, inspector panels, preview renderers). Interface stays IR-agnostic.** 

* ### **Engine loads: *capabilities.ir \+ capabilities.adapters* (IR extensions, runtime handlers, exporter/codegen adapters, and capability adapters).** 

* ### **A plugin may ship multiple surfaces (*ir*, *ui*, *adapters*), and hosts load only what they need.** 

### **Vocabulary rule (to prevent confusion)**

* ### **Use capability adapter for environment access (time/storage/network/etc.).** 

* ### **Use runtime adapter for IR execution bindings.** 

* ### **Use export/codegen adapter for IR → artifacts (including transpiling).** 

### 

### **Plugins & Adapters (Living)**

* 1\. Plugin Manifest: name/version/type, targets, capabilities, compat ranges.

* 2\. Registration API: registerComponent (UI), registerRuntimeAdapter (runtime), registerExportAdapter (export/codegen; transpilers are a subtype).

* 3\. Capability Negotiation: supports(type\|feature\|target); selection matrix; fallbacks/placeholder rules.

* 4\. Namespacing: stack-native atoms (e.g., swiftui.ToggleGroup) vs. agnostic equivalents; degradation tags.

* 5\. Security & Sandbox: pure-data contracts, permitted capabilities, signing.

* 6\. Testing & Determinism: golden exports, AST diffs, compat CI.

* 7\. Repo Guidance: separate repos for plugins; core vs. community; version locks.

* 8\. Distribution: registry, semver & deprecation, migration helpers.

---

## **Boundaries between the docs**

* Interface doc \= how authors build and what the editor guarantees.

* Engine/API doc \= how the AST runs, stores, and reports.

* Plugins doc \= how third parties extend atoms/adapters/exporters safely.

*The following container/subcontainer rules are plugin-author-critical because **atomKind** drives Engine validation, cross-language portability, and exporter/runtime nesting rules.*

---

## **Manifest field rename (in the manifest JSON example)**

Replace every instance of **compilerPath** with **implementationPath**.

**Examples (updated):**

* **implementationPath:** *adapters/function.py*

* **implementationPath:** *adapters/if-statement.py*

* **implementationPath:** *atoms/context-manager.py*

* **implementationPath:** *atoms/async-function.py*

* **implementationPath:** *atoms/decorators.py*

---

## **Engine-side adapters clarification (add under Repository Responsibilities → Engine-side adapters)**

**Engine-side adapters may be** *runtime adapters* (IR → executable behavior bindings) **or** *export/codegen adapters* (IR → artifacts such as source code, platform packages, or integration payloads).

## **Key points from Interface (Builder) Living Document**

✅ **Container** \= cannot nest inside any other construct (**top-level only**)  
✅ **Subcontainer** \= can nest inside constructs (**nestable**)  
✅ This rule applies across **ALL concerns** (Build, Logic, Knowledge, Results, Style)  
✅ The distinction is about **encapsulation capability**, not concern type  
✅ **Configuration.sequence → Containers only**  
✅ **Container.sequence → Subcontainers and Atoms**  
✅ **Subcontainer.sequence → Subcontainers and Atoms**  
✅ **Atom \= leaf node** (no children ever)

Configuration (Module)  
├─ Concern: Build  
│ └─ sequence: \[Containers only\]  
│ └─ Container.sequence: \[Subcontainers and Atoms\]  
│ └─ Subcontainer.sequence: \[Subcontainers and Atoms\]  
│ └─ Atom (leaf)  
├─ Concern: Logic  
│ └─ sequence: \[Containers only\]  
│ └─ … (same nesting rules)  
└─ … (other concerns)

---

## **Terminology and Boundaries (Contract Vocabulary)**

### **Core Terms**

• **IR (Intermediate Representation):** Calculogic’s canonical program model. It is serialized as JSON for storage/transport, but “IR” refers to the **semantic structure**, not the file format.  
• **Atomic Catalog:** the **type registry / instruction set** that defines allowed atom types (e.g., *ui.text*, *logic.state*) and their prop schemas.  
• **Runtime (Interpreter / VM):** executes IR deterministically in a **capability-restricted sandbox**, producing **ViewModel \+ state updates \+ results**.  
• **Exporter (Codegen / Transpiler):** converts IR into target artifacts. If it outputs **source code** (TSX/TS/CSS, HTML/JS), it is a **transpiler (source-to-source compiler)**.  
• **Capability Adapter:** a host-provided implementation of a **capability interface** (storage, time, network, filesystem, etc.). This is how runtime code touches the outside world.  
• **Target Implementation:** a plugin-provided mapping that teaches a host how to **render / execute / emit** specific atom types for a given **runtime or exporter target**.

### **Boundaries (Who loads what)**

• **Engine loads:** IR extensions \+ runtime handlers \+ capability requirements/adapters.  
• **Interface loads:** UI surface mappings that render atoms and send events, staying IR-agnostic.  
• A plugin may ship multiple “surfaces” (**ir**, **ui**, **adapters**), and hosts load only what they need.

---

## **What the Plugins & Adapters Doc Needs**

### **1\) Container vs Subcontainer Classification Rules**

Plugin authors need to know:  
• What makes something a **Container** vs **Subcontainer** (nesting capability)  
• How to classify new constructs they’re introducing  
• Why this matters for cross-language portability

---

## **Container & Subcontainer Classification**

When defining new atomic components, you must classify constructs as either:

### **Container (Top-Level Construct)**

* **Cannot be nested inside any other construct** (cannot appear inside *Container.sequence* or *Subcontainer.sequence*)  
* Must appear only at a **Configuration concern’s top-level sequence**  
* Examples: `function`, `class`, `section`, `namespace`, `report`

### **Subcontainer (Nestable Construct)**

* **Can be nested** inside Containers or other Subcontainers  
* Can appear in **Container.sequence** or **Subcontainer.sequence**  
* Examples: `if`, `for_loop`, `form`, `fieldset`, `map`, `summary_block`

### **Decision Guide**

Ask: “In most target languages, can this construct appear inside another construct?”

* ✅ **Yes** → **Subcontainer** (e.g., `if` can nest in functions, loops, other ifs)  
* ❌ **No** → **Container** (e.g., `function` typically cannot nest in other functions)

**Portability Rule:** Even if your target language allows nesting (e.g., JavaScript allows nested functions), classify based on what works across **most** languages.

If a construct is not nestable across most target languages, classify it as a **Container** for the **agnostic** catalog; if you need a nestable version for specific targets, introduce a **target-specific (non-agnostic)** variant.

---

### **2\) Per-Concern Container/Subcontainer Lists**

Plugin authors need examples showing:  
• Which Container types each concern typically has  
• Which Subcontainer types each concern typically has  
• How to extend these lists with new agnostic constructs

---

## **Standard Container & Subcontainer Types Per Concern**

### **Build Concern**

**Containers (top-level only):**

* `page` – full page scope  
* `section` – major page division

**Subcontainers (nestable):**

* `form` – input collection  
* `fieldset` – grouped fields  
* `list` – repeated items  
* `grid` – 2D layout  
* `stack` – linear layout  
* `card` – content block

---

### **Logic Concern**

**Containers (top-level only):**

* `module` – top-level scope  
* `function` – named logic block  
* `class` – object-oriented encapsulation

**Subcontainers (nestable):**

* `if` – conditional branch  
* `switch` – multi-branch selection  
* `for_loop` – iteration  
* `while_loop` – condition-based iteration  
* `try_catch` – error handling  
* `scope_block` – anonymous block

---

### **Knowledge Concern**

**Containers (top-level only):**

* `namespace` – top-level data scope  
* `schema` – type definition

**Subcontainers (nestable):**

* `map` – key-value collection  
* `list` – ordered items  
* `enum` – named constants  
* `reference_group` – related references

---

### **Results Concern**

**Containers (top-level only):**

* `report` – full report scope  
* `dashboard` – results view

**Subcontainers (nestable):**

* `summary_block` – aggregated output  
* `table` – tabular display  
* `chart` – visualization  
* `comparison` – side-by-side results

---

### **Style Concerns (Build/Results)**

**Containers (top-level only):**

* `theme` – global style scope  
* `stylesheet` – rules collection

**Subcontainers (nestable):**

* `ruleset` – grouped CSS rules  
* `animation` – keyframe sequence  
* `responsive_set` – breakpoint rules  
* `state_styles` – hover/focus/active variants

---

### **3\) How to Define New Container/Subcontainer Types in a Plugin**

Plugin authors need the manifest schema:

---

## **Plugin Manifest: Defining Container & Subcontainer Types**

### **Example: Python Plugin Adds New Logic Constructs**

{  
"pluginId": "python-plugin",  
"version": "1.0.0",

"adapters": \[  
// Implements existing agnostic containers/subcontainers  
{  
"typeId": "logic.function",  
"atomKind": "Container",  
"implementationPath": "adapters/function.py"  
},  
{  
"typeId": "logic.if",  
"atomKind": "Subcontainer",  
"implementationPath": "adapters/if-statement.py"  
}  
\],

"newAgnostics": \[  
// Introduces new agnostic constructs  
{  
"typeId": "logic.context\_manager",  
"atomKind": "Subcontainer",  
"agnostic": true,  
"irSchema": {  
"resource": "expression",  
"body": "actionList"  
},  
"implementationPath": "atoms/context-manager.py",  
"description": "Resource management pattern (Python: with, C++: RAII, etc.)"  
},  
{  
"typeId": "logic.async\_function",  
"atomKind": "Container",  
"agnostic": true,  
"irSchema": {  
"name": "string",  
"params": "list",  
"body": "actionList"  
},  
"implementationPath": "atoms/async-function.py",  
"description": "Asynchronous function (Python: async def, JS: async function, etc.)"  
}  
\],

"nonAgnostics": \[  
// Python-specific constructs  
{  
"typeId": "logic.decorator\_stack",  
"atomKind": "Subcontainer",  
"agnostic": false,  
"irSchema": {  
"decorators": "list",  
"target": "ref"  
},  
"implementationPath": "atoms/decorators.py"  
}  
\]  
}

Required Field: **atomKind**  
Must be one of: **Container**, **Subcontainer**, or **Atom**  
Engine validates nesting rules based on this classification.

---

### **4\) Engine Validation Rules**

Plugin authors need to understand what the Engine enforces:

---

## **Engine Validation: Container/Subcontainer Nesting**

The Engine enforces these rules during IR validation:

### **Rule 1: Configuration Top-Level**

A Configuration concern’s **sequence** can only contain:

* ✅ Containers  
* ❌ Subcontainers (ERROR: must be inside a Container)  
* ❌ Atoms (ERROR: must be inside a Container or Subcontainer)

### **Rule 2: Container Sequence**

A Container’s **sequence** can contain:

* ✅ Subcontainers  
* ✅ Atoms  
* ❌ Containers (ERROR: Containers cannot appear inside nested sequences)

### **Rule 3: Subcontainer Sequence**

A Subcontainer’s **sequence** can contain:

* ✅ Subcontainers (nested)  
* ✅ Atoms  
* ❌ Containers (ERROR: Containers must be top-level)

### **Rule 4: Atom Has No Children**

An Atom never has a **sequence** field.

---

### **5\) Cross-Language Portability Considerations**

## **Portability: Container vs Subcontainer Edge Cases**

Some constructs are nestable in some languages but not others.  
For agnostic classification, use the **most restrictive** interpretation.

Example 1: Nested Functions  
• JavaScript/Python: allow nested functions  
• Java/C: do not allow nested functions

Calculogic Classification: **function \= Container (top-level only)**  
Reason: not all target languages support nesting, so enforce the stricter rule.  
Alternative: introduce a target-specific **nested\_function** Subcontainer variant for languages that support it (mark as non-agnostic if needed).

Example 2: Nested Classes  
• Python/Java: allow nested classes  
• C (varies by dialect/history): often treated as non-portable across targets

Calculogic Classification: **class \= Container (top-level only)** for agnostic catalog  
Alternative: introduce an **inner\_class** Subcontainer variant for OOP languages (mark as non-agnostic or target-specific).

Rule of Thumb: If in doubt, classify as **Container** and create a nestable variant if needed.

---

### **6\) Export/Codegen Adapter Implementation**

Plugin authors need to know how to handle each classification:

## **Export/Codegen Adapter Implementation**

### **Emitting Containers**

Containers typically emit to:

* **Top-level declarations** (functions, classes, modules)  
* **Major structural divisions** (sections, pages, reports)

Example: logic.function (Container)

IR:  
{  
"kind": "Container",  
"type": "function",  
"name": "calculateScore",  
"params": \["ratings"\],  
"sequence": \[ /\* Subcontainers and Atoms \*/ \]  
}

TypeScript output:  
function calculateScore(ratings) {  
// ... emit compiled sequence contents  
}

Python output:  
def calculate\_score(ratings):  
\# ... emit compiled sequence contents

### **Emitting Subcontainers**

Subcontainers typically emit to:

* Control flow statements (if, loops, switch)  
* Nested groupings (forms, fieldsets, scopes)

Example: logic.if (Subcontainer)

IR:  
{  
"kind": "Subcontainer",  
"type": "if",  
"condition": "x \> 0",  
"sequence": \[ /\* Subcontainers and Atoms \*/ \]  
}

TypeScript output:  
if (x \> 0\) {  
// ... emit compiled sequence contents  
}

Python output:  
if x \> 0:  
\# ... emit compiled sequence contents

### **Nesting Depth Handling**

Your **export/codegen adapter** must:

* Track current nesting depth  
* Apply correct indentation/scoping  
* Validate target-specific nesting limits

Example pseudocode:  
def emit\_container(container, depth=0):  
assert depth \== 0, "Containers cannot nest"  
output \= emit\_container\_declaration(container)  
output \+= emit\_sequence(container.sequence, depth \+ 1\)  
return output

def emit\_subcontainer(subcontainer, depth):  
indent \= " " \* depth  
output \= indent \+ emit\_subcontainer\_declaration(subcontainer)  
output \+= emit\_sequence(subcontainer.sequence, depth \+ 1\)  
return output

def emit\_sequence(sequence, depth):  
output \= ""  
for item in sequence:  
if item.kind \== "Container":  
raise Error("Containers cannot appear in nested sequences")  
elif item.kind \== "Subcontainer":  
output \+= emit\_subcontainer(item, depth)  
elif item.kind \== "Atom":  
output \+= emit\_atom(item, depth)  
return output

---

## **Summary: Why This Belongs in Plugins & Adapters Doc**

Topic \| Why It’s Critical for Plugin Authors  
• Classification Rules \| Must classify new constructs correctly  
• Per-Concern Lists \| Reference for what’s defined and what gaps exist  
• Manifest Schema \| Must declare atomKind and implementationPath  
• Validation Rules \| Understand what Engine will reject  
• Portability Guide \| Make informed decisions about agnostic vs non-agnostic  
• Export/Codegen Implementation \| Write correct export/codegen adapters that respect nesting rules

---

* ## **Repository Responsibilities**

* ### **Core plugin**

* The Core Calculogic plugin registers **Atomic Catalog types** (IR node types) and schemas with the **Engine**, and exposes matching **UI editors/preview renderers** to the **Interface**.

* ### **Interface (shell)**

* The Interface shell is **IR-agnostic**; it renders the **ViewModel / node tree \+ actions** provided by UI capability plugins (including the Core plugin), and dispatches user events back to the Engine/runtime.

* ### **Other plugins (feature plugins)**

* Feature plugins extend the **Atomic Catalog / IR surface** via the Engine’s registries (new atom types, constructs, rules, etc.) and register matching editor widgets via the plugin UI capability surface (or via the Core plugin’s UI extension API, if you keep that as the central UI gateway).

* ### **Engine**

* The Engine owns the IR contract, **validates IR**, runs the **runtime (interpreter/VM)**, and exposes **export/codegen APIs**; plugins only register capabilities into it.  
* ---

* ## **Calculogic Plugin (single concept)**

* A single plugin can register capabilities with multiple hosts.  
* Example manifest:  
   {  
   "name": "@calculogic/ennea-core",  
   "capabilities": {  
   "ir": { /\* atom types, construct kinds, schemas, rules */ },*  
   *"ui": { /* editor widgets, inspector panels, preview renderers, icons \*/ },  
   "adapters": {  
   "runtime": \["web.react"\],  
   "export": \["wp.shortcode"\]  
   }  
   }  
   }  
* Core plugin: includes all three capability sections (ir, ui, adapters).  
   Other plugins: same shape, but only the sections they actually use.  
* ---

* ## **Hosts**

* Interface loads capabilities.ui from each plugin.  
   Engine loads capabilities.ir and capabilities.adapters from each plugin.  
* ---

* ## **Adapters**

* ### **UI-side adapters**

* Editor/preview adapters are part of **UI capabilities**; they map **IR node types** to inspector/editor/preview components in the Builder.

* ### **Engine-side adapters**

* Engine-side adapters are **Engine capabilities** and come in two groups:  
* • Runtime adapters: map **IR → executable runtime behavior bindings** for a target runtime host (e.g., web.react).  
   • Export/codegen adapters: map **IR → exported artifacts** for a target platform (e.g., WP shortcode package, generated source code, integration payloads).  
* (If you also want to be explicit about environment access:)  
   • Capability adapters (optional term): host-provided implementations of environment capabilities (storage/time/network/filesystem) used by the runtime under explicit allow-list rules.  
* 