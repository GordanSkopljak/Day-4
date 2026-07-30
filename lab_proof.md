# Lab Proof: First Match ≠ Right Match

Relevance Scoring and Rerankers over the EU AI Act. Week 4, Day 4.

The goal of this lab was to build a small RAG pipeline whose final answer is
traceable to the correct source passage, and to show where plain vector search
falls short and why a reranker is needed.

---

## 1. Query

**"What are the transparency requirements for high-risk AI systems?"**

The correct evidence is **Article 13** of the EU AI Act ("Transparency and
provision of information to deployers"). This was chosen as the test query
because there is a single, checkable right answer, so we can judge honestly
whether the pipeline retrieved it or only something on topic.

---

## 2. Data preparation and a source quality problem

The EU AI Act PDF was first extracted with `pypdf`. The extraction broke word
spacing, storing "artificial" as "ar tif icial" and "Article" as "Ar ticle".
This was not merely cosmetic. It degraded retrieval, because the embedder saw
word fragments instead of whole terms, and it defeated any keyword based
verification, because a search for "transparency" would silently miss
"transpar ency".

Because this lab is about grounding and traceability, a corrupted source
confounds the entire experiment: if retrieval looks weak, we cannot tell
whether the cause is the search method or the damaged text. The PDF was
therefore re-extracted with **PyMuPDF**, which respects character positioning
and produced clean text ("artificial intelligence", proper spacing). The clean
text yielded 366 chunks of roughly 300 words with 50 word overlap, each
embedded with `text-embedding-3-small` (1536 dimensions).

**Finding 1:** the re-extraction materially changed the result, which proves
the corruption was hurting retrieval, not just appearance. On the corrupted
text, Article 13 did not appear in the top 5 at all, and a wider top 25 net
surfaced only Article 50 transparency (chatbots and deepfakes) at ranks 10 to
16. On the clean text, Article 13 rose into the top 5. Source quality is a
retrieval variable, not a nicety.

---

## 3. Baseline retrieval (the control)

Plain cosine similarity search on the clean text, top 5, no reranking.

| Rank | Chunk id | Score | What the passage actually is |
|------|----------|-------|------------------------------|
| 1 | eu_ai_act_69 | 0.742 | Recital 72: post market monitoring and transparency preamble ("should" language) |
| 2 | eu_ai_act_183 | 0.729 | Technical documentation obligations (Annex IV) |
| 3 | eu_ai_act_184 | 0.707 | **Article 13, the actual answer** ("shall" language) |
| 4 | eu_ai_act_50 | 0.692 | Traceability and providers who consider a system not high-risk |
| 5 | eu_ai_act_187 | 0.688 | Automation bias and over-reliance on outputs |

**Finding 2, the central result of the lab:** the number 1 result is not the
right passage. Vector search found the right topic area, high-risk
obligations, but ranked a related passage (post market monitoring) above the
exact answer. The scores are bunched within about 0.05, which is the tell: the
embedder cannot cleanly separate the best evidence from the merely on topic.
This is "first match ≠ right match" demonstrated on real data. The right
answer is present but buried at rank 3, so this is a ranking problem, not a
recall problem, which is exactly the situation a reranker exists to fix.

---

## 4. Reranking process

Three methods were tried. The first two failed, and their failure is itself a
finding worth reporting.

### Attempt A: pointwise LLM scoring, 0 to 10

`gpt-4o-mini` scored each candidate in isolation from 0 to 10. Three chunks
tied at 9: the recital (eu_ai_act_69), Article 13 (eu_ai_act_184), and the
continuation of Article 13 (eu_ai_act_185). Because Python's sort is stable, it
leaves tied items in their existing order, and the existing order was vector
rank order. This is visible in the run itself: the three chunks scored 9
emerged in the order 69, 184, 185, which is vector ranks 1, 3, 7 in ascending
order. That ascending vector order among equal scores is the fingerprint of the
stable sort. So the recital stayed at rank 1 purely because vector search had
put it there. At the top position, the reranker was not reranking, it was
deferring to the embedder.

### Attempt B: pointwise LLM scoring, 0 to 100

Widening the scale changed nothing. Seven chunks tied at 87. The same bunching
reappeared, just relocated from 9 to 87, and the tied group again printed in
ascending vector order (69, 183, 184, 187, which is vector ranks 1, 2, 3, 5),
so the recital again held rank 1 by default. The stable-sort fingerprint is
therefore visible in both runs, not inferred. This confirmed the root cause:
scoring passages one at a time cannot separate them, because every genuinely
relevant passage looks individually excellent. The pointwise reranker inherited
the exact bunching disease it was meant to cure.

### Attempt C: listwise reranking (the fix)

All 10 candidates were shown to `gpt-4o-mini` in a single prompt, and the model
was forced to make one comparative choice, with an instruction to prefer the
binding operative provision (which uses "shall") over recitals (which use
"should" and only describe intent). Comparing head to head forces
discrimination in a way independent scoring never does.

**Result:** the model picked eu_ai_act_184, Article 13, and promoted it from
vector rank 3 to rank 1. The recital that fooled the pointwise scorers was
pushed down to rank 3. The model's stated reason cited the correct
discriminator: Article 13 uses "shall" and states the binding obligation.

| Method | Rank 1 result | Correct? |
|--------|---------------|----------|
| Vector search | eu_ai_act_69 (Recital 72) | No |
| Pointwise 0 to 10 | eu_ai_act_69 (tie, defaulted to vector order) | No |
| Pointwise 0 to 100 | eu_ai_act_69 (tie, defaulted to vector order) | No |
| Listwise comparative choice | eu_ai_act_184 (Article 13) | **Yes** |

---

## 5. Final answer

**Article 13 of the EU AI Act (chunk eu_ai_act_184).** The transparency
requirement for high-risk AI systems is that they must be designed to be
transparent enough for a deployer to interpret and correctly use the output,
and must ship with instructions for use. The full contents of those
instructions are the operative detail, quoted as evidence in section 6.

---

## 6. Supporting evidence

Retrieved passage (eu_ai_act_184), verified by reading:

> 13 Transparency and provision of information to deployers 1. High-risk AI
> systems **shall** be designed and developed in such a way as to ensure that
> their operation is sufficiently transparent to enable deployers to interpret
> a system's output and use it appropriately. [...] 2. High-risk AI systems
> shall be accompanied by instructions for use [...] 3. The instructions for
> use shall contain at least the following information [...]

The binding word "shall" is what distinguishes this operative article from the
recital (eu_ai_act_69) that vector search and pointwise scoring preferred. The
recital, Recital 72, paraphrases the same idea in "should" language and is part
of the explanatory preamble, not the enforceable requirement.

---

## 7. Metadata filtering across two sources

To demonstrate metadata filtering, a second source was added: a podcast
transcript on trustworthy AI (about 16,400 characters, 12 chunks), tagged with
`source_type` "podcast" alongside the 366 "eu_ai_act" chunks, for 378 chunks in
one combined store. The same query was then run three ways, restricting
retrieval by `source_type`.

| Filter | Rank 1 chunk | Score | Rank 3 score |
|--------|--------------|-------|--------------|
| Both sources | eu_ai_act_69 | 0.742 | 0.707 |
| EU AI Act only | eu_ai_act_69 | 0.742 | 0.707 |
| Podcast only | podcast_9 | 0.562 | 0.551 |

The filter works mechanically: the EU only run returns only `eu_ai_act` ids,
the podcast only run returns only `podcast` ids. The substantive finding is the
score gap. Every EU AI Act result sits at 0.707 to 0.742, while the best
podcast chunk reaches only 0.562. The regulatory question pulls the legal text
up and leaves the podcast commentary clearly below it.

**Honest scope of the claim:** on this query, filtering did not rescue a broken
result. In the unfiltered run the podcast never entered the top 3 anyway, so
metadata filtering was not needed to keep it out. What the demonstration shows
is the mechanism and the routing: retrieval can be scoped to the authoritative
source on demand, and the score gap confirms the podcast holds no binding
answer to a legal question. Filtering and reranking solve two different
problems: filtering chooses which source to trust, reranking orders passages
within it. Note that even in the filtered EU only run, raw cosine still ranks
Recital 72 (eu_ai_act_69) first, which is the same bunching the listwise
reranker in section 4 was needed to fix.

---

## 8. Limitations

**Primary limitation (reranker method):** pointwise LLM relevance scoring does
not work for this task. On both a 0 to 10 and a 0 to 100 scale, genuinely
relevant passages bunch at the top of the scale and cannot be separated, which
mirrors the embedder's own bunched cosine scores. Only listwise comparison
resolved it. A single coarse score per passage is insufficient when several
candidates are all plausibly relevant.

**Verification limitation:** on the original corrupted text, keyword based
checking for "transparency" or "Article 13" was unreliable, because broken
spacing could hide the term. This is why the source was re-extracted before any
conclusion was trusted. It is a reminder that a keyword hunt cannot prove
absence when the text itself may be damaged.

**Scope limitation:** this pipeline was evaluated on a single query and a
single source document (the EU AI Act). The listwise reranker's advantage is
demonstrated, not statistically established. A fuller evaluation would test
multiple queries with known correct passages and measure how often the reranker
moves the right passage to rank 1.

**Chunking limitation:** the answer spans two chunks (eu_ai_act_184 and its
continuation eu_ai_act_185, which runs into Article 14). Fixed size chunking
with overlap does not respect article boundaries, so a complete answer may be
split across chunks. This was accepted rather than solved, since boundary aware
chunking of legal text is a larger task than this lab requires.