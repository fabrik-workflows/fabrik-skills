# Linear issue → Claude scheduled task

"Can we start a Claude scheduled task when a Linear issue gets created or updated?" Yes. Linear sends a webhook, Fabrik filters and builds the prompt, and an HTTP action fires the routine's API trigger.

```
linear_issue (listener) → build_prompt (liquid) → fire_routine (http)
```

## What the person sets up

1. **The routine.** In Claude Code, create a routine (scheduled task) whose prompt reads the fire payload, for example: "A Linear issue changed. Its details are in the routine fire payload. Triage it and comment with a plan." Add an **API trigger**. Claude shows the fire URL (`https://api.anthropic.com/v1/claude_code/routines/trig_…/fire`) and a token (`sk-ant-oat01-…`) once.
2. **Linear webhook.** Settings › API › Webhooks › New. Resource type Issues. URL: the listener URL from Fabrik. Copy the signing secret.

Docs: https://code.claude.com/docs/en/routines and https://platform.claude.com/docs/en/api/claude-code/routines-fire.

## Env vars

| Key | Secret | Value |
| - | - | - |
| `LINEAR_ROUTINE_WEBHOOK_SECRET` | yes | Linear's signing secret |
| `LINEAR_ROUTINE_FIRE_URL` | no | The fire URL |
| `LINEAR_ROUTINE_TOKEN` | yes | The `sk-ant-oat01-…` token |

Set the secrets as SKILL.md › Secret values describes: pipe them into `fabrik env set` if you can, or send the `set_env_var` link. Use a separate routine for Preview if they don't want test runs to start real sessions, or keep `fire_routine` switched off while testing.

## edit_graph ops

```json
[
  { "op": "add_action", "type": "listener", "name": "Linear Issue",
    "config": {
      "signature": { "header": "linear-signature", "algorithm": "sha256", "encoding": "hex", "secretEnv": "LINEAR_ROUTINE_WEBHOOK_SECRET" },
      "dedupe": { "header": "linear-delivery" },
      "conditions": { "kind": "group", "combinator": "and", "items": [
        { "kind": "check", "left": "{{ linear_issue.body.type }}", "operator": "eq", "right": "Issue" },
        { "kind": "group", "combinator": "or", "items": [
          { "kind": "check", "left": "{{ linear_issue.body.action }}", "operator": "eq", "right": "create" },
          { "kind": "check", "left": "{{ linear_issue.body.action }}", "operator": "eq", "right": "update" } ] } ] } } },
  { "op": "add_action", "type": "liquid", "name": "Build Prompt", "after": "linear_issue",
    "config": { "template": "Linear issue {{ linear_issue.body.data.identifier }} was {{ linear_issue.body.action }}d.\nTitle: {{ linear_issue.body.data.title }}\nURL: {{ linear_issue.body.url }}\n\n{{ linear_issue.body.data.description | default: \"(no description)\" | truncate: 20000 }}" } },
  { "op": "add_action", "type": "http", "name": "Fire Routine", "after": "build_prompt",
    "config": {
      "method": "POST",
      "url": "{{ env.LINEAR_ROUTINE_FIRE_URL }}",
      "headers": [
        { "key": "Authorization", "value": "Bearer {{ env.LINEAR_ROUTINE_TOKEN }}" },
        { "key": "anthropic-version", "value": "2023-06-01" } ],
      "body": { "mode": "json", "template": { "text": "{{ build_prompt }}" } } } }
]
```

Check field names against `get_reference` topic `actions` before sending; the schema there is authoritative.

## Narrowing it

- **Only issues with a label:** add a check `linear_issue.body.data.labelIds contains {{ env.LINEAR_ROUTINE_LABEL_ID }}`.
- **Only when the label was just added:** also check that `linear_issue.body.updatedFrom.labelIds` does not contain it.
- **Only real changes:** updates fire for any field. Check `updatedFrom` has the fields you care about (`title`, `description`, `stateId`).
- **One session per burst of updates:** add a Distinct after the listener keyed on `{{ linear_issue.body.data.id }}`, so several quick updates to one issue fire one session. Runs start as requests arrive and don't wait for each other.

## Limits to mention

- Routines accept about 30 fires an hour each and 100 an hour per account. A busy Linear team can exceed that; filter hard.
- The fire endpoint has no idempotency key, so retries start new sessions. Keep `fire_routine` on the default single attempt for POST.
- The `text` field is capped at 65,536 characters; the `truncate` above keeps descriptions under it.
- A 429 response carries `Retry-After`. The run fails and shows the status; it does not retry automatically.

## Test

1. Switch `fire_routine` off.
2. `send_test_request` with Linear's example Issue payload (`action: "create"`, `type: "Issue"`, `data: { id, identifier, title, description, labelIds }`, `url`).
3. Check `build_prompt` output. Try `action: "remove"` and confirm the run is `filtered`.
4. With the person's go-ahead, switch `fire_routine` on and run once. The response body has `claude_code_session_url`; share it.
