# TailorBench - Benchmark

---

## What This Benchmark Tests

Whether AI models understand garment **construction**, not just **aesthetics**.

Current benchmarks test: "Does this look like a suit?"
This benchmark tests: "Does the AI know how a suit is built?"

---

## Categories

1. **Construction Identification** - Identify elements from images
2. **Construction Reasoning** - Explain why things work
3. **Error Detection** - Spot construction mistakes
4. **Fit Prediction** - Predict fit from measurements (future)

---

## Structure

```
benchmark/
├── taxonomy/           # What we test
│   ├── construction_elements.md
│   ├── difficulty_levels.md
│   └── question_formats.md
│
├── dataset/            # Test questions
│   └── v0.1/
│
├── evaluation/         # How we score
│   ├── metrics.md
│   └── scoring_guide.md
│
└── baselines/          # Current model scores
    ├── gpt4_results.md
    ├── gemini_results.md
    └── claude_results.md
```

---

## Current Status

- [x] Taxonomy defined
- [ ] Questions created
- [ ] Baselines tested
- [ ] Public release

---

*Version: 0.1 (Development)*
