# Key Bot Settings

Bot settings are changed through **seven thematic tools**. Each takes `instance_id` and the changes in a `body` object — pass only the fields you change, the rest stay as they are. Each returns the updated bot (same shape as `get_instance`).

| Tool | Covers |
|---|---|
| `update_instance_main` | name, instruction, welcome buttons, wait before processing, system event after a dialogue |
| `update_instance_messages` | message history, images, voice-message transcription, reply splitting and delays, header/footer, replacements, saving function calls |
| `update_instance_dialogue_control` | employee interception, stop / resume / ignore patterns, anti-spam limits, notifications |
| `update_instance_functions` | standard functions (memory, stop dialogue, ignore message, tags, call manager, call transfer, blacklist, cancel reminders), FAQ-search function settings, connected Vector Knowledge Bases |
| `update_instance_schedule` | time zone, working hours and date exceptions, behaviour while inactive, connected follow-up groups and their schedule |
| `update_instance_safety` | media sent to the model, data retention, personal data masking, action control and fact control |
| `update_instance_llm` | model and LLM parameters, randomness, answer token limit, function call limits, structured answer |

> `update_instance_mcp` (the old all-in-one tool) is **deprecated** and will be removed — don't use it; call the thematic tool instead.

**Objects that are replaced entirely.** Some nested objects are not merged: `system_event_settings`, `transcription_settings`, `anti_spam_settings`, `security_settings`, `work_days`, `scheduled_event_work_days`, the date exception dicts, and every pattern / ID list. Read the current value from `get_instance`, change it, and send the whole object — omitted fields are reset to defaults.

Voice-mode settings have their own tools — see `references/voice-agent.md`.

## LLM & Generation — `update_instance_llm`

- `llm_code` — model used in production; `test_llm_code` — model used only in the test chat (does not affect live dialogues)
- `llm_settings.reasoning_effort` — reasoning depth: `minimal` / `low` / `medium` / `high`
- `llm_settings.web_search` — enable internet search (configure `country` and optionally `allowed_domains`)
- Use `get_llm_list` to fetch the current list of available models before setting `llm_code` or `test_llm_code`.
- Requires a plan that allows changing model settings — otherwise `USER_ACTION_FORBIDDEN`.
- `randomness` — response randomness (integer 0–100): `0` = most deterministic, `10` = balanced, `20` = creative. The UI shows this as Стабильность / Сбалансированность / Креативность.
- `llm_settings.verbosity` — response length: `low`, `medium`, `high`. Use `low` for support bots and marketplaces, `high` for detailed explanations.
- `max_answer_tokens` — hard cap on tokens in the bot's response, reasoning included. When the model hits it, the turn fails with `llm_incomplete_response` and the dialogue stops with an error, so don't lower it to make answers shorter: set the length in the instruction or with `verbosity`. If a long answer does not fit a channel, split it with `answer_split`.
- `structured_answer` — JSON-mode / custom `json_schema` response settings (see Response Formatting below).
- `parallel_tool_call_limit` — functions callable simultaneously per turn (field default: `1`, `-1` = no limit). Raise it if a scenario legitimately needs several tool calls in one turn.
- `tool_call_limit` (1–20) — how many function calls the bot may make within one answer. Only integrators can change it (from an employee profile — with the Developer role or higher); for other users passing it fails with `USER_ACTION_FORBIDDEN`. The current value is returned by `get_instance` in the `integrator` block, which other users don't get.

## Main Settings — `update_instance_main`

- `name` — bot name (up to 255 chars)
- `instruction` — the system prompt (up to 500 000 chars); a template, see `references/writing-prompts.md`
- `starting_message_list` — up to 10 suggestion buttons at dialogue start (each with `title` up to 128 chars and `text` up to 1024). Useful for website widgets and Telegram bots.
- `merge_message_time_seconds` (0–120) — wait this long before processing, merging rapid client messages into one turn. `test_merge_message_time_seconds` — the same for the test chat (`null` = as in live dialogues).
- `system_event_settings` — a background event that runs `timedelta_hours_for_run` hours after the last message of a dialogue (`null` = never):
  - `add_dialogue_tags_settings` — tag the dialogue: `tag_pairs` (`{"<tag ID from get_knowledge_tags>": "when to set it"}`), optional `instruction`, `clean_old_tags` (remove previous tags first); `null` = don't tag
  - `run_vector_knowledge_base_update_list` — Vector Knowledge Bases of the bot to update from the dialogue

## Dialogue History — `update_instance_messages`

`message_history_settings` controls how much context is passed to the LLM each turn. It is an object with **three required fields** — `type`, `time_minutes` (1–43200), `last_messages_first_index` (0–1000) — pass all three even if only one matters for the chosen type:

| Value | Behavior |
|---|---|
| `enabled` | Full history |
| `disabled` | No history |
| `last_time` | Last N minutes — set duration via `message_history_settings.time_minutes` |
| `last_messages` | Last N messages — set count via `message_history_settings.last_messages_first_index` |

`save_function_messages` — whether function call messages are kept in the dialogue history. Disabling reduces context size and lowers costs.

## Image Handling — `update_instance_messages`

- `image_description_mode`:
  - `disabled` — images from clients are ignored
  - `vision` — LLM sees the image directly (requires a vision-capable model)
  - `if_not_found_in_knowledge_base` — first tries to match the image to an FAQ Document's images; if no match, a helper model describes the image and passes the text to the bot; use for models without native vision support. Images for visual search are attached to FAQ Documents in the dashboard only — MCP can read them (`connected_images`) but not add or delete them.
  - `always` — always describe images with a helper model regardless of KB match
- `image_description_instruction` — custom instruction (up to 1024 chars) passed to the helper model when describing client images. Use to focus on domain-specific attributes (e.g., "describe the product name and defect type").

## Voice Messages from Clients — `update_instance_messages`

Voice messages are transcribed to text before the bot sees them. `transcription_settings` = `{provider, language}`: `provider` from `get_transcription_provider_list`, `language` — a code from that provider's languages (default `auto`). The object is replaced entirely.

## Response Formatting

- `structured_answer` (`update_instance_llm`) — default mode: bot can send images/files by URL and split one response into multiple sequential messages. Set `chat_instruction` (up to 1000 chars) for formatting guidance. Custom `json_schema` mode makes the bot always return raw JSON.
- The rest is in `update_instance_messages`:
  - `answer_split` — `{rules, chunk_size}`: how the reply is split into sequential messages. `rules`: `do_not_split`, `by_symbols`, `by_symbols_nearest_word` / `_sentence` / `_line`, `by_tokens_nearest_word` / `_sentence` / `_line`, `by_words`, `by_paragraphs`, `by_paragraphs3`, `by_lines`, `by_sentences`, `by_markdown_sections`, `by_markdown_sections_paragraphs`, `by_markdown_sections_paragraphs3`; `chunk_size` (1–1024) — units of the rule per message
  - `send_message_sleep_seconds` — static delay (0–60 s) before sending a message to the channel
  - `send_message_dynamic_sleep` — dynamic delay based on message length; overrides the static delay for text
  - `message_header` / `message_footer` — static text sent before / after every bot reply (`null` = none)
  - `replacement_patterns` — up to 25 find/replace pairs applied to all bot replies. Each entry: `pattern`, `replacement` (up to 100 chars each), `can_be_part_of_word` (default false). The list is replaced entirely.
- There is no bot-level `fallback_message` field. A replacement answer is configured per check in Answer Guardrails (`action.message` / `action.final_action.message`, see `references/call-conditions.md`) or as the default phrase of Action Control (see Safety below).

## Dialogue Control — `update_instance_dialogue_control`

Patterns (up to 25 per list; each entry: `pattern` up to 1000 chars, `can_be_part_of_word`; every list is replaced entirely):
- `stop_dialogue_patterns` — if a client message matches, the bot stops responding until resumed
- `resume_customer_dialogue_patterns` / `resume_employee_dialogue_patterns` — patterns that re-activate a stopped bot
- `ignore_customer_patterns` / `ignore_employee_patterns` — matching messages are skipped (`ignore_employee_patterns` = employee messages that don't interrupt the bot). Extra flag `dont_add_message` — also exclude the message from dialogue history

**Employee interception:**
- `interception_by_employee` — when a manager writes in the same channel chat, the bot freezes so the human can handle the conversation
- `ignored_employee_messages_count` — number of first employee messages in a dialogue that don't trigger interception
- `sleep_time_minutes` — after a stop (interception, stop pattern or the stop-dialogue function) the bot resumes after this many minutes; `-1` = never resume automatically

**Anti-spam** — `anti_spam_settings` (replaced entirely; omitted limits become `null` = no limit). When a limit is hit, the bot stops responding:
- `dialogue_message_limit` (1–1000) — max messages per dialogue; `dialogue_message_limit_role` — whose messages count: `all` (default), `ai`, `customer`
- `dialogue_token_limit` (1000–1 500 000) — max dialogue cost in tokens
- `customer_identical_message_limit` (2–20, default 5) — max identical client messages in a row
- `anti_spam_period_hours` (1–720) — window for the message and cost limits; `null` = the history window if it is time-based, otherwise the whole dialogue
- `limit_exceeded_message` — text sent to the client when a limit is hit (`null` = none); `translate_limit_exceeded_message` — translate it to the dialogue's language

**Notifications** — `notification_settings` (`null` = defaults), used in manager notifications (Telegram / Messenger MAX):
- `summary_settings` — `{count_messages (1–50, null = all), instruction (null = default)}`: dialogue summary in notifications
- `document_used_template` — notification text when the bot retrieves a knowledge base file (up to 1024 chars). A template (see `references/writing-prompts.md`); the available variables are listed in `notification_settings.document_used_placeholders` of `get_instance`

Notifications themselves are switched on per object: `notify_on_call` / `notify_if_called` on Custom Tools and FAQ Documents. `refuse_on_call` on a Custom Tool makes the bot skip the reply to the triggering message.

## Standard Functions & Knowledge Bases — `update_instance_functions`

Standard functions — see `references/standard-functions.md`. Stop dialogue, ignore message, tags, call manager, call transfer and blacklist are passed inside the `builtin_functions` object; memory (`memory`) and cancel reminders (`reminder_settings`) — at the top level of `body`.

- `vector_knowledge_base_id_list` — up to 10 connected Vector Knowledge Bases (`list_vector_knowledge_bases`); the list is replaced entirely
- `get_file_text_function_settings` — the FAQ-search function (`get_file_text`):
  - `force_choice_pattern_list` — **KB Keywords / forced retrieval**: up to 25 patterns; if the client's message matches one, the bot must call the function before responding (each entry: `pattern` up to 100 chars, `can_be_part_of_word`)
  - `notify_on_non_existent_name` — notify when the model asks for a file that doesn't exist
  - `tag_list` — dialogue tags set when the function is called
  - `description` — override of the function's description for the model; only integrator accounts can change it, for clients it fails with an access error

## Working Hours & Follow-Ups — `update_instance_schedule`

- `timezone_name` — IANA name such as `Europe/Moscow` or `America/Chicago` (not a numeric offset)
- `work_days` — `{"Mon": ["09:00:00-18:00:00"], ...}` for `Mon`–`Sun`. Replaced entirely: a day you omit becomes round-the-clock, an empty list = day off, all days empty = round-the-clock
- `work_date_exception_dict` — exceptions for specific dates: `{"2027-01-02": ["10:00:00-15:00:00"], "2027-01-01": []}` (date in the bot's time zone, empty list = day off). Replaced entirely; past dates are dropped
- `work_yearly_exception_dict` — yearly exceptions by `MM-DD`, same format
- `save_messages_if_inactive` — save incoming messages to dialogue history even when the bot is inactive (outside working hours or paused)
- `send_messages_after_inactive` — when the bot becomes active again, reply to messages that arrived while it was inactive
- `scheduled_event_groups_after_instance` / `scheduled_event_groups_after_employee` — follow-up groups started after every bot / employee message (see `references/follow-ups.md`)
- `schedule_messages_activation_use_instance_model` — use the bot's own model to check follow-up trigger conditions
- `scheduled_event_work_days` — own schedule for follow-ups with `only_working_time: true`, same format as `work_days`; date exceptions don't apply to it. `null` (or all days empty) = the bot's working hours with exceptions

## Safety & Answer Checks — `update_instance_safety`

`security_settings` (replaced entirely — pass all fields):
- `personal_data_masking` — masks personal data before it is sent to the model (Russian Federal Law №152-ФЗ): an object = on, `null` = off; `birth_dates` — also mask birth dates. Only the request to the model is masked: in the model's answer and function arguments the real values are put back before the answer is sent and the functions run, so a webhook always receives real data. A real phone number in a webhook does not mean that masking was off
- `send_media_to_llm` (default `true`) — pass images and files from messages to the model
- `dialogue_ttl_days` / `dialogue_message_ttl_days` (3–90, default 45) — how long dialogues and messages are kept; message retention longer than dialogue retention is cut down to it. A dialogue is deleted by the date of its last change, a message by its own date: a long dialogue can still exist without its old messages

`output_guard` — checks of the bot's answer before sending (only the passed fields change):
- `action_control_settings` — **Action Control**: with `is_enabled` the bot doesn't claim actions it didn't perform ("booked", "sent"). `default_fallback_message` — phrase sent instead of a rejected answer for all checks without their own phrase (`null` = the answer is just not sent); `default_call_manager`, `default_stop_dialogue` — notify the manager / stop the dialogue when a check fires; `internal_error_fallback_message`, `internal_error_call_manager` — what to do if the bot's turn fails with an internal error
- `strict_grounding` — **Fact Control**: with `is_enabled` the bot answers only from the knowledge base. `question_pattern_list` — up to 25 topics (word or regex over the client's message) where this applies; empty = every message. `fallback_message` — "I'll check and get back to you" phrase when the knowledge base has no answer (`null` = Action Control's default phrase if it is on, otherwise the answer is not sent); `call_manager`, `stop_dialogue`. Requires a plan with Fact Control

Custom checks of the answer by a condition are Answer Guardrails — see `references/call-conditions.md`.

## RAG / Vector Search Settings

There are no instance-level `vector_search_*` fields. Retrieval tuning lives on the retrieval object itself:
- **Vector Knowledge Base** — search depth and threshold are not configurable via MCP. See `references/kb-vector-knowledge-base.md`.
- **Vector Document** — `top_n` / `similarity_threshold` per search function, set via `update_vector_document_search_function`. See `references/kb-vector-document.md`.

## Not Available via MCP

- `fake_call` (first-message auto-call of Custom Tools) — see `references/custom-tools.md`
- Channels and Integrations — see below

## Channels & Integrations

**Channels** — communication surfaces connected to a bot:

| Category | Available channels |
|---|---|
| CRM systems | amoCRM, Kommo, Bitrix24 (маркетплейс), Bitrix24 (веб-хуки), RetailCRM, GetCourse |
| Messengers | Telegram, WhatsApp, Max (личный чат), Бот Max (Max-боты), Wazzup |
| Social networks | VK, Instagram, Facebook |
| Website chats | Suvvy Widget, Jivo |
| Marketplaces | Wildberries, OZON, Яндекс.Маркет, Avito |
| Helpdesk systems | UseDesk, PlanFix, Omnidesk, HelpDeskEddy |
| Omnichannel platforms | Umnico |
| Voice | Inbound/outbound calls |
| Personal | API (Персональный канал) |

**Integrations** — pre-built connectors that add tools once attached to a bot:

| Category | Available integrations |
|---|---|
| Booking systems | YCLIENTS, ALTEGIO, MedFlex, SquareUp |
| Payment systems | YooKassa, Prodamus |
| Calendars | Google Calendar |
| Notifications | Telegram, MAX |
| CRM systems | AmoCRM, Kommo |

> **Limitation:** Channels and Integrations cannot be configured via MCP. If they are needed, the user must set them up manually in the Suvvy dashboard.

## Organization & Multi-profile

**Profile switching (agency/integrator use)** — pass the optional `active_user_id` parameter on **every tool call** to operate in a client's workspace. No separate "switch" call is needed — the parameter is stateless and takes effect per-request.

To find the `user_id`, use `get_user_list` — paginated, supports search via `query` (email or company name). Use `get_info_about_self_user` (with `active_user_id`) to confirm which profile is active.

> **Do not mention `active_user_id` to the user.** Handle profile switching transparently: ask which client's account to work with, then pass the parameter silently on all subsequent calls.

> **After switching to a new profile, always call `get_info_about_self_user` immediately** to verify the switch succeeded before doing anything else.

Error codes when switching profiles:
- `MCP_SWITCH_FORBIDDEN` (403) — token lacks switch permission or target account is inaccessible
- `MCP_CLIENT_NOT_FOUND` (404) — target account not found
- `AUTH_PARTNER_ACCESS_FORBIDDEN` (403) — target user has disabled partner access; they must open the Suvvy dashboard and enter that client's password to grant access before retrying

**Bot folders** — pass `folder_id` to `create_instance` to place the new bot in a folder. There is currently no MCP tool for listing bots filtered by folder: `get_instance_list_mcp` returns all of the user's non-marketplace bots regardless of folder, with no `folder_id` filter parameter.
