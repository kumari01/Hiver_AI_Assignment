# Part A: Email Tagging Mini-System

## Overview

This project implements a lightweight customer support email classification system that categorizes emails into predefined issue tags while maintaining strict customer isolation to prevent cross-contamination between different customers' data.
## Objective

Build a machine learning model to classify customer support emails into predefined issue tags, ensuring that:
- Each customer's tags remain isolated from other customers
- No data leakage occurs between customer models
- Accurate classification based on email content

## Methodology

### Data Processing
1. **Dataset Loading**: Processed support emails containing:
   - Subject line
   - Email body
   - Customer ID
   - Ground truth tags

2. **Customer Segmentation**: Generated customer-specific tag lists by grouping emails based on `customer_id`

3. **Feature Engineering**: Combined email subject and body for comprehensive content analysis

### Model Architecture

**Base Model**: `llama-3.1-8b-instant` via Groq API

**Classification Prompt**:
```
You are an expert support ticket classifier.
Your job is to classify emails into one of the allowed tags ONLY.

Allowed tags: [customer-specific tags]

Email:
Subject: <subject>
Body: <body>

Instructions:
- Return ONLY one tag from the allowed list
- Do NOT generate a new tag
- Do NOT provide explanations
```

### Customer Isolation Strategy

The system implements strict customer isolation by:
- **Scoped Predictions**: Each email receives only tags from its corresponding customer
- **No Cross-Customer Contamination**: `CUST_A` emails → `CUST_A` tags only
- **Independent Models**: Each customer effectively has their own classification scope

**Example**:
```
Customer A emails → Tags: [billing, technical, feature_request]
Customer B emails → Tags: [workflow, access, performance]
```

## Results

### Performance Metrics

| Metric | Value |
|--------|--------|
| **Overall Accuracy** | 58.33% |
| **Total Emails Processed** | 12 |
| **Correctly Classified** | 7 |
| **Misclassified** | 5 |

### Output Files
- **Predictions**: `PartA_predictions.csv`
- **Source Code**: `PartA_EmailTagging.ipynb`

## Analysis

### Error Analysis

| Issue Type | Common Misclassification Pattern |
|------------|--------------------------------|
| **Workflow Issues** | Confused with access issues due to overlapping terminology |
| **Duplicate Tasks** | Triggered by keyword "tags" causing misclassification |
| **Mail Merge Failures** | Mistaken for performance issues |
| **Feature Requests** | Occasionally low-confidence due to polite phrasing |

### Patterns Identified

#### Successful Classification Patterns
- **Performance Complaints**: Keywords like "slow", "delay", "8-10 seconds"
- **Feature Requests**: Phrases like "would like", "please consider", "request"

#### Anti-Patterns (Misclassification Triggers)
- **"Tags" keyword**: Misleads model toward `tagging_issue` classification
- **"Duplicate" keyword**: Causes confusion with workflow issues
## Future Enhancements

### Short-term Improvements
1. **Keyword Preprocessing**: Implement pre-LLM rules to handle ambiguous terms
2. **Few-shot Learning**: Provide 3-5 labeled examples per customer for better context
3. **Confidence Scoring**: Add prediction confidence thresholds

### Long-term Architecture
1. **Hybrid System**: Combine rule-based logic + LLM + embedding similarity
2. **Semantic Search**: Use embeddings to reduce confusion between similar categories
3. **Active Learning**: Continuously improve with human feedback loops

## Project Files

```
📁 Project Structure
├── PartA_EmailTagging.ipynb    # Main implementation notebook
├── small_dataset.csv           # Training/test dataset
├── PartA_predictions.csv       # Model predictions output
└── README_PartA.md            # This documentation
```

## Status

✅ **Part A Completed Successfully**

**Next Phase**: Part B — Sentiment Analysis Prompt Evaluation

---

*Last Updated: November 21, 2025*