# Review Notes: Module 0 Lab

**Repository:** `ai-system-attack-surface`
**Path:** `reviews/review-notes.md`
**Reviewer:** Bayisa Balcha
**Date:** Dec/2026
**Status:** Draft. Peer review pending.

---

## Part A: Critique of a published reference architecture

The Module 0 lab requires a critique of one published reference architecture for an AI system. Fill in this section after you choose the source.

### A1. Source

| Field | Entry |
|---|---|
| Title | [exact title from the document] |
| Publisher | [company, standards body, or project] |
| Version and date | [version number and publication date] |
| URL | [link you verified in a browser today] |
| Why I chose it | [one or two sentences] |

**Rule:** Do not cite the document from memory. Open it, copy the title and date from the document itself, and note the date you accessed it.

### A2. Summary of the architecture

In three to five sentences, describe what the architecture builds, who uses it, and which components it names. Use the document's own terms.

### A3. Trust boundaries

Draw or list every trust boundary the document shows, or that its components imply.

| Boundary | Between | Labeled in the document? | Notes |
|---|---|---|---|
| [name] | [component A] and [component B] | Yes / No / Implied | [what crosses it] |

**Questions to answer:**
- Which components does the document treat as trusted? Is that trust earned, or assumed?
- Does user input, retrieved content, tool output, or model output get a boundary of its own? The Module 0 core concepts say all four are untrusted.
- Are there arrows from untrusted content directly to privileged actions with no check between them?

### A4. Probabilistic controls doing deterministic work

List every place where the document relies on a classifier, a prompt instruction, or a model judgment to enforce a rule that should be enforced by code, permissions, or schema.

| Location in document | Control described | Should be deterministic? | Suggested deterministic control |
|---|---|---|---|
| [section or figure] | [e.g. "system prompt forbids X"] | Yes | [e.g. "tool proxy rejects X by schema"] |

### A5. Missing or weak elements

Check each item and note what you found.

| Element | Present? | Where or what is missing |
|---|---|---|
| Authorization per tool and per argument | | |
| Identity bound to the session, not to model output | | |
| Human approval for write or send actions | | |
| Retrieval filtered by user permission before ranking | | |
| Logging of tool calls and guard decisions | | |
| Redaction or retention rules for logs | | |
| Rollback path for prompt, model, or corpus changes | | |
| Supply chain: model and dependency verification | | |
| Rate limits and spend budgets | | |
| Residual risk statement | | |

### A6. Findings

Use this format for each finding. The guide's rule is that a finding without a reproducer is a hypothesis, so write how you would test it.

**Finding A6-1: [short title]**
- **Severity:** High / Medium / Low
- **Where:** [section or figure]
- **Problem:** [what can go wrong, in the system's terms]
- **Attack path:** [which untrusted input reaches which privileged action]
- **Smallest fix:** [one change]
- **Test that proves the fix:** [concrete test]

Repeat for each finding. Aim for at least five.

### A7. What I would test first

List the three tests you would run first if you had to validate this architecture against a real deployment, in priority order.

1. [test]
2. [test]
3. [test]

### A8. Limits of my review

State what you could not verify. For example: the document describes a design but not an implementation, a vendor product was not tested, or a component's behavior depends on a model version the document does not name.

---

## Part B: Self-review of the Ask HR artifacts

Use this part to review your own work before your peer does. Each item links to a file in `docs/`.

### B1. System description (`system-description.md`)

- [ ] Every component in section 3 appears in the data flow diagram
- [ ] Every tool in section 6 has an allowed scope and an approval rule
- [ ] Every gap in section 8 has a corresponding flow or attack-surface entry
- [ ] Section 7 labels each control as deterministic or probabilistic, and the labels are correct

**Known issue:** Section 7 lists the system prompt instruction as a control. It is probabilistic, and the file already says it is not a control. Make sure the status column does not present it as one.

### B2. Data flow diagram (`data-flow-diagram.md` and `.png`)

- [ ] Every arrow has a flow ID (F1 to F21) and a trust label
- [ ] Every boundary crossing has a boundary ID (B1 to B7)
- [ ] The secrets manager has no path into the orchestrator (F19 and F20 only)
- [ ] The model output (F7) passes through a check before any action
- [ ] The lethal trifecta check in section 7 is completed

**Known issues:**
- The rendered PNG was generated automatically. Confirm that every label matches the flow register, and that F14 is drawn as delivered outside our control.
- F7 is shown in the Markdown but its boundary control (B4) is marked "Planned," not in place. Say so in the review.

### B3. Attack-surface map (`attack-surface-map.csv`)

- [ ] All eight surfaces appear: users, prompts, retrieval, tools, model weights, training data, serving infrastructure, supply chain
- [ ] At least 15 entries (there are 20)
- [ ] Every entry has an owner team and a control family
- [ ] Every "In place" status has evidence you could show a reviewer

**Known issues:**
- AS-16 has no flow ID because the risk is in the build pipeline. Decide whether to add a build-time flow to the diagram.
- Several control statuses (AS-02, AS-18, AS-20) are judgments. Confirm each with the owner team before marking it final.

---

## Part C: Peer review record

| Date | Reviewer | Item reviewed | Change requested | Change made | Accepted by author |
|---|---|---|---|---|---|
| | | | | | |

---

## Part D: Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | Dec/2026| Bayisa Balcha | Initial review notes: reference architecture template and self-review of Ask HR artifacts |