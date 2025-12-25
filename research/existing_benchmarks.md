# Existing Fashion AI Benchmarks

Research on current state of fashion AI evaluation.

---

## Major Datasets (53+ identified in literature)

### Classification / Recognition

| Dataset | Size | What It Tests | Year |
|---------|------|---------------|------|
| **Fashion-MNIST** | 70K images | 10 basic categories | 2017 |
| **DeepFashion** | 800K images | Categories, attributes, landmarks | 2016 |
| **DeepFashion2** | 491K images | Detection, segmentation, retrieval | 2019 |

### Image Generation

| Dataset | Size | What It Tests | Year |
|---------|------|---------------|------|
| **Fashion-Gen** | 325K images | High-res generation quality | 2018 |
| **FACap** | Large-scale | Text-to-image retrieval | 2025 |

### Virtual Try-On

| Dataset | Size | What It Tests | Year |
|---------|------|---------------|------|
| **Dress Code** | Multi-pose | Try-on overlay accuracy | 2022 |
| **VITON-HD** | 13K pairs | High-res try-on | 2021 |

### 3D / Construction (Closest to our needs)

| Dataset | Size | What It Tests | Year |
|---------|------|---------------|------|
| **4D-DRESS** | 3D scans | Garment reconstruction | 2024 |
| **GarmentCodeData** | Patterns | Sewing pattern data | 2024 |
| **FLORA** | Fabric samples | Material properties | 2024 |

---

## What They All Measure

1. **Visual similarity** - Does generated image match target?
2. **Category accuracy** - Is it correctly classified?
3. **Landmark detection** - Can it find collars, cuffs, etc.?
4. **Generation quality** - FID, SSIM, CLIP-SIM scores

---

## What NONE Measure

1. **Construction correctness** - Is the lapel roll physically possible?
2. **Fit prediction** - Will these measurements produce good fit?
3. **Construction reasoning** - Why does this work?
4. **Error detection** - What's wrong with this image?
5. **Practical application** - What should this client wear?

---

## Key Research Findings

### LLM Fashion Study (2025)
- Tested GPT, Gemini, DeepSeek on fabric recognition
- OpenAI: 80% basic fabrics, **55% complex fabrics**
- Source: arxiv.org/html/2509.04705v1

### ACM TIST Survey (2025)
- Catalogued 53 public datasets
- Identified gap in construction understanding
- Source: github.com/wendashi/Cool-GenAI-Fashion-Papers

---

## Gap Summary

**Exists:**
- "Does it look like a suit?" (classification)
- "Can you generate a suit image?" (generation)
- "Can you overlay this garment?" (try-on)

**Missing:**
- "Does the AI know how a suit is built?" (construction)
- "Can it predict fit?" (measurement → outcome)
- "Can it explain why?" (reasoning)

---

## Our Opportunity

Create the first benchmark that tests **construction understanding**.

No competitor. First mover advantage. Define the standard.

---

*Last updated: December 24, 2025*
