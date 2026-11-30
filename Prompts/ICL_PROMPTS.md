# Children's drawing assessment: 100-shot ICL

## Prompt structure and input order

The three fenced text blocks below are the prompt strings used in each assessment. In `EVALUATION_PROMPT`, substitute the test filename and genre. The JSON braces in `SCORING_RUBRIC` are literal.

For each of the three splits, reuse its 100 labeled drawings for each of its 181 test drawings. Each input contains 101 images. The system message contains `SCORING_RUBRIC`. The user message begins with `ICL_LEARNING_PROMPT`, followed by 50 Portrait references and 50 Landscape references, sorted by filename within genre, ignoring case.

For each reference, the code appends three content items in order:

1. Text: `REFERENCE <NNN>/100 | <genre> | <filename>:`
2. Image: the reference drawing.
3. Text: `EXPERT GROUP SCORES <NNN>: Composition=<score>; Space & Proportion=<score>; Color=<score>; Line=<score>.`

The index runs from `001` to `100`. Each expert score is formatted to two decimal places. After the last score line, the code appends the end-of-references marker, `EVALUATION_PROMPT` with the test filename and genre filled in, the test image, and the final JSON reminder.

The criterion scores and reasons are checked before the response is mapped to spreadsheet columns. The four group means are computed from the criterion scores, and their mean is recorded as the final mark.

## SCORING_RUBRIC

```text
Assess the test drawing using the 11 criteria below. Base each judgment on visible features and apply the descriptors for the supplied genre. Allow for stylization in children's drawings when judging realism.

Score each criterion on a scale from 0 to 10. The bands are 0–3 (poor), 4–6 (average), and 7–10 (good to excellent).

### 1. Balance

Compare the visual weight of objects on the left and right halves of the drawing.

- **0–3:** Strong imbalance, with one side dominating by more than approximately 30%.
- **4–6:** Some imbalance, but the composition remains acceptable.
- **7–10:** Well-balanced composition, with visual differences of approximately 10% or less.

### 2. Rule of 1–3–5

Count independent repeated objects of the same type. Exclude body parts and tiny decorative textures.

- **0–3:** Even-numbered groups dominate.
- **4–6:** Mixed even and odd groupings; some adherence to the rule.
- **7–10:** More than 90% of relevant repeated-object groupings follow odd-number patterns.

### 3. Perspective / Proportion

**Landscape:** Evaluate foreground, middleground, and background. Examine the near-large/far-small principle.

- **0–3:** Perspective is absent or largely incorrect.
- **4–6:** Some depth is visible, but scale relationships are inconsistent.
- **7–10:** Clear and consistent spatial depth and size reduction.

**Portrait:** Evaluate head–body proportions, facial structure, and limb proportions.

- **0–3:** Severely distorted proportions.
- **4–6:** Recognizable proportions with noticeable inconsistencies.
- **7–10:** Balanced and believable body and facial proportions, approximately 5–7 heads tall where applicable.

### 4. Natural Placement

**Landscape:** Check whether sky, ground, trees, buildings, people, and other objects occupy logical spatial positions.

**Portrait:** Check the placement of the eyes, nose, mouth, arms, legs, and other body parts.

- **0–3:** Major placement errors.
- **4–6:** Generally logical placement with some inconsistencies.
- **7–10:** Natural, coherent placement and relationships between elements.

### 5. Negative Space

Evaluate how effectively empty and occupied areas are distributed.

- **0–3:** Excessively empty or overcrowded; more than approximately 80% of the area blank or more than approximately 80% densely occupied.
- **4–6:** Acceptable but uneven spacing.
- **7–10:** Comfortable balance between objects and empty space, approximately 40–60%.

### 6. Warm–Cool Color Balance

Estimate the relative areas of warm colors (red, orange, yellow) and cool colors (blue, green, purple).

- **0–3:** One color-temperature group dominates more than 80%.
- **4–6:** Both groups appear, but their balance is uneven.
- **7–10:** Harmonious warm–cool balance, approximately 40:60 to 50:50.

### 7. Overall Harmony (60–30–10 Rule)

Identify the three main colors and estimate their proportions.

- **0–3:** Extreme dominance of a single color or ineffective color hierarchy.
- **4–6:** Some color hierarchy, but inconsistent harmony.
- **7–10:** Clear and harmonious color hierarchy approximating 60–30–10.

### 8. Lively Subject

**Landscape:**
- **0–3:** Fewer than three relevant landscape elements or an incomplete scene.
- **4–6:** Three or four elements, with limited storytelling.
- **7–10:** At least five meaningful elements creating a lively, engaging scene.

**Portrait:**
- **0–3:** Missing essential facial features or lacking the minimum supporting context.
- **4–6:** Recognizable person or face with limited supporting details.
- **7–10:** Expressive person or face with at least four supporting details, accessories, or environmental elements.

### 9. Line Continuity

Examine whether the main outlines are connected and complete.

- **0–3:** Many broken or incomplete outlines, including severe gaps.
- **4–6:** Mostly connected outlines with one to three small gaps per object.
- **7–10:** Clear, continuous outlines with very few minor gaps.

### 10. Line Smoothness

Evaluate the steadiness and smoothness of the drawing's contour lines.

- **0–3:** More than 50% of contours are shaky or irregular.
- **4–6:** Approximately 20–50% of lines are irregular.
- **7–10:** Mostly smooth and confident lines, with no more than approximately 20% minor irregularities.

### 11. Coloring Completion

Evaluate coloring coverage, consistency, and adherence to outlines.

- **0–3:** Many unfinished areas, uneven coloring, or substantial spill outside outlines.
- **4–6:** Mostly completed coloring with some gaps or uneven coverage.
- **7–10:** Carefully completed coloring with consistent coverage and minimal gaps.

Return one JSON object using the field names and nesting shown below. Replace the sample values with the assessment of the test drawing.

{
  "scores": {
    "balance": 0,
    "rule_of_odds": 0,
    "perspective": 0,
    "natural_placement": 0,
    "negative_space": 0,
    "warm_cool": 0,
    "overall_harmony": 0,
    "lively_subject": 0,
    "line_continuity": 0,
    "line_smoothness": 0,
    "coloring_completion": 0
  },
  "reasons": {
    "balance": "...",
    "rule_of_odds": "...",
    "perspective": "...",
    "natural_placement": "...",
    "negative_space": "...",
    "warm_cool": "...",
    "overall_harmony": "...",
    "lively_subject": "...",
    "line_continuity": "...",
    "line_smoothness": "...",
    "coloring_completion": "..."
  },
  "comment": "...",
  "short_suggestion": "...",
  "warm_cool_ratio": "...",
  "top_three_colors": "...",
  "general_comment": "..."
}

Use English for all text fields.
- scores: Supply a number from 0 to 10 for each criterion.
- reasons: For each criterion, write at least two short sentences identifying visible evidence and explaining the score.
- comment: Give one observation per criterion, in rubric order. Separate entries with semicolons.
- short_suggestion: Give one specific improvement suggestion per criterion in the same order. Separate entries with semicolons.
- warm_cool_ratio: Label the estimated percentages of warm and cool colors.
- top_three_colors: Name the three dominant colors and give their estimated percentages.
- general_comment: Summarize the drawing in at least two sentences.

Treat color percentages as visual estimates.
```

## ICL_LEARNING_PROMPT

```text
Use the following 100 drawings to calibrate your scoring. References 001–050 are portraits and references 051–100 are landscapes. Each image is followed by a line labeled EXPERT GROUP SCORES with the same reference number.

Each line gives the mean scores of three independent experts for Composition, Space & Proportion, Color, and Line. Use the relationship between the drawings and these group scores to guide your assessment. Individual criterion scores are available only as predictions for the test drawing.

BEGIN REFERENCE IMAGES:
```

## EVALUATION_PROMPT

```text
TEST FILENAME: {test_name}
TEST TYPE: {test_genre}

Score the following test image using the 11 criteria in the system instruction and the labeled references above. Return its assessment as a single JSON object.
```
