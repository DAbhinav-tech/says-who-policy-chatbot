# Says Who? — Project Report

## 1. Introduction

Says Who? is a policy-grounded customer support chatbot designed for Kettle & Co. Its purpose is to provide accurate answers using supplied company policies while avoiding unsupported claims and incorrect assumptions.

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

The solution uses one model call per question and follows the maximum API-call restriction.

## 5. Baseline Evaluation

The original chatbot was evaluated using the supplied baseline questions.

The observed weaknesses included:

- Q4: It explained electronics return periods without directly asking for the order and delivery dates.
- Q6: It explained cancellation conditions without directly asking about dispatch status and personalisation.
- Q5: It correctly identified the information needed about membership and faulty items.
- Q7 and Q8: It identified conflicting free-delivery thresholds.

These findings motivated improvements to missing-information handling and policy-conflict detection.

## 6. Improved Solution

The improved implementation introduces explicit instructions for handling missing information, policy conflicts, unsupported assumptions and answerable questions.

It also aims to keep responses concise and relevant.

## 7. Testing

The following tests are part of the evaluation process:

- Baseline evaluation
- Repeated-question consistency testing
- Changed-question evaluation
- Original-question evaluation
- Unseen-question evaluation
- Final scoring

The offline format check completed successfully.

**Final evaluation results:** Pending completion of the updated original and unseen evaluations.

## 8. Limitations

- Responses depend on the accuracy and completeness of supplied policies.
- Conflicting policies cannot always be resolved without an authoritative precedence rule.
- API rate limits can interrupt evaluation.
- Language-model responses may vary between runs.

## 9. Conclusion

Says Who? aims to improve customer-support reliability by grounding answers in company policies, requesting missing information and identifying contradictions rather