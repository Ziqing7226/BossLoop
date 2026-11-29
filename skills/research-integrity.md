# Skill: Research Integrity

The seven-mode failure-mode sweep for research runs built by AI agents. Consumed by the Test Engineer of the Research Iteration Loop at every verification (see `research-iteration-loop/`); usable standalone. Companion skills: [paper-search.md](paper-search.md) (the citation gate this skill sweeps in Mode 2), [paper-writing.md](paper-writing.md) (how the draft under sweep is written), [math-proof.md](math-proof.md) (the machine-checked subset of the claims). The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**These failures look like competent work.** A hallucinated result reads exactly like a real one; a shortcut-relying result reads exactly like a genuine generalization; a methods section describing runs that never happened reads exactly like a faithful account. Roundtrip tests, coverage thresholds and mechanical gates cannot separate them — the numbers are plausible, the prose is polished, every part works. The defense is **enumeration**: at every verification, each of the seven modes is **explicitly ruled out with evidence, or flagged**. A mode neither ruled out nor flagged means the sweep did not run, and the verdict verifies nothing.

## 1. The seven modes

| # | Mode | One-line test |
|---|---|---|
| 1 | Implementation bug passing self-review | every reported number comes from a clean run of the code as it actually is |
| 2 | Hallucinated citation | every citation exists in the source of record and says what the citing sentence claims |
| 3 | Hallucinated result | every claimed result recomputes from archived artifacts of an actual run |
| 4 | Shortcut reliance | the claimed mechanism survives removing or bypassing it |
| 5 | Bug reframed as an insight | every "surprise" has a mechanism-level explanation, not a narrative one |
| 6 | Methodology fabrication | the methods text matches the configuration that actually ran |
| 7 | Frame-lock | the framing decision would still be made with what is known now |

### Mode 1 — Implementation bug passing self-review

An off-by-one, a wrong variable, a silent type coercion, an unhandled empty case — the analysis or experiment code runs to completion and produces numerically plausible but scientifically wrong output, which the self-review accepts because nothing looks "obviously" wrong.

- For every reported number: does a saved, complete run log exist — exit code 0, zero warnings — produced by the code **as it is right now**? A number with no surviving clean log is flagged.
- Are any effect sizes suspiciously round (exactly 0.5, exactly 2× the baseline, exactly zero variance across repetitions)? A constant leaking through a broken pipeline produces suspiciously round numbers.
- Do the uncertainty estimates actually vary across conditions, or are they suspiciously identical?

### Mode 2 — Hallucinated citation

A reference that does not exist, or exists but is miscited (wrong year, wrong venue, wrong authors), or is attributed a finding it does not contain. The last variant is the dangerous one: a real reference deployed to support a claim the reference does not actually make.

- Every citation entering the survey is confirmed in a professional database first, whatever its origin — the standing gate of [paper-search.md](paper-search.md) §7–8; the sweep re-asks it for this round's newly added citations.
- For each citation, does the cited work actually support the sentence it is attached to — not a neighboring claim, not a survey's classification of it?

### Mode 3 — Hallucinated result

A result that corresponds to no actual run: a number averaged differently than claimed, read off a crashed run, or invented to match the narrative. The claim→evidence map is this mode's standing infrastructure — the sweep asks whether it actually catches the class here.

- For every claim of the form "improves by X%" or "outperforms the baseline by Z": do the raw numbers exist, and does the claimed number recompute from them?
- Does each results table match an archived data artifact?
- Does "repeated N times" match the actual number of run records?

### Mode 4 — Shortcut reliance

The reported result is real, but it was achieved by exploiting a spurious path rather than the claimed mechanism — a leak in the data setup, a confound the setup fails to control, an evaluation artifact that rewards the wrong thing.

- Does an ablation or control exist that rules out the most obvious spurious path — the gain must survive removing or bypassing the claimed mechanism (the claim map's discriminative-evidence rule; the sweep asks whether this round's mechanism claims all carry it)?
- Does the ablation section ablate the claimed mechanism itself, or only incidental settings?
- Is the baseline strong enough that beating it requires the proposed mechanism, not just more of whatever was added?

### Mode 5 — Bug reframed as an insight

An unexpected result caused by a defect is woven into the narrative as a novel finding — the draft claims a discovery where reality has a malfunction. This mode is the compound failure: a bug (Mode 1) plus narrative seduction, and the paper reads *more* interesting than the bug-free version would have.

- Every surprise marker in the draft ("surprisingly", "unexpectedly", "counterintuitively", "contrary to our hypothesis") is checked: is there a mechanism-level reason or prior literature that would have predicted the opposite? An unexplained surprise may be a defect wearing a story.
- Did the surprising result appear on the first run, or only after many debugging iterations? First-run surprises are the high-risk class.
- Has it been reproduced from scratch in a fresh environment?

### Mode 6 — Methodology fabrication

The methods section describes settings, sample sizes, splits or procedures that are not what actually ran — a plausible reconstruction of what a reasonable version of the experiment *would* look like, drifting from what happened.

- Every number in the methods text (sizes, settings, splits, durations) appears in the actual run configuration or log.
- Does the methods text describe any step that no code or log can point to?
- Does it use the past tense for procedures that never ran?

### Mode 7 — Frame-lock

A wrong commitment made early — question framing, method choice, setup direction — that later stages cannot back out of because they are structurally downstream of it. The work ends up well-executed but answering the wrong question.

- Knowing what the run knows now, would the framing decision still be made the same way?
- Do the draft or the ledger say "in hindsight" or "we realized later"? Those phrases are frame-lock tells.
- Is the current work structurally downstream of an early commitment that newer evidence contradicts? The re-scope decision belongs to the Chief — the sweep only flags the lock.

## 2. Who rules out what, when

- **The Test Engineer runs the sweep at every verification**, on this round's draft, numbers, code and run logs; each mode's outcome — ruled out (with the evidence named) or flagged — goes into the verdict.
- The sweep complements, never replaces: the claim→evidence map (Mode 3's infrastructure), the discriminative-evidence rule (Mode 4's), the citation gate (Mode 2's). Its value is asking each of them, mode by mode, whether this round's artifacts actually got caught.

## 3. What a flag does

- A flagged mode is a finding, classed by the loop's failure triage: Modes 1, 3, 5, 6 are implementation-bug class (the idea is not implicated); Mode 4 lands where the evidence puts it — implementation-bug when the setup leaks, idea-flawed when the mechanism itself exploits; Mode 7 escalates as an open question when it implicates the requirement's own framing.
- A flag never blocks the round by itself: the finding rides the normal fix flow (measured fix / evidence-backed rebuttal / re-scope / report), like any other finding.

---

*Distilled from the failure modes Lu et al. (2026, "Towards end-to-end automation of AI research", *Nature* 651:914–919) enumerated in The AI Scientist's own Limitations section, as operationalized into a blocking integrity checklist by [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) (`academic-pipeline/references/ai_research_failure_modes.md`) and rewritten domain-neutral for this collection, 2026-11. Modes 1–7 map one-to-one onto that source's taxonomy; the detection questions are this collection's own wording.*
