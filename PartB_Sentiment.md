# Part B — Sentiment Analysis Prompt Evaluation

## Prompt Version 1 (V1)
You are an AI system that analyzes customer support emails.

Task: Identify the sentiment expressed by the sender.

Return a JSON with the keys:
- sentiment: "positive", "negative", or "neutral"
- confidence: a number from 0 to 100
- reasoning: short explanation of why you chose the sentiment

Important rules:
- Base sentiment only on the customer's emotions, not the technical issue.
- If sentiment is unclear, choose "neutral".
- Reasoning is only for debugging and not shown to end user.

---

## Results for 10 Emails (V1 Output)
| Email ID | Sentiment | Confidence | Hidden Reasoning |
|---------|-----------|------------|------------------|
| 1 | negative | 86 | frustrated due to permissions error |
| 2 | negative | 79 | rule stopped working suddenly |
| 3 | negative | 74 | unhappy email stuck after resolved |
| 4 | negative | 91 | automation creating duplicate tasks |
| 5 | negative | 84 | tags missing → dissatisfaction |
| 6 | negative | 95 | billing complaint with urgency |
| 7 | negative | 77 | CSAT dashboard disappeared |
| 8 | negative | 68 | delay affecting productivity |
| 9 | neutral | 63 | simple request for help |
| 10 | negative | 80 | mail merge not working |

---

## Issues Identified with Prompt V1
1. Over-classification towards negative sentiment
2. Confidence scores were unrealistically high even when unclear
3. Model looked at **severity of problem instead of customer emotion**
4. Polite wording with minor frustration classified as strongly negative

---

## Prompt Version 2 (Improved Prompt)
You are an AI assistant that evaluates the emotional tone of customer support emails.

Output a JSON with:
- sentiment: "positive", "negative", or "neutral"
- confidence: 0–100
- reasoning: short explanation for debugging (not visible to user)

Rules:
- Focus only on emotions expressed by the sender.
- Negative → frustration, dissatisfaction, urgency, repeated failures
- Neutral → questions, guidance requests, feature requests
- Positive → appreciation or praise
- If tone is polite but unhappy, reduce the confidence score instead of marking strong negativity.
- If sentiment is unclear or mixed, choose "neutral".

---

## One-Page Report
The aim of Part B was to evaluate how consistent and reliable a prompt is for sentiment analysis in support emails. Prompt Version 1 worked, but evaluation on 10 emails exposed limitations. It frequently over-predicted negative sentiment because it reacted more to technical failure severity than to emotional tone. Confidence scores were also high even when there was uncertainty.

Prompt Version 2 fixes this by giving explicit sentiment rules, separating emotion from issue severity, handling polite dissatisfaction, and defaulting to neutral when emotion is unclear. This makes predictions more consistent and confidence scores more realistic. For production, the model should be monitored on ambiguous/mixed sentiment and may be improved further with rubric-based scoring or fine-tuned datasets.

---

📌 End of Part B
