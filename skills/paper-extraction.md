# Skill: Paper Extraction

The capture discipline for deep reading — how a full-text read lands on disk so its evidence stays auditable. It exists because deep reading fails at capture time, silently: a note that interleaves what the paper says with what the reader thinks produces evidence that cannot be audited later (which claim was the paper's, which was mine?); a capture that never records what it actually obtained lets downstream stages build on gaps dressed as coverage; a review paper forced through an original-research frame buries its map of the field under questions it never asks. Consumed by the Scout (raw captures of deep-dive reads), the Researcher (the analysis half, in analysis rounds) and the Reference Reader (reference reads) of the Research Iteration Loop (see `research-iteration-loop/`); usable standalone. Companion skills: [paper-search.md](paper-search.md) (finding the papers), [survey-operations.md](survey-operations.md) (the survey advance this capture feeds — it decides which papers are read in full; the structured-note fields of its §2 are the analysis side of this form), [research-integrity.md](research-integrity.md) (the verdict-time sweep — this skill prevents its citation and hallucination failures earlier). The full reference; the loop's personas carry the inline essentials.

---

## 0. The one doctrine

**Evidence and judgment live in two artifacts that never merge.** Every deep read produces a raw capture (what the paper states) and an analysis (what the reader concludes). The separation is the point: the analysis never quietly rewrites the evidence, and any later reader can always tell the paper's claim from the reader's. The two may be written by two roles — a retrieval role recording the raw capture, an analysis role writing the analysis — provided they still never merge.

## 1. Two artifacts per read

- **raw capture** — the paper as received: its statements, structure, numbers, equations, figures, and its own stated limitations, transcribed or quoted without reinterpretation. It is the evidence base every later citation traces back to.
- **analysis** — the reader's judgment of that capture, written per the type frame of §2. Every personal judgment carries a first-person marker ("In my opinion," "My read is,"); in frame slots that forbid opinions, the markers never appear at all.
- The two artifacts never merge and never overwrite each other: updating the analysis never edits the raw capture. An analysis asserting something the capture does not contain is a flag against the analysis, never a fact about the paper — check the capture first.

## 2. Classify the type before the frame

The frame is chosen from the paper, never applied to it. Classify first (title, abstract, introduction, section headings), then apply the matching frame:

- **Original research** — the read answers a fixed question set (the modified Heilmeier catechism), one labeled slot per question, each slot carrying two switches read before the slot is written: may the reader's opinion enter, and may external citations enter.

  | Slot | Reader opinion | External citations |
  |---|---|---|
  | What it tries to do | no | no |
  | The problem, how it is done today, current practice's limits | a little, only if it sharpens the framing of the limits | no |
  | What is new (idea, method, math) and the paper's claim of why it will succeed | no | no |
  | Who cares; what difference success makes | yes | yes, from this round's searches |
  | The risks | yes | yes, when a source materially supports a risk claim |
  | What it costs to reproduce | yes | yes, never conflated with the same authors' related work |
  | The experiments and results, against the paper's own success criteria | a little, only for gaps between claims and evidence | no |

- **Review family (survey / systematic review / meta-analysis / scoping review / perspective or tutorial overview)** — the read reconstructs the paper's map of the field and judges how reliable that map is, in labeled slots in order: review scope with its stated inclusion/exclusion boundaries; why this review exists now; its taxonomy or organizing framework, preserving the authors' hierarchy and terminology; literature selection and the evidence base (databases, search period, criteria, included-study count — or the honest statement that selection was informal); main themes with the mature-vs-emerging split; consensus findings, strong separated from tentative (if the paper names none, say so instead of inventing one); disagreements, controversies and heterogeneity; evidence quality and bias as the paper reports it; gaps and future directions; the figures and tables that carry the map and what role each plays; bottom-line takeaways a researcher can use. **A review is never forced through the research frame** — no single proposed method, single experiment or reproduction cost unless the review is itself about a method protocol.

## 3. Attribution and citation discipline

- **First-person isolation:** paper content and the reader's views never share an unmarked line. Where opinions are allowed, every personal judgment is prefixed with a first-person marker; where they are not, the markers never appear — their presence there is itself a violation.
- **External citations come from searches actually run this round, never from memory.** The sole exemption: relaying exactly what the paper itself says about a work it cites — the moment anything is added beyond what the paper literally says, search and cite the search result.
- **Citation grounding with hard delete:** every citation key used in the analysis exists in this round's captured evidence; keys absent from the evidence set are stripped before the capture ships, mechanically — and the citation-format rules ride the prompt with negative examples, never left to the writer's memory of what a good citation looks like.
- Do not conflate the paper with related work by the same authors when stating costs or results; do not analyze a paper not actually read this round.

## 4. Honest coverage — badges and provenance

- **Every capture carries a coverage badge** stating what it actually obtained: full text with figures / full text with figures cropped from the PDF / full text without figures / metadata and abstract only. The badge travels with the capture — a downstream stage sees the capture's reach at a glance.
- **A provenance block names the gaps**: which parts were unavailable (paywall, missing sections, figures unreachable) and why. A gap in the capture is never read downstream as an absence in the paper itself — check the provenance before treating a missing thing as a thing the paper lacks.
- Coverage is honest before it is impressive: a degraded capture (metadata and abstract only) is labeled so and weighted so (survey-operations §2 orders synthesis weight by reading depth), never padded to look complete.

## 5. Ordered full-text fallback

Full text is won down a source ladder, in order, each rung tried before the next:

1. the paper's publisher of record (its open-access copy where one exists),
2. open repositories (institutional, thematic, national),
3. the preprint archive,
4. the paper-fetch request list — the loop's non-blocking end (§2.1 of the SPEC): proceed with lower confidence, the request rides the report.

Each rung's failure is logged; the ladder stops at the first rung whose full text verifies as a real text, not a landing page. When every rung fails, the capture degrades to its honest badge (§4) — metadata and abstract only, request posted — never to a faked coverage.

## 6. Who runs this, when

The Scout's deep-dive reads (survey-operations §1 stage 3) and the Reference Reader's reference reads both produce captures under this skill; the Researcher's related-work drafting inherits the two-artifact form and the first-person markers. Gate failures surface like any unverifiable assertion: an analysis asserting what the capture does not contain, an unmarked personal judgment inside a no-opinion slot, a citation key with no captured evidence behind it, a capture gap read as an absence in the paper — each is a finding to fix, never a stylistic preference.

---

*Distilled from the sci-extract skill (Modes 1 and 3) of [ShZhao27208/Aut_Sci_Write](https://github.com/ShZhao27208/Aut_Sci_Write) — the two-files separation, the type-first classification with per-question dual switches, the first-person attribution markers with this-round-only citations, the coverage badges with provenance, and the ordered full-text fallthrough — and from [Future-House/paper-qa](https://github.com/Future-House/paper-qa)'s citation grounding (citation keys stripped against the evidence map, citation-format counterexamples carried in the prompt), rewritten domain-neutral for this collection, 2026-11. The review-family field-map frame follows sci-extract's Review Literature Extraction Mode; the source ladder's rungs are generalized from sci-extract's DOI fallthrough and end in this loop's own paper-fetch request list.*
