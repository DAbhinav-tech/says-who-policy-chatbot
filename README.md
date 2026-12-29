# Says Who? — Reliable Customer Support Chatbot

## Project Overview

Says Who? is a policy-grounded customer support chatbot designed for Kettle & Co.

The chatbot answers customer questions using the company's policy documents. Its main goal is to provide accurate, reliable and transparent responses rather than making assumptions when information is missing or policies conflict.

## Problem Statement

AI chatbots can sometimes provide incorrect or incomplete answers even when they quote genuine company policies.

This project focuses on improving chatbot reliability by identifying missing information, recognising conflicting policies and generating answers supported by the available documentation.

## Approach

The solution uses the Gemini API to analyse customer questions and the supplied policy documents before generating a response.

The approach focuses on:

- Using relevant policy information.
- Identifying missing information.
- Recognising conflicting policies.
- Avoiding unsupported assumptions.
- Providing clear and helpful customer responses.

## Technologies Used

- Python 3.9+
- Google Gemini API
- Python Standard Library
- CSV for test data and results
- Git and GitHub for version control

## Project Structure

```text
codechef-task/
├── main.py
├── check.py
├── policies.md
├── questions.csv
├── results/
│   ├── baseline.csv
│   ├── changed.csv
│   ├── original.csv
│   └── repeat.csv
├── README.md
├── REPORT.md
└── AI_USE.md
```

## How to Run

1. Install Python 3.9 or later.
2. Configure a valid Gemini API key.
3. Run the supplied testing script using the required commands.
4. Review the generated CSV files inside the results folder.

## Testing

The project includes baseline, repeated, changed, original and unseen test sets to evaluate chatbot reliability.

The results are recorded in CSV files for comparison.

## Future Improvements

- Improve detection of contradictory policies.
- Strengthen verification of answers against source documents.
- Expand testing with more diverse customer questions.
- Improve response consistency and reliability.