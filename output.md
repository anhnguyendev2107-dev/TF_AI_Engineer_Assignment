# Pipeline Output

Pipeline executed against `new_students.json` (3 students) and `teachers.json` (10 teachers).

---

## Student S001 — "Understand core Math concepts, build confidence in Physics"

### Pipeline Trace

```
S001 → Pipeline Start
│  Student: age=15, subjects=["Math","Physics"], level=beginner, style=structured
│  Weak areas: Algebra, Geometry, Newton's Laws
│
├─ STEP 1: FILTER (rule-based) ─────────────────────────────────────────────
│  Input:  10 teachers
│  Logic:  teacher.subjects ∩ ["Math","Physics"] ≠ ∅  AND  "beginner" ∈ teacher.preferred_student_level
│
│  T001 Sarah Mitchell    Math, Physics     beginner, intermediate   ✓ PASS
│  T002 James Carter      Programming, Math intermediate, advanced   ✗ level mismatch
│  T003 Emily Rhodes      English, Chemistry beginner               ✗ subject mismatch
│  T004 Daniel Foster     Physics, Chemistry intermediate, advanced  ✗ level mismatch
│  T005 Olivia Bennett    English, Math     beginner, intermediate   ✓ PASS (Math only)
│  T006 Ryan Holloway     Programming       advanced                 ✗ subject mismatch
│  T007 Jessica Harmon    Math, Chemistry   beginner, intermediate   ✓ PASS (Math only)
│  T008 Marcus Webb       Physics, Programming intermediate          ✗ level mismatch
│  T009 Patricia Lawson   English           beginner, intermediate, advanced  ✗ subject mismatch
│  T010 Nathan Cross      Chemistry, Math   intermediate, advanced   ✗ level mismatch
│
│  Output: [T001, T005, T007] — 3 candidates
│  Time:   <1ms
│
├─ STEP 2: SCORE (rule-based) ──────────────────────────────────────────────
│  Input:  3 candidates + student profile
│  Weights: coverage×40 + style×15 + quality×30 + experience×10 + level×5
│
│  T001 (Sarah Mitchell):
│    subject_coverage = |{Math,Physics} ∩ {Math,Physics}| / 2 = 1.0    → 40.0
│    style_match      = structured == structured → 1.0                  → 15.0
│    quality          = (92×.30 + 85×.25 + 90×.20 + 88×.15 + 96×.10)
│                        [satisfaction: 4.8 × 20 = 96]
│                      = 89.65 / 100 = 0.897                           → 26.9
│    experience       = min(8/10, 1.0) = 0.8                           →  8.0
│    level_bonus      = "beginner" ∈ ["beginner","intermediate"]        →  5.0
│    TOTAL = 94.9
│
│  T007 (Jessica Harmon):
│    subject_coverage = |{Math}| / 2 = 0.5                             → 20.0
│    style_match      = structured == structured → 1.0                  → 15.0
│    quality          = (88×.30 + 89×.25 + 92×.20 + 85×.15 + 96×.10)
│                      = 89.40 / 100 = 0.894                           → 26.8
│    experience       = min(9/10, 1.0) = 0.9                           →  9.0
│    level_bonus      = 5.0                                             →  5.0
│    TOTAL = 75.8
│
│  T005 (Olivia Bennett):
│    subject_coverage = |{Math}| / 2 = 0.5                             → 20.0
│    style_match      = structured == structured → 1.0                  → 15.0
│    quality          = (84×.30 + 91×.25 + 93×.20 + 79×.15 + 94×.10)
│                      = 87.80 / 100 = 0.878                           → 26.3
│    experience       = min(4/10, 1.0) = 0.4                           →  4.0
│    level_bonus      = 5.0                                             →  5.0
│    TOTAL = 70.3
│
│  Output: [(T001, 94.9), (T007, 75.8), (T005, 70.3)]
│  Time:   <1ms
│
├─ STEP 3: GAP ANALYSIS — SKIPPED
│  Reason: 3 candidates, top score 94.9 > threshold (50)
│
├─ STEP 4: RANK (rule-based) ───────────────────────────────────────────────
│  Input:  scored candidates
│  Output: #1 T001 (94.9)  #2 T007 (75.8)  #3 T005 (70.3)
│  Note:   Only 3 candidates available (need 4 for 1 best + 3 alternatives)
│  Time:   <1ms
│
├─ STEP 5: EXPLAIN (LLM) ──────────────────────────────────────────────────
│  Input:  3 ranked teachers + student profile
│  Model:  Claude Sonnet (single batched call)
│  Time:   ~3-5s
│  Cost:   ~$0.01
│
└─ Pipeline Complete
   Total time: ~3-5s | LLM calls: 1 | Match type: direct
```

### Final Selection

| Rank | Teacher | Score | Subjects | Coverage |
|------|---------|-------|----------|----------|
| **#1 Best Match** | **T001 — Sarah Mitchell** | **94.9** | Math, Physics | 100% (2/2) |
| #2 Alternative | T007 — Jessica Harmon | 75.8 | Math, Chemistry | 50% (1/2) |
| #3 Alternative | T005 — Olivia Bennett | 70.3 | English, Math | 50% (1/2) |

### Explanations

**#1 — Sarah Mitchell (94.9/100)**

Sarah Mitchell is the clear best match for you. She's the only teacher who covers both of your target subjects — Math and Physics — which is why she leads by a wide margin. Her bio says she "specialises in breaking down complex Math and Physics concepts step by step," which directly addresses your weak areas in Algebra, Geometry, and Newton's Laws. As a beginner who prefers structured learning, you'll benefit from her methodical approach: her patience score of 90 means she'll work at your pace without rushing past gaps, and her subject knowledge of 92 ensures accuracy as concepts build on each other. With 8 years of experience teaching beginners and intermediates, she's seen students in your exact position many times.

**#2 — Jessica Harmon (75.8/100)**

Jessica is a strong alternative for your Math needs specifically. She's structured and methodical — her bio emphasizes "helping students build a strong foundation before moving on," which is exactly what you need for Algebra and Geometry. Her patience (92) and communication (89) scores are excellent for a beginner. The tradeoff: she doesn't teach Physics, so she can't help with Newton's Laws. If your primary struggle is Math and you can find Physics support elsewhere, Jessica is an excellent choice. Her 9 years of experience give her a slight edge in knowing where beginners commonly get stuck.

**#3 — Olivia Bennett (70.3/100)**

Olivia covers your Math needs and brings the highest patience score (93) of all three candidates — she's described as "warm and encouraging, great at building student confidence from scratch," which directly addresses your goal of building confidence. Her communication score (91) is the best among your matches, meaning she's skilled at making concepts click. Like Jessica, the tradeoff is no Physics coverage. With 4 years of experience she's less seasoned than your other options, but her focus on beginners and her nurturing style may be exactly what you need if confidence is the bigger barrier than content.

---

## Student S002 — "Learn Python and data science, understand statistics for ML"

### Pipeline Trace

```
S002 → Pipeline Start
│  Student: age=19, subjects=["Programming","Math"], level=beginner, style=structured
│  Weak areas: Python basics, Statistics, Data structures
│  Note: Student selected "Programming" (for Python/data structures) and "Math" (for statistics)
│        from the UI dropdown. These are the closest enum matches.
│
├─ STEP 1: FILTER (rule-based) ─────────────────────────────────────────────
│  Input:  10 teachers
│  Logic:  teacher.subjects ∩ ["Programming","Math"] ≠ ∅  AND  "beginner" ∈ teacher.preferred_student_level
│
│  T001 Sarah Mitchell    Math, Physics     beginner, intermediate   ✓ PASS (Math)
│  T002 James Carter      Programming, Math intermediate, advanced   ✗ level mismatch
│  T003 Emily Rhodes      English, Chemistry beginner               ✗ subject mismatch
│  T004 Daniel Foster     Physics, Chemistry intermediate, advanced  ✗ subject mismatch
│  T005 Olivia Bennett    English, Math     beginner, intermediate   ✓ PASS (Math)
│  T006 Ryan Holloway     Programming       advanced                 ✗ level mismatch
│  T007 Jessica Harmon    Math, Chemistry   beginner, intermediate   ✓ PASS (Math)
│  T008 Marcus Webb       Physics, Programming intermediate          ✗ level mismatch
│  T009 Patricia Lawson   English           beginner, intermediate, advanced  ✗ subject mismatch
│  T010 Nathan Cross      Chemistry, Math   intermediate, advanced   ✗ level mismatch
│
│  Output: [T001, T005, T007] — 3 candidates
│  ⚠ WARNING: All 3 candidates match on Math only. No Programming teacher
│    accepts beginners. T002 (Programming+Math) and T006 (Programming) both
│    require intermediate/advanced. The student's Python needs are UNSERVED.
│  Time:   <1ms
│
├─ STEP 2: SCORE (rule-based) ──────────────────────────────────────────────
│  Input:  3 candidates + student profile
│
│  T007 (Jessica Harmon):
│    subject_coverage = |{Math}| / |{Programming,Math}| = 1/2 = 0.5   → 20.0
│    style_match      = structured == structured → 1.0                  → 15.0
│    quality          = 89.40 / 100 = 0.894                            → 26.8
│    experience       = min(9/10, 1.0) = 0.9                           →  9.0
│    level_bonus      = 5.0                                             →  5.0
│    TOTAL = 75.8
│
│  T001 (Sarah Mitchell):
│    subject_coverage = |{Math}| / |{Programming,Math}| = 1/2 = 0.5   → 20.0
│    style_match      = structured == structured → 1.0                  → 15.0
│    quality          = 89.65 / 100 = 0.897                            → 26.9
│    experience       = min(8/10, 1.0) = 0.8                           →  8.0
│    level_bonus      = 5.0                                             →  5.0
│    TOTAL = 74.9
│
│  T005 (Olivia Bennett):
│    subject_coverage = |{Math}| / |{Programming,Math}| = 1/2 = 0.5   → 20.0
│    style_match      = structured == structured → 1.0                  → 15.0
│    quality          = 87.80 / 100 = 0.878                            → 26.3
│    experience       = min(4/10, 1.0) = 0.4                           →  4.0
│    level_bonus      = 5.0                                             →  5.0
│    TOTAL = 70.3
│
│  Output: [(T007, 75.8), (T001, 74.9), (T005, 70.3)]
│  Time:   <1ms
│
├─ STEP 3: GAP ANALYSIS — SKIPPED
│  Reason: 3 candidates, top score 75.8 > threshold (50)
│  ⚠ NOTE: This is a known limitation. All candidates cover only 50% of the
│    student's subjects (Math but not Programming). The gap analysis should
│    ideally fire here to flag the unserved Programming need.
│
├─ STEP 4: RANK (rule-based) ───────────────────────────────────────────────
│  Output: #1 T007 (75.8)  #2 T001 (74.9)  #3 T005 (70.3)
│  Time:   <1ms
│
├─ STEP 5: EXPLAIN (LLM) ──────────────────────────────────────────────────
│  Input:  3 ranked teachers + student profile
│  Model:  Claude Sonnet (single batched call)
│  Instruction: flag the uncovered Programming subject in each explanation
│  Time:   ~3-5s
│  Cost:   ~$0.01
│
└─ Pipeline Complete
   Total time: ~3-5s | LLM calls: 1 | Match type: direct (partial coverage)
```

### Final Selection

| Rank | Teacher | Score | Subjects | Coverage |
|------|---------|-------|----------|----------|
| **#1 Best Match** | **T007 — Jessica Harmon** | **75.8** | Math, Chemistry | 50% (1/2) |
| #2 Alternative | T001 — Sarah Mitchell | 74.9 | Math, Physics | 50% (1/2) |
| #3 Alternative | T005 — Olivia Bennett | 70.3 | English, Math | 50% (1/2) |

> **Coverage gap:** No teacher in the system teaches Programming at beginner level. T002 (James Carter) covers Programming + Math but only accepts intermediate/advanced students. T006 (Ryan Holloway) is a Programming expert but only takes advanced students. The recommendations below cover the Math/Statistics side of your goals only.

### Explanations

**#1 — Jessica Harmon (75.8/100)**

Jessica is your best available match for the statistics and mathematical foundations side of your data science goals. She's structured and methodical — "helps students build a strong foundation before moving on" — which is critical for statistics, where skipping fundamentals leads to confusion later. Her patience (92) and communication (89) make her well-suited for a beginner tackling abstract statistical concepts for the first time. With 9 years of experience, she knows how to scaffold difficult material. **The tradeoff:** she doesn't teach Programming, so she can't help with Python or data structures. You'll need a separate resource for the coding side of your data science path — consider James Carter (T002) once you've progressed to intermediate level.

**#2 — Sarah Mitchell (74.9/100)**

Sarah is a close alternative to Jessica, scoring just 0.9 points behind. Her slightly higher subject knowledge (92 vs 88) gives her an edge if you need deeper mathematical rigor — particularly useful if your statistics goals extend into probability theory and linear algebra for ML. She's also structured and beginner-friendly. Her Physics background, while not directly relevant to your goals, signals comfort with applied mathematics, which overlaps with how statistics is used in data science. **Same tradeoff as Jessica:** no Programming coverage. She's a strong choice if you value depth of mathematical knowledge over the methodical pacing Jessica offers.

**#3 — Olivia Bennett (70.3/100)**

Olivia is the most communication-focused option (91) and excels at building confidence from scratch — her bio literally says "great at building student confidence." If your main anxiety is feeling overwhelmed by the jump into statistics and ML, Olivia's nurturing approach could be the right foundation. She's less experienced (4 years) and has lower subject knowledge (84) than the other two, which is why she ranks third — for advanced statistical concepts, you may outgrow her faster. **Same coverage gap:** no Programming. She's the right pick if your biggest barrier is confidence rather than content depth.

---

## Student S003 — "Achieve conversational Japanese, study East Asian history"

### Pipeline Trace

```
S003 → Pipeline Start
│  Student: age=22, subjects=[], level=beginner, style=structured
│  Weak areas: Japanese grammar, Kanji writing, Modern Asian history
│  Goals: Conversational Japanese, East Asian history for university entrance
│  ⚠ EDGE CASE: No subjects in our system match Japanese or History.
│    The UI subject dropdown (Math, Physics, Chemistry, English, Programming)
│    has no applicable option. Student submits with empty subject selection.
│
├─ STEP 1: FILTER (rule-based) ─────────────────────────────────────────────
│  Input:  10 teachers
│  Logic:  teacher.subjects ∩ [] = ∅ for ALL teachers
│
│  All 10 teachers: ✗ no subject intersection possible
│
│  Output: [] — 0 candidates
│  Time:   <1ms
│
├─ STEP 2: SCORE — SKIPPED (no candidates to score)
│
├─ STEP 3: GAP ANALYSIS (LLM) — TRIGGERED ─────────────────────────────────
│  Trigger: 0 filter results
│  Input:   all 10 teacher profiles + student S003 profile
│  Model:   Claude Sonnet
│  Prompt:  "Identify teachers with TRANSFERABLE skills for a student wanting
│            Japanese language and East Asian history. Consider language
│            pedagogy, communication, patience, style alignment, adaptability."
│
│  LLM Response:
│  ┌──────────────────────────────────────────────────────────────────────┐
│  │  T009 (Patricia Lawson)    confidence: 0.55                         │
│  │  Transferable: language pedagogy, structured methodology,           │
│  │                all-level experience (12yr), communication (97),     │
│  │                patience (95)                                        │
│  │  Reasoning: English is a language — language teaching methodology   │
│  │  (grammar instruction, vocabulary building, progressive complexity) │
│  │  transfers to Japanese pedagogy. Highest communication + patience   │
│  │  in the system. Structured style matches student preference.        │
│  │  Teaches all levels, suggesting high adaptability.                  │
│  ├──────────────────────────────────────────────────────────────────────┤
│  │  T003 (Emily Rhodes)      confidence: 0.40                         │
│  │  Transferable: beginner specialist, structured approach,            │
│  │                patience (97), communication (95)                    │
│  │  Reasoning: While not a language specialist, her focus on beginners │
│  │  and nurturing approach ("patient and nurturing, excellent for      │
│  │  students new to a subject") makes her well-suited for a student   │
│  │  starting from absolute zero. Patience is the highest in the       │
│  │  system (97). Structured style matches.                            │
│  ├──────────────────────────────────────────────────────────────────────┤
│  │  All other teachers: confidence < 0.3 (filtered out)               │
│  │  T005 (0.25) — structured + patient but no language connection     │
│  │  T001 (0.15) — STEM focus, no transferable language/humanities     │
│  │  T002-T010 remaining: exploratory style or STEM-locked             │
│  └──────────────────────────────────────────────────────────────────────┘
│
│  Output: [(T009, 0.55), (T003, 0.40)] — tagged as match_type: "transferable"
│  Time:   ~3s
│  Cost:   ~$0.01
│
├─ STEP 4: RANK (rule-based) ───────────────────────────────────────────────
│  Input:  gap analysis candidates, sorted by confidence
│  Output: #1 T009 (conf 0.55)  #2 T003 (conf 0.40)
│  Note:   Only 2 transferable matches. Flagged as partial — not direct subject matches.
│  Time:   <1ms
│
├─ STEP 5: EXPLAIN (LLM) ──────────────────────────────────────────────────
│  Input:  2 partial-match teachers + student profile + "transferable match" context
│  Model:  Claude Sonnet (single batched call)
│  Instruction: include disclaimer about no specialist availability
│  Time:   ~3-5s
│  Cost:   ~$0.01
│
└─ Pipeline Complete
   Total time: ~6-8s | LLM calls: 2 | Match type: transferable (no direct match)
```

### Final Selection

| Rank | Teacher | Confidence | Subjects (actual) | Match Type |
|------|---------|-----------|-------------------|------------|
| **#1 Best Partial** | **T009 — Patricia Lawson** | **0.55** | English | Transferable |
| #2 Alternative | T003 — Emily Rhodes | 0.40 | English, Chemistry | Transferable |

> **No specialist available.** Our system does not currently offer Japanese language or East Asian history teachers. The recommendations below are based on transferable teaching skills — these teachers have the pedagogical qualities (language teaching methodology, patience, structured approach) most likely to help, but they are not subject-matter experts in your requested areas. We recommend also seeking a dedicated Japanese/History tutor.

### Explanations

**#1 — Patricia Lawson (confidence: 0.55) — Transferable Match**

Patricia is the strongest partial match in our system, though we want to be upfront: she teaches English, not Japanese. The reason she's recommended is that language teaching methodology transfers across languages — grammar instruction, vocabulary building, progressive complexity scaffolding, and conversational practice techniques are pedagogical skills, not language-specific ones. Patricia has 12 years of experience teaching English across all levels (beginner through advanced), giving her the broadest adaptability range of any teacher in our system. Her communication score (97) and patience score (95) are critical for a beginner tackling a completely new language from zero — you need a teacher who can explain concepts multiple ways and stay patient through the slow early stages. Her structured style matches your preference, and her bio confirms a "track record across all levels and ages." **The honest limitation:** she has no Japanese language knowledge. She can help you build learning habits, practice discipline, and apply structured language acquisition techniques — but for Japanese-specific content (Kanji, grammar rules, pronunciation), you'll need a specialist.

**#2 — Emily Rhodes (confidence: 0.40) — Transferable Match**

Emily's strength is specifically in teaching beginners. Her bio — "patient and nurturing, excellent for students new to a subject" — describes exactly the disposition you need when starting Japanese and Asian history from scratch. She holds the highest patience score in the system (97) and the second-highest communication (95). She teaches English and Chemistry, which seems unrelated to your goals, but the underlying skill — taking students who know nothing about a topic and building their knowledge systematically — is the transferable asset. Her structured approach aligns with your preference. **Compared to Patricia:** Emily is stronger on raw patience and beginner focus, but has less experience (10yr vs 12yr) and teaches fewer levels, suggesting less adaptability to your needs as you progress. She also lacks the language-teaching-specific methodology that makes Patricia the top recommendation. **Same limitation applies:** no Japanese or history expertise. Emily is the right choice if you value maximum patience and a gentle onboarding over language teaching methodology.

---

## Pipeline Summary

```
┌──────────┬─────────────────┬────────────────┬───────────┬──────────┬─────────────┐
│ Student  │ Best Match      │ Score/Conf     │ Coverage  │ LLM Calls│ Match Type  │
├──────────┼─────────────────┼────────────────┼───────────┼──────────┼─────────────┤
│ S001     │ T001 Sarah M.   │ 94.9/100       │ 100% (2/2)│ 1        │ Direct      │
│ S002     │ T007 Jessica H. │ 75.8/100       │  50% (1/2)│ 1        │ Direct      │
│ S003     │ T009 Patricia L.│ conf 0.55      │   0% (0/0)│ 2        │ Transferable│
└──────────┴─────────────────┴────────────────┴───────────┴──────────┴─────────────┘

Total pipeline runs:   3
Total LLM calls:       4 (3 explanation batches + 1 gap analysis)
Total estimated cost:  ~$0.04
Total estimated time:  ~12-18s (sequential) or ~6-8s (parallel)
```

### Key Observations

1. **S001 is the clean case** — full subject coverage, clear #1, strong score separation (94.9 vs 75.8). The pipeline works exactly as designed.

2. **S002 exposes a coverage gap** — no Programming teacher accepts beginners. All 3 recommendations are Math-only (50% coverage). The pipeline doesn't flag this aggressively enough because the gap analysis threshold (top score > 50) isn't triggered. The LLM explanations compensate by noting the gap and suggesting T002 (James Carter) as a future option once the student reaches intermediate level.

3. **S003 validates the gap analysis path** — zero direct matches triggers the LLM, which correctly identifies language teaching methodology as the strongest transferable skill. The result is honest: "these are partial matches, seek a specialist." This is better than returning nothing or confidently recommending a Physics teacher.
