# AI Matching & Recommendation Pipeline

## Pipeline Overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   STEP 1     │     │   STEP 2     │     │   STEP 3     │     │   STEP 4     │     │   STEP 5     │
│              │     │              │     │              │     │              │     │              │
│   FILTER     │────>│   SCORE      │────>│ GAP ANALYSIS │────>│   RANK       │────>│  EXPLAIN     │
│              │     │              │     │              │     │              │     │              │
│  Rule-based  │     │  Rule-based  │     │  LLM (cond)  │     │  Rule-based  │     │     LLM      │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
    ~0.1ms               ~0.5ms             ~3s (if fired)          ~0.1ms              ~3-5s
```

**LLM usage: 2 of 5 steps.** The other 3 are deterministic. This is deliberate — the pipeline's core logic (who matches whom and why) must be auditable, reproducible, and testable. The LLM handles what rules can't: semantic reasoning about edge cases and natural language generation.

---

## Step 1 — Filter (Rule-Based)

### What it does

Eliminates teachers who are obviously wrong. Two hard filters, applied in sequence:

1. **Subject match** — teacher's `subjects` list must intersect with the student's selected subjects
2. **Level match** — student's `current_level` must appear in teacher's `preferred_student_level`

### Input / Output

```
Input:   Student(subjects=["Math", "Physics"], level="beginner")
         All 10 teachers

Filter:  subjects ∩ teacher.subjects ≠ ∅  AND  level ∈ teacher.preferred_student_level

Output:  T001 (Math, Physics — beginner, intermediate)     ✓
         T002 (Programming, Math — intermediate, advanced)  ✗ level mismatch
         T004 (Physics, Chemistry — intermediate, advanced) ✗ level mismatch
         T005 (English, Math — beginner, intermediate)      ✓ (partial: Math only)
         T007 (Math, Chemistry — beginner, intermediate)    ✓ (partial: Math only)
         T008 (Physics, Programming — intermediate)         ✗ level mismatch
         ... remaining teachers: no subject overlap          ✗
         
Result:  3 candidates pass → proceed to Step 2
```

### Why rule-based, not LLM

**Subject matching is an enum equality check.** The UI constrains students to select from the same subject list teachers are tagged with (Math, Physics, Chemistry, English, Programming). There's no ambiguity to resolve — `"Math" == "Math"` doesn't need a language model. Level matching is the same: `"beginner" in ["beginner", "intermediate"]` is a set membership test.

An LLM here would cost ~$0.003/call, add 1-2 seconds of latency, and return the exact same result as a 3-line list comprehension — except non-deterministically. Using an LLM for enum comparison is like hiring a translator to compare two numbers.

**What would change this decision:** If subjects were free-text and students could type anything ("I want to learn calculus for machine learning"), you'd need NLP to map inputs to canonical subjects. But we eliminated that problem at the UI layer with constrained inputs, so the filter stays pure logic.

---

## Step 2 — Score (Rule-Based)

### What it does

Assigns a composite score (0-100) to each teacher that passed the filter. Five weighted factors:

```
SCORE = subject_coverage × 40
      + style_match      × 15
      + teacher_quality   × 30
      + experience        × 10
      + level_bonus       ×  5
                          ────
                      max: 100
```

### Scoring breakdown

| Factor | Weight | Calculation | Why this weight |
|--------|--------|-------------|-----------------|
| **Subject coverage** | 40 pts | `len(student_subjects ∩ teacher_subjects) / len(student_subjects)` | A teacher who covers 100% of a student's needs is fundamentally better than one who covers 50%. This is the strongest signal. |
| **Teacher quality** | 30 pts | Weighted blend of 5 metrics: `subject_knowledge × 0.30 + communication × 0.25 + patience × 0.20 + problem_solving × 0.15 + student_satisfaction × 0.10`. **Note:** `student_satisfaction` is on a 0-5 scale in the raw data — normalize to 0-100 first (`× 20`) before applying weights. All other scores are already 0-100. | Quality matters, but a high-quality Chemistry teacher is useless for a Math student — hence quality ranks below coverage. |
| **Style match** | 15 pts | Gradient: `1.0` if styles match, `0.4` if mismatched (any experienced teacher can adapt somewhat). Not binary — a mismatch is a penalty, not a disqualification. | A structured learner with an exploratory teacher creates friction, but not enough to discard an otherwise excellent teacher. A 9-point penalty (vs 15-point) reflects this. |
| **Experience** | 10 pts | `min(teacher.experience_years / 10, 1.0)` — diminishing returns, capped at 10yr | Experience helps but plateaus. A 12-year veteran isn't meaningfully better than a 10-year one. |
| **Level bonus** | 5 pts | `5.0` if `student.level in teacher.preferred_student_level`, else `0.0` | Already used as a hard filter in Step 1, but teachers who explicitly prefer the student's level get a small bump. |

### Concrete example — Student S001

Student: subjects=["Math", "Physics"], level="beginner", style="structured"

```
T001 (Sarah Mitchell):
  subject_coverage = 2/2 = 1.0            → 1.0 × 40 = 40.0
  style_match = structured == structured   → 1.0 × 15 = 15.0
  quality:
    satisfaction_normalized = 4.8 × 20 = 96  (convert 0-5 → 0-100)
    raw = 92×0.30 + 85×0.25 + 90×0.20 + 88×0.15 + 96×0.10 = 89.3
    normalized = 89.3 / 100 = 0.893        → 0.893 × 30 = 26.8
  experience = min(8/10, 1.0) = 0.8        → 0.8 × 10 = 8.0
  level_bonus = "beginner" in ["beginner","intermediate"] → 5.0
  TOTAL = 94.8

T005 (Olivia Bennett):
  subject_coverage = 1/2 = 0.5            → 0.5 × 40 = 20.0  (only Math, no Physics)
  style_match = structured == structured   → 1.0 × 15 = 15.0
  quality:
    satisfaction_normalized = 4.7 × 20 = 94
    raw = 84×0.30 + 91×0.25 + 93×0.20 + 79×0.15 + 94×0.10 = 87.55
    normalized = 87.55 / 100 = 0.876       → 0.876 × 30 = 26.3
  experience = min(4/10, 1.0) = 0.4        → 0.4 × 10 = 4.0
  level_bonus = 5.0
  TOTAL = 70.3

T007 (Jessica Harmon):
  subject_coverage = 1/2 = 0.5            → 0.5 × 40 = 20.0  (only Math, no Physics)
  style_match = structured == structured   → 1.0 × 15 = 15.0
  quality:
    satisfaction_normalized = 4.8 × 20 = 96
    raw = 88×0.30 + 89×0.25 + 92×0.20 + 85×0.15 + 96×0.10 = 89.35
    normalized = 89.35 / 100 = 0.894       → 0.894 × 30 = 26.8
  experience = min(9/10, 1.0) = 0.9        → 0.9 × 10 = 9.0
  level_bonus = 5.0
  TOTAL = 75.8
```

### Why rule-based, not LLM

**Scoring is the core business logic. It must be deterministic, auditable, and testable.**

If you use an LLM to score teachers, you get:
- **Non-determinism** — same input, different scores on different runs. You can't reproduce a recommendation to debug it.
- **Unauditable rankings** — a student asks "why was Teacher A ranked above Teacher B?" and the answer is "the LLM thought so." That's not an answer.
- **Untestable logic** — you can't write `assert score(teacher_A, student_X) > score(teacher_B, student_X)` if the scoring function is a black box.
- **No weight tuning** — with explicit weights, you can A/B test changes: "does increasing the style_match weight from 15 to 25 improve student satisfaction?" With an LLM, you can only change the prompt and hope.

A weighted scoring function is a transparent contract: "we value subject coverage most, quality second, style third." You can argue about the weights, measure their impact, and adjust them with data. You can't do any of that with an LLM.

**What would change this decision:** If the matching criteria became highly contextual — e.g., "this student has ADHD and needs a teacher with specific accommodations" or "this student previously had a bad experience with exploratory teaching" — a scoring function can't capture that nuance. At that point, you'd use the LLM to generate a contextual adjustment score and add it as a 6th factor in the weighted sum, not replace the entire function.

---

## Step 3 — Gap Analysis (LLM, Conditional)

### What it does

Handles two cases the rule-based pipeline can't:
1. **Zero filter results** — no teacher's subjects match the student's needs (e.g., Student S003 wants Japanese/Asian History)
2. **Low-confidence matches** — the filter returned results but the top score is below a threshold (e.g., 50/100)

The LLM receives all 10 teacher profiles and the student's full profile, then reasons about **transferable skills** — which teachers, despite not matching on subject, have pedagogical qualities that could partially serve this student.

### When it fires

```
if len(filtered_teachers) == 0:
    trigger = "no_match"
elif max(scores.values()) < CONFIDENCE_THRESHOLD:  # e.g., 50.0
    trigger = "low_confidence"
else:
    skip Step 3 entirely → proceed to Step 4
```

**Most students never hit this step.** For S001 (Math/Physics, beginner) and S002 (Programming/Math, beginner), the filter returns candidates and scores are healthy. Step 3 is skipped — zero LLM cost.

### Concrete example — Student S003 (no match)

Student S003: goals=["Japanese", "East Asian history"], level="beginner", style="structured"

Step 1 filter returns 0 teachers. Step 3 fires.

**LLM prompt:**

```
You are a teaching coordinator. A student needs a teacher, but no one in our system
teaches their requested subjects directly.

Student profile:
- Goals: Achieve conversational Japanese, study East Asian history for university entrance
- Weak areas: Japanese grammar, Kanji writing, Modern Asian history
- Level: beginner
- Preferred style: structured

Available teachers (full profiles):
[all 10 teacher JSON objects]

Identify which teachers have TRANSFERABLE skills that could partially help this student.
Consider:
- Language teaching methodology (Japanese is a language; English teachers have language pedagogy)
- Communication and patience scores (critical for beginners in unfamiliar subjects)
- Teaching style alignment with student preference
- Experience across multiple levels (adaptability signal)

For each plausible match, return:
{
  "teacher_id": "T0XX",
  "confidence": 0.0-1.0,
  "transferable_skills": ["specific skill 1", "specific skill 2"],
  "reasoning": "one sentence explaining why"
}

If no teacher is a reasonable match (all confidence < 0.2), return:
{"no_match": true, "message": "explanation for the student"}
```

**Expected LLM output:**

```json
[
  {
    "teacher_id": "T009",
    "confidence": 0.55,
    "transferable_skills": ["language pedagogy", "structured methodology", "all-level experience"],
    "reasoning": "Patricia Lawson teaches English (language teaching transfers to Japanese pedagogy), has the highest communication (97) and patience (95), is structured, and has 12 years across all levels."
  },
  {
    "teacher_id": "T003",
    "confidence": 0.40,
    "transferable_skills": ["patience with beginners", "structured approach", "communication skills"],
    "reasoning": "Emily Rhodes is structured, beginner-focused, with top patience (97) and communication (95) — ideal traits for a student starting from zero in a new subject."
  }
]
```

Teachers with `confidence > 0.3` proceed to Step 4, but they are **tagged as `match_type: "transferable"`** and kept in a separate list from direct matches. They are never mixed into the same ranked list as `match_type: "direct"` teachers — the two scales (weighted composite score vs LLM confidence) measure fundamentally different things and cannot be compared.

The frontend renders them differently:
- **Direct matches:** "Recommended teachers" — ranked by composite score
- **Transferable matches:** "Suggested based on transferable skills" — ranked by LLM confidence, shown with a disclaimer that no specialist is available for the requested subject

### Why LLM, not rule-based

**Transferable skill reasoning is a semantic judgment that no rule can express.**

How do you write a rule that says "an English teacher's language pedagogy transfers to Japanese teaching"? You can't — not without encoding every possible subject-to-subject transfer relationship, which is an unbounded problem. The LLM understands:

- English and Japanese are both languages → language teaching methodology transfers
- High patience + communication + beginner-focus → good for any student starting from zero
- 12 years across all levels → adaptable teacher, not locked to one subject's pedagogy

A rule-based system would need a hand-maintained matrix of subject transferability scores, which is both incomplete and brittle. The LLM handles this naturally because it understands the relationships between subjects, skills, and teaching contexts.

**Why not use LLM for ALL matches, not just edge cases?** Because for S001 (wants Math+Physics, T001 teaches Math+Physics), there's nothing to reason about. The match is obvious. Spending $0.01 and 3 seconds of latency to have an LLM confirm that a Math teacher can teach Math is waste. The LLM earns its cost only when the situation is ambiguous.

**What would change this decision:** If teacher profiles became rich enough (e.g., detailed skill taxonomies, past student outcome data, specialization tags), you could build a rule-based transferability system. But with the current data (5 subject tags, a bio, and 5 numeric scores), the LLM is the only thing that can reason about the semantic gap.

---

## Step 4 — Rank (Rule-Based)

### What it does

Sorts all candidates by score (descending) and takes the top 4: 1 best match + 3 alternatives.

```
Input:  [(T001, 94.8), (T007, 75.8), (T005, 70.3)]
Output: [T001, T007, T005]  — only 3 candidates, so all are included

Input:  [(T001, 94.8), (T007, 75.8), (T005, 70.3), (T002, 68.1), (T004, 62.0)]
Output: [T001, T007, T005, T002]  — top 4
```

If fewer than 4 candidates exist (like S001 above with 3), return all of them with a note.

### Why rule-based, not LLM

**This is a sort operation.** `sorted(candidates, key=lambda x: x.score, reverse=True)[:4]`. There is literally nothing for an LLM to add.

The argument for LLM re-ranking is: "maybe the LLM sees something the scoring function missed." But this creates a dangerous dynamic:

- If the LLM agrees with the scores → it wasted time and money confirming what we already knew
- If the LLM disagrees with the scores → either the scoring weights are wrong (fix them) or the LLM is hallucinating a preference (dangerous). Either way, the LLM re-ranking masks the root cause.

**The scoring function is the source of truth.** If it's wrong, fix the weights — don't add a second opinion layer that makes the system harder to debug and impossible to unit test.

---

## Step 5 — Explain (LLM)

### What it does

Generates a personalized, natural-language explanation for each of the top 4 (or fewer) matched teachers. One batched LLM call, not 4 separate calls.

### Why a single batched call

| Approach | LLM calls | Latency | Rate limit cost | Error surface |
|----------|-----------|---------|-----------------|---------------|
| 1 batched call | 1 | ~3-5s | 1 RPM | 1 retry target |
| 4 parallel calls | 4 | ~3-5s | 4 RPM | 4 retry targets |
| 4 sequential calls | 4 | ~12-20s | 4 RPM | 4 retry targets |

The batch wins on rate limit efficiency (critical at 1000 concurrent students), error handling simplicity, and it enables **comparative language** — "While Teacher A excels at full subject coverage, Teacher B offers stronger communication skills" — which reads better than 4 independent blurbs.

### LLM prompt

```
You are an AI coaching advisor generating personalized teacher recommendations.

Student profile:
- Name: {student.name}
- Goals: {student.learning_goals}
- Weak areas: {student.weak_areas}
- Level: {student.current_level}
- Preferred style: {student.preferred_learning_style}

Matched teachers (ranked best first):

1. {teacher_1.name}
   Subjects: {teacher_1.subjects} | Style: {teacher_1.style} | Experience: {teacher_1.experience_years}yr
   Scores: knowledge={scores.subject_knowledge}, communication={scores.communication},
           patience={scores.patience}, problem_solving={scores.problem_solving},
           satisfaction={scores.student_satisfaction}
   Bio: {teacher_1.bio}

2-4. [same format]

For each teacher, write 2-3 sentences that:
- Explain why THIS teacher is a strong match for THIS student's specific goals and weak areas
- Reference concrete teacher attributes (scores, style, experience) that address the student's needs
- Note any tradeoff the student should be aware of (e.g., "doesn't cover Physics, but...")

Return JSON:
[
  {"teacher_id": "T0XX", "rank": 1, "explanation": "..."},
  ...
]
```

**Why no scores in the prompt:** Passing the composite score (e.g., "95.8/100") anchors the LLM to rationalize the number rather than independently assess the match from attributes. If the scoring function has a bug that over-ranks a teacher, the LLM will still write a glowing paragraph because it was told the score is high. Without scores, the LLM explains based on raw attributes — and if its explanation contradicts the ranking, that's a useful signal that the scoring weights may need adjustment.

### Why LLM, not rule-based

**Natural language generation that ties specific student attributes to specific teacher attributes is exactly what LLMs are good at.**

A template-based approach would produce:

> "Sarah Mitchell is recommended because she teaches Math and Physics, has a structured teaching style, and has 8 years of experience."

That's technically correct but useless — it describes the teacher, not the match. It doesn't explain *why* her 92 subject knowledge and 90 patience specifically address this student's struggle with Algebra and Newton's Laws. It can't say "her step-by-step approach (from her bio) directly addresses your need to build confidence in Physics."

The LLM produces:

> "Sarah Mitchell is your strongest match. She specializes in breaking down complex Math and Physics concepts step by step — exactly the approach you need for mastering Algebra and Newton's Laws as a beginner. Her subject knowledge score of 92 combined with a patience rating of 90 means she's equipped to work at your pace without rushing past gaps. Her structured teaching style aligns with your preference."

This is the difference between a recommendation and an explanation. The template describes; the LLM connects.

**Reliability measures:**
1. **Structured output** — use the LLM API's tool use / function calling mode to enforce the JSON schema. This prevents malformed JSON from killing the entire batch.
2. **Retry once** — if the call fails (timeout, 500, malformed response), retry once with the same prompt.
3. **Template fallback** — if the retry also fails, fall back to template-based explanations built from teacher attributes. The student gets results immediately; the explanations are just less polished.

The template produces adequate output like: *"Sarah Mitchell teaches Math and Physics with a structured approach and 8 years of experience. Her patience rating (90) and focus on beginners align with your learning level."* Not great prose, but functional — the student never sees a spinner or an error.

**What would change this decision:** If you had hundreds of pre-written teacher descriptions per student archetype (e.g., "beginner Math student + structured teacher" → specific copy), you could serve those without an LLM. But maintaining that copy matrix for every student-teacher permutation is more expensive than the LLM call.

---

## Decision Summary

| Step | Approach | LLM cost per student | Justification |
|------|----------|---------------------|---------------|
| 1. Filter | **Rule-based** | $0 | Enum equality. A 3-line list comprehension. |
| 2. Score | **Rule-based** | $0 | Core business logic. Must be deterministic, auditable, and tunable. |
| 3. Gap Analysis | **LLM (conditional)** | $0 (normal) / ~$0.01 (edge case) | Semantic reasoning about transferable skills — no rule can express this. Only fires for no-match or low-confidence scenarios. |
| 4. Rank | **Rule-based** | $0 | A sort operation. Nothing to add. |
| 5. Explain | **LLM** | ~$0.01 | Natural language that connects student needs to teacher attributes. Templates describe; LLMs explain. |

**Total LLM cost per student:** ~$0.01 (normal path) to ~$0.02 (gap analysis path)

**The principle:** Use rules where the answer is computable. Use the LLM where the answer requires judgment or generation. Never use an LLM to confirm what a rule already decided.

---

## Pipeline Trace Diagram

```
Student S001 → Pipeline Start
│
├─ Step 1: FILTER (rule-based)
│  Input:  10 teachers, student subjects=["Math","Physics"], level="beginner"
│  Logic:  subject intersection + level membership
│  Output: [T001, T005, T007] — 3 candidates
│  Time:   <1ms
│
├─ Step 2: SCORE (rule-based)
│  Input:  3 candidates + student profile
│  Logic:  weighted composite (coverage×40 + quality×30 + style×15 + exp×10 + level×5)
│  Output: [(T001, 94.8), (T007, 75.8), (T005, 70.3)]
│  Time:   <1ms
│
├─ Step 3: GAP ANALYSIS — SKIPPED
│  Reason: filter returned 3 candidates, top score 94.8 > threshold
│  Time:   0ms
│
├─ Step 4: RANK (rule-based)
│  Input:  scored candidates
│  Logic:  sort desc, take top 4
│  Output: [T001 (best), T007 (alt 1), T005 (alt 2)] — only 3 available
│  Time:   <1ms
│
├─ Step 5: EXPLAIN (LLM)
│  Input:  3 ranked teachers + student profile
│  Logic:  single batched Claude API call
│  Output: 3 personalized explanations (JSON)
│  Time:   ~3-5s
│  Cost:   ~$0.01
│
└─ Pipeline Complete
   Total time: ~3-5s (dominated by LLM call)
   Total LLM calls: 1
   Result: best match T001 (94.8) + 2 alternatives with explanations
```

```
Student S002 → Pipeline Start
│
│  Student profile: goals=["Python and data science", "statistics for ML"]
│  UI selections: subjects=["Programming", "Math"], level="beginner", style="structured"
│  (Student selected "Math" to cover statistics, "Programming" for Python/data structures)
│
├─ Step 1: FILTER (rule-based)
│  Input:  10 teachers, subjects=["Programming","Math"], level="beginner"
│  Logic:  subject intersection + level membership
│  Output: [T005, T007] — 2 candidates
│          T001 (Math+Physics, beginner)  ✓ Math only → passes
│          T002 (Programming+Math, intermediate+advanced) ✗ level mismatch
│          T005 (English+Math, beginner+intermediate)     ✓ Math only → passes
│          T007 (Math+Chemistry, beginner+intermediate)   ✓ Math only → passes
│          T006 (Programming, advanced)                   ✗ level mismatch
│          T008 (Physics+Programming, intermediate)       ✗ level mismatch
│  Revised output: [T001, T005, T007] — 3 candidates, but NONE teach Programming
│  at beginner level. All matches are Math-only. Programming is unserved.
│  Time:   <1ms
│
├─ Step 2: SCORE (rule-based)
│  Input:  3 candidates + student profile
│  T001: coverage=1/2=0.5 (Math only), style=1.0, quality=0.893, exp=0.8, level=yes
│         TOTAL = 20.0 + 15.0 + 26.8 + 8.0 + 5.0 = 74.8
│  T007: coverage=1/2=0.5 (Math only), style=1.0, quality=0.894, exp=0.9, level=yes
│         TOTAL = 20.0 + 15.0 + 26.8 + 9.0 + 5.0 = 75.8
│  T005: coverage=1/2=0.5 (Math only), style=1.0, quality=0.876, exp=0.4, level=yes
│         TOTAL = 20.0 + 15.0 + 26.3 + 4.0 + 5.0 = 70.3
│  Time:   <1ms
│
├─ Step 3: GAP ANALYSIS — SKIPPED
│  Reason: 3 candidates exist, top score 75.8 > threshold (50)
│  NOTE: This is a weakness. All 3 teachers cover only Math (50% of student's
│  needs). No Programming teacher is available at beginner level. The pipeline
│  doesn't detect that an entire requested subject is uncovered.
│  Time:   0ms
│
├─ Step 4: RANK (rule-based)
│  Output: [T007 (best), T001 (alt 1), T005 (alt 2)]
│  Time:   <1ms
│
├─ Step 5: EXPLAIN (LLM)
│  Input:  3 ranked teachers + student profile
│  Output: 3 explanations — LLM should naturally note "covers Math/statistics
│          but you'll need a separate resource for Python/programming"
│  Time:   ~3-5s
│  Cost:   ~$0.01
│
└─ Pipeline Complete
   Total time: ~3-5s
   Total LLM calls: 1
   Result: 3 Math-focused alternatives. Programming gap noted in explanations.
   INSIGHT: The subject enum is too coarse. "Programming" spans Python basics
   to distributed systems. "Math" spans arithmetic to statistical learning.
   S002's real need (data science) sits between both categories.
```

```
Student S003 → Pipeline Start
│
├─ Step 1: FILTER (rule-based)
│  Input:  10 teachers, student subjects=["Japanese","History"], level="beginner"
│  Logic:  subject intersection + level membership
│  Output: [] — 0 candidates (no teacher offers Japanese or History)
│  Time:   <1ms
│
├─ Step 2: SCORE — SKIPPED (no candidates)
│
├─ Step 3: GAP ANALYSIS (LLM) — TRIGGERED
│  Trigger: 0 filter results
│  Input:   all 10 teacher profiles + student S003 profile
│  Logic:   LLM reasons about transferable teaching skills
│  Output:  [(T009, confidence=0.55), (T003, confidence=0.40)]
│  Time:    ~3s
│  Cost:    ~$0.01
│
├─ Step 4: RANK (rule-based)
│  Input:  gap analysis candidates mapped to scores
│  Logic:  sort by confidence desc, take top 4
│  Output: [T009 (best partial), T003 (alt 1)] — only 2, flagged as partial matches
│  Time:   <1ms
│
├─ Step 5: EXPLAIN (LLM)
│  Input:  2 partial-match teachers + student profile + "partial match" context
│  Logic:  single batched Claude API call, instructed to include disclaimer
│  Output: 2 explanations with "no specialist available" note
│  Time:   ~3-5s
│  Cost:   ~$0.01
│
└─ Pipeline Complete
   Total time: ~6-8s (2 LLM calls: gap analysis + explain)
   Total LLM calls: 2
   Result: 2 partial matches with disclaimer, no best match
```

---

## Known Limitations

### 1. No multi-teacher pairing

The pipeline always recommends individual teachers. If a student needs Math + Programming but no single teacher covers both, each candidate gets penalized to 50% subject coverage. The system can't suggest "T001 for Math AND T002 for Programming" as a complementary pair — even though that combination would give 100% coverage.

**Impact:** Students with multi-subject needs consistently get partial-match recommendations. The more subjects a student selects, the worse individual teacher scores become.

**Future fix:** After Step 4, if the best match has < 100% subject coverage, run a complementary search: find the highest-scoring teacher who covers the remaining subjects. Present as "Recommended pair" in the UI.

### 2. Subject enum granularity

As S002's trace reveals, the 5-subject enum (Math, Physics, Chemistry, English, Programming) is too coarse. "Statistics for ML" and "Python basics" are very different needs that both map to the same broad categories. A teacher who excels at algebra may not know statistics. A teacher who teaches system design doesn't help someone learning Python loops.

**Impact:** The filter passes teachers who technically match the subject enum but don't match the student's actual need. The scoring function can't distinguish within-subject specializations.

**Future fix:** Add sub-specialization tags to teacher profiles (e.g., Programming → ["Python", "Web Dev", "Data Structures"]) and allow students to select at both the subject and specialization level. The filter then matches on the finer-grained tags.

### 3. Gap analysis doesn't fire for partial subject coverage

The gap analysis trigger only fires when filter returns 0 results or the top score is below a threshold. But S002 shows a case where 3 candidates pass the filter (all via Math), none cover Programming, and the top score (75.8) is above the threshold. The LLM never gets a chance to flag that an entire requested subject is unserved.

**Impact:** Students whose needs are partially covered get confident-looking recommendations that quietly ignore the uncovered portion.

**Future fix:** Add a third trigger condition: if no candidate covers > 80% of the student's requested subjects, fire gap analysis even if scores are healthy. Alternatively, the Step 5 LLM prompt should always include the coverage fraction so it can explicitly flag gaps in its explanations.
