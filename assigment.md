# AI Coaching Recommendation System — Assignment

## Context

**Phase 1 — Build the pipeline**

Our platform currently has **10 teachers** (see `teachers.json`). Each teacher has:
- A **profile** (subjects, teaching style, experience)
- A **skill evaluation scoring metrics** (e.g. Math: 92, Communication: 78)

When **new students register** (see `new_students.json`), they provide their learning goals and weak areas.

**Goal:** Automatically find the **best-match teacher**, plus **3 alternatives** for the new students with an explanation for each match.

The pipeline should **utilize LLM** where it adds value.


**Phase 2 — Expose the pipeline to the world**

Once the pipeline is in place, the next step is making it accessible:
- **Expose an API** so external systems or clients can trigger the recommendation pipeline
- **Implement a UI** where a student can input their information and receive recommendations

**Remember**: The UI triggers the pipeline via the API, but the pipeline runs **in the background**

---

## Time expectation

**< 45 minutes** for the full assignment including the recording.

---

## Deliverables

| File | Content |
|------|---------|
| `architecture.md` | System architecture diagram + component overview |
| `ai-pipeline.md` | AI matching & recommendation pipeline — explicitly justify why you chose LLM vs. rule-based at each step |
| `implementation-plan.md` | Implementation plan (see section below) |
| `output.md` | Pipeline trace, final selection + LLM-generated explanations (see section below) |
| `screen-recording.md` | Loom or Google Drive link + timestamped summary (see section below) |


### `output.md`

Run the pipeline against `new_student.json` and `teachers.json` and produce:

- **Pipeline trace** — an ASCII diagram + each step taken (filtering, scoring, LLM calls) with inputs and outputs shown
- **Final selection** — best match + 3 alternatives, clearly ranked
- **Explanations** — one LLM-generated explanation per selected teacher, tied to specific student and teacher data


### `implementation-plan.md`

Cover your approach to the following:

- **Concurrency** — if 100 or 1,000 students trigger the pipeline simultaneously, how does your system keep up?
- **External API constraints** — third-party services have limits. What are the limits and how does your pipeline stay resilient under pressure?
- **Data freshness** — teacher profiles and scores change over time; how do you make sure recommendations don't go stale?
- **Evaluation** — how do you know the recommendations are actually good?

### `screen-recording.md`

```
Recording

**Link:** <Loom or Google Drive URL>

Summary

| Time | Section | Summary |
|------|---------|---------|
| 00:00 – 05:00 | Overview & approach | Brief walkthrough of how the candidate interpreted the problem and planned their approach |
| 05:00 – 15:00 | Architecture design | How the candidate designed the system — components, data flow, async pipeline |
| 15:00 – 25:00 | AI pipeline design | Which steps use LLM vs. rule-based logic and why |
| 25:00 – 35:00 | Implementation plan | How the system handles concurrency, API limits, data freshness, and evaluation |
| 35:00 – 45:00 | Pipeline output | Walking through the pipeline trace and the final teacher recommendations |
```

---

## Notes

- **No code required**
- **Record your screen for the full duration of the assignment** and submit a `screen-recording.md` using the format below
- Use any AI tool you're comfortable with: Cursor, Codepilot, Claude Code, ...
