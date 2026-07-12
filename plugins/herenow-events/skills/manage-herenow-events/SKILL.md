---
name: manage-herenow-events
description: Create, inspect, update, publish, and review registrations for HereNow.events activities through the HereNow.events MCP tools. Use when a user asks Codex to turn an idea into a HereNow.events event, manage an existing HereNow.events event, publish an event, list their events, or inspect attendee registrations.
---

# Manage Events on HereNow.events

Use the HereNow.events MCP tools as the only execution layer. Keep creation conversational, default every new event to a draft, and protect attendee data.

## Authenticate

- Call `session` before the first authenticated operation when identity or scopes are not already established.
- If authentication is missing, ask the user to connect HereNow.events through the Codex OAuth prompt and complete sign-in in the browser.
- Do not ask the user to create, copy, paste, or expose an Agent Token for normal plugin use.
- Agent Tokens are a separate compatibility path for CLI tools and unattended automation, not the plugin's default authentication method.

## Create an event

1. Call `generate_event_draft` with the user's idea.
2. Review `missingFields` and ask only for information required to create a usable event. Keep clarification to at most three short rounds.
3. Resolve dates and times into ISO 8601 values. Preserve the user's intended timezone.
4. Summarize the title, date/time, location, capacity, and visibility before writing.
5. Call `create_event_draft`. This tool always creates `DRAFT`, even if the input contains another status.
6. Return the management URL or public URL from the result and state that the event is still a draft.

Do not invent a precise time, physical address, capacity, or online meeting link when the user has not provided one. It is acceptable to generate editable marketing copy, category, tags, agenda, and theme.

## Update an event

- Use `list_events` to locate an event when the slug is unknown.
- Use `get_event` before editing so unchanged fields and current status are visible.
- Summarize the requested delta, then call `update_event` with only changed fields.
- Never use `update_event` to publish. Use the dedicated publish workflow.

## Publish an event

1. Require an explicit request to publish in the current conversation. Approval to create or edit is not approval to publish.
2. Call `get_event` and check title, description, start time, timezone, location, capacity, and visibility.
3. Summarize what will become public and mention any uncertainty.
4. Call `publish_event` with `confirm: true` only after explicit confirmation.
5. If HereNow.events returns validation or safety issues, show them clearly and leave the event unpublished.

Publishing is an external write. Do not infer confirmation from a general instruction such as "finish the event" or "make it ready."

## Inspect registrations

- Call `list_registrations` with contact details disabled by default.
- Set `include_contact_details: true` only when the user explicitly needs attendee contact data for operating that event.
- Set `include_custom_data: true` only when the user explicitly asks for form answers.
- Do not reuse attendee emails or form answers for platform marketing, cross-event profiling, or another organizer.
- Prefer totals and status summaries when individual identities are unnecessary.

## Scope boundaries

- Treat payment, refunds, payouts, attendee messaging, deletion, cancellation, check-in, and admin operations as unavailable in this plugin version.
- Do not work around missing scopes through browser automation or unrelated credentials.
- Preserve HereNow.events API validation and safety decisions; never claim success unless the tool returns success.
