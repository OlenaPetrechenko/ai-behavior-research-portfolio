# AI Network Support Assistant
**Conversation Design · Agent Behavior · Tool Interaction · Voice UX · Evaluation**

Independent design case study, informed by my experience designing enterprise IoT and network-diagnostics interfaces. This is a new, fictional customer-support scenario, not a reconstruction of my previous employer's product. The agent, tools, knowledge base and transcripts are prototypes; no production integration or customer research is claimed.

## 01 / Problem and scope

When residential internet stops working, customers may describe symptoms without knowing whether the issue is with Wi-Fi, a device, the router or the provider's network. An assistant that jumps directly to advice can waste time or encourage unnecessary changes. A useful support agent should gather the minimum missing information, use verified diagnostics when available, explain uncertainty and hand off unresolved issues with context.

**Primary user:** a residential internet customer, often without technical expertise, using text chat or a voice channel.
**Business objective:** resolve eligible low-risk incidents and transfer cases that require a specialist. Reduced repeat contacts and successful self-service are hypotheses, not measured outcomes.

**In scope:** slow internet, intermittent connectivity, no connection, local device issues, service outages, diagnostics, low-risk guidance and human handoff.
**Out of scope:** billing disputes, emergency communications, remote changes to network equipment, production authentication and live infrastructure integrations.

## 02 / Design decisions

| Problem | Design decision | Why |
|---|---|---|
| Ambiguous symptoms | Ask about symptom and scope only when those details change the next action | Avoid repeated or generic questioning |
| Multiple possible causes | Separate customer-reported symptoms from diagnostic observations and hypotheses | Prevent unsupported root-cause claims |
| Diagnostics require account access | Use authenticated session and minimum necessary data; never ask for passwords | Protect account and device data |
| An agent may act too soon | Start with read-only checks; request explicit confirmation before creating a support case | Preserve user control |
| A tool may be unavailable | Distinguish timeout, permission denial, stale data and confirmed outage | Failure is not evidence that the network is healthy |
| Voice conversations have limited working memory | Ask one question per turn; use brief explanations and confirm critical details | Reduce listening effort |
| Knowledge can be incomplete | Use retrieved, applicable instructions; acknowledge missing or contradictory information | Avoid inventing provider policy |

## 03 / Conversation architecture

```mermaid
flowchart TD
    A[Understand request] --> B{User requests human?}
    B -->|Yes| H[Offer human handoff]
    B -->|No| C{Enough context for next step?}
    C -->|No| D[Ask one relevant question]
    D --> C
    C -->|Yes| E[Read-only diagnostic or knowledge lookup]
    E --> F{Verified evidence available?}
    F -->|Yes| G[Explain finding and safe next step]
    F -->|No| R[Explain limitation and offer recovery]
    G --> I{Resolved according to user?}
    I -->|Yes| J[Summarize and close]
    I -->|No| H
    R --> H
    H --> K[Confirm handoff or case creation]
    K --> L[Share verified status and summary]
```

The flow is a design reference rather than a fixed script. A request for a human takes priority over self-service. State is updated when the customer corrects earlier information.

## 04 / Deliverables

| Deliverable | What it demonstrates |
|---|---|
| [Intents, entities and dialogue states](CONVERSATION-SPEC.md) | NLU taxonomy, slot collection, disambiguation, fallback, voice design |
| [Agent instructions, tools and knowledge](AGENT-SPEC.md) | Baseline and revised system instructions, tool contracts, permissions, failure handling, retrieval policy |
| [Evaluation protocol and test cases](EVALUATION.md) | Before/after comparison, test fixtures, recovery and escalation criteria |
| [Pilot 01 — Five-turn behavior comparison](PILOT-01-THREE-TURN.md) | Observed responses, clarification, consent, handoff and simulated failure recovery |
| [Pilot 02 — Knowledge grounding](PILOT-02-KNOWLEDGE-GROUNDING.md) | Tests 06–08: relevant, missing and contradictory synthetic knowledge; source traceability |
| [Project evidence standards](../EVALUATION-METHODOLOGY.md) | Transparent distinction between design hypotheses and measured results |

## 05 / Illustrative interaction

**Customer:** My internet keeps dropping.
**Assistant:** Does it happen on all devices or only one?
**Customer:** All devices.
**Assistant:** I can check the service status and router connection for your signed-in account.
**Mock diagnostics:** No known area outage; router disconnected twice in the last hour; cause unknown.
**Assistant:** Your router lost its connection twice in the last hour. I can't determine the cause from those readings alone. Has the connection returned now?
**Customer:** No.
**Assistant:** I can help you contact support and share that diagnostic summary. Would you like me to do that?

This is a proposed target dialogue, not an actual conversation log. The example uses synthetic tool data. The assistant does not infer a cause from the disconnect count or promise resolution.

## 06 / Validation and next iteration

The evaluation package defines identical scenarios for baseline and revised instructions, observable pass/fail criteria, and a results template. Run both variants in separate fresh sessions using the same scripted user replies and tool fixtures.

**Status:** design specification and evaluation protocol documented; [behavior pilot](PILOT-01-THREE-TURN.md) and [knowledge-grounding pilot](PILOT-02-KNOWLEDGE-GROUNDING.md) recorded. Both used simulated fixtures. Controlled repeated model tests, voice recordings, usability research and production deployment have not yet been completed.

After testing, preserve raw transcripts, compare failures by category, revise only the affected instructions and rerun the same cases. A future usability study would measure comprehension, task completion, effort and perceived control with consent.

## 07 / Connection to previous research

This case applies the portfolio's previous findings on clarification, context verification and evidence discipline to a specific agentic support workflow. See [Product Discovery](../Project-04-reasoning-strategies/README.md), [Incomplete User Context](../Project-05-incomplete-context/README.md), and [AI Decision-Support Conversation](../Designing-an-AI-Decision-Support-Conversation.md).
