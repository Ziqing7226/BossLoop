# Skill: Review Adjudication

The due-process discipline for handling review issues and revising a reviewed manuscript: no review issue is accepted or dismissed silently — each is adjudicated first, and the revision edits the text without ever drifting the claims. Consumed by the Chief Engineer at the next-round transition (disposing of the panel's issues) and by the Researcher at the revision round (drift-guarded editing) of the Research Iteration Loop (see `research-iteration-loop/`); usable standalone on any reviewed text. Companion skills: [paper-writing.md](paper-writing.md) (how the revision itself is written), [research-integrity.md](research-integrity.md) (the verdict-time sweep — an honest "not verified" belongs to that sweep), [idea-evaluation.md](idea-evaluation.md) (proposal-level selection — three verdicts on *which proposal to commit*; this skill is issue-level: three verdicts on *what to do with one review issue* — the two never substitute for each other). The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**Adjudicate before editing.** A review issue accepted unexamined imports the reviewer's errors into the work; an issue dismissed unilaterally entrenches the author's own. Both failures are silent by default — the verdict record is the only defense. And within the revision itself, editing the prose is the reviser's right while editing the claim is a different failure class: a revision that softens, contradicts or strips the evidence from a load-bearing sentence has changed the work, not the wording.

## 1. The three-way verdict

Every substantive review issue ends in exactly one verdict before any disposition:

| Verdict | Meaning | Disposition |
|---|---|---|
| **valid-fixable** | Real, and closable by editing the existing text — no new experiment, no new data. | A minimal-diff task card carrying a **close criterion**: one concrete, checkable sentence the edit must satisfy. The criterion is set at adjudication, not at intake — an issue without one is not yet adjudicated. |
| **author-required** | Closing it needs new experiments, data, or a research judgment outside text-editing. | Ruled by the Chief on the boss's verbatim intent — never settled by rewording, never silently shelved: approve an experiment-response or extra card, shelve, or narrow, with the ruling and its reason recorded in the ledger and the evaluation report's autonomous-decision list. An empirical gap rides the failure triage (`idea-flawed`, re-scope); a misread rides the escalations channel (`misunderstanding`). Only what the boss alone can do (accounts, data, resources) reaches the boss as a decision item. Nobody but the author of the research decides a research question. |
| **invalid-drop** | The reviewer misread the manuscript, or proposed a change that should not be taken. | Dropped **on record**: the rebuttal cites the exact archived artifact or manuscript passage that settles it, and it stands only after the independent recheck (§2). |

Routing keeps the verdict cheap where it can be: mechanical and minor items (typos, formatting, wording polish) take the fast path — folded into a one-line digest with counts, never silently dropped; only substantive issues get the full verdict. Corroboration cuts the other way: the same issue raised independently by several reviewers is a strong-consensus charge — it never gets an easier pass, and it triggers the recall recheck (§4) before disposition. An empirical critique — one about numbers, experiments or evidence — is closed only by evidence, never by wording alone.

## 2. The independent recheck (no unilateral dismissal)

A drop verdict is the highest-frequency failure point in issue handling: the author of the work defends it with natural confidence. So a dismissal is never unilateral — the issue and the rebuttal evidence face one independent recheck by a perspective that took no part in writing the rebuttal (in the loop: a reviewer-model view or the next round's fresh eyes; standalone: any independent reader). A recheck that overturns the rebuttal sends the issue back to adjudication. Disagreement resolves through discussion, then an override that is logged — never a silent dismissal, and never a silent acceptance either.

## 3. The drift guard (the four-state meaning audit)

The revision is bounded by the claims, not by the word count:

1. **Freeze the anchors.** Before editing, freeze the exact wording of the manuscript's load-bearing claim sentences — the motivation sentence, the gap sentence, the contribution sentence, the headline finding (the types are a checklist, not a quota: freeze what actually exists, never invent an anchor). The frozen text is the revision's baseline.
2. **The four-state audit.** After editing, each affected frozen anchor gets exactly one verdict:

   | Verdict | Meaning | Action |
   |---|---|---|
   | `holds` | still true and still supported by the current text | pass |
   | `weakened` | the anchor's commitment is softened (weaker wording or weaker support) | roll back the causing edit |
   | `contradicted` | the current text directly conflicts with the anchor | roll back the causing edit |
   | `now-unsupported` | the anchor is still stated, but the evidence that backed it was edited away | roll back the causing edit |

   `weakened` and `now-unsupported` are kept separate — a softened promise and a promise whose support vanished are different failures needing different calls. What rolls back is the edit that caused the drift, never the anchor itself; a rolled-back edit is queued for an explicit decision, not retried quietly.
3. **Cumulative baseline.** Drift is judged against the revision-start baseline, not against the previous draft — small drifts that each pass a single pass in isolation are still caught against the baseline.
4. **Judge meaning, not wording.** The audit judges meaning, not surface text: a faithful heavy rewrite still `holds`. Never inflate a faithful edit into drift, never wave a real one through, and name the exact current text that caused any non-holds verdict.
5. **The revision is verdict-bound.** Only valid-fixable issues are applied; author-required items are not solved by rewording; internal records (verdicts, logs, back-translations) never enter the reviewed text. The reviser records every audit verdict in the ledger, and the loop's next-round fresh review is the independent backstop on the reviser's own audit.

## 4. Recall and honest degradation

- **Recall, both directions.** Before edits are applied, the dropped issues are rechecked once — a wrongly-dropped issue is revived into adjudication. Before a strong-consensus major is disposed of, it is rechecked once too — consensus is not evidence against collective misjudgment.
- **Honest degradation.** A check that cannot actually run reports exactly that: which checks could not be completed, the result recorded as "not verified" — never a fabricated pass. An input that cannot be processed (a format, a missing toolchain) is named unsupported with the alternative path, never silently degraded. This is the research-integrity rule applied to the review loop itself: a "verified" with no corresponding check is a hallucinated result.

## 5. Who runs this and how it fails

- **The Chief Engineer runs the three-way verdict on every panel issue at the next-round transition; the Researcher runs the drift guard over its own revision.** The ledger records each issue's verdict: an issue disposed of without a recorded verdict was never adjudicated; a drop whose rebuttal cites no artifact contradicts the record; an author-required item with no trace anywhere is a shelved decision, which is a finding.
- Failure classes, per the loop's triage: a silent shelving or an evidence-free drop is `implementation-bug` (enters the fix flow); a dropped issue whose flaw later reproduces reopens through the normal fix flow and the record gains one reversal line — the drop was a misjudgment, not a lie; a faithful edit inflated into drift (or a real drift waved through) is likewise `implementation-bug`.

---

*Distilled from [Spark-To-Paper-Skills/paperjury](https://github.com/Spark-To-Paper-Skills/paperjury) (MIT) and rewritten domain-neutral for this collection, 2026-11. The three-way verdict (valid-fixable / author-required / invalid-drop), the close criterion, the frozen-anchor four-state meaning audit (`holds` / `weakened` / `contradicted` / `now-unsupported`), the recall recheck and the honest-degradation rule follow that source — whose anchoring mechanism itself credits [PaperSpine](https://github.com/WUBING2023/PaperSpine)'s logic-transfer audit; the lightweight independent recheck (in place of its two-sided trial with juries and quorum rules), the routing digest and the ledger and failure-triage integration are this collection's own.*
