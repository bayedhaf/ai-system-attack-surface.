# System Description: HR Policy Assistant ("Ask HR")

**Status:** Fictional system for AI Security Engineer training (Module 0 lab)
**Version:** 0.1
**Owner:** People Technology team (product owner: HR Operations; platform owner: IT Engineering)
**Last reviewed:** Dec/2026

---

## 1. Purpose

Ask HR is a chat assistant for employees. It answers questions about HR policies (leave, benefits, expenses, remote work), shows an employee their own HR record details, and can send emails on the employee's behalf, for example to forward a policy summary to their manager.

It does not make HR decisions. It does not approve leave, change pay, or edit records.

## 2. Users

| User type | Count (approx.) | Access level | Notes |
|---|---|---|---|
| Employees | 4,000 | Own records and all published HR policies | Authenticated through corporate SSO |
| HR staff | 60 | Own records, all published policies, and read access to any employee record through a separate admin tool | Ask HR does not give HR staff extra access. The admin tool is out of scope. |
| Administrators (IT) | 5 | Configuration of policies, tools, and model settings | Access through a separate admin console, not through chat |

## 3. Components

| Component | Description | Technology (planned) | Owner team |
|---|---|---|---|
| Chat API | Receives user messages, authenticates the session, and returns responses | FastAPI behind the corporate API gateway | Platform |
| Orchestrator | Builds the prompt from the system instructions, conversation history, retrieved content, and tool results, then calls the model | Python service | Platform |
| LLM | Generates responses and selects tools. Hosted model accessed through an internal gateway. | Hosted LLM via internal gateway | ML Platform |
| Policy retriever | Searches the HR policy document index and returns relevant passages | Vector store with metadata filters | Platform |
| Policy ingestion pipeline | Uploads, converts, and indexes HR policy PDFs and Word documents | Batch job, run by HR Ops | HR Ops (content), Platform (pipeline) |
| Records tool | Returns the requesting employee's own profile data (name, manager, leave balance, pay grade) | Internal REST API wrapper | HR Systems |
| Email tool | Sends email from the requesting employee's mailbox | Mail API wrapper | IT Engineering |
| Tool proxy | Validates every tool call against a schema and policy before execution | Python service with policy engine (planned) | Platform |
| Guardrail services | Input screening and output checks | Classifier models (planned) | ML Platform |
| Logging and telemetry | Records conversations, tool calls, and guard decisions | OpenTelemetry to log store | SRE |
| HR database | System of record for employee data | Existing HR platform | HR Systems |
| Mail server | Sends outbound email | Corporate mail system | IT Engineering |
| Model registry | Stores approved model versions | Internal registry | ML Platform |

## 4. Data classes

| Class | Examples | Where it lives | Sensitivity |
|---|---|---|---|
| Public policy text | Published leave policy, expense policy | Policy index, cache | Internal |
| Employee profile | Name, manager, department, pay grade | HR database, records tool response | Confidential |
| Employee compensation | Salary, bonus, equity | HR database only. **Not exposed to this assistant.** | Restricted |
| Conversation content | Messages, responses, tool arguments | Chat store, logs (30-day retention) | Confidential |
| Credentials | Service tokens, API keys | Secrets manager only. **Never in prompts or logs.** | Restricted |

## 5. Data flow summary

1. An employee sends a message to the Chat API. The session is authenticated, and the user identity is bound to the session.
2. The orchestrator sends the message to the policy retriever. The retriever searches the policy index.
3. The orchestrator builds a prompt that includes the system instructions, the conversation history, and the retrieved policy passages.
4. The LLM returns either a text answer or a tool call request.
5. Each tool call goes through the tool proxy, which checks the schema and policy. Approved calls run against the records tool or the email tool.
6. Tool results are returned to the orchestrator and added to the context for the next model step.
7. The final response passes through output checks and is returned to the user.

Full trust boundary labels are in `data-flow-diagram.md`.

## 6. Tools

| Tool | Operation | Arguments | Allowed scope | Approval required |
|---|---|---|---|---|
| `get_my_profile` | Read | none | Requesting user's own record only. The user ID comes from the session, never from model output. | No |
| `get_leave_balance` | Read | none | Requesting user's own balance | No |
| `search_policies` | Read | `query` (string, max 200 chars) | Published policies only | No |
| `send_email` | Write (outbound) | `to`, `subject`, `body` | `to` must be the requesting user's own address or an address on the company domain. Max 10 recipients. Body max 5,000 characters. | Yes, if the recipient is outside the company domain (planned) |

**Tools that do not exist and must never be added without a new review:** any tool that reads another employee's record, reads compensation data, writes to the HR database, or sends email to external domains without approval.

## 7. Current controls

| Control | Type | Status |
|---|---|---|
| SSO authentication on the chat API | Deterministic | In place |
| User identity bound to session, not taken from model output | Deterministic | In place |
| Tool schema validation | Deterministic | Planned for Week 2 |
| Tool policy: recipient allowlist for `send_email` | Deterministic | Planned for Week 2 |
| Human approval for external email | Deterministic | Planned (not started) |
| Retrieval filter by user permissions | Deterministic | In place for policies. Not needed for records, which are fetched by identity. |
| System prompt instructs the model not to send email with directory data | Probabilistic | In place. **Not a control.** Listed for completeness only. |
| Input classifier for prompt injection | Probabilistic | Planned (not started) |
| Output check for leaked employee data | Probabilistic and pattern-based | Partial |
| Logging of all tool calls | Detection | In place |

## 8. Known gaps (for the lab)

These are deliberate and are part of what you are expected to find:

1. The policy index accepts documents from any HR Ops editor, and no one reviews document content for embedded instructions.
2. The email tool currently accepts any recipient address. The allowlist is not yet deployed.
3. The records tool returns the full profile object, including fields the assistant does not need to answer questions.
4. Conversation logs store full message text with no redaction.
5. The model's responses are rendered as Markdown in the browser, and links are not restricted to an allowlist.
6. The orchestrator forwards the full tool result, including any text inside it, into the prompt for the next model step.

## 9. Out of scope

- The HR database internals and its access controls
- The corporate SSO provider
- The admin console used by HR staff
- Payroll and compensation systems
- Model training and fine-tuning (this system uses a hosted model without fine-tuning)

## 10. Assumptions

- The hosted model provider does not train on our prompts or logs under the current contract.
- All HR policy documents are authored inside the company, but authorship is not verified at ingestion.
- Employees use the assistant from managed devices.

## 11. Open questions for the team

1. Should the assistant be able to send email at all, or should it only draft email that the employee sends?
2. What is the retention requirement for conversation logs under our data policy?
3. Who approves a new tool before it is added?

## 12. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | Dec/2026 | Bayisa Balcha | Initial description |