# TailorBench Dataset

Benchmark images and questions for testing fashion AI construction understanding.

---

## Structure

```
dataset/
├── images/
│   ├── jackets/          # Jacket/blazer images
│   ├── trousers/         # Trouser images
│   └── shirts/           # Shirt images
├── questions/
│   ├── jackets.json      # Questions for jacket images
│   ├── trousers.json     # Questions for trouser images
│   └── shirts.json       # Questions for shirt images
└── README.md             # This file
```

---

## Image Requirements

- **Format:** JPG or PNG
- **Resolution:** Minimum 512x512, recommended 1024x1024
- **Naming:** `{category}_{number}_{brief_description}.jpg`
  - Example: `jacket_001_navy_peak_lapel.jpg`
  - Example: `trouser_015_grey_double_pleat.jpg`
- **License:** Only use images you own or are CC-licensed
- **Quality:** Clear, well-lit, construction details visible

---

## Question Format (JSON)

Each question follows this structure:

```json
{
  "id": "jacket_001_q1",
  "image": "images/jackets/jacket_001_navy_peak_lapel.jpg",
  "category": "jackets",
  "element": "lapel_type",
  "difficulty": "basic",
  "format": "multiple_choice",
  "question": "What type of lapel is shown in this jacket?",
  "options": ["Peak lapel", "Notch lapel", "Shawl lapel", "Mandarin collar"],
  "correct_answer": "Peak lapel",
  "explanation": "Peak lapels point upward toward the shoulders, creating a V-shape. This is commonly seen in formal and double-breasted jackets."
}
```

### Question Formats

| Format | Fields |
|--------|--------|
| `multiple_choice` | options, correct_answer |
| `true_false` | statement, correct_answer (true/false) |
| `count` | correct_answer (number) |
| `error_detection` | errors (array of strings) |
| `open_ended` | rubric (key points to cover) |
| `comparison` | image_b, correct_answer, explanation |
| `recommendation` | client_profile, correct_answer, reasoning |

---

## Adding Data

### Step 1: Add Image
1. Place image in correct folder (`images/jackets/`, etc.)
2. Use naming convention: `{category}_{number}_{description}.jpg`

### Step 2: Add Questions
1. Open the relevant JSON file (`questions/jackets.json`, etc.)
2. Add question object following the format above
3. Ensure `image` path matches actual file location

### Step 3: Validate
- Check image loads correctly
- Verify correct_answer is accurate
- Test question makes sense without seeing answer

---

## Distribution Target (v0.1)

| Category | Images | Questions |
|----------|--------|-----------|
| Jackets | 30 | 90 |
| Trousers | 15 | 45 |
| Shirts | 15 | 45 |
| **Total** | **60** | **180** |

Target: ~3 questions per image (different elements/formats)

---

## Difficulty Distribution

| Difficulty | Percentage | Count (of 180) |
|------------|------------|----------------|
| Basic | 50% | 90 |
| Intermediate | 35% | 63 |
| Expert | 15% | 27 |

---

*Start with Basic questions to establish baseline, then add harder ones.*
