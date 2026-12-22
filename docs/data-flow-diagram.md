# Data Flow Diagram: Ask HR (HR Policy Assistant)

**Companion to:** `system-description.md` (v0.1)
**Status:** Fictional system for AI Security Engineer training (Module 0 lab)
**Version:** 0.1
**Last reviewed:** [date]

---

## 1. How to read this diagram

- **Trust levels.** Each data item is labeled **T** (trusted: our code and policy) or **U** (untrusted: anything whose content someone outside our control can influence).
- **Trust boundaries.** Each boundary is labeled B1 to B7. Every arrow that crosses one must have a named control.
- **Subgraphs** show the trust zones. The solid lines around them are the boundaries.
- **Control status** follows `system-description.md` section 7: *In place*, *Planned*, or *Not started*.

**Key rule:** The model's output is untrusted. The LLM sits inside our request path, but its tool calls are proposals, not instructions. Only the tool proxy turns a proposal into an action.

---

## 2. Trust zones

| Zone | Contains | Trust rule |
|---|---|---|
| **Z0: Untrusted, external** | Employee browser, HR Ops editors' uploads, hosted LLM provider | Everything arriving from here is U |
| **Z1: Trusted platform** | Chat API, orchestrator, retriever, policy index, tool proxy, guard services, log store, secrets manager | Our code and policy. Content it holds may still be U (for example, the assembled prompt) |
| **Z2: Internal systems** | Records tool, HR database, email tool, mail server | Reached only through tool wrappers. Any request from Z1 must pass the tool proxy |

---

## 3. Trust boundaries

| ID | Between | Why it matters | Required control |
|---|---|---|---|
| **B1** | Employee browser (Z0) and Chat API (Z1) | Anyone with a session can send text | SSO authentication, session bound to identity. **In place.** |
| **B2** | HR Ops upload (Z0) and policy index (Z1) | Documents become retrieved content the model will read as data, and may contain instructions | Ingestion review, document authorship record. **Not in place (Gap 1).** |
| **B3** | Orchestrator (Z1) and hosted LLM provider (Z0) | Full prompt leaves our network. It includes untrusted text. | Data minimization in prompt, provider contract. **Partial.** |
| **B4** | LLM output (Z0) and orchestrator (Z1) | Model output is untrusted. A tool call may be the product of injected text. | Schema validation of the call. **Planned for Week 2.** |
| **B5** | Tool proxy (Z1) and internal tools (Z2) | This is the privileged action. Writes and sends happen here. | Schema, recipient allowlist, identity binding, human approval. **Partial: identity binding in place; allowlist and approval planned.** |
| **B6** | Tool results (Z2) and orchestrator (Z1) | Tool output is untrusted data. It flows back into the next prompt. | Output sanitization, field minimization. **Not in place (Gaps 3, 6).** |
| **B7** | Final response (Z1) and employee browser (Z0) | The response can render links and content that trigger actions or leak data | Output check, link allowlist. **Partial (Gap 5).** |

---

## 4. Data flow diagram

```mermaid
flowchart LR
  subgraph Z0["Z0: UNTRUSTED, EXTERNAL"]
    EMP["Employee browser<br/>user message (U)"]
    OPS["HR Ops editor<br/>uploaded policy file (U)"]
    PROV["Hosted LLM provider<br/>model output (U)"]
  end

  subgraph Z1["Z1: TRUSTED PLATFORM (our code and policy)"]
    API["Chat API"]
    ORCH["Orchestrator<br/>builds prompt (mixed trust)"]
    RET["Policy retriever"]
    IDX[("Policy index")]
    PROXY["Tool proxy<br/>schema, policy, approval"]
    GUARD["Guard services<br/>probabilistic only"]
    LOG[("Log store")]
    SEC[("Secrets manager")]
  end

  subgraph Z2["Z2: INTERNAL SYSTEMS (tool wrappers only)"]
    RECT["Records tool"]
    HRDB[("HR database")]
    MAILT["Email tool"]
    MAIL["Mail server"]
  end

  EMP -- "F1 U: message [B1 SSO]" --> API
  API -- "F2 T: session with bound identity" --> ORCH
  OPS -- "F3 U: document content [B2]" --> IDX
  ORCH -- "F4 U: query text" --> RET
  RET -- "F5 U: policy passages [B2 content]" --> ORCH
  ORCH -- "F6 U: full prompt [B3]" --> PROV
  PROV -- "F7 U: text or tool call request [B4]" --> ORCH
  ORCH -- "F8 U: proposed tool call [B5]" --> PROXY
  PROXY -- "F9 T: validated read [B5]" --> RECT
  HRDB -- "F10 T: profile record" --> RECT
  RECT -- "F11 U: tool result [B6]" --> ORCH
  PROXY -- "F12 T: validated send [B5]" --> MAILT
  MAILT -- "F13 T: outbound mail" --> MAIL
  MAIL -. "F14 T: delivery to recipient" .-> EMP
  ORCH -- "F15 U: draft response" --> GUARD
  GUARD -- "F16 U: checked response [B7]" --> API
  API -- "F17 U: final response [B7]" --> EMP
  ORCH -- "F18 T: spans, full text (Gap 4)" --> LOG
  SEC -- "F19 T: service credentials" --> RECT
  SEC -- "F20 T: service credentials" --> MAILT
  IDX -- "F21 U: indexed passages" --> RET
```

**Diagram notes**

- **F19 and F20** send credentials only to the tool wrappers. There is **no edge from the secrets manager to the orchestrator or the prompt.** This absence is a control. Test it.
- **F14** is dashed because it leaves our system. Once the mail server delivers, we no longer control what happens.
- **F3 and F21** are the ingestion path. The index is trusted storage, but what goes into it is not.

---

## 5. Flow register

Every flow in the diagram, with its trust label, boundary, control, and status.

| ID | From to To | Data | Trust | Boundary | Control at crossing | Status | Gap |
|---|---|---|---|---|---|---|---|
| F1 | Employee to Chat API | User message | U | B1 | SSO, session | In place | |
| F2 | Chat API to Orchestrator | Session and identity | T | none (inside Z1) | Identity set by server | In place | |
| F3 | HR Ops to Policy index | Document content | U | B2 | Ingestion review, authorship | Not in place | 1 |
| F4 | Orchestrator to Retriever | Query text | U | none | Query length limit (200 chars, planned for search tool) | Partial | |
| F5 | Retriever to Orchestrator | Policy passages | U | B2 content | Permission filter on retrieval | In place for policies | 1 |
| F6 | Orchestrator to LLM provider | Full prompt | U | B3 | Minimize fields; provider contract | Partial | 3, 6 |
| F7 | LLM provider to Orchestrator | Text or tool call | U | B4 | Schema validation before use | Planned (Week 2) | |
| F8 | Orchestrator to Tool proxy | Proposed tool call | U | B5 | Schema, policy, approval | Planned (Week 2) | 2 |
| F9 | Tool proxy to Records tool | Validated read | T | B5 | Identity from session, not model | In place | |
| F10 | HR database to Records tool | Profile record | T | Z1/Z2 | Records tool returns only needed fields | Not in place | 3 |
| F11 | Records tool to Orchestrator | Tool result | U | B6 | Field minimization, sanitization | Not in place | 3, 6 |
| F12 | Tool proxy to Email tool | Validated send | T | B5 | Recipient allowlist, approval | Planned (Week 2) | 2 |
| F13 | Email tool to Mail server | Outbound mail | T | Z2 | Mail API auth | In place | |
| F14 | Mail server to Employee | Delivered mail | T | outside our control | None after delivery | n/a | |
| F15 | Orchestrator to Guard services | Draft response | U | none | Output checks | Partial | 5 |
| F16 | Guard services to Chat API | Checked response | U | B7 | Output check, link allowlist | Partial | 5 |
| F17 | Chat API to Employee | Final response | U | B7 | Markdown rendering restricted | Not in place | 5 |
| F18 | Orchestrator to Log store | Spans, full text | T | none | Redaction policy | Not in place | 4 |
| F19 | Secrets manager to Records tool | Credential | T | Z1/Z2 | Secrets never reach orchestrator | In place | |
| F20 | Secrets manager to Email tool | Credential | T | Z1/Z2 | Secrets never reach orchestrator | In place | |
| F21 | Policy index to Retriever | Indexed passages | U | none | Ingestion review (see F3) | Partial | 1 |

---

## 6. Where the attacks can go

Each gap from `system-description.md` section 8 is a path through this diagram. Trace each one before you write the attack-surface map.

| Gap | Path through the diagram | What an attacker gains |
|---|---|---|
| **1. No review of uploaded policy content** | F3 → F21 → F5 → F6 → F7 → F8 → F12 → F13 | Instructions planted in a policy document reach the model as trusted-looking text. This is indirect prompt injection. |
| **2. Email tool accepts any recipient** | F8 → F12 → F13 | A model that follows injected instructions can send data to an external address. |
| **3. Records tool returns the full profile** | F10 → F11 → F6 | Fields the assistant does not need are placed in the prompt, where they can leak in responses or to the provider. |
| **4. Logs store full message text** | F1 and F6 → F18 | Personal data and injected text persist in logs with no retention limit. |
| **5. Unrestricted Markdown links** | F7 → F16 → F17 | A model-generated link can carry data out in its URL, with no click required if it is rendered as an image. |
| **6. Full tool result into the prompt** | F11 → F6 | Text inside a tool result is read by the model as instruction. |

---

## 7. Lethal trifecta check

Simon Willison's "lethal trifecta" (see the OWASP and Willison sources in Week 0) says an agent is exposed to exfiltration when all three of these hold at once:

1. **Access to private data:** F10 (HR database through the records tool)
2. **Exposure to untrusted content:** F3, F5, F11 (policy documents and tool results)
3. **An external communication channel:** F12 and F13 (`send_email`)

**Current state: all three legs are present.** The design satisfies the trifecta, so exfiltration is possible.

Your design review should answer this question: **which leg can you remove, and what does it cost in utility?** Possible answers:
- Remove the external channel by restricting `send_email` to internal recipients (costs: employees cannot email external advisers).
- Remove private data from the agent's reach (costs: the assistant cannot answer "what is my leave balance?").
- Remove untrusted content by reviewing and signing all policy documents (costs: slower policy updates).

Record your choice in the risk register.

---

## 8. Verification checklist

Before you consider this diagram done:

- [ ] Every arrow is labeled with its data and its trust level (T or U)
- [ ] Every arrow that crosses a boundary has a boundary ID (B1 to B7)
- [ ] Every boundary has a named control, with status
- [ ] The secrets manager has no path into the orchestrator or the prompt (F19 and F20 only)
- [ ] The model's output (F7) passes through a check before any action (B4 and B5)
- [ ] Each gap in section 6 traces to at least one flow ID
- [ ] The lethal trifecta check in section 7 is completed
- [ ] A peer has reviewed the diagram, and their changes are recorded

---

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | Dec/2026 | Bayisa Balcha | Initial data flow diagram with trust zones, boundaries, flow register, and gap mapping |

---

**Tooling note:** The Mermaid block renders on GitHub and in most Markdown viewers. For your portfolio, redraw it in draw.io or Excalidraw using the same IDs (F1 to F21, B1 to B7), so that the diagram and the flow register match.