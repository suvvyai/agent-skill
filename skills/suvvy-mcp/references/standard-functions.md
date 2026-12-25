# Standard Functions

Standard Functions are built-in callable functions that can be enabled on any bot without creating a Custom Tool. Once enabled, the bot can call them directly based on the conversation context.

| Function | What it does | Key in `builtin_functions` |
|---|---|---|
| **Stop dialogue** | Bot stops responding in this dialogue; a human employee takes over | `stop_dialogue` |
| **Ignore message** | Bot ignores the triggering message and sends no reply | `ignore_message` |
| **Set dialogue tag** | Bot tags the dialogue with a label (for filtering/reporting) | `set_dialogue_tag` |
| **Call manager** | Sends a notification to the manager's Telegram when called | `call_manager` |
| **Add to blacklist** | Adds the client to the blacklist | `add_to_blacklist` |
| **Transfer call to manager** | Voice bots only: transfers the call to `manager_phone` (E.164 or a short PBX number; `#` prefix = DTMF transfer) | `transfer_call_to_manager` |

These six functions live in one object, `builtin_functions`: `get_instance` returns it, and `update_instance_functions` takes it inside `body`. Only the functions and fields you pass are changed, the rest stay as they are:

```json
{"body": {"builtin_functions": {"stop_dialogue": {"is_enabled": true}}}}
```

Passing a function at the top level of `body` (`{"body": {"stop_dialogue": {...}}}`) is rejected with a validation error.

Each of them can be enabled/disabled via its `is_enabled` field and given a custom `description` that the bot uses to decide when to call it. For `set_dialogue_tag`, also configure `tag_list` (list of Knowledge Tag IDs the bot can apply). `stop_dialogue` additionally has `disable_auto_resume` — when the bot stops the dialogue itself, it is not resumed automatically.

**Memory** is configured next to them, at the top level of `body`: `memory.is_enabled` lets `set_memory` steps store dynamic variables, `memory.clear_with_context` clears them when the context is reset.

Add explicit trigger conditions in the instruction so the bot knows when to call each one.

## Reminder Settings

- `reminder_settings.add_reminder_list_to_instruction` (default: `true`) — include the list of active Follow-Ups in the bot's context so it can reference upcoming reminders during the dialogue.
- `reminder_settings.cancel_reminders` — configure the built-in cancel-reminders standard function: `is_enabled` and `description`.

## Inactive State, Follow-Up Wiring and Schedule

These settings are in `update_instance_schedule`, not here — see the Working Hours & Follow-Ups section of `references/bot-settings.md`: `save_messages_if_inactive`, `send_messages_after_inactive`, `schedule_messages_activation_use_instance_model`, `scheduled_event_groups_after_instance` / `scheduled_event_groups_after_employee` and the follow-up schedule `scheduled_event_work_days`. Groups themselves are created with the follow-up group tools — see `references/follow-ups.md`.
