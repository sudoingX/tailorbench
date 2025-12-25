# Taxonomy - Fashion Construction Knowledge Structure

**Purpose:** Organize all construction knowledge into a structured classification system.
**Role:** The skeleton that everything else hangs on - images, questions, data.

---

## What is This?

The taxonomy is our **filing system** for fashion construction knowledge.

Every element has a place. Every piece of data gets organized by this structure.

---

## Structure

```
Suit Construction
├── Jacket
│   ├── Lapels (type, width, gorge, roll)
│   ├── Shoulders (type, padding, sleeve head)
│   ├── Canvas (full, half, fused)
│   ├── Sleeves (buttons, surgeon cuffs, pitch)
│   ├── Back (vents, seams)
│   ├── Front (button stance, pockets)
│   └── Lining
├── Trousers
│   ├── Waist (waistband, closure)
│   ├── Pleats (type, direction)
│   ├── Leg (break, cuff, taper)
│   └── Construction
└── Shirt
    ├── Collar (type, stays, roll)
    ├── Cuffs (type, buttons)
    ├── Body (pleats, placket, yoke)
    └── Construction
```

---

## Files in This Folder

| File | Purpose |
|------|---------|
| `construction_elements.md` | Master list of all elements with options and difficulty |
| `difficulty_levels.md` | How we categorize Basic / Intermediate / Expert |
| `question_formats.md` | Types of questions we can create for each element |

---

## How Taxonomy Connects to Everything

```
TAXONOMY (this folder)
    │
    ├── Organizes → KNOWLEDGE (from research)
    │              "What is lapel roll? Why does it matter?"
    │
    ├── Organizes → IMAGES (for benchmark)
    │              images/lapels/roll/soft_roll_01.jpg
    │
    └── Organizes → QUESTIONS (for benchmark)
                   "What type of roll is shown?"
```

---

## How to Use

### When Adding New Knowledge:
1. Find the element in `construction_elements.md`
2. If element doesn't exist, add it to the taxonomy first
3. Add knowledge under that element
4. Note connections to other elements

### When Adding Images:
1. Identify which element the image shows
2. Store in `dataset/images/[element]/[sub-element]/`
3. Name clearly: `element_type_number.jpg`

### When Creating Questions:
1. Pick element from taxonomy
2. Choose question format from `question_formats.md`
3. Assign difficulty from `difficulty_levels.md`
4. Create question with correct answer

---

## Expansion Rules

1. **Add elements as discovered** - Research reveals new things
2. **Keep hierarchy consistent** - Element → Sub-element → Options
3. **Document connections** - Note when elements affect each other
4. **Assign difficulty** - Every element gets Basic/Intermediate/Expert
5. **Update this README** - When structure changes significantly

---

## Current Status

- [x] Initial structure created
- [x] Jacket elements documented
- [x] Trouser elements documented
- [x] Shirt elements documented
- [ ] Connections between elements mapped
- [ ] Images collected
- [ ] Questions created

---

*Last Updated: December 24, 2025*
