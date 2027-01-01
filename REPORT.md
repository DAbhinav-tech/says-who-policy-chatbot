# Says Who? — Project Report

## 1. Introduction

Says Who? is a policy-grounded customer support chatbot designed for Kettle & Co. Its purpose is to answer customer questions using supplied company policies while avoiding unsupported claims and incorrect assumptions.

## 2. Problem Statement

Customer support chatbots can provide misleading answers even when they quote genuine company policies.

This can happen when:
- Important customer information is missing.
- Multiple policies contradict each other.
- The chatbot assumes details that the customer has not provided.
- The chatbot gives answers without sufficient policy evidence.

## 3. Proposed Solution

The solution uses a Gemini language model with a structured prompting approach.

The chatbot is instructed to:

1. Use only the supplied policy documents.
2. Identify missing customer information and ask relevant follow-up questions.
3. Detect conflicting policies and avoid choosing one arbitrarily.
4. Answer straightforward questions using relevant policy evidence.
5. Provide concise and professional customer-facing responses.

## 4. Implementation

- Language: Python
- Model: Gemini Helium
- API: Gemini API
- Dependencies: Python standard library and supplied project utilities.
- Main implementation: `main.py`

The improved implementation uses one model call per question, staying within the maximum limit of three calls.

## 5. Baseline Investigation

The baseline chatbot was tested using the original questions.

Two important failures were selected for further investigation.

### Investigation 1: Q4 — Electronics Return

The customer asked whether recently purchased headphones could be returned.

The baseline chatbot explained the 14-day and 30-day electronics return periods but did not directly ask for the order and delivery dates.

This was a problem because the applicable return period depends on the order date, while eligibility also depends on the delivery date.

### Investigation 2: Q6 — Order Cancellation

The customer asked about cancelling an order without providing its dispatch status or whether the item was personalised.

The baseline chatbot explained the cancellation conditions but did not ask for the missing information.

### Repeated Trials

Both failures were repeated three additional times.

| Question | Failure observed | Failed trials |
|---|---|---:|
| Q4 | Did not ask for the required dates | 3/3 |
| Q6 | Did not ask for dispatch and personalisation details | 3/3 |

These repetitions suggest that the missing-information problem was consistent rather than an isolated response.

## 6. Changed-Question Experiments

Two questions were modified by changing one detail.

### Q11 — Changed Electronics Return Question

The original electronics return question was modified by specifying an order date of 20 August 2026.

The model correctly recognised that the earlier 30-day policy applied. However, it still did not directly ask for the delivery date.

This showed that providing the order date helped determine the applicable policy but did not resolve the remaining missing information.

### Q12 — Changed Delivery Conflict Question

The order amount was changed to Rs 950.

The model correctly identified the disagreement between:

- P7: Free standard delivery on orders of Rs 999 or more.
- P8: Free standard delivery on orders of Rs 799 or more.

It did not arbitrarily select one policy.

## 7. Improved Solution

The improved implementation introduces explicit instructions for:

- Checking whether customer-specific information is missing.
- Asking clear follow-up questions when necessary.
- Identifying contradictory policy statements.
- Avoiding unsupported assumptions.
- Answering straightforward questions directly.

The objective is to make the chatbot more reliable and reduce misleading answers.

## 8. Testing and Evaluation

The project includes:

- Baseline evaluation.
- Repeated-question consistency testing.
- Changed-question experiments.
- Original-question comparison.
- Unseen-question comparison.
- Final scoring using the supplied checker.

The offline format check completed successfully.

The original and unseen evaluations are pending completion because Gemini API requests encountered HTTP 429 rate limits.

Final scores will be added after both evaluations are completed and all responses are labelled.

## 9. Limitations

- Responses depend on the accuracy and completeness of the supplied policies.
- Conflicting policies cannot always be resolved without an authoritative precedence rule.
- API rate limits can interrupt evaluation.
- Language-model responses may vary between runs.
- Asking for clarification can make the conversation longer, even though it helps avoid incorrect assumptions.

## 10. Conclusion

Says Who? explores how a customer support chatbot can become more reliable by grounding its answers in company policies, identifying contradictions and requesting missing information.

The investigation revealed that a chatbot can quote genuine policies and still fail to give an appropriate answer when important customer details are unavailable.

The improved implementation aims to address these weaknesses through structured prompting and policy-grounded reasoning.
## Final Evaluation Results

| Evaluation | Baseline | Improved Solution |
|---|---:|---:|
| Original Questions | 7/10 | 10/10 |
| Unseen Questions | 2/3 | 3/3 |
| Total | 9/13 | 13/13 |

The improved solution correctly handled all 13 evaluation questions.

