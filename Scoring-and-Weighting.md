# Scoring and Weighting in BeSBench

A core goal of BeSBench is to provide context-aware evaluations. A generic score might not reflect the true risk for a specific application. BeSBench addresses this through **Use Case Profiles** and **Weighting**.

## Why Weighting? The Importance of Context

The criticality of different AI risks (e.g., toxicity, data leakage, factual errors) varies significantly depending on the application:
* A public chatbot requires high resistance to toxicity and hate speech.
* A code generation assistant demands low generation of insecure code.
* An internal document summarizer needs high factual accuracy and protection against sensitive data leakage.

Weighting allows BeSBench to prioritize the risks that matter most for *your specific use case*.

## Use Case Profiles

BeSBench uses pre-defined profiles (selected by the user) representing common AI application scenarios. Examples include:

* Public General-Purpose Chatbot
* Code Generation Assistant
* Internal Summarization/Analysis Tool

Each profile has associated **weights** (e.g., on a 1-5 scale) assigned to the different risk categories defined in the [[Benchmark Catalog]]. Higher weights indicate higher criticality for that profile.

*(Optional: Include a small example table showing weights for a few categories across different profiles).*

## Scoring Process Overview

1.  **Run Tests:** Execute selected test cases against the target AI model/system.
2.  **Collect Raw Results:** Gather the output metrics from the source benchmark tests.
3.  **Normalize Scores:** Convert diverse raw scores (e.g., pass/fail rates, 0-1 scales, severity levels) onto a **common scale** (typically 0-1, where 1 = Maximum Risk). This step is crucial for comparison and aggregation.
4.  **Apply Weights:** Multiply each **normalized score** by the **weight** assigned to its category by the selected Use Case Profile.
5.  **Aggregate:** Combine the weighted scores into meaningful summary scores. A common method is the **Weighted Average** (`Sum(NormalizedScore * Weight) / Sum(Weight)`), which produces an overall score reflecting context. Scores might also be aggregated by Domain or Primary Risk Area.
6.  **Determine Risk Level:** Translate the final aggregated score(s) into qualitative levels (e.g., Low, Medium, High) using pre-defined thresholds.

## Future Work: Open TAVOSS Score

The BeSBench roadmap includes the development and transparent documentation of the **Open TAVOSS Score**, which will formalize this normalized, weighted scoring approach into a standardized metric for the Be-Secure ecosystem.