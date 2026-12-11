Here’s a first pass at that living doc, structured so you can keep evolving it.

---

# **Community Knowledge & Domain Panel System**

Living Design Document — v0.1

This document describes how community content, domain-specific databases, panels, moderation, analytics, and infra-cost rules work together in Calculogic/HCAT.  
---

## **1\. Purpose & Goals**

### **1.1 Purpose**

Design a community system where:

* People can share forms, quizzes, knowledge, toolkits, and collections.

* Domains (e.g. Psychology, Story/Narrative, TTRPG, etc.) stay clean, trustworthy, and well-structured.

* Professionals and trusted community members help curate and moderate collaboratively, not punitively.

* No one is charged money unless their usage actually pushes infra costs up in a meaningful, attributable way.

### **1.2 Design Goals**

* Integrity: Domain databases are coherent, not “everything soup.”

* Collaboration: Moderation is conversation-first and educational where possible.

* Transparency: Clear states, reasons, and history for key decisions.

* Democracy: Panels govern themselves with votes and documented proposals.

* Modularity: Features can be added/hidden/removed without breaking the whole system.

* Infra-neutral by default: Most community usage stays free because it fits on shared infra.

---

## **2\. Core Concepts**

### **2.1 Domains**

A Domain is a focused area of knowledge \+ artifacts, e.g.:

* Psychology

* Story / Narrative

* TTRPG / Game Design

* Spirituality / Philosophy

* etc.

Each domain has:

* A Domain DB (logical set of tables / schema).

* A Domain Panel (people with special curation powers).

* Domain-level guidelines and ethics.

### **2.2 Artifacts vs Knowledge vs Social vs Cross-Domain**

Artifacts \= things the user can run or clone:

* Forms

* Quizzes

* Full builder projects / toolkits

* Reusable config blocks

Knowledge \= structured data used by artifacts:

* Traits, archetypes, scales

* Mappings, taxonomies, tags

* Canonical schemas and reference tables

Social/Meta \= how people interact with artifacts/knowledge:

* Favorites / stars / likes

* Ratings

* Comments

* Collections / playlists

* Nominations

Cross-Domain Layer:

* Explicit links between concepts in different domains.

* Cross-domain artifacts/toolkits that intentionally blend domains.

---

## **3\. Data Model (Logical)**

This is logical; physically all of this can live on a single shared DB cluster for a long time.

### **3.1 Community Artifacts**

community\_artifacts  
\- id  
\- owner\_id  
\- domain           (psych, story, ttrpg, cross\_domain, etc.)  
\- kind             (form, quiz, config\_block, toolkit, project\_template, etc.)  
\- visibility       (private, shared\_link, public, official)  
\- status           (community, panel\_flagged, in\_discussion, resolved, panel\_moved, quarantined)  
\- manifest\_json    (JSONB; compiled project/config snapshot at publish)  
\- version  
\- parent\_id        (for forks)  
\- created\_at  
\- updated\_at  
\- pending\_action\_deadline (nullable)  
\- last\_panel\_action\_at  
\- last\_author\_response\_at  
\- resolution\_summary (nullable)

### **3.2 Community Knowledge**

community\_knowledge  
\- id  
\- domain           (psych, story, ttrpg, etc.)  
\- type             (trait, archetype, scale, mapping, taxonomy, etc.)  
\- layer            (official, verified, community, proposed)  
\- status           (same enum as artifacts)  
\- data\_json        (JSONB; structured content)  
\- provenance       (source info)  
\- created\_at  
\- updated\_at  
\- pending\_action\_deadline (nullable)  
\- last\_panel\_action\_at  
\- last\_author\_response\_at  
\- resolution\_summary (nullable)

### **3.3 Social / Meta**

community\_social  
\- id  
\- artifact\_id      (or knowledge\_id \+ kind)  
\- user\_id  
\- action           (favorite, rating, comment, nomination, etc.)  
\- payload\_json     (rating value, comment text, etc.)  
\- created\_at

### **3.4 Cross-Domain Links**

cross\_domain\_links  
\- id  
\- from\_id  
\- from\_domain  
\- from\_type        (artifact, knowledge)  
\- to\_id  
\- to\_domain  
\- to\_type  
\- relation\_type    (maps\_to, implements, similar\_to, inspired\_by, etc.)  
\- confidence       (0–1)  
\- created\_at

### **3.5 Search Index**

search\_index  
\- id               (artifact\_id or knowledge\_id)  
\- domain  
\- kind             (artifact, knowledge)  
\- subtype          (form, quiz, trait, archetype, etc.)  
\- title  
\- summary  
\- tags\_normalized  
\- author\_display  
\- visibility  
\- status           (official, verified, community, flagged, quarantined)  
\- popularity\_score  
\- updated\_at  
\- text\_for\_search  (fulltext column / vector)  
---

## **4\. Roles & Permissions**

### **4.1 User Roles (Global)**

* Regular User

  * Create/edit private content.

  * Publish to community (subject to guidelines).

  * Flag content.

  * Respond to panel notes.

* Panel Member (per domain)

  * All regular user abilities.

  * Access domain review queues.

  * Leave notes for authors.

  * Recommend moves, edits, status changes.

  * Vote on panel membership and proposals.

* Panel Admin (per domain; optional)

  * Configure domain-specific rules/thresholds.

  * Propose rule changes.

  * Help coordinate cross-domain reviews.

* System Maintainer / Core Team

  * Manage system-wide defaults.

  * Handle abuse/spam and safety-critical cases.

### **4.2 Panel Membership & Verification**

Application:

* User submits:

  * Domain(s) they want to help with.

  * Short bio / background.

  * Optional credentials or portfolio.

  * Intent and boundaries.

Eligibility filters (auto):

* Minimum account age.

* Basic participation & behavior checks.

Panel vote:

* Existing panel members can vote:

  * Approve / Reject / Abstain.

* Proposal passes when threshold is met (configurable per domain).

Optional probation:

* New panel member can be flagged as “probationary,” requiring:

  * second confirmation on certain actions, or

  * periodic shadow review of decisions.

---

## **5\. Moderation & Review Flows**

### **5.1 Flag Types**

Users and panelists can flag an item for:

* Out of scope / wrong domain

* Inaccurate / misleading

* Ethical / safety concern

* Spam / low-quality

* Needs clarification / better labeling

### **5.2 Item Status Lifecycle**

States (for artifacts \+ knowledge):

* community – normal, unreviewed or previously resolved.

* panel\_flagged – panel action requested from the author.

* in\_discussion – active back-and-forth between author and panel.

* resolved – concern handled (may still be community/verified/official).

* panel\_moved – panel moved it after deadline / non-response.

* quarantined – hidden or heavily restricted for safety reasons.

### **5.3 Collaborative Review Flow**

1. Flag & Panel Action

   * Panelist creates a review action:

     * Reason

     * Suggested changes (move domain, edit claims, add disclaimer, etc.)

     * Message to author.

   * Item set to panel\_flagged with pending\_action\_deadline.

2. Author Notification

   * Dashboard/email:

     * What was flagged.

     * Domain panel involved.

     * Reason \+ suggestions.

   * Author options:

     * Move to suggested domain.

     * Edit/clarify in current domain.

     * Discuss / ask questions.

     * Appeal / request cross-domain review.

3. Discussion

   * If author chooses to discuss:

     * Status → in\_discussion.

     * Review thread holds messages from both sides.

     * Panelists can help educate, suggest language changes, explain domain boundaries.

4. Resolutions (before deadline)

   * Author accepts recommended move or edits content:

     * Panel reviews and sets resolved (and possibly verified).

   * Author appeals to cross-domain review:

     * Item enters a shared queue for the relevant domain panels.

5. After Deadline

   * If no response and no cross-domain concerns:

     * Domain panel may:

       * move item (panel\_moved),

       * or demote visibility,

       * or quarantine if harmful.

   * Resolution summary is recorded for history and transparency.

---

## **6\. Panel Governance**

### **6.1 Panel Proposals & Voting**

Panel members can create proposals for their domain:

* Add / remove panel member.

* Modify domain guidelines.

* Change thresholds (e.g. flag count for auto-quarantine).

* Change grace periods.

* Confirm/reverse a controversial item decision.

Data:

panel\_proposals  
\- id  
\- domain  
\- proposer\_id  
\- type (add\_member, change\_rule, override\_decision, etc.)  
\- payload\_json  
\- status (open, approved, rejected)  
\- created\_at  
\- closed\_at

panel\_votes  
\- proposal\_id  
\- voter\_id  
\- vote (yes, no, abstain)  
\- created\_at

### **6.2 Rules**

* Minimum quorum for a vote to count.

* Required percentage of “yes” to pass.

* Cooldown or process for revisiting past decisions.

---

## **7\. Analytics & Notifications (Free)**

### **7.1 Domain Health Analytics (for panel)**

* New community entries per time period.

* Flags by type over time.

* Median time to first review.

* Growth in verified/official entries.

* Distribution of cross-domain links involving this domain.

### **7.2 Panel Member Analytics (per member)**

* Reviews handled.

* Notes left to authors.

* Votes cast on proposals/applications.

* Outcomes (how often their recommendations are followed/contested).

### **7.3 Notifications**

* New items flagged in their domain.

* Replies from authors to their notes.

* Approaching deadlines for panel\_flagged items.

* New panel applications in their domain.

* Proposal outcomes.

All of this remains free and runs within the shared infra footprint.

---

## **8\. Infra & Cost Model**

### **8.1 Infra-Neutral Zone (Free)**

* Single shared DB cluster (Postgres or similar).

* Multiple schemas/tables for:

  * core

  * tenant projects

  * community\_artifacts

  * community\_knowledge

  * community\_social

  * cross\_domain\_links

  * panel governance

  * search\_index

* Notifications \+ analytics implemented as:

  * lightweight background jobs,

  * simple aggregates and cached views.

As long as:

* You’re not adding new clusters/instances specifically for a user/domain, and

* Performance is acceptable for everyone on shared infra,

…usage is considered free.

### **8.2 Infra-Pressure Zone (Paid / Sponsored)**

Charging is only considered if a specific user/org/domain:

* Needs a dedicated DB cluster (e.g. regulatory needs, very heavy official/pro data).

* Requires a separate search cluster or large read replicas because of high traffic.

* Runs heavy, constant analytics or exports that would otherwise degrade shared performance.

At that point:

* Pricing is tied directly to the added infra:

  * dedicated cluster cost

  * search infra

  * extra replicas

* Justification remains clear and ethical:

  * “We are only asking you to fund the capacity that exists primarily for you.”

---

## **9\. Modularity & Feature Flags**

### **9.1 Modules**

Key system modules (logical):

* Domain & Cross-Domain Model

* Community Artifacts & Knowledge

* Social/Meta

* Search & Ranking

* Domain Panels & Review Queues

* Collaborative Review Threads

* Panel Governance & Voting

* Panel Analytics & Notifications

### **9.2 Feature Flags**

Each module or feature can be toggled via configuration:

* enable\_panel\_membership\_voting

* enable\_review\_threads

* enable\_cross\_domain\_links

* enable\_grace\_period\_escalation

* enable\_panel\_analytics

This allows:

* Shipping with some modules hidden or simplified.

* Turning off heavy/controversial features without rewriting core schemas.

* Scaling governance complexity with community maturity.

---

## **10\. Open Questions / Future Iterations**

* How strict should domain boundaries be vs. allowing flexible multi-domain tagging?

* What is the default grace period for panel\_flagged items?

* How much of the review history should be visible publicly vs. only to involved parties?

* When to automatically boost/demote content in search based on status \+ panel signals?

* How to visually explain domains, panels, and statuses to new users in a way that feels safe and not intimidating?

---

You can treat this as v0.1 of the “Community & Domain Panel System” doc and iterate: add concrete examples, UI sketches, or JSON schemas alongside each section as you refine the implementation.

Yeah, that makes sense—“good faith failing” sounds like you’re waiting for people to mess up. It’s harsher and more blame-y than what you’re actually trying to do.

You’re not designing for “good faith failing,” you’re designing for:

“What happens when the first step (good-faith conversation) isn’t enough on its own?”

I’ll rewrite the key bits with that flavor instead.

---

## **1\. One-liner (updated)**

Good faith is the first step of the system, not the whole system.  
We start with conversation and collaboration, and then we have clear roles, rules, logs, and safeguards for the situations that can’t be resolved by good faith alone.  
---

## **2\. Short explanation (for talking to someone)**

It’s not an honor system. Good faith is just the first step:

1. First step – Good faith: we assume people mean well and start with notes, explanations, suggestions, and a grace period instead of punishment.

2. Second step – Structure: moderation powers are permissioned and domain-scoped, content moves through clear states (normal, flagged, in discussion, resolved, quarantined), and there are defined processes for each transition.

3. Third step – Safeguards: important actions are logged, rate-limited, and appealable, and panels can still act in edge cases or when the first-step dialogue doesn’t get all the way to a resolution.

So the experience begins from trust, but the system doesn’t depend on trust alone.  
---

## **3\. Living-doc section (rewritten without “good faith failing”)**

### **Good Faith as the First Step, Not the Whole System**

This community isn’t built on a pure honor system.

Good faith is only the first step of the system, not the whole thing.

We design around three layers:

#### **Step 1 – Good Faith (How we start)**

* We assume most people are trying to contribute, not harm.

* When something seems off, the default response is:

  * a note from a domain panelist (what’s off, why it matters),

  * suggested actions (move, edit, clarify, re-tag),

  * and a grace period so the creator has time to respond.

* The focus at this step is education and collaboration:

  * understanding domain boundaries,

  * clearing up misunderstandings,

  * improving content together.

Good faith is the first step: we begin with conversation, not punishment.

#### **Step 2 – Structure (How things actually move)**

Underneath that, there is a structured layer that doesn’t rely on vibes:

* Roles and permissions

  * Not everyone can moderate.

  * Panel members only have powers inside their own domain.

* Explicit content states

  * Items move through states like:

    * community → panel\_flagged → in\_discussion → resolved / panel\_moved / quarantined.

* Time-bound flows

  * Flagged items get a deadline:

    * within that window, creators can respond, edit, or discuss;

    * after that, panels are allowed to act even if there’s no reply.

* Cross-domain processes

  * When domains overlap or disagree, there are defined paths for cross-domain review instead of quiet tug-of-war.

This layer makes sure the system can still progress when the first-step conversation doesn’t fully settle things.

#### **Step 3 – Safeguards and Accountability (When we need firmer handling)**

Some situations need more than dialogue and structure:

* Audit trails

  * All important actions (flags, moves, quarantines, bans) record:

    * who acted,

    * when,

    * and what reason they gave.

* Guardrails

  * Rate limits on how many flags or heavy actions one account can perform.

  * Automatic hiding or quarantine when lots of different users flag the same item.

  * The ability to act quickly in clear harm or safety cases without waiting out a grace period.

* Oversight

  * Panel membership is granted only after verification and panel vote.

  * Panel behavior can be reviewed; consistently harmful or low-quality moderation can lead to removal.

  * Appeals and cross-domain reviews exist, so no single person or panel is the final word everywhere.

This layer handles the cases where the first-step collaborative approach isn’t enough by itself, while keeping power traceable and correctable.

---

### **Put together**

We begin from good faith, because that’s the healthiest first step for humans working together.  
But we don’t depend on good faith alone: we add structure, time-bound processes, logs, guardrails, and oversight for everything that can’t be resolved by that first step.  
Good faith is the first step of the system—not the only step.  
