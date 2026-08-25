*LangGraph pauses and resumes agent execution. CHAP turns the human decision at that pause into portable, hash-linked accountability evidence.*

## Short answer

LangGraph's `interrupt()` function can pause a graph at any point, persist the graph state through a checkpointer and wait for external input. Execution resumes when the graph is invoked with `Command(resume=...)`.

The `chap-langgraph` bridge maps that runtime boundary into CHAP:

1. The agent's proposed output becomes `task.complete`.
2. The interrupt becomes `review.request`.
3. The resume response becomes `decide.approve`, `decide.reject` or `decide.override`.

LangGraph still owns graph execution and checkpoints. CHAP owns the standard decision semantics and evidence around the human intervention.

## Responsibilities

| Concern | LangGraph | CHAP |
|---|---|---|
| Pause and resume execution | `interrupt()` and `Command(resume=...)` | Not a graph runtime |
| Persist graph state | Checkpointer and store | Not a replacement for checkpoints |
| Route between graph nodes | Graph definition | Not a workflow engine |
| Present review UI | Application-defined | Not a UI specification |
| Represent the accountable decision | Application-defined without a bridge | Approve, reject, override, abstain and escalate methods |
| Record a human edit | State update or resume payload | Override artefact with diff, rationale, tags and intent |
| Cross-system audit | Custom integration | Signed, hash-linked evidence model |

## The basic integration flow

### 1. Create or select a CHAP workspace

The workspace should represent the real accountability boundary, such as a customer-support team, a deployment review process or a regulated case queue. Join the LangGraph agent and human reviewers as participants.

### 2. Start the CHAP task with the graph run

Keep the LangGraph thread identifier and CHAP task identifier linked in application state. Do not assume they are interchangeable. A graph thread is a runtime concept, while a CHAP task is an accountable unit of work.

### 3. Complete the proposal before requesting review

When the graph produces the item a person must inspect, record it as the task output or artefact. The review request should identify the exact version the reviewer sees.

### 4. Interrupt the graph

Call `interrupt()` with a JSON-serialisable review payload. Include what the UI needs to render the decision, but avoid placing secrets or unnecessary personal data in either system.

### 5. Record the review request

The bridge emits `review.request` for the relevant human or group. At this point, the LangGraph checkpoint preserves execution state and CHAP preserves the accountable review boundary.

### 6. Classify the resume response

- Accepting the proposal unchanged maps to `decide.approve`.
- Refusing it maps to `decide.reject`.
- Editing it before acceptance maps to `decide.override`.
- Declaring insufficient competence or a conflict can map to `abstain.declare` if that profile is enabled.
- Sending it to another authority can map to `escalate.raise` or a handoff flow.

### 7. Resume with the accepted result

Pass the resulting data to `Command(resume=...)`. If the person made an override, resume with the authorised revised value rather than the stale agent proposal.

## Example: reviewing a tool call

Suppose a graph prepares a database update that changes a customer's credit limit.

The graph constructs the proposed tool call, records it as a CHAP artefact and interrupts before the side effect. The reviewer sees the customer, current limit, proposed limit and supporting evidence.

Three responses have different meanings:

- **Approve:** execute the proposed tool call unchanged and emit `decide.approve`.
- **Edit:** change the limit, record `decide.override` with the field-level patch and rationale, then execute the revised call.
- **Reject:** emit `decide.reject` and route the graph to a safe termination or rework branch.

This distinction is more informative than storing a generic resume payload or `approved: true` flag.

## What to include in the review payload

A useful review view normally includes:

- The proposed artefact or tool call.
- The task purpose and expected consequence.
- The identity and version of the proposing agent.
- Relevant source citations or tool results.
- The allowed decision types.
- The reviewer's authority and any applicable policy reference.
- A place for rationale and structured tags.

CHAP does not mandate the interface. A terminal, web form, chat client or AG-UI application can present the same underlying decision.

## Reliability rules

LangGraph warns that side effects before an interrupt should be idempotent because a node may re-execute. Treat the CHAP write in the same way. Use stable identifiers or idempotency keys so a resumed or retried graph does not create duplicate tasks and decisions.

Also define reconciliation for partial failure:

- LangGraph checkpoint saved, CHAP write failed.
- CHAP decision recorded, graph resume failed.
- Graph resumed, downstream tool execution failed.

These are separate states. A robust integration records enough identifiers to repair them without inventing a second decision.

## Checkpoints are not audit evidence

A checkpoint is designed to resume computation. It may contain the graph state needed for fault tolerance, time travel or memory. It does not automatically express the reviewer's authority, the meaning of a modification, the relationship between an artefact and a decision, or a protocol-level evidence chain.

Conversely, CHAP cannot recreate LangGraph execution from its evidence alone. Keep the checkpointer for runtime durability and CHAP for accountability semantics.

## Start with the supplied bridge

CHAP's implementation registry includes `chap-langgraph`, with examples in the package directory. The package keeps LangGraph optional and accepts dict-shaped state, which also makes its mapping useful as a reference for other graph runtimes.

Begin with one consequential interrupt. Verify that approve, reject and edited-resume cases produce distinct CHAP records. Add escalation and more complex reviewer routing after the basic mapping is reliable.

## Related pages

- [CHAP vs AG-UI](CHAP-vs-AG-UI)
- [From human override to learning signal](From-Human-Override-to-Learning-Signal)
- [CHAP vs workflow engines](CHAP-vs-Workflow-Engines)

## Primary sources

- [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [CHAP implementation registry](https://github.com/BrightbeamAI/chap/blob/main/IMPLEMENTATIONS.md)
- [CHAP LangGraph package](https://github.com/BrightbeamAI/chap/tree/main/packages/chap-langgraph)
- [CHAP specification](https://github.com/BrightbeamAI/chap/blob/main/SPECIFICATION.md)

If you run LangGraph in production, [star CHAP](https://github.com/BrightbeamAI/chap) and test the bridge against a real interrupt flow. Reports from actual checkpoint and retry behaviour are especially valuable.

Last reviewed: 25 August 2026.