# Skill: Survey Operations

The execution-time discipline for systematic surveys — the process side of literature investigation, governing a multi-stage survey *after* the search strategy is chosen (the retrieval method itself lives in [paper-search.md](paper-search.md)). It exists because survey failures look like finished surveys: a synthesis written from titles and abstracts reads smoothly and is wrong about the field; a "novel" declared after one query is a coin flip wearing a citation; a stage skipped is invisible in the final report — only its absence shows up later as a weak link. Consumed by the Scout and the Reference Reader of the Research Iteration Loop (see `research-iteration-loop/`); usable standalone. Companion skills: [paper-search.md](paper-search.md) (how to search — this skill governs how the survey *advances*), [paper-extraction.md](paper-extraction.md) (how each full-text read lands on disk), [research-integrity.md](research-integrity.md) (the verdict-time sweep), [idea-evaluation.md](idea-evaluation.md) (the proposal-side novelty audit this skill's loop grounds). The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**A stage is done when its artifacts exist on disk and pass the gate — not when the agent feels it is done.** Every skipped stage is invisible immediately and expensive later: a synthesis built on abstracts only, a novelty claim rested on one query, a report that cites a preprint as if peer-reviewed. The gate makes progress falsifiable — artifacts or it did not happen. The roles may differ per stage — one role plans and retrieves, another triages, others read in parallel — the gates bind the artifacts, never who wrote them.

## 1. Phase gates (staged advance)

A systematic survey advances in stages, and only through them. The canonical staging:

| Stage | Produce | Why it is its own stage |
|---|---|---|
| 1. Frontier scan | latest sweep of the most recent period — what is trending | the newest work frames the question; done first or the survey answers a stale question |
| 2. Landscape survey | broad multi-source sweep, deduplicated into one paper database, clustered by theme | recall stage — breadth here is what makes depth later cheap |
| 3. Deep dive | full-text reading with structured notes (§2) | the only stage where the survey actually *reads*; without it every later stage is abstracts wearing a costume |
| 4. Implementation ecosystem | code/data/tooling landscape tied to the papers | grounding: what actually runs, what it needs, what exists to reuse |
| 5. Synthesis | taxonomy, comparison, gap analysis — built from stage-3 notes | requires the deep dive's knowledge; cannot precede it |
| 6. Report | assembled from all prior stage artifacts | cites specific stage-3 findings, never floating impressions |

Gate rules, all hard:

- **Artifacts on disk are the gate.** Stage N is complete only when its named artifacts exist and pass that stage's threshold. No artifact, no advance — a claim that a stage is done without its artifacts is a failed claim, and the loop treats it like any unverifiable assertion.
- **Thresholds are written before the stage starts**, sized to the survey at hand (papers to survey, notes to read, implementations to cover) — a threshold declared after seeing the results is not a threshold, it is a rationalization.
- **No skipping, no merging, no abstract-only shortcuts.** Jumping the deep dive to write the synthesis, collapsing stages into one pass, or drafting the report from titles and abstracts are each named violations — the commonest way a survey looks finished and isn't.
- **Close each stage with a checkpoint line**: artifacts written, threshold met — then proceed. On a resume, the artifacts double as the survey's own checkpoint: reread them, continue from the open stage, never replay closed stages from memory.
- Every stage writes to disk immediately as it runs (incremental saves), so an interruption costs one stage, not the survey.

## 2. The deep-reading line

Reading is the survey's only source of field knowledge, and abstracts are not reading:

- **Structured notes, minimum fields** — per paper read in full: the problem it attacks, its contributions, its method, its experiments, its limitations, and its connection to the other papers (and to the survey's own project). A note missing the method or experiments field is not a reading note — it is an abstract paraphrase with formatting. The note is the analysis side of the capture form ([paper-extraction.md](paper-extraction.md)): it lives beside the read's raw capture, never inside it.
- **Abstract-level summaries do not count as deep reading.** A synthesis section traceable only to titles/abstracts is written into the report labelled as such — or not written at all. (Broad-survey skimming of abstract+intro+conclusion is the legitimate *light* mode from paper-search §1 — the line is that it never feeds a synthesis dressed as deep reading.)
- **Selection before reading**: the set of papers to be read in full is written down with the reason each was picked, before reading starts — a rationale written afterwards hides what the reading actually relied on.
- Synthesis weight follows reading depth: peer-reviewed, fully-read results outrank preprint, abstract-level impressions (§3 orders the sources themselves).

## 3. Source tiers and the preprint marker

Peer review is a quality signal the survey spends deliberately, not automatically:

- **Tier order**: peer-reviewed conference papers first; then peer-reviewed journals; then workshop papers (lower bar, still reviewed); then highly cited preprints; then fresh preprints last. The survey cites down the tiers — never up.
- **Legitimate preprint uses**: very recent results not yet peer-reviewed (marked at the citation), supplementary evidence alongside peer-reviewed work, survey-type preprints (useful for maps of the field). Every citation of a non-peer-reviewed source carries the status marker (e.g. `(preprint)`) — an unmarked preprint citation is a finding, not a style slip.
- **Synthesis weighting**: where sources disagree, peer-reviewed findings outweigh preprints; a contradiction that only preprints support is reported as unresolved, not settled by volume.
- Retrieval itself stays inside paper-search's gate: the professional database is the record of provenance regardless of tier (the citation's title, venue, year, identifier come from the database record, never from memory).

## 4. The multi-round novelty loop

"No overlapping work found" is a measurement, and one query does not measure it:

- **Minimum loop**: at least three search–evaluate rounds before declaring novelty — each round generates a fresh targeted query (new keyword group, new angle), pulls the top results, judges overlap against the idea, and decides: keep searching or close.
- **Each round is logged**: the query, what the top hits were, the overlap judgment. A novelty verdict cites the loop it rests on — the rounds, not the confidence.
- **Check both novelties**: method novelty (a new way to attack the problem) and application novelty (a known method on an unstudied problem) are separate axes — a hit on one axis does not clear the other. Concurrent and very recent submissions get their own round.
- **Close criterion**: stop when a full round of well-chosen queries returns nothing that overlaps — not when the searcher is tired of searching. "Found one" ends the loop immediately with the closest work named; the idea-evaluation skill takes over from there (a similar title never establishes duplication; duplication requires failing to find even one differing axis).
- When novel, position immediately: the closest existing works (they seed the related-work section) and the axis on which the idea differs.

## 5. Perspective-spread retrieval

Recall is won at the question level, not the synonym level (paper-search's synonym sets widen *words*; perspectives widen *questions*):

- Before the sweep, generate a handful of distinct expert perspectives on the topic — a systems-minded builder, a theory-minded checker, an applications-minded user, whatever the topic's real axis splits are.
- Each perspective drives its own questions, its own search terms, its own round of retrieval; the perspective differences are where cross-community work surfaces that one perspective's vocabulary misses.
- Merge across perspectives into one deduplicated database (themes, not personas) — the perspectives are scaffolding for recall, never sections of the report.

## 6. Who runs this, when

The Scout runs it whenever the survey is deep rather than light (deep mode per paper-search §1, or any boss-asked systematic sweep) — light one-page scout reports skip the staging but keep §3 and §5. The Reference Reader runs §4 as the retrieval ground for its novelty check. The Researcher's related-work drafting inherits §2's note fields and §3's citation markers. Gate failures surface like any unverifiable assertion: a stage claimed without artifacts, a preprint cited unmarked, a novelty declared below the loop floor — each is a finding to fix, never a stylistic preference.

---

*Distilled from the deep-research, novelty-assessment and literature-review skills of [lingzhi227/agent-research-skills](https://github.com/lingzhi227/agent-research-skills) — the phase-gate protocol the author added after watching surveys skip stages and cite abstracts — and rewritten domain-neutral for this collection, 2026-11. The staged-gate structure, the abstracts-are-not-reading line, the tier order with the preprint marker and the multi-round novelty loop follow those sources; the staging table's thresholds are sized-to-task by design, the idea-evaluation handoff and the finding mappings are this collection's own.*
