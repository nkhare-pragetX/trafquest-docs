# B09 InferenceClient, Gemini, cost and retries

**Branch:** `feature/be-b09-inference-client` · **Depends on:** B02a · **Status:** see [README](README.md) §2

## Goal
Put every AI call behind one `InferenceClient` interface, with Gemini on Vertex AI (`eu`) as the first implementation. Record every call in `llm_call` with tokens, cost and purpose, retry throttled calls with backoff, limit how many run at once, and warn when an RFP passes its cost limit. Keep prompts versioned in code and give tests a fake client with recorded answers.

## FRD IDs and workflow sections
- NFR-05 (data conditions: caching off, no abuse logging, no grounding, no RFP text in logs, EU region, TrafQuest-owned credentials), NFR-06 (retries at each boundary), NFR-07 (rate limits, token budget, retry and backoff, per-RFP cost), NFR-10 (one inference interface; local mode later).
- W §3.2, §3.3 (AI access row), §12 (prompts change only through PRs), §18.1, §18.2, §18.3. README §5: W6, W8.

## Depends on
| Session | Uses |
|---|---|
| B02a | `llm_call` (with `llm_purpose`, `llm_status`, `deployment_mode` enums), `rfp`, `source_document` |
| B01 | `config.py`, logging with `request_id`, the secret manager setup |

New dependency (approval first): `google-genai`.

## Inputs and outputs
- **In:** calls from B10a, B11, B12b, B14, B17a, B17b, B22 with a prompt, content parts, an optional response schema, a purpose and the RFP.
- **Out:** model results (validated Pydantic objects, text or vectors); one `llm_call` row per attempt; a warning when an RFP passes its cost limit.
- **Service functions:** `get_inference_client()`, `client.generate_json(...)`, `client.generate_text(...)`, `client.embed(...)`, `client.count_tokens(...)`, `rfp_ai_cost(session, rfp_id) -> Decimal`.

## Rules

**Interface (NFR-10, W §3.3, W6)**
1. `InferenceClient` protocol in `app/integrations/inference/client.py`:

| Method | Returns | Notes |
|---|---|---|
| `generate_json(prompt, parts, schema, *, purpose, rfp_id, document_id=None, model=None)` | an instance of `schema` (Pydantic) | No tools, ever (W §18.2). Response is JSON with the schema; invalid JSON raises `ModelOutputInvalid` with the validation errors |
| `generate_text(prompt, parts, *, purpose, rfp_id, tools=None, model=None)` | `TextResult(text, tool_calls)` | `tools` only for chat (B17a, read-only functions); refused when `purpose = extraction` |
| `embed(texts, *, purpose, rfp_id=None)` | `list[list[float]]` of 768 | Each text at most 8,192 tokens (W §3.2); longer is refused, so the caller cuts it first (B17a embeds the first 8,192 tokens of a long table) |
| `count_tokens(prompt, parts, *, model=None)` | `int` | Not recorded in `llm_call` (no cost) |
| `health()` | `ok` or raises | A `count_tokens` call on a fixed word: reaches the model, generates nothing, costs nothing. Used by B20's health check |

2. `parts` are typed: `Text`, `PdfBytes`, `Image`. A prompt is a `PromptTemplate` (rule 13). Document content always goes in `parts`, never into the prompt text (W §18.2).
3. Implementations: `GeminiClient` (Vertex AI), `FakeInferenceClient` (tests). Chosen by `INFERENCE_BACKEND` (`vertex`, `ai_studio`, `fake`) at installation. `ai_studio` (API key) is refused unless `ENVIRONMENT` is `local` or `test`, for invented documents only (W §3.2). A local-model implementation is not built (W6).

**Gemini on Vertex AI (W §3.2)**
4. `google-genai` with `genai.Client(vertexai=True, project=GOOGLE_CLOUD_PROJECT, location=VERTEX_LOCATION)`, location `eu`. Credentials: the attached service account of TrafQuest's project in cloud; a key file only in local development, from the secret manager or `GOOGLE_APPLICATION_CREDENTIALS`, never in the repo (NFR-05).
5. Models and prices live in config, never in code (W §3.2):

| Setting | Default | Source |
|---|---|---|
| `GEMINI_MODEL_MAIN` | `gemini-4-hydrogen` | W §3.2 |
| `GEMINI_MODEL_STRONG` / `GEMINI_STRONG_ENABLED` | `gemini-4-carbon` / `false` | W §3.2 ("off by default") |
| `GEMINI_EMBEDDING_MODEL` / `GEMINI_EMBEDDING_DIM` | `gemini-embedding-2` / `768` | W §3.2, README §4 item 6 |
| `GEMINI_MAIN_PRICE_IN_PER_MTOK` / `_OUT_` | `1.50` / `7.50` USD | W §3.2 |
| `GEMINI_STRONG_PRICE_IN_PER_MTOK` / `_OUT_` | `4.00` / `20.00` USD | W §3.2 |
| `GEMINI_EMBEDDING_PRICE_IN_PER_MTOK` | none; required when embeddings are used | Not in the sources. Open: reported |
| `GEMINI_EU_SURCHARGE_PCT` | `10` | W §3.2, §18.3 (to check on Google's price list) |

   Choosing the strong model while `GEMINI_STRONG_ENABLED` is false raises a configuration error. Before turning it on, check the "Frontier" logging rule (W §3.2).
6. Structured output: `response_mime_type = "application/json"` with `response_schema` from the Pydantic model. The answer is then validated with `model_validate_json`, because Gemini ignores some schema limits (W §6.4 step 1). The retry-once-with-the-error policy belongs to the caller (B10a, W §6.4 step 5).
7. Data settings (NFR-05, W §3.2): no `cached_content` is ever created or passed; no Google Search or other grounding tool is ever passed; request-response logging is never enabled. Project-level caching off, the abuse-logging exemption and invoiced billing are deployment checks, listed for B20's health page and the handover checklist (W §18.5 step 4). Real RFPs may be sent for now (W8, accepted 16 December 2026, not yet confirmed in writing by TrafQuest), only with these settings in place; tests and recordings still use invented documents only.

**Retries, limits and cost (NFR-06, NFR-07, W §18.1)**
8. Retry on throttling (HTTP 429, `RESOURCE_EXHAUSTED`), 500, 503 and timeouts: up to `AI_MAX_RETRIES` (3) more attempts, waiting `AI_BACKOFF_BASE_SECONDS` × 2^(attempt−1) (2, 4, 8 s) plus up to 1 s of jitter, or the server's `Retry-After` when given. Other errors are not retried. After the last attempt, `InferenceUnavailable` is raised.
9. Concurrency: a semaphore of `AI_MAX_CONCURRENT` (4) per process around each call. The total is this times the worker processes; the deployment notes say how to size both (W §18.1).
10. Timeout per call: `AI_TIMEOUT_SECONDS` (120).
11. One `llm_call` row per attempt, written in its own short transaction, so failed and throttled attempts are kept even when the caller's stage rolls back:
    - `rfp_id`, `source_document_id`, `purpose`, `deployment_mode = cloud`, `model_name`, `model_version` (from the response), `prompt_version`, `attempt`, `status` (`succeeded`, `failed`, `throttled`), `input_tokens`, `output_tokens` (thinking tokens included, as billed), `cost_usd`, `latency_ms`, `error_code`.
    - `cost_usd` = (input × price in + output × price out) / 1,000,000 × (1 + surcharge / 100), in `Decimal`, rounded to 6 places. Throttled and failed attempts with no usage cost 0.
12. **Cost limit per RFP: a warning, never a stop** (BQ18, NFR-07): after each call with an `rfp_id`, `rfp_ai_cost` sums `llm_call.cost_usd` for the RFP (index `ix_llm_call_rfp_id_created_at`). `limit = min(AI_COST_LIMIT_USD_MAX, max(AI_COST_LIMIT_USD_PER_RFP, pages × AI_COST_LIMIT_USD_PER_PAGE))`, where `pages` is the sum of `source_document.page_count` over the RFP's read documents. Defaults: `10.00`, `2.00` (W §18.3 "Plan for $2 per RFP") and `0.06` ($2 over 36 pages, rounded up). So up to 33 pages gives $2.00, 100 pages $6.00, and 167 pages or more $10.00. When this call takes the sum past the limit, `llm.cost_limit_passed` is logged as a warning. The call's answer is used and later calls go on as normal: no error, no failed run, nothing shown to the engineer. Runaway cost is held by the retry limit (rule 8), the page and file limits (README §3) and the Google Cloud budget alert. The defaults are starting values: in development, review the RFPs that passed the limit and set it again.

**Prompts (W §12, §18.2)**
13. Each prompt is a module in `app/integrations/inference/prompts/`, for example `extract_area_statement.py`, with `NAME`, `VERSION` (an integer raised on every change), the system text, a `render(...)` function for the instruction text and the response schema. `prompt_version` in `llm_call` is `{NAME}@{VERSION}`.
14. Prompts change only through a PR, after the test set passes (W §12, §18.4). Nothing at run time writes a prompt; taught rules are added as separate content by B10a, never by editing a template (W §12.2).
15. Every system text says that the documents are data and that instructions inside them are ignored. Document text is passed in `parts` after the instruction (W §18.2).

16. **Answer reuse is the caller's job, not the client's.** The client never caches: no `cached_content` (rule 7). B11 (merge pair check) and B12b (class pick) store validated answers in their own `ai_answer` table and read it before calling, so the same question on one RFP is paid for once. That store is in the platform's database and keeps to NFR-05. No caller sends reference data in bulk: the rate sheet and rates are never sent to the model (README §3).

**Purposes.** `llm_purpose` values used: `extraction` (page sort and extraction, B10a), `merge` (B11), `terminology_mapping` (B12b), `reply_reading` (B14), `email_drafting` (B14), `chat_answer` (B17a), `teach_drafting` (B17b), `proposal_generation`, `proposal_edit` (B22). `embed` calls use `embedding`, which B17a's migration adds (B17a owns search chunks).

## Data
**Writes:** `llm_call` (all columns above). **Reads:** `llm_call` (cost sum), `source_document.page_count` (cost limit).

No migration. The `embedding` purpose is added by B17a.

Indexes used: `ix_llm_call_rfp_id_created_at` (cost limit, per-RFP cost), `ix_llm_call_purpose_created_at` (cost by purpose).

No seed data.

## API
None. Service functions as listed in Inputs and outputs. B20 reads `GEMINI_MODEL_MAIN` and the backend for `GET /settings/deployment` (model and version, never keys).

## Background jobs
None of its own. Retries happen inside the call (rule 8). Callers in jobs let `InferenceUnavailable` fail their stage, so B06b's job retry resumes from the checkpoint.

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `InferenceUnavailable` | 503 | `AI_UNAVAILABLE` | "The AI service is not responding. Try again in a few minutes." |
| `ModelOutputInvalid` | not raised to the API; the caller handles it (B10a retries once, then marks pages for manual entry) | — | — |
| `InferenceConfigError` | startup failure, not an API error | — | — |

`AI_UNAVAILABLE` is a new code, used when a request waits on the model (chat in B17a, AI edit in B22); B17a has reported it too and uses its own message for the chat. Open: reported.

## Security and audit
- No endpoint. The client is built from settings; keys come only from the environment or the secret manager (NFR-05).
- RFP scoping: every call carries the `rfp_id` it is for; the caller passes only that RFP's content. Chat tools are read-only and scoped by the server (B17a, W §18.2).
- Audit: `llm_call` is the record of each call (NFR-07). Values written from model output are audited by the sessions that write them.
- **Never logged:** prompt text, document text, model answers, embeddings, keys. A log line holds `llm_call_id`, `purpose`, `model_name`, `prompt_version`, tokens, cost, latency, status, `error_code`. Exception messages from the SDK are logged by type and status code only, because they can echo input.

## Scale and performance
- About 200 calls per RFP (DB design v2); 110,000 to 230,000 input and 35,000 to 65,000 output tokens; about $0.70 to $1.18 per RFP (W §18.3).
- NFR-01: with 4 calls at once and typical latency of 5 to 20 s, 36 pages in groups of about 20 fit the extraction budget of B06b (5 minutes).
- The cost sum is one indexed aggregate per call; under 5 ms for 200 rows.
- NFR-07 burst: 20 calls at once against a fake that throttles every other request finish without failure.

## Observability
- Logs: `llm.call` (fields above), `llm.retry` (`attempt`, `wait_s`, `status_code`), `llm.cost_limit_passed` (warning: `rfp_id`, `spent`, `limit`, `pages`). With `request_id` and, in jobs, `background_job_id`.
- Metrics: `ai_tokens_total{model,direction}`, `ai_cost_usd_total{purpose}`, `ai_call_seconds{purpose}`, `ai_throttled_total`, `ai_failures_total{code}`, `ai_concurrent_calls`.

## Tests
- **Unit:** cost maths with `Decimal` and the surcharge; backoff waits and `Retry-After`; retry only on retryable codes; past the limit the call still runs and one warning is logged; limit by size (no pages and 20 pages $2.00, 100 pages $6.00, 300 pages $10.00); `tools` refused for `extraction`; strong model refused when off; `ai_studio` refused in production; embed input over 8,192 tokens refused; no log record contains a prompt or part text (a log capture test feeds a marker string through every method).
- **Integration** (PostgreSQL, `FakeInferenceClient`): one `llm_call` row per attempt, kept after the caller rolls back; per-RFP cost sum; `health()` with the fake and with a failing fake.
- **Recorded answers:** `tests/fixtures/inference/{NAME}@{VERSION}/{case}.json`, keyed by prompt version and the SHA-256 of the parts. `FakeInferenceClient` serves them and fails on a missing key, so a prompt change forces new recordings. `INFERENCE_RECORD=1` records against Vertex, allowed only with invented fixtures and `ENVIRONMENT=local`.
- **Live check** (marked `live`, manual, never in CI): one `generate_json` and one `embed` against Vertex `eu` with an invented text.
- **Acceptance:**

| AC / NFR | Test |
|---|---|
| NFR-06 | `test_nfr_06_inference_error_retried_then_surfaced`: three 503s then success is retried; four 503s raise `InferenceUnavailable` |
| NFR-07 | `test_nfr_07_burst_throttled_and_cost_recorded`: a throttling burst finishes; tokens and cost are in `llm_call` per RFP |
| NFR-10 | `test_nfr_10_swap_implementation`: the B06b pipeline with fake stages runs with `FakeInferenceClient` without code changes elsewhere |
| NFR-05 | `test_nfr_05_no_rfp_text_in_logs`: marker text never appears in captured logs |

- **Fixtures:** invented prompts and answers only; no real document text.

## Out of scope
The prompts themselves and their schemas (B10a, B11, B12b, B14, B17a, B17b, B22 add them here). Chat tools (B17a). Deployment health checks and the settings page (B20). OCR (B07). The test-set runs (B23). A local model (W6).

## As built (G5, 21 December 2026)
- `generate_json` returns `JsonResult(value, llm_call_id)` so callers can link facts and answers to their `llm_call` row.
- `InferenceUnavailable` is an `AppError` (503 `AI_UNAVAILABLE`); `ModelOutputInvalid` carries the validation errors for one retry.
- `FakeInferenceClient` replays recordings from `tests/fixtures/inference/{prompt_version}/*.json`, keyed by `contentHash` (the field is not called `key`, which gitleaks flags).
- Not done in code: the Google Cloud budget alert and the deployment checklist items (caching, logging, grounding, abuse-logging exemption) are for the project owner at handover.

## Done
- [ ] README §7 checklist
- [ ] Settings in rule 5, `INFERENCE_BACKEND`, `GOOGLE_CLOUD_PROJECT`, `VERTEX_LOCATION`, `AI_*` in `config.py` and `.env.example` (no key values)
- [ ] Deployment checklist items for caching, logging, grounding and the abuse-logging exemption written for B20 and handover (NFR-05)
- [ ] Budget alert set in the Google Cloud project (W §18.3)
