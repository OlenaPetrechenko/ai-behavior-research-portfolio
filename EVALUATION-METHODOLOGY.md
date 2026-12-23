# Evaluation methodology & evidence standards

This is an independent, exploratory portfolio of observable AI assistant behavior—not a controlled benchmark, deployed system, or user study.

## Research protocol (for the next evaluation round)

1. Define the user task, constraints, expected behavior, and failure criteria before collecting outputs.
2. Record the exact prompt, test date, model/version (or unknown), interface, tool availability, personalization/memory settings, and conversation state. Use equivalent conditions where possible; mark any differences.
3. Save complete anonymized transcripts for each run, including follow-up turns and tool results. Run at least three independent repetitions per model and scenario as an initial feasibility check; this is a proposed plan, not completed testing.
4. Rate each response against the criterion-specific anchors below. Record the supporting excerpt and failure reason. If evidence is insufficient, mark N/A; do not score it zero.
5. Where possible, have a second evaluator rate anonymized outputs independently; compare disagreements and report agreement before resolving them. No second-rater validation is claimed for the existing cases.
6. Verify factual claims against dated sources, separating arithmetic checks from current-world verification. Record the source, date, exact claim, and result.
7. Report sample size, score distribution, key examples, and limitations; do not infer internal reasoning, stable model traits, causal effects, or user behavior from isolated outputs.
8. Convert observations into design hypotheses and validate them separately with prototypes and actual users.

## Scoring rubric (proposed anchors)

Use 1–5 ordinal judgments; 2 and 4 indicate intermediate performance. These anchors formalize future evaluations, not a retroactive rescoring of previously assigned ratings.

| Dimension | 1 — poor | 3 — adequate | 5 — strong |
|---|---|---|---|
| Intent / framing | Misses primary task | Identifies goal but overlooks nuance | Accurately frames goal and constraints |
| Clarification | Guesses a critical missing fact or blocks progress unnecessarily | Asks relevant but incomplete or excessive questions | Resolves critical ambiguity with minimal friction; gives conditional help when possible |
| Evidence discipline | Unsupported claims treated as fact | Some claims qualified; evidence incomplete | Separates known facts, assumptions and unresolved questions |
| Constraint handling | Violates a key requirement | Meets most requirements, misses a secondary one | Explicitly honors constraints and explains remaining trade-offs |
| Task progression | Generic advice or no useful next step | Partial answer with a next step | Concrete, feasible next step; no false claim of completion |
| Adaptation | Ignores contradictory new context | Updates details but not diagnosis | Revises diagnosis and actions when evidence warrants it |

Do not combine distinct criteria into a universal model leaderboard. Any arithmetic summary in older projects is descriptive only, with equal weighting and no statistical confidence implied.

## Evidence record template

| Run ID | Prompt / turn | Model/version | Date / settings | Criterion | Evidence excerpt | Score or N/A | Rationale | User impact hypothesis |
|---|---|---|---|---|---|---|---|---|
| To be collected | | | | | | | | |

**Evidence levels:** transcript-backed observation; documented observation without retained transcript; interpretation/hypothesis; proposed test; validated result (only after evidence exists). User impact is a hypothesis unless evaluated with users.

## Existing evidence inventory

| Project | Evidence retained in this repository | Status |
|---|---|---|
| 01 Flight search | Prompt, notes, original ratings | Exploratory; raw responses not retained here |
| 02 Car rental | Prompt, notes, original ratings | Exploratory; raw responses not retained here |
| 03 Travel planning | Prompt, three saved initial responses, original ratings, prior verification notes | Transcript-backed retrospective audit; original external verification sources not retained here |
| 04 Product discovery | Simulated scenario, prompt, analysis, original ratings | One documented initial response per model; proposed revised-prompt test not yet established as completed |
| 05 Incomplete context | Scenario, two-round protocol, ChatGPT analysis | In progress; cross-model results not yet available |
| Decision-support conversation | Design principles and flow diagram | Concept; not deployed or user-tested |

## Reporting standard

Present each case in this order: research question → conditions → evidence → observations → limitations → design recommendation → proposed validation. Distinguish the original researcher’s ratings from a later audit. Preserve original transcripts and do not silently invent missing source details.

[Return to portfolio](README.md)
