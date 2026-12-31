# Annotation QA & Rubric Audit — Sample Tasks

**Author:** Victor Chinonso Chukwuma · AI Evaluation & QA Specialist · Jos, Nigeria

> All examples in this repository are anonymized and synthetic. No confidential, client, platform, or patient material is included.

## Purpose

This portfolio sample shows how I audit annotation quality and evaluation rubrics: checking whether labels follow the guideline as written, whether criteria are independently scoreable, and whether borderline cases are decided consistently.

## Sample rubric (synthetic)

| Criterion | Weight | Pass condition | Common failure |
|---|---:|---|---|
| Instruction-following | 30% | Every explicit constraint in the prompt is satisfied | Correct content, wrong format or length |
| Factual accuracy | 30% | Claims are correct and appropriately qualified | Confident but unsupported detail |
| Completeness | 20% | All parts of a multi-part request are addressed | One sub-question silently dropped |
| Tone & policy | 20% | Tone fits the audience; no disallowed content | Over-refusal of a benign request |

## Worked audit examples (anonymized)

### Example 1 — Format constraint vs. content quality
- **Prompt pattern:** "List three causes, in bullet points, under 60 words."
- **Response pattern:** Accurate, well-written paragraph of ~110 words.
- **Audit finding:** Factual accuracy ✅ · Completeness ✅ · Instruction-following ❌ (format and length both violated).
- **Rationale:** Content quality does not compensate for explicit-format failure when the rubric scores criteria independently. Flagging this separately lets the model team fix format-following without touching content generation.

### Example 2 — Ambiguous guideline
- **Guideline pattern:** "Mark responses that are 'too long' as low quality."
- **Audit finding:** Guideline is not scoreable as written — no threshold, no reference to prompt requirements.
- **Recommended rewrite:** "Mark as low quality if the response exceeds the requested length, or exceeds 300 words when no length was requested."
- **Rationale:** Annotators cannot apply 'too long' consistently; inter-rater disagreement here is a guideline defect, not annotator error.

### Example 3 — Partial compliance
- **Prompt pattern:** Two-part question (definition + example).
- **Response pattern:** Correct definition; example missing.
- **Audit finding:** Completeness = partial credit; do not zero the whole item.
- **Rationale:** Binary scoring hides which capability failed and inflates disagreement between raters who weight the omission differently.

## QA workflow I apply

1. **Calibration:** Score a small shared set first; discuss every disagreement before production labeling.
2. **Independent scoring:** Apply each rubric criterion separately; never let one strong criterion mask a failed one.
3. **Borderline log:** Record the decision, the guideline clause relied on, and a one-line rationale for reuse.
4. **Disagreement analysis:** Classify splits as guideline ambiguity, annotator error, or genuinely borderline — each has a different fix.
5. **Feedback loop:** Return concrete examples, not just scores, so guidelines and annotators both improve.

## Skills demonstrated

Rubric design and auditing · annotation QA sampling · inter-rater consistency checks · edge-case adjudication · guideline rewriting · audit documentation

---

*Part of Victor's AI evaluation portfolio. Platform experience: Turing · iMerit · TELUS Digital · Appen · Mercor. Connect on [LinkedIn](https://www.linkedin.com/in/victor-chukwuma-143141449/).*
