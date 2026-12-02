# Skill: Idea Evaluation

The pre-commitment discipline for research proposals: a proposal that dies in evaluation costs one paragraph, while a proposal that dies mid-run costs rounds of engineering — so candidate proposals are selected with the same care their experiments will be. Consumed by the Chief Engineer of the Research Iteration Loop every time the proposal portfolio is re-selected (see `research-iteration-loop/`); usable standalone. Companion skills: [experiment-discipline.md](experiment-discipline.md) (what a committed proposal must satisfy before any code runs, and how the run itself is kept honest — this skill decides *which* proposals get committed), [research-integrity.md](research-integrity.md) (the verdict-time sweep), [paper-search.md](paper-search.md) (the retrieval that grounds the novelty audit). The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**Evaluation runs before commitment, and the audit runs before the scoring.** A weakness found in a paragraph is free; the same weakness found after implementation is paid in rounds. And within the evaluation itself, the fatal-flaws audit comes first — once a critical flaw exists, dimension scores are decoration on a rejection.

## 1. The one-sentence story

Restate the proposal in one sentence — what object it acts on, what it changes, and for whom. A proposal that cannot be stated in one sentence is not yet a proposal: sharpen it before evaluating, never score a fog. Name its claim type while restating: a new problem, a new mechanism, or a new setting for a known mechanism.

## 2. The fatal-flaws audit (early gate)

A fatal flaw is conservative by definition: observable in the proposal as stated, not fixable by stronger baselines or better writing alone, and the first thing an informed reviewer flags. At most two are listed — a longer list means the direction itself is wrong and the answer is a pivot, not a fix. Audit before scoring; score only what survives.

| # | Flaw | Detection question |
|---|---|---|
| F1 | Dominated by the closest existing work | What does this add over the single closest prior work — nameable in one sentence? |
| F2 | Outlet mismatch | Does the contribution's type appear in the target outlet's most recent strong output? |
| F3 | Baseline is not the real baseline | Is the comparison target the strongest known result as of now, not a year-old one? |
| F4 | No compelling motivation | If solved tomorrow, who outside the subfield benefits, and how much? |
| F5 | Executor mismatch | Can the run's remaining budget and deployed capability actually complete it? (§4) |
| F6 | Unverifiable claim | Which experiment, producing which result, would prove the main claim — and is it in scope? |
| F7 | Resource blocker | Is every required data, tool or access actually available within the run? |
| F8 | Overly ambitious scope | Count the promised contributions — more than a handful, or spanning distinct paper types? |
| F9 | A solution hunting for a problem | Was the problem met in practice, or did a favorite technique go looking for one? |
| F10 | No failure case considered | Name two modes in which the method fails; none named = overclaiming. |

Severity: **critical** — indefensible within the run's budget; **major** — needs dedicated work to defend; **minor** — fixable in passing. Two majors together escalate to critical. Any critical flaw short-circuits the evaluation: verdict now (reject and pivot), with the flaw stated — no dimension scores, no probing, no feasibility table.

**Ground the novelty flaw (F1) in real retrieval whenever retrieval is possible** (the Scout's survey, a search tool, the paper-search skill): derive two or three keyword groups from the proposal, name the closest published works, and state for each which axis differs — the object acted on, the mechanism, the input granularity, or the problem setting. A similar title never establishes duplication; duplication requires failing to find even one differing axis. "Not found" proves nothing: report "no directly overlapping work retrieved under these keywords"; with no retrieval capability, label the novelty judgment "unverified; literature check required" — the loop's Reference Reader settles it at the completion round.

## 3. The five-dimension value test

Score each dimension 1–10, starting at 5 with movement justified — never scored from intuition:

| Dimension | Question | Typical entries |
|---|---|---|
| **Higher** | Does it raise the ceiling of effectiveness or accuracy? | information or feedback the current method ignores; error-driven root-cause analysis |
| **Faster** | Does it cut time, compute or latency? | caching and experience reuse; parallelization and decoupling; early exit and dynamic routing |
| **Stronger** | Does it survive noise, faults and shifted conditions? | tolerance and recovery design; decoupled representation for transfer |
| **Cheaper** | Does it cut data, annotation or solution cost? | automated synthesis of training material; active selection of what is worth labeling; distillation to a cheaper executor |
| **Broader** | Does it transplant across domains, or unify scattered special cases? | cross-domain transplantation of a mature idea; one framework unifying a family of tasks |

Scoring discipline — three rules:

1. **Two kinds of grounds move a score, both labeled**: measured results (quote them), or a mechanism argument that holds up — labeled "mechanism-based, not yet confirmed by data". A solid, untested mechanism can reach 8–9 with that label plus a named validation experiment; do not systematically cap untested ideas. A dimension with neither stays at 5.
2. **Peripheral-factor suspicion caps the dimension**: when a plausible gain may come from routing, post-processing, a stronger base executor or favorable samples, cap the score until an ablation isolates the core mechanism (the claim map's discriminative-evidence rule).
3. **Concentrate the story on the two or three highest-ceiling dimensions** — the paper's contribution is stated where the proposal is actually strong, not everywhere at once.

## 4. Lifecycle and capability matching

A proposal is only as good as its fit to the executor's real budget. For the loop, the budget is concrete: the remaining rounds, the model tiers deployed, the accessible data and compute, and the engineering skill on hand. Map the proposal's honest end-to-end duration (build, experiments, writing, revision) against it; a proposal whose lifecycle exceeds the remaining run is a mismatch flag, not an inspiration. Recovery is ordered: narrow the scope → reframe the claim type → hand a card to a specialist role → pivot. Never keep a mismatched proposal on hope.

## 5. The refuted-premise rule (the highest-risk case)

If data already in hand — the run's own archived artifacts included — show the core mechanism matched or beaten by a baseline, an ablation or a simple control, the central claim is close to falsified. That is a **refuted premise**, locking this version of the proposal to reject-and-pivot: the refuted metric must not headline the story, no defense is written for it, no optimistic threshold is invented to let it pass, and it is never described as "a few more runs away from holding". A mechanism that was built and then lost is a premise that must change — not a gap more effort fills. The rule fires only when data have beaten the mechanism, never when the mechanism is merely untested: an untested idea takes the other path — a mechanism-based score plus a named validation experiment (§3). Do not use this rule to kill promising untested work.

## 6. Verdicts and who runs this

- **The Chief Engineer runs the audit on every portfolio re-selection.** Each candidate gets the one-sentence story, the fatal-flaws audit, the five-dimension scores on named evidence and the budget match, ending in one of three verdicts: **pursue now** (two or more dimensions at 8+, no critical flaw, budget green), **adjust scope first** (weak dimensions or fixable flaws, with the adjustment stated), or **reject and pivot** (a critical flaw, the refuted-premise rule, or an indefensible mismatch). High scores that are mechanism-based carry "worth pursuing, pending the validation experiment" — and that experiment is named among the proposal's first three actions. A candidate whose text is unchanged since a passed audit and whose four evidence sources (the latest reviews, the tester verdicts, the ledger rows, the novelty scan) have gained no new entry about it — the carry-forward's own trace line not counting — carries that verdict forward (one ledger line, citing the round); a changed candidate, a new entry about it, or doubt re-triggers the full audit.
- The re-selection's ledger line records the verdict and, for every dropped proposal, the flaw named — a proposal dropped without a named flaw was never evaluated; a proposal kept despite a critical flaw without an evidence-backed rebuttal contradicts the record.
- An audit the Chief skipped is a finding, classed by the loop's failure triage: a scored-but-unaudited selection lands `implementation-bug` class; a doomed proposal that consumed rounds escalates as `idea-flawed` — re-scope toward the unsolved gap, never tune away.

---

*Distilled from [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) (the idea-evaluator skill, CC BY-NC-SA 4.0) and rewritten domain-neutral for this collection, 2026-11. The five-dimension value test, the ten canonical fatal flaws, the audit-before-scoring order, the refuted-premise rule and the three-verdict output follow that source; the wording, the run-budget matching and the ledger and failure-triage integration are this collection's own.*
