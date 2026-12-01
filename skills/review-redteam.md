# Skill: Review Red-team

The pre-verdict review form — how criticism is generated so a review is fair, evidence-bound and actionable before any verdict acts on it. It exists because criticism fails at generation time, silently: an unanchored complaint cannot be checked, so it either stalls the loop as noise or survives on rhetoric; an unfair critique — the kind review guidelines explicitly ban — burns a revision round chasing a non-defect; a polish item graded as fatal scares the plan into a needless rewrite while the real substantive flaw hides behind it. Consumed by the Editor (every reviewer brief carries this form) and the Researcher (the revision plan orders the adjudicated fixes) of the Research Iteration Loop (see `research-iteration-loop/`); usable standalone. Companion skills: [review-adjudication.md](review-adjudication.md) (the disposition side — this skill governs how issues are generated, that one governs how the loop rules on them and revises without drift), [paper-writing.md](paper-writing.md) (the draft under review), [paper-extraction.md](paper-extraction.md) (the evidence captures a reader's review cites). The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**No criticism without provenance, no verdict on an ungraded criticism.** Every issue names where in the draft it lives and what grade it carries; a review that cannot do both is noise dressed as rigor.

## 1. The evidence contract

- Every issue is pinned to the draft: `[section / figure / table / line / "short quote ≤15 words"]` — a direct short quote is the strongest pin and is preferred.
- Two honest states for what cannot be pinned: **missing** — the thing a sound work should have is absent (the absence is itself a finding); **unlocated** — the reviewer suspects a problem but cannot find the text (mark it; never dress it as located).
- The iron rule: an unpinned criticism does not enter the review. Padding the list with invented issues is forbidden — "no substantive issue found in this dimension" is a legitimate, respected answer.

## 2. The fairness firewall

- Before an issue is raised it passes a named blacklist of illegitimate critiques — the moves review guidelines explicitly ban. Standing members: novelty charged without a specific citation; not beating the current state of the art; the method being too simple; "the authors could have run experiment X"; a declared limitation read as a defect; the topic being too niche; the language or dataset not matching one's own preference.
- A hit is deleted or downgraded to a non-blocking suggestion with the reason noted — it never stands as a rejection point.
- Harsh and fair coexist; only fair harshness survives adjudication. The firewall is the line between rigor and heckling.

## 3. Three-color grading

Every issue carries exactly one grade, and grades are never swapped:

- 🔴 **substance** — the thing itself does not hold (a claim-needed baseline missing, a confounder, a conclusion past its evidence): the fix is new evidence, a method change, or a retracted claim — possibly beyond the current budget.
- 🟡 **misread-risk** — the thing holds but the writing triggers a reviewer (an overreaching selling point, a key clarification buried in an appendix, notation that invites misreading): the fix is a rewrite, moving the clarification forward, one sentence blocking the gun.
- 🟢 **polish** — presentation only (figure size, notation drift, typos): fixed in passing.

The expensive mistake runs both ways: a 🟡 dressed up as 🔴 scares the plan into a needless rewrite; a 🔴 powdered down to 🟢 lets the real defect slip past the deadline.

## 4. The adversarial panel

- Reviewers keep their disagreements: divergent scores and stances are the healthy state, and a unanimous panel usually means the red team was not hard enough.
- A consensus issue — independently raised by several reviewers — is the most dangerous one and tops the list.
- The advocate reviewer is the calibrator: what even the panel's champion cannot praise is truly weak.
- Any predicted outcome is explicitly marked **simulated, never a verdict** — it lowers the odds of being blindsided and decides nothing; the human gate stays human.

## 5. The fix list

- All valid issues are deduplicated and ordered by **impact × cost**: impact reads the aggregate's decisive factors and consensus, never a single loud voice; cost is honest across three tiers — `fixable in this pass` / `needs new experiments` / `can only go to the limitations buffer` (with the overclaim retracted in the same edit).
- **Labeling a two-week new experiment as a quick edit is the plan's most fatal failure.** The feasibility label is checked against the budget, not estimated to fit it.

## 6. Who runs this, when

The Editor carries this form into every reviewer brief, and the panel's reviews are its output; the Researcher's revision plan consumes the adjudicated issues in the §5 order. Gate failures surface like any unverifiable assertion: an unpinned criticism, an ungraded issue, a firewall hit standing as a rejection point, a swapped grade, a feasibility label that reality contradicts — each is a finding to fix, never a stylistic preference.

---

*Distilled from the paper-redteam skill of [xf686/Meet-Reviewer-2](https://github.com/xf686/Meet-Reviewer-2) — the evidence contract with its missing/unlocated dual states, the fairness firewall of named illegitimate critiques (the ACL H1–H17 list), the three-color weakness grading, the adversarial panel with preserved disagreement and the simulated-never-a-verdict label, and the impact × cost fix list with three-tier feasibility honesty — rewritten domain-neutral for this collection, 2026-12. The upstream's calibration from 2,956 public ICLR 2024 reviews travels only as motivation for the firewall, together with its own declared limitations (keyword-classified, single venue-year, correlation not causation — never cited as precise measurements); the data itself stays upstream.*
