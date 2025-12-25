# Contributing to TailorBench

We welcome contributions from fashion professionals, AI researchers, and anyone interested in improving fashion AI evaluation.

---

## How to Contribute

### 1. Construction Elements

Know a construction detail we're missing?

Open an issue or PR to [`benchmark/taxonomy/construction_elements.md`](benchmark/taxonomy/construction_elements.md).

**Please include:**
- Element name
- Possible options/variations
- Difficulty level (Basic/Intermediate/Expert)
- Brief explanation of why it matters

**Example:**
```markdown
| Element | Options | Difficulty |
|---------|---------|------------|
| Sleeve pitch | Forward, neutral, backward | Expert |
```

### 2. Benchmark Questions

Have ideas for test questions? We need:

- Clear, unambiguous questions
- Definitive correct answers
- Difficulty level
- Brief reasoning for the answer

**Format:**
```markdown
**Question:** What type of lapel is shown in this image?
**Type:** Multiple Choice
**Difficulty:** Basic
**Options:** A) Peak  B) Notch  C) Shawl  D) Mandarin
**Answer:** B
**Reasoning:** The lapel has a triangular notch where it meets the collar.
```

### 3. Baseline Testing

Tested a model against our taxonomy? Share results.

**Include:**
- Model name and version
- Date tested
- Methodology (how you ran the test)
- Results by category and difficulty
- Notable failures or surprises

Submit to [`benchmark/baselines/`](benchmark/baselines/).

### 4. Research Sources

Found a valuable reference for garment construction knowledge?

Add to [`research/sources.md`](research/sources.md) with:
- Full citation
- Why it's valuable
- Key topics covered

### 5. Regional Terminology

Tailoring terminology varies by region (British vs American vs Italian).

Help us document variations so the benchmark is internationally useful.

---

## Style Guide

- Keep language clear and professional
- Include sources/references where applicable
- Use existing formatting patterns in each file
- Prefer precision over length

---

## What We're NOT Looking For

- Training data or proprietary datasets
- Subjective style opinions (we test construction knowledge, not taste)
- Marketing content

---

## Questions?

- Open an issue on GitHub
- Twitter: [@fashionx112](https://twitter.com/fashionx112) or [@sudoinX](https://twitter.com/sudoinX)

---

Thank you for helping improve fashion AI.
