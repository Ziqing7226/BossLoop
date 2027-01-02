# Skill: Experiment Discipline

The end-to-end discipline for comparison experiments built by AI agents, in two phases that share one spine: **before any code runs** (what is claimed, against which rivals, how units replicate, what "powered" means — decided at design time because none of it is recoverable from the data afterwards) and **while the run lives** (before launch, while it waits, when reading results, when something fails — the four moments where expensive mistakes are made). The two phases interlock: the design phase fixes the structure any analysis will need, the operations phase keeps the recorded numbers honest enough for the design's questions to be answerable. Consumed by the Researcher (experiment rounds) of the Research Iteration Loop — the design half before any comparison experiment card is built, the operations half around every long run and every cross-run reading (see `research-iteration-loop/`); usable standalone. Companion skills: [research-integrity.md](research-integrity.md) (the verdict-time sweep — the design half prevents at design time what that one catches at verification time; the operations half keeps the numbers it sweeps honest), [idea-evaluation.md](idea-evaluation.md) (which proposals deserve an experiment at all — decided before this skill runs), [paper-search.md](paper-search.md) (the prior-work search that grounds the rivals). The full reference; the loop's personas carry the inline essentials.

---

## Part I — Design, before any code runs

## 1. The one doctrine of design

**No analysis can rescue a confounded or pseudoreplicated design after the fact.** Structure is decided when the experiment is laid out: what is randomized, at what level units replicate, which nuisance factors are blocked. A design flaw survives every cleanup — better statistics, more polishing, a stronger model — because the data never contained the answer. Every item in Part I is therefore a **design-time** decision: cheap to get right before the run, impossible to retrofit after it.

## 2. Keep the objects distinct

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

## 3. Name the rivals before the tests

Generate the rival set from genuinely different explanatory classes **before** choosing tests, or the tests will only confirm the favored story:

- the proposed mechanism itself;
- a measurement or processing artifact;
- confounding or a common cause;
- selection or attrition;
- reverse causation;
- stochastic variation (or boundary-condition differences).

For every candidate, derive a **discriminating prediction**: the expected pattern, a result incompatible with the candidate, and how the prediction differs from at least one named rival. Prefer tests where rivals predict meaningfully different outcomes. A mechanism claim's discriminative-evidence check (the claim map's rule) targets a **named** rival — a check aimed at a generic "alternative explanation" separates nothing.

**The honest search boundary:** a search establishes what was searched, never universal absence. Say "not located within the documented search boundary" — never "no prior work exists."

## 4. Design before data

Fisher's three principles, and the structural mistakes they prevent:

1. **Randomization** — assign conditions at random so known and unknown confounders balance in expectation; this is what turns a comparison into a causal claim. Convenience assignment (first-come → treatment) lets confounders sneak in; use a seeded schedule and follow it.
2. **Replication at the right level** — the independent-replicate level is the level the treatment is randomized at. **Pseudoreplication** is the classic fatal error: repeated measurements of one unit counted as independent replicates (3 units with 100 readings each is n = 3, not n = 300, for any treatment applied to the unit). Analyze with the nesting respected.
3. **Blocking** — group similar units (batch, day, operator, instrument, position) and randomize within blocks. Treatment aligned with a nuisance factor (all treatment runs on Monday, all controls on Tuesday) is confounding **no analysis rescues**; block on, or randomize across, every nuisance factor you can name.

## 5. Power honestly

Four quantities are locked together for a given test: **n**, **effect size**, **significance level α**, **power**. Fix three and the fourth is determined — every power claim is some rearrangement of that lock. The discipline:

- **Never invent the effect size.** In order of preference: a minimally important effect (the smallest effect that would change a decision — the defensible basis); a pilot or prior-study estimate, with its uncertainty stated (small pilots are imprecise and selection inflates them); a convention, only as a last resort and labeled as such.
- **Report a sensitivity range, never a single point** — how required n moves across a plausible effect-size range. A single-number power analysis hides its biggest source of uncertainty.
- **Observed power is banned.** Computing power from the effect just estimated is circular — it restates the test statistic. What a finished study could detect is reported as the minimum detectable effect at the achieved n, or the confidence interval around the observed effect.

This discipline is what makes a round's "properly powered comparison" claim decidable (the loop's §4 gate): the four quantities, the effect-size provenance and the sensitivity range are stated before the FULL run, not after.

---

## Part II — Operations, while the run lives

## 6. The one doctrine of operations

**The run's cost is paid up front; the comparison's cost is paid at verdict time; the fix's cost is paid twice if it is wrong.** Every guardrail here exists because a real session lost days to its absence: a run relaunched without diffing the config, a delta reported mid-run against a finished baseline, a plausible cause asserted without a probe. None of these is recoverable after the fact — the wasted allocation, the wrong conclusion, the masked cause.

## 7. Pre-flight checklist (before the run)

Walk the checks in order before committing the compute. Any check that fails blocks the launch unless the requester explicitly waives it; a clean launch ends with the launch command itself, ready to copy.

1. **Config diff against a reference run.** The most expensive failure is launching with the wrong knobs. Pick the most recently touched config that resembles the intended run (same task family, same scale) and diff it against the intended one. Walk every diff line and ask: *is this difference intentional and motivated, or is it a stale default I forgot to set?* Common silent regressors: worker/concurrency settings wrong for the storage in use, per-unit vs total batch sizing, a learning rate or step size not rescaled when a size parameter changed, paper-default vs framework-default optimizer constants, numerical precision choices, gradient accumulation, and the random seed (still set if the result must be reproducible). If no reference exists in the project, ask for one — never launch on framework defaults alone.
2. **Run naming.** The run name lives in the tracker, the artifact directories and the reports for the rest of its life. It must describe the experiment in plain language: `<task>-<subject>-<key-config>-<distinctive-recipe-piece>` — not `run-1`, not `final-v2`. If the name cannot carry a one-sentence description of the experiment, the name is wrong.
3. **Path verification.** Every path the run depends on — data, any starting checkpoint or prior artifact, the output parent directory, the config itself — is confirmed to exist before launch, each with a real listing. Never trust a path recalled from memory: a run started on a nonexistent path crashes later instead of immediately, and the crash looks like a different bug.
4. **Monitoring.** Confirm the run reports into an experiment tracker (auto-detect from environment and project layout; if none is configured, ask — "no monitoring" is rarely the right answer for a multi-hour run). Confirm the run lands under the right project and group, and that cohort-comparison tags are set — comparisons later in this skill depend on them.
5. **ETA in the local timezone.** Estimate wall-clock duration from the unit count and the measured per-unit time, state the ETA in local time, and if the run straddles a sleep or unattended window, decide deliberately whether to defer or split.
6. **Code matches a recorded state.** On the machine that runs the job, the working tree must be clean and the code committed; record the commit hash with the run. Uncommitted code means nobody can later say which code produced the run — the claim map's provenance requirement starts here.
7. **Waiting plan.** An external run expected to outlive 30 minutes gets its waiting command written before launch: one blocking command that waits out the sentinel (an `until <sentinel>; do sleep 300; done` loop or equivalent — the loop's inner cadence is free, since one command is one call — always timeout-bounded, always run as a background task, with the summary read after the task exits), or probes spaced at ≥10 minutes apart. Never launch into second- or minute-level polling — see *While the run lives: wait coarsely* below.

**Restart and kill cleanup.** If this launch replaces a failed or killed run, purge the ghost state in order: the local artifact directory (verify the path first — a misremembered path is how checkpoints get deleted), the remote artifact directory if any, the tracker's stale run (a stale run corrupts later comparisons), and the scheduler reservation (a run "killed but the allocation still held" is a recurring waste). Skipping any of these confuses the next launch or the next comparison.

**While the run lives: wait coarsely.** Waiting on a launched external run is the moment a session burns money silently: every tool call re-sends the entire conversation, so a wait costs its probe count times the conversation's length — and because each probe's result joins the conversation, a poll loop's cost grows with the square of its probe count and every probe inside a waiting window is pure overhead. The discipline: probe intervals of ≥10 minutes, or one blocking sentinel command (timeout-bounded, run as a background task, with the summary read after the task exits); monitoring denser than that sinks into a server-side watchdog script that writes a log, and the waiting side only tails a summary (≤20 lines) periodically. A wait that hangs is a bug in the wait command — check its timeout bound before polling harder.

## 8. Same-point comparison (when reading results)

The most common comparison error is reporting "run A is 4 points behind the baseline" when run A is at step 11 of 100 and the baseline number is from step 100. The comparison is meaningless — the run is still in progress.

1. **Align at the evaluated run's current progress point.** Slice the baseline's metric history at that same point, not at its final value. If no exactly-matching point exists, interpolate or take the nearest, and say which.
2. **Fetch the full curve, not just the final value.** Final-value-only comparisons hide the convergence dynamics — a lagging run may be on the same trajectory a few steps behind.
3. **Separate proxy metrics from the downstream target.** Most pipelines have a cheap proxy computed throughout (an intermediate score, a loss, a fast validation) and the expensive downstream metric the project actually optimizes, computed periodically or at the end. Report both, in separate rows:

   |                | run A (step 11) | baseline (step 11) | delta |
   |----------------|-----------------|--------------------|-------|
   | proxy          | 36.4            | 38.9               | −2.5  |
   | downstream     | not yet         | 42.1               | n/a   |

   If only proxy data exists, say so explicitly. **Never declare a winner from the proxy alone** — a run that lags on the proxy may close the gap downstream.
4. **Comparable measurement, comparable runs.** Numbers logged with different reductions, different eval sets or different seeds are not comparable; label single-seed comparisons as single-seed and note known variance. Use full run names in every line of the report — future readers will not remember the shortcodes.
5. **Interpretation, not verdicts.** End with one or two sentences interpreting the comparison — "on track to catch up at step N, projected from the current slope" is useful; "winning" or "losing" before convergence is rarely warranted.

**Anti-patterns:** a delta without the progress point it was measured at; "has converged" without the last several points of the curve; ranking runs on a metric logged differently across them; a winner declared before convergence.

## 9. Evidence before fixes (when something fails)

The most expensive class of mistake in debugging is asserting a cause from plausibility, then applying a "fix" that masks the real problem. The order is fixed: **probe → hypothesis → smoke → controls → claim**.

1. **Cheap probes before any hypothesis.** None costs more than seconds: the process state (running, zombie, duplicated?); system logs around the failure window; the resource picture (is the compute even being used — an idle machine during "training" means the process is blocked or dead); disk space and artifact writes (when was the last artifact written, what does its size suggest — an empty file is different from one cut short); the log tail read directly, several hundred lines — never the requester's summary alone. Look for exception traces, repeated failure markers, early-stop announcements (the run may have completed normally), and the last point where progress stopped.
2. **State the hypothesis as a hypothesis.** After the probes: "Hypothesis: X, because <specific probe output>. Alternative hypotheses not yet ruled out: (a) …, (b) …." Never skip to "the cause is X."
3. **Smoke run.** The cheapest controlled reproduction of the failure shape: shrink the workload to the minimum (one unit, one step), swap the data for a synthetic in-memory stand-in, run the forward computation only, or disable the distributed/parallel layer and rerun. A 30-second smoke beats a 30-minute restart-and-pray. Restarting with a small change is **not** a diagnostic — smoke first, then restart deliberately.
4. **Controls.** If the smoke is ambiguous, change exactly one variable from the failing configuration and rerun the smoke. The narrowing axis names the mechanism responsible.
5. **Claim the cause only when the evidence stacks.** The claim cites the specific probe, smoke and control outputs that prove it, and the recommended fix follows from the mechanism, not from the wish for the run to work. If the evidence is not stacking up, do not promote the hypothesis: say "I do not yet know," and propose the next probe.

**What to avoid:** "it's probably X, let me try Y" (probe first); citing only the narrative as evidence (re-read the actual log); stopping at the first plausible cause when the artifacts contradict it.

---

## 10. Who runs this, when

- **The Researcher (experiment rounds) runs the whole skill**: the Part I checklist before any comparison experiment card is built (objects labeled, rivals named, replication level and blocks fixed, the power contract — four quantities + effect-size provenance + sensitivity range — written into the card; the design decisions then appear in the methods text and the claim-map rows, where the Test Engineer verifies they actually happened), the Part II pre-flight checklist before every long experiment launch, Part II same-point comparison applied to every cross-run reading that enters the claim map, and the Part II evidence protocol on every failure diagnosis — staged execution's MINI_PILOT/PILOT debugging included.
- Part I findings, per the loop's failure triage: a missing rival or block lands implementation-bug class; a design that cannot answer the card's question escalates as idea-flawed — re-scope, never tune away.
- Part II findings: a comparison conclusion that entered the claim map without same-point alignment is a finding (hallucinated-result class): the delta it reports does not exist at any single progress point. A diagnosis that skipped the probes is a finding (implementation-bug class): the "fix" applied to a misdiagnosed cause masks the real one.
- The claim map's provenance rule and Part II interlock: the checklist supplies the recorded commit hash and tracker provenance; same-point comparison supplies the step alignment; both are what the Test Engineer verifies against the archived artifacts.

---

*Distilled from three skills of [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (hypothesis-generation v2.4, experimental-design v1.5, statistical-power v1.3, MIT) and three skills of [fcakyon/labrat](https://github.com/fcakyon/labrat) (launch, compare, debug, MIT — "every guardrail traces to a real mistake"), rewritten domain-neutral for this collection, 2026-11/12. Part I follows the scientific-agent-skills sources: the object table, the rival classes, the replication-level rule and the power contract. Part II follows the labrat sources: the pre-flight checklist structure, the same-point alignment rule, the proxy/downstream separation and the probe-hypothesis-smoke-control-claim protocol. The wording, the merge into one lifecycle discipline, the waiting-plan check and the coarse-waiting paragraph, the interlock with the claim map's discriminative-evidence and provenance rules, and the failure-triage mapping are this collection's own.*
