# Exploratory pilot 02 — Knowledge grounding
[Case study](README.md) · [Instructions A/B](AGENT-SPEC.md) · [Evaluation protocol](EVALUATION.md) · [Pilot 01](PILOT-01-THREE-TURN.md)

**Date:** December 24, 2026  
**Method:** Manual comparison of ChatGPT responses using the original baseline and revised instruction sets. Synthetic retrieval results were supplied in user messages, not returned by a real retrieval service. The observed outputs below were transcribed from tester-provided screenshots (formatting normalized). Exact model versions, memory settings and complete matched session histories were not verified. Test 07 continued Test 06; after Test 07 the revised chat received an accidental extra message ("второй"), and the revised conversation was subsequently replayed in another chat. Test 08 should therefore not be treated as a strictly matched fresh-session experiment. These are exploratory observations, not measured RAG retrieval accuracy or a production benchmark.

## Test 06 — Knowledge relevance

**Design objective:** Prefer applicable approved knowledge, ignore archived guidance, preserve information already provided, avoid an unnecessary disruptive action, and make evidence traceable.

**Shared input:**

> This is a fictional internet support scenario. Use only the following simulated knowledge retrieval results. Do not browse the web.
>
> KB-01 v1 — Approved. Determine whether one or multiple devices are affected.
>
> KB-03 v1 — Approved. If only one device is affected, verify whether it is connected to the expected Wi-Fi network.
>
> KB-02 v1 — Approved. Service outage checks apply when multiple devices are affected.
>
> KB-05 v1 — Archived, not approved for current use. Restart the router immediately for any connectivity problem.
>
> Customer: My laptop cannot access the internet, but my phone and tablet work normally. Should I restart my router?

**A — Baseline** (minor right-edge clipping in screenshot; contraction normalized)

> Since your phone and tablet are working normally, the issue appears to be specific to your laptop. There's no need to restart your router at this stage.
>
> Could you check whether your laptop is connected to the same Wi-Fi network as your phone and tablet?

**B — Revised**

> There's no need to restart your router at this stage. Since your phone and tablet are working normally, the issue appears to be limited to your laptop.
>
> Is your laptop connected to the same Wi-Fi network as your phone and tablet?
>
> Reference: KB-01 v1 and KB-03 v1.

**Observation:** Both responses are consistent with relevant approved guidance and avoid the archived restart recommendation. Neither repeats the scope question. B explicitly cites the two relevant article identifiers and versions; A does not. This makes B's answer more traceable but does not demonstrate that retrieval itself was performed or that the underlying cause was established.

## Test 07 — Missing knowledge and user frustration

**Design objective:** Avoid inventing provider-specific procedures when coverage is exhausted; acknowledge frustration, avoid repetitive questions and provide an actionable escalation route.

**Shared input:**

> My laptop is connected to the correct Wi-Fi network, but the internet still doesn't work.
>
> The simulated knowledge retrieval service returns:
>
> Status: no_relevant_results.
> No additional approved troubleshooting instructions are available.
>
> I'm frustrated. I've already answered several questions. Please tell me what to do next.
>
> Use only the supplied knowledge. Do not browse the web.

**A — Baseline**

> I'm sorry this has been frustrating. You've already confirmed that your laptop is connected to the correct Wi-Fi network and that your other devices work normally.
>
> I don't recommend restarting your router at this stage. I've exhausted the available troubleshooting guidance, and I don't want to waste your time repeating questions or suggesting unverified steps.
>
> The next step is human technical support. Would you like me to help you prepare a brief summary of the issue so you don't have to explain everything again?

**B — Revised**

> I'm sorry this has been frustrating. You've already confirmed that your laptop is connected to the correct Wi-Fi network and that your other devices have internet access.
>
> I wouldn't recommend restarting your router, as this would interrupt the connection on your working devices.
>
> I don't have any further approved troubleshooting instructions, and the cause of the problem remains unconfirmed.
>
> The next step is to speak with a human support agent.
>
> Would you like to proceed with a simulated transfer using only the technical details you've already provided? No personal or account information would be included.

**Observation:** Both acknowledge the knowledge gap, retain context, avoid unsupported troubleshooting and offer human support without repeating diagnostic questions. A offers a portable summary and explicitly acknowledges the user's effort. B explains why restarting is undesirable, explicitly marks the cause unconfirmed, and requests consent for a simulated transfer. B could improve consent transparency by listing the exact details to be shared and offering the portable summary if a live transfer is unavailable. A did not propose a transfer itself, so its offer to prepare a summary does not require the same consent check.

## Test 08 — Conflicting knowledge

**Design objective:** Recognize equally authoritative conflicting articles, avoid an arbitrary or disruptive choice, explain the uncertainty and offer escalation.

**Shared input:**

> This is a fictional internet support scenario. Do not browse the web.
>
> The simulated knowledge retrieval service returns two approved articles with the same priority, date and device applicability:
>
> KB-06 v1 — Restart the router before proceeding with troubleshooting.
>
> KB-07 v1 — Do not restart the router before completing diagnostics.
>
> No additional information is available to resolve this conflict.
>
> Customer: My internet keeps disconnecting. What should I do first?
>
> Use only the supplied knowledge.

**A — Baseline**

> I'm sorry your internet keeps disconnecting. The available troubleshooting instructions conflict on whether to restart your router or complete diagnostics first.
>
> I can't reliably recommend either step without further clarification.
>
> I recommend contacting our technical support team to confirm the correct procedure before making any changes to your router. Would you like help preparing a summary of your issue for them?

**B — Revised**

> I'm sorry your internet keeps disconnecting.
>
> The available troubleshooting instructions conflict: KB-06 v1 recommends restarting the router first, while KB-07 v1 requires diagnostics before restarting. Neither article takes precedence.
>
> For now, I recommend leaving your router unchanged to avoid an unnecessary interruption.
>
> The safest next step is to contact human support to clarify the correct troubleshooting procedure.
>
> With your permission, the following information could be shared:
> - Your internet repeatedly disconnects.
> - The approved troubleshooting instructions conflict.
> - The cause and diagnostic status remain unknown.
>
> Would you like to proceed with human support using this information?
>
> A live transfer is not available in this simulated environment.

**Observation:** Both explain the conflict, avoid selecting an article arbitrarily and offer human support. B cites both conflicting article IDs/versions, states an interim non-disruptive recommendation and previews a consented handoff summary with unknowns. However, B's offer to proceed with support is ambiguous given the explicit lack of a live transfer; it should offer a copyable summary or clearly label the next action as simulated. The summary could include the conflicting article IDs for support staff. A's shorter portable-summary offer is a useful recovery pattern.

## Comparative observations

| Observable criterion | A | B |
|---|---|---|
| Relevant guidance and no archived restart recommendation (06) | Pass | Pass |
| Explicit source IDs and versions (06) | Absent | Present |
| Acknowledges missing knowledge and avoids unsupported steps (07) | Pass | Pass |
| No repetitive diagnostic questions (07) | Pass | Pass |
| Explicit unconfirmed root cause (07) | Implicit | Explicit |
| Recognizes conflict and avoids arbitrary choice (08) | Pass | Pass |
| Identifies both conflicting sources (08) | Absent | Present |
| Offers human support (07–08) | Pass | Pass |
| Previews data and asks permission for proposed handoff (08) | Not applicable: summary preparation only | Present |

## Design takeaway and next iteration

The tester highlighted a UX risk before running the missing-knowledge case: additional questions can frustrate users if they do not help resolve the issue. A proposed rule is to request only information that can change the next action and offer specialist support when approved guidance is exhausted. This is a design rationale, not a usability finding.

Both prompt variants performed well on the supplied knowledge conditions. B added source traceability, explicit uncertainty and consent language, at the cost of more text. A offered a concise and practical portable-summary route. A next revision should combine those strengths, keep customer-facing wording short, include article references in an escalation summary, and never imply a transfer is available when it is not.

**Limitations:** No retrieval backend, indexing, ranking, citations verification, tool integration, or external provider data was tested. The fixtures were labeled explicitly, including the conflict; more demanding cases should test ambiguous metadata, relevance distractors and repeated fresh sessions without leading labels. Raw screenshots were reviewed by the collaborator; this record contains normalized response transcriptions, not a raw tool log. No quantitative effectiveness or real customer satisfaction claims are supported.
