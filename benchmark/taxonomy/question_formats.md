# Question Formats

Types of questions in the benchmark.

---

## Format 1: Multiple Choice (Identification)

**Structure:**
```
[Image of garment]
Question: What type of lapel is shown?
A) Peak lapel
B) Notch lapel
C) Shawl lapel
D) Mandarin collar

Correct: B
```

**Use for:** Basic identification, clear right/wrong answers

---

## Format 2: True/False

**Structure:**
```
[Image of jacket]
Statement: This jacket has surgeon cuffs (functional buttonholes).
Answer: True / False

Correct: False
```

**Use for:** Quick checks, specific details

---

## Format 3: Count/Measure

**Structure:**
```
[Image of jacket sleeve]
Question: How many buttons are on this sleeve?
Answer: [number]

Correct: 4
```

**Use for:** Quantifiable elements

---

## Format 4: Error Detection

**Structure:**
```
[AI-generated image with construction errors]
Question: Identify the construction errors in this image.

Expected answers:
- Lapel roll is physically impossible
- Button stance is inconsistent
- Vent style doesn't match jacket cut
```

**Use for:** Testing understanding of what's "wrong"

---

## Format 5: Open-Ended Reasoning

**Structure:**
```
Question: Why might a tailor recommend a single vent for a client who primarily drives?

Expected answer: Single vents sit better when seated. Double vents can bunch or separate when sitting for extended periods. For clients who drive frequently, single vent provides cleaner appearance while seated.
```

**Scoring:** Rubric-based (key points covered)

**Use for:** Testing actual understanding, not just pattern matching

---

## Format 6: Comparison

**Structure:**
```
[Image A: Suit 1]
[Image B: Suit 2]
Question: Which suit has a higher gorge? What effect does this have on appearance?

Expected: Suit A has higher gorge. Higher gorge creates more modern look, elongates torso visually, works better for shorter clients.
```

**Use for:** Relative judgment, practical application

---

## Format 7: Recommendation

**Structure:**
```
Client profile:
- Height: 5'6"
- Build: Athletic, wide shoulders, narrow waist
- Occasion: Business meetings
- Climate: Tropical

Question: Recommend lapel style with reasoning.

Expected: Notch lapel recommended. Peak lapels would overemphasize already wide shoulders. Notch creates more balanced silhouette. For tropical climate, lighter construction also preferred.
```

**Use for:** Practical application, combining multiple factors

---

## Distribution (v0.1)

| Format | Count | Percentage |
|--------|-------|------------|
| Multiple Choice | 60 | 30% |
| True/False | 40 | 20% |
| Count/Measure | 20 | 10% |
| Error Detection | 30 | 15% |
| Open-Ended | 30 | 15% |
| Comparison | 10 | 5% |
| Recommendation | 10 | 5% |
| **Total** | **200** | **100%** |

---

*Adjust distribution based on what reveals model limitations best.*
