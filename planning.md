# TakeMeter Planning Document
## Love Island US Season 7 Discourse Classifier

---

## 1. Community Choice

**Community:** r/LoveIslandUSA (Love Island US Season 7 subreddit)

**Why this community:** Love Island US Season 7 has an extremely active fan base that produces high volumes of opinion-driven text. Unlike news communities where posts tend to be informational, Love Island discourse is almost entirely reaction and opinion — which makes it ideal for a classification task. The community naturally produces three very distinct types of posts: structured arguments about contestant strategy, bold unsupported opinions, and raw emotional reactions to episode moments. These distinctions are meaningful to people in the community — regulars actively call out "bad takes" vs "real analysis," making the labels grounded in actual community norms rather than invented categories.

---

## 2. Label Taxonomy

### `analysis`
**Definition:** The post makes a structured point about a contestant's strategy, social dynamics, or game behavior, backed by specific observations from the show.

**Example 1:**
> "Rob is playing a long game — he's been staying neutral in every argument and both sides still trust him. That's intentional."

**Example 2:**
> "Hannah keeps picking guys who are already coupled up. She's not here for love, she's here for drama and airtime."

---

### `hot_take`
**Definition:** A bold, confident opinion stated without supporting reasoning — the post asserts a claim but does not argue for it.

**Example 1:**
> "Kordell is the most boring contestant Love Island has ever had. Full stop."

**Example 2:**
> "Serena is going to win. I just know it."

---

### `reaction`
**Definition:** An immediate emotional response to something that happened in an episode — expressing a feeling in the moment rather than making an argument.

**Example 1:**
> "WAIT THEY ACTUALLY DUMPED AARON?? I'm sick."

**Example 2:**
> "I literally screamed at that recoupling. My heart is pounding."

---

## 3. Hard Edge Cases

**The core ambiguous case:** Posts that make an observation about a contestant's behavior but frame it as an accusation rather than an argument.

**Example:**
> "Of course Jeremiah picked Miyaé, he always goes for whoever makes him look good on camera. So fake."

This could be `analysis` (pattern observation about behavior) or `hot_take` (unsupported accusation).

**Decision rule:** If the post references specific, verifiable moments from the show as evidence → `analysis`. If the observation is used to intensify an opinion rather than reason through it, with no specific episode evidence → `hot_take`. The Jeremiah post above has no specific moments cited, just a general feeling → `hot_take`.

**Second edge case:** Short emotional posts that also contain a mild opinion.
> "Ugh I hate this couple so much"

Is this `reaction` (emotional) or `hot_take` (opinion)? 

**Decision rule:** If the post is primarily expressing a feeling triggered by something on screen with no structured claim → `reaction`. A `hot_take` requires an actual claim about a person or situation, not just an expression of displeasure.

---

## 4. Data Collection Plan

**Source:** r/LoveIslandUSA on Reddit — post titles, post bodies, and top-level comments from Season 7 episode threads and discussion threads.

**Target distribution:**
- `analysis`: ~70 examples (35%)
- `hot_take`: ~80 examples (40%)
- `reaction`: ~50 examples (25%)

**Why these numbers:** Hot takes are the most common post type in fan communities so I expect more naturally. Analysis posts are rarer and may require deliberately seeking out discussion threads rather than episode reaction threads.

**If a label is underrepresented:** If after 150 examples I have fewer than 40 of any label, I will specifically seek out thread types that produce that label — for example, "Who do you think will win?" threads for hot_takes, or "weekly strategy discussion" threads for analysis.

**Collection method:** Manual copy-paste from Reddit into a CSV file with columns: text, label, notes.

---

## 5. Evaluation Metrics

**Primary metric:** Per-class F1 score for each of the three labels.

**Why not just accuracy:** Accuracy alone is misleading if the dataset is imbalanced. If 60% of my examples are `hot_take`, a model that predicts `hot_take` every single time gets 60% accuracy while being completely useless. F1 score balances precision and recall per class, so I can see whether the model is actually learning each distinction or just defaulting to the majority class.

**Secondary metric:** Confusion matrix — to see which specific label pairs the model confuses most. This is more actionable than overall accuracy because it tells me exactly which boundary the model hasn't learned.

**Baseline comparison:** I will run Groq's llama-3.3-70b-versatile zero-shot on the same test set and compare both models' accuracy and per-class F1. This tells me whether fine-tuning actually helped.

---

## 6. Definition of Success

**Minimum threshold for "useful":** Per-class F1 ≥ 0.65 for all three labels on the test set.

**Why 0.65:** Given only 200 training examples and a subjective task, perfect scores are unrealistic and would suggest overfitting. A 0.65 F1 across all classes means the model is genuinely learning all three distinctions, not just the easy ones.

**What would make it genuinely deployable:** Per-class F1 ≥ 0.75 across all labels, and meaningfully outperforming the zero-shot baseline. If the fine-tuned model barely beats Groq with no training, fine-tuning didn't add much value.

**Failure condition:** If any single label has F1 < 0.40, the classifier is not reliable enough to use — that boundary wasn't learned.

---

## 7. AI Tool Plan

### Label stress-testing
I will give Claude my label definitions and edge case descriptions and ask it to generate 10 posts that sit exactly at the boundary between two labels. If I can't classify them cleanly using my own rules, I need to tighten the definitions before annotating 200 examples.

### Annotation assistance
I may use an LLM to pre-label batches of 20–30 examples by providing my label definitions and asking for one label per post. I will review and correct every single pre-assigned label myself — no bulk acceptance. Any examples that were pre-labeled will be disclosed in the AI usage section of the README.

### Failure analysis
After fine-tuning, I will paste all misclassified test examples into Claude and ask it to identify common patterns — similar length, sarcasm, specific label pairs, ambiguous framing. I will then verify those patterns myself by re-reading the examples before including them in my evaluation report.

---

*Document created before data collection began. Will be updated before starting any stretch features.*
