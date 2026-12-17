# Foundational and Repo-Specific Concern System

This document governs all front-end and interaction logic across Calculogic's ecosystem. It treats the interface as its own concern layer within the larger Calculogic Repository collection.

## 0\. Universal Foundation (Applies to every repo)

### 0.A Terminology Note – Metaphorical Layer Model

The concern terms Build, Logic, Knowledge, Results, and Style are metaphorical programming concerns — not literal framework layers or file types.  
 They describe what a part of the system is responsible for, not how or in what technology it is written.

| Term | Metaphorical meaning | Typical manifestation |
| :---- | :---- | :---- |
| Build | The structural definition – what exists and where it lives. | JSX/TSX markup, HTML structure, component skeletons. |
| Build → Style (BuildStyle) | The visual styling of Build structures. | CSS, theme tokens, transitions scoped to Build. |
| Logic | The behavior layer – how state changes, how users interact. | Hooks, stores, event handlers, routing, validation. |
| Knowledge | The informational reference – what names, labels, or constraints mean. | Constants, schemas, localization, documentation maps. |
| Results | The derivative or output – what the system produces or reports. | Rendered summaries, exports, analytics views. |
| Results → Style (ResultsStyle) | Styling of outputs; non-structural visuals of results. | CSS, chart theming, transitions scoped to results. |

Purpose: This model provides a semantic separation of responsibilities across any stack (React, PHP, Python, etc.).  
 Repositories may use different file types (.tsx, .ts, .css, .json), but conceptual boundaries remain identical.

### 0.1 Canonical Flow

Build → Logic → Knowledge → Results  
Style is contextual:  
Build → Style (BuildStyle)  
Results → Style (ResultsStyle)

Reasoning: Creation precedes behavior; behavior is informed; outcomes are derived. Style modifies what exists in its stage.

### 0.2 Purity Per Layer

* Build: Structure only (containers, anchors, slots). No state, no data fetch.  
* Logic: State, interaction, orchestration. No layout, no copy.  
* Knowledge: Lexicon, schemas, constraints, a11y copy. No rendering/behavior.  
* Results: Derived output, analytics, exports. No mutation of source state.  
* Style: Visual treatment and spacing; no structure or logic.

### 0.3 Directionality & Attachment

* Directional flow: Build → BuildStyle → Logic → Knowledge → Results → ResultsStyle  
   Knowledge informs all. No upward dependencies.  
* Attachment-only: Non-source layers attach to Build anchors; they never reshape or reorder.  
* Monotonic diffs: Downstream layers may add presentation or data but not mutate structure.

### 0.4 Cross-Cutting Extensions

These apply inside the concerns above.

| Extension | Build | Logic | Knowledge | Style | Results |
| :---- | :---- | :---- | :---- | :---- | :---- |
| DnD | Handles/zones declared | Lifecycle, undo, constraints | ARIA copy, schemas | Visual states | Finalized order |
| Accessibility | Anchors, ARIA roles | Focus, keyboard parity | a11y strings | Visual feedback | Read-only display |
| Routing | – | Logic only | – | – | – |
| Autosave/Sync | – | Orchestration | Copy text | Confirmation visuals | Status readouts |
| Error/Empty/Loading | – | Behavior | Copy text | Visual | Output view |
| Theming | Tokens only | – | – | Style-scoped | – |
| i18n/L10n | – | – | All strings centralized | – | – |
| Performance | – | Transition ≤200 ms | – | Transform/opacity only | – |
| Telemetry (read-only) | – | – | – | – | Metrics only |

### 0.5 Minimal Provenance

Every concern entry records:

* Title  
* One-sentence description  
* Provenance pointer to this section (e.g. Foundation §0.2)

Terminology: "Anchors" \= stable data-anchor="..." selectors created by Build.  
 Anchors must be unique, kebab-case, and remain stable across versions.

### 0.6 Spatial Synchronization (Engine Rule)

Within a Configuration, the sequence order is authoritative across all concerns.  
 If an atomic or container appears in multiple tabs, its relative position must be identical everywhere.  
 Downstream concerns (Logic, Knowledge, Style, Results) attach to Build anchors but cannot reorder or reshape them.

## 1\. Repo Scope Declaration

Repository: Interface  
 Scope: All front-end and interaction logic for Calculogic. Treats the interface as its own concern layer within the larger Calculogic collection.  
 Inherits Universal Foundation §0 without modification.

## 2\. General Concerns (Interface Repository)

### 2.1 Build

Declares structure, anchors, and drop topology; no behavior.  
 Provenance: Foundation §§0.2–0.3

### 2.2 Build → Style (BuildStyle)

Visual styling for Build structures; non-structural only.  
 Provenance: Foundation §0.2

### 2.3 Logic

Handles interaction/state orchestration (routing, validation, DnD).  
 Consumes schemas from Knowledge; enforces constraints at runtime.  
 Provenance: Foundation §§0.2, 0.4

### 2.4 Knowledge

Holds lexicon, constraint schemas, ARIA/i18n strings.  
 Defines; Logic consumes. No rendering or runtime state.  
 Provenance: Foundation §0.2

### 2.5 Results

Renders derived outputs/exports; read-only with respect to state.  
 May apply presentation transforms (grouping/sorting), not computation.  
 Provenance: Foundation §0.2

### 2.6 Results → Style (ResultsStyle)

Themes and styles output visuals (non-structural).  
 Provenance: Foundation §0.2

## 3\. Concern Interaction Rules (Interface)

Tabs (fixed order):  
Build → BuildStyle → Logic → Knowledge → Results → ResultsStyle

Scope: Only Configuration own concern tabs.  
 Projects and Collections aggregate Configurations but never have tabs.  
Hover discovery: Build/Results tabs only (with keyboard/touch parity).  
 Breadcrumbs: Tab → SubView; clicking tab name returns to default sub-view.  
DnD Flow

* Build declares anchors/zones.  
* Logic manages lifecycle and constraints.  
* Knowledge defines schemas \+ ARIA copy.  
* Style handles visuals (no layout changes).  
* Results shows committed order/history.

## 4\. Acceptance Checklists

(same as before, still valid — omitted for brevity)

## 5\. Versioning & Provenance

Treat §0 Universal Foundation as a charter; changes require version bump \+ summary note.  
 Each concern entry includes:  
/\*  
\* Concern: Build  
\* Repo: Interface  
\* Spec: Interface Doc §2.1 (Foundation §§0.2–0.3)  
\*/

### 5.1 Export Mapping

| Concern | Export Filename | Type |
| :---- | :---- | :---- |
| Build | {name}.build.tsx | Structure |
| BuildStyle | {name}.build.css | Styling |
| Logic | {name}.logic.ts | Behavior |
| Knowledge | {name}.knowledge.json or .ts | Lexicon / Schemas |
| Results | {name}.results.ts | Output |
| ResultsStyle | {name}.results.css | Output Styling |

# Concerns and Nested Concerns (Living Draft)

1. Tab Navigation  
   1. Build tab  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
      3. Style  
         1. Concern Description  
         2. Documentation  
            1. User Explanation  
            2. Programmer Explanation  
            3. Creative Explanation  
   2. Logic  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
   3. Knowledge  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
   4. Results  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
      3. Style  
         1. Concern Description  
         2. Documentation  
            1. User Explanation  
            2. Programmer Explanation  
            3. Creative Explanation  
2. Presentation layer  
   1. Configuration Section  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
      3. Placement  
      4. UX  
   2. Atomic components section  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
      3. Placement  
      4. UX  
   3. Search section  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
      3. Placement  
      4. UX  
   4. Inspector section  
      1. Concern Description  
      2. Documentation  
         1. User Explanation  
         2. Programmer Explanation  
         3. Creative Explanation  
      3. Placement  
      4. UX

# Configuration Architecture (Programming Standpoint – Finalized)

## 1\. Collection

A Collection is equivalent to an entire codebase or monorepo.  
 It can contain multiple Projects, shared Knowledge layers, and global Atomic Components.

Each Collection includes:

* A Collection JSON manifest (root configuration for dependency mapping, metadata, and build/export rules).  
* Shared Knowledge (global data sets, constants, or cross-project definitions).  
* Shared Atoms (global primitives available to all projects).  
* Build/export logic that compiles every Project and merges their outputs.

From a development standpoint, a Collection functions like a workspace root (/packages/\* or /apps/\*), where each Project acts as a submodule within the overall system.

## 2\. Project

A Project is equivalent to a package or app inside a codebase — a self-contained, buildable unit such as a form, quiz, tool, or single application view.

Each Project contains:

* Multiple Configuration (each representing one encapsulated logical unit).  
* The six conceptual concerns:  
   Build, Build → Style (BuildStyle), Logic, Knowledge, Results, and Results → Style (ResultsStyle).  
* Its own Project JSON manifest, defining internal configuration order, dependencies, and visibility.

### 2.1 Exported File Structure

When exported, a Project compiles into four primary concern files and two contextual style files:

/project/  
build.tsx  
build.css        // contextual style for Build (BuildStyle)  
logic.ts  
knowledge.json  
results.tsx  
results.css      // contextual style for Results (ResultsStyle)

Each file aggregates the relevant concern sections from all Configuration in the Project.  
 The visual order of components inside each Configuration defines the compilation order across all concern files.

## 3\. Tabs (Concerns)

| Concern | Purpose | Compiled Output | Notes |
| ----- | ----- | ----- | ----- |
| **Build** | Structure and layout of UI/UX elements (containers, sub-containers, and primitives). | `build.tsx` | Declares anchors and topology. |
| **Build → Style (BuildStyle)** | Stylization of the declared structure/input; spacing, color, typography, and motion discipline. | `build.css` | Non-structural; modifies only appearance. |
| **Logic** | Behavior, interaction, and state orchestration (routing, validation, DnD lifecycle). | `logic.ts` | Controls interactivity; no layout or copy. |
| **Knowledge** | Reference data, lexicon, schemas, constraints, and a11y strings. | `knowledge.json` | Informational layer; no rendering or state. |
| **Results** | Derived output and presentation of processed data (summaries, exports, analytics). | `results.tsx` | Read-only; displays derived outcomes. |
| **Results → Style (ResultsStyle)** | Visual treatment of Results outputs; theming, highlighting, spacing. | `results.css` | Optional; applied to result views. |

This model ensures contextual purity — Style layers remain subordinate to their structural or output concerns.

## 4\. Configuration

A Configuration encapsulates a specific feature, field group, or functional module.

Each Configuration contains:

* A Configuration JSON with sections for all six concerns.  
* A unique anchor and ordering index for deterministic export.  
* One or more Containers, each grouping Atomic Components.

Configurations are:

* Encapsulated — internal logic and style are self-contained.  
* Composable — may reference or import other Configurations.  
* Portable — reusable across Projects or Collections.

During export, each Configuration contributes its concern segments to the corresponding files in the Project.  
 Meta data for each element is also emitted as inline comments, making exported code self-documenting.

## 5\. Configuration JSON

A Configuration JSON acts as a declarative blueprint describing how its contents map to concern files.

{  
"id": "core-motivations",  
"build": { "containers": \[ ... \] },  
"build\_style": { "styles": \[ ... \] },  
"logic": { "rules": \[ ... \] },  
"knowledge": { "references": \[ ... \] },  
"results": { "outputs": \[ ... \] },  
"results\_style": { "styles": \[ ... \] }  
}

Export Process

| Step | Concern | Action | Output |
| ----- | ----- | ----- | ----- |
| 1 | Build | Append structure for all Configurations | `build.tsx` |
| 2 | Build → Style | Merge spacing and color rules | `build.css` |
| 3 | Logic | Compile and append rule sets | `logic.ts` |
| 4 | Knowledge | Merge data and reference objects | `knowledge.json` |
| 5 | Results | Assemble render logic and displays | `results.tsx` |
| 6 | Results → Style | Merge styling of output visuals | `results.css` |

## 6\. Containers

A Container groups Atomic Components within a Configuration — defining structure, not folders.

\<section data-anchor="core-motivations"\>  
\<ButtonGroup /\>  
\<Placeholder /\>  
\</section\>

Containers define hierarchy and appear as encapsulated code blocks inside concern files, not separate directories.

## 7\. Atomic Components

Atomic Components are the smallest functional primitives — the system's vocabulary.  
 Examples: TextInput, Checkbox, Slider, IfRule, SumRule.

Atoms are stateless, reusable, and declaratively referenced by Containers and Configuration.  
 They represent the fundamental grammar from which higher-order logic and presentation are composed.

## 8\. Cloning and Editing

When a Configuration or Atomic Component is cloned, Calculogic creates a new JSON instance.  
 All edits modify that live JSON directly — exports always match the builder state.  
 Clones never overwrite originals (immutability by design).

## 9\. Compilation Model

When exporting a Project:

1. Parse all Configuration in declared order.  
2. For each concern tab:  
   * Build → build.tsx  
   * Build → Style → build.css  
   * Logic → logic.ts  
   * Knowledge → knowledge.json  
   * Results → results.tsx  
   * Results → Style → results.css  
3. Flatten all Containers into encapsulated code blocks.  
4. Merge by anchor and index for deterministic export.  
5. Emit meta data as inline comments.

## 10\. Summary

| Concept | Equivalent | Exports As | Behavior |
| ----- | ----- | ----- | ----- |
| Collection | Monorepo / workspace root | Repository root | Houses multiple Projects |
| Project | App / package | Folder | Compiles into concern files |
| Configuration | Feature module | JSON → file sections | Encapsulates primitives |
| Container | Code block / JSX scope | Inline section | Groups atomics |
| Atomic Component | Primitive / function | JSX element / call | Smallest unit |
| Tabs (Concerns) | Separation of responsibilities | Multiple files | Enforces SoC |

# Codebase-Mapped Configuration Hierarchy — Architectural Clarification

**Status:** Architectural planning clarification (October 2026). This section clarifies how the preceding finalized architecture is interpreted across the interface and the codebase. It adds to that section and does not replace it. The concepts describe intended relationships, not implementation. Consult current repository specifications, tests and source code to determine which capabilities exist.

## 1\. The interface is a perspective (established intent)

* The interface exposes an appropriate perspective of the system. It does not define every underlying structural or semantic capability.  
* Four visible top-level tabs (Build, Logic, Knowledge, Results, with styling as modes within them) present six conceptual concerns (Build, BuildStyle, Logic, Knowledge, Results, ResultsStyle). These are two levels, not a contradiction.

## 2\. Hierarchy (established intent)

| Level | Builder meaning | Codebase counterpart |
| :---- | :---- | :---- |
| Collection | Workspace of related projects | Repository or monorepo root |
| Project | Composed unit | A related organizational unit comprising folders, files, and their contributing responsibilities. It may correspond to a package, application, feature, or other bounded part of a codebase |
| Configuration | Concern-separated, reusable logical unit | Related Containers and other contributing elements, possibly across several files and concerns |
| Container | Scoped structure and ordering | A top-level encapsulation within a file |
| Subcontainer | Nested scope | A nested encapsulation; may nest recursively |
| Atomic Component | Reusable primitive | A reusable programming primitive or structural unit treated as atomic at the applicable level of interpretation. Its internal syntax may contain finer-grained elements without making it a Container or Subcontainer |

* A Configuration represents a logical unit whose related Containers and other contributing elements may be distributed across multiple files and concerns. These elements stay independently located within their respective files while sharing an explicit Configuration relationship. A Configuration does not require one file per concern, nor does each file necessarily belong to only one Configuration.  
* Containers contain Subcontainers, not other Containers. Subcontainers may contain Subcontainers to any depth.  
* Earlier passages describe a Configuration as a "module", a "component-like unit" or a "top-level Container". These describe it from different perspectives: as the user-facing editing unit, and as the logical relationship among its contributing elements.

## 3\. Ordering, identity and relationships (established intent, with deferred details)

* The canonical sequence is the authored Build order. Each concern view projects that one structure rather than owning an independent order.  
* Entities have persistent, namespaced IDs that survive moves. A structural position, such as a Validator-style address, is a separate, derived coordinate that changes when the entity moves.  
* Configuration membership is an explicit relationship. Matching positions across files do not by themselves establish that elements belong to the same Configuration.  
* Deferred:  
  * the final ID format (earlier examples mix `cfg-*`, `ctr-*`, `atom-*` and `atomic::`);  
  * the distinction between template IDs (`atomic::…`) and instance IDs (with `originId`);  
  * whether per-concern sequences are stored or derived.

# Configuration Architecture (User-Friendly Explanation – Finalized)

## 1\. Collection

A Collection is your entire creative workspace — the big binder or universe that holds multiple projects and shared data.  
 It can include related forms, quizzes, or systems that connect and share information.

## 2\. Project

A Project is one stand-alone form, quiz, or page inside a Collection.  
 It has six layers that describe what it is, how it feels, how it behaves, what it knows, what it produces, and how results look:

1. Build – what exists and how it's structured  
2. Build → Style – how that structure looks  
3. Logic – how it behaves and responds  
4. Knowledge – what it knows or references  
5. Results – what it produces or shows  
6. Results → Style – how the output looks

When exported, each layer becomes its own file, and all Configuration feed their parts automatically.  
 The order you see in the builder matches the order in the exported files.

## 3\. Configuration

A Configuration is a self-contained section of your project — like one page or topic.  
 It holds Containers, Sub-containers, and Components across all six layers.  
 Each configuration's meta (names, notes, etc.) becomes comments in exported files, so you always know where things came from.

## 4\. Containers and Components

* Containers: main sections (big boxes).  
* Sub-containers: smaller grouped sections inside.  
* Components: fields, sliders, toggles, text inputs.

They organize your logic visually but don't create folders.  
 Think of them as paragraphs and sentences within a document.

## 5\. Atomic Components

Atoms are the smallest blocks — single fields, rules, or visuals.  
 They combine to form everything else.  
 They're like LEGO® bricks for your creative logic.

## 6\. Cloning and Editing

When you clone or edit, you're changing the real JSON live.  
 Exports always mirror exactly what you built.  
 Nothing happens behind the scenes — Calculogic keeps everything synced.

## 7\. How It Fits Together

| Concept | What It Represents | How It Works |
| ----- | ----- | ----- |
| Collection | Your full system | Holds multiple projects |
| Project | One complete form/quiz | Exports as concern files |
| Configuration | Section of your project | Sends each part to right file |
| Container | Group of components | Organizes logic |
| Component / Atom | Field or rule | Smallest unit |

Meta details appear as helpful comments in exported files so anyone can read them clearly.

# Configuration Architecture (Creative / Reasoning-Based Explanation – Finalized)

When you build in Calculogic, you're shaping thought into form — organizing, reasoning, connecting.  
 If you can map or explain it, you can bring it to life here.  
 Calculogic is structured cognition made visible.

## 1\. Collection — Your World or Binder

Your Collection is the universe of ideas — the binder that holds connected creations.  
 It keeps everything coherent as your world expands.

## 2\. Project — One Complete Idea

A Project is a single notebook in that binder.  
 It follows a natural rhythm:

1. Build – define what exists  
2. Build → Style – express how it feels  
3. Logic – show how it moves  
4. Knowledge – what it remembers  
5. Results – what it reveals  
6. Results → Style – how it's experienced

This mirrors creative reasoning: structure → motion → meaning → reflection.

## 3\. Configuration — One Section of Thought

A Configuration is a focused idea — a "page" of your reasoning.  
 Each carries its full internal logic across all layers, ensuring every thought remains clear and modular.

## 4\. Containers & Components — Grammar of Thought

* Containers are paragraphs — main conceptual areas.  
* Sub-containers are smaller sentences inside.  
* Components / Atoms are the words — sliders, inputs, rules.  
   Together, they form living syntax: structure that speaks.

## 5\. Atomic Components — Sparks of Meaning

Atoms are single ideas like:  
 "Input for Empathy," "Slider for Affinity," or "If X \> Y → unlock insight."  
 Each atom's meaning is annotated through meta comments, so the code tells the story of its reasoning.

## 6\. Flow of Reasoning

| Stage | Essence | Meaning |
| ----- | ----- | ----- |
| Build | Define what exists | Structure of thought |
| Build → Style | Express tone | How thought feels |
| Logic | Map cause & effect | Heartbeat of reasoning |
| Knowledge | Hold understanding | Memory of system |
| Results | Reflect outcome | What reasoning produces |
| Results → Style | Give reflection form | How insight is experienced |

## 7\. Principle

Calculogic doesn't separate creation from logic — it reveals their relationship.  
 You build, then express.  
 You reason, then observe.  
 You stylize the journey and its result separately — keeping clarity in every motion.

## 8\. Creative Law

Structure gives shape to meaning.  
 Style gives life to structure.  
 Logic gives motion to both.  
 Knowledge gives coherence.  
 Results give reflection.  
 That is the law of Calculogic — the architecture of thought itself.

# What is Calculogic?

Calculogic is a no-code/low-code visual programming and reasoning system that translates the core principles of programming into a structured, visual, and meta-documented environment.  
 It merges conceptual understanding, logical structure, and practical generation into one unified ecosystem — functioning simultaneously as a builder, engine, and learning aid.

### 🔹 Core Concept

Calculogic is built on a deterministic encapsulation system that mirrors how programming languages organize logic — but makes that structure visible, modular, and self-explanatory.

Every project is made of:

* Atomic Components — the smallest self-contained units of meaning. Each atomic is both a primitive (irreducible unit) and a construct (self-aware rule entity).  
* Containers — encapsulations that hold atomics or other subcontainers, acting like functions or logical groups.  
* Configuration — structured entities that exist across multiple concerns (Build, BuildStyle, Workflow, Knowledge, Results, ResultsStyle), maintaining spatial synchronization across them.  
* Projects and Collections — larger assemblies that hold Configurations, shared types, and global knowledge layers.

This structure ensures every piece of data, logic, and presentation remains aligned and traceable across the system — a mirrored architecture of programming's separation of concerns.

### 🔹 Engine Behavior

The Calculogic Engine enforces spatial synchronization between all concerns:

* Each configuration and its contents occupy the same positional order across every tab.  
* The system automatically tracks where primitives and encapsulations exist across all layers (Build, BuildStyle, etc.), making debugging and comprehension effortless.  
* Meta data (author, type, description, timestamps, visibility) is embedded into the export as human-readable comments, turning code into a self-documenting artifact.

When the engine exports a project, it generates up to six corresponding code files — all in the same conceptual sequence.  
 This ensures that what appears first in the Build tab will appear first in BuildStyle, Logic, and all other concerns — a deterministic alignment absent in traditional codebases.

**The "Engine" is More Than just Synchronization:** The engine doesn't just enforce ordering; it's a **headless runtime** that can execute the logic defined in the visual builder. It's a sandboxed JavaScript environment that runs the exported code.

### 🔹 Meta-System

Every entity in Calculogic — from Configurations to atomics — includes meta that describes its:

* foundational type (structural, computational, declarative, etc.),  
* author and visibility,  
* purpose and logical relationships.

These meta fields not only organize internal logic but also generate inline documentation upon export, making every file self-explanatory.

**Plugin Architecture:** This is a key part of what makes Calculogic extensible. The system is built around plugins (`plugin-standard-ui`, `plugin-advanced-logic`, etc.) that register components and behaviors.

### 🔹 Educational Value

Calculogic doubles as a visual learning system for programming and systems thinking:

* It externalizes concepts like encapsulation, abstraction, flow, and separation of concerns.  
* Users see what professors typically describe abstractly — structure, logic, and data relationships across layers.  
* It teaches programming principles naturally, even when framed as "using the builder," not "writing code."  
* Exported, commented code acts as a living textbook, reinforcing conceptual understanding with direct implementation.

Students and educators can use it as both a hands-on builder and a visual learning aid — bridging the gap between how programmers think and how code is structured.

### 🔹 Philosophy

> Calculogic is designed to make reasoning visible —  
>  to show how systems think before they execute.

It doesn't replace programming; it reveals programming's inner architecture.  
 It gives non-programmers conceptual fluency and gives programmers structural clarity — a shared visual grammar for logic, creativity, and collaboration.

### 🔹 In Essence

Calculogic is:

* a builder for structured logic and visual computation,  
* a meta-literate environment that documents itself,  
* and a bridge between conceptual reasoning, visual design, and traditional programming.

It is both a creative engine and a teaching system, where atomic thought becomes executable structure.

# Calculogic JSON Prototyping Kit

1\) Constants & Enums (recommended)

{  
"\$constants": {  
"concerns": \["Build", "BuildStyle", "Logic", "Knowledge", "Results", "ResultsStyle"\],  
"foundationalTypes": \["Primitive", "StyleUnit", "Computation", "Container", "Reference", "Result"\],  
"containerTypes": \["layout", "function", "conditional", "loop", "evaluator", "group"\],  
"visibility": \["public", "private", "official"\]  
}  
}

# 2\) Base Shapes (composition contract)

> Only the Configuration has concern tabs. Everything inside it is ordered exactly as it appears visually (per tab).

{  
"Configuration": {  
"id": "cfg-uid",  
"type": "Container",  
"meta": {  
"name": "Human Name",  
"author": "System",  
"visibility": "public",  
"created": "2025-10-30T20:00:00Z",  
"updated": "2025-10-30T20:00:00Z",  
"description": "Purpose of this configuration"  
},  
"Build":    { "sequence": \[\] },  
"BuildStyle":{ "sequence": \[\] },  
"Logic": { "sequence": \[\] },  
"Knowledge":{ "sequence": \[\] },  
"Results":  { "sequence": \[\] },  
"ResultsStyle": { "sequence": \[\] }  
},

"Atomic": {  
"id": "atom-uid",  
"type": "AtomicComponent",  
"meta": {  
"foundationalType": "Primitive",  
"label": "User-facing label or intent",  
"notes": "Design/dev notes; becomes a comment on export"  
},  
"data": { }  
},

"ContainerNode": {  
"id": "ctr-uid",  
"type": "Container",  
"meta": {  
"foundationalType": "Container",  
"containerType": "layout",  
"name": "Group or Function Name",  
"notes": "Why this group/function exists"  
},  
"sequence": \[\]  
}  
}

# 3\) Sequence Item Shapes per Concern

Each entry inside a sequence is one of these shapes. Keep visual order.

{  
"SeqAtomic": {  
"kind": "Atomic",  
"ref": "atom-uid",  
"meta": {  
"role": "field\|style\|var\|op\|ref\|result",  
"origin": "ui:dropdown:checkbox",  
"lineage": \["cfg-uid", "ctr-uid?"\]  
},  
"props": { }  
},

"SeqContainer": {  
"kind": "Container",  
"ref": "ctr-uid",  
"meta": {  
"containerType": "layout\|function\|conditional\|loop\|evaluator\|group",  
"origin": "ui:toggle:function"  
},  
"sequence": \[\]  
}  
}

# 4\) Minimal, Valid Example (no subcontainers; two atomics in Build; single items elsewhere)

{  
"id": "cfg-001",  
"type": "Container",  
"meta": {  
"name": "Enneagram Motivation Selector",  
"author": "System",  
"visibility": "public",  
"created": "2025-10-30T20:00:00Z",  
"updated": "2025-10-30T20:00:00Z",  
"description": "Two checkboxes; one results display; synchronized across concerns"  
},

"Build": {  
"sequence": \[  
{  
"kind": "Atomic",  
"ref": "atom-001",  
"meta": {  
"role": "field",  
"origin": "ui:dropdown:checkbox",  
"lineage": \["cfg-001"\]  
},  
"props": {  
"domType": "input",  
"type": "checkbox",  
"label": "I strive to be the best version of myself."  
}  
},  
{  
"kind": "Atomic",  
"ref": "atom-002",  
"meta": {  
"role": "field",  
"origin": "ui:dropdown:checkbox",  
"lineage": \["cfg-001"\]  
},  
"props": {  
"domType": "input",  
"type": "checkbox",  
"label": "Option 2"  
}  
}  
\]  
},

"BuildStyle": {  
"sequence": \[  
{  
"kind": "Atomic",  
"ref": "atom-001",  
"meta": {  
"role": "style",  
"origin": "ui:style:accent-color",  
"lineage": \["cfg-001"\]  
},  
"props": {  
"selector": "\#atom-001",  
"style": {  
"accent-color": "\#4CAF50",  
"margin": "6px"  
}  
}  
},  
{  
"kind": "Atomic",  
"ref": "atom-002",  
"meta": {  
"role": "style",  
"origin": "ui:style:accent-color",  
"lineage": \["cfg-001"\]  
},  
"props": {  
"selector": "\#atom-002",  
"style": {  
"accent-color": "\#2196F3",  
"margin": "6px"  
}  
}  
}  
\]  
},

"Logic": {  
"sequence": \[  
{  
"kind": "Container",  
"ref": "ctr-fn-001",  
"meta": {  
"containerType": "function",  
"origin": "ui:toggle:function",  
"lineage": \["cfg-001"\]  
},  
"sequence": \[  
{  
"kind": "Atomic",  
"ref": "atom-001",  
"meta": { "role": "event", "origin": "ui:logic:onChange", "lineage": \["cfg-001","ctr-fn-001"\] },  
"props": {  
"onChange": {  
"if": "checked \== true",  
"then": "incrementScore('Type3',1)",  
"else": "decrementScore('Type3',1)"  
}  
}  
},  
{  
"kind": "Atomic",  
"ref": "atom-002",  
"meta": { "role": "event", "origin": "ui:logic:onChange", "lineage": \["cfg-001","ctr-fn-001"\] },  
"props": {  
"onChange": {  
"if": "checked \== true",  
"then": "incrementScore('Type4',1)",  
"else": "decrementScore('Type4',1)"  
}  
}  
}  
\]  
}  
\]  
},

"Knowledge": {  
"sequence": \[  
{  
"kind": "Atomic",  
"ref": "atom-001",  
"meta": { "role": "reference", "origin": "ui:map:reference", "lineage": \["cfg-001"\] },  
"props": { "reference": "Enneagram.Type3.Motivation" }  
},  
{  
"kind": "Atomic",  
"ref": "atom-002",  
"meta": { "role": "reference", "origin": "ui:map:reference", "lineage": \["cfg-001"\] },  
"props": { "reference": "Enneagram.Type4.Motivation" }  
}  
\]  
},

"Results": {  
"sequence": \[  
{  
"kind": "Atomic",  
"ref": "atom-res-001",  
"meta": { "role": "result", "origin": "ui:results:calc", "lineage": \["cfg-001"\] },  
"props": {  
"outputKey": "topType",  
"calculation": "argmax(scores)",  
"dependsOn": \["Type3","Type4"\]  
}  
}  
\]  
},

"ResultsStyle": {  
"sequence": \[  
{  
"kind": "Atomic",  
"ref": "atom-resview-001",  
"meta": { "role": "render", "origin": "ui:view:text", "lineage": \["cfg-001"\] },  
"props": {  
"selector": "\#result-display",  
"template": "Your top Enneagram type is: {{ topType }}"  
}  
}  
\]  
},

"atoms": \[  
{  
"id": "atom-001",  
"type": "AtomicComponent",  
"meta": {  
"foundationalType": "Primitive",  
"label": "Motivation Checkbox — Type 3",  
"notes": "Adds to Type3 when selected"  
},  
"data": { "dataType": "boolean", "defaultValue": false }  
},  
{  
"id": "atom-002",  
"type": "AtomicComponent",  
"meta": {  
"foundationalType": "Primitive",  
"label": "Motivation Checkbox — Type 4",  
"notes": "Adds to Type4 when selected"  
},  
"data": { "dataType": "boolean", "defaultValue": false }  
}  
\],

"containers": \[  
{  
"id": "ctr-fn-001",  
"type": "Container",  
"meta": {  
"foundationalType": "Container",  
"containerType": "function",  
"name": "MotivationScoreLogic",  
"notes": "Event handlers for checkbox changes"  
},  
"sequence": \[\]  
}  
\]  
}

# 5\) With Subcontainers (compact pattern)

{  
"Logic": {  
"sequence": \[  
{  
"kind": "Container",  
"ref": "ctr-fn-main",  
"meta": { "containerType": "function", "lineage": \["cfg-002"\] },  
"sequence": \[  
{  
"kind": "Container",  
"ref": "ctr-if-teen",  
"meta": { "containerType": "conditional", "lineage": \["cfg-002","ctr-fn-main"\] },  
"sequence": \[  
{ "kind": "Atomic", "ref": "atom-age", "meta": { "role": "var" }, "props": { "expression": "get('age')" } },  
{ "kind": "Atomic", "ref": "atom-teen-branch", "meta": { "role": "op" }, "props": { "if": "age \>= 13 && age \<= 19", "then": "set('segment','teen')" } }  
\]  
}  
\]  
}  
\]  
}  
}

# 6\) Lineage & Meta-to-Comment Rule (engine hint)

* Every item carries meta and optional lineage (array of ancestor ids).  
* On export, the engine emits ordered code \+ comments using meta (and may include per-property comments when props originate from UI selections).

# 7\) ID & Ordering Rules

* IDs are unique: cfg-\*, ctr-\*, atom-\*.  
* Order is authoritative: the sequence array per concern mirrors the builder's visual order.  
* Cross-tab sync: the same ref must maintain relative position wherever it appears.

# **Programming Primitives & Constructs Specification**

## **0\. Purpose**

Define what Atoms, Containers, and Subcontainers are in Calculogic as first-class Programming Primitives (atoms) and Programming Constructs (containers/scopes), and how they map across concerns, IDs, scope, validation, and export.

---

## **1\. Terms & Canonical Mapping**

Atoms (Programming Primitives)

Indivisible units: inputs, displays, operators, style declarations, data bindings.

Containers (Programming Constructs)

Encapsulate atoms and subcontainers; establish scope, ordering, and inheritance. Cannot be nested in other Containers.

Subcontainers (Nested Constructs / Inner Scopes)

Nested blocks under a container, inheriting parent context with local overrides. Can be nested in other Subcontainers.

Configuration (Module)

Cross-concern module (Build, BuildStyle, Logic, Knowledge, Results, ResultsStyle).

Project (Program); Collection (Package/Ecosystem).

### **Concept Table**

| Programming Concept | Calculogic Entity |
| ----- | ----- |
| Primitive | Atom |
| Construct / Block | Container |
| Inner Scope | Subcontainer |
| Module | Configuration |
| Program | Project |
| Package / Workspace | Collection |

---

## **Concept table addition and adjustment needed**

Configuration is not like a module in programming. It’s like a **concern-separated component in programming**. In typical form builders it’s like a field except it’s not hardcoded spaghetti code like in typical builders. A project is like a module and not like a program in programming. In typical form builders it’s like a form. 

**2\. Invariants (Non-negotiable)**

1. SSOT IR: One IR (Intermediate Representation) is the source of truth for all concerns.

2. Deterministic Order: Visual order in Build is the canonical sequence across all concerns and exports.

3. Separation of Concerns: Build defines what exists; View defines how it looks; Logic defines how it behaves; Knowledge defines what it knows; Results defines what it produces; ResultsStyle defines how outputs look. Cross-concern links synchronize, but concerns never redefine structure.

4. Stable IDs: Every entity has a unique, namespaced ID; collisions are blocked or auto-renamed with audit.

5. Scope Safety: Containers/Subcontainers are lexical scopes. Entities can reference upscope by ID; sibling mutation is disallowed (communicate via bindings/events/state).

6. A11y Baseline: Roles/labels, focus order, contrast, keyboard parity, prefers-reduced-motion honored.

7. Security: Results auto-escaped; HTML/CSS sanitized; Logic runs in an op-allowlist sandbox; CSP \+ SRI required.

---

## **3\. IR Envelope (per Configuration)**

{  
  "irVersion": "1.2.0",  
  "schema": { "id": "cl.ir", "ver": "1.2.0" },  
  "compat": { "idSchema": "1.x", "logicAPI": "\>=2.0 \<3.0" },  
  "migration": {  
    "strategy": "auto \| semi-auto \| manual",  
    "paths": { "1.1.0": "auto", "1.0.0": "migrations/1.0.0-\>1.1.0.js" }  
  }  
}  
---

## **4\. IDs, Namespacing, Collisions**

{  
  "idRules": {  
    "atom":  "atom::{type}::{slug}",  
    "node":  "node::{8charHash}",  
    "ctr":   "ctr::{slug}",  
    "sub":   "sub::{slug}::{8charHash}",  
    "kb":    "kb::{scope}::{type}::{key}",  
    "reservedPrefixes": \["sys::","engine::","plugin::"\]  
  },  
  "idPolicy": {  
    "onImportCollision": "autoRename+audit",  
    "onManualCollision": "block+explain"  
  }  
}  
---

## **5\. Entity Definitions (Normative)**

### **5.1 Atom (Primitive)**

Intent: Indivisible, declarative unit specific to a concern family.

Examples: ui.slider, ui.input, logic.compare, style.rule, result.block, kb.ref.

IR Shape (instance)

{  
  "id": "atom::ui.slider::empathy",  
  "kind": "ui",  
  "type": "ui.slider",  
  "props": {  
    "label": "Empathy",  
    "min": 0,  
    "max": 10,  
    "step": 1,  
    "valueBinding": "state.empathy"  
  },  
  "a11y": { "role": "slider", "ariaLabel": "Empathy" },  
  "meta": { "originId": "template::ui.slider@1.3.0", "desc": "User empathy rating" }  
}

Rules

* Atoms cannot create or reorder structure; they live inside a container/subcontainer.

* Logic atoms manipulate state/flow only; no DOM/style creation.

* Style atoms cannot introduce elements; they target existing anchors/selectors.

* Results atoms render outputs from declared inputs/state; no side-effects.

---

### **5.2 Container (Construct)**

Intent: Structural and semantic scope; owns order and child references.

IR Shape

{  
  "id": "ctr::coreMotivations",  
  "type": "container",  
  "children": \["sub::intro::a1b2c3", "atom::ui.slider::empathy"\],  
  "bindings": {  
    "state": { "segment": "derived.segment" }  
  },  
  "meta": { "anchor": "core-motivations", "desc": "Primary section" }  
}

Rules

* Defines lexical scope for child atoms/subcontainers.

* Provides bindings (state, kb, params) available to descendants.

* May be repeatable (iterables) or conditional (renders via Logic).

---

### **5.3 Subcontainer (Nested Construct)**

Intent: Inner scope with local overrides; inherits parent bindings.

IR Shape

{  
  "id": "sub::intro::a1b2c3",  
  "type": "subcontainer",  
  "children": \["atom::ui.text::introCopy"\],  
  "overrides": { "layout": { "gap": 8 } },  
  "meta": { "anchor": "intro" }  
}

Rules

* Inherits parent bindings; can override or extend.

* Cannot escape or reorder outside its parent container.

---

## **6\. Cross-Concern Organization (per Configuration)**

{  
  "build": {  
    "root": "ctr::coreMotivations",  
    "nodes": \["ctr::coreMotivations","sub::intro::a1b2c3","atom::ui.slider::empathy"\]  
  },  
  "build\_view": {  
    "styles": \[  
      { "select": "\[data-anchor='core-motivations'\]", "props": { "padding": "16px" } }  
    \]  
  },  
  "logic": {  
    "rules": \[  
      {  
        "id": "rule::presence::empathyRequired",  
        "if": { "exists": "atom::ui.slider::empathy" },  
        "then": \[{ "validate": { "target": "atom::ui.slider::empathy", "type": "required" } }\],  
        "origin": "auto"  // link from build.required  
      }  
    \]  
  },  
  "knowledge": {  
    "refs": \[{ "id": "kb::global::traits::empathy", "type": "number", "ver": "2.3.0" }\]  
  },  
  "results": {  
    "blocks": \[{ "id": "result::summary", "from": "state.empathy", "render": "score" }\]  
  },  
  "results\_view": {  
    "styles": \[{ "select": "\[data-result='summary'\]", "props": { "fontWeight": 700 } }\]  
  }  
}  
---

## **7\. Cross-Concern Links (Declarative & Bi-Directional)**

Link Contract Example (Required → Validation)

{  
  "link": "build.required \-\> logic.validation.presence",  
  "forward":  "toggle(required:true) adds rule {origin:auto}",  
  "reverse":  "delete(rule where origin=auto) toggles required:false",  
  "conflict": "if manual rule exists: prompt replace \| keep-both \| cancel",  
  "ui": { "autoIcon": "🔗", "manualIcon": "⛓", "conflictIcon": "⚠️" }  
}

Properties

* Links never create structure; they synchronize semantics across concerns.

* Forward/backward behavior must be deterministic and traceable (origin, lineage).

---

## **8\. Scope, Resolution, & Data Flow**

* Resolution Rules (inner → outer):

  1. Local overrides (subcontainer)

  2. Parent container bindings

  3. Configuration-level bindings / Knowledge refs

  4. Project-level globals (read-only)

* Forbidden: sibling mutation, cross-scope DOM/style creation, implicit globals.

* Events: Atoms emit named events; containers map them to logic actions.

---

## **9\. Validation (Draft / Strict / Import)**

{  
  "validation": {  
    "mode": "draft\|strict\|import",  
    "rules": \["schema","crossRef","perfLimits","security","deps","a11y"\],  
    "severity": { "info": true, "warn": true, "error": true },  
    "publishBlocksOn": \["error"\]  
  }  
}

* Draft: debounced, async; never blocks.

* Strict: blocks publish on errors.

* Import: renames on collision \+ writes an audit trail.

---

## **10\. Performance Budgets**

{  
  "complexityLimits": {  
    "base": { "maxComponentsPerContainer": 50, "maxNestingDepth": 5 },  
    "profiles": { "mobile": { "maxComponentsPerContainer": 20 } },  
    "warnAtPercent": \[80,90,100\],  
    "degradation": "virtualize \| warn"  
  }  
}

UI shows a live complexity meter; telemetry (opt-in) samples perf beacons.

---

## **11\. Security & A11y (Baseline)**

{  
  "security": {  
    "sandbox": { "runner": "webworker", "allow": \["timers","math"\], "deny": \["fetch","eval","dom","storage"\] },  
    "templateEscaping": "auto-escape-html",  
    "sanitizers": { "html": "DOMPurify", "style": "strict", "logic": "op-allowlist" },  
    "csp": "default-src 'none'; img-src data:; style-src 'self'; script-src 'self' 'strict-dynamic'",  
    "sri": true  
  },  
  "a11y": {  
    "rolesRequired": true,  
    "labelsRequired": true,  
    "minContrast": 4.5,  
    "keyboardParity": true,  
    "minTouchTargetPx": 44  
  }  
}  
---

## **12\. Export Shape (Deterministic)**

/export/  
  build.tsx         /\* @calc:generated(ir="1.2.0", source="project::cfg::...") \*/  
  build.css  
  logic.ts  
  knowledge.json  
  results.tsx  
  results.css

* Generated blocks are guarded; optional user regions are explicit and never overwritten.

* Prettier/eslint/a11y lint run inside generator; exports must pass clean.

---

## **13\. Testing & Goldens**

{  
  "testSuite": {  
    "name": "EmpathyRequired",  
    "target": "ctr::coreMotivations",  
    "assertions": \[  
      "exists(atom::ui.slider::empathy)",  
      "link(build.required \-\> logic.validation.presence)"  
    \],  
    "goldenExports": \["build.tsx","logic.ts","results.tsx"\],  
    "perfBudgets": { "previewRenderMs\_p50": 12, "publishMs\_p95": 800 }  
  }  
}

* Round-trip: IR → Export → Parse → IR′ must preserve structure/order/IDs.

* Golden diffs enforce template stability.

---

## **14\. Worked Example (Minimal)**

Build

{  
  "id": "ctr::coreMotivations",  
  "children": \["atom::ui.slider::empathy"\]  
}

BuildStyle

{ "styles": \[{ "select": "\[data-anchor='core-motivations'\]", "props": { "padding":"16px" } }\] }

Logic (via link from required)

{  
  "rules": \[{  
    "id":"rule::presence::empathyRequired",  
    "validate": { "target":"atom::ui.slider::empathy", "type":"required" },  
    "origin":"auto"  
  }\]  
}

Results

{ "blocks": \[{ "id":"result::summary", "from":"state.empathy", "render":"score" }\] }  
---

## **15\. Traceability Matrix (excerpt)**

| Spec Rule | UI Indicator | Test | Export Evidence |
| ----- | ----- | ----- | ----- |
| Deterministic order | Reorder handle mirrors tabs | order-consistency.spec | file order stable |
| Required → Validation link | 🔗 icon on rule | required-link.spec | logic.ts presence rule |
| ID collision policy | Modal \+ audit log | import-collision.spec | renamed IDs \+ audit.json |
| A11y roles/labels | A11y linter badge | a11y.spec | lint pass report |

---

## **16\. ADR Reference (sample)**

ADR-007: Cross-Concern Links are Declarative & Bi-Directional

Status: Accepted — Provides deterministic sync; resolves conflicts via explicit policy; prevents drift.

---

Outcome: With this section, Atoms and (Sub)Containers are formally defined as programming primitives and constructs, governed by scope and concern separation, linked deterministically across layers, validated against clear rules, and exported into a reproducible six-file layout that Calculogic can regenerate byte-for-byte from the IR.

# Potentially for later

{  
  "catalogVersion": "1.2.0",  
  "atoms": \[  
    /\* ───────────── UI (HTML primitives) ───────────── \*/  
    { "id": "ui.text",     "kind": "ui",  
      "props": { "value":{"type":"string"}, "as":{"type":"enum","values":\["p","span","h1","h2","h3","h4","h5","h6"\],"default":"p"} },  
      "a11y": { "labelRequired": false } },

    { "id": "ui.input",    "kind": "ui",  
      "props": { "type":{"type":"enum","values":\["text","number","email","password"\],"default":"text"},  
                 "label":{"type":"string"}, "placeholder":{"type":"string"},  
                 "min":{"type":"number"}, "max":{"type":"number"}, "step":{"type":"number"},  
                 "valueBinding":{"type":"string"} },  
      "events": \["onChange","onBlur"\], "a11y": { "labelRequired": true } },

    { "id": "ui.checkbox", "kind": "ui",  
      "props": { "label":{"type":"string"}, "checked":{"type":"boolean"}, "valueBinding":{"type":"string"} },  
      "events": \["onChange"\], "a11y": { "labelRequired": true } },

    { "id": "ui.select",   "kind": "ui",  
      "props": { "label":{"type":"string"},  
                 "options":{"type":"list","items":{"type":"object","props":{"value":"string","label":"string"}}},  
                 "valueBinding":{"type":"string"} },  
      "events": \["onChange"\], "a11y": { "labelRequired": true } },

    { "id": "ui.button",   "kind": "ui",  
      "props": { "label":{"type":"string"}, "variant":{"type":"enum","values":\["solid","ghost","link"\],"default":"solid"} },  
      "events": \["onClick"\], "a11y": {} },

    { "id": "ui.image",    "kind": "ui",  
      "props": { "src":{"type":"string"}, "alt":{"type":"string"}, "width":{"type":"number"}, "height":{"type":"number"}, "fit":{"type":"enum","values":\["cover","contain","fill","none","scale-down"\]} },  
      "a11y": { "altRequired": true } },

    { "id": "ui.link",     "kind": "ui",  
      "props": { "href":{"type":"string"}, "label":{"type":"string"}, "target":{"type":"enum","values":\["\_self","\_blank"\],"default":"\_self"}, "rel":{"type":"string"} },  
      "events": \["onClick"\], "a11y": {} },

    { "id": "ui.form",     "kind": "ui",  
      "props": { "method":{"type":"enum","values":\["get","post"\],"default":"get"}, "action":{"type":"string"} },  
      "events": \["onSubmit"\], "a11y": {} },

    { "id": "ui.icon",     "kind": "ui",  
      "props": { "name":{"type":"string"}, "title":{"type":"string"}, "ariaHidden":{"type":"boolean","default":false} },  
      "a11y": {} },

    { "id": "ui.progress", "kind": "ui",  
      "props": { "value":{"type":"number"}, "max":{"type":"number","default":100}, "label":{"type":"string"} },  
      "a11y": { "labelRequired": false } },

    { "id": "ui.details",  "kind": "ui",  
      "props": { "summary":{"type":"string"}, "open":{"type":"boolean","default":false} },  
      "a11y": {} },

    /\* ───────────── Layout (constructs/scopes) ───────────── \*/  
    { "id": "layout.stack","kind":"layout",  
      "props": { "direction":{"type":"enum","values":\["row","column"\],"default":"column"},  
                 "gap":{"type":"number","default":8},  
                 "align":{"type":"enum","values":\["start","center","end","stretch"\],"default":"start"},  
                 "justify":{"type":"enum","values":\["start","center","end","between"\],"default":"start"},  
                 "wrap":{"type":"boolean","default":false} } },

    { "id": "layout.grid", "kind":"layout",  
      "props": { "columns":{"type":"number","default":2}, "rows":{"type":"number"}, "gap":{"type":"number","default":8}, "min":{"type":"number","default":250} } },

    { "id": "layout.group","kind":"layout",  
      "props": { "as":{"type":"enum","values":\["div","section","fieldset"\],"default":"div"}, "legend":{"type":"string"} } },

    { "id": "layout.repeat","kind":"layout",  
      "props": { "from":{"type":"expression"}, "itemName":{"type":"string"} } },

    /\* ───────────── Style (CSS primitives) ───────────── \*/  
    { "id": "style.rule",  "kind":"style",  
      "props": { "select":{"type":"selector"}, "props":{"type":"object"} } },

    { "id": "style.var",   "kind":"style",  
      "props": { "name":{"type":"string"}, "value":{"type":"string"} } },

    { "id": "style.query", "kind":"style",  
      "props": { "type":{"type":"enum","values":\["container","media"\],"default":"container"}, "when":{"type":"string"} } },

    { "id": "style.flex",  "kind":"style",  
      "props": { "select":{"type":"selector"}, "direction":{"type":"enum","values":\["row","column"\]}, "gap":{"type":"number"}, "justify":{"type":"string"}, "align":{"type":"string"}, "wrap":{"type":"boolean"} } },

    { "id": "style.grid-template","kind":"style",  
      "props": { "select":{"type":"selector"}, "cols":{"type":"string"}, "rows":{"type":"string"}, "areas":{"type":"array"} } },

    { "id": "style.motion","kind":"style",  
      "props": { "select":{"type":"selector"}, "transition":{"type":"string"}, "duration":{"type":"number"}, "easing":{"type":"string"} } },

    /\* ───────────── Logic (TS primitives) ───────────── \*/  
    { "id": "logic.state",   "kind":"logic",  
      "props": { "name":{"type":"string"}, "type":{"type":"enum","values":\["number","string","boolean","object"\],"default":"number"}, "initial":{"type":"any"} } },

    { "id": "logic.compute", "kind":"logic",  
      "props": { "expr":{"type":"expression"} } },

    { "id": "logic.if",      "kind":"logic",  
      "props": { "cond":{"type":"expression"} } },

    { "id": "logic.on",      "kind":"logic",  
      "props": { "event":{"type":"enum","values":\["onChange","onClick","onSubmit"\]}, "target":{"type":"ref"}, "do":{"type":"actionList"} } },

    { "id": "logic.validate","kind":"logic",  
      "props": { "target":{"type":"ref"}, "rule":{"type":"enum","values":\["required","range","pattern"\]}, "args":{"type":"object"} } },

    { "id": "logic.validateGroup","kind":"logic",  
      "props": { "group":{"type":"ref"}, "rule":{"type":"enum","values":\["maxSelected"\]}, "args":{"type":"object"} } },

    { "id": "logic.showHide","kind":"logic",  
      "props": { "target":{"type":"ref"}, "when":{"type":"expression"} } },

    { "id": "logic.repeat",  "kind":"logic",  
      "props": { "list":{"type":"ref\|array"}, "itemName":{"type":"string"} } },

    { "id": "logic.toggle",  "kind":"logic",  
      "props": { "target":{"type":"ref"}, "default":{"type":"boolean","default":false}, "onTrue":{"type":"actionList"}, "onFalse":{"type":"actionList"} } },

    { "id": "logic.delay",   "kind":"logic",  
      "props": { "ms":{"type":"number"}, "then":{"type":"actionList"} } },

    { "id": "logic.bind",    "kind":"logic",  
      "props": { "from":{"type":"expression"}, "to":{"type":"ref.prop"} } },

    { "id": "logic.route",   "kind":"logic",  
      "props": { "path":{"type":"string"}, "when":{"type":"expression"} } },

    /\* ───────────── Knowledge (data primitives) ───────────── \*/  
    { "id": "kb.const",   "kind":"kb",  
      "props": { "key":{"type":"string"}, "value":{"type":"any"} } },

    { "id": "kb.list",    "kind":"kb",  
      "props": { "key":{"type":"string"}, "items":{"type":"array"} } },

    { "id": "kb.map",     "kind":"kb",  
      "props": { "key":{"type":"string"}, "entries":{"type":"object"} } },

    { "id": "kb.enum",    "kind":"kb",  
      "props": { "key":{"type":"string"}, "values":{"type":"array"} } },

    { "id": "kb.schema",  "kind":"kb",  
      "props": { "name":{"type":"string"}, "fields":{"type":"object"} } },

    { "id": "kb.ref",     "kind":"kb",  
      "props": { "key":{"type":"string"}, "scope":{"type":"enum","values":\["local","project","global"\],"default":"local"}, "fallback":{"type":"any"} } },

    /\* ───────────── Results (output primitives) ───────────── \*/  
    { "id": "result.text",  "kind":"result",  
      "props": { "value":{"type":"expression"}, "as":{"type":"enum","values":\["p","span","h3"\],"default":"p"} } },

    { "id": "result.block", "kind":"result",  
      "props": { "from":{"type":"expression"}, "renderer":{"type":"enum","values":\["score","json","list"\],"default":"score"} } },

    { "id": "result.list",  "kind":"result",  
      "props": { "from":{"type":"expression"},  
                 "sortBy":{"type":"string"},  
                 "order":{"type":"enum","values":\["asc","desc"\],"default":"desc"},  
                 "itemTemplate":{"type":"enum","values":\["text","json","score"\],"default":"score"} } },

    /\* ───────────── Meta/System (educational & tooling) ───────────── \*/  
    { "id": "meta.comment", "kind":"meta",  
      "props": { "text":{"type":"string"}, "author":{"type":"string"}, "concern":{"type":"enum","values":\["Build","BuildStyle","Logic","Knowledge","Results","ResultsStyle"\]} } },

    { "id": "meta.example", "kind":"meta",  
      "props": { "of":{"type":"ref"}, "text":{"type":"string"} } },

    { "id": "system.anchor","kind":"system",  
      "props": { "ref":{"type":"string"}, "targetConcern":{"type":"enum","values":\["Build","BuildStyle","Logic","Knowledge","Results","ResultsStyle"\]} } },

    { "id": "system.debug", "kind":"system",  
      "props": { "expr":{"type":"expression"}, "label":{"type":"string"} } },

    { "id": "system.doc-block","kind":"system",  
      "props": { "title":{"type":"string"}, "body":{"type":"string"} } }  
  \]  
}

Notes

* Keep Build → BuildStyle → Logic → Knowledge → Results → ResultsStyle export mapping 1:1.

* A11y: enforce labels for form controls, valid alt on ui.image, keyboard parity.

* Security: Results auto-escape; style allowlist; logic runs in an allowlisted sandbox.

* Determinism: visual order in Build remains canonical across all generated files.

# MVP Atomic Catalog V1.0.0

Below is an **MVP Atomic Catalog** that’s *just* what you need to express an Enneagram project (HTML \+ CSS \+ TS/TSX), plus a **separate list for exporter auto-writes**, and then a final **“extras / niceties”** section.

## **1\. Exporter auto-write layer (TSX / TS / CSS)**

These are **not atoms**. The engine just does them automatically based on file type, so you never model them in the catalog.

### **build.tsx**

Exporter auto-writes:

* `import React from "react";`

* `import "./build.css";`

Top-level component shell, e.g.:

 export function EnneagramBuild() {  
  // generated from Build concern (ui.\*, layout.\*)  
  return (  
    \<\>  
      {/\* ... \*/}  
    \</\>  
  );  
}

* 

### **results.tsx**

* `import React from "react";`

* `import "./results.css";`

Top-level component, e.g.:

 export function EnneagramResults(props: { results: EnneagramResultsModel }) {  
  // generated from Results concern (result.\*)  
  return (  
    \<\>  
      {/\* ... \*/}  
    \</\>  
  );  
}

* 

### **logic.ts**

Module shell, e.g.:

 // generated from Logic concern (logic.\*)  
export const EnneagramLogic \= {  
  initState,  
  evaluate,  
  // ...  
};

*   
* Type imports if needed (from `knowledge.json` schemas, etc.).

### **knowledge.json**

* Plain JSON file: no extra boilerplate, just the merged `kb.*` atoms.

### **CSS files**

* `build.css` / `results.css`:

  * File header comments (optional) like `/* Generated by Calculogic – Build styles */`

  * Nothing else is auto-magic; everything comes from `style.*` atoms.

---

## **2\. MVP Atomic Catalog – Enneagram Core (v1.0)**

This is the **minimal set** you need to represent:

* The intro \+ questions UI

* The CSS you showed

* The Enneagram logic \+ rating engine

* The structured results view

{  
  "catalogVersion": "1.0.0",  
  "atoms": \[

    /\* ───────────── UI (HTML primitives used) ───────────── \*/

    {  
      "id": "ui.text",  
      "kind": "ui",  
      "props": {  
        "value": { "type": "string" },  
        "as": {  
          "type": "enum",  
          "values": \["p", "span", "h1", "h2", "h3", "h4", "h5", "h6"\],  
          "default": "p"  
        }  
      },  
      "a11y": { "labelRequired": false }  
    },

    {  
      "id": "ui.form",  
      "kind": "ui",  
      "props": {  
        "method": { "type": "enum", "values": \["get", "post"\], "default": "get" },  
        "action": { "type": "string" }  
      },  
      "events": \["onSubmit"\],  
      "a11y": {}  
    },

    {  
      "id": "ui.checkbox",  
      "kind": "ui",  
      "props": {  
        "label": { "type": "string" },  
        "checked": { "type": "boolean" },  
        "valueBinding": { "type": "string" }  /\* e.g. ratings\["M1"\] \*/  
      },  
      "events": \["onChange"\],  
      "a11y": { "labelRequired": true }  
    },

    {  
      "id": "ui.select",  
      "kind": "ui",  
      "props": {  
        "label": { "type": "string" },  
        "options": {  
          "type": "list",  
          "items": {  
            "type": "object",  
            "props": { "value": "string", "label": "string" }  
          }  
        },  
        "valueBinding": { "type": "string" }  
      },  
      "events": \["onChange"\],  
      "a11y": { "labelRequired": true }  
    },

    {  
      "id": "ui.button",  
      "kind": "ui",  
      "props": {  
        "label": { "type": "string" },  
        "variant": {  
          "type": "enum",  
          "values": \["solid", "ghost", "link"\],  
          "default": "solid"  
        }  
      },  
      "events": \["onClick"\],  
      "a11y": {}  
    },

    {  
      "id": "ui.details",  
      "kind": "ui",  
      "props": {  
        "summary": { "type": "string" },  
        "open": { "type": "boolean", "default": false }  
      },  
      "a11y": {}  
    },

    /\* ───────────── Layout (sections / containers) ───────────── \*/

    {  
      "id": "layout.group",  
      "kind": "layout",  
      "props": {  
        "as": {  
          "type": "enum",  
          "values": \["div", "section", "fieldset"\],  
          "default": "div"  
        },  
        "legend": { "type": "string" }  
      }  
    },

    {  
      "id": "layout.stack",  
      "kind": "layout",  
      "props": {  
        "direction": {  
          "type": "enum",  
          "values": \["row", "column"\],  
          "default": "column"  
        },  
        "gap": { "type": "number", "default": 8 },  
        "align": {  
          "type": "enum",  
          "values": \["start", "center", "end", "stretch"\],  
          "default": "start"  
        },  
        "justify": {  
          "type": "enum",  
          "values": \["start", "center", "end", "between"\],  
          "default": "start"  
        },  
        "wrap": { "type": "boolean", "default": false }  
      }  
    },

    {  
      "id": "layout.repeat",  
      "kind": "layout",  
      "props": {  
        "from": { "type": "expression" },   /\* e.g. kb.map('motivations').entries \*/  
        "itemName": { "type": "string" }    /\* e.g. "option" \*/  
      }  
    },

    /\* ───────────── Style (CSS primitives actually needed) ───────────── \*/

    {  
      "id": "style.rule",  
      "kind": "style",  
      "props": {  
        "select": { "type": "selector" },  
        "props": { "type": "object" }       /\* { margin: "0", padding: "0", ... } \*/  
      }  
    },

    {  
      "id": "style.flex",  
      "kind": "style",  
      "props": {  
        "select": { "type": "selector" },  
        "direction": {  
          "type": "enum",  
          "values": \["row", "column"\],  
          "default": "row"  
        },  
        "gap": { "type": "number" },  
        "justify": { "type": "string" },  /\* e.g. "space-between" \*/  
        "align": { "type": "string" },    /\* e.g. "center" \*/  
        "wrap": { "type": "boolean" }  
      }  
    },

    /\* (You \*can\* implement collapsible transitions with style.rule only;  
       style.motion is nice-to-have and listed later.) \*/

    /\* ───────────── Logic (Workflow – used by Enneagram) ───────────── \*/

    {  
      "id": "logic.state",  
      "kind": "logic",  
      "props": {  
        "name": { "type": "string" },       /\* e.g. "ratings", "selectedCount" \*/  
        "type": {  
          "type": "enum",  
          "values": \["number", "string", "boolean", "object"\],  
          "default": "object"  
        },  
        "initial": { "type": "any" }  
      }  
    },

    {  
      "id": "logic.if",  
      "kind": "logic",  
      "props": {  
        "cond": { "type": "expression" }    /\* e.g. selectedCount\["Motivations"\] \> 4 \*/  
      }  
    },

    {  
      "id": "logic.compute",  
      "kind": "logic",  
      "props": {  
        "expr": { "type": "expression" }    /\* scoring, sorting, wings, etc. \*/  
      }  
    },

    {  
      "id": "logic.on",  
      "kind": "logic",  
      "props": {  
        "event": {  
          "type": "enum",  
          "values": \["onChange", "onClick", "onSubmit"\],  
          "default": "onClick"  
        },  
        "target": { "type": "ref" },        /\* e.g. ref("calculate-button") \*/  
        "do": { "type": "actionList" }      /\* engine-specific: sequence of logic actions \*/  
      }  
    },

    {  
      "id": "logic.validateGroup",  
      "kind": "logic",  
      "props": {  
        "group": { "type": "ref" },         /\* e.g. group of checkboxes \*/  
        "rule": {  
          "type": "enum",  
          "values": \["maxSelected"\],  
          "default": "maxSelected"  
        },  
        "args": { "type": "object" }        /\* { max: 4 } \*/  
      }  
    },

    /\* ───────────── Knowledge (data tables \+ constants) ───────────── \*/

    {  
      "id": "kb.const",  
      "kind": "kb",  
      "props": {  
        "key": { "type": "string" },        /\* e.g. "categories", "categoryNames" \*/  
        "value": { "type": "any" }  
      }  
    },

    {  
      "id": "kb.list",  
      "kind": "kb",  
      "props": {  
        "key": { "type": "string" },  
        "items": { "type": "array" }        /\* e.g. \["M","F","D","W","S"\] \*/  
      }  
    },

    {  
      "id": "kb.map",  
      "kind": "kb",  
      "props": {  
        "key": { "type": "string" },        /\* "motivations", "fears", etc. \*/  
        "entries": { "type": "object" }     /\* M1..M9, F1..F9: description, type, function \*/  
      }  
    },

    /\* ───────────── Results (output primitives actually used) ───────────── \*/

    {  
      "id": "result.text",  
      "kind": "result",  
      "props": {  
        "value": { "type": "expression" },  /\* e.g. "Dominant: " \+ type \+ " (score …)" \*/  
        "as": {  
          "type": "enum",  
          "values": \["p", "span", "h3"\],  
          "default": "p"  
        }  
      }  
    },

    {  
      "id": "result.list",  
      "kind": "result",  
      "props": {  
        "from": { "type": "expression" },   /\* e.g. enneagramTypeRatings, sortedJungianFunctions \*/  
        "sortBy": { "type": "string" },     /\* e.g. "rating" \*/  
        "order": {  
          "type": "enum",  
          "values": \["asc", "desc"\],  
          "default": "desc"  
        },  
        "itemTemplate": {  
          "type": "enum",  
          "values": \["text", "score", "json"\],  
          "default": "score"  
        }  
      }  
    }

  \]  
}

That’s the **true MVP**: if you had **only those atoms**, you could implement:

* The intro text

* The full five-question Enneagram form (checkbox \+ rating select)

* The logic for counting, rating, wings, sorting

* The knowledge tables (M/F/D/W/S, types, functions)

* The structured, collapsible results.

---

## **3\. Extras / Niceties (can come later, or live at end of catalog)**

These are the **“nice-to-have” atoms** you had before. They’re not exporter boilerplate; they’re just not strictly required for the Enneagram MVP:

### **Extra UI / Layout**

* `ui.image` – for logos, illustrations.

* `ui.link` – for “learn more” links.

* `ui.icon` – for icons in buttons or headings.

* `ui.progress` – progress bar (e.g. “Question 3 of 5”).

* `layout.grid` – responsive grids if you want fancier layouts.

### **Extra Style**

* `style.var` – design tokens (`--color-primary`, spacing scale).

* `style.query` – container/media queries for responsive rules.

* `style.grid-template` – CSS grid areas.

* `style.motion` – animation/transition presets for collapsibles.

### **Extra Logic**

* `logic.validate` – field-level validation (required, range, pattern).

* `logic.showHide` – imperatively show/hide elements outside `<details>`.

* `logic.repeat` – logic-side loops if you want to explicitly model iteration.

* `logic.toggle` – boolean toggling with side effects.

* `logic.delay` – time-based flows.

* `logic.bind` – linking computed expressions into specific props.

* `logic.route` – multi-page routing within a project.

### **Extra Knowledge**

* `kb.enum` – named enumerations.

* `kb.schema` – structured data models for stricter typing.

* `kb.ref` – cross-config / cross-project references.

### **Meta / System**

* `meta.comment` – human comments per concern (super nice in exports).

* `meta.example` – “here’s an example usage” fragments.

* `system.anchor` – cross-concern linking (Build → Logic → Results).

* `system.debug` – debug hooks (logs, probes).

* `system.doc-block` – top-level documentation chunks in the project.

You can **keep all of these in the catalog**, but mentally treat them as:

* **Core / required**: the MVP subset above.

* **Extended / optional**: everything in this section, which you’ll “turn on” as Calculogic matures.

That way your living document stays clean: you know exactly which atoms are necessary to recreate the Enneagram test, which ones are future-power, and what the exporter will simply auto-write for you.

# JSON Rules & Structural Requirements

This document defines how Calculogic's JSON structure behaves.  
 It enforces compatibility, modular safety, and clean separation across Atomic Components, Configurations, and Knowledge-linked logic.

🟨 Status: Living draft. This will evolve as features expand and will later be encoded in Zod-based validation schemas.

## 1\. 🧱 Atomic Component Design

Definition:  
 Atomic Components are the smallest reusable building blocks.  
 They contain no domain-specific meaning — only structure and behavior potential.

Required fields:

id, type, props, defaults

Naming:

* Original templates must start with the prefix:  
   "id": "atomic::\<componentName\>"  
  * Example: "id": "atomic::slider"

Rules:

* Must be generic and reusable (e.g., a slider with min/max, but not what it measures).  
* Must not include domain terms (e.g., "trait": "empathy").  
* Must be defined once and cloned into Configurations.

Example:

{  
"id": "atomic::slider",  
"type": "slider",  
"props": { "min": 1, "max": 10 },  
"defaults": { "label": "New Slider", "step": 1 }  
}

## 2\. 🧬 Cloning Behavior & ID Conflict Prevention

When a user drags an atomic component into a Configuration, it is cloned.

Clone requirements:

* Must generate a new unique id  
* Must retain originId (points to the source atomic template)  
* Must never reuse the "atomic::" prefix

Suggested clone ID pattern:

\<labelSlug\>\_\<randomSuffix\>

Example: "id": "empathySlider\_82h4"

Validation:

* No duplicate ids within a configuration.  
* Reserved words (like score, result, trait) cannot appear unless namespaced.

Example:

{  
"id": "empathySlider\_82h4",  
"originId": "atomic::slider",  
"type": "slider"  
}

## 3\. 📤 Configuration Sharing & Import Rules

In Calculogic, a **Configuration** is itself a top-level **Container**.

The difference is semantic: a *Configuration* is a named, shareable container that represents a user-created field blueprint across concerns. Sub-containers are internal groupings within it. Structurally, they follow the same rules.

When importing, duplicating, or sharing Configuration:

* The system must detect ID conflicts.  
* Conflict resolution offers:  
  * Prompt user to rename  
  * Auto-rename (add suffix)  
  * Block import if unresolved

This prevents namespace collisions across Projects and Collections.

## 4\. 📚 Knowledge Referencing

Knowledge objects define reusable information across forms, quizzes, or projects.

Naming format (namespaced):

kb::\<scope\>::\<type\>::\<key\>

Examples:

kb::global::traits::empathy  
kb::user\_123::archetypes::trickster  
kb::form\_98::narrative::climaxTypes

Optional version locking:

{  
"reference": "kb::global::traits::empathy",  
"lockedVersion": "v1.0"  
}

Knowledge references must match an existing entry in the Knowledge tab JSON (knowledge.json).

## 5\. 🛡 Reserved System Fields

These keys are system-protected and must not be overridden.

Reserved keys:

id, label, type, originId, props, visibility,  
version, createdAt, updatedAt

User-defined metadata must be nested under:

props.custom  
meta.userNotes

## 6\. 🔗 Interconnectedness (Future Consideration)

Eventually, Configuration and Knowledge objects may link across Projects or Collections.

Example declaration:

"dependencies": \[  
{  
"ref": "configuration::user\_542::shared\_slider\_pack",  
"usage": "read",  
"onConflict": "prompt"  
}  
\]

Enables:

* Reuse of official/user-created Configuration  
* Dynamic Knowledge syncing  
* Shared traits or results across templates

Future validation needs:

* Cross-link checks  
* Scoped permissions  
* Circular dependency detection  
* Graceful fallback for broken references

## 7\. 📂 Tab-Specific Structural Rules

Tabs correspond to concern layers (Build, BuildStyle, Logic, Knowledge, Results, ResultsStyle).  
 Each tab references the same container/component IDs; they attach scoped data rather than duplicate structure. 

### 🔹 Build

Defines the structural hierarchy:

* Containers, subcontainers, and components  
* Each component must have:  
  * A unique id (per configuration)  
  * A valid atomic type  
* Components cannot nest directly inside other components.  
* Containers must wrap all visible elements.  
* Build declares anchors (data-anchor) for cross-layer references.

### 🔹 BuildStyle

Defines the visual styling of Build elements:

* Styling must use approved atomic CSS props (e.g., margin, color, font-size).

* Each rule must declare a scope:

   "scope": "build" \| "results" \| "both"

* Must not introduce new layout regions or inject behavior.

### 🔹 Logic

Defines behavioral rules and interaction orchestration.

* Supports:  
  * Conditionals  
  * Mathematical operations (sum, avg, min, max)  
  * Variable assignments and validations  
* Every reference (e.g., slider1.value) must correspond to an existing Build element.  
* Logic may read and compute, but cannot create or mutate structure.  
* Logic outputs may be consumed by Results only.

### 🔹 Knowledge

Holds reusable data, lexicons, schemas, and constraint definitions.

All external references must follow:

 kb::\<scope\>::\<type\>::\<key\>

*   
* Traits or keys used in Logic or Results must exist here.  
* Optional lockedVersion for compatibility snapshots.

### 🔹 Results

Defines derived outputs (summaries, exports, analytics).

* May use:  
  * Template strings (\${empathyScore})  
  * Conditional outputs (if score \> 8 → "High Empathy")  
  * Category mappings or thresholds  
* May read from Logic but not mutate Build state.  
* Results are read-only reflections of behavior.

### 🔹 ResultsStyle

Defines styling of outputs:

* Can highlight values, colorize categories, or theme charts.  
* Must not add new regions or introduce new interactivity.

## 8\. 🏷 Naming & Consistency Rules

Ensures clean structure and safe reuse across Configurations.

| Element Type | Rule |
| ----- | ----- |
| **id** | camelCase or `labelSlug_suffix` |
| **originId** | must start with `atomic::` |
| **knowledge keys** | `kb::<scope>::<type>::<key>` |
| **CSS className** | kebab-case or BEM |
| **variables** | camelCase |
| **templates** | must not contain raw JS |

Reserved Words (forbid unless namespaced):  
 score, result, trait, type, id, form, configuration, submit, calculate, data, output

Validation actions:

* Warn if non-unique IDs  
* Error if invalid patterns  
* Auto-suggest corrections (e.g., empathy-slider → empathySlider)

## 9\. 🧪 Validation Behavior & Enforcement Modes

Supports multiple modes for flexible authoring, import, and publishing.

| Mode | When Used | Behavior |
| ----- | ----- | ----- |
| **Strict** | Publishing, official templates | Hard errors on all violations |
| **Lenient** | Active building | Warnings only; allows placeholders |
| **Import** | Importing external JSON | Prompts or auto-renames conflicts |
| **Reference Check** | On Save/Export | Ensures all references resolve |
| **Dry-Run (Future)** | Preview Mode | Simulates runtime behavior and warns |

| Mode | Trigger | Actor | Override Permission |
| ----- | ----- | ----- | ----- |
| Strict | Publish / Clone Official | System | Admin confirmation |
| Lenient | Active Editing | User | Auto (temporary) |
| Import | JSON Import | System \+ User | User choice |
| Reference Check | Save / Export | System | None |
| Dry-Run | Preview | User | N/A |

### Error Categories

| Type | Description | Example |
| ----- | ----- | ----- |
| **Structural** | Improper hierarchy | Component outside container |
| **Reference** | Missing target | Logic references `slider2` that doesn’t exist |
| **Conflict** | Duplicate or reserved name | Two components with `id: "score"` |
| **Invalid Format** | Naming or syntax error | `user-name` instead of `userName` |
| **Unsafe Link** | Broken dependency | Missing `kb::form_12::trait::empathy` |

### Future Enhancements

* Auto-correction options:  
  * "Fix all conflicts" → auto-suffix duplicates  
  * "Convert invalid names" → suggest corrected IDs

Custom overrides:

 "validationOverrides": { "allowDuplicates": true }

* 

Schema version lock:

 "\$schemaVersion": "1.0"

* 

### ✅ Meta and Provenance Enforcement

Every Configuration and component-level section must include:

"meta": {  
"title": "Empathy Slider",  
"description": "Primary empathy measurement control.",  
"provenance": "Interface Doc §2.1 (Foundation §§0.2–0.3)"  
}

At export, these become inline code comments in each concern file.

**Mode Context:**  
 Validation modes trigger automatically based on user action.

* **Lenient Mode** — active during live building; allows incomplete or placeholder content but flags issues inline.

* **Strict Mode** — runs during **Project or Configuration publishing**, validating all references before allowing “Public” or “Official” visibility.

* **Import Mode** — activates when importing external JSON, prompting the user to resolve naming conflicts.

* **Reference Check Mode** — runs when saving, ensuring all linked components and traits exist.

* **Dry-Run Mode (Future)** — executes a simulated render before export to catch runtime errors.

**Publishing Integration:**  
 Each Configuration includes a toggle determining whether it can be published or cloned outside the current Project.  
 If toggled on, its visibility and validation state can optionally sync with Project-level publishing (Public, Private, or Draft) during CRUD operations.

# Linking, Hierarchy, and Conflict Resolution

## 1\. Principle of Manifestation Linking

Certain atomic properties in one concern naturally manifest as linked artifacts in other concerns.  
 This maintains synchronization between Build, Logic, Knowledge, and Results, ensuring deterministic relationships across all six tabs.

Conceptual Mapping:

| Source Tab | Auto-Manifests As | Example |
| ----- | ----- | ----- |
| **Build** | Logic rule | `required: true` → creates “required validation” rule |
| **Knowledge** | Logic validator | `trait.email.format = "email"` → email format validator |
| **Logic** | Build property update | deleting a rule removes its related `required` property |

Flow Diagram:

graph LR  
A\[Build Tab\] \-- required=true \--\> B\[Auto-Create Required Rule\]  
B \--\> C\[Logic Tab\]  
D\[Logic Tab\] \-- Delete Rule \--\> E\[Build Tab required=false\]

Auto-manifested rules are *always visible* in the Logic tab and tagged as “auto-linked.”  
Manual rules take precedence but do not delete auto-linked ones unless explicitly removed by the user.

Principle:  
 Each manifestation link represents a bi-directional state reflection —  
 the Build defines potential, Logic defines behavior, and both remain synchronized through the engine's internal manifest registry.

## 2\. Link Management Rules

| Case | System Behavior | User Experience |
| ----- | ----- | ----- |
| **Auto-Creation** | Enabling a property in Build or Knowledge silently generates the linked rule or reference in the target tab. | The linked element appears with a 🔗 icon and metadata noting its origin. |
| **Manual Creation** | User manually adds logic, style, or result entries. | Appears with a ⛓️ icon and “Unlinked” indicator until explicitly connected. |
| **Duplicate Attempt** | Adding a second instance of the same linkage triggers a modal. |  |

⚠ "Component already has \[rule\]"  
▸ Replace existing  
▸ Add as exception  
▸ Cancel  
\`\`\` \|  
\| \*\*Deletion\*\* \| Removing a linked rule or style disables its source property. \| Source checkbox toggles off automatically, preventing stale links. \|

**Conflict Priority:**  
When conflicting edits occur across tabs, the **Build tab** is authoritative for structure.  
**Logic** and **View** tabs may override functional or visual behavior only when explicitly confirmed by the user.  
If no **Build** data is present (e.g., for logic-only exports or external integrations), the Logic tab becomes the authoritative structural source, ensuring exportable logic and knowledge consistency.

This maintains \*\*bidirectional integrity\*\* while allowing \*\*manual override\*\* (an Interface §11 principle: "Silent Automation \+ Manual Escape Hatch").

\---

\#\# \*\*3. Container Inheritance Hierarchy\*\*

All structure within a Configuration follows a predictable \*\*hierarchical model\*\* that mirrors export order and logical containment.

\*\*Diagram:\*\*  
\`\`\`mermaid  
graph TD  
Root\[Form Root Container\]  
Root \--\> ConfigA\[Configuration A\]  
Root \--\> ConfigB\[Configuration B\]  
ConfigA \--\> SubA\[Sub-Container A\]  
ConfigA \--\> SubB\[Sub-Container B\]  
SubA \--\> Atomic1\[Text Input\]  
SubB \--\> Atomic2\[Slider\]

### Behavioral Rules

* Automatic Wrapping:  
   A lone atomic dropped directly onto the root canvas auto-wraps into a generated sub-container.  
   (Stored as "autoWrapped": true in Build JSON.)  
* Rule Inheritance:  
  * Container-level rules apply to all child components.  
  * Component-level definitions override inherited rules.  
  * The UI visually marks inherited rules with an inherited-rule class.  
* JSON Representation:

{  
"id": "container\_personalInfo",  
"inheritRules": true,  
"children": \[  
{ "id": "nameInput", "overrides": \["required"\] }  
\]  
}

## 4\. Conflict Resolution System

Every Project stores preferences controlling how rule or link conflicts are handled.

User Preferences Schema:

{  
"ruleConflictResolution": "ask",      // \[ask \| auto-replace \| allow-duplicates\]  
"containerAutoWrap": true,  
"defaultRuleScope": "component"       // \[component \| sub-container \| configuration\]  
}

Exception Handling Flow:

graph TB  
A\[Conflict Detected\] \--\> B{User Preference}  
B \--\>\|ask\| C\[Show Resolution Modal\]  
B \--\>\|auto-replace\| D\[Replace Existing\]  
B \--\>\|allow-duplicates\| E\[Add With Warning\]  
C \--\> F\[User Chooses Action\]

Modal Example:

⚠ Duplicate Validation Rule  
\----------------------------------  
Field "UserEmail" already has:  
• Required Rule (added automatically)

\[Replace Existing\] \[Add Anyway\] \[Cancel\]  
\[ \] Remember this choice for all validations

## 5\. Dual-Canvas Styling (Results-Aware View System)

**Canvas:** Build Canvas → input phase; Results Canvas → output phase.

Both follow the same structural scope rules but apply separate contextual style layers.

| Canvas | Purpose | Example Rule |
| ----- | ----- | ----- |
| **Build Canvas** | Active form/quiz during input | `[data-scope="build"] .text-input { width: 100% }` |
| **Results Canvas** | Post-submission / analysis display | `[data-scope="results"] .text-input { width: 80% }` |

View Rule Declaration Example:

{  
"type": "width",  
"target": "text-email",  
"value": "100%",  
"scope": "build"     // or "results"  
}

## 6\. Documentation Integration Points

To keep Calculogic's living documentation synchronized:

| Section | Addition |
| ----- | ----- |
| **§3.4 – Why This Works Without Raw Code** | Add *“Auto-Manifested Properties Across Tabs”* — explaining Build/Logic reflection. |
| **§5 – Example: Enneagram Test** | Add note: *“Required fields auto-generate validation rules via Manifestation Linking.”* |
| **§8 – Developer Documentation** | Extend “Configuration Behavior” to describe *rule inheritance hierarchy and override logic.* |
| **§11 – UI/UX Principles** | Add new principle: *“Silent Automation with Manual Escape Hatches.”* — automate mappings, allow overrides, visually mark automation state. |

## 7\. Visual Design & Indicators

| Status | Icon | Meaning |
| ----- | ----- | ----- |
| **Auto-Linked** | 🔗 | Created automatically by Manifestation Linking |
| **Manually Linked** | ⛓️ | Created by user and connected manually |
| **Conflict Detected** | ⚠️ | Duplicate or invalid rule; pending resolution |

Container Hierarchy Viewer Example (plaintext):

\[Form Root\]  
├─ \[Configuration: Contact Form\] (inherited-rules)  
│  ├─ \[Sub-Container: Personal Info\]  
│  │  ├─ \[Text Input: Name\] (overridden-rule)  
│  │  └─ \[Email Input\]  
│  └─ \[Sub-Container: Preferences\]  
└─ \[Configuration: Feedback\]

# Calculogic UI/UX Design & JSON Structure Summary

## UI/UX Design Principles and Implementation Details

### Visual Builder & No-Code Interface

Calculogic provides a visual builder that lets users design forms, quizzes, and logical systems without writing code.  
 Users create Configuration (modular field groups or logic units) through drag-and-drop placement of atomic components—checkboxes, sliders, text inputs—then group them into Containers and Sub-containers.

All structure, style, and logic are defined through the interface; no manual HTML, CSS, or JavaScript is written.  
 Instead, users configure behavior and conditions through Mad-Lib-style editors (fill-in-the-blank logic sentences).

All visual interactions map directly to a shared JSON manifest, making Calculogic fully no-code for beginners while remaining transparent for advanced users.

### Declarative vs. Dynamic UI Approaches

#### 1\. Declarative UI (Pure Build)

Everything is pre-defined in the Build tab.  
 Users lay out all components and containers explicitly—ideal for static forms or surveys.  
 Every user sees the same structure and order.  
 Example: A "Motivations" section with a label and multiple checkboxes is placed manually in the builder.

#### 2\. Dynamic UI (Logic-Driven)

The UI structure still originates in the Build tab, but runtime behavior is governed by the Logic tab.  
 Users define visibility rules, dynamic labels, and calculations through guided Mad-Lib logic sentences—no JavaScript required.  
 Example: A quiz reveals new questions or warnings based on user selections.

#### 3\. Hybrid (Common Case)

Most projects combine both: a declarative Build foundation with dynamic behavior layered via Logic.  
 This hybrid ensures clarity and flexibility without requiring code.

### Multi-Tab Interface — Separation of Concerns

The header of the builder displays six tabs, mirroring Calculogic's universal concern flow:

| Tab | Purpose | Output |
| ----- | ----- | ----- |
| **Build** | Defines structure, layout, anchors, containers | `build.tsx` |
| **BuildStyle** | Styles the Build stage (colors, spacing, typography) | `build.css` |
| **Logic** | Controls behavior, validation, interactivity | `logic.ts` |
| **Knowledge** | Houses reference data, lexicon, and constraints | `knowledge.json` |
| **Results** | Renders outputs, exports, analytics | `results.tsx` |
| **ResultsStyle** | Styles results presentation | `results.css` |

This six-tab layout enforces separation of concerns—each tab governs one responsibility.  
 The system integrates all behind the scenes through a single JSON manifest.

### UI Layout and Responsiveness

The Calculogic builder uses a three-pane layout for maximum clarity:

* Left Pane: Lists atomic components, templates, and search.  
* Center Canvas: The main workspace for assembling Configuration.  
* Right Pane: Contextual settings and property inspectors (reserved for advanced options).  
* Header: Six tabs, Publish button, and light/dark mode toggle.

The layout is fully responsive:

* On desktop: panes are resizable and persist via local storage.  
* On mobile: panes collapse into icons or menus.  
* Accessibility features: keyboard navigation, ARIA roles, focus outlines, and touch-friendly handles.

Built with React (TypeScript) and modular CSS. Zustand manages UI state (pane sizes, tab selection, preview modes).

### User Experience Features

#### Configuration Cloning & Templates

Users can clone Configurations with one click.  
 Clones are independent (new IDs, version links) and editable without affecting originals.  
 Official templates remain read-only; user clones preserve sandbox freedom.  
 This balances stability (official) and flexibility (user experimentation).

Official templates are read-only globally. When cloned, the new instance is fully editable, but its lineage metadata retains a reference to the original official template.

#### Documentation Modal

Each configuration includes an editable modal for name, description, usage, and screenshots.  
 Documentation clones automatically with the configuration to promote clarity and collaboration.

#### Version Control & Sharing

Version history allows rollback and branching.  
 Configuration can be shared with view/edit permissions or published publicly.  
 This enables collaborative workflows while maintaining provenance integrity.

## JSON Structure and Validation (Interface Perspective)

### Unified JSON Manifest — Single Source of Truth

Every project and configuration is powered by one JSON manifest, the single source of truth.  
 It defines structure, behavior, style, knowledge, and results—essentially replacing code files.

When the project exports:

/project/

build.tsx

build.css

logic.ts

knowledge.json

results.tsx

results.css

All six concern files are compiled from the same JSON manifest.

### JSON Hierarchy

1. Configuration – the root JSON entity (module scope).  
2. Container(s) – structural encapsulations inside a Configuration.  
3. Sub-containers – optional nested scopes.  
4. Components (Atoms) – smallest functional primitives.

Example:

{

"id": "coreMotivations",

"type": "configuration",

"build": { "containers": \[ ... \] },

"build\_view": { "styles": \[ ... \] },

"logic": { "rules": \[ ... \] },

"knowledge": { "references": \[ ... \] },

"results": { "outputs": \[ ... \] },

"results\_view": { "styles": \[ ... \] }

}

During export, each section compiles to its respective concern file.  
 Visual order in the builder determines compilation order.

### Field and Naming Conventions

| Element | Format | Example |
| ----- | ----- | ----- |
| **ID** | camelCase | `empathySlider` |
| **Anchor (data-anchor)** | kebab-case | `core-motivations` |
| **Origin Templates** | prefix `atomic::` | `atomic::slider` |
| **Clone ID** | labelSlug \+ suffix | `empathySlider_82h4` |
| **Knowledge Ref** | namespaced | `kb::global::traits::empathy` |

Reserved keys: id, type, originId, props, visibility, version, timestamps.  
 User metadata belongs in meta.userNotes or props.custom.

### Validation Rules

Handled by schema validation (Zod planned):

* Uniqueness: Every ID unique within a configuration.  
* Reserved Prefixes: No custom IDs starting with atomic::.  
* Import Rules: Prevent ID collisions by auto-renaming or prompting.  
* Runtime Checks: UI validates IDs, traits, and knowledge links live as users edit.  
* Schema Compliance: Each concern section validated independently for type correctness.

### Meta and Provenance

Each configuration stores:

* meta.title  
* meta.description  
* meta.provenance (e.g., "Interface Doc §2.1")

At export, these are rendered as inline comments in code for documentation.

### Editing Modes and JSON Synchronization

Calculogic supports three synchronized views—each editing the same manifest:

| Mode | Description | Target User |
| ----- | ----- | ----- |
| **Natural Language (Mad-Lib)** | Simple sentences (“Show a slider labeled \[ \] with range \[ \]–\[ \]”) | Beginners |
| **Code-like (Guided Logic)** | Pseudo-code with placeholders (`if [x] > [y] then [show z]`) | Intermediate |
| **JSON Mode** | Direct JSON editor with syntax validation | Advanced |

Changes in any mode instantly update all others.  
 This ensures one live JSON model—no divergence, no shadow copies.

### Export & Compilation Flow

| Step | Concern | Output File | Description |
| ----- | ----- | ----- | ----- |
| 1 | Build | build.tsx | Structural markup |
| 2 | BuildStyle | build.css | Visual styling |
| 3 | Logic | logic.ts | State/behavior logic |
| 4 | Knowledge | knowledge.json | Data and lexicon |
| 5 | Results | results.tsx | Output and summaries |
| 6 | ResultsStyle | results.css | Visual styling for outputs |

Exports are deterministic, ordered, and annotated with provenance comments.  
 Meta fields, anchor order, and concern hierarchy govern file output.

## Summary Alignment Table

| Concept | Engine Equivalent | Behavior |
| ----- | ----- | ----- |
| **Collection** | Monorepo root | Groups multiple Projects and shared resources |
| **Project** | App/package | Compiles to concern files \+ styles |
| **Configuration** | Feature module | Encapsulates concern data in JSON |
| **Container** | JSX scope | Groups atomic components |
| **Component / Atom** | Primitive function | Smallest reusable UI unit |
| **Build → Logic → Knowledge → Results (+ contextual views)** | Concern flow | Enforces separation and order |

Core Principles

1. Configuration encapsulate primitives — not folders.  
2. Containers define runtime scope — not directory structure.  
3. Projects compile by concern — one file per concern.  
4. Collections aggregate Projects — forming modular ecosystems.  
5. Visual order determines deterministic export order.  
6. Meta and provenance are embedded for traceability.

# UI, UX, and Code Architecture Principles

## 🔹 One Source of Truth: JSON

Calculogic is driven by a single structured JSON manifest. It defines:

* Atomic components (smallest primitives: sliders, checkboxes, text inputs, display blocks).  
* Configuration (modular "field blueprints" composed of atoms and containers).  
* Concern data for all six tabs: Build, BuildStyle, Logic, Knowledge, Results, ResultsStyle.  
* Documentation & meta (title, description, provenance), which are exported as inline comments in code.

All UI actions (drag, type, choose options) read/write the same JSON.  
 Visual order inside each Configuration \= compilation order across all concern files.

## 🔹 Configuration vs. Forms (Projects)

* A Configuration is not an entire form.  
* A Project (a form/quiz/app view) is a collection of Configuration.

Key idea: Configurations are like field types—but user-creatable.

* Users compose new "fields" from atomic components (atoms) \+ containers/sub-containers.  
* These become reusable Configurations (shareable, clonable, nominatable).

Bridge across concerns:  
 A Configuration supplies entries to Build (structure) and BuildStyle (styling), Logic (Workflow behavior), Knowledge (lexicon/schemas), Results (derived output), ResultsStyle (results styling).  
 Only Configuration own concern sections; containers/components do not own tabs (they contribute to their parent Configuration's sections).

## 🔹 Atomic Components (Atoms)

Atoms are the smallest primitives:

* Examples: Checkbox, Slider, TextInput, Button, DisplayBlock.  
* Atoms are generic (no domain meaning), cloned from atomic:: templates (e.g., atomic::slider) and placed inside a Configuration (root container or sub-containers).  
* They map to UI primitives and simple logic operands, but tab concerns live at the Configuration level.

## 🔹 Multiple Editing Views — All Synced to JSON

Three synchronized views, one manifest:

1. Natural Language (Mad-Lib) View  
    Human-readable sentences with blanks/dropdowns for any customizable part (labels, ranges, operators, conditions, colors).  
    Every blank maps 1:1 to a JSON field.  
2. Code-Style (Guided) View  
    Code-looking syntax with placeholders (operators/values/variables chosen from menus).  
    Teaches programming concepts while preserving schema safety.  
3. JSON View (Code Mode)  
    Optional, for advanced users. Read-only by default; can allow editing if enabled.  
    Supports export/import. Any change here is reflected in the other two views.

> The three views are just lenses over the same JSON; switching views never diverges the data.

Example (logic block JSON):

{  
"type": "logicBlock",  
"condition": "sortedCategoryRatings.length \> 0",  
"action": "console.log(\`Sorted ratings for category \${categoryNames\[category\]}: \`, sortedCategoryRatings)"  
}

## 🔹 Templates, Cloning, Favorites, Nominations

* All atomic components and Configurations exist as templates.  
  * Official templates: admin/approved; read-only to general users.  
  * User templates: user-made; private, shared, or nominated to become official.  
* Templates are never edited directly by others. Users clone, then customize.  
* Documentation (description, screenshots, usage) clones with the configuration.  
* Favorites: personal quick-access list.  
* Nominations: signal a template for potential official status (admins decide).

## 🔹 Device-Responsive UX

* Desktop: drag-and-drop canvas; modals/side panels for editing; live preview.  
* Tablet: drag-and-drop and tap-to-add supported.  
* Mobile: tap-to-add (no drag-and-drop); reorder via arrows/gestures.  
   Canvas auto-adjusts for small screens; all controls remain accessible.

Accessibility: keyboard focus, ARIA roles/labels, touch targets, dark mode.  
 State (pane sizes, collapsed sections) persists per user.

## 🔹 Educational Bridge

Design principle: show how no-code maps to code.

* Natural language ⇄ Code-style ⇄ JSON.  
* Users learn how conditions/operators/data structures translate to code.  
* Enables smooth progression from no-code → low-code → full-code.

## 🔹 Power User Features

Export a Project as concern files compiled from JSON:

 /project/  
build.tsx        // Build  
build.css        // BuildStyle  
logic.ts         // Logic  
knowledge.json   // Knowledge  
results.tsx      // Results  
results.css      // ResultsStyle

* Includes inline meta/provenance comments and preserves visual order.  
* Import JSON (code-first workflows supported).  
* Automate generation of complex Configurations outside the UI, then import.

## ✅ In Short

* Everything is JSON. One manifest drives all six concerns.  
* Configurations are user-created field blueprints made from atoms \+ containers; they feed all concern files.  
* Only Configuration own tabs; containers/components contribute to their parent's concern sections.  
* Visual order \= file order, and meta → code comments at export.  
* Three synchronized editors (Natural, Code-style, JSON) keep beginners, intermediates, and power users perfectly in step.

# General NL Skeletons

### **1\) General NL Skeleton – Configuration-Level**

Use this for things like “Motivations question,” individual sections, etc.

Configuration: \[Config Name\] (\[config-id\])

Project: \[Project Name\] (\[project-id\])

Type: \[Configuration type, e.g. Question Block / Section / Interaction\]

Scope: \[Local to page / shared / referenced by others\]

Passes: \[0–7\] (Multi-pass implementation)

Semantic notes

* A Configuration is a semantic module, not a file.

  * It spans up to six concerns: Build, BuildStyle, Logic, Knowledge, Results, ResultsStyle.

  * At export, its atomic components are merged with other configurations into the six project-level files (project.build.tsx, project.logic.ts, etc.).

* All content of a configuration is expressed as Atomic Components.

  * Each atomic component has:

    * a concern (Build / BuildStyle / Logic / Knowledge / Results / ResultsStyle), and

    * a hierarchical type: Container, Subcontainer, or Primitive.

  * Most atoms belong to exactly one configuration. Some Knowledge/System atoms may be project-global (e.g. breakpoints, brand tokens) and are documented separately.

* Hierarchical types:

  * Container – top-level encapsulation in a concern for this configuration; not nested inside other Containers in that concern; may contain Subcontainers and/or Primitives directly (flat or hierarchical).

  * Subcontainer – nested encapsulation; always inside a Container or another Subcontainer; never at the root of a concern.

  * Primitive – leaf unit; contains nothing else (single field, rule, style block, kb map, result line, etc.).

* Concern vs hierarchy are orthogonal: any valid combination is allowed as long as the concern’s purity rules are respected.

---

#### **1\. Purpose and Scope**

1.1 This configuration is responsible for \[…\]

1.2 It appears in context of \[…\]

1.3 It interacts with other configurations by \[…\]

---

#### **2\. Configuration Contracts**

2.1 TypeScript Interfaces

* Define props/state models used by this configuration.

* Example (code hint only):

interface \[ConfigName\]Props { ... }  
interface \[ConfigName\]State { ... }

2.2 Data & State Requirements

* Local state:

* Global context needed:

* External data sources (if any):

2.3 Dependencies

* UI libs:

* Routing:

* Shared hooks / utilities:

---

#### **3\. Build Concern (Structure)**

3.0 Dependencies & Hierarchy Notes

* Requires parent layout: \[…\]

* Requires context: \[…\]

* This concern has one or more Containers at the top level for this configuration.

* Subcontainers only appear inside Containers (never at the root).

* Containers may be used as:

  * flat roots (directly containing only Primitives), or

  * hierarchical roots (containing Subcontainers and Primitives).

3.1 Atomic Components — Containers (Build)

* Name: “\[Container name\]”

* Hierarchical type: Container

* Concern: Build

* Catalog base: \[layout.group / layout.stack / section.\*\]

* Anchor: data-anchor="..."

* Layout: \[vertical / horizontal / grid\]

* Children: \[subcontainers and/or primitives in order\]

3.2 Atomic Components — Subcontainers (Build)

3.2.1 Subcontainer “\[Name\]”

* Hierarchical type: Subcontainer

* Concern: Build

* Purpose: \[…\]

* Catalog base: \[…\]

* Parent container: \[…\]

* Children: \[…\]

3.2.2 Subcontainer “\[Name\]”

* \[…\]

3.3 Atomic Components — Primitives (Build)

3.3.1 Primitive “\[Name\]”

* Hierarchical type: Primitive

* Concern: Build

* Catalog base: \[ui.text / ui.input / ui.button / ui.checkbox / ui.select / ui.details / etc.\]

* Content / label: \[…\]

* Props (NL description): \[…\]

3.3.2 Primitive “\[Name\]”

* \[…\]

---

#### **4\. BuildStyle Concern (Visual Styling of Structure)**

4.0 Dependencies

* Needs theme tokens: \[…\]

4.1 Atomic Components — Containers / Groups (BuildStyle)

* Optional named style group for this configuration (e.g. “\[ConfigName\] Layout Styles”).

4.2 Atomic Components — Primitives (BuildStyle)

* Base Layout Styles

  * Container selector, basic flex/grid, spacing.

* Element Styles

  * Primitive-specific styles, states, variants.

4.3 Responsive Rules

* Breakpoints and what changes at each (ideally referencing project-global breakpoint constants in Knowledge).

4.4 Interaction Styles

* Hover, focus, active, disabled.

---

#### **5\. Logic Concern (Workflow)**

5.0 Dependencies

* Hooks / router / form libs used.

5.1 Atomic Components — Containers (Logic)

* Root logic container for this configuration (e.g. “\[ConfigName\]Logic hook”).

5.2 Atomic Components — Primitives (Logic)

5.2.1 State Management

* Local state shape \+ initialization (logic.state atoms).

* Global state it reads/writes.

5.2.2 Event Handlers

* OnChange, OnClick, OnSubmit, etc. (logic.on or handler atoms).

5.2.3 Derived Values

* useMemo/selectors/computed flags (logic.compute atoms).

5.2.4 Side Effects

* useEffect usage, subscriptions, listeners (if any).

5.2.5 Workflows

* Validation, submission, navigation, etc. (expressed as sequences of logic atoms, possibly grouped inside Subcontainers if needed).

---

#### **6\. Knowledge Concern (Reference Data)**

6.1 Maps / Dictionaries (Primitives – Knowledge)

* e.g. option maps, type definitions (kb.map).

6.2 Constants (Primitives – Knowledge)

* Labels, copy strings, thresholds (kb.const, kb.list).

6.3 Shared / Global Reference

* IDs / doc links / anchors used elsewhere.

* Note here if this configuration depends on project-global Knowledge atoms (e.g. breakpoints, brand tokens) instead of defining them locally.

---

#### **7\. Results Concern (Outputs)**

7.1 User-Facing Outputs (Primitives / Containers – Results)

* What this configuration renders as “results” (e.g. summary lines, scores, lists).

7.2 Dev / Debug Outputs

* Optional debug text/blocks for builders.

7.3 Accessibility Outputs

* Announcements, ARIA live regions, etc.

---

#### **8\. ResultsStyle Concern (Output Styling)**

8.1 Results Layout Styles (Primitives – ResultsStyle)

* Layout/styling for result blocks.

8.2 Debug Display Styles

* Styling for debug overlays/panels.

---

#### **9\. Assembly Pattern**

9.1 File Structure (implementation pattern; configuration still semantic)

/\[feature\]/\[ConfigName\]/  
  \[ConfigName\].build.tsx  
  \[ConfigName\].build.css  
  \[ConfigName\].logic.ts  
  \[ConfigName\].knowledge.ts  
  \[ConfigName\].results.tsx  
  \[ConfigName\].results.css  
  index.tsx

9.2 Assembly Logic

* index.tsx wires concerns together and exports a single component that implements this configuration.

9.3 Integration

* How parent passes props/context and uses this configuration.

---

#### **10\. Implementation Passes**

10.1 Pass Mapping

* Pass 0: \[…\]

* Pass 1: \[…\]

* …

10.2 Export Checklist

* All concern files exist

* Types line up

* Logic matches spec

* Styling matches breakpoints

* Accessibility checks passed

---

### **2\) General NL Skeleton – ProjectShell-Level (Global Shells)**

Use this for things like the Global Header, App Shell, persistent sidebars.

ProjectShell Configuration: \[Shell Name\] (\[shell-id\])

Project: \[Project Name\] (\[project-id\])

Type: Persistent \[Shell type, e.g. Navigation Shell / App Layout Shell\]

Scope: Global – wraps all Configuration views

Passes: \[0–7\] (Multi-pass implementation)

Semantic notes

* A ProjectShell is still a Configuration in the semantic sense, but it is global and persistent.

* It spans the same concerns (Build, BuildStyle, Logic, Knowledge, Results, ResultsStyle), and is also expressed entirely through Atomic Components (Containers, Subcontainers, Primitives).

* Many Knowledge atoms here will be project-global (tab definitions, routes, breakpoints, brand content) and consumed by other configurations.

---

#### **1\. Purpose and Scope**

1.1 This shell provides the global \[header/sidebar/layout\] that persists across all Configuration views.

1.2 It manages \[navigation state, modes, responsive layout, etc.\].

1.3 It coordinates with routing and configuration context.

---

#### **2\. Configuration Contracts**

2.1 TypeScript Interfaces

* Shell-level state types (tabs, modes, viewport, etc.).

2.2 Global State Requirements

* What global state this shell owns or consumes.

2.3 Routing & Context

* URL patterns, config ID context, etc.

---

#### **3\. Build Concern (Structure)**

3.0 Dependencies & Hierarchy Notes

* Parent App, routing, providers.

* This shell has one or more Containers at the top level for Build; shell zones are modeled as Subcontainers and Primitives under those containers.

3.1 Atomic Components — Containers (Build) – “\[Shell Container\]”

* Hierarchical type: Container

* Concern: Build

* Catalog base: layout.group / layout.shell

* Zones: left/center/right, top/bottom, etc.

* Anchor: shell-level anchor if needed.

3.2 Atomic Components — Subcontainers (Build) – “Shell Zones”

* Zone A Subcontainer: \[Brand / Nav / Tools\]

* Zone B Subcontainer: \[Tabs / Modes / Breadcrumbs\]

* Zone C Subcontainer: \[Actions / Profile / Publish\]

3.3 Atomic Components — Primitives (Build)

* Buttons, labels, icons, previews, etc., assigned to each zone as leaf-level primitives.

---

#### **4\. BuildStyle Concern (Visual Styling of Structure)**

4.0 Dependencies

* Theme tokens and global layout rules.

4.1 Base Layout Styles

* Shell container (padding, background, borders).

4.2 Zone Styles

* Alignment, spacing, stacking of zones.

4.3 Responsive Layout Rules

* Desktop / tablet / mobile behavior.

4.4 Interaction States

* Active tab, hover preview, disabled states.

---

#### **5\. Logic Concern (Workflow)**

5.0 Dependencies

* Router, viewport detection, config context.

5.1 Global State Management

* Navigation state, modes, hover previews, etc.

5.2 Navigation Logic

* Tab activation, mode toggles, sync with URL.

5.3 Responsive Logic

* Breakpoint calculation, conditional rendering flags.

5.4 Shell-Specific Workflows

* e.g. Publish, open docs, open settings.

---

#### **6\. Knowledge Concern (Reference Data)**

6.1 Shell Metadata (often project-global Knowledge atoms)

* Tab definitions, routes, tooltips.

6.2 Breakpoints

* Thresholds \+ helper functions (often project-global).

6.3 Brand Content

* Wordmark, tagline, home tooltip.

---

#### **7\. Results Concern (Outputs)**

7.1 Navigation State Output

* Debug display / current route string.

7.2 Accessibility Announcements

* Tab change messages, mode change messages.

---

#### **8\. ResultsStyle Concern (Output Styling)**

8.1 Debug Overlay Styles

8.2 Any special shell-only result visuals.

---

#### **9\. Assembly Pattern**

9.1 File Structure

/src/components/\[ShellName\]/  
  \[ShellName\].build.tsx  
  \[ShellName\].build.css  
  \[ShellName\].logic.ts  
  \[ShellName\].knowledge.ts  
  \[ShellName\].results.tsx  
  \[ShellName\].results.css  
  index.tsx

9.2 Assembly Logic

* Hook for logic, build component for structure, knowledge/constants, optional results debug.

9.3 Integration

* How the shell wraps child routes/configurations.

---

#### **10\. Implementation Passes**

10.1 Pass Mapping

* Pass 0: Shell container

* Pass 1+: Zones, tabs, actions, etc.

10.2 Export Checklist

* Shell renders correctly at all breakpoints

* Global state \+ routing are in sync

* All zones behave as specified

* Debug \+ accessibility pieces wired up

# Tab Guidance and Contextual Documentation

Calculogic embeds contextual documentation directly into its interface and JSON structure, ensuring users always have access to guidance without pop-ups or forced onboarding.  
 Every interactive element—tabs, atomic components, Configurations, containers—includes layered help drawn from its embedded documentation fields (atomicDoc, configDoc, meta.provenance).

## 1\. Dual-Layer Help System

| Interaction | Purpose | Behavior |
| ----- | ----- | ----- |
| **Hover** | Quick clarity | Displays short tooltips generated from `meta.summary` or `atomicDoc` fields. |
| **Click** | Deep understanding | Opens a modal with full `configDoc`, example snippets, and cross-linked references. |

This two-tier model gives instant access to context without disrupting workflow.

## 2\. Tab-Specific Help Icons

Each of the six concern tabs in the header includes a small ℹ️ icon in the top-right corner.

* Hover: Shows a one-line summary from each tab's JSON descriptor.  
   Example hover tooltip:

   \[Build ℹ️\]  
   "Assemble layouts with containers, sub-containers, and atomic components. Use official or custom configs."  
* Click: Opens a documentation modal showing:  
  * Full concern description  
  * Recommended workflows  
  * Core definitions and examples  
  * Cross-links to related tabs and Configurations

This system keeps learning optional but always visible.

## 3\. Fixed Builder Guidance

Instead of onboarding pop-ups, the Builder Canvas has a persistent guidance area in its upper-right corner.

When empty:

🎉 Welcome to Calculogic\!

Drag official Configurations to start fast.  
Or build your own using:  
→ Containers (outer structure)  
→ Sub-containers (group fields)  
→ Atomic components (inputs, visuals)

ℹ️ Hover icons for tips, or click for full documentation.

* Always visible, never modal.  
* Automatically updates as users change tabs or select items.  
* Populated by the current tab's metadata and configDoc field.

## 4\. Component & Configuration Hints

Every item in the left pane (atoms or Configurations) includes a right-aligned ℹ️ icon.

| Element | Hover Tooltip | Modal Contents |
| ----- | ----- | ----- |
| **Atomic Component (e.g., Conditional Block)** | “Add rules like: *If \[score\] \> 80, show \[message\]*. Best for quizzes.” | Technical spec (`atomicDoc`), JSON example, editable defaults. |
| **Configuration (e.g., Contact Form)** | “Pre-built name/email fields. Clone to customize.” | Narrative documentation (`configDoc`), usage, editable parameters. |

All doc data originates from the JSON, ensuring synchronization between UI help and source metadata.

## 5\. Tab Documentation Reference

| Tab | Purpose | Hover Summary |
| ----- | ----- | ----- |
| **Build** | Structural definition (containers, components) | “Assemble structure with containers and atoms; define anchors.” |
| **Build View** | Visual styling for Build | “Style layouts with colors, spacing, and themes.” |
| **Logic** | State, validation, and interaction rules | “Add calculations and conditions; start with *If* or *Sum* blocks.” |
| **Knowledge** | Shared lexicon, schemas, and references | “Store reusable data such as traits or constants.” |
| **Results** | Derived output rendering | “Design output summaries and score mappings.” |
| **Results View** | Styling for Results displays | “Style result cards or analytics without adding new logic.” |

Each tab's help data is sourced from its meta.provenance entry in the repository manifest.

## 6\. Build Tab Documentation Modal

Clicking Build ℹ️ opens a modal drawn from the tab's documentation file (build\_doc.json):

Sections:

* Official Configuration:  
   Pre-approved, system-provided field groups.  
* Custom Configuration:  
   Built from user combinations of:  
  * Containers → structural frames  
  * Sub-containers → grouped logic sections  
  * Atomic Components → individual UI/logic primitives  
* Tips: Start from official configs for speed; build custom for full flexibility.

\[ See examples → \]

## 7\. UI Placement Consistency

| Element | Placement |
| ----- | ----- |
| Tab ℹ️ | Top-right of each tab header |
| Builder ℹ️ | Fixed in canvas upper-right corner |
| Component ℹ️ | Right edge of each item in left pane |
| Config ℹ️ | Inside configuration inspector panel |

Placement never shifts between devices or modes.

## 8\. Typical User Flow

1. User opens Build tab → sees the static guidance panel.  
2. Hovers ℹ️ → tooltip appears ("Build structure with containers and atoms").  
3. Clicks ℹ️ → modal opens with full documentation and examples.  
4. Hovers a component ("Text Input") → quick description.  
5. Clicks component ℹ️ → modal shows field docs and editable JSON snippet.  
6. Builds freely without ever losing context.

## 9\. Documentation & Propagation System

Principle: Documentation mirrors structure — a living layer that updates automatically through cloning, inheritance, and tagging.

### Implementation Fields

| Level | Field | Description |
| ----- | ----- | ----- |
| **Atomic Components** | `atomicDoc` *(immutable)* | Authoritative technical definition. |
| **Configurations** | `configDoc` *(mutable)* | Narrative description with examples and placeholders. |
| **Documentation Variables** | `documentationVariables` | Key-value tags for placeholders inside `configDoc`. |

### Built-in Auto-Tags

| Tag | Behavior |
| ----- | ----- |
| `{{name}}` | Injects configuration name |
| `{{id}}` | Inserts unique identifier |
| `{{#atomicComponents}}` | Lists linked atoms |
| `{{#configurations}}` | Lists linked child configs |

### Cloning Behavior

* On cloning, the new Configuration inherits configDoc and documentationVariables.  
* User renames it → new values auto-propagate through all tags.  
* Ensures cloned documentation remains coherent and traceable.

### User-Defined Propagation (Deferred)

Future option to define custom {{tags}} within user docs.  
 Not active yet—held for post-launch validation.

*Inheritance rule:* Updates to an atomic component’s documentation do not automatically overwrite cloned configurations. A future “Sync Documentation” option may reconcile them on demand.

## 10\. Hover and Automation Enhancements

Hover system integrations:

* Pulls from meta.summary or atomicDoc.  
* Supports markdown formatting and short code samples.  
* Uses calculated positioning (above or beside component) to avoid overlap.

Automation principle:

> Automate mappings; allow manual override; show status clearly.

Visual Indicators

| Icon | Meaning |
| ----- | ----- |
| 🔗 | Auto-linked / auto-documented |
| ⛓️ | Manually linked or edited |
| ⚠️ | Doc conflict (outdated or unresolved merge) |

## 11\. Benefits

* Non-intrusive learning — no pop-ups or walkthroughs.  
* Predictable placement — help icons always in same positions.  
* Consistent depth — hover for summary, click for full doc.  
* Unified propagation — JSON and UI documentation stay synchronized.  
* Transparent inheritance — cloned templates auto-update their documentation via tag substitution.

Builder Tab Navigation System

Header Navigation Goal; NL

---

### **Pass 0 – Global Header Frame**

0.1 Header shell

* Three zones:

  * Left: Calculogic brand block.

  * Center: tab strip.

  * Right: publish area.

* Tabs never wrap; they live on a single horizontal row.

Responsive sketch:

* Desktop (≥ 1024px): one row, brand \+ tabs \+ publish all visible.

* Tablet (768–1023px): same structure, tighter spacing; tagline may hide.

* Mobile (\< 768px):

  * Center tab strip is horizontally scrollable.

  * Tagline is hidden.

  * Publish may shrink label or go icon-first, but stays on the right.

0.2 Canonical header tab order

The header always shows tabs in this exact order:

1. Build

2. Logic

3. Knowledge

4. Results

No user configuration or theme is allowed to reorder these four.

(Internally, Build/Style corresponds to BuildStyle, and Results/Style corresponds to ResultsStyle, but the header merges each pair into a single tab.)

0.3 Documentation hooks (skeleton only)

* Global actions exist:

  * openDoc(docId)

  * closeDoc()

* In this pass:

  * ℹ️ icons in the header show tooltips only.

  * Click-to-open-modal is reserved for later, via openDoc(docId).

---

### **Pass 1 – Left: Calculogic Brand Block**

1.1 Visual

* Contains:

  * MVP logo icon.

  * Wordmark “Calculogic”.

  * Optional tagline (“a system for creating systems”) beneath or beside.

Responsiveness:

* Desktop / tablet: icon \+ wordmark; tagline visible if space allows.

* Mobile: tagline hidden; icon \+ wordmark remain (future allowance for icon-only if needed).

1.2 Behavior

* Click brand → go to main dashboard/home.

* Normal link behavior (middle-click, Cmd/Ctrl-click open in new tab).

1.3 Knowledge

* Tooltip string, e.g. “Return to Calculogic home / dashboard.”

---

### **Pass 2 – Center: Build Tab (with Build/Style modes)**

Header tab: Build

Internal modes:

* Default: Build/  (this is the structural view)

* Alternate: Build/Style/  (this is what Universal Foundation calls “BuildStyle”)

There are exactly two states, not three. “Structure” is implicit in Build/.

2.1 Base states (Build tab)

* Inactive: neutral styling.

* Active: highlighted styling when Build is the current concern (regardless of mode).

* Hover (inactive): visual feedback \+ preview area.

2.2 Mode model

* When Build is active:

  * mode \= "default" → breadcrumb shows Build/

  * mode \= "style" → breadcrumb shows Build/Style/

2.3 Hover preview (Build inactive)

If the user is on Logic/Knowledge/Results and hovers Build:

* A small preview shows at least one entry: Style.

* Interactions:

  * Click Build tab label:

    * Activate Build with mode \= "default" → Build/.

  * Click Style in preview:

    * Activate Build with mode \= "style" → Build/Style/.

No third label like “Structure” is shown; “just Build” \=== Build/.

2.4 Active Build behavior

When Build is active:

* A breadcrumb or mini folder label appears in a consistent spot:

  * Default mode: Build/

  * Style mode: Build/Style/

* Switching:

  * From Build/ to Build/Style/: click a Style control in that breadcrumb/mode selector.

  * From Build/Style/ back to Build/: click on Build/.

2.5 Info icon (ℹ️) for Build – tooltip only

* ℹ️ positioned near the Build tab label (e.g. top-right of tab).

* Hover: one-line summary of the Build concern.

* Click: no effect yet.

2.6 Knowledge entries for Build

Examples:

* Hover summary:

  * “Define and arrange containers, sub-containers, and atomic components.”

* Clarifier:

  * “Build/ is the structural view. Build/Style/ is a styling-oriented view of the same structure (what would otherwise be called BuildStyle).”

---

### **Pass 3 – Center: Logic Tab (single view)**

Header tab: Logic

Single view: Logic/

3.1 States

* Inactive / active / hover visuals like other tabs.

* No sub-modes.

3.2 Behavior

* Click Logic → activate Logic/ and load the Logic view.

3.3 Info icon – tooltip only

* Hover: one-line summary (“Add calculations, conditions, and interaction rules.”)

* Click: no effect yet.

3.4 Knowledge

* Boundary note for docs, e.g.:

  * “Logic coordinates state and interactions. Heavy domain-specific math lives in helpers/services and is called from Logic.”

---

### **Pass 4 – Center: Knowledge Tab (single view)**

Header tab: Knowledge

Single view: Knowledge/

4.1 States

* Same inactive/active/hover pattern.

* No sub-modes.

4.2 Behavior

* Click Knowledge → activate Knowledge/ and load Knowledge view.

4.3 Info icon – tooltip only

* Hover: one-line summary (“Store reusable traits, constants, and reference schemas.”)

* Click: no effect yet.

4.4 Knowledge

* Extra examples for later docs (trait lists, score tables, label maps, etc.).

---

### **Pass 5 – Center: Results Tab (with Results/Style modes)**

Header tab: Results

Internal modes:

* Default: Results/  (defining and inspecting outputs)

* Alternate: Results/Style/  (what Universal Foundation calls “ResultsStyle”)

Same two-level pattern as Build; no third layer.

5.1 Base states (Results tab)

* Inactive / active / hover states like Build.

* Hover (inactive): shows preview with Style.

5.2 Mode model

When Results is active:

* mode \= "default" → breadcrumb shows Results/

* mode \= "style" → breadcrumb shows Results/Style/

5.3 Hover preview (Results inactive)

* Hovering Results when inactive:

  * Shows preview listing at least Style.

* Interactions:

  * Click Results tab label:

    * Activate Results with mode \= "default" → Results/.

  * Click Style in preview:

    * Activate Results with mode \= "style" → Results/Style/.

5.4 Active Results behavior

* Breadcrumb:

  * Default: Results/

  * Style: Results/Style/

* Switching:

  * From Results/ to Results/Style/: click Style control in the breadcrumb/mode selector.

  * From Results/Style/ back to Results/: click Results/.

Interpretation:

* Results/ – define outputs, scores, and summary structures.

* Results/Style/ – adjust how those outputs are visually presented within the Results concern.

5.5 Info icon – tooltip only

* ℹ️ near the Results tab label.

* Hover: one-line summary (“Design and inspect derived outputs, scores, and summaries.”)

* Click: no effect yet.

5.6 Knowledge

* Clarifier for docs:

  * “Results/ defines what is output and how it is derived. Results/Style/ is the styling layer for those outputs (what would otherwise be called ResultsStyle).”

---

### **Pass 6 – Right: Publish Area**

6.1 Visual

* Primary Publish button on the right side of the header.

* States: default (enabled), disabled, and hover.

Responsive:

* Desktop/tablet: full “Publish” label.

* Mobile: allowed to shorten the label or go icon-first, but must remain accessible and clearly tappable.

6.2 Behavior

* Click Publish → triggers “Publish current configuration” (pipeline to be defined later).

* This pass only pins down location, states, and the existence of a publish hook.

---

### **Pass 7 – Docs Modal (outline only)**

7.1 Results/ResultsStyle semantics for docs

* Documentation uses the same idea of “output” and “styling”:

  * Docs data (for a docId) is like Results/ – the resolved payload.

  * The documentation modal layout is like Results/Style/ – how that payload is rendered.

7.2 Header integration

* Every ℹ️ in the header has:

  * A docId (conceptually).

  * A hover summary string (already defined).

* Eventually:

  * Hover → tooltip.

  * Click → openDoc(docId) → show docs modal.

7.3 Scope

* In this pass:

  * openDoc / closeDoc exist but no actual modal UI is implemented.

  * Info icons are tooltip-only.

---

This version matches your semantics:

* Only four tabs in the header: Build, Logic, Knowledge, Results.

* BuildStyle is exactly Build/Style/.

* ResultsStyle is exactly Results/Style/.

* No ghost third nav level (“Structure”) – Build/ and Results/ are the default modes.

  ### **ProjectShell Configuration: Global Header Shell (shell-globalHeader)**

Project: Calculogic Interface Builder (proj-calculogicInterface)  
 Type: Persistent Navigation Shell  
 Scope: Global – wraps all Configuration views  
 Passes: 0–7 (multi-pass implementation)

---

## **1\. Purpose and Scope**

1.1 This shell provides the persistent global header for the Calculogic interface, including brand, primary concern tabs (Build, Logic, Knowledge, Results), and the publish action.  
 1.2 It appears at the top of all builder views and remains visible as users switch between configurations and concerns.  
 1.3 It coordinates with routing, configuration context, and future documentation modals via global actions such as `openDoc(docId)` and `closeDoc()`.  
 1.4 In-scope:

* Persistent header frame and layout (brand, concern tabs, mode menus for Build/Results, publish).

* Tab/mode state management and responsive behavior.

* Hover-based dropdown behavior for Build/Results mode menus.  
   1.5 Out-of-scope:

* Per-config secondary navigation, config list panels, inspector content.

* Actual publish pipeline implementation.

* Documentation modal structure and rendering (handled by a separate docs configuration/shell).

  ---

  ## **2\. Configuration Contracts**

  ### **2.1 TypeScript Interfaces**

Shell-level state types (illustrative):

* `type HeaderTabId = "build" | "logic" | "knowledge" | "results";`  
  * `type HeaderModeId = "default" | "style"; // only applies to build/results`  
  *   
  * `interface GlobalHeaderShellState {`  
  *   `activeTab: HeaderTabId;`  
  *   `activeModeByTab: {`  
  *     `build: HeaderModeId;`  
  *     `results: HeaderModeId;`  
  *   `};`  
  *   `hoveredTab: HeaderTabId | null;`  
  *   `modeMenuVisibleForTab: HeaderTabId | null; // derived/persisted visibility`  
  *   `viewportBreakpoint: "desktop" | "tablet" | "mobile";`  
  * `}`  
  *   
  * `interface GlobalHeaderShellProps {`  
  *   `// hooks into publish pipeline`  
  *   `onPublish?: () => void;`  
  * `}`  
    

    ### **2.2 Global State Requirements**

**Owns:**

* `activeTab` (which concern tab is active).

* `activeModeByTab` for Build and Results (`default` vs `style`).

* `hoveredTab` for hover preview behavior.

* `modeMenuVisibleForTab` – which tab’s mode menu (Build/Results) is currently shown.

  * When the tab is active, the mode menu is “pinned” (stays visible).

  * When the tab is inactive, the mode menu is transient (visible only while hovered).

* `viewportBreakpoint` for responsive layout flags.

**Consumes:**

* Routing/context to know which project/config is currently loaded.

* Optional external “publish pipeline” handler.

  ### **2.3 Routing & Context**

URL patterns must be able to reflect which tab (concern) is active.  
 Config ID context may show project/config names elsewhere, but the header tabs are always the four canonical concerns, not per-config.

---

## **3\. Build Concern (Structure)**

### **3.0 Dependencies & Hierarchy Notes**

Parent: top-level app shell / root layout.  
 Requires routing and configuration providers to sit above it.  
 Build has one primary Container for the header shell, with three main Subcontainers: left, center, right.  
 The center zone contains the tab strip and the Build/Results mode menus.

### **3.1 Atomic Components — Container (Build)**

Container name: “Global Header Shell”.  
 Hierarchical type: Container (root of Build for this shell).  
 Catalog base: `layout.group / layout.shell`.  
 Anchor: `data-anchor="global-header"`.

Layout:

* One horizontal row for all breakpoints.

* Three zones aligned: left (brand), center (tabs \+ mode menus), right (publish).

* Tabs are constrained to a single horizontal line; they never wrap.

  ### **3.2 Atomic Components — Subcontainers (Build) – Shell Zones**

  #### **3.2.1 Subcontainer “Left Zone – Brand Block”**

Hierarchical type: Subcontainer.  
 Purpose: hosts the Calculogic brand elements.

Children:

* Primitive: logo icon.

* Primitive: wordmark “Calculogic”.

* Primitive: optional tagline “a system for creating systems”.

Responsiveness:

* Desktop/tablet: icon \+ wordmark, tagline visible if space allows.

* Mobile: tagline hidden; icon \+ wordmark remain (future allowance for icon-only variant).

  #### **3.2.2 Subcontainer “Center Zone – Tab Strip \+ Mode Menus”**

Hierarchical type: Subcontainer.  
 Purpose: hosts the four main concern tabs (Build, Logic, Knowledge, Results), their info icons, and the mode menus for Build and Results.

Children:

* Subcontainer “Tab List Row” (single row flex container).

  * For each tab (Build, Logic, Knowledge, Results):

    * Primitive “Tab Button \[Build/Logic/Knowledge/Results\]”.

    * Primitive “Info Icon \[Build/Logic/Knowledge/Results\]”.

* Subcontainer “Build Tab – Mode Menu”

  * Purpose: dropdown/breadcrumb-like mode menu attached to the Build tab.

  * Children:

    * Primitive “Build Mode Item – Base” (represents `Build` / default mode).

    * Primitive “Build Mode Item – Style” (represents `Build /Style` / BuildStyle mode).

* Subcontainer “Results Tab – Mode Menu”

  * Purpose: dropdown/breadcrumb-like mode menu attached to the Results tab.

  * Children:

    * Primitive “Results Mode Item – Base” (represents `Results` / default mode).

    * Primitive “Results Mode Item – Style” (represents `Results /Style` / ResultsStyle mode).

**Behavioral intent (structure-level note):**

* When Build/Results tabs are **inactive**, their mode menus may appear as transient dropdowns under the tab on hover.

* When Build/Results tabs are **active**, their mode menus remain visible (pinned) as inline/breadcrumb-style controls so the user can switch between Base/Style.

  #### **3.2.3 Subcontainer “Right Zone – Publish Area”**

Hierarchical type: Subcontainer.  
 Purpose: hosts the primary Publish button.

Children:

* Primitive: Publish button (label \+ optional icon).

  ### **3.3 Atomic Components — Primitives (Build)**

3.3.1 Primitive “Logo Icon”  
 3.3.2 Primitive “Wordmark Text”  
 3.3.3 Primitive “Tagline Text”

3.3.4 Primitive “Tab Button – Build”  
 Represents the Build tab label and main clickable tab entry. Always appears first in tab order.

3.3.5 Primitive “Tab Button – Logic”  
 3.3.6 Primitive “Tab Button – Knowledge”  
 3.3.7 Primitive “Tab Button – Results”

3.3.8 Primitive “Info Icon – Build / Logic / Knowledge / Results”  
 Small ℹ️ icon near each tab label. In this pass, shows tooltip-only behavior; click does nothing yet.

3.3.9 Primitive “Publish Button”

**New primitives for the /Style subtabs:**

3.3.10 Primitive “Build Mode Item – Base”

* Text label: “Build”.

* Appears in the Build mode menu (dropdown or inline/breadcrumb).

* When clicked:

  * Sets `activeTab = "build"` and `activeModeByTab.build = "default"`.

3.3.11 Primitive “Build Mode Item – Style”

* Text label: “Build /Style”.

* Appears under Build as a secondary option.

* When clicked:

  * Sets `activeTab = "build"` and `activeModeByTab.build = "style"`.

3.3.12 Primitive “Results Mode Item – Base”

* Text label: “Results”.

* Appears in the Results mode menu.

* When clicked:

  * Sets `activeTab = "results"` and `activeModeByTab.results = "default"`.

3.3.13 Primitive “Results Mode Item – Style”

* Text label: “Results /Style”.

* Appears under Results as a secondary option.

* When clicked:

  * Sets `activeTab = "results"` and `activeModeByTab.results = "style"`.

    ---

    ## **4\. BuildStyle Concern (Visual Styling of Structure)**

    ### **4.0 Dependencies**

Uses global theme tokens for colors, typography, spacing, and breakpoints.

### **4.1 Base Layout Styles**

Shell container:

* Full-width header bar with background and border (if any).

* Horizontal flex layout with left/center/right zones.

  ### **4.2 Zone Styles**

Left zone (brand):

* Spacing between logo, wordmark, and tagline.

Center zone (tab strip):

* Single-row layout, non-wrapping tab list.

* Horizontal scroll on mobile for tab strip if needed.

**Build/Results Mode Menus:**

* When tab is **inactive** and mode menu is visible:

  * Render as a dropdown beneath the tab label:

    * Slight elevation, border/shadow, and background distinct from the header.

    * Vertically stacked items “Build” / “Build /Style” or “Results” / “Results /Style”.

* When tab is **active**:

  * Render menu as pinned, inline controls just below or directly attached to the active tab:

    * May appear as a breadcrumb-like strip: e.g., `Build · Build /Style`.

    * Or as a segmented control with two pills:

      * Base mode item and Style mode item both visible and clickable.

Right zone (publish):

* Alignment to the far right, consistent padding.

  ### **4.3 Responsive Layout Rules**

Desktop (≥ 1024px):

* Brand \+ tabs \+ publish all visible on a single row.

* Tagline visible when space allows.

* Mode menus for Build/Results appear as dropdowns/pinned inline elements under the tab strip.

Tablet (768–1023px):

* Same basic layout with tighter spacing; tagline may hide when space is constrained.

* Mode menus may compress into a more compact segmented control style.

Mobile (\< 768px):

* Center tab strip becomes horizontally scrollable.

* Tagline is hidden.

* Mode menus may render as a small two-option segmented control beneath the active tab; for inactive tabs, dropdown behavior may be simplified or disabled if space is limited (still driven by the same Logic state).

  ### **4.4 Interaction Styles**

Tabs:

* Inactive: neutral styling.

* Active: highlighted (stronger color, underline/border).

* Hover: visual feedback plus, for Build/Results, trigger dropdown visibility when inactive.

Build/Results mode items:

* Base vs Style clearly distinguishable (e.g., pill styles with selected state).

* Active mode item visually emphasized.

Publish:

* Default, hover, active, and disabled states clearly styled.

  ---

  ## **5\. Logic Concern (Workflow)**

  ### **5.0 Dependencies**

Router for syncing active concern with URL (future pass).  
 Viewport detection or resize observer to derive breakpoint.  
 Config context for knowing which configuration is currently “current” for Publish.

### **5.1 Global State Management**

* `activeTab: HeaderTabId` – which concern tab is currently active.

* `activeModeByTab: { build: "default" | "style"; results: "default" | "style" }`.

* `hoveredTab: HeaderTabId | null` – which tab is currently hovered (for previews).

* `modeMenuVisibleForTab: HeaderTabId | null` – which mode menu is visible (Build/Results), if any.

* `viewportBreakpoint: "desktop" | "tablet" | "mobile"` – derived from Knowledge-defined breakpoints.

  ### **5.2 Navigation Logic – Tabs \+ Mode Menus**

**Tab click:**

* Clicking the main tab buttons sets `activeTab`:

  * Build/Logic/Knowledge/Results each select the corresponding concern.

* When switching to Build/Results by tab click:

  * `activeModeByTab.[build|results]` defaults to `"default"` if unset.

  * Mode menu for that tab becomes pinned:

    * `modeMenuVisibleForTab = "build"` or `"results"`.

**Mode item click (Build/Results Base vs Style):**

* For Build:

  * Clicking “Build” → `activeTab = "build"`, `activeModeByTab.build = "default"`.

  * Clicking “Build /Style” → `activeTab = "build"`, `activeModeByTab.build = "style"`.

* For Results:

  * Clicking “Results” → `activeTab = "results"`, `activeModeByTab.results = "default"`.

  * Clicking “Results /Style” → `activeTab = "results"`, `activeModeByTab.results = "style"`.

**Hover behavior (transient dropdown when tab inactive):**

* On mouse enter over Build/Results tabs when they are **not** the active tab:

  * `hoveredTab = "build" | "results"`.

  * `modeMenuVisibleForTab` is set to the hovered tab while hovered.

* On mouse leave from the Build/Results tab area:

  * If that tab is **not** active:

    * `hoveredTab = null`.

    * `modeMenuVisibleForTab` is cleared (dropdown closes).

  * If that tab **is** active:

    * `hoveredTab` may be cleared, but `modeMenuVisibleForTab` remains set so the menu stays pinned.

This yields:

* Dropdown-like menu when hovering a non-active Build/Results tab.

* Pinned, persistent mode controls when the tab is active.

  ### **5.3 Responsive Logic**

* Observe viewport width and map to `"desktop" | "tablet" | "mobile"` using Knowledge-defined thresholds.

* Expose booleans such as `isMobile`, `isTablet`, `isDesktop` to Build/BuildStyle and conditional rendering logic, including:

  * Whether dropdown behavior is enabled on that breakpoint.

  * Whether mode menus compress into a segmented control/pill group.

    ### **5.4 Shell-Specific Workflows**

> **Status update (Dec 2026):** in the Calculogic_React_App repo, the docs surface shipped as a content drawer, not a modal. The global actions are `openContent({contentId, anchorId})` and `closeContent()`, and published content resolves through content providers. The names in this section are the original design terms.

* `openDoc(docId)` and `closeDoc()` exist as global actions:

  * Defined at shell level, but in this pass they are not yet wired to a rendered modal.

  * Future docs configuration/shell will subscribe to these actions to show/hide the documentation UI.

* **Publish:**

  * Clicking the Publish button calls `onPublish` (or a future pipeline) with the “current configuration” context.

  * This pass only defines the hook and state; full pipeline is deferred.

    ---

    ## **6\. Knowledge Concern (Reference Data)**

    ### **6.1 Shell Metadata – Tabs**

Canonical tab definitions stored in a Knowledge map:

* Keys: `"build"`, `"logic"`, `"knowledge"`, `"results"`.

* Each entry includes:

  * `label` (“Build”, “Logic”, “Knowledge”, “Results”).

  * `order` (1–4, fixed).

  * `docId` for the info icon (future).

  * `hoverSummary` string for tooltip.

Tab order is fixed and not user-configurable: Build, Logic, Knowledge, Results.

**Mode metadata for Build/Results:**

* Mode labels:

  * Build:

    * Base mode label: “Build”.

    * Style mode label: “Build /Style”.

  * Results:

    * Base mode label: “Results”.

    * Style mode label: “Results /Style”.

* Descriptions:

  * Build (Base): “Define and arrange containers, sub-containers, and atomic components.”

  * Build /Style: “Configure layout-affecting style for Build outputs (sizing, alignment, grouping).”

  * Results (Base): “Inspect and shape derived outputs, scores, and summaries.”

  * Results /Style: “Configure layout-affecting style for Results outputs (cards, grouping, highlight rules).”

  ### **6.2 Build/Results Mode Metadata**

Mode metadata:

* Build:

  * Base:

    * `label: "Build"`.

    * `description: "Define and arrange containers, sub-containers, and atomic components."`

  * Style:

    * `label: "Build /Style"`.

    * `description: "Configure layout-affecting style for Build outputs (grouping, alignment, sizing)."`

* Results:

  * Base:

    * `label: "Results"`.

    * `description: "Design and inspect derived outputs, scores, and summaries."`

  * Style:

    * `label: "Results /Style"`.

    * `description: "Configure layout-affecting style for Results outputs (cards, grouping, highlight rules)."`

Optional:

* Per-mode `docId` and `hoverSummary` for the mode items themselves.

  ### **6.3 Breakpoints**

* `desktopMin = 1024`, `tabletMin = 768`, etc.

* Explanation of how width maps to `"desktop" | "tablet" | "mobile"`.

  ### **6.4 Brand Content**

* `wordmark = "Calculogic"`.

* `tagline = "a system for creating systems"`.

* Brand hover tooltip: “Return to Calculogic home / dashboard.”

Info icon text (examples):

* Build: “Owns and arranges structure: containers, sub-containers, and atomic components.”

* Logic: “Defines calculations, conditions, validation rules, and interactions.”

* Knowledge: “Stores reusable traits, constants, and reference schemas.”

* Results: “Derived outputs and summaries produced from structure \+ logic \+ knowledge.”

  ---

  ## **7\. Results Concern (Outputs)**

  ### **7.1 Navigation State Output (optional, dev)**

Optional debug output structure:

* `currentActiveTab: HeaderTabId`.

* `currentBuildMode: HeaderModeId`.

* `currentResultsMode: HeaderModeId`.

* `modeMenuVisibleForTab: HeaderTabId | null`.

* `viewportBreakpoint: "desktop" | "tablet" | "mobile"`.

May be surfaced as a small dev-only panel anchored inside the header shell or a separate debug overlay.

### **7.2 Accessibility Announcements**

Result data for ARIA live-region messages:

* On tab change:

  * “Switched to Build.”

  * “Switched to Logic.”

  * “Switched to Knowledge.”

  * “Switched to Results.”

* On mode change:

  * “Switched to Build Style mode.”

  * “Switched to Build Base mode.”

  * “Switched to Results Style mode.”

  * “Switched to Results Base mode.”

Header-level ARIA outputs are derived from `activeTab` and `activeModeByTab`.

### **7.3 Docs Modal Semantics (outline only)**

* Resolved documentation payload for a given `docId` is modeled as Results data, e.g.:

* `interface ResolvedDoc {`  
*   `docId: string;`  
*   `title: string;`  
*   `summary: string;`  
*   `sections: { id: string; title: string; body: string }[];`  
*   `links: { label: string; href: string }[];`  
* `}`  
    
* The actual documentation modal layout belongs to a separate docs configuration/shell.

* In this header shell:

  * Results only defines the *shape* of resolved docs (for later consumption).

  * No modal UI is rendered in this pass.

  ---

  ## **8\. ResultsStyle Concern (Output Styling)**

  ### **8.1 Debug Overlay Styles**

* Styling for any header-level debug panels (if enabled):

  * Small text blocks showing current active tab, Build/Results modes, breakpoint.

  * Low-contrast background, non-intrusive, optionally toggleable.

  ### **8.2 Docs Modal Styling (future)**

Reserved for basic documentation modal styling when the docs configuration is introduced:

* Backdrop:

  * Full-screen semi-transparent overlay.

* Panel:

  * Centered or side-docked panel, rounded corners, padding.

* Typography:

  * Title, section headings, body copy consistent with global docs style.

* Layout:

  * Scrollable content area; close button area.

* Integration:

  * Styled relative to this shell only via shared theme tokens; structure and actual rendering defined elsewhere.

  ---

  ## **9\. Assembly Pattern**

  ### **9.1 File Structure (implementation pattern)**

* `/src/components/GlobalHeaderShell/`  
*   `GlobalHeaderShell.build.tsx`  
*   `GlobalHeaderShell.build.css`  
*   `GlobalHeaderShell.logic.ts`  
*   `GlobalHeaderShell.knowledge.ts`  
*   `GlobalHeaderShell.results.tsx`  
*   `GlobalHeaderShell.results.css`  
*   `index.tsx`


  ### **9.2 Assembly Logic**

* `GlobalHeaderShell.logic.ts`

  * Exports hooks/utilities for:

    * `activeTab`, `activeModeByTab`, `hoveredTab`, `modeMenuVisibleForTab`, `viewportBreakpoint`.

    * Navigation handlers for tab clicks, mode menu clicks, hover in/out.

* `GlobalHeaderShell.build.tsx`

  * Renders:

    * Left/center/right zones.

    * Tab List Row.

    * Build/Results Mode Menus (connected to logic state).

    * Brand and publish primitives.

* `GlobalHeaderShell.knowledge.ts`

  * Central tab metadata, mode metadata, breakpoint constants, brand strings, and tooltips.

* `GlobalHeaderShell.results.tsx` / `.results.css`

  * Optional debug output rendering (state panel).

  * Future ARIA announcements and docs payload mapping.

* `index.tsx`

  * Composes all concerns into a `GlobalHeaderShell` component.

  ### **9.3 Integration**

* The shell wraps all builder views and configurations.

* Parent-level code provides:

  * `onPublish`.

  * Router/context providers.

* Shell manages header-specific state and exposes it via:

  * Context, hooks, or props as needed for child components.

  ---

  ## **10\. Implementation Passes**

  ### **10.1 Pass Mapping**

**Pass 0 – Global Header Frame**

* Build:

  * Root container for header shell with three zones (left/center/right).

  * Tab List Row structure (placeholders only for tab labels).

* BuildStyle:

  * Basic header bar styling, zones alignment, baseline spacing.

* Logic:

  * Define initial state shape:

    * `activeTab`, `activeModeByTab`, `hoveredTab`, `modeMenuVisibleForTab`, `viewportBreakpoint`.

* Knowledge:

  * Tab metadata (labels, order).

  * Breakpoint constants.

  ---

**Pass 1 – Left: Calculogic Brand Block**

* Build:

  * Place logo, wordmark, optional tagline primitives in left zone.

* BuildStyle:

  * Responsive rules for brand spacing, tagline visibility.

* Logic:

  * Brand click → navigate home/dashboard (standard link behavior).

* Knowledge:

  * Brand strings and tooltip copy.

  ---

**Pass 2 – Center: Build Tab \+ Build Mode Menu**

* Build:

  * Add Build tab button \+ info icon in Tab List Row.

  * Add `Build Tab – Mode Menu` subcontainer with:

    * “Build Mode Item – Base”

    * “Build Mode Item – Style”

* BuildStyle:

  * Styling for:

    * Active/inactive Build tab.

    * Build mode menu in dropdown form (inactive hover) and pinned/inline form (when Build active).

* Logic:

  * Implement:

    * Tab click (Build) → `activeTab = "build"` (and default mode).

    * Mode item click:

      * Base vs Style for Build (update `activeModeByTab.build`).

    * Hover enter/leave behavior for Build tab:

      * Inactive → transient dropdown.

      * Active → pinned menu.

* Knowledge:

  * Tooltip summary for Build tab.

  * Descriptive strings for Build Base vs Build /Style.

  ---

**Pass 3 – Center: Logic Tab**

* Build:

  * Logic tab button \+ info icon in Tab List Row.

* BuildStyle:

  * Active/inactive styling; hover states.

* Logic:

  * Tab click → `activeTab = "logic"`.

  * Clear/adjust `modeMenuVisibleForTab` as necessary when leaving Build/Results.

* Knowledge:

  * Tooltip and description for Logic.

  ---

**Pass 4 – Center: Knowledge Tab**

* Build:

  * Knowledge tab button \+ info icon in Tab List Row.

* BuildStyle:

  * Active/inactive styling; hover states.

* Logic:

  * Tab click → `activeTab = "knowledge"`.

  * Clear/adjust `modeMenuVisibleForTab` as necessary.

* Knowledge:

  * Tooltip and description for Knowledge.

  ---

**Pass 5 – Center: Results Tab \+ Results Mode Menu**

* Build:

  * Add Results tab button \+ info icon in Tab List Row.

  * Add `Results Tab – Mode Menu` subcontainer with:

    * “Results Mode Item – Base”

    * “Results Mode Item – Style”

* BuildStyle:

  * Styling for:

    * Active/inactive Results tab.

    * Results mode menu as dropdown (inactive hover) and pinned inline (active).

* Logic:

  * Tab click (Results) → `activeTab = "results"` (default mode).

  * Mode item click:

    * Base vs Style for Results (update `activeModeByTab.results`).

  * Hover enter/leave behavior for Results tab (same pattern as Build).

* Knowledge:

  * Tooltip summary for Results tab.

  * Descriptive strings for Results Base vs Results /Style.

  ---

**Pass 6 – Right: Publish Area**

* Build:

  * Publish button primitive in right zone.

* BuildStyle:

  * Responsive variations (full label vs compact/icon-first).

* Logic:

  * Publish button calls `onPublish` hook with current config/project context.

* Knowledge:

  * Tooltip/label text for publish behavior.

  ---

**Pass 7 – Docs Modal (outline only)**

* Logic:

  * Define `openDoc(docId)` and `closeDoc()` actions on the header shell.

  * Wire header info icons to call `openDoc(docId)` (no visible modal yet).

* Knowledge:

  * Associate `docId` values with each header info icon (Build/Logic/Knowledge/Results, publish, and brand if desired).

  * Short summaries for tooltips.

* Results / ResultsStyle:

  * Reserve the semantic mapping for docs payload (e.g., `ResolvedDoc`).

  * Reserve styling hooks for future docs modal.

  ---

  ### **10.2 Export Checklist**

* Tabs appear in fixed order: **Build, Logic, Knowledge, Results**.

* Build/Style and Results/Style are available **only** via mode menus attached to their respective tabs (not separate tabs).

* When Build/Results are inactive:

  * Hovering them shows a transient dropdown with Base and `/Style` options.

* When Build/Results are active:

  * Their mode menus remain visible (pinned) and allow switching between Base and `/Style`.

* Tab strip remains a single row at all breakpoints; mobile enables horizontal scrolling for overflow.

* Brand click navigates home with standard link semantics.

* Publish button:

  * Present and clearly tappable at all breakpoints.

  * Calls `onPublish` when clicked.

* Hover and active states:

  * All tabs and mode items visually communicate focus/hover/active/disabled.

* Accessibility:

  * ARIA live messages reflect tab and mode changes (including `/Style` changes).

* Docs:

  * `openDoc` / `closeDoc` actions are defined and header info icons call `openDoc(docId)`; actual modal UI is deferred to a separate docs configuration/shell.

### **Builder Documentation Modal**

### **1\. Treat Documentation as its own tiny cross-cutting concern**

Make a small “Documentation” layer that every UI element can tap into:

Per-tab (or per-thing):

* Build

  * What this thing is structurally (tab, header, canvas, config list, etc.)

  * Where its docs data lives (a key/id into Knowledge)

* BuildStyle

  * Where the ℹ️ icon sits

  * Tooltip position rules

  * “This thing has docs” affordances (hover highlight, etc.)

* Logic

  * onHoverInfo → show tooltip

  * onClickInfo → open modal (with a docId)

  * onCloseModal → close

* Knowledge

  * The actual documentation content indexed by docId

  * Short summary (for tooltips)

  * Extended content chunks (for modal sections)

* Results

  * “Resolved doc payload” for that docId

  * Think: { title, summary, sections\[\], links\[\] }

* ResultsStyle

  * The modal layout template:

    * Header (title, concern name)

    * Optional “Recommended workflows”

    * Body sections

    * Cross-links list

    * Close button, scroll behavior, etc.

In other words: Results \= “doc data ready to render”, ResultsStyle \= “how the documentation modal looks.”

---

### **2\. Implementation order (matching your left→down path)**

You can implement the docs system in a way that lines up with how you described scanning the UI:

Step 1 – Core docs engine \+ modal shell

* Global DocumentationModal component (even if it’s ugly at first)

* Global state: currentDocId \| null

* Logic: open/close, escape key, clicking backdrop, etc.

* Wire only the header/tab info icons to it at first:

  * Build, Logic, Knowledge, Results, BuildStyle, ResultsStyle

  * Publish block’s ℹ️ if you want

Now you have a working “documentation output system” using Results/ResultsStyle metaphor, before touching the main builder body.

Step 2 – Left column skeleton

Top-down, left side:

1. Configurations section shell

   * Just the area where the configs list will go

   * ℹ️ icon for “Configurations”

   * Connect it to the same docs system (new docId)

2. Atomic components section shell

   * Header row with name \+ ℹ️

   * Empty body for now

   * Docs hook wired

3. Search section shell

   * Search bar area \+ ℹ️

   * Docs hook wired

Each of these only needs:

* Info icon placement (BuildStyle)

* One doc key (Knowledge)

* Click → open docs modal (Logic)

Step 3 – Center canvas area

* Add canvas header row (“Canvas” or similar) with ℹ️

* Empty canvas body is fine right now

* Same docs hookup

Step 4 – Right inspector

* Inspector header (“Inspector” / “Details”) \+ ℹ️

* Empty body, docs hooked in

At that point:

Even if the builder doesn’t do much yet, the entire frame – header, left columns, canvas, inspector – all participate in the same “Documentation output” system.

---

### **3\. Why putting docs first helps**

* You get a single, reusable Results/ResultsStyle pattern for documentation.

* Every time you add a new structural piece later (real config list, real atom palette, real inspector), you already have:

  * An info icon convention

  * A way to attach a docId

  * A place for the explanation to render

### **Interface/Builder doc: define the skeleton**

Keep it light but explicit:

* What the docs engine is:

   A global system that:

  * Resolves docId → content (Knowledge / Results)

  * Renders it in a standard layout (ResultsStyle)

  * Exposes a tiny Logic API: openDoc(docId), closeDoc()

* Minimal IR for docs entries:

  * docId

  * concern (Build / Logic / Header / Canvas / etc.)

  * summary (tooltip)

  * sections\[\] (title \+ body)

  * links\[\] (to other docs)

* Interaction contracts:

  * Any UI element can:

    * Declare docId

    * Show a tooltip using summary

    * Call openDoc(docId) on click

That’s enough to keep it charter-aligned and let you wire the header \+ shells.

### **2\. Later: separate “Documentation Engine” living doc**

Once the builder frame is real, make a small dedicated doc (and eventually its own repo or package) that:

* Treats documentation itself as pure Calculogic data:

  * One or more “Docs Projects”

  * Configurations representing doc pages / topics

  * Knowledge tab holding structured doc content

  * Results/ResultsStyle defining how docs render in:

    * Modals

    * Side panels

    * Full-page help

* Defines export hooks for different UI types:

  * “Web builder docs”

  * “VS Code extension docs”

  * “Electron desktop docs”

  * etc.

This is where the dogfooding really kicks in: the docs engine becomes a Calculogic-powered app that the builder just consumes.

### **3\. Practical sequence**

1. Now, in the Interface doc:

   * Add a short section: “Documentation Engine: Skeleton & Contracts.”

   * Define IR fields \+ openDoc/closeDoc \+ tooltip rules.

   * Implement just enough to support:

     * Header tab docs

     * Header publish docs

     * Left/center/right frame shells

2. After the header \+ frame exist:

   * Spin up a “Documentation Engine” living doc.

   * Start modeling docs as Calculogic configurations.

   * Plan how docs configs get exported/loaded into the UI.

That way:

* You don’t over-scope the current doc.

* You still design it so future you can fully dogfood docs in a stack-agnostic way.

# MVP Enneagram Goal: NL view

## **Configuration 1: `cfg-intro` (Build-owned)**

**Meta**

* id: `cfg-intro`

* type: `Container`

* name: Intro Section

* description: Intro title \+ explanation of the Enneagram test

**Build (owns)**

* Root: `IntroRoot` (section.intro)

* Atoms:

  * `Title`: H1 – “Welcome to my Holistic Character Assessment Toolkit: Enneagram\!”

  * `Heading`: H2 – “Introduction:”

  * `BodyText`: P – intro paragraph

**BuildStyle**

* Uses:

  * `body` base/reset

  * `.container` card

  * `h1` centered

  * `.intro p`

**Workflow**

* empty (no dynamic behavior)

**Knowledge**

* References:

  * `knowledge_introCopy` (optional)

**Results**

* empty

**ResultsStyle**

* empty

---

## **Configuration 2: `cfg-q-motivations` (Build-owned)**

**Meta**

* id: `cfg-q-motivations`

* type: `Container`

* name: Question 1 – Motivations

**Build (owns)**

* Root: `Q1Root` (section.question-container.motivations)

* Prompt atom:

  * H2 – motivations question text

* Sub-containers `M1`–`M9`:

  * each has:

    * `Checkbox` (name="motivations")

    * `RatingDropdown` (1–5)

    * `Label` (motivation sentence)

**BuildStyle**

* Uses:

  * `form` standard

  * `.question-container`, `.question`

  * `#enneagram-form p`

  * `input[type="checkbox"]`

  * `.rating-scale`

  * `label` block

  * global `button` style

**Workflow**

* State:

  * `maxSelections = 4`

  * `selectedCount['Motivations'] = 0`

* Rules:

  * on checkbox change (group `Motivations`):

    * increment/decrement `selectedCount['Motivations']`

    * when checked, set its rating to `1`

    * enforce max 4 (revert \+ alert)

    * log `check` / `uncheck`

  * on rating change (group `Motivations`):

    * if checkbox is checked, log `select`

  * use shared `blueWords` highlighter for Label text

**Knowledge**

* Uses:

  * `knowledge_questionsAndCores.Q1`

  * `knowledge_motivations.options`

**Results**

* empty

**ResultsStyle**

* empty

## **Configurations 3–6: `cfg-q-fears`, `cfg-q-desires`, `cfg-q-weaknesses`, `cfg-q-strengths` (Build-owned)**

Each follows the **same structure** as `cfg-q-motivations`, with only group/type specifics changed.

---

### **Configuration 3: `cfg-q-fears`**

**Meta**

* id: `cfg-q-fears`

* type: `Container`

* name: Question 2 – Fears

**Build**

* Root: `Q2Root` (`section.question-container.fears`)

* Prompt: H2 – fears question text

* Sub-containers F1–F9:

  * checkbox, rating dropdown, label (fear sentences)

**BuildStyle**

* Same as `cfg-q-motivations` (question styles)

**Workflow**

* State:

  * `maxSelections = 4`

  * `selectedCount['Fears'] = 0`

* Rules:

  * same pattern, but group `"Fears"`

**Knowledge**

* `knowledge_questionsAndCores.Q2`

* `knowledge_fears.options`

**Results / ResultsStyle**

* empty

---

### **Configuration 4: `cfg-q-desires`**

* Same pattern, with:

  * Root: `Q3Root` (`.desires`)

  * group `"Desires"`

  * `knowledge_questionsAndCores.Q3`

  * `knowledge_desires.options`

---

### **Configuration 5: `cfg-q-weaknesses`**

* Same pattern, with:

  * Root: `Q4Root` (`.weaknesses`)

  * group `"Weaknesses"`

  * `knowledge_questionsAndCores.Q4`

  * `knowledge_weaknesses.options`

---

### **Configuration 6: `cfg-q-strengths`**

* Same pattern, with:

  * Root: `Q5Root` (`.strengths`)

  * group `"Strengths"`

  * `knowledge_questionsAndCores.Q5`

  * `knowledge_strengths.options`

## **Configuration 7: `cfg-calculateButton` (Build-owned)**

**Meta**

* id: `cfg-calculateButton`

* type: `Container`

* name: Calculate Button

* description: Triggers evaluation and navigates to the Results page

**Build** (owns)

* Root: `CalculateRoot` (`section.actions`)

* Atoms:

  * `Button` – id=`calculate-button`, label=`"Calculate"`

**BuildStyle**

* Uses:

  * `button.primary`

**Workflow**

* Rule:

  * On click `'calculate-button'`:

    * `ratings = collectRatingsFrom([ cfg-q-motivations, cfg-q-fears, cfg-q-desires, cfg-q-weaknesses, cfg-q-strengths ])`

    * `engineOutput = Workflow.cfg-enneagramEngine.evaluate(ratings)`

    * `store(engineOutput, key='enneagramResults')`

    * `navigateTo(page_2)`

**Knowledge**

* empty

**Results**

* empty

**ResultsStyle**

* empty

### **Now: Workflow-owned configurations (logic only)**

These come **after** the Build-owned ones.

## **Configuration 8: `cfg-enneagramEngine` (Workflow-owned)**

**Meta**

* id: `cfg-enneagramEngine`

* type: `Container`

* name: Enneagram Engine

**Build**

* empty

**BuildStyle**

* empty

**Workflow (owns)**

* Constants:

  * `categories = ['M','F','D','W','S']`

  * `categoryNames = { M:'Motivations', F:'Fears', … }`

  * `wingTypeAssociations = [...]`

* Functions:

  * `isDirectWing(typeA, typeB)`

  * `areDirectWings(types[])`

  * `calculateDistance(a, b)`

  * `evaluate(ratings) → { enneagramTypeRatings, categoryBreakdowns, sortedJungianFunctions }`

**Knowledge**

* References:

  * `knowledge_motivations` / `fears` / `desires` / `weaknesses` / `strengths`

  * `knowledge_enneagramTypes`

  * `knowledge_jungianFunctions`

**Results**

* empty

**ResultsStyle**

* empty

## **Configuration 9: `cfg-collapsibleBehavior` (Workflow-owned, optional)**

**Meta**

* id: `cfg-collapsibleBehavior`

* type: `Container`

* name: Collapsible Toggles

* description: Shared behavior for collapsible sections in results

**Build**

* empty

**BuildStyle**

* empty

**Workflow** (owns)

* Rule:

  * On click `.collapsible-toggle`:

    * `content = nextSibling('.collapsible-content')`

    * toggle `content.display` between `'none'` and `'block'`

**Knowledge**

* empty

**Results**

* empty

**ResultsStyle**

* empty

---

## **Configuration 10: `knowledge_questionsAndCores` (Knowledge-owned)**

**Meta**

* id: `knowledge_questionsAndCores`

* type: `Container`

* name: Questions and Cores

* description: Q1–Q5 prompts for motivations, fears, desires, weaknesses, strengths

**Build**

* empty

**BuildStyle**

* empty

**Workflow**

* empty

**Knowledge** (owns)

* Sequence:

  * `Q1`: “Does your character relate to any of these core motivations? …”

  * `Q2`: “Does your character relate to any of these core fears? …”

  * `Q3`: “Does your character relate to any of these core desires? …”

  * `Q4`: “Does your character relate to any of these core weaknesses? …”

  * `Q5`: “Does your character relate to any of these core strengths? …”

**Results**

* empty

**ResultsStyle**

* empty

---

## **Configurations 11–17 (Knowledge-owned)**

All follow the same meta-pattern: only **Knowledge.sequence** is populated.

### **Configuration 11: `knowledge_motivations`**

* Knowledge: M1–M9 motivation options (description, enneagram type \+ name, Jungian function \+ name)

### **Configuration 12: `knowledge_fears`**

* Knowledge: F1–F9 fear options

### **Configuration 13: `knowledge_desires`**

* Knowledge: D1–D9 desire options

### **Configuration 14: `knowledge_weaknesses`**

* Knowledge: W1–W9 weakness options

### **Configuration 15: `knowledge_strengths`**

* Knowledge: S1–S9 strength options

### **Configuration 16: `knowledge_enneagramTypes`**

* Knowledge: types 1–9 with:

  * name

  * description

  * core motivation/fear/desire/weakness/strength

  * Jungian function list

### **Configuration 17: `knowledge_jungianFunctions` \+ `knowledge_introCopy`**

* `knowledge_jungianFunctions`: function keys (Te, Ti, Fe, Fi, Se, Si, Ne, Ni) with name \+ description

* `knowledge_introCopy`: intro title/paragraph (if you want intro text centralized)

All seven:

* Build: empty

* BuildStyle: empty

* Workflow: empty

* Knowledge: owns data

* Results: empty

* ResultsStyle: empty

---

## **Configuration 18: `cfg-results_header` (Results-owned)**

**Meta**

* id: `cfg-results_header`

* type: `Container`

* name: Results Header

* description: Top-level heading for the Results page

**Build**

* empty

**BuildStyle**

* empty

**Workflow**

* empty

**Knowledge**

* empty

**Results** (owns)

* Root: `ResultsHeader` (`section.results-header`)

* Atoms:

  * `H1`: “Results”

**ResultsStyle**

* Uses:

  * `resultsHeader.h1`

  * `#resultsContainer.base` (if shared)

> ## **Configuration 19: `cfg-results_enneagramSummary` (Results-owned)**

**Meta**

* id: `cfg-results_enneagramSummary`

* type: `Container`

* name: Enneagram Type Breakdown

**Build**

* empty

**BuildStyle**

* empty

**Workflow**

* empty (binding is treated as part of Results wiring)

**Knowledge**

* References:

  * `knowledge_enneagramTypes`

**Results (owns)**

* Root: `EnneagramSummaryRoot`

* Atoms:

  * `H2`: “Enneagram Type Breakdown”

* Sub-containers:

  * `DominantType`: binds `enneagramTypeRatings[0]`

  * `AuxType`: binds `[1]`

  * `TertType`: binds `[2]`

  * `InferiorType`: binds `[3]`

**ResultsStyle**

* Uses:

  * `#result` block

  * collapsible/details styles

  ## **Configuration 20: `cfg-results_deepBreakdown` (Results-owned)**

**Meta**

* id: `cfg-results_deepBreakdown`

* type: `Container`

* name: Deep Breakdown & Functions

* description: Category-level Dominant/Aux/Tert/Inferior plus Jungian functions overview

**Build**

* empty

**BuildStyle**

* empty

**Workflow**

* empty

**Knowledge**

* References:

  * `knowledge_motivations`

  * `knowledge_fears`

  * `knowledge_desires`

  * `knowledge_weaknesses`

  * `knowledge_strengths`

  * `knowledge_jungianFunctions`

**Results** (owns)

* Root: `DeepBreakdownRoot` (`section#results-deep`)

* Blocks:

  * `Category_Motivations` – binds `engineOutput.categoryBreakdowns['M']`

  * `Category_Fears` – binds `['F']`

  * `Category_Desires` – binds `['D']`

  * `Category_Weaknesses` – binds `['W']`

  * `Category_Strengths` – binds `['S']`

  * `JungianFunctionsOverview` – binds `engineOutput.sortedJungianFunctions`

**ResultsStyle**

* Uses:

  * `#resultsContainer`

  * `.category h2`

  * `.details`

  * `details > summary`

  * `.collapsible`

  * `.collapsible-content`

  * `.content p`

  ---

That’s everything you listed, reorganized into a **pure prose Project-JSON**:

* Build-owned configs (1–7)

* then Workflow-owned (8–9)

* then Knowledge-owned (10–17)

* then Results-owned (18–20)

Each config has **all six concerns present in a fixed order**, with only the owning concern(s) populated.

> 

# MVP Enneagram Goal: JSON view

Concern key order: **Build → BuildStyle → Workflow → Knowledge → Results → ResultsStyle**.

I’ll show representative configs fully and indicate “same pattern” where it repeats.

---

### **Project: Enneagram Test (Conceptual Project JSON in Prose)**

---

#### **Configuration 1 – `cfg-intro` (Build-owned)**

{

  "id": "cfg-intro",

  "type": "Container",

  "meta": {

    "name": "Intro Section",

    "author": "System",

    "visibility": "public",

    "description": "Intro title \+ explanation of the Enneagram test"

  },

  "Build": {

    "sequence": \[

      "IntroRoot(section.intro)",

      "Title(H1: 'Welcome to my Holistic Character Assessment Toolkit: Enneagram\!')",

      "Heading(H2: 'Introduction:')",

      "BodyText(P: 'The enneagram test helps you understand your character’s core motivations, fears…')"

    \]

  },

  "BuildStyle": {

    "sequence": \[

      "use-style(body.base-reset)",

      "use-style(container.card)",

      "use-style(h1.centered)",

      "use-style(intro.bodyText)"

    \]

  },

  "Workflow": {

    "sequence": \[

      // no dynamic behavior for intro

    \]

  },

  "Knowledge": {

    "sequence": \[

      "ref(knowledge\_introCopy)"   // optional: intro text lives in Knowledge too

    \]

  },

  "Results": {

    "sequence": \[\]

  },

  "ResultsStyle": {

    "sequence": \[\]

  }

}

---

#### **Configuration 2 – `cfg-q-motivations` (Build-owned)**

{

  "id": "cfg-q-motivations",

  "type": "Container",

  "meta": {

    "name": "Question 1 \- Motivations",

    "author": "System",

    "visibility": "public",

    "description": "Motivations question: 9 options with checkbox \+ rating"

  },

  "Build": {

    "sequence": \[

      "Q1Root(section.question-container.motivations)",

      "Prompt(H2: 'Does your character relate to any of these core motivations? Choose only 3 unless you can’t narrow it down.')",

      // Sub-container per option

      "SubContainer(M1, 'option-row', atoms: \[

         Checkbox(name='motivations'),

         RatingDropdown(1..5),

         Label('Motivated to do what is right and just')

       \])",

      "SubContainer(M2, 'option-row', atoms: \[

         Checkbox(name='motivations'),

         RatingDropdown(1..5),

         Label('Motivated to be loved and needed')

       \])",

      // … same pattern for M3..M9 …

      "SubContainer(M9, 'option-row', atoms: \[

         Checkbox(name='motivations'),

         RatingDropdown(1..5),

         Label('Motivated to maintain inner peace and harmony')

       \])"

    \]

  },

  "BuildStyle": {

    "sequence": \[

      "use-style(form.standard)",

      "use-style(.question-container)",

      "use-style(.question)",

      "use-style(\#enneagram-form p)",

      "use-style(input\[type='checkbox'\])",

      "use-style(.rating-scale)",

      "use-style(label.block)",

      "use-style(button.primary)"  // shared button style on page 1

    \]

  },

  "Workflow": {

    "sequence": \[

      "state(maxSelections \= 4)",

      "state(selectedCount\['Motivations'\] \= 0)",

      "rule(onCheckboxChange for group='Motivations': {

         if checked:

           selectedCount\['Motivations'\]++,

           setAssociatedRating(1),

           logEvent('check', optionKey, 'Motivations')

         else:

           selectedCount\['Motivations'\]--,

           logEvent('uncheck', optionKey, 'Motivations')

         if selectedCount\['Motivations'\] \> maxSelections:

           showAlert('You can select only 4 options in this group.'),

           uncheck(),

           selectedCount\['Motivations'\]--

       })",

      "rule(onRatingChange for group='Motivations': {

         if associatedCheckboxIsChecked:

           logEvent('select', optionKey, 'Motivations', ratingValue)

       })",

      "rule(renderLabelWithBlueWords: uses Workflow.blueWords to color specific tokens)"

    \]

  },

  "Knowledge": {

    "sequence": \[

      "ref(knowledge\_questionsAndCores.Q1Prompt)",

      "ref(knowledge\_motivations.options)"  // M1..M9 data

    \]

  },

  "Results": {

    "sequence": \[\]

  },

  "ResultsStyle": {

    "sequence": \[\]

  }

}

---

#### **Configurations 3–6 – `cfg-q-fears`, `cfg-q-desires`, `cfg-q-weaknesses`, `cfg-q-strengths` (Build-owned)**

Each looks like `cfg-q-motivations` with:

* Different prompt text

* Different Knowledge reference (`knowledge_fears`, `knowledge_desires`, etc.)

* `selectedCount['Fears' | 'Desires' | 'Weaknesses' | 'Strengths']`

* same BuildStyle \+ Workflow pattern.

I’ll show one compactly; the others are “same pattern”.

{

  "id": "cfg-q-fears",

  "type": "Container",

  "meta": {

    "name": "Question 2 \- Fears",

    "author": "System",

    "visibility": "public",

    "description": "Fears question: 9 options with checkbox \+ rating"

  },

  "Build":    { "sequence": \[ /\* Q2Root \+ 9 fear option-rows \*/ \] },

  "BuildStyle":{ "sequence": \[ same styles as cfg-q-motivations \] },

  "Workflow": {

    "sequence": \[

      "state(maxSelections \= 4)",

      "state(selectedCount\['Fears'\] \= 0)",

      "rule(onCheckboxChange group='Fears' …)",

      "rule(onRatingChange group='Fears' …)",

      "rule(renderLabelWithBlueWords shared)"

    \]

  },

  "Knowledge": {

    "sequence": \[

      "ref(knowledge\_questionsAndCores.Q2Prompt)",

      "ref(knowledge\_fears.options)"

    \]

  },

  "Results":     { "sequence": \[\] },

  "ResultsStyle": { "sequence": \[\] }

}

> `cfg-q-desires`, `cfg-q-weaknesses`, `cfg-q-strengths` follow the same meta-pattern.

---

#### **Configuration 7 – `cfg-calculateButton` (Build-owned)**

{

  "id": "cfg-calculateButton",

  "type": "Container",

  "meta": {

    "name": "Calculate Button",

    "author": "System",

    "visibility": "public",

    "description": "Triggers evaluation and navigates to the Results page"

  },

  "Build": {

    "sequence": \[

      "CalculateRoot(section.actions)",

      "Button(id='calculate-button', label='Calculate')"

    \]

  },

  "BuildStyle": {

    "sequence": \[

      "use-style(button.primary)"

    \]

  },

  "Workflow": {

    "sequence": \[

      "rule(onClick 'calculate-button': {

         ratings \= collectRatingsFrom(\[

           cfg-q-motivations,

           cfg-q-fears,

           cfg-q-desires,

           cfg-q-weaknesses,

           cfg-q-strengths

         \]),

         engineOutput \= call(Workflow.cfg-enneagramEngine.evaluate, ratings),

         store(engineOutput, key='enneagramResults'),

         navigateTo(page\_2)

       })"

    \]

  },

  "Knowledge": {

    "sequence": \[\]

  },

  "Results":     { "sequence": \[\] },

  "ResultsStyle": { "sequence": \[\] }

}

---

### **Now: Workflow-owned configurations (logic only)**

These come **after** the Build-owned ones.

---

#### **Configuration 8 – `cfg-enneagramEngine` (Workflow-owned)**

{

  "id": "cfg-enneagramEngine",

  "type": "Container",

  "meta": {

    "name": "Enneagram Engine",

    "author": "System",

    "visibility": "internal",

    "description": "Pure computation: scoring, sorting, wing logic"

  },

  "Build":     { "sequence": \[\] },

  "BuildStyle": { "sequence": \[\] },

  "Workflow": {

    "sequence": \[

      "state(categories \= \['M','F','D','W','S'\])",

      "state(categoryNames \= { M:'Motivations', F:'Fears', D:'Desires', W:'Weaknesses', S:'Strengths' })",

      "constant(wingTypeAssociations \= \[...\])",

      "fn(isDirectWing(typeA, typeB))",

      "fn(areDirectWings(types\[\]))",

      "fn(calculateDistance(a, b))",

      "fn(evaluate(ratings): {

         // accumulate enneagramType(...) and jungianFunction(...),

         // compute per-category sorted lists,

         // compute enneagramTypeRatings sorted,

         // compute sortedJungianFunctions,

         // return { categoryBreakdowns, enneagramTypeRatings, sortedJungianFunctions }

       })"

    \]

  },

  "Knowledge": {

    "sequence": \[

      "ref(knowledge\_motivations)",

      "ref(knowledge\_fears)",

      "ref(knowledge\_desires)",

      "ref(knowledge\_weaknesses)",

      "ref(knowledge\_strengths)",

      "ref(knowledge\_enneagramTypes)",

      "ref(knowledge\_jungianFunctions)"

    \]

  },

  "Results":     { "sequence": \[\] },

  "ResultsStyle": { "sequence": \[\] }

}

---

#### **Configuration 9 – `cfg-collapsibleBehavior` (Workflow-owned, optional)**

{

  "id": "cfg-collapsibleBehavior",

  "type": "Container",

  "meta": {

    "name": "Collapsible Toggles",

    "author": "System",

    "visibility": "public",

    "description": "Shared behavior for collapsible sections in results"

  },

  "Build":     { "sequence": \[\] },

  "BuildStyle": { "sequence": \[\] },

  "Workflow": {

    "sequence": \[

      "rule(onClick .collapsible-toggle: {

         content \= nextSibling('.collapsible-content'),

         toggle(content.display between 'none' and 'block')

       })"

    \]

  },

  "Knowledge":  { "sequence": \[\] },

  "Results":    { "sequence": \[\] },

  "ResultsStyle":{ "sequence": \[\] }

}

---

### **Knowledge-owned configurations**

After Workflow-owned configs.

(Only Knowledge has content; everything else empty.)

---

#### **Configuration 10 – `knowledge_questionsAndCores` (Knowledge-owned)**

{

  "id": "knowledge\_questionsAndCores",

  "type": "Container",

  "meta": {

    "name": "Questions and Cores",

    "author": "System",

    "visibility": "internal",

    "description": "Q1–Q5 prompts for motivations, fears, desires, weaknesses, strengths"

  },

  "Build":     { "sequence": \[\] },

  "BuildStyle": { "sequence": \[\] },

  "Workflow":  { "sequence": \[\] },

  "Knowledge": {

    "sequence": \[

      "Q1: 'Does your character relate to any of these core motivations? …'",

      "Q2: 'Does your character relate to any of these core fears? …'",

      "Q3: 'Does your character relate to any of these core desires? …'",

      "Q4: 'Does your character relate to any of these core weaknesses? …'",

      "Q5: 'Does your character relate to any of these core strengths? …'"

    \]

  },

  "Results":     { "sequence": \[\] },

  "ResultsStyle": { "sequence": \[\] }

}

---

#### **Configuration 11 – `knowledge_motivations` (Knowledge-owned)**

{

  "id": "knowledge\_motivations",

  "type": "Container",

  "meta": {

    "name": "Motivations Options",

    "author": "System",

    "visibility": "internal",

    "description": "M1–M9 motivations mapping to Enneagram types and functions"

  },

  "Build":     { "sequence": \[\] },

  "BuildStyle": { "sequence": \[\] },

  "Workflow":  { "sequence": \[\] },

  "Knowledge": {

    "sequence": \[

      "M1: { description: 'Motivated to do what is right and just', enneagramType:'1', … }",

      "M2: { description: 'Motivated to be loved and needed', enneagramType:'2', … }",

      // … M3..M9 …

    \]

  },

  "Results":     { "sequence": \[\] },

  "ResultsStyle": { "sequence": \[\] }

}

> `knowledge_fears`, `knowledge_desires`, `knowledge_weaknesses`,  
>  `knowledge_strengths`, `knowledge_enneagramTypes`, `knowledge_jungianFunctions`, `knowledge_introCopy` all follow the same meta-pattern:  
>  **only Knowledge.sequence is populated**.

---

### **Results-owned configurations**

These come last in the project.

---

#### **Configuration 18 – `cfg-results_header` (Results-owned)**

{

  "id": "cfg-results\_header",

  "type": "Container",

  "meta": {

    "name": "Results Header",

    "author": "System",

    "visibility": "public",

    "description": "Top-level heading for the Results page"

  },

  "Build":      { "sequence": \[\] },

  "BuildStyle":  { "sequence": \[\] },

  "Workflow":   { "sequence": \[\] },

  "Knowledge":  { "sequence": \[\] },

  "Results": {

    "sequence": \[

      "ResultsHeader(section.results-header)",

      "H1('Results')"

    \]

  },

  "ResultsStyle": {

    "sequence": \[

      "use-style(resultsHeader.h1)",

      "use-style(\#resultsContainer.base)"   // if shared

    \]

  }

}

---

#### **Configuration 19 – `cfg-results_enneagramSummary` (Results-owned)**

{

  "id": "cfg-results\_enneagramSummary",

  "type": "Container",

  "meta": {

    "name": "Enneagram Type Breakdown",

    "author": "System",

    "visibility": "public",

    "description": "Dominant/Aux/Tertiary/Inferior Enneagram types summary"

  },

  "Build":      { "sequence": \[\] },

  "BuildStyle":  { "sequence": \[\] },

  "Workflow":   { "sequence": \[\] },

  "Knowledge": {

    "sequence": \[

      "ref(knowledge\_enneagramTypes)"

    \]

  },

  "Results": {

    "sequence": \[

      "EnneagramSummaryRoot(section\#enneagram-summary)",

      "H2('Enneagram Type Breakdown')",

      "DominantType(article, binds engineOutput.enneagramTypeRatings\[0\])",

      "AuxType(article, binds engineOutput.enneagramTypeRatings\[1\])",

      "TertType(article, binds engineOutput.enneagramTypeRatings\[2\])",

      "InferiorType(article, binds engineOutput.enneagramTypeRatings\[3\])"

    \]

  },

  "ResultsStyle": {

    "sequence": \[

      "use-style(\#result)",

      "use-style(details.summaryBlocks)",

      "use-style(collapsible.blocks)"

    \]

  }

}

---

#### **Configuration 20 – `cfg-results_deepBreakdown` (Results-owned)**

{

  "id": "cfg-results\_deepBreakdown",

  "type": "Container",

  "meta": {

    "name": "Deep Breakdown & Functions",

    "author": "System",

    "visibility": "public",

    "description": "Category-level Dominant/Aux/Tert/Inferior plus Jungian functions overview"

  },

  "Build":      { "sequence": \[\] },

  "BuildStyle":  { "sequence": \[\] },

  "Workflow":   { "sequence": \[\] },

  "Knowledge": {

    "sequence": \[

      "ref(knowledge\_motivations)",

      "ref(knowledge\_fears)",

      "ref(knowledge\_desires)",

      "ref(knowledge\_weaknesses)",

      "ref(knowledge\_strengths)",

      "ref(knowledge\_jungianFunctions)"

    \]

  },

  "Results": {

    "sequence": \[

      "DeepBreakdownRoot(section\#results-deep)",

      "Category\_Motivations(block, binds engineOutput.categoryBreakdowns\['M'\])",

      "Category\_Fears(block, binds engineOutput.categoryBreakdowns\['F'\])",

      "Category\_Desires(block, binds engineOutput.categoryBreakdowns\['D'\])",

      "Category\_Weaknesses(block, binds engineOutput.categoryBreakdowns\['W'\])",

      "Category\_Strengths(block, binds engineOutput.categoryBreakdowns\['S'\])",

      "JungianFunctionsOverview(block, binds engineOutput.sortedJungianFunctions)"

    \]

  },

  "ResultsStyle": {

    "sequence": \[

      "use-style(\#resultsContainer)",

      "use-style(.category h2)",

      "use-style(.details)",

      "use-style(details \> summary)",

      "use-style(.collapsible)",

      "use-style(.collapsible-content)",

      "use-style(.content p)"

    \]

  }

That’s the Enneagram Test project laid out in your **Project JSON meta-pattern**:

1. All **Build-owned configs** first (with Build \+ BuildStyle \+ their Workflow/Knowledge hooks).

2. Then **Workflow-owned** engine/behavior configs.

3. Then **Knowledge-owned** data configs.

4. Then **Results-owned** configs with Results \+ ResultsStyle filled, other concerns empty.

[Configuration translation summary](https://chatgpt.com/c/6916d8f7-3a54-8327-940b-2e97c99cf000)

[https\://chatgpt.com/s/t\_691e240e9d80819181c3e030de91ffcf](https://chatgpt.com/s/t_691e240e9d80819181c3e030de91ffcf)

Perfect, that’s the missing puzzle piece: where the data comes from and who “owns” what.

Let me re-anchor the Build Surface NL skeleton around that:

* Configurations list \= DB-backed (user-made, clonable JSON Configuration objects).

* Atomic Components palette \= Plugin-backed (hardcoded atomic templates).

* Search \= DB-backed query over stored Configurations.

* The NL skeleton just defines UI/UX \+ anchors \+ JSON contracts for those three roles; it doesn’t care how the DB or plugin are implemented.

Below is how I’d patch the Build Surface skeleton so it matches exactly what you described, without calling the skeleton itself a Configuration.

---

## **Build Surface – Data Source Clarification (for the NL Skeleton)**

### **Project Header (how to label it)**

At the very top of the NL skeleton, use language like:

Project: Calculogic Builder – Build Surface Workspace (proj-builderSurface)  
Role: Host UI project for editing JSON Configurations.  
Scope: Global inside the Builder; same surface under all header tabs.  
JSON Source of Truth: Reads/writes a single JSON manifest of Configurations \+ Atoms; never owns Configuration concern tabs itself.

So the skeleton is clearly a project-level host UI, not a Configuration.

---

### **1\. Purpose and Scope – with DB/Plugin roles**

Add this under 1.2 / 1.3:

Data roles for left panel sections

* Configurations section (DB-backed)

  * Displays a list/grid of user-created Configurations stored in a database.

  * Each item corresponds to a Configuration JSON object (your cfg-\* shape).

  * Actions here (select, clone, favorite, nominate) operate on DB records and their JSON fields, not on the host UI itself.

  * When the user selects or clones one, the Build Surface switches the active Configuration whose JSON is being edited.

* Atomic Components section (plugin-backed)

  * Displays a palette of Atomic templates supplied by a plugin, e.g. atomic::checkbox, atomic::slider, etc.

  * These are hardcoded / registered in plugin code, not user-created in the DB.

  * Drag/tap from this palette → creates a new SeqAtomic entry in the active Configuration’s Build/BuildStyle/Workflow etc. (according to your JSON rules).

  * The palette itself is read-only; users only ever clone instances into Configurations.

* Search section (DB-backed)

  * Provides search UI for querying Configurations in the database.

  * Results are just another view of those same Configuration JSON objects (with filters, facets, etc.).

  * Selecting a result activates it exactly like selecting a Configuration from the main list.

Important:

The Build Surface owns slots and anchors for these three sections; the database and plugin own the content that appears in those slots.

---

### **3\. Build Concern – make the slots explicit**

In the left panel description, make the slot role clear instead of implying hardcoded content.

For example, under 3.2 Subcontainers (Build):

Catalog Column

* The left column hosts three typed slots:

  1. ConfigurationsSlot – DB-backed list of user Configuration templates/instances.

  2. AtomicPaletteSlot – plugin-backed palette of Atomic templates (atomic::\*).

  3. SearchConfigurationsSlot – DB-backed search results for Configurations.

Each slot is rendered as:

\<div data-anchor={BUILD\_ANCHORS.list(id)}\>

  {/\* DB or plugin injects content here based on id and current filters \*/}

\</div\>

\<div data-anchor={BUILD\_ANCHORS.placeholder(id)}\>

  {/\* Optional placeholder if DB/plugin has no content \*/}

\</div\>

The NL skeleton’s job here:

* Define the anchors like builder-list-configurations, builder-list-atomic-components, builder-list-search-configurations.

* Define how they behave visually/responsively (sizes, collapse, scrolling).

* Not define the actual queries or plugin registries.

---

### **6\. Knowledge Concern – spell out the sources**

In the Build Surface skeleton, give each slot a data source in Knowledge:

6.1 Slot Metadata (Knowledge)

\- Slot "Configurations" (id: configurations)

  \- Data source: DB

  \- Semantic: list/search of JSON \`Configuration\` records (cfg-\*)

  \- Actions: select, clone, favorite, nominate

\- Slot "Atomic Components" (id: atomic-components)

  \- Data source: Plugin registry

  \- Semantic: palette of \`Atomic\` templates defined in plugin code (atomic::\*)

  \- Actions: browse, drag/tap to clone into active Configuration

\- Slot "Search Configurations" (id: search-configurations)

  \- Data source: DB

  \- Semantic: filtered/sorted view of Configuration records

  \- Actions: refine filters, select a result to make it active

This keeps the “everything is JSON” principle intact:

* DB records \= persisted JSON Configuration objects and their meta.

* Plugin registry \= hardcoded JSON/TypeScript definitions for Atomic templates.

* Build Surface doesn’t care how they’re stored—only that:

  * Configurations come from the DB slots.

  * Atoms come from the plugin slot.

  * Search hits are also Configurations from the DB.

---

### **7\. Sync with the JSON manifest**

You can also drop a one-liner into the skeleton’s intro to tie it back to your core principle:

All UI interactions on the Build Surface (selecting a Configuration, dragging an Atomic into the canvas, editing properties in the inspector, reordering fields) read/write the same JSON manifest:

* Configurations come from a DB of Configuration JSON objects (clonable templates).

* Atomic components come from plugin-defined Atomic templates.

* Search is a DB query over the same Configuration JSON set.

That keeps the picture:

* One manifest per project.

* DB \= how you persist and search Configurations (and versions).

* Plugin \= how you define the atomic building blocks.

* Build Surface NL skeleton \= how all that appears and behaves on screen.

