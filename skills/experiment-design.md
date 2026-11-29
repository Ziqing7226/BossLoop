# Skill: Experiment Design

The pre-data discipline for research runs built by AI agents: what is claimed, against which rivals, how units are replicated and blocked, and what "powered" means — decided **before** any comparison is built, because none of it is recoverable from the data afterwards. Consumed by the Algorithm Engineer of the Research Iteration Loop before any comparison experiment card is built (see `research-iteration-loop/`); usable standalone. Companion skills: [research-integrity.md](research-integrity.md) (the verdict-time sweep — this skill prevents at design time what that one catches at verification time), [paper-search.md](paper-search.md) (how the prior-work search itself is run). The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**No analysis can rescue a confounded or pseudoreplicated design after the fact.** Structure is decided when the experiment is laid out: what is randomized, at what level units replicate, which nuisance factors are blocked. A design flaw survives every cleanup — better statistics, more polishing, a stronger model — because the data never contained the answer. Every item below is therefore a **design-time** decision: cheap to get right before the run, impossible to retrofit after it.

## 1. Keep the objects distinct

| Object | Meaning |
|---|---|
| **Observation** | What was measured or reported, with provenance and uncertainty |
| **Research question** | The answerable question that defines scope |
| **Hypothesis** | A candidate explanatory or relational proposition — a proposal to be challenged, never a finding |
| **Mechanism** | The proposed process connecting conditions to an outcome |
| **Prediction** | An observable implication derived before checking the target result |
| **Rival explanation** | A competing account of the same observation, including bias and non-causal ones |
| **Evidence** | Observations that bear on a claim; never the claim itself |

Do not collapse these labels: a mechanistic story is not a prediction; a prediction is not evidence; rejection of one null does not prove a mechanism; support for one candidate does not eliminate unconsidered rivals. The claim language follows the claim type — descriptive, associational, predictive, causal, mechanistic are different classes, and causal language on observational data stays marked as assumption-dependent.

## 2. Name the rivals before the tests

Generate the rival set from genuinely different explanatory classes **before** choosing tests, or the tests will only confirm the favored story:

- the proposed mechanism itself;
- a measurement or processing artifact;
- confounding or a common cause;
- selection or attrition;
- reverse causation;
- stochastic variation (or boundary-condition differences).

For every candidate, derive a **discriminating prediction**: the expected pattern, a result incompatible with the candidate, and how the prediction differs from at least one named rival. Prefer tests where rivals predict meaningfully different outcomes. A mechanism claim's discriminative-evidence check (the claim map's rule) targets a **named** rival — a check aimed at a generic "alternative explanation" separates nothing.

**The honest search boundary:** a search establishes what was searched, never universal absence. Say "not located within the documented search boundary" — never "no prior work exists."

## 3. Design before data

Fisher's three principles, and the structural mistakes they prevent:

1. **Randomization** — assign conditions at random so known and unknown confounders balance in expectation; this is what turns a comparison into a causal claim. Convenience assignment (first-come → treatment) lets confounders sneak in; use a seeded schedule and follow it.
2. **Replication at the right level** — the independent-replicate level is the level the treatment is randomized at. **Pseudoreplication** is the classic fatal error: repeated measurements of one unit counted as independent replicates (3 units with 100 readings each is n = 3, not n = 300, for any treatment applied to the unit). Analyze with the nesting respected.
3. **Blocking** — group similar units (batch, day, operator, instrument, position) and randomize within blocks. Treatment aligned with a nuisance factor (all treatment runs on Monday, all controls on Tuesday) is confounding **no analysis rescues**; block on, or randomize across, every nuisance factor you can name.

## 4. Power honestly

Four quantities are locked together for a given test: **n**, **effect size**, **significance level α**, **power**. Fix three and the fourth is determined — every power claim is some rearrangement of that lock. The discipline:

- **Never invent the effect size.** In order of preference: a minimally important effect (the smallest effect that would change a decision — the defensible basis); a pilot or prior-study estimate, with its uncertainty stated (small pilots are imprecise and selection inflates them); a convention, only as a last resort and labeled as such.
- **Report a sensitivity range, never a single point** — how required n moves across a plausible effect-size range. A single-number power analysis hides its biggest source of uncertainty.
- **Observed power is banned.** Computing power from the effect just estimated is circular — it restates the test statistic. What a finished study could detect is reported as the minimum detectable effect at the achieved n, or the confidence interval around the observed effect.

This discipline is what makes a round's "properly powered comparison" claim decidable (the loop's §4 gate): the four quantities, the effect-size provenance and the sensitivity range are stated before the FULL run, not after.

## 5. Who runs this, when

- **The Algorithm Engineer runs the checklist before any comparison experiment card is built** — objects labeled, rivals named, replication level and blocks fixed, the power contract (four quantities + effect-size provenance + sensitivity range) written into the card; the design decisions then appear in the methods text and the claim-map rows, where the Test Engineer verifies they actually happened.
- A design discipline the card skipped is a finding, classed by the loop's failure triage: a missing rival or block lands implementation-bug class; a design that cannot answer the card's question escalates as idea-flawed — re-scope, never tune away.

---

*Distilled from three skills of [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (hypothesis-generation v2.4, experimental-design v1.5, statistical-power v1.3, MIT) and rewritten domain-neutral for this collection, 2026-11. The object table, the rival classes, the replication-level rule and the power contract follow those sources; the wording, the merge with the claim map's discriminative-evidence rule and the failure-triage mapping are this collection's own.*
