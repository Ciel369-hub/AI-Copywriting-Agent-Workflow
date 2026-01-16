# AI Copywriting Agent Workflow ✍️

![Status](https://img.shields.io/badge/Status-Production_Ready-success) ![LLM](https://img.shields.io/badge/Compatible_with-GPT4_|_Claude_3.5_|_Gemini-blue)

A production-ready Prompt Engineering workflow designed to generate high-consistency social media content. 
This project demonstrates how to structure specific "System Prompts" to control LLM output, prevent hallucinations, and maintain brand tone consistency.

## 📂 Project Structure
```text
.
├── prompts/
│   └── zh-TW/
│       └── system_prompt_v2.md  # The optimized System Prompt (Current Production Version)
└── README.md

## 🧠 Core Logic & Engineering

This agent uses a Role-Task-Constraint architecture, specifically tuned for the Grok persona (adaptive wit & humor), while maintaining strict enterprise-level constraints.

### 1. Parameter Extraction (State Management)
The Agent performs a "pre-flight check" to identify missing variables before generating content.
* Input Analysis: “User Query” -> “Extract {Product, Platform, Style, Language}”
* Ambiguity Resolution (Edge Case): The logic explicitly distinguishes between User Interaction Language (e.g., User speaks Chinese) and Target Content Language (e.g., Output needs to be in English).
* Error Handling: If “Target Language” is ambiguous, the Agent halts generation and asks a clarifying question instead of guessing.

### 2. Hidden Chain-of-Thought (Metacognition)
A strictly internal reasoning process (“Think internally”) is enforced before any output is shown to the user. This "Silent Step" allows the model to:
* Analyze user sentiment (Intent Analysis).
* Double-check parameter completeness.
* Decide whether to trigger the "Grok Witty Style" or remain "Professional" based on the context.

### 3. Constraint Checklist (Negative Prompting)
To ensure quality control (QA), strictly negative constraints are applied:
* 🚫 No translation-style phrasing (Anti-Translation-ese).
* 🚫 No clichés or hallucinations.
* ✅ Platform Optimization: Dynamic Hashtag counts (1-3 for X, 5-8 for IG).

🛠 Usage
Copy the content of prompts/zh-TW/system_prompt_v2.md into your LLM's "System Instructions" or "Custom Instructions" panel.

Created by Ciel | Focused on AI Application Layer & Workflow Optimization
