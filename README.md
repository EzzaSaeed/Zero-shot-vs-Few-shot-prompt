
# Zero-Shot vs. Few-Shot Prompting

A small experiment comparing zero-shot and few-shot prompting for classifying customer support messages, tested across Claude, ChatGPT, and Gemini.

## Overview

- **Task:** Classify 10 customer support messages as `Complaint`, `Question`, or `Praise`.
- **Method:** Each tool was given the same 10 messages twice — once with a zero-shot prompt (instructions only) and once with a few-shot prompt (instructions + 3 labeled examples).
- **Goal:** See whether adding labeled examples improves classification accuracy, and whether the effect is consistent across models.

## Contents

- `zero-shot-vs-few-shot-report.pdf` — full report, including:
  1. The 10 test messages and their true labels
  2. The exact zero-shot prompt used
  3. The exact few-shot prompt used
  4. Per-tool results tables (Claude, ChatGPT, Gemini)
  5. Accuracy summary comparison
  6. Discussion of findings

## Key Results

| Tool | Zero-Shot Accuracy | Few-Shot Accuracy |
|------|--------------------|--------------------|
| Claude | 9/10 (90%) | 10/10 (100%) |
| ChatGPT | 10/10 (100%) | 10/10 (100%) |
| Gemini | 10/10 (100%) | 10/10 (100%) |

## Takeaway

Few-shot prompting matched or beat zero-shot across all three tools. Claude improved from 90% to 100% with few-shot examples, while ChatGPT and Gemini scored perfectly on both versions. This suggests few-shot prompting acts more like a safety net than a guaranteed improvement — it can close accuracy gaps on borderline cases, and at minimum it doesn't hurt performance, making it a low-risk addition worth testing across models.

## How to Reproduce

1. Take the zero-shot prompt from section 2 of the report and run it against your model of choice.
2. Take the few-shot prompt from section 3 and run it against the same model.
3. Compare each output line-by-line against the true labels in section 1.
4. Record accuracy for each version and compare across models.
