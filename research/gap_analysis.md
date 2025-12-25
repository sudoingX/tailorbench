# Gap Analysis: Fashion AI

What's missing in current fashion AI capabilities.

---

## The Core Problem

**Current AI:** Trained on images. Learned aesthetics.
**Missing:** Construction knowledge. Why things work.

---

## Specific Gaps

### 1. Construction Understanding

**Current state:**
- AI can identify "suit" vs "jacket"
- Cannot identify single vent vs double vent reliably
- Cannot explain why lapel roll matters
- Generates physically impossible construction in images

**Evidence:**
- Gemini 3 generates "peak lapels" that are hybrid peak/notch
- GPT-4V scores ~55% on complex fabric identification
- All models fail on surgeon cuff identification

**Benchmark opportunity:** Test construction element identification and reasoning

---

### 2. Fit Prediction

**Current state:**
- Body measurement apps exist (3DLOOK, Bold Metrics)
- No AI that predicts fit OUTCOMES from measurements
- No understanding of measurement RELATIONSHIPS

**Evidence:**
- MTM still has high alteration rates
- No benchmark exists for fit prediction accuracy
- "Fit" is still subjective in AI evaluation

**Benchmark opportunity:** Test measurement → fit outcome prediction

---

### 3. Pattern Understanding

**Current state:**
- CAD systems create patterns
- No AI that understands pattern LOGIC
- Cannot predict what measurement changes do to pattern

**Evidence:**
- GarmentCodeData exists but is new, limited
- No evaluation for pattern accuracy
- AI-generated patterns not production-ready

**Benchmark opportunity:** Test pattern logic and modification reasoning

---

### 4. Body Type → Style Mapping

**Current state:**
- Style quizzes exist (Stitch Fix, etc.)
- Based on preferences, not body mechanics
- No understanding of WHY styles work on bodies

**Evidence:**
- Recommendations are preference-based, not fit-based
- Cannot explain "peak lapels widen shoulders"
- No benchmark for style-body matching

**Benchmark opportunity:** Test reasoning about body-style relationships

---

### 5. Error Detection

**Current state:**
- AI generates fashion images with errors
- No systematic ability to spot construction errors
- Cannot self-correct generation mistakes

**Evidence:**
- AI-generated suits have impossible details
- No benchmark for error detection in fashion
- Quality control still requires human experts

**Benchmark opportunity:** Test ability to identify what's wrong

---

## Why These Gaps Exist

1. **Training data:** Pinterest/Instagram are aesthetic, not technical
2. **Labels:** Datasets label "suit" not "single vent, soft shoulder, low gorge"
3. **Expertise:** AI researchers don't know tailoring
4. **Measurement:** Current metrics are visual (FID), not construction-based

---

## Why Practitioners Can Fill These Gaps

| Gap | Required Expertise |
|-----|-------------------|
| Construction | Industry experience with actual garments |
| Fit prediction | Real customer measurement and fit data |
| Pattern logic | Understanding of production pattern making |
| Body-style | Tailor expertise from actual fittings |
| Error detection | Knowing what "correct" looks like from experience |

---

## Priority for Benchmark v0.1

1. **Construction identification** - Easiest to test, clearest gap
2. **Construction reasoning** - Exposes surface vs deep understanding
3. **Error detection** - Demonstrates practical value

Later versions:
4. Fit prediction
5. Pattern logic
6. Body-style mapping

---

*Last updated: December 24, 2025*
