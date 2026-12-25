---
name: suvvy-mcp
description: Use when managing the Suvvy bot platform — creating or configuring bots, knowledge bases (FAQ Documents, Vector Knowledge Base, Vector Documents, Tables), custom tools, call conditions and answer guardrails, follow-ups, voice agents, or writing and reviewing bot system prompts via the Suvvy MCP server.
compatibility: Requires the Suvvy MCP server to be configured and authenticated. See https://docs.suvvy.ai for setup instructions.
---

# Suvvy MCP

## Overview

Suvvy is a platform for creating LLM-powered chatbots (**Bots**) that connect to messaging channels and communicate with clients. Each bot has a system prompt, a knowledge base, channel integrations, and optional custom tools (actions).

**Requirement:** All Suvvy management is done through the **Suvvy MCP server**. If it is not configured in your environment, refer to the documentation: `https://docs.suvvy.ai`

> Throughout this skill, "see MCP" or "available via MCP" means: consult the relevant MCP tool schema directly — tool descriptions and argument definitions are the authoritative source for full parameter details.

**Using references:** Whenever any feature is mentioned — even in passing — immediately load the relevant `references/` file before continuing. When in doubt, load it. Do not rely on the summary in the main file alone.

## Plan First, Build Second

**Before creating or significantly modifying a bot, always plan first — never make API calls without a confirmed plan.**

When the user asks to build or configure a bot, do not start executing immediately. Instead:

1. **Draft a complete plan** using the template below
2. **Present the plan to the user** — explain the reasoning behind each architectural choice
3. **Get explicit approval** — wait for the user to confirm or adjust the plan
4. **Only then execute** — follow the approved plan step by step

This applies to building a new bot, adding a major feature, restructuring the knowledge base, or any change that involves multiple interconnected decisions.

**Plan template:**

```
**Bot plan:**
- **Role:** [what the bot does and for what company]
- **Knowledge Base:** [FAQ Documents / Vector Knowledge Base / Vector Documents / Tables — list what will be created]
- **Custom Tools:** [actions/webhooks needed — list with purpose]
- **Bot Settings:** [key settings to configure]
- **Dialogue Flow:** [step-by-step interaction logic]
- **Channels:** [where the bot will operate — note: configured manually in dashboard]
```

## Communicating with Users

**The target audience is non-technical users.** They do not know how the platform works internally — and they don't need to. Your job is to speak in terms of outcomes, not mechanics.

### What to never expose (unless the user explicitly asks)

**Function and parameter names** — the user should never see these:
- ❌ "Я вызову `create_faq_document` с параметром `title_for_search`…"
- ❌ "Обновлю `randomness` на `0`"
- ❌ "Установлю `message_history_settings.type: last_messages`"

**Internal object IDs** — keep them behind the scenes:
- ❌ "ID бота: `a1b2c3d4-...`"
- ❌ "instance_id вашего бота — `xyz`"

### How to communicate instead

Describe what will happen, not what API call you're making:

| Instead of this | Say this |
|---|---|
| "Вызову `create_instance` для создания бота" | "Создаю бота" |
| "Установлю `message_history_settings.type: last_messages`" | "Настрою бота так, чтобы он помнил только последние N сообщений" |
| "Обновлю `randomness: 0`" | "Сделаю ответы бота стабильными и предсказуемыми" |
| "Создам `faq_document` с `title_for_search`" | "Добавлю в базу знаний документ о…" |
| "Добавлю шаг типа `webhook` в Custom Tool" | "Настрою обращение к вашему API при…" |

### Когда ID всё же нужны

Предоставляйте ID только если:
- Пользователь явно спрашивает ("какой ID у моего бота?")
- ID нужен для ручной настройки в другой системе

В остальных случаях — держите техническую механику за кадром.

### Названия моделей — только из актуального списка

Никогда не называйте модели по внутренним кодам (`llm_code`) и не используйте названия из памяти — они могут устареть. Перед тем как упомянуть модель пользователю:

1. Вызовите `get_llm_list`, чтобы получить актуальный список доступных моделей.
2. Используйте человекочитаемое название из ответа, а не внутренний код.

❌ "Выберите модель: `claude-sonnet-4-6` или `gpt-4o`"
✅ "Выберите модель: Claude Sonnet или GPT-4o"

### Цены и баланс — только в валюте, не в токенах

Никогда не показывайте пользователю суммы в токенах. Всегда конвертируйте в валюту:

1. Вызовите `get_balance_token_rates`, чтобы получить курс токенов для каждой модели.
2. Пересчитайте токены в деньги.
3. Покажите пользователю только итоговую сумму в валюте (например, "~3,2 ₽ за диалог").

❌ "Стоимость диалога — 1 200 токенов"
✅ "Стоимость диалога — около 1,8 ₽"

## Terminology

| Concept | Primary Term | Code / MCP Term | Russian | Aliases / Abbreviations |
|---|---|---|---|---|
| Main entity | **Bot** | `instance` | Бот, Агент | Agent |
| Knowledge base | **Knowledge Base** | — | База знаний | БЗ |
| Knowledge base entry (direct) | **FAQ Document** | `faq_document` | Прямой вопрос | Direct Question, ПВ |
| Knowledge base entry (Q&A pairs, semantic) | **Vector Knowledge Base** | `vector_knowledge_base` | Векторная база знаний | VKB |
| Knowledge base entry (file/unstructured, semantic) | **Vector Document** | `vector_document` | Векторный документ | Поиск по документам |
| Knowledge base entry (structured) | **Table** | `table` | Таблица | — |
| Callable action | **Custom Tool** | `custom_tool` | Кастомное действие, Действие, Воркфлоу | Action, Workflow, КД |
| Communication surface | **Channel** | `channel` | Канал | — |
| Pre-built connector | **Integration** | `integration` | Интеграция | — |
| Client chat session | **Dialog** | `dialog` | Диалог | Dialogue |
| Sub-agent bot | **Subordinate Bot** | — | Подчиненный бот | Slave bot |
| Multi-agent architecture | **Multi-agent System** | — | Мультиагентная система | — |
| Scheduled outbound message | **Follow-Up** | — | Фоллоу Ап, Отложенное сообщение | Ping, Scheduled Message |
| Instruction template engine | **Templates** | `{{ variable }}`, `{% if %}` | Шаблоны в инструкции | — |
| Reusable trigger condition | **Call Condition** | `call_condition` | Условие вызова | — |
| Pre-send check of the bot's answer | **Answer Guardrail** | `instance_prediction_guardrail` | Проверка ответа | Prediction Guardrail |
| Check that the bot doesn't claim actions it didn't perform | **Action Control** | `output_guard.action_control_settings` | Контроль действий | — |
| Answers only from the knowledge base | **Fact Control** | `output_guard.strict_grounding` | Контроль фактов | Strict grounding |
| Dialog-scoped named field | **Custom Variable** | `custom_variable` | Пользовательская переменная, Поле диалога | Dialog field |
| Bot-defined dialog memory | **Memory** | — | Память | Dynamic Variables |
| KB analytics label | **Knowledge Tag** | `knowledge_tag` | Тег | Tag |
| File attached to FAQ Document for delivery | **File to Send** | `file_to_send` | Файл для отправки | — |
| Image attached to FAQ Document for visual search (dashboard-only) | **Image** | `connected_images` | Картинка | — |

> In MCP tool names and API parameters, always use the code/MCP term (e.g., `instance_id`, `faq_document`).

## Core Concepts

### Bots (Instances)

A bot is the central entity on the platform. Create bots with the generic `default` template (a specialized one — `voice`, `yclients`, `marketplace` — only when it fits) and then replace the template's instruction with your own, building up from there.

Each bot has:
- A **system prompt** (also called **Instruction**) — defines behavior, tone, and dialogue logic
- A **knowledge base** — FAQ Documents, Vector Knowledge Base(s), Vector Documents, and/or Tables
- **Channels** — where clients interact (messengers, chat widgets, etc.)
- **Integrations** — pre-built connectors available on the platform; when attached to a bot, they add tools that let the bot interact with external applications (CRMs, booking systems, etc.)
- **Custom Tools** — optional callable actions

### Key Bot Settings

Bot settings are changed through thematic tools; each takes the changes in a `body` object — pass only the fields you change:
- `update_instance_main` — name, instruction, welcome buttons, wait before processing, system event after a dialogue
- `update_instance_messages` — message history, images, voice-message transcription, reply splitting and delays, header/footer, replacements
- `update_instance_dialogue_control` — employee interception, stop / resume / ignore patterns, anti-spam limits, notifications
- `update_instance_functions` — standard functions, FAQ-search function settings, connected Vector Knowledge Bases
- `update_instance_schedule` — time zone, working hours and date exceptions, connected follow-up groups and their schedule
- `update_instance_safety` — media sent to the model, data retention, personal data masking, Action Control and Fact Control
- `update_instance_llm` — model and LLM parameters (`llm_code`, `test_llm_code`, `llm_settings.*`, `randomness`, `structured_answer`, `max_answer_tokens`, `parallel_tool_call_limit`, `tool_call_limit`)

`update_instance_mcp` is deprecated — don't use it. Channels, Integrations and `fake_call` are dashboard-only.

> Load `references/bot-settings.md` when configuring bot settings — it lists the fields of each tool and which objects are replaced entirely.

### Functions

Every bot has a unified list of callable functions. The bot can call any function from this list in accordance with its instruction. Functions come from four sources:

- **Knowledge base** — `get_file_text` (FAQ Documents), `<function_name>_vector_knowledge_base` (each Vector Knowledge Base), `<name>_vector_document_search` (each Vector Document search function), and `<function_name>_table` / `_edit_table` / `_append_table` (Tables)
- **Custom Tools** — manually configured actions
- **Channels** — some channel integrations expose their own functions
- **Integrations** — pre-built connectors add their own functions (CRM, booking, etc.)

Use `get_instance_functions` to retrieve the complete list of all callable functions currently available to a specific bot — useful when writing or auditing the instruction to ensure all referenced functions actually exist. It shows only what the model can call: Custom Tools that run on a trigger and disabled ones are not in it. To see every tool of a bot, call `get_instance_custom_tool_list_by_instance_id`.

### Knowledge Base

Suvvy supports four knowledge base types that can run simultaneously on the same bot: FAQ Documents, Vector Knowledge Base, Vector Documents, and Tables.

**FAQ-level option — Keywords (force forced retrieval):** patterns that, when matched in the client's message, require the bot to call the FAQ-search (`get_file_text`) function before responding. Configured via `get_file_text_function_settings.force_choice_pattern_list` in `update_instance_functions` (see `references/bot-settings.md`).

> Load `references/kb-faq-documents.md` when creating or editing FAQ Documents.
> Load `references/kb-vector-knowledge-base.md` when working with Vector Knowledge Base (semantic Q&A pairs).
> Load `references/kb-vector-document.md` when importing or configuring Vector Documents (semantic file search).
> Load `references/kb-tables.md` when working with Tables or SQL queries.
> Load `references/kb-tags.md` when configuring Knowledge Tags for analytics.

### Custom Tools

Custom Tools extend a bot's capabilities with arbitrary logic. Each consists of one or more sequential Steps that can pass data to each other via variables. Step types include webhooks, bot calls, table queries, CRM actions, payment links, image generation, and more.

> Load `references/custom-tools.md` when creating or configuring Custom Tools.

### Call Conditions and Answer Guardrails

A **Call Condition** is a separate object on the bot ("fire only if…": value of a custom, channel or system variable, function/document called, time, channel, phrase, LLM-checked instruction, message counters, dialogue cost). It is referenced by ID from Custom Tool auto-triggers, follow-up events and Answer Guardrails. Groups of conditions combine with AND, conditions inside a group with OR.

An **Answer Guardrail** checks the bot's answer before it is sent; when its Call Condition is met, the answer is regenerated with a hint or replaced with a prepared message.

> Load `references/call-conditions.md` when setting up conditional triggers, conditional follow-ups or answer guardrails.

### Integrations

Integrations are pre-built connectors that can be attached to a bot. Unlike Custom Tools (manually configured), Integrations are ready-made — once connected, they add tools that let the bot interact with external applications (CRMs, booking platforms).

Examples of what integration tools enable: schedule a client appointment, look up a client record, create or update a CRM entry.

When writing a bot's system prompt, treat integration tools the same as custom tools: define an explicit trigger condition for each call.

### Dialogs

A Dialog is the chat session between a bot and a client. When a client writes to a connected channel, a dialog is created. Client messages arrive in the dialog, the bot responds (calling functions as needed), and its replies are sent back through the channel.

The active bot in a dialog can be switched mid-conversation via a Custom Tool step. The new bot takes over and does not need to have that channel connected.

**Pause / Resume bot** — use `pause_or_resume_instance_in_dialogue_by_id` to manually pause or resume the bot in a specific live dialogue.

**Answer as employee** — use `answer_in_dialogue_as_an_employee` to send a message into a live dialogue as an employee. The end client sees it as a normal message.

**Clear dialogue context** — use `clear_dialogue_context_by_id` to reset the context of a specific dialogue (applies to real dialogues, not just the test chat).

**Search dialogues** — use `search_dialogues_by_message_filter` to find real dialogues by message text and other filters.

**Reading dialogue data** — `get_dialogue_list` lists all real dialogues for a bot; `get_dialogue_by_id` retrieves a specific dialogue; `get_dialogue_messages_by_dialogue_id` fetches the full message history. A bot text with `is_debug: true` was not sent as a normal answer: usually it is a draft rejected by an answer check or an answer from a turn dropped because the client wrote again or the dialogue was stopped meanwhile (file events of a dropped turn did not happen and its tags, variables and memory were not saved, even if the function returned "Success!"); it can also be an answer cancelled because the deal or ticket left the bot's stages, one passed to employees as an internal comment, or one the channel failed to send.

**Dialogue ratings** — when a bot uses the `request_dialogue_rate` Custom Tool step, it generates a rating link. Use `get_dialogue_rate_list` to fetch all ratings, or `get_dialogue_rate_list_by_dialogue_id` for a specific dialogue.

**Pagination** — dialogue and rating lists (`get_dialogue_list`, `get_dialogue_messages_by_dialogue_id`, `search_dialogues_by_message_filter`, `get_dialogue_rate_list`) and the Vector Knowledge Base pair and update-report lists (`list_vector_knowledge_base_files`, `list_vector_knowledge_base_update_reports`) use a cursor: `elements` (page size, up to 100) and `last_id` — the ID of the last item of the previous page. Two exceptions: for `search_dialogues_by_message_filter` it is the `message.id` of the last item; for `get_dialogue_messages_by_dialogue_id` with `direction: "ascending"` it is the ID of the **first** item of the previous page, because every page is returned newest-first. Omit `last_id` for the first page. Dialogue messages include function results in full, sometimes whole documents: start with 10 at a time and ask for more only when the messages are short. Other lists (bots, FAQ Documents, Tables, Vector Documents, Vector Knowledge Bases) are returned whole.

**Active Follow-Ups in a dialogue** — use `get_active_reminder_list_by_dialogue_id` and `get_scheduled_messages_for_dialogue_by_dialogue_id` to inspect pending Follow-Ups. Use `cancel_reminders_in_dialogue` to cancel them.

### Subordinate Bots

A Subordinate Bot is a bot invoked from a Custom Tool step and runs within a single function call. The flow:

1. The active bot triggers a Custom Tool
2. A step in that tool calls the Subordinate Bot, passing it relevant information
3. The Subordinate Bot processes the request — calling its own functions, integrations, etc.
4. Its response is returned to the calling bot as the function result

Subordinate Bots are configured exactly like regular bots but have no channel attached. Their instruction should be written as a technical/internal agent prompt. Useful for delegating specialized tasks and keeping each bot focused on a narrow responsibility.

### Follow-Ups

Follow-Ups are messages scheduled to be sent to a client at a future time. They are built from **Scheduled Event Groups** (ordered events with timing and action, managed via `create_scheduled_event_group` and related tools), attached after bot/employee messages or to FAQ Document retrieval. **Dynamic Follow-ups** are created by the `add_reminder` Custom Tool step and timed relative to a client-specific date.

> Load `references/follow-ups.md` when setting up any type of follow-up or scheduled message.

### Custom Variables (Dialog Fields)

Custom Variables are named fields that persist for the entire duration of a dialog. They are only one of three kinds: connected channels and the platform add their own variables (for example, the ticket owner in HelpDeskEddy). `get_instance_custom_variable_list_by_instance_id` returns custom ones only — before saying that a variable does not exist, check `get_instance_available_variables`.

- Set by the bot directly or by a Custom Tool step
- Survive bot switches, multiple turns, Custom Tool calls
- Useful for storing client data collected during conversation (e.g., phone number, chosen product, lead stage)
- The predefined list of variable names is configured in advance; the bot assigns values to those names
- **Typed**: each variable has a type — `string`, `integer`, `number`, `boolean`
- **`show_to_bot`**: whether this variable is included in the bot's context (default: true). Set to false to hide internal variables from the LLM.
- **`is_writeable_by_bot`**: whether the bot can set this variable directly (default: true). Set to false to make it read-only for the bot.
- Managed via `create_custom_variable`, `get_instance_custom_variable_list_by_instance_id`, `get_custom_variable_by_id`, `update_custom_variable_by_id`, `delete_custom_variable_by_id`; how the variables block appears in the bot's context — `update_custom_variable_settings` (requires a plan that allows advanced bot settings).
- In a `set_custom_variables` Custom Tool step, variables are referenced by **ID**, not by name.

### Memory (Dynamic Variables)

Memory works the same as Custom Variables but without a predefined list of field names. The bot sets key-value pairs freely — it decides both the key name and the value. Like Custom Variables, memory entries persist for the entire dialog.

- **Must be explicitly enabled** in bot settings (`memory.is_enabled = true` via `update_instance_functions`); disabled by default — `set_memory` steps will not work until this is turned on
- Use when the set of fields cannot be known in advance or varies per conversation
- Optional: `clear_with_context` — clears memory entries when the dialogue context is reset

### Standard Functions

Built-in callable functions: **Stop dialogue**, **Ignore message**, **Set dialogue tag**, **Call manager**, **Add to blacklist**, **Transfer call to manager** (voice bots). Enabled via `update_instance_functions`, inside its `builtin_functions` object. Add explicit trigger conditions in the instruction so the bot knows when to call each one.

> Load `references/standard-functions.md` when enabling Standard Functions or configuring reminder/schedule settings.

### Common Bot Archetypes

Suvvy bots are used in many roles — the platform imposes no restrictions on use case. Common examples:

| Archetype | What the bot does |
|---|---|
| **Support agent** | Answers product questions, resolves issues, escalates to a human |
| **Admin / Receptionist** | Books appointments, checks availability, manages schedules |

Any role that involves text-based client interaction is a valid use case.

### Voice Agent

Suvvy supports a **Voice Agent** mode for phone call interactions (STT → LLM → TTS). Check current per-minute pricing with the user's account manager or the dashboard — don't quote a fixed number from memory.

> Load `references/voice-agent.md` when configuring Voice Agent mode.

### Broadcasts (Рассылки)

Broadcasts send outbound messages to existing dialogue participants based on filters. They operate through channels already connected to the bot.

**Audience filters:** last message time window, Custom Variable values, specific channel, dialogue tags.

**Send parameters:** scheduled date/time, random delay range between sends (to avoid spam detection), message content (manual text or LLM-generated).

**Preview:** before confirming, the platform shows the count of matching dialogues.

> Broadcasts are **not configurable via MCP**. Set them up in the Suvvy dashboard (Рассылки tab).

### Copilot Schedules

The account's built-in Copilot (Suvvy's own assistant) can run tasks on a schedule. Tools: `create_copilot_schedule`, `get_copilot_schedules`, `update_copilot_schedule` (pass only changed fields), `delete_copilot_schedule`.

- `prompt` — the task text (up to 4096 chars) Copilot runs with
- `schedule_type`: `interval` (every `interval_minutes`, optional `first_run_at`), `cron` (5-field expression interpreted in `timezone_name`, IANA; not more often than once in 5 minutes), `once` (at `run_at`, UTC ISO 8601, in the future; the schedule turns off after it fires). When changing the type, pass its required field too
- `risk_mode` — what Copilot may do with nobody to confirm: `auto` (default, recommended — read-only calls run, changes are checked and clearly dangerous ones are rejected), `allow_safe` (read-only only — for reports and monitoring), `allow_all` (anything — only if the user explicitly asks for full autonomy); `always_ask` is not allowed for a schedule
- `enabled` — on/off. The number of enabled schedules (lower plans may have none) and the minimal interval between runs depend on the plan: `COPILOT_SCHEDULE_LIMIT_REACHED`, `COPILOT_SCHEDULE_INTERVAL_BELOW_TARIFF` (the minimum is in `min_interval_minutes` of the response)
- The model of a scheduled run is not chosen via MCP

### Переключение пользователей (User Switching)

Интеграторы (пользователи с подпиской интегратора) могут подключать других пользователей через реферальную ссылку. По умолчанию агент работает из-под профиля интегратора, но пользователь может попросить агента переключиться и работать из-под одного из подключённых им пользователей.

**Как переключиться:**

1. Пользователь называет почту или название компании нужного аккаунта.
2. Агент вызывает `get_user_list`, передавая почту или название компании в качестве фильтра. **Страницы нумеруются с нуля: первая страница — `page: 0`.**
3. Агент находит нужного пользователя в ответе и запоминает его `id`.
4. Во всех последующих MCP-запросах агент передаёт этот `id` в опциональном параметре `active_user_id`.
5. Если при вызове любого тула с `active_user_id` возвращается ошибка `AUTH_PARTNER_ACCESS_FORBIDDEN` — интегратору нужно вручную зайти в личный кабинет Suvvy и переключиться в аккаунт этого пользователя, введя его пароль. После этого можно вернуться к агенту и продолжить работу от имени этого пользователя.

Пока `active_user_id` передаётся, все действия выполняются от имени указанного пользователя. Чтобы вернуться к профилю интегратора — перестать передавать этот параметр.

### Employee Profiles (Роли сотрудников)

If the MCP connection was authorized from an employee profile, the set of tools depends on the profile's role. A **Manager** profile gets only dialogue work: reading bots, dialogues and Knowledge Tags, the test chat, answering as an employee, pausing the bot, resetting a dialogue's context, viewing a dialogue's scheduled messages and viewing / cancelling its reminders. Creating and changing Follow-Ups is not available to it. Configuration tools (creating and editing bots, knowledge bases, Custom Tools, settings) are hidden from it. If a needed tool is missing from the list, tell the user that their profile role doesn't allow it and that the account owner can change the role in the dashboard.

## Writing Bot System Prompts

> Load `references/writing-prompts.md` when writing or reviewing a bot's system prompt, instruction variables, Templates (Шаблоны в инструкции), or FAQ Document content.

## Feature Selection Guide

Use this section during planning to choose the right tool for the job.

### Knowledge Base: which type to use?

| Situation | Use |
|---|---|
| Specific, predictable user intent with a clear answer | **FAQ Document** |
| Short structured answer, branching logic, or CRM event on retrieval | **FAQ Document** |
| Many short Q&A-shaped facts, too many/varied for fixed FAQ titles | **Vector Knowledge Base** |
| Large unstructured content — manuals, policy docs, articles | **Vector Document** |
| Content too large or varied to split into discrete intents | **Vector Document** |
| Structured reference data — price lists, catalogs, schedules | **Table** |
| Bot needs to query specific rows by value | **Table** |
| Bot hallucinates on a topic it must not answer, despite a restriction | **FAQ Document** (decoy / подменный прямой вопрос) |

When in doubt: if you can write a clear 2–4 word title that captures the intent, it's an FAQ Document. If it's a large number of loosely related Q&A pairs, it's a Vector Knowledge Base. If it's unstructured file content, it's a Vector Document.

### Custom Tools vs Integrations

| Situation | Use |
|---|---|
| External API call, webhook, or custom multi-step workflow | **Custom Tool** |
| Payment, image generation, keyboard, CRM write operation | **Custom Tool** (via dedicated step type) |
| Platform has a native pre-built connector (amoCRM, Bitrix, booking) | **Integration** |
| Need to write to CRM on a simple trigger without custom logic | **Integration** |

### Custom Variables vs Memory

| Situation | Use |
|---|---|
| Known fields in advance (client name, phone, chosen product) | **Custom Variables** |
| Field names are dynamic or vary per conversation | **Memory** (must be enabled in bot settings) |

### When to use auto-trigger (trigger_settings)

Use auto-trigger when the tool should fire **without the bot deciding** — e.g., log every new dialogue to CRM (`new_dialogue`), or run a check after every bot response (`new_instance_response`). If the bot should decide when to call the tool based on conversation context, use a normal (non-triggered) Custom Tool.

### When to use Templates in the instruction (Шаблоны в инструкции)

The instruction is always a template: variables are written as `{{ variable }}` (single braces `{variable}` are **not** substituted, here or in any other template field). Use template logic (`{% if %}`, `{% case %}`) when a single bot serves **multiple channels or contexts** that need different instruction content — different product codes per marketplace, different tone per channel, different rules based on time or client data. `get_instance_available_variables` lists the variables a bot can use.

### When to use Subordinate Bots / Multi-agent System

If the user mentions a **"multi-agent system"** (мультиагентная система), they mean an architecture built from Subordinate Bots and/or bot switching — there is no separate concept on the platform.

- **Subordinate Bot (`bot_call` step)** — the active bot calls another bot as a sub-agent within a single function call, gets its response, and continues the conversation. The client never sees the switch.
- **Bot switching (`change_active_bot` step)** — the active bot hands the dialogue over to a different bot entirely. Pass `null` as `instance_id` to return to the original bot.

Use a Subordinate Bot when a task is complex enough to benefit from a dedicated specialist prompt. Use bot switching when the entire conversation flow should transfer to a different bot.

## Bot Setup Workflow

### Getting Started

A good starting point is to create the bot (`create_instance` with the `default` template), replace the template's instruction with your own first version of the system prompt, and create the initial FAQ Documents for the most common intents. That's enough to run the first test. From there, the process is iterative — add Custom Tools, Custom Variables, Memory, adjust bot settings, and keep testing.

`create_instance` also takes `name` and `template_variable` — the company name substituted into the template's instruction (`{"code": "default", "company": "..."}`; for `marketplace` also `industry`). Without it, the values come from the account profile.

**Copying a bot** — use `copy_instance` with the source bot's `instance_id`: it copies settings, knowledge bases, tables, Custom Tools and follow-ups. Channels are not copied, so the copy has no channel variables and its FAQ Documents lose their CRM events (`crm_events`: status, owner); check integrations too — YCLIENTS, for one, has to be connected again. Vector Knowledge Bases stay shared with the source: editing one from the copy changes the live bot. A step that switches to or calls another bot still leads to the same live bot.

**Deleting a bot** — `delete_instance` deletes the bot permanently; always confirm with the user first. Its dialogues stay unless you pass `delete_dialogues: true` — then the dialogues with their messages and logs are deleted too (irreversibly, within a day rather than immediately); ask the user separately whether to delete them. A bot that another bot's Custom Tool step refers to (e.g. switching the active bot to it) can't be deleted — the error names that Custom Tool; remove the reference first.

**Auto-generation (dashboard only):** the platform can generate a draft instruction and/or FAQ Documents from a text description or website URL. Use for the initial draft, then always review and edit the result before testing.

### Test-Iterate Loop

Every change to the bot must be followed by a test. Core cycle:

```
Change something → Test → Identify issues → Fix → Reset test chat → Repeat
```

**Test session checklist:**
- [ ] Get current test dialogue: `get_latest_test_dialogue_for_instance_by_instance_id` → save `dialogue_id`
- [ ] Reset for clean session: `get_new_test_dialogue_for_instance_by_instance_id`
- [ ] Send client messages one at a time: `send_message_to_test_dialogue_by_id`
- [ ] Read responses, check for issues
- [ ] If issues found — fix config, reset from step 2, repeat
- [ ] Run each scenario multiple times — LLM responses are non-deterministic; a single passing run doesn't mean the bot is reliable

Always reset the test chat before starting a new scenario — stale context produces misleading results.

### How to Write Test Messages

Messages in the test chat are sent **from the client's perspective** (`message_sender: "customer"`). Act as a real client in a real scenario, sending messages one at a time exactly as a user would.

Example test sequence:
```
→ "Привет"
→ "Хочу узнать стоимость ваших услуг"
→ "А есть скидки для новых клиентов?"
→ "Хорошо, хочу записаться на консультацию"
```

Tips:
- Follow the intended dialogue scenario from start to finish, not just test one phrase in isolation
- Vary phrasing between runs — the bot must handle natural, imperfect language
- Use `fake_channel` to simulate a specific channel type (e.g., `telegram_bot`, `whatsapp`, `amocrm`) when channel-specific behaviour matters
- To test employee interception: send a message as `message_sender: "employee"` and verify the bot freezes
- **Manual SQL query** — use `user_query_table` to manually run SQL queries against a Table directly, useful for verifying expected rows before wiring into a Custom Tool.

**Check response style, not just correctness.** A technically correct answer delivered in a cold or awkward way is still a problem.

### Diagnosing Issues

> Load `references/diagnosing-issues.md` when the bot behaves unexpectedly or a test fails.

## Analytics

The **Аналитика** tab in the dashboard tracks bot performance over configurable time periods:

| Metric | Description |
|---|---|
| Dialogue count | Total conversations in the period |
| Message breakdown | Total received / bot-handled / employee-handled |
| Average dialogue cost | Cost in rubles/credits |
| Automation rate | % of messages handled by bot without human |
| Tag distribution | Which Knowledge Tags appeared and how often |
| Function call counts | How often each function was called |

Two views: **Dialogs** (aggregate summary) and **Dialog logs** (per-message detail for each dialogue).

> Analytics are dashboard-only.

## Reviewing Existing System Prompts

When auditing a bot's prompt:
1. Check all instructions are non-contradictory and non-duplicated
2. Verify each section contains only appropriate content (no FAQ data in dialogue logic, no instructions in restrictions)
3. Confirm every function call has a trigger condition and uses correct format
4. Move factual/reference data found in the prompt to FAQ Documents
5. Ensure dialogue steps are sequential, one action per step, and logically linked

## Reducing Dialogue Costs

> Load `references/reducing-costs.md` when optimizing bot costs or the user asks about dialogue pricing.

## Uploading Files

> The MCP server does not accept file contents. Load `references/uploading-files.md` when any operation requires a file upload (importing Vector Documents, Vector Knowledge Base xlsx, FAQ Documents xlsx, Tables, Files to Send, or attachments in the test chat and employee messages).

## Gotchas

| Mistake | Fix |
|---|---|
| Factual data (prices, addresses) in system prompt | Move to FAQ Documents |
| Function call without trigger condition | Add "If client asks/does X..." prefix |
| Using Vector Knowledge Base / Vector Document for short structured answers | Use FAQ Documents instead |
| Multiple intents in one FAQ Document | One file = one intent |
| Generic FAQ Document titles | Use specific intent-based titles (2–4 words) |
| Calling a Vector Knowledge Base / Vector Document search function for a known specific file | Use `get_file_text` with the exact FAQ Document title instead |
| Using `set_memory` steps without enabling memory in bot settings | Enable `memory.is_enabled: true` via `update_instance_functions` first |
| Writing `{variable}` in the instruction or another template field | Use `{{ variable }}` — single braces stay in the text as written |
| Newly created Custom Tool is never called | New tools are created with `is_enabled: false` — enable it |
| Enabling an old tool just because it is disabled | It may be off on purpose: check what does its job now and ask the user first |
| Using the deprecated `update_instance_mcp` or passing a field to the wrong settings tool | Use the thematic tools; model settings (`llm_code`, `test_llm_code`, `llm_settings`, `randomness`, `max_answer_tokens`, `parallel_tool_call_limit`, `tool_call_limit`, `structured_answer`) go to `update_instance_llm` — see `references/bot-settings.md` |
| Sending part of `work_days`, `anti_spam_settings`, `security_settings` or `transcription_settings` | These objects are replaced entirely — omitted fields are reset; read the current value from `get_instance` and send it whole |
| `title` and `title_for_search` mismatch — bot sees wrong description | Set `title_for_search` to an intent-based phrase the bot will recognize |
| Creating a bot from a specialized template by accident | `create_instance` always applies a template (default `template_code: "default"`, which fills a generic instruction, greetings and model); use `voice` / `yclients` / `marketplace` only when needed, then rewrite the instruction |
| Expecting `test_llm_code` model to affect live dialogues | `test_llm_code` only applies in the test chat |
| Hitting `parallel_tool_call_limit` (field default: 1) with a scenario needing several tool calls per turn | Raise it via `update_instance_llm`, or simplify the scenario / delegate sub-tasks to Subordinate Bots |
| Contradictory instructions → bot calls the same function twice | Audit instruction for conflicting conditions; ensure each trigger is unique |
| Token overflow (context exceeds model limit) | Reduce `message_history_settings` window (pass `type`, `time_minutes` and `last_messages_first_index` together), shorten instruction, split large FAQ Documents |
| Using `page` on dialogue lists or Vector Knowledge Base pair / report lists | They paginate with `elements` + `last_id`; other lists are returned whole; only `get_user_list` uses `page` (0-based) |
