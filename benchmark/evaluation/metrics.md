# Evaluation Metrics

How we score model performance.

---

## Primary Metrics

### Overall Accuracy
```
Total correct / Total questions
```
Simple, comparable across models.

### Weighted Accuracy
```
(Basic correct × 1) + (Intermediate correct × 2) + (Expert correct × 3)
─────────────────────────────────────────────────────────────────────
(Total Basic × 1) + (Total Intermediate × 2) + (Total Expert × 3)
```
Rewards deep understanding over surface pattern matching.

### Category Breakdown
Scores per category:
- Construction Identification
- Construction Reasoning
- Error Detection
- (Future) Fit Prediction

---

## Secondary Metrics

### Confidence Calibration
Does the model know what it doesn't know?
- High confidence + wrong = bad
- Low confidence + wrong = acceptable
- High confidence + right = good

### Reasoning Quality (for open-ended)
Rubric scoring:
- Mentions correct element: 1 point
- Explains mechanism: 1 point
- Practical application: 1 point
- No hallucinated details: 1 point

### Error Detection Rate
For error detection questions:
- True positives (found real errors)
- False positives (claimed errors that weren't)
- False negatives (missed real errors)

---

## Reporting Format

```
Model: GPT-4 Vision
Date Tested: [date]
Benchmark Version: 0.1

Overall Accuracy: 47%
Weighted Accuracy: 38%

By Difficulty:
- Basic: 72%
- Intermediate: 41%
- Expert: 18%

By Category:
- Identification: 61%
- Reasoning: 29%
- Error Detection: 34%

Notable Failures:
- Cannot identify surgeon cuffs (0% accuracy)
- Confuses peak/notch when gorge is unusual
- Reasoning lacks construction knowledge
```

---

## Baseline Expectations

Based on current model capabilities:

| Model | Expected Overall | Expected Expert |
|-------|------------------|-----------------|
| GPT-4V | 45-55% | 15-25% |
| Gemini | 45-55% | 15-25% |
| Claude | 40-50% | 10-20% |
| Random | 25% | 25% |

If models score significantly above this, questions are too easy.
If models score near random, questions may be too hard or ambiguous.

---

## Success Criteria

**For benchmark validity:**
- Models score above random but below 70%
- Expert questions show clear difficulty gap
- Reasoning questions expose understanding limits

**For our model (future):**
- Target: 85%+ overall
- Target: 75%+ expert
- Target: Beat all baselines by 20+ points

---

*Refine as we test and learn.*
