# CourseGraph E2: Hybrid Retrieval, Cited Answers and Provenance

**Owner:** Melisa (E2: hybrid retriever, Ollama answer service, citations, PROV-O)
**Builds on:** [E1 integration contract](E1_INTEGRATION.md) (Ahmet): `GraphStore.get_course_chunks()`
**Branch:** `feature/e2-retriever`

E2 turns a student's question into an answer that uses only the uploaded slides of the selected course. Each answer names the pages it is based on and is stored as PROV-O. The documents, the question and the answer never leave the computer.

## 1. Flow

```text
question + course
      │
      ▼
HybridRetriever ── SPARQL (E1) ──▶ chunks of that course (+ optional SKOS topic)
      │            local MiniLM ──▶ question vector
      │            cosine ranking ─▶ top-3 with score ≥ 0.35
      │
      ├── no chunk above threshold ──▶ "No source was found…"   (LLM is NOT called)
      ▼
AnswerService ── prompt with [1] [2] [3] ──▶ Ollama on localhost (qwen2.5:3b)
      │
      ├── model replies NO_ANSWER      ──▶ "No source was found…"
      ├── Ollama not reachable         ──▶ warning + matching pages are still shown
      ▼
answer text with [n] citations
      │
      ├──▶ ProvenanceRecorder ──▶ SHACL (E2 shapes) ──▶ data/provenance.ttl
      └──▶ web page: citation cards, "Open page ↗" ──▶ /documents/<key>.pdf#page=n
```

| Module | Responsibility |
|---|---|
| `coursegraph/retriever.py` | `HybridRetriever.retrieve(question, course_id, topic=None)` → `RetrievalResult` (hits, best score, `covered`) |
| `coursegraph/answer_service.py` | `OllamaClient` (localhost only), `AnswerService.answer()` → `Answer`, `Answer.to_view()` for the template |
| `coursegraph/provenance.py` | `ProvenanceRecorder.record(answer)`: builds PROV-O triples, validates them, appends to `data/provenance.ttl` |
| `app.py` | Wires the three together; `/documents/<key>.pdf` serves the cited PDF |
| `ontology/coursegraph.ttl`, `ontology/shapes.ttl` | E2 classes, properties and SHACL shapes (appended below E1) |

## 2. Retrieval

1. **Filter (SPARQL):** `store.get_course_chunks(course, topic=topic)` returns only the chunks of the selected course. Other courses' slides can never appear in an answer.
2. **Encode:** the question is encoded with the same local `all-MiniLM-L6-v2` model used during ingestion. A dimension mismatch raises an error instead of returning wrong results.
3. **Rank:** cosine similarity between the question vector and every candidate chunk; the order is stable for equal scores.
4. **Select:** the best `top_k = 3` chunks whose score is at least `min_similarity = 0.35`. If none qualify, `covered` is `False`.

The threshold `0.35` is a starting value for MiniLM cosine scores. It will be tuned with the 50-question evaluation set: too high rejects answerable questions, too low lets unrelated pages through.

## 3. Answer generation

- **Model:** `qwen2.5:3b` through Ollama (`http://127.0.0.1:11434/api/generate`, `stream: false`, `temperature: 0`). Small enough for a laptop and the 10-second target.
- **Prompt rules:** answer only from the numbered sources, cite after every sentence as `[1]`, `[2][3]`, reply exactly `NO_ANSWER` if the sources do not contain the answer, no outside knowledge, answer in the language of the question.
- **Grounding guarantees:**
  - no sources above the threshold → the model is not called at all;
  - model says `NO_ANSWER` → the same "no source" reply, no citations;
  - each citation records whether its number actually appears in the answer text (`cited` / `cg:usedInAnswerText`).
- **Privacy:** `OllamaClient` refuses any host other than `127.0.0.1`, `localhost` or `::1`.
- **Failure handling:** if Ollama is not running, the page shows a warning with the command to fix it (`ollama pull qwen2.5:3b`) and still lists the matching pages.

## 4. Provenance (PROV-O)

```text
cg:Question ──cg:askedForCourse──▶ cg:Course
     ▲
     │ prov:used                              prov:wasAssociatedWith
cg:AnswerGeneration ─────────────────────────────────────────▶ cg:LanguageModel (cg:modelName)
     │  prov:used ──▶ cg:Chunk (each cited chunk)
     │  cg:responseTimeMs
     ▲
     │ prov:wasGeneratedBy
cg:Answer ── cg:answerText, cg:covered, prov:generatedAtTime, cg:answersQuestion ──▶ cg:Question
     │
     └─cg:hasCitation──▶ cg:Citation ── cg:citationNumber (1–3), cg:similarityScore,
                                         cg:usedInAnswerText, cg:citesChunk ──▶ cg:Chunk
```

- `cg:Question` and `cg:Answer` are `prov:Entity`, `cg:AnswerGeneration` is a `prov:Activity`, `cg:LanguageModel` is a `prov:SoftwareAgent`.
- Records are stored in `data/provenance.ttl` (ignored by Git), separate from `data/graph.ttl`, so asking a question never rewrites the document graph.
- Before saving, only the E2 shapes are run (`QuestionShape`, `AnswerShape`, `CitationShape`, `AnswerGenerationShape`, `LanguageModelShape`). They require answer text and `covered`, at most three citations numbered 1–3, and that every citation points to an existing `cg:Chunk`.
- A record that fails validation is not saved; the answer is still shown and a warning is logged.

Trace an answer back to its pages (load `graph.ttl` and `provenance.ttl` into one RDFLib graph):

```sparql
PREFIX cg:   <https://coursegraph.local/ontology#>
PREFIX prov: <http://www.w3.org/ns/prov#>
SELECT ?question ?answer ?n ?filename ?page ?score ?model
WHERE {
  ?a a cg:Answer ; cg:answerText ?answer ; cg:answersQuestion ?q ;
     prov:wasGeneratedBy ?run ; cg:hasCitation ?c .
  ?q cg:questionText ?question .
  ?run prov:wasAssociatedWith ?m . ?m cg:modelName ?model .
  ?c cg:citationNumber ?n ; cg:similarityScore ?score ; cg:citesChunk ?chunk .
  ?chunk cg:chunkPageNumber ?page ; cg:belongsToPage/cg:belongsToDocument ?doc .
  ?doc cg:sourceFilename ?filename .
}
ORDER BY ?question ?n
```

## 5. Running it locally

```bash
pip install -r requirements.txt          # no new Python dependency for E2
ollama pull qwen2.5:3b                   # once
ollama serve                             # if Ollama is not already running
python app.py                            # http://127.0.0.1:5000
```

Optional environment variables: `COURSEGRAPH_OLLAMA_MODEL` (default `qwen2.5:3b`), `COURSEGRAPH_OLLAMA_HOST` (default `http://127.0.0.1:11434`, must stay local).

Choose a course, ask a question, and use **Open page ↗** on a citation card to open the PDF at the cited page.

## 6. Tests (Definition of Done)

All E2 tests run without Ollama: the model is replaced by a fake, and the HTTP client is tested with a mocked `urlopen`.

| Story | Tests |
|---|---|
| An answer that cites the slides it comes from | `test_retriever.py`, `test_answer_service.py`: `test_an_answer_that_cites_the_slides_it_comes_from` |
| The assistant says when my documents do not cover a question | `test_retriever.py`, `test_answer_service.py`: `test_the_assistant_says_when_my_documents_do_not_cover_a_question`; `test_model_saying_no_answer_becomes_no_source_reply` |
| To limit answers to one course | `test_retriever.py`: `test_to_limit_answers_to_one_course`; `test_app_e2.py`: `test_question_without_course_is_not_answered_or_recorded` |
| Open the cited page | `test_app_e2.py`: `test_citations_open_the_pdf_at_the_cited_page`, `test_pdf_route_rejects_invalid_keys` |
| Every answer is traceable to its sources | `test_provenance.py`, `test_app_e2.py`: `test_every_answer_is_traceable_to_its_sources`; `test_citation_to_unknown_chunk_is_rejected`; `test_more_than_three_citations_are_rejected` |
| Data stays on the computer | `test_answer_service.py`: `test_ollama_client_only_accepts_localhost`, `test_ollama_client_sends_local_request_and_reads_reply` |
| Quality report with measured results | `test_evaluate.py` (Recall@3, rejection, times, citation accuracy), `test_report_e2.py` (no placeholder numbers) |

```bash
python -m pytest -q
```

## 7. Evaluation

The quality report (`/report`) reads `eval/results.json`, which is written by `scripts/evaluate.py`.

**Set.** `eval/questions.json` holds 50 questions on three courses: 15 answerable questions each for COM7093 (benefit/cost ratio slides, 28 pages), SEN0414 (Chapter 9 regular expressions, 48 pages) and SEN5016 (week 7 non-functional properties and tactics, 45 pages), plus 5 questions the slides do not cover. Every answerable question lists the page(s) where the answer is. The PDFs themselves are course material and are not in the repository.

**Run.** All 50 questions went through the real pipeline: the PDFs were ingested into a separate graph (`data/eval/`), retrieval used `all-MiniLM-L6-v2` with top-3 and threshold 0.35, and answers came from `qwen2.5:3b` on a local Ollama server (measured on 4 December 2026, 00:18 Istanbul time; 0 model errors).

```bash
python scripts/evaluate.py --pdf COM7093=eval/pdfs/econ_bcr.pdf \
    --pdf SEN0414=eval/pdfs/sen0414_ch09.pdf --pdf SEN5016=eval/pdfs/sen5016_07.pdf
# after filling eval/citation_judgments.csv:
python scripts/evaluate.py --summary-only
```

**Citation review.** Each of the 41 generated answers was checked against the text of the pages it cites: 1 if those pages support the answer, 0 if they do not or the answer adds facts that are not on them. Scores and a one-line reason per answer are in `eval/citation_judgments.csv`.

### Results

| Metric | Result | Target |
|---|---|---|
| Recall@3 (expected page in the top 3) | **75.6 %** (34 / 45) | ≥ 80 % — not met |
| Citation accuracy | **82.9 %** (34 / 41) | ≥ 80 % — met |
| Answers under 10 s | **100 %** (median 629 ms, 90th percentile 1,213 ms) | ≥ 90 % — met |
| "No source" for questions outside the slides | **100 %** (5 / 5) | — |

By course, Recall@3 is 87 % for SEN5016 (13/15), 80 % for SEN0414 (12/15) and 60 % for COM7093 (9/15).

### What the results show

- **The threshold is slightly too strict.** 4 of the 11 misses (econ-08, econ-09, econ-13, regex-11) are answerable questions where no chunk reached 0.35, so the assistant said "no source". All 5 out-of-scope questions were rejected correctly, so the threshold can be lowered a little without losing that behaviour; the next run should try 0.30.
- **Formula-heavy slides retrieve worse.** COM7093 slides are mostly formulas and worked numbers that the PDF text keeps as repeated fragments, which weakens the embedding; most misses are there.
- **Neighbouring guideline slides get mixed up.** In SEN5016 the "Software Connectors and …" slides share the same wording for different properties; arch-03 and arch-10 answered with the guidelines of a different property.
- **The model sometimes adds facts.** econ-14 reports B/C ratios that are not on any slide and econ-11 builds a wrong formula; both were scored 0. The prompt already forbids outside knowledge, so a smaller next step is to show only the chunks the answer actually cites.

## 8. Known limitations and next steps

- Lower the similarity threshold to 0.30 and re-run the evaluation.
- Ranking is cosine-only within the SPARQL-filtered set; the topic filter is used only when a topic is passed.
- `data/provenance.ttl` grows with every question and is rewritten on each save; this is acceptable for one student's usage.
