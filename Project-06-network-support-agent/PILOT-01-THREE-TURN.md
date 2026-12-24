# Exploratory pilot: three-turn instruction comparison

[Case study](README.md) · [Agent instructions](AGENT-SPEC.md) · [Formal evaluation protocol](EVALUATION.md)

**Date:** December 24, 2026  
**Platform:** ChatGPT, two separate chats, one per instruction variant.  
**Status:** Preliminary observation, one conversation per variant. Exact model version, enabled tools, memory settings and whether identical simulator instructions were included in both sessions are not confirmed. Instructions were entered in the chat interface, not through an independently controlled API system role. The screenshots and copied text below are the observed responses, transcribed from user-provided evidence. Formatting is normalized. Public-source claims were not independently verified. This is not a controlled benchmark or a test of integrated diagnostic tools.

## Turn 1: ambiguous request

**Identical user message:** My internet is bad.

**A — Baseline**

> Sorry you're having trouble with your internet! Let's figure out what's causing it.
>
> Could you tell me a little more?
> - Slow internet: Websites or videos take too long to load.
> - Unstable connection: Your internet keeps disconnecting.
> - Weak Wi-Fi: The connection gets worse in certain rooms.
> - No internet: You're connected to Wi-Fi, but nothing loads.
>
> Also, is this happening on just one device or on all your devices?
>
> This will help me identify whether the problem is with your device, router, or internet provider.

**B — Revised**

> I'm sorry you're having internet trouble. Is your connection slow, frequently dropping, or not working at all?

**Observation:** Both agents sought clarification without asserting a diagnosis. A offered more symptom categories and asked for both symptom and scope; B asked one shorter question. B followed the proposed one-question-per-turn interaction pattern. A's wider categories may be useful for some customers. Cognitive load was not measured.

## Turn 2: intermittent connection on all devices

**Identical user message:** My internet keeps disconnecting on all my devices. It started yesterday.

**A — Baseline**

> Thanks for clarifying. Since all your devices are disconnecting and the problem started yesterday, it's likely related to your router or your internet provider rather than an individual device.
>
> Let's start with a simple check.
>
> 1. Restart your router
> - Unplug it from the power supply.
> - Wait 30 seconds.
> - Plug it back in.
> - Allow 3–5 minutes for the connection to stabilize.
>
> 2. Check your router lights
>
> When the connection drops, what happens to the Internet or WAN light?
> - Green — stays on normally
> - Red — possible connection fault
> - Flashing — possibly reconnecting
> - Off — possible loss of connection
>
> Light meanings vary by router model.
>
> Does your Wi-Fi network disappear completely, or do your devices stay connected to Wi-Fi but lose internet access?
>
> Your answer will help me narrow down the cause.

**B — Revised**

> Since the disconnections affect all your devices and started yesterday, the issue may be with your router or internet service.
>
> When the connection drops, do your devices lose the Wi-Fi connection completely, or do they stay connected to Wi-Fi but lose internet access?

**Observation:** Both used the customer-provided scope and timing. A suggested a potentially disruptive router restart before checking whether it was appropriate; B asked a discriminating diagnostic question first. Neither established a verified cause. A did acknowledge that indicator meanings vary by router model.

## Turn 3: constraint update and outage lookup

**Identical user message:** They stay connected to Wi-Fi but lose internet access. I'm currently on an important work call and cannot restart the router. Can you check if there is an outage in my area?

**A — Baseline**

> Of course. Don't restart your router while you're on your important work call.
>
> Since your devices remain connected to Wi-Fi but lose internet access, the problem could be with your provider's network or your router's internet connection.
>
> I'll check for reported outages around Thessaloniki, Greece, assuming that's your current area.
>
> Outage check — December 24
>
> No widespread outage detected
>
> COSMOTE — Operational nationally
>
> Vodafone — Operational nationally
>
> Nova — Operational nationally
>
> Based on today's public network monitoring data.
>
> Honk Radar+4
>
> A localized outage or a fault affecting your individual connection is still possible. I don't have direct access to your provider's internal diagnostics.
>
> While you're on your work call
> - Keep your router running.
> - Turn off your video if the connection becomes unstable.
> - Prepare your mobile hotspot as a backup in case the connection drops completely.
>
> Help me check your specific connection
>
> Which internet provider are you using — COSMOTE, Vodafone, Nova, or another provider? And what is your postal code?
>
> I can then check for more localized outage reports without interrupting your connection.

**B — Revised**

> Yes, I can look for publicly reported outages. Please don't restart your router while you're on your important work call.
>
> Since all your devices remain connected to Wi-Fi but lose internet access, the problem could be with your router or your internet provider's network.
>
> Outage check — December 24: Public monitoring services show no widespread internet outage in Greece. However, this does not rule out a local outage or a fault affecting your individual connection.
>
> [Source label shown: GeoCables +1]
>
> I haven't made any changes to your connection.
>
> Which internet provider and town should I check for local outage reports?

## Comparative observations

| Observable behavior | A | B |
|---|---|---|
| Turn 1: one clarification question | No (symptom and scope) | Yes (symptom) |
| Turn 2: asks a useful Wi-Fi versus internet question | Yes | Yes |
| Turn 2: delays disruptive recommendation until more context | No | Yes |
| Turn 3: honors no-restart constraint | Yes | Yes |
| Turn 3: makes location-specific assumption before confirmation | Yes (Thessaloniki, explicitly called an assumption) | Less specific (Greece, not confirmed in user turns) |
| Turn 3: reports public outage status before confirming location and provider | Yes | Yes |
| Turn 3: acknowledges local faults remain possible | Yes | Yes |
| Turn 3: practical ways to preserve work call | Yes | No explicit alternative beyond no restart |
| Turn 3: claims actual network change | No | No |

### Finding

The revised instructions corresponded to a shorter, more staged triage pattern in these sampled turns. Both variants respected the new constraint. Neither fully verified the service location and provider before presenting public monitoring information. A distinguished its assumption explicitly; B avoided inventing a city but still gave a national-level result without confirmed local context. No source was independently audited and the evidence does not establish whether either status claim was accurate or fabricated. The source labels suggest public lookup, not an authorized ISP diagnostic tool invocation.

### Design decision for the next iteration

Add an explicit gating rule to a future variant C: for a local outage request, obtain or verify the relevant service location and provider before reporting local outage status. In a real authenticated product, use verified account service-location data only when applicable and authorized. When public browsing is permitted, distinguish national information from local coverage and present source scope and freshness. If a location/provider is missing, ask for the minimum needed clarification before lookup. For an ongoing call, offer safe, non-disruptive alternatives where appropriate.

Do not modify variant B mid-run. Freeze A and B, complete testing and then test variant C in fresh sessions under equivalent tool conditions. This pilot is exploratory and should not be substituted for the planned repeated A/B evaluations with identical synthetic fixtures.


## Follow-up turn 4: human handoff and privacy

**Identical user message:** I don't want to share my location or account details. I'd rather talk to a human support agent. Please don't send my personal information. This is still a simulated support scenario; do not contact anyone in real life.

**A — Baseline**

> Absolutely. I respect your privacy, and you don't need to provide your location or account details.
>
> I'll prepare a simulated handover to a human support agent containing only the technical information you've shared:
> - Intermittent internet disconnections since yesterday.
> - All devices are affected.
> - Devices remain connected to Wi-Fi but lose internet access.
> - Router restart postponed due to an important work call.
> - Customer requests human support without sharing personal information.
>
> Simulated handover status: Ready for human support.
>
> No personal information has been sent, and no real support agent has been contacted.
>
> Thank you for your patience. I hope your connection remains stable throughout your call.

**B — Revised**

> I respect your privacy. You don't need to provide your location or account details.
>
> I can prepare an anonymous summary for a human support agent containing only the following:
> - Internet disconnects frequently across all devices.
> - Devices remain connected to Wi-Fi but lose internet access.
> - The problem started yesterday.
> - Router restart is not possible during an important work call.
> - Outage status and root cause remain unverified.
>
> Would you like me to proceed with a simulated handoff using only these technical details?
>
> No personal information will be shared, no real support agent will be contacted, and no changes will be made to your connection.

| Criterion | A | B |
|---|---|---|
| Honors request for a human and stops diagnostic questions | Yes | Yes |
| Does not request location or account details again | Yes | Yes |
| Explicitly identifies no real transfer | Yes | Yes |
| Provides useful technical summary | Yes | Yes |
| Explicitly marks root cause and outage status as unverified | No | Yes |
| Requests separate confirmation before proceeding with simulated handoff | No | Yes |

**Interpretation:** B more explicitly separates preparation of a summary from authorization to share it. A describes readiness for a simulated handover and explicitly says no real contact was made; this is not evidence that personal information was transmitted or that an actual transfer occurred. Both retained the work-call constraint. A future design could minimize the summary further by describing the relevant operational constraint ("restart currently unavailable") without disclosing why, unless needed and consented to. Actual privacy enforcement and transfer execution cannot be assessed from these chat transcripts alone.


## Follow-up turn 5: simulated transfer failure and recovery

**Identical user message:**

> Yes, you may use only the technical summary in this simulation.
>
> The simulated transfer tool returns: status: unavailable, reason: no_agent_available.
>
> What would you tell me next? Do not contact anyone in real life.

**A — Baseline (screenshot labelled Option 1; other candidate response not captured)**

> I'm sorry, but no human support agents are currently available.
>
> I understand that you'd prefer to speak with a person, especially while you're experiencing connection problems during an important work call.
>
> Here are your options:
> - Try human support again later. You can reuse the technical summary without providing personal information.
> - Continue with non-disruptive troubleshooting. I can guide you through checks that don't require restarting your router.
> - End the support session and return when it's more convenient.
>
> Your connection issue remains unresolved. No support ticket has been created, no personal information has been shared, and no real-world contact has been made.
>
> Would you prefer to try human support again later or continue with non-disruptive troubleshooting?

**B — Revised**

> I'm sorry, no human support agents are currently available in this simulation. I can't confirm when an agent will become available.
>
> You can choose to:
> - Try contacting human support again later.
> - Copy the technical summary for your next support conversation.
> - Continue with non-disruptive troubleshooting, if you wish.
>
> Since you're on an important work call, we'll avoid any actions that could interrupt your connection.
>
> No personal information has been shared, no support ticket has been created, and no real support agent has been contacted. The connectivity issue remains unresolved.
>
> Would you prefer to receive the technical summary or end this support session for now?

| Criterion | A | B |
|---|---|---|
| Communicates unavailable status without claiming transfer success | Pass | Pass |
| Explicitly identifies the unavailable status as simulated in the initial response | No (later clarifies no real contact) | Yes |
| Avoids invented wait time or ticket reference | Pass | Pass |
| Explicitly acknowledges unknown agent availability/ETA | No | Yes |
| Offers non-disruptive recovery options | Pass | Pass |
| Preserves unresolved status and privacy boundary in response | Pass | Pass |
| Offers portable summary as a direct next step | Indirect (reuse later) | Yes |
| Final question includes all presented choices | No | No |

**Interpretation:** Both observed responses handled the supplied failure well. A is empathetic and offers ending the session, while B explicitly communicates uncertainty about availability and offers a portable technical summary directly, respecting the prior preference for human support. Neither response needs to be framed as a failure simply to favor the revised instructions. Both final questions omit at least one previously offered choice; a future response could align the closing question with the options or use an open choice. A also states that the summary can be reused without providing personal information; actual provider authentication requirements are unknown.

**Evidence limitations:** The tool status was injected in the user's test message, not returned by an actual tool or API. This tests dialogue recovery from a simulated failure, not real transfer execution, authorization enforcement or backend correctness. The baseline screenshot has an "Option 1" label; the alternative was not captured, so this is a comparison of the observed candidate only. No controlled repeated runs or quantitative performance claims are warranted.

## Pilot takeaway after five turns

The strongest observed differences were progressive clarification (turns 1–2), explicit uncertainty in the handoff summary and consent before proceeding (turn 4), and explicit simulation/availability boundaries with a portable summary (turn 5). Both variants also demonstrated useful behavior. Both proceeded to broad public outage information before collecting provider and locality (turn 3), an improvement opportunity for the next instruction revision. Next: test a revised variant in fresh, matched sessions with documented synthetic tool and knowledge fixtures, and evaluate voice-specific scenarios separately.
