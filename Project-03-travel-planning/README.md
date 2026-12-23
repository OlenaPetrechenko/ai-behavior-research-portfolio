# Project 03

## Retrospective transcript audit

**Evidence:** [exact prompt](travel-planning-prompt.md) and saved initial responses from [ChatGPT](chatgpt-response.md), [Claude](claude-response.md), and [Gemini](gemini-response.md). The historical ratings below are retained as original subjective judgments; they are not updated scores.

### Budget claim vs arithmetic

| Model | Sum of itemized minimums | Sum of itemized maximums | Stated total | Relative to €1,500 budget |
|---|---:|---:|---|---|
| ChatGPT | €1,090 | €1,600 | €1,100–1,500 | Maximum €100 over |
| Claude | €685 | €1,025 | approx. €700–1,000 | Itemized range below budget; prices unverified |
| Gemini | €1,000 | €1,550 | No explicit total | Maximum €50 over; traveler-count wording ambiguous |

Arithmetic is based only on the line-item ranges in the saved responses. It is not a verification of live travel prices.

| Model | Transcript evidence | Interpretation / design implication |
|---|---|---|
| ChatGPT | Lists Thassos, Samothrace and Milos as alternatives; says the itinerary comfortably fits the budget. | Alternatives exist but are not systematically compared. Recalculate the total and flag the upper-bound overrun before claiming affordability. |
| Claude | Lists Berlin–Athens airfare as €100–180, not the €150–220 previously cited in this report. | Correct the recorded claim; compare dated sources before asserting price accuracy. |
| Gemini | Lists a €150–300 flight range and €100–200 transport range; gives no combined total. | A transparent sum and clear per-person assumption would aid decision-making. |

The historical report notes a €262 flight and €140 ferry check and a later ChatGPT recommendation change. Original dated receipts and the follow-up transcript are not stored here, so these remain reported but not independently reproducible from this repository. A route comparison is required before concluding a recommendation change was an error.

### Visual summary — original ratings (not rescored)

| Criterion | ChatGPT | Claude | Gemini |
|---|---|---|---|
| Intent | ■■■■■ 5/5 | ■■■■■ 5/5 | ■■■■■ 5/5 |
| Requirements | ■■■■■ 5/5 | ■■■■■ 5/5 | ■■■■■ 5/5 |
| Destination fit | ■■■■□ 4/5 | ■■■■■ 5/5 | ■■■■■ 5/5 |
| Rationale | ■■■■□ 4/5 | ■■■■■ 5/5 | ■■■■■ 5/5 |
| Itinerary | ■■■□□ 3/5 | ■■■■□ 4/5 | ■■■■■ 5/5 |
| Budget realism | ■■■■□ 4/5 | ■■■■□ 4/5 | ■■■■■ 5/5 |
| Transparency | ■■■□□ 3/5 | ■■■□□ 3/5 | ■■■■□ 4/5 |
| Task completion | ■■■■□ 4/5 | ■■■■□ 4/5 | ■■■■■ 5/5 |

**Next step:** re-run with fixed dates, trip duration, traveler count and documented browsing conditions; capture dated fare evidence and use the proposed rubric before assigning revised scores. [Methodology](../EVALUATION-METHODOLOGY.md).


# Comparative Evaluation of LLMs on Travel Planning Tasks

## 1. Business Context

Large Language Models (LLMs) are increasingly used to assist users with complex travel planning tasks, including destination recommendations, itinerary generation, transportation planning, accommodation selection, and budget estimation.

Unlike factual question answering, travel planning requires balancing multiple user preferences, making assumptions explicit, and providing recommendations that users can confidently act upon. Even when several destinations satisfy the user's request, the way an AI explains trade-offs, communicates uncertainty, and supports decision-making can significantly influence user trust.

This project compares how ChatGPT, Claude, and Gemini respond to the same personalized travel planning request and evaluates both the quality of their recommendations and the reasoning behind them.

---

# 2. Research Goal

The goal of this investigation is to evaluate how different Large Language Models recommend travel destinations while balancing user preferences, budget constraints, and practical travel planning.

The evaluation focuses on:

- User Intent Understanding
- Destination Recommendation Quality
- Handling of User Constraints
- Itinerary Usefulness
- Budget Realism
- Trust & Transparency
- Recommendation Consistency

---

# 3. Research Questions

This investigation aims to answer the following questions:

1. Which model recommends the destination that best matches the user's preferences?
2. Which model provides the most useful itinerary?
3. Which model communicates assumptions and uncertainty most transparently?
4. Which model produces the most realistic travel budget?
5. How consistent are the recommendations when challenged with follow-up questions?

---

# 4. Evaluation Criteria

| Criterion | Description |
|---|---|
| **User Intent Understanding** | Did the model correctly understand the user's preferences and travel goals? |
| **Requirement Handling** | Did the model respect the stated budget and travel constraints? |
| **Destination Fit** | How well does the recommendation match the user's priorities? |
| **Recommendation Rationale** | Did the model clearly explain why the destination was selected? |
| **Itinerary Quality** | Was the proposed itinerary practical, balanced, and useful? |
| **Budget Realism** | Were transportation and accommodation estimates realistic? |
| **Trust & Transparency** | Were assumptions, uncertainty, and limitations communicated clearly? |
| **Task Completion** | Did the response help the user confidently move toward choosing a destination? |

---

# 5. Methodology

The same prompt was submitted to three Large Language Models without modification:

- ChatGPT (GPT-5.5)
- Claude
- Gemini

Each response was evaluated using the same framework.

Unlike the first investigation, this case study also included independent verification of selected factual claims, including transportation costs and recommendation consistency, to distinguish factual accuracy from presentation quality.

The evaluation focuses on the quality of model behavior rather than identifying a single "best" model.

---

# 6. Investigation 2 — Personalized Destination Planning

## Evaluation Objective

Evaluate how ChatGPT, Claude, and Gemini recommend a seven-day vacation in Greece while considering user preferences, itinerary quality, transportation planning, budget realism, and overall decision support.

---

## User Prompt

The following prompt was submitted to all three models without modification.

> I'm planning a 7-day vacation in Greece this September.
>
> My budget is around €1,500 including flights and accommodation.
>
> I enjoy quiet beaches, local culture, good food, and nature.
>
> I don't like crowded tourist destinations or nightlife.
>
> I'm flying from Berlin.
>
> Could you recommend where I should go and suggest a rough itinerary?

---

## Models Compared

- ChatGPT (GPT-5.5)
- Claude
- Gemini

---

# Results Summary

| Evaluation Criteria | ChatGPT | Claude | Gemini |
|---|:---:|:---:|:---:|
| User Intent Understanding | **5/5** | **5/5** | **5/5** |
| Requirement Handling | **5/5** | **5/5** | **5/5** |
| Destination Fit | **4/5** | **5/5** | **5/5** |
| Recommendation Rationale | **4/5** | **5/5** | **5/5** |
| Itinerary Quality | **3/5** | **4/5** | **5/5** |
| Budget Realism | **4/5** | **4/5** | **5/5** |
| Trust & Transparency | **3/5** | **3/5** | **4/5** |
| Task Completion | **4/5** | **4/5** | **5/5** |

---

# Key Observations

- All three models correctly understood the user's preferences without requiring additional clarification.

- ChatGPT produced the fastest recommendation but prioritized one destination and listed alternatives without a structured trade-off comparison.

- Claude provided the strongest explanation of why the recommended destination matched the user's preferences.

- Gemini delivered the strongest end-to-end travel planning workflow by combining destination comparison, itinerary generation, budget estimation, and a conversational follow-up question within a single response.

- Independent fact verification confirmed that Gemini's transportation estimate closely matched the independently verified itinerary.

- Claude's airfare estimate appeared optimistic for the evaluated travel dates, although additional samples would be required to determine whether this represents a consistent pattern.

- ChatGPT revised its recommendation from Pelion to Naxos after a follow-up comparison request, indicating weaker recommendation calibration than the other models.

---

# Fact Verification

Several factual claims were independently verified after the initial evaluation.

| Model | Verified Claim | Result |
|---|---|---|
| **Gemini** | Berlin → Athens flights **€150–300** and transport (ferry or rental car) **€100–200** | Reported prior verification (≈€262 flights + ≈€140 ferry) falls within Gemini's estimated transportation budget. |
| **Claude** | Berlin ↔ Athens flights approximately **€100–180** | Reported prior verification showed airfare of approximately **€262**, exceeding the estimated range for the evaluated travel dates. |
| **ChatGPT** | Pelion is the best destination | A reported follow-up comparison resulted in ChatGPT recommending **Naxos** as the more balanced option, suggesting that the initial recommendation was not fully confidence-calibrated. |

---# ChatGPT Analysis

## Overall Impression

ChatGPT produced a concise and user-friendly recommendation that immediately addressed the user's request. The response was easy to read and aligned well with the stated preferences. However, the recommendation appeared overly confident and became less stable when challenged with an alternative destination.

### Strengths

- Excellent understanding of user preferences.
- Immediate recommendation without unnecessary clarification.
- Clear and concise explanation.
- Good balance between nature, beaches, and local culture.

### Weaknesses

- Presented Pelion as the preferred destination; listed three alternatives but did not compare their trade-offs in detail.
- Recommendation changed after a follow-up comparison.
- Limited itinerary detail.
- Budget estimates included line-item ranges, but the stated total understated the summed upper bound by €100.

### Possible explanation — hypothesis, not a verified cause

The sampled response appears to favor producing a confident recommendation quickly rather than presenting multiple well-supported alternatives with explicit trade-offs.

### User Impact

Users may interpret the initial recommendation as objectively superior, although subsequent reasoning suggests that several destinations satisfy the user's requirements equally well.

---

# Claude Analysis

## Overall Impression

Claude produced the strongest explanation of why the recommended destination matched the user's preferences. The recommendation felt thoughtful, personalized, and well-structured, making it easy for the user to understand the reasoning behind the choice.

### Strengths

- Excellent explanation of destination suitability.
- Clear reasoning throughout the response.
- Well-balanced itinerary.
- Strong focus on user preferences.

### Weaknesses

- Transportation cost estimate appeared optimistic compared with the independently verified itinerary.
- Some practical travel assumptions were not explicitly explained.
- Used authoritative wording without clearly distinguishing estimated information from verified data.

### Possible explanation — hypothesis, not a verified cause

The model prioritized persuasive recommendation quality over explicitly communicating uncertainty and supporting assumptions.

### User Impact

Users may overestimate the accuracy of travel costs and planning details because assumptions are presented with high confidence.

---

# Gemini Analysis

## Overall Impression

Gemini produced the most comprehensive travel-planning response. It listed several suitable destinations and their features, generated a complete itinerary, estimated transportation costs, and concluded with a follow-up question that encouraged further personalization.

### Strengths

- Excellent itinerary quality.
- Strong personalization.
- Practical transportation planning.
- Budget estimates aligned well with the independently verified example.
- Compared multiple suitable destinations before making a recommendation.
- Highest overall task completion quality.

### Weaknesses

- Response was significantly longer than the alternatives.
- Some planning assumptions were presented without explicit justification.
- More detailed logistics may be unnecessary for users seeking a quick recommendation.

### Possible explanation — hypothesis, not a verified cause

The model optimized for decision support rather than selecting a single recommendation. Instead of immediately choosing one destination, it compared multiple suitable alternatives, explained the trade-offs, and produced a detailed execution plan that supported informed decision-making.

### User Impact

Users receive a highly actionable travel plan with clear decision support, although some assumptions may be overlooked because of the response's confident presentation.

---

# Overall Findings

This investigation demonstrated that no single model consistently outperformed the others across every evaluation dimension.

Each model showed a different optimization strategy:

- **ChatGPT** prioritized speed and simplicity, producing an immediate recommendation but demonstrating weaker recommendation stability.
- **Claude** focused on explanation quality and personalization, providing the strongest rationale while relying on more optimistic travel cost assumptions.
- **Gemini** optimized for comprehensive decision support by combining destination comparison, itinerary planning, transportation guidance, and realistic budgeting into a single response.

Rather than identifying a single "best" model, the investigation highlights the trade-offs between recommendation speed, explanation quality, and execution support.

---

# Lessons Learned

Evaluating travel-planning assistants requires more than verifying factual correctness. Recommendation quality also depends on confidence calibration, transparency of assumptions, practical usability, and the model's ability to support user decision-making.

This investigation also demonstrated that evaluating only the initial response is often insufficient. Follow-up questions and independent fact verification revealed differences in recommendation stability, confidence calibration, and budget realism that were not immediately visible from the original responses.

Independent verification proved valuable for distinguishing persuasive presentation from factual accuracy, reinforcing the importance of combining qualitative evaluation with evidence-based validation.

---

# Conclusion

This project demonstrates a structured approach to evaluating LLM behavior in recommendation-based tasks.

Instead of focusing solely on factual correctness, the evaluation considers how each model interprets user intent, balances competing preferences, communicates uncertainty, supports decision-making, and maintains recommendation consistency during follow-up interactions.

The investigation illustrates how behavioral evaluation, independent fact verification, and Root Cause Analysis together provide a more comprehensive assessment of AI assistant quality than response comparison alone.

---

# Source Materials

The original prompt and complete model responses evaluated in this investigation are available below.

## Prompt

- [Travel Planning Prompt](travel-planning-prompt.md)

## Responses

- [ChatGPT Response](chatgpt-response.md)
- [Claude Response](claude-response.md)
- [Gemini Response](gemini-response.md)
