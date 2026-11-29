# Skill: Experiment Operations

The execution-time discipline for long research runs built by AI agents, at the three moments where expensive mistakes are made: **before launch** (a run that dies at hour 3 from a stale config or a misremembered path wastes the whole allocation), **when reading results** (a comparison not aligned at the same progress point manufactures conclusions), and **when something fails** (a plausible-sounding "fix" applied before evidence masks the real cause). Consumed by the Algorithm Engineer of the Research Iteration Loop (see `research-iteration-loop/`); usable standalone. Companion skills: [experiment-design.md](experiment-design.md) (the before-data checklist — this skill governs the run itself), [research-integrity.md](research-integrity.md) (the verdict-time sweep — this skill keeps the numbers it sweeps honest). Citation, BibTeX and manuscript checks live in the writing and search skills, not here. The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**The run's cost is paid up front; the comparison's cost is paid at verdict time; the fix's cost is paid twice if it is wrong.** Every guardrail here exists because a real session lost days to its absence: a run relaunched without diffing the config, a delta reported mid-run against a finished baseline, a plausible cause asserted without a probe. None of these is recoverable after the fact — the wasted allocation, the wrong conclusion, the masked cause.

## 1. Pre-flight checklist (before the run)

Walk the checks in order before committing the compute. Any check that fails blocks the launch unless the requester explicitly waives it; a clean launch ends with the launch command itself, ready to copy.

1. **Config diff against a reference run.** The most expensive failure is launching with the wrong knobs. Pick the most recently touched config that resembles the intended run (same task family, same scale) and diff it against the intended one. Walk every diff line and ask: *is this difference intentional and motivated, or is it a stale default I forgot to set?* Common silent regressors: worker/concurrency settings wrong for the storage in use, per-unit vs total batch sizing, a learning rate or step size not rescaled when a size parameter changed, paper-default vs framework-default optimizer constants, numerical precision choices, gradient accumulation, and the random seed (still set if the result must be reproducible). If no reference exists in the project, ask for one — never launch on framework defaults alone.
2. **Run naming.** The run name lives in the tracker, the artifact directories and the reports for the rest of its life. It must describe the experiment in plain language: `<task>-<subject>-<key-config>-<distinctive-recipe-piece>` — not `run-1`, not `final-v2`. If the name cannot carry a one-sentence description of the experiment, the name is wrong.
3. **Path verification.** Every path the run depends on — data, any starting checkpoint or prior artifact, the output parent directory, the config itself — is confirmed to exist before launch, each with a real listing. Never trust a path recalled from memory: a run started on a nonexistent path crashes later instead of immediately, and the crash looks like a different bug.
4. **Monitoring.** Confirm the run reports into an experiment tracker (auto-detect from environment and project layout; if none is configured, ask — "no monitoring" is rarely the right answer for a multi-hour run). Confirm the run lands under the right project and group, and that cohort-comparison tags are set — comparisons later in this skill depend on them.
5. **ETA in the local timezone.** Estimate wall-clock duration from the unit count and the measured per-unit time, state the ETA in local time, and if the run straddles a sleep or unattended window, decide deliberately whether to defer or split.
6. **Code matches a recorded state.** On the machine that runs the job, the working tree must be clean and the code committed; record the commit hash with the run. Uncommitted code means nobody can later say which code produced the run — the claim map's provenance requirement starts here.

**Restart and kill cleanup.** If this launch replaces a failed or killed run, purge the ghost state in order: the local artifact directory (verify the path first — a misremembered path is how checkpoints get deleted), the remote artifact directory if any, the tracker's stale run (a stale run corrupts later comparisons), and the scheduler reservation (a run "killed but the allocation still held" is a recurring waste). Skipping any of these confuses the next launch or the next comparison.

## 2. Same-point comparison (when reading results)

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

## 3. Evidence before fixes (when something fails)

The most expensive class of mistake in debugging is asserting a cause from plausibility, then applying a "fix" that masks the real problem. The order is fixed: **probe → hypothesis → smoke → controls → claim**.

1. **Cheap probes before any hypothesis.** None costs more than seconds: the process state (running, zombie, duplicated?); system logs around the failure window; the resource picture (is the compute even being used — an idle machine during "training" means the process is blocked or dead); disk space and artifact writes (when was the last artifact written, what does its size suggest — an empty file is different from one cut short); the log tail read directly, several hundred lines — never the requester's summary alone. Look for exception traces, repeated failure markers, early-stop announcements (the run may have completed normally), and the last point where progress stopped.
2. **State the hypothesis as a hypothesis.** After the probes: "Hypothesis: X, because <specific probe output>. Alternative hypotheses not yet ruled out: (a) …, (b) …." Never skip to "the cause is X."
3. **Smoke run.** The cheapest controlled reproduction of the failure shape: shrink the workload to the minimum (one unit, one step), swap the data for a synthetic in-memory stand-in, run the forward computation only, or disable the distributed/parallel layer and rerun. A 30-second smoke beats a 30-minute restart-and-pray. Restarting with a small change is **not** a diagnostic — smoke first, then restart deliberately.
4. **Controls.** If the smoke is ambiguous, change exactly one variable from the failing configuration and rerun the smoke. The narrowing axis names the mechanism responsible.
5. **Claim the cause only when the evidence stacks.** The claim cites the specific probe, smoke and control outputs that prove it, and the recommended fix follows from the mechanism, not from the wish for the run to work. If the evidence is not stacking up, do not promote the hypothesis: say "I do not yet know," and propose the next probe.

**What to avoid:** "it's probably X, let me try Y" (probe first); citing only the narrative as evidence (re-read the actual log); stopping at the first plausible cause when the artifacts contradict it.

## 4. Who runs this, when

- **The Algorithm Engineer runs the pre-flight checklist before every long experiment launch, applies same-point comparison to every cross-run reading that enters the claim map, and follows the evidence protocol on every failure diagnosis** — staged execution's MINI_PILOT/PILOT debugging included.
- A comparison conclusion that entered the claim map without same-point alignment is a finding (hallucinated-result class): the delta it reports does not exist at any single progress point.
- A diagnosis that skipped the probes is a finding (implementation-bug class): the "fix" applied to a misdiagnosed cause masks the real one.
- The claim map's provenance rule and this skill interlock: the checklist supplies the recorded commit hash and tracker provenance; same-point comparison supplies the step alignment; both are what the Test Engineer verifies against the archived artifacts.

---

*Distilled from three skills of [fcakyon/labrat](https://github.com/fcakyon/labrat) (launch, compare, debug, MIT — "every guardrail traces to a real mistake") and rewritten domain-neutral for this collection, 2026-11. The six-check pre-flight structure, the same-point alignment rule, the proxy/downstream separation and the probe-hypothesis-smoke-control-claim protocol follow those sources; the wording, the claim-map interlock and the failure-triage mapping are this collection's own.*
