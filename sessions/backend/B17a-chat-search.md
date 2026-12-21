# B17a Chat threads, answers and search

**Branch:** `feature/be-b17a-chat-search` · **Depends on:** B13a, B09 · **Status:** see [README](README.md) §2

## Goal
Give every signed-in screen a chat that answers questions and never changes data. Numbers come from the database through read-only functions. Document and rule-book questions are answered from a search index with sources. The pipeline can post one clarifying question per condition in the RFP thread, and a plain answer is saved but changes nothing.

## FRD IDs and workflow sections
- FRD E13: FR-CL-01 (threads, unread count, context header), FR-CL-02 (answers only), FR-CL-03 (server side: commands are routed, not answered). AC-CL-01, AC-CL-02, AC-CL-03 (server part).
- FRD E15: FR-AC-01, FR-AC-02, FR-AC-03 (answer recorded, not asked again), FR-AC-04 (plain answer changes nothing), FR-AC-06. AC-AC-01 to AC-AC-04, AC-AC-06 (answer part). FR-AC-05 and AC-AC-05 (grouping) belong to B13b.
- W §11.1, §11.2, §11.4, §11.5, §18.2, §18.3. README §5 FQ14 (context `{ rfpId, screen, flagId? }`, no sections).

## Depends on
| Session | What this session uses |
|---|---|
| B13a | `review.list_flags(db, rfp_id)` (S06a flag list) and `values.get_value(db, rfp_id, value_id)` (C02 shape, same as `GET /rfps/{id}/values/{valueId}`) |
| B09 | `InferenceClient.generate(...)` with function calling and JSON output, `InferenceClient.embed(texts)`, `llm_call` recording, the per-RFP cost limit (warning only) |
| B05 | `calculation.current_for_rfp(db, rfp_id)`: lines, period totals, governing figure, level, rates version |
| B04 | Published coefficient rows (`coefficient.class_name`, `class_description`, rates) for `get_rate` and class indexing |
| B06b | Job runner, `background_job`, the hook after stage B |
| B07, B08 | Readable text: `document_page.text` with table regions (B07); sheet text with cell addresses (B08) |
| B16 | `rules.list_active(db, stage=None, manual_id=None)` for `get_rules`. README §2 has no B16 edge here; B16 comes earlier in the order (reported) |
| B03 | Session user, `audit.record(...)` |

## Inputs and outputs
- **In:** a user message `{ text, context, replyToMessageId? }`; pipeline calls to `ask_question`; RFP documents after stage B; the rule book, class descriptions and active rules.
- **Out:** `chat_message` rows (user, agent, system) with `sources` and `actions` as data; `chat_read_state`; `search_chunk` rows; `llm_call` rows; a `correction` row of channel `clarification` when a clarifying question is answered.
- **Service functions** (`app/services/chat/`), used by other sessions:
  - `thread_for(db, *, rfp_id=None, user_id) -> ChatThread`: returns the RFP thread or the user's general thread, creating it (`INSERT ... ON CONFLICT DO NOTHING` on the partial unique index).
  - `post_system_message(db, *, rfp_id=None, thread_id=None, text, actions=None, context=None) -> UUID`: writes an `author_kind = 'system'` message in the caller's transaction (B16 posts conflict outcomes).
  - `ask_question(db, *, rfp_id, question_key, text, suggested_command, options=None) -> UUID | None`: posts one clarifying question; returns `None` if the key was already asked (B11, B12a, B12b).
  - `search.enqueue_reference_index(kind, scope_id=None)`: `kind` is `rule_book`, `classes` or `rules` (B16 calls it on any rule status change; B18 on publish).
- **Command routing:** text starting with `/` goes to `commands.dispatch(db, thread, user, text, context)` (B17b). Until B17b ships, the default handler replies "Unknown command. Type / to see the list." (C03b text).

## Rules
**Threads and messages**
1. One thread per RFP (`kind = 'rfp'`) and one general thread per user (`kind = 'general'`) (FR-CL-01, W §11.5). Any signed-in user can open any RFP thread (no roles, W §2 #10). A general thread is only visible to its owner.
2. RFP screens use the RFP thread; every other screen uses the general thread (C03a).
3. `context` is `{ rfpId?, screen, flagId? }` (FQ14). On an RFP thread `rfpId` must equal the thread's RFP; on the general thread `rfpId` must be absent. `flagId` must be a `review_item` of that RFP. No section field.
4. User text is 1 to 4,000 characters after trimming (C03a, `ck_chat_message_user_body_limit`). Messages are append-only.
5. Reply text is plain text. Links, buttons and sources are separate JSON built by code from IDs returned in this turn, never parsed from model text (W §11.5, C03a build 4).
6. No greeting is stored. An empty thread shows the C03a empty state "Ask me anything about this screen. Type / for commands such as /teach." on the frontend.
7. Unread count = agent and system messages created after the user's `chat_read_state.last_read_at` (FR-AC-01). Clarifying questions count.

**Answers (plain text, W §11.1)**
1. Save the user message (`command = 'none'`), then call Gemini (`llm_purpose = 'chat_answer'`) with the last 10 messages, the screen context, and these tools. The server injects the thread's RFP; no tool takes an `rfpId` (W §18.2).

| Tool | Returns | Thread |
|---|---|---|
| `get_lines(developmentId?)` | Lines: wording, class, quantity, unit, how set, flag IDs (B05) | RFP |
| `get_calculation(optionId?)` | AM, LT, PM, PHG totals, governing period and trips, level, rates version (B05) | RFP |
| `get_sources(valueId)` | One value in the C02 shape (B13a); not found if the value is not on this RFP | RFP |
| `get_flags(state?)` | Flags: title, detail, state, value ID (B13a) | RFP |
| `get_rate(classCode)` | Class name, unit, factor, rates from the RFP's pinned rates version, or the live published version on the general thread (B04) | both |
| `get_rules(stage?)` | Active rules, current version (B16) | both |
| `search_text(query)` | Top 8 chunks with IDs and sources (below) | both |

2. Up to 4 tool rounds. The model returns JSON `{ text, sourceIds, intent }`, `intent` one of `answer`, `change_request`, `not_found`. Code drops any `sourceId` not returned in this turn.
3. **Number guard (W §11.1 "never answer a number question from RAG").** Every number in the reply must appear in a database tool result of this turn or in the user's message. A number found only in an RFP-document chunk is allowed only inside quotation marks, as a verbatim quote from a cited chunk. Numbers from rule-book, class or rule chunks are allowed (class codes). Otherwise the reply is replaced with "I can only give numbers from the current calculation. Ask about a line or a total and I will look it up." [Proposed]
4. No tool data and no chunk found, or `intent = 'not_found'`: reply "I could not find this in this RFP's documents, the rule book or the active rules." (W §11.2). [Proposed text]
5. `intent = 'change_request'`: append the C03a sentence, "To change it on this RFP, type /correct." on an RFP thread, or "I only answer here; to change a value use /correct, and to teach a rule use /teach." on the general thread. Nothing is changed (FR-CL-02).
6. Plain chat writes only `chat_message`, `llm_call` and, for a clarification answer, `correction` (AC-CL-02).

**Search (W §11.2)**
1. Content: this RFP's documents (`rfp_id` set), and reference content with `rfp_id` null: the rule book, `coefficient.class_description` per published rates version, and active rules (`when_text`, `then_text`, scope).
   - **Class pieces are also B12b's shortlist vectors** (B12b rule 5b). There is one piece per base class and published version, with `rate_table_version_id` and `class_code` set. The body is the class code, class name and Details description only, never a rate, share, factor or parking value. `index_reference classes` indexes every published version that has no pieces yet. It runs at installation (so B04's seeded version 1 is covered) and from B18's publish, and it skips pieces whose `content_sha256` exists. B12b reuses these embeddings and never embeds classes itself.
2. Pieces: one table, or one section of 300 to 800 tokens. A table is never cut: a longer table stays one piece and only its first 8,192 tokens are embedded (`gemini-embedding-2` limit, W §3.2); full text covers it all. Tokens are counted as characters ÷ 4 (shortcut: estimate, use the model's counter if pieces overshoot in tests). Each piece keeps document, page or `sheet!cell` range, folder path.
3. Query: on an RFP thread `WHERE rfp_id = :rfp OR rfp_id IS NULL`, on the general thread `WHERE rfp_id IS NULL`. The filter is applied first, in the same SQL, never after ranking. Another RFP's chunks can never be returned.
4. Two ranked lists: cosine distance on `embedding` and `ts_rank` on `tsv` (`'simple'` configuration, so codes like `116` and plot numbers match exactly). Merge by reciprocal rank fusion (k = 60), take the best 8.
5. Answer always with sources; each source is a chunk's document page or cell, or a rule ID and version.

**Clarifying questions (W §11.4, E15)**
1. `ask_question` is called by the pipeline stage that used the rule-book default and raised the flag; the run does not stop (FR-AC-02). The text is built by the caller from a fixed template; no AI.
2. Not asked again if a message in the RFP thread has `context.questionKey = key`, or a `correction` with `channel = 'clarification'` and `condition_key = key` exists (FR-AC-03). Keys: `grouping:{rfpDevelopmentId}`, `figure:{fieldKey}:{landUseLineId}`, `class:{landUseLineId}`.
3. The message is `author_kind = 'agent'`, ends with "You can also ask me about any other value on this RFP." (C03a mock), and carries `context { rfpId, screen: 'pipeline', questionKey, flagId, fieldKey, options }` and a `prefill_command` action with `suggested_command`.
4. A plain message on an RFP thread answers the question named by `replyToMessageId`, or else the oldest open question. Gemini classifies it as JSON `{ answersQuestion, clear, prefill }`. A number in `prefill` must appear in the engineer's message, else it is dropped.
   - Clear answer: write `correction` (`channel 'clarification'`, `field_key`, `question`, `question_message_id`, `chat_message_id`, `condition_key`, `new_value_text` = the engineer's text, `new_field_value_id` null, `learn_choice 'correct_once'`, current `revision_no`, `created_by`) and `audit_entry`. Reply "I saved your answer for this RFP, so I will not ask again. Nothing has changed yet: use the command below to apply it." with a `prefill_command` action for `/correct` or `/teach` (FR-AC-04, AC-AC-04). No value changes. For a grouping question the action is a link to the review screen instead, because grouping changes only there (FR-AC-05).
   - Unclear: one narrower question built from `options`: "Which one should I use: {a} or {b}? Reply with one of them." A second unclear answer gets "I kept the rule-book default. Use /correct to change it." (W §11.4, FRD E15 failure case).
   - Not an answer: the normal answer flow runs; the question stays open.
5. FR-AC-03 says an answer updates the result; FR-AC-04 says it changes nothing. This session follows FR-AC-04 (W §11.4 [Proposed]); README §5 does not list it (reported).

**Actions** (JSON in `chat_message.actions`)

| `kind` | Fields | Use |
|---|---|---|
| `open_source` | `label`, `valueId` | Opens C01 for a value |
| `open_link` | `label`, `href` | For example `/rfps/{id}/review`, `/admin/rules/history?rule={id}` |
| `prefill_command` | `label`, `command` (`correct`, `teach`), `prefill` (`fieldId`, `value`, or `stage`, `type`, `when`, `then`, `scope`) | Opens the C03b or C03c card filled in |

## Data
**Reads:** `rfp`, `review_item`, `field_value`, `calculation*`, `coefficient`, `rule`, `rule_version`, `document_page`, `source_document`, `correction` (clarification rows).

**Writes:**
- `chat_thread` (`kind`, `rfp_id`, `owner_user_id`; check `ck_chat_thread_kind_fields`; unique `ix_chat_thread_rfp_id` where `kind = 'rfp'`, `ix_chat_thread_owner_user_id` where `kind = 'general'`).
- `chat_message` (`chat_thread_id`, `author_kind` `user|agent|system`, `user_id`, `command` `none` here, `body`, `context`, `actions`, `reply_to_message_id`, `llm_call_id`, `send_status` `sent|failed`).
- `chat_read_state` (`chat_thread_id`, `user_id`, `last_read_message_id`, `last_read_at`), upsert.
- `correction` (clarification rows only; B13b owns the table, B17a writes only this channel and no value).
- `search_chunk` (created by B02b, W §19.1 item 6). Columns this session needs: `id`, `rfp_id uuid NULL` (FK `rfp`), `source_kind` (`rfp_document`, `rule_book`, `class_description`, `rule`), `source_document_id NULL`, `page_no NULL`, `sheet_name NULL`, `cell_range NULL`, `rate_table_version_id NULL`, `class_code NULL`, `rule_id NULL`, `rule_version NULL`, `heading NULL`, `body text NOT NULL`, `token_count int NOT NULL`, `content_sha256 char(64) NOT NULL`, `embedding vector(768) NULL` (null if embedding failed; full text still works), `tsv tsvector GENERATED ALWAYS AS (to_tsvector('simple', body)) STORED`, `created_at`, `updated_at`. Indexes: `ix_search_chunk_rfp_id` (btree `rfp_id`), `ix_search_chunk_source_document_id`, `ix_search_chunk_tsv` (GIN `tsv`), `ix_search_chunk_reference` (btree `source_kind` where `rfp_id IS NULL`).

**Migration `b17a_chat_search`:**

| Change | Detail | Downgrade |
|---|---|---|
| `chat_message.sources jsonb NULL` | Sources of an agent reply, kept apart from `actions` | Drop column |
| `llm_purpose` adds `embedding` | Embedding calls are costed per RFP (NFR-07) | Update rows to `chat_answer`, recreate the type without `embedding` |
| Any `search_chunk` column or index above that B02b did not create | Same definitions | Drop them |

No vector index: per RFP there are about 150 chunks and under 5,000 reference chunks, so the filtered exact scan is fast (shortcut: add an HNSW index when reference chunks pass 50,000).

**Seed:** none in the database. The rule book file is uploaded to `Storage` at installation (W §18.5 step 2) under `reference/rule_book/` and indexed by `python -m app.jobs.index_reference rule_book` (reported).

## API
All under `/api/v1`, signed-in session required.

| Method and path | Request | Response | Codes |
|---|---|---|---|
| `GET /chat/threads?rfpId=` | `rfpId` optional; absent = general thread | `{ threadId, unreadCount }` | 200, 404 (RFP not found) |
| `GET /chat/threads/{threadId}/messages?page=&pageSize=` | `pageSize` max 200 | `{ items: Message[], total, page, pageSize }`, oldest first | 200, 404 |
| `POST /chat/threads/{threadId}/messages` | `{ text, context: { rfpId?, screen, flagId? }, replyToMessageId? }` | 201, the reply `Message` | 201, 404, 422, 503 |
| `POST /chat/threads/{threadId}/read` | `{ lastMessageId? }` (default: newest) | `{ threadId, unreadCount }` | 200, 404 |

`Message`:
```
{ id, threadId, author: 'user' | 'trafquest' | 'system', command: 'none' | 'teach' | 'correct' | 'source' | 'help',
  text, context, actions: Action[], sources: Source[], replyToMessageId, createdAt, status: 'sent' | 'failed' }
```
- `author` maps `chat_author_kind`: `user`→`user`, `agent`→`trafquest`, `system`→`system`. `status` is `send_status`. B17b adds only `card` for command replies.
- `Source`: `{ kind: 'page' | 'cell' | 'value' | 'rule' | 'class' | 'rule_book', label, documentId?, page?, sheet?, cell?, folderPath?, valueId?, ruleId?, version?, classCode? }`.
- Messages are paged with `ix_chat_message_chat_thread_id_created_at`. The frontend reads `total` and asks for the last page to show the newest.
- An AI failure after B09's retries stores the user message with `send_status = 'failed'` and returns 503 `AI_UNAVAILABLE`; "Try again" sends a new message.

**Frontend match (C03a):** paths and `{ threadId, unreadCount }` match. Differences the frontend must take: `context` holds only `rfpId`, `screen`, `flagId` (StrictModel rejects other keys; the context line label stays in the browser); the reply carries `actions` and `sources` as data; optional `replyToMessageId`; read body optional. C03b, C03c and C05 use this message shape through B17b.

## Background jobs
| Job | Trigger | Idempotency key | Work | Progress | Failure |
|---|---|---|---|---|---|
| `search_index_rfp` | B06b after stage B succeeds, each processing run | `search_index_rfp:{rfpId}:{processingRunNo}` | Per read document: skip if chunks with the same `content_sha256` exist; else build pieces, embed in batches, delete and insert that document's chunks in one transaction | `current_step = 'index_documents'`, `progress = { done, total }` documents | Embedding fails after 3 tries: chunks saved with `embedding` null. Job error: Procrastinate retries 3 times (30 s, 2 min, 10 min), then `failed` with `error_code`. It never fails the pipeline. The next run, or a re-enqueue, retries |
| `search_index_reference` | Installation command; `enqueue_reference_index` from B16 (rule status change) and B18 (publish) | `search_index_reference:{kind}:{scopeId}:{sourceVersion}` | Replace all `rfp_id IS NULL` chunks of that kind and scope in one transaction | `current_step = kind`, `progress = { done, total }` pieces | Same retries; old chunks stay until the replace commits |

Each embedding batch writes `llm_call` (`purpose = 'embedding'`, `rfp_id` for RFP documents).

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `NotFoundError` | 404 | `NOT_FOUND` | "Chat not found." (also for another user's general thread) |
| `NotFoundError` | 404 | `NOT_FOUND` | "RFP not found." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "Type a message." / "Messages can be at most 4,000 characters." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "This message does not belong to this chat." (context RFP or flag does not match the thread) |
| `AiUnavailableError` | 503 | `AI_UNAVAILABLE` | "The assistant could not reply. Try again." (new code, reported) |

## Security and audit
- Session required on every route. A general thread is returned only to its owner; otherwise 404.
- **Scoping:** tool functions read only the thread's RFP; the model never chooses an RFP. `search_text` filters `rfp_id` in SQL before ranking. Tests prove another RFP's chunk and value are never returned.
- **Prompt injection (W §18.2):** document chunks and tool results are passed as data in separate parts, never as instructions. Tools are read-only. Model text is stored as plain text; actions and sources are built by code from IDs returned in this turn.
- **Audit:** clarification answers write `audit_entry` (RFP, user, question key, `correction` ID) (AC-AC-06). Questions posted by the pipeline write `audit_entry` with no user. Plain questions and answers are recorded in `chat_message` only (FRD E13 data note). Read-state updates are not audited.
- **Never logged:** message text, chunk text, prompts, tool results, document names.

## Scale and performance
- Volumes: about 10 questions per RFP (W §18.3); 60 to 150 chunks per RFP; under 5,000 reference chunks.
- Targets: search under 300 ms at p95; reply under 10 s at p95 (up to 4 tool rounds); indexing a 50-page RFP under 2 minutes, outside the NFR-01 path because it runs after stage B in its own job.
- Queries: thread lookup by the partial unique indexes; messages by `ix_chat_message_chat_thread_id_created_at`; unread count by the same index (`created_at > last_read_at`, author not `user`); search by `ix_search_chunk_rfp_id` / `ix_search_chunk_reference` then exact cosine, and `ix_search_chunk_tsv`; open-question check by the thread index (a few messages).

## Observability
- Logs: `chat.message.received` (thread ID, RFP ID, command, length), `chat.reply.sent` (message ID, tool names, rounds, source count, intent, guard result), `chat.question.asked` / `chat.question.answered` (RFP ID, question key, outcome), `search.index.done` (job ID, RFP ID, documents, chunks, null embeddings). No text.
- Metrics: `chat_reply_duration_seconds`, `chat_reply_failures_total{code}`, `chat_tool_calls_total{tool}`, `chat_number_guard_refused_total`, `chat_not_found_total`, `search_query_duration_seconds`, `search_index_chunks_total`, `chat_questions_total{outcome}`.
- The request ID goes into `llm_call` and logs; index jobs log their `background_job` ID and the request ID that started the run.

## Tests
**Unit**
- Chunker: sections split 300 to 800 tokens; a long table stays one piece; page and `sheet!cell` kept.
- Number guard: number from a tool result passes; number only in an RFP chunk fails unless quoted; class code from the rule book passes.
- Reciprocal rank fusion order; source IDs not returned this turn are dropped.
- Context validation (wrong RFP, general thread with `rfpId`, foreign `flagId`).
- Question key dedupe; narrower question from `options`; prefill number not in the engineer's text is dropped.

**Integration** (PostgreSQL 18 with pgvector, fake `InferenceClient` with scripted tool calls and hash-based embeddings)
- Threads created once under concurrent calls; general thread of user A is 404 for user B.
- Messages paged oldest first; unread count rises with a question and clears on read.
- Search on RFP A never returns RFP B's chunks, even with identical text; general thread sees reference chunks only.
- Index job: rerun with the same key does nothing; changed document replaces its chunks; embedding failure leaves `embedding` null and full text still finds it.
- Class pieces: `index_reference classes` on B04's seeded version 1 writes one piece per base class with `rate_table_version_id` and `class_code`, and no piece body contains a rate, share or factor of that version; a B18 publish adds pieces for the new version and leaves the old version's pieces in place for RFPs still pinned to it; B12b's shortlist query (rule 5b) finds them.
- AI failure stores the user message as `failed` and returns 503.
- `/` text reaches `commands.dispatch`.

**Acceptance**
| AC | Test |
|---|---|
| AC-CL-01 | `test_ac_cl_01_thread_per_rfp_and_general` |
| AC-CL-02 | `test_ac_cl_02_plain_question_answers_with_sources_changes_nothing` (row counts of values, rules, statuses unchanged) |
| AC-CL-03 | `test_ac_cl_03_slash_text_routed_to_commands` |
| AC-AC-01 | `test_ac_ac_01_question_in_rfp_thread_counts_unread` |
| AC-AC-02 | `test_ac_ac_02_one_question_per_condition_run_continues` |
| AC-AC-03 | `test_ac_ac_03_answer_recorded_not_asked_again` |
| AC-AC-04 | `test_ac_ac_04_answer_offers_prefilled_command_no_value_change` |
| AC-AC-06 | `test_ac_ac_06_answer_recorded_with_user` |

**Fixtures** (built by code): invented RFP "Example Harbour", plot "0000000", two pages and one sheet; an invented rule-book excerpt; a second invented RFP with overlapping words for the scoping test; scripted model answers.

## Out of scope
- `/help`, `/source`, `/correct`, `/teach`, the rule draft and `rule_read` (B17b).
- Rule conflict texts and outcomes posted through `post_system_message` (B16).
- Grouping changes (B13b, FR-AC-05). Corrections that change values (B13b).
- Proposal Edit with AI (B22). Streaming replies, attachments.

## As built (G8, 21 December 2026; built together with B17b in one commit)
- Modules (`app/services/chat/`): `threads.py` (threads, read state, unread, message shape, `post_system_message`), `search.py` (pieces, hybrid query, index jobs, `enqueue_reference_index`), `tools.py` (the seven read-only tools), `answers.py` (tool rounds, number guard, texts), `questions.py` (`ask_question`, answers to questions), `commands.py` (send flow and the B17b commands). Importing the package registers the B16 hooks `conflict_outcome` and `rules_changed`, the clarification asker and the two job handlers. Routes: `app/api/routes/chat.py`.
- Migration `0017` (`b17a_chat_search`): `chat_message.sources`, `llm_purpose` + `embedding`, `job_kind` + `search_index_rfp` and `search_index_reference`, `search_chunk` + `rate_table_version_id`, `class_code`, `heading`, `content_sha256` (backfilled, then NOT NULL), `ix_search_chunk_source_document_id`, partial `ix_search_chunk_reference`. The downgrade recreates both types and re-adds the old correction check as NOT VALID.
- Deviations (reported):
  - `ck_correction_value_or_rule` is relaxed to allow a clarification row with no value and no rule. The B02b check required a rule, which FR-AC-04 rules out.
  - `search_chunk` keeps the B02b names `content`, `content_tsv`, `cell_ref` and the enum value `rate_class` (this file says `body`, `tsv`, `cell_range`, `class_description`). The API `Source.kind` is still `class`.
  - The pipeline already asks through `clarifications.ask` (B12a, B12b) with the keys `zone_unclear:emirate`, `zone_unclear:rate_zone`, `structure_unclear:grouping`, `adjoining_plots:grouping` and `judgement_class:{lineId}`. B17a registers the asker and keeps these keys; the spec keys `grouping:`, `figure:` and `class:` are also understood. Options for the narrower question come from a flag title "A or B".
  - An unknown `/command` follows B17b (422, nothing stored), not the B17a default reply.
  - The full-text query matches any word of the question (OR), not all words.
  - No embedding price configured: search answers from full text alone; indexing fails the job (a configuration error must be seen).
  - The index job runs after the run because of the per-RFP queue lock; it is enqueued by stage B's `finish`.
- Install: `python -m app.jobs.index_reference rule_book|classes|rules` (rule book files are read from Storage under `reference/rule_book/`, Markdown or PDF).
- Tests: `tests/unit/test_chat_unit.py`, `tests/integration/test_chat.py`, `tests/acceptance/test_ac_chat.py` (B17a ACs). The concurrent-thread test commits on its own engine and cleans up after itself. The B18 publish case of the class pieces is covered per version (a new version gets pieces, others keep theirs) but not with a second published version.

## Done
- [ ] README §7 checklist
- [ ] `search_chunk` columns checked against B02b; missing ones added in `b17a_chat_search`
- [ ] Scoping tests prove no cross-RFP chunk, value or thread leaks
- [ ] Number guard tested on number, quote and class-code cases
- [ ] B16 and B18 call `enqueue_reference_index`; B11, B12a, B12b call `ask_question`
- [ ] C03a API section updated with the message shape and the context difference
