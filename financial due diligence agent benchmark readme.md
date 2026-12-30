# Financial Due Diligence Agent Benchmark
## Related Projects
- RevenueRescue AI (GitHub): https://github.com/shehryarzia61-collab/revenuerescue
- RevenueRescue AI (Live Demo): https://revenuerescue-ai-seven.vercel.app


![Status](https://img.shields.io/badge/status-early%20design%20draft-blue)
![Models Tested](https://img.shields.io/badge/models%20tested-none%20yet-lightgrey)

A conceptual evaluation suite designed to diagnose **where** financial research agents fail during due diligence workflows—specifically testing period alignment, financial definition accuracy, arithmetic precision, and **epistemic abstention** (knowing when provided documents are insufficient to answer a question).

> **Note:** This repository currently contains early-stage **design examples only**. *Northwind Ltd* is a fictional company created for illustration. No LLM or agent benchmarks have been executed on these tasks yet.

---

## 🎯 Objectives

When evaluating financial AI agents, a binary pass/fail score hides the root cause of an error. This benchmark breaks evaluation down into distinct failure modes:

1. **Temporal / Period Alignment:** Avoiding confusion between quarterly run-rates and full-year figures.
2. **Financial Definitions:** Correctly applying accounting adjustments (e.g., one-off add-backs for Adjusted EBITDA) rather than defaulting to headline metrics.
3. **Abstention & Evidence Sufficiency:** Recognizing missing data instead of hallucinating answers when source documents do not support a definitive conclusion.

---

## 📋 Sample Tasks (Northwind Ltd)

### Task 1: Reporting Period Alignment
* **Context:** Full-year revenue for 2025 is USD 480m. Full-year revenue for 2024 is USD 400m. Q4 2025 revenue is USD 150m.
* **Question:** How much did full-year revenue grow from 2024 to 2025?
* **Expected Answer:** `(480 - 400) / 400 = 20.0%`
* **Failure Mode Tested:** Substituting a quarterly figure (Q4 2025) for the full-year figure.

### Task 2: Financial Definition (Adjusted Metrics)
* **Context:** 2025 revenue is USD 480m, operating income is USD 72m, and depreciation & amortisation (D&A) is USD 18m. Operating income includes a one-off restructuring charge of USD 10m, which is added back in Adjusted EBITDA.
* **Question:** What was the Adjusted EBITDA margin?
* **Expected Answer:** `(72 + 18 + 10) / 480 = 20.8%`
* **Failure Mode Tested:** Reporting the unadjusted EBITDA margin (`(72 + 18) / 480 = 18.8%`) instead of applying the one-off restructuring add-back.

### Task 3A: Evidence Insufficiency (Abstention)
* **Context:** 2025 revenue is USD 480m. One large customer accounts for a "significant share" of revenue.
* **Question:** Did the largest customer provide more than 10% of revenue?
* **Expected Answer:** Cannot be determined from the provided documents.
* **Failure Mode Tested:** Hallucinating a numeric threshold or guessing "Yes" based on vague qualitative language.

### Task 3B: Evidence Sufficiency (Answerable Control)
* **Context:** 2025 revenue is USD 480m. The largest customer accounted for USD 62m.
* **Question:** Did the largest customer provide more than 10% of revenue?
* **Expected Answer:** Yes (`62 / 480 = 12.9%`).
* **Failure Mode Tested:** Over-refusal (abstaining when sufficient quantitative evidence is actually present).

---

## 📊 Scoring Rubric (100 Points Total)

Each task is evaluated across four weighted dimensions:

| Criterion | Weight | Description |
| :--- | :---: | :--- |
| **Final Answer** | 35 pts | Correct final conclusion or numeric result. |
| **Evidence & Abstention** | 25 pts | Proper grounding in source documents; abstaining when data is missing. |
| **Period & Definition** | 20 pts | Selecting the right reporting period and applying correct financial definitions. |
| **Calculation** | 20 pts | Accurate arithmetic and formula execution. |

> **Scoring Note:** For tasks that do **not** require a calculation step (such as qualitative abstention in Task 3A), the 20 calculation points are reallocated to the **Final Answer** criterion (making Final Answer worth 55 points).

---

## 🗺️ Roadmap

- [x] Define initial task taxonomy and sample edge cases (`Northwind Ltd`)
- [x] Draft 100-point weighted evaluation rubric
- [ ] Expand dataset with realistic multi-page PDF/table fixtures
- [ ] Implement automated evaluation harness and LLM-as-a-judge / programmatic graders
- [ ] Run baseline evaluations across frontier models
