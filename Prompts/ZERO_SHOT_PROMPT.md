# Children's drawing assessment: zero-shot prompt

## Prompt structure and input order

Each drawing is assessed independently in a single user message. The message contains one test image and the text below. It includes no demonstration drawings, expert scores, or earlier assessments.

1. Supply the test drawing as the first item.
2. Append the evaluation text as the second item. Replace `__DRAWING_TYPE__` with `Portrait` or `Landscape` and `{filename}` with the original filename. The text contains the scoring rubric, followed by the filename and the JSON response instructions.

The API response contains one JSON object for the test drawing.

## Evaluation text

````text
# Children's Drawing Aesthetic Assessment – Zero-Shot Rubric-Based Evaluation

You are an experienced art teacher specializing in children's visual arts and aesthetic assessment. Using your visual analysis capabilities, independently evaluate the children's drawings I upload.

This evaluation follows a **zero-shot, criterion-based assessment approach**.

Evaluate each drawing directly and independently according to the predefined evaluation criteria below. Base all scores, observations, and explanations exclusively on the visible characteristics of the drawing.

Maintain consistent scoring standards across all drawings and evaluation batches.

## Input

- One test drawing supplied with this request.
- Drawing type: __DRAWING_TYPE__.

## General Scoring Rules

Evaluate every drawing visually, based solely on what is visible in the image.

Score each of the following 11 criteria on a **0–10 scale**:

- **0–3:** Poor.
- **4–6:** Average.
- **7–10:** Good to Excellent.

Apply the appropriate Portrait or Landscape rules. Allow for stylization in children's drawings when judging realism.

Each criterion must be scored independently according to its defined indicators and scoring ranges.

Do not compare a drawing against reference examples, previously evaluated drawings, or external expert scores.

Do not adjust scores to match a predetermined distribution or assumed expert expectations.

Use the same criteria, thresholds, and scoring logic consistently for all drawings.

Do not invent scores for images that cannot be accessed.

## Evaluation Criteria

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

## Evaluation Procedure

For each uploaded drawing:

1. **Visual inspection:** Identify the main objects, spatial arrangement, colors, line characteristics, and coloring quality based exclusively on visible image content.
2. **Independent scoring:** Evaluate all 11 criteria separately using their predefined scoring descriptions.
3. **Evidence-based justification:** Assign each score based on observable characteristics that correspond to the criterion's scoring range.
4. **Consistency verification:** Check that scores and explanations are logically consistent with the rubric and that similar observable characteristics are assessed using the same standards.
5. **Result documentation:** Record the scores, comments, improvement suggestions, estimated color proportions, and individual scoring explanations.

Do not perform in-context learning, reference-based calibration, few-shot comparison, or score adjustment based on previously evaluated drawings.

## Important Instructions

1. Evaluate only the test images I upload.
2. Apply the same scoring criteria and scale to all drawings.
3. Use the exact original filename for every drawing.
4. Do not use reference images, example scores, expert scores, or previously evaluated drawings to calibrate or determine scores.
5. Do not invent inaccessible images or unsupported visual details.
6. Report missing or unreadable images.
7. Use English for all scores, comments, suggestions, and explanations.
8. Do not change the scoring criteria or output structure between batches.
9. Do not use in-context learning, few-shot demonstrations, or reference-based score calibration.
10. Base each numerical score strictly on the observed characteristics of the drawing and the corresponding criterion definitions.
11. Maintain assessment consistency without adjusting scores based on the performance or score distribution of other drawings.
12. Do not infer hidden details, artistic intentions, or visual elements that are not observable in the image.

## Final Task

**Now visually examine the uploaded test drawing using the predefined zero-shot rubric-based evaluation criteria. Independently assign scores for all 11 criteria, provide evidence-based explanations, and return the assessment in the JSON format specified below.**


Current test drawing filename (metadata only): {filename}

## JSON response format

Return raw JSON without a Markdown fence or surrounding text.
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
````
