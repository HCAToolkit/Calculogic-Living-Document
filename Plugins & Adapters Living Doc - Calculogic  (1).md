# Foundational and Repo-Specific Concern system

The shared concern charter (Universal Foundation §0 through the Foundational Consistency Clause §11) that used to open this doc now lives in one file: [Concern system charter](shared/concern-system-charter.md). This doc's own guidance starts below.

This doc's copy of the charter called the Logic concern "Logic (Workflow)" throughout. The shared file keeps the Engine & API wording, "Logic".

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