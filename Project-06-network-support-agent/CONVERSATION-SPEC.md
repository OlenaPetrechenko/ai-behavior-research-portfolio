# Conversation specification
[Back to case study](README.md)

Design reference for a fictional ISP support agent. Intent labels and entities are proposed NLU annotations, not trained classifier outputs.

## 1. Intent taxonomy

| Intent | Example utterances | Required information / routing rule |
|---|---|---|
| NO_CONNECTION | "Nothing loads"; "I'm offline" | Symptom, scope, connection state; check outage and router status if authorized |
| SLOW_CONNECTION | "Internet is very slow"; "Videos keep buffering" | Scope, connection type if relevant, onset; retrieve applicable guidance |
| INTERMITTENT_CONNECTION | "Wi-Fi cuts out"; "Internet keeps dropping" | Scope and recurrence; check verified diagnostic history |
| DEVICE_CONNECTIVITY | "Only my laptop won't connect" | Device type, other devices working, connection type |
| OUTAGE_CHECK | "Is there an outage in my area?" | Service location from verified account or authorized lookup; no guessing |
| SERVICE_STATUS | "Is my router online?" | Authenticated account and applicable device |
| RECOMMENDATION_CLARIFY | "What does this error mean?" | Error code or latest diagnostic observation; knowledge lookup |
| HUMAN_HANDOFF | "Talk to a person"; "I want an operator" | Route directly to handoff regardless of previous intent |
| UNSUPPORTED_REQUEST | "Change my bill"; "Reset all settings remotely" | Explain scope; offer appropriate human support |
| UNKNOWN | "It's broken" | Ask one open clarification; if still unclear offer options or handoff |

Multiple symptoms may coexist. Keep the primary intent and secondary symptoms separate. Do not equate Wi-Fi with provider internet service without checking scope.

### Disambiguation and fallback

- "Wi-Fi is bad" may mean slow speed, intermittent loss or total loss. Ask: "Is it slow, does it disconnect, or can you not connect at all?"
- "It happens everywhere" may refer to rooms or devices. Clarify only if the distinction affects diagnosis.
- If the user changes intent, retain relevant verified facts and discard incompatible assumptions.
- If two attempts fail to clarify an essential value, offer selectable options or human support instead of repeating the same prompt.
- If the user asks for an agent, stop troubleshooting and offer handoff.

## 2. Entities and slots (proposed)

| Entity / slot | Allowed values / source | Collection and validation |
|---|---|---|
| symptom_type | none / slow / intermittent / device_only / unknown | User report; clarify ambiguous labels |
| scope | all_devices / one_device / unknown | Ask only when not known |
| connection_type | Wi-Fi / Ethernet / unknown | User report; optional unless relevant |
| device_type | phone / computer / router / other / unknown | Optional; required for device-specific guidance |
| onset | relative or timestamp | Preserve original wording if exact time unknown |
| current_connection | connected / disconnected / intermittent / unknown | User report; recheck after guidance |
| session_auth | verified / unverified / expired | Authentication service, never self-asserted |
| service_ref | opaque authorized account reference | From trusted session; never expose or guess |
| router_ref | opaque authorized device reference | From selected account; verify ownership |
| diagnostic_timestamp | timestamp | Tool response; fresh enough for policy |
| outage_state | confirmed / no_known_outage / unknown | Trusted tool only; no known outage is not proof of no fault |
| error_code | provider-defined code | Tool or user report; distinguish sources |
| handoff_consent | yes / no / unknown | Explicit user authorization for case creation |
| channel | chat / voice | Session metadata |

Slots track provenance (user, trusted session, tool, retrieved knowledge), value and timestamp where available. Unknown slots remain unknown. A correction supersedes the earlier value; diagnostic data must be rechecked if the account or device changes.

## 3. Dialogue states

| State | Entry | Next action |
|---|---|---|
| DISCOVER | New request or changed intent | Identify symptom; honor handoff request |
| CLARIFY | Essential slot missing | Ask one discriminating question |
| VERIFY_ACCESS | Tool requires verified session | Request approved authentication flow, not credentials |
| DIAGNOSE | Sufficient context and authorization | Invoke read-only tool; never claim result before receipt |
| EXPLAIN | Tool or knowledge result received | Distinguish observation, hypothesis and unknowns |
| GUIDE | Verified low-risk guidance available | Provide one step; check whether it helped |
| RECOVER | Missing result, ambiguity or failure | Explain limitation and offer retry or human assistance |
| HANDOFF | Human requested or escalation criteria met | Confirm whether to share a support summary / create case |
| CLOSE | User confirms resolution or chooses to stop | Summarize actual outcome; don't claim success otherwise |

## 4. Voice experience

| Situation | Example design |
|---|---|
| Opening | "Tell me what's happening with your internet." |
| One question per turn | "Does this happen on all devices, or only one?" |
| Silence | First no-input: "Are you still there?" Second: "We can try again, or I can connect you with support." |
| Low recognition confidence | "I didn't catch that. Did you say it keeps disconnecting, or it's slow?" |
| Barge-in | Stop the current TTS output on interruption. Process the new utterance; retain confirmed facts. |
| Critical confirmation | "Would you like me to send the support team a summary of these checks?" |
| Numbers / technical terms | Speak measurements only when necessary; explain them in plain language. Avoid long tables in voice. |
| Handoff | "I'll try to connect you with an agent. If the connection fails, I'll offer another support option." |
| Transfer failure | "I couldn't connect you just now. Would you like to try again or create a case?" |

Speech recognition confidence, silence timeouts, and interruption events must come from the voice platform. Suggested retry policy is a design proposal; tune thresholds with real recordings and accessibility testing. Offer equivalent text or human support where available.

## 5. Sample voice conversation (illustrative, not recorded)

**Customer:** My internet is broken.
**Agent:** Is it slow, dropping out, or not connecting at all?
**Customer:** [No input]
**Agent:** Are you still there?
**Customer:** Dropping out.
**Agent:** Does that happen on every device or only one?
**Customer:** Every device. Actually, can I talk to someone?
**Agent:** Of course. Would you like me to pass the details you've shared to support?
**Customer:** Yes.
**Agent:** I'll try to connect you now.

The final line does not claim that a transfer succeeded. Only the telephony tool response can establish that status.
