# AI System Attack Surface: Module 0 Lab

This repository contains the Module 0 lab for the AI Security Engineer Expert Guide (Edition 1.0). It maps the attack surface of a fictional AI system, **Ask HR**, an HR policy assistant that answers policy questions, reads an employee's own record, and sends email on the employee's behalf.

> **Scope and ethics.** This is a paper exercise on a fictional system. It does not test any live system. Test only systems you own or have written permission to test. Treat every control in this repository as unproven until a test proves it.

---

## What this lab teaches

- Describing an LLM system as a pipeline of untrusted inputs, probabilistic decisions, and privileged actions
- Drawing trust boundaries and marking each data flow as trusted or untrusted
- Separating deterministic controls (permissions, schemas, allowlists) from probabilistic ones (classifiers, prompts)
- Mapping an attack surface to owners and control families
- Reviewing a design critically and recording the review

---

## Repository layout

```
ai-system-attack-surface/
├── README.md                          this file
├── docs/
│   ├── system-description.md          the Ask HR system: users, components, data, tools, controls, known gaps
│   ├── data-flow-diagram.md           trust zones, boundaries B1-B7, flow register F1-F21, gap mapping
│   └── attack-surface-map.csv         20 attack-surface entries across all eight surfaces
└── reviews/
    └── review-notes.md                reference architecture critique template and self-review
```

---

## How the files connect

The files are meant to be read in this order, and each one feeds the next:

1. **`system-description.md`** defines the system. Its section 8 lists six known gaps, which the rest of the lab is built to find.
2. **`data-flow-diagram.md`** traces every data flow through the system. Each gap maps to one or more flow IDs (F1 to F21) and boundaries (B1 to B7).
3. **`attack-surface-map.csv`** lists the attack surfaces. Each row cites the flow IDs it depends on and the gap it relates to, so every entry can be traced back to the diagram.
4. **`review-notes.md`** records the critique. Part A is for a published reference architecture. Part B reviews the files in this repository.

If you change one file, check the others. A new component should appear in the system description, the diagram, and the attack-surface map.

---

## Key terms

| Term | Meaning in this lab |
|---|---|
| **U (untrusted)** | Data whose content someone outside our control can influence, such as user messages, uploaded documents, retrieved passages, tool results, and model output |
| **T (trusted)** | Our code, policy, and configuration, and data we control at the point it is produced |
| **Boundary (B1 to B7)** | A place where data crosses from one trust zone to another. Every crossing needs a named control. |
| **Deterministic control** | A check that always gives the same result for the same input, such as a schema, permission, or allowlist. It bounds what can happen. |
| **Probabilistic control** | A check that is right some of the time, such as a classifier or a prompt instruction. It reduces risk but is never the only check. |
| **Gap (1 to 6)** | A known weakness in Ask HR, defined in `system-description.md` section 8 |

---

## Status

| Artifact | Version | Status |
|---|---|---|
| `system-description.md` | 0.1 | Draft. Open questions in section 11 are unresolved. |
| `data-flow-diagram.md` | 0.1 | Draft. Flow register and gap mapping pending peer review. |
| `attack-surface-map.csv` | 0.1 | Draft. Some control statuses are judgments pending owner confirmation. |
| `review-notes.md` | 0.1 | Draft. Part A awaits the chosen reference architecture. Peer review pending. |

**Known issues before peer review:**
- The system prompt is listed as a control in `system-description.md` section 7. It is probabilistic and is not a control.
- The model-output check (B4) is planned, not in place.
- AS-16 (dependency supply chain) has no flow ID because the risk sits in the build pipeline.
- Control statuses for AS-02, AS-18, and AS-20 need confirmation from the owner teams.

---

## How to contribute

1. Make changes on a branch, not on `main`.
2. Update the change log in the file you edit, and bump its version number.
3. If you add a component, update every file that refers to it (see *How the files connect*).
4. Request a peer review. Record the review in `reviews/review-notes.md`, Part C.

---

## Definition of done for this lab

- [ ] Scope and ethics statement written, and kept outside this repository if it is private
- [ ] System description reviewed and changes recorded
- [ ] Data flow diagram complete, with every arrow labeled and every boundary tied to a control
- [ ] Attack-surface map with at least 15 entries across all eight surfaces, each with an owner and a control family
- [ ] Reference architecture critique completed in `review-notes.md`, Part A
- [ ] One peer review completed and recorded

---

## References

The sources for the concepts in this lab are in the Module 0 section of the AI Security Engineer Expert Guide and its resource index (page 26). Start with the OWASP AI Exchange (owaspai.org), the OWASP Top 10 for LLM Applications 2025 (genai.owasp.org), and Simon Willison's "lethal trifecta" post (June 2025). Check each source before citing it.