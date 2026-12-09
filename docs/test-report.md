# CourseGraph — Test Report

Test results for the `main` branch at commit `f595bfa`, run on 2026-12-09 23:44 (UTC+3).

**73 test cases run, 73 passed, 0 failed, 0 skipped** (`python -m pytest -q`, 2.1 s).

Environment: Python 3.13.18 on Linux; pytest 9.1.1, Flask 3.1.3, rdflib 7.6.0, pySHACL 0.40.2, pypdf 6.17.0, numpy 2.5.3.
The tests replace the embedding model with `FakeEmbedder` and the language model with a fake, so they need neither model files nor Ollama. End-to-end measurements with the real models are in [`eval/results.json`](../eval/results.json) and on `/report`.

## Stories and their tests

| Story | Tests |
|---|---|
| S1 Upload a lecture PDF from the web page | `test_app.py::test_upload_endpoint_and_documents`, `test_ui_routes.py::test_upload_pdf_form_and_redirect`, `test_graph_store.py` |
| S2 Be told when a file cannot be indexed | `test_graph_store.py::test_scanned_pdf_does_not_write_data`, `test_app.py::test_invalid_pdf_returns_error`, `test_shacl_rejections.py` |
| S3 An answer that cites the slides it comes from | `test_retriever.py`, `test_answer_service.py::test_an_answer_that_cites_the_slides_it_comes_from`, `test_app_e2.py::test_citations_open_the_pdf_at_the_cited_page`, `test_provenance.py` |
| S4 Say when the documents do not cover a question | `test_retriever.py` and `test_answer_service.py::test_the_assistant_says_when_my_documents_do_not_cover_a_question`, `test_answer_service.py::test_model_saying_no_answer_becomes_no_source_reply` |
| S5 Limit answers to one course | `test_retriever.py::test_to_limit_answers_to_one_course`, `test_retriever_contract.py`, `test_app_e2.py::test_question_without_course_is_not_answered_or_recorded` |
| S6 A quality report of the assistant | `test_evaluate.py`, `test_report_e2.py`, `test_ui_routes.py::test_report_page_loads_with_metrics` |

## Results by test file

| Test file | Run | Passed | Failed |
|---|---|---|---|
| `tests/test_answer_service.py` | 9 | 9 | 0 |
| `tests/test_app.py` | 4 | 4 | 0 |
| `tests/test_app_e2.py` | 8 | 8 | 0 |
| `tests/test_evaluate.py` | 9 | 9 | 0 |
| `tests/test_graph_store.py` | 4 | 4 | 0 |
| `tests/test_pdf_processing.py` | 5 | 5 | 0 |
| `tests/test_provenance.py` | 5 | 5 | 0 |
| `tests/test_rdf_construction.py` | 2 | 2 | 0 |
| `tests/test_report_e2.py` | 5 | 5 | 0 |
| `tests/test_retriever.py` | 8 | 8 | 0 |
| `tests/test_retriever_contract.py` | 3 | 3 | 0 |
| `tests/test_shacl_rejections.py` | 7 | 7 | 0 |
| `tests/test_ui_routes.py` | 4 | 4 | 0 |
| **Total** | **73** | **73** | **0** |

## All test cases

**`tests/test_answer_service.py`**

- ✔ `test_an_answer_that_cites_the_slides_it_comes_from`
- ✔ `test_the_assistant_says_when_my_documents_do_not_cover_a_question`
- ✔ `test_model_saying_no_answer_becomes_no_source_reply`
- ✔ `test_ollama_down_still_shows_matching_sources`
- ✔ `test_view_shape_matches_the_template`
- ✔ `test_prompt_numbers_sources_and_keeps_pages`
- ✔ `test_ollama_client_only_accepts_localhost`
- ✔ `test_ollama_client_sends_local_request_and_reads_reply`
- ✔ `test_ollama_client_reports_unreachable_server`

**`tests/test_app.py`**

- ✔ `test_upload_endpoint_and_documents`
- ✔ `test_invalid_pdf_returns_error`
- ✔ `test_missing_course_returns_400`
- ✔ `test_course_chunks_endpoint_filters_and_paginates`

**`tests/test_app_e2.py`**

- ✔ `test_citations_open_the_pdf_at_the_cited_page`
- ✔ `test_every_answer_is_traceable_to_its_sources`
- ✔ `test_question_without_course_is_not_answered_or_recorded`
- ✔ `test_failed_provenance_does_not_hide_the_answer`
- ✔ `test_pdf_route_rejects_invalid_keys[../graph]`
- ✔ `test_pdf_route_rejects_invalid_keys[abc]`
- ✔ `test_pdf_route_rejects_invalid_keys[ZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ]`
- ✔ `test_pdf_route_returns_404_for_unknown_document`

**`tests/test_evaluate.py`**

- ✔ `test_recall_at_3_counts_questions_whose_page_is_in_the_top_3`
- ✔ `test_unanswerable_questions_measure_the_no_source_reply`
- ✔ `test_answer_times_median_p90_and_share_under_10_seconds`
- ✔ `test_llm_errors_are_counted`
- ✔ `test_citation_accuracy_from_two_judges`
- ✔ `test_judgments_must_be_zero_or_one`
- ✔ `test_question_file_is_validated`
- ✔ `test_summary_only_recomputes_from_saved_results`
- ✔ `test_citation_accuracy_from_a_single_review`

**`tests/test_graph_store.py`**

- ✔ `test_rdf_document_pages_chunks_and_topics`
- ✔ `test_invalid_chunk_page_number_fails_shacl`
- ✔ `test_duplicate_pdf_is_not_reembedded`
- ✔ `test_scanned_pdf_does_not_write_data`

**`tests/test_pdf_processing.py`**

- ✔ `test_two_page_pdf_text_keeps_page_numbers`
- ✔ `test_chunks_never_cross_page_boundaries`
- ✔ `test_blank_pdf_rejected`
- ✔ `test_non_pdf_rejected`
- ✔ `test_invalid_chunk_settings_rejected`

**`tests/test_provenance.py`**

- ✔ `test_every_answer_is_traceable_to_its_sources`
- ✔ `test_no_source_reply_is_recorded_without_citations`
- ✔ `test_citation_to_unknown_chunk_is_rejected`
- ✔ `test_more_than_three_citations_are_rejected`
- ✔ `test_answers_accumulate_in_the_provenance_file`

**`tests/test_rdf_construction.py`**

- ✔ `test_rdf_structure_and_sparql_join`
- ✔ `test_failed_shacl_does_not_persist`

**`tests/test_report_e2.py`**

- ✔ `test_report_shows_measured_results`
- ✔ `test_report_without_results_shows_no_placeholder_numbers`
- ✔ `test_report_with_broken_results_file_explains_the_problem`
- ✔ `test_report_shows_judged_citation_accuracy`
- ✔ `test_report_shows_single_review_citation_accuracy`

**`tests/test_retriever.py`**

- ✔ `test_an_answer_that_cites_the_slides_it_comes_from`
- ✔ `test_the_assistant_says_when_my_documents_do_not_cover_a_question`
- ✔ `test_to_limit_answers_to_one_course`
- ✔ `test_top_k_is_respected_and_low_scores_are_dropped`
- ✔ `test_unknown_course_returns_no_source`
- ✔ `test_empty_question_and_missing_course_are_rejected`
- ✔ `test_embedding_dimension_mismatch_is_reported`
- ✔ `test_retriever_works_on_the_real_rdf_graph`

**`tests/test_retriever_contract.py`**

- ✔ `test_course_filter_keeps_correct_pages_citations_and_embeddings`
- ✔ `test_topic_is_bound_not_injected_into_sparql`
- ✔ `test_corrupted_embedding_is_not_silently_returned`

**`tests/test_shacl_rejections.py`**

- ✔ `test_invalid_rdf_is_rejected_and_disk_graph_stays_valid[missing_chunk_page-chunkPageNumber]`
- ✔ `test_invalid_rdf_is_rejected_and_disk_graph_stays_valid[missing_page_number-pageNumber]`
- ✔ `test_invalid_rdf_is_rejected_and_disk_graph_stays_valid[blank_chunk-text]`
- ✔ `test_invalid_rdf_is_rejected_and_disk_graph_stays_valid[whitespace_chunk-text]`
- ✔ `test_invalid_rdf_is_rejected_and_disk_graph_stays_valid[missing_chunk_text-text]`
- ✔ `test_invalid_rdf_is_rejected_and_disk_graph_stays_valid[missing_page_relationship-belongsToPage]`
- ✔ `test_invalid_rdf_is_rejected_and_disk_graph_stays_valid[missing_topic_label-prefLabel]`

**`tests/test_ui_routes.py`**

- ✔ `test_home_page_loads_with_status_200`
- ✔ `test_report_page_loads_with_metrics`
- ✔ `test_upload_pdf_form_and_redirect`
- ✔ `test_query_post_returns_answer_structure`

## How to reproduce

```bash
pip install -r requirements-dev.txt
python -m pytest -q
```
