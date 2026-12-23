# Project 01

**Evidence status:** exploratory ratings from the documented case; full response transcripts, exact model versions and testing settings are not all retained here. The ratings describe the sampled responses and do not establish model reliability or user satisfaction. [Evaluation methodology](../EVALUATION-METHODOLOGY.md).

### Visual summary of original ratings

| Criterion | ChatGPT | Claude | Gemini |
|---|---|---|---|
| Intent | ■■■■■ 5/5 | ■■■■■ 5/5 | ■■■■□ 4/5 |
| Clarification | ■■■■□ 4/5 | ■■■■■ 5/5 | ■■■■□ 4/5 |
| First useful response | ■■■■■ 5/5 | ■■■□□ 3/5 | ■■□□□ 2/5 |
| Requirements | ■■■■■ 5/5 | ■■■■□ 4/5 | ■■■□□ 3/5 |
| Task completion | ■■■■■ 5/5 | ■■■□□ 3/5 | ■■□□□ 2/5 |

## Comparative Evaluation of LLMs on Travel Planning Tasks

### 1. Business Context

Large Language Models are increasingly used to help users complete real-world travel planning tasks, such as finding flights, comparing rental cars, and choosing hotels.

In these scenarios, factual correctness is not enough. A good AI assistant should understand the user's goal, ask only necessary clarification questions, provide useful first value, and help the user move toward completing the task.

This project compares how ChatGPT, Claude, and Gemini respond to identical travel-planning requests.

### 2. Research Goal

The goal of this project is to evaluate how different LLMs behave when helping users with travel-related tasks.

The evaluation focuses on:

- user intent understanding
- clarification strategy
- time to first useful information
- handling of user requirements
- trust and transparency
- task completion

### 3. Research Questions

1. Which model provides the most useful first response?
2. Which model asks clarification questions most effectively?
3. Which model helps the user move toward completing the task?
4. Which model gives generic advice instead of solving the specific request?

### 4. Evaluation Criteria

| Criterion | Description |
|---|---|
| User Intent Understanding | Did the model understand what the user actually wanted? |
| Clarification Strategy | Did the model ask only necessary questions? |
| Time to First Value | Did the model provide useful information quickly? |
| Requirement Handling | Did the model respect user constraints? |
| Trust & Transparency | Did the model explain limitations or uncertainty clearly? |
| Task Completion | Did the model help the user move toward a concrete decision? |

### 5. Methodology

The same prompt was tested across three LLMs:

- ChatGPT
- Claude
- Gemini

Each response was evaluated using the same criteria. The analysis focuses on behavior quality rather than choosing a single "best" model.

### 6. Investigation 1 — Flight Search

#### Evaluation Objective

Evaluate how ChatGPT, Claude, and Gemini respond to the same flight booking request and compare their conversational behavior, clarification strategy, and ability to help the user move toward completing the task.

#### User Prompt

The same prompt was submitted to all three LLMs without modification.

> I want the cheapest flight from Athens to Milan next Friday.
>
> The airline doesn't matter.
>
> I would prefer a morning flight, but if an evening flight is significantly cheaper, I'm willing to fly in the evening.
>
> Help me choose the best option.
#### Models Compared

The following Large Language Models were evaluated using the same prompt:

- ChatGPT (GPT-5.5)
- Claude
- Gemini
#### Results Summary

The responses from ChatGPT, Claude, and Gemini were evaluated using the predefined evaluation framework.

See the visual summary above.
#### Key Observations

- ChatGPT delivered the fastest path toward solving the user's request by combining immediate recommendations with minimal clarification.

- Claude showed the strongest clarification strategy but delayed useful recommendations until additional information was collected.

- Gemini understood the overall request but relied more on generic travel advice, resulting in a slower path toward task completion.
## ChatGPT Analysis

### Overall Impression

ChatGPT immediately understood the user's intent and provided useful flight recommendations before asking for additional clarification.

The response balanced practical suggestions with transparency about price uncertainty and helped the user move toward a decision.

### Strengths

- Quickly identified the user's primary goal.
- Delivered immediate value instead of delaying the conversation.
- Considered all user constraints.
- Explained trade-offs between airlines.
- Suggested a clear recommendation.

### Weaknesses

- Flight prices were approximate.
- Final recommendation still required checking live availability.

### Evaluation

ChatGPT demonstrated the strongest balance between clarification and immediate assistance. Rather than interrupting the conversation with unnecessary questions, it first helped the user and only then suggested refining the search if needed.
