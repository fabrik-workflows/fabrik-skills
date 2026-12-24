# Building

`get_reference` topic `actions` has the full JSON Schema for every config. This file covers the patterns.

## Slugs and Liquid

- Name actions in Title Case with spaces, such as `Linear Issue` or `Build Prompt`. The editor shows the name. Fabrik derives the slug from it, and the slug is how Liquid reads the output: `Build Prompt` → `{{ build_prompt }}`. Never pass a snake_case slug as the name. `after`, `connect` and `update_action` take the slug. Without a name, an action is named after its type (`Gather` → `gather`, `Transform` → `transform`), numbered when taken (`Gather 2` → `gather_2`).
- The listener's slug reads the incoming request: `{{ linear_issue.body.data.title }}`, `{{ linear_issue.headers.linear_event }}`.
- A pulse's slug reads its tick: `{{ every_morning.scheduled_at }}` and `fired_at`, ISO 8601 UTC strings.
- Outputs: HTTP `{ status, headers, body }`; LLM text → the text itself (`{{ summarise }}`), or the JSON object; agent mode → `{ text }` or the object, plus `turns` and `stop_reason`; Liquid text → the text itself (`{{ build_prompt }}`), or the JSON object; condition `{ result, reason? }`, or `{ case, reason? }` with cases.
- Env vars: `{{ env.KEY }}`. Run data: `{{ execution.mode }}`, `{{ workflow.name }}`.
- An action only sees its ancestors. Referencing an action on another path renders empty with a warning.
- Unknown slugs and env vars missing from the run's environment fail the action. Optional fields: `{{ x.y | default: "" }}`.
- Header names with dashes read with underscores: `headers.x_github_event`.
- In an HTTP JSON body, a value that is exactly one expression keeps its type. `"labels": "{{ issue.body.data.labelIds }}"` sends an array.

## edit_graph

One call, all or nothing. Later ops can refer to actions added earlier by their slug. A call that adds actions lays out the whole graph, so never set positions; a person's own arrangement on that branch is replaced, so tell them when you add to a graph they've arranged.

```json
{
  "workflow_id": "wf_…",
  "branch": "hazy-glow",
  "ops": [
    { "op": "add_action", "type": "listener", "name": "Linear Issue",
      "config": { "signature": { "header": "linear-signature", "algorithm": "sha256", "encoding": "hex", "secretEnv": "LINEAR_ROUTINE_WEBHOOK_SECRET" },
                  "dedupe": { "header": "linear-delivery" } } },
    { "op": "add_action", "type": "liquid", "name": "Build Prompt", "after": "linear_issue",
      "config": { "template": "{{ linear_issue.body.data.title }}" } },
    { "op": "add_action", "type": "http", "name": "Notify", "after": "build_prompt",
      "config": { "url": "https://…", "headers": [ { "key": "Authorization", "value": "Bearer {{ env.API_TOKEN }}" } ],
                  "body": { "mode": "json", "template": { "text": "{{ build_prompt }}" } } } }
  ]
}
```

- Put a key in a header that reads an env var, as above. `auth` of kind `bearer` or `header` is saved as that header row, on template actions too, and `get_graph` shows it there. Only `basic` auth keeps `auth`. A header that reads `env.` is dropped on a redirect to another origin.
- `update_action` deep-merges `config`: objects merge, arrays and values replace, `null` removes a key. Pass `replace_config: true` to swap the whole config.
- Give each action a short `description` on `add_action` or `update_action` saying what it's for, e.g. "Posts the summary to #support.". The panel shows it under the name. An empty string removes it.
- Edges from a condition need `"handle": "true"` or `"false"`, in `connect` or `add_action`. A condition with cases takes a case `id` or `"else"` instead.
- Pass `revision` from `get_graph` (or the last `edit_graph`) when the person may also be editing in the app. It changes only when actions, config or edges change. Canvas moves, branch descriptions, renames and test runs leave it alone, so a test between edits never makes the next edit stale.
- The result lists problems. Fix errors; warnings about lineage usually mean a reference to an action on another path.

## Condition cases

Route on several named paths with one condition, instead of a chain of conditions or an if/elsif in Liquid. Give it 2 to 8 `cases`; Else is built in and takes what matches none.

```json
{ "op": "add_action", "type": "condition", "name": "Route", "after": "hook",
  "config": { "cases": [
    { "id": "bug", "name": "Bug Report", "group": { "kind": "group", "combinator": "and",
      "items": [{ "kind": "check", "left": "{{ hook.body.type }}", "operator": "eq", "right": "bug" }] } },
    { "id": "question", "name": "Question", "group": { "kind": "group", "combinator": "and",
      "items": [{ "kind": "check", "left": "{{ hook.body.type }}", "operator": "eq", "right": "question" }] } }
  ] } }
{ "op": "add_action", "type": "http", "name": "File Bug", "after": "route", "handle": "bug", "config": { "url": "https://api.example.org/bugs" } }
```

- Checked top to bottom; the first match wins. Output `{ case }`: the case's name, or `"Else"`.
- `id` is the edge handle: lower case, digits and underscores, not true, false, repeat or else. `name` is free text, unique in the condition, not Else.
- Judgement takes `cases: [{ id, name, description? }]` with its `question`; the model picks one or Else, and the output adds `reason`.
- A case with no edge stops there, like false. Adding `cases` with `update_action` moves the true edge to the first case and false to Else. `cases: null` plus a `group` goes back.

## Pulse

A root action that starts runs on a schedule. Nothing connects into it.

```json
{ "op": "add_action", "type": "pulse", "name": "Every Morning",
  "config": { "mode": "cron", "expression": "0 9 * * 1-5", "timezone": "Australia/Sydney" } }
```

- `mode: "interval"`: `{ "every": 15, "unit": "minutes" | "hours" | "days" }`, lined up with UTC (every day fires at 00:00 UTC). New pulses default to every hour.
- `mode: "cron"`: five fields (minute hour day-of-month month day-of-week) and an IANA `timezone` (default `UTC`). Use it for a local time of day.
- It fires on production after merging, and never on a branch. On a branch, test with `dispatch_event` on the pulse (any kind fires once now).
- Ticks that can't run are skipped, not caught up: pulse or deployment off, workflow archived, billing paused, or the previous pulse run still waiting to be retried after a failed start.

## Conditions

```json
{ "mode": "checks", "group": { "kind": "group", "combinator": "and", "items": [
  { "kind": "check", "left": "{{ linear_issue.body.type }}", "operator": "eq", "right": "Issue" },
  { "kind": "group", "combinator": "or", "items": [
    { "kind": "check", "left": "{{ linear_issue.body.action }}", "operator": "eq", "right": "create" },
    { "kind": "check", "left": "{{ linear_issue.body.action }}", "operator": "eq", "right": "update" } ] } ] } }
```

- `left` is usually one `{{ }}` tag, such as `"{{ linear.body.data.labelIds }}"`. It keeps its type, so `contains` on an array checks membership. Text or several tags, like `"{{ a }}-{{ b }}"`, render as text. A field with no tag, or a comparison inside the tag, fails validation (`invalid_check_field`) and the check fails at run time.
- `right` is a Liquid template: `"{{ env.LINEAR_ROUTINE_LABEL_ID }}"`.
- Put filters that decide whether anything should run on the listener (`config.conditions`), so filtered requests are logged and never run. Use a Condition action to branch mid-flow.
- A listener pinned to a template is the exception: its event types are its only filter. Put other checks in a Condition action right after it (see [Templates](#templates)).
- Listeners have no rate limit or ordering key: every accepted request starts at once, and runs don't wait for each other. Shape throughput with a Meter downstream.
- `judgement` mode asks an LLM: `{ "mode": "judgement", "provider": "anthropic", "model": "claude-haiku-5-5", "apiKeyEnv": "ANTHROPIC_API_KEY", "question": "Is this a bug report? {{ issue.body.data.description }}" }`.

## Distinct and Meter

Mid-flow actions that keep state per workflow, per branch (or main), per action and per key. Test runs count against the branch's state, so dispatching the same event repeatedly makes it a repeat. Each run counts as one billable action, stopped or not. Full details: `get_reference` topic `throughput`.

```json
{ "op": "add_action", "type": "distinct", "name": "Once Per Issue", "after": "linear_issue",
  "config": { "key": "{{ linear_issue.body.data.id }}", "limit": 1, "windowSeconds": 86400 } }
```

- Distinct output: `{ key, count, repeat, first_seen_at }`. Passing events go out plain edges. Repeats stop with no event (`get_execution` lists them under `stops`, with the count), unless `allowRepeats: true`; then connect a second edge with `handle: "repeat"` (turn allowRepeats on first, or edit_graph refuses the edge).

```json
{ "op": "add_action", "type": "meter", "name": "Pace Linear", "after": "build_prompt",
  "config": { "requests": 5, "windowSeconds": 60, "pace": "even", "overLimit": "queue", "maxWaitSeconds": 120 } }
```

- Meter output: `{ waited_ms }`. `pace` is `even` by default (one slot every window / requests, strict arrival order) or `window` (a window's events pass together). `queue` waits for a slot up to 24 hours and maxWaitSeconds; the wait doesn't count against the run's 15 minutes, and other runs keep going. `drop` stops at once. A stopped event writes no event at the Meter; `get_execution` lists it under `stops` with the reason. Optional `key` (Liquid) gives each value its own limit.

## Delay

Holds each event, then sends it on. No state: every event waits on its own. Full details: `get_reference` topic `throughput`.

```json
{ "op": "add_action", "type": "delay", "name": "Wait Ten Minutes", "after": "linear_issue",
  "config": { "amount": 10, "unit": "minutes" } }
```

- `amount` is a number of `unit` (`seconds`, `minutes` (default) or `hours`), 0 to 24 hours in all. Or Liquid: a number of the unit (`{{ linear_issue.body.data.snooze }}`), or an ISO 8601 time to wait until (`{{ linear_issue.body.data.dueDate }}`), which ignores the unit. A time that has passed doesn't wait, with a warning. Anything else fails the action; validation flags a literal one as `invalid_delay`.
- The wait doesn't count against the run's 15 minutes. While waiting the event is running and shows Waiting; in the app, Release sends it on now. Test runs wait too, so keep test delays short or release them.
- Output: `{ waited_ms }`. One billable action per event.

## Loops

Connect an action back to an earlier one and the path repeats. End it with a Condition: one handle back into the loop, the other onward. This polls a job every minute until it's done:

```json
{ "ops": [
  { "op": "add_action", "type": "listener", "name": "Job Started" },
  { "op": "add_action", "type": "http", "name": "Check Job", "after": "job_started",
    "config": { "method": "GET", "url": "https://api.example.org/jobs/{{ job_started.body.id }}" } },
  { "op": "add_action", "type": "condition", "name": "Still Running", "after": "check_job",
    "config": { "mode": "checks", "group": { "kind": "group", "combinator": "and",
      "items": [ { "kind": "check", "left": "{{ check_job.body.status }}", "operator": "eq", "right": "running" } ] } } },
  { "op": "add_action", "type": "delay", "name": "Wait A Minute", "after": "still_running", "handle": "true",
    "config": { "amount": 1, "unit": "minutes" } },
  { "op": "connect", "from": "wait_a_minute", "to": "check_job" },
  { "op": "add_action", "type": "http", "name": "Notify", "after": "still_running", "handle": "false",
    "config": { "method": "POST", "url": "https://hooks.example.org/done", "body": { "mode": "json", "template": { "status": "{{ check_job.body.status }}" } } } }
] }
```

- Each pass runs the loop's actions again and is billed. Liquid reads each slug's latest pass: `Notify` sees the last `check_job`.
- `{{ execution.iteration }}` is the action's pass on this path, from 1. Use it for page numbers, or to give up after N passes in the Condition.
- A loop with no Condition (or Distinct) on it is warning `endless_loop`. An action can't connect to itself.
- The loop shares the run's 15 minutes of work; Delay waits don't count, up to 24 hours. An execution may repeat actions 1,000 times in all, and the next repeat fails.

## Scatter and Gather

Per-item work over a list, and batches. Full details: `get_reference` topic `lists`.

```json
{ "op": "add_action", "type": "scatter", "name": "Split", "after": "fetch_issues",
  "config": { "list": "{{ fetch_issues.body.data.issues.nodes }}", "maxItems": 200 } }
```

- `list` is usually one `{{ }}` tag resolving to an array. Anything else renders and is parsed as JSON: a literal `"[1, 2]"`, or `"[{{ a.id }}, {{ b.name | json }}]"` (quote text with `| json`). A JSON-array string from a tag is parsed too. Each item is its own event, `{ id, item, index, total }` (`id`: a UUID shared by one split's items, new each run of the Scatter), and runs every downstream action on its own, in parallel with the others. maxItems 1 to 1,000 (default 100); over it, `overMax: "fail"` (default) or `"truncate"`. An empty list stops there with no event; `get_execution` lists it under `stops`. One billable action per split, empty or not.

```json
{ "op": "add_action", "type": "gather", "name": "Join", "after": "summarise",
  "config": { "key": "{{ split.id }}", "item": "{{ summarise }}", "size": "{{ split.total }}", "windowSeconds": 300 } }
```

- Gather collects events into a batch per `key` (optional; across runs, like Distinct's state) and closes it at `size` items (a number up to 1,000, or Liquid) or `windowSeconds` (1 to 86400) after its first event. Set at least one of `size` and `windowSeconds` (`missing_close` otherwise); with size and no window there's no cap: every event stops until one fills the batch, however long that takes, unless someone releases it in the app, which starts a new run at the Gather (`closed_by: "released"`). `item` is required (`missing_item`); one `{{ }}` tag keeps its type. Items must fit in 1 MB together.
- Output of the one event that goes on: `{ key, items, count, closed_by, opened_at, closed_at }`. On time, the event that opened the batch goes on (its run waits, shown as Waiting); on size, the event that filled it does. Every other event adds its item and stops. Downstream, other runs' data is only in `items`.
- To join a Scatter, key on `{{ split.id }}` and set size to `{{ split.total }}`. For a digest across runs, set only a window.

## HTTP

- `failOnNon2xx` defaults to true. Set `settings.onError: "emit"` to handle failures downstream with `{{ slug.error.message }}` and `{{ slug.status }}`.
- POST and PATCH try once by default; other methods three times. Set `settings.retry` to change it, but only for idempotent targets.
- Fabrik sends `Idempotency-Key` with the event ID.

## LLM

- `provider` `anthropic` or `google`, `model` the provider's model ID, `apiKeyEnv` the env var holding the key.
- JSON mode: `"output": { "mode": "json", "schema": { …JSON Schema… } }`. The output is the parsed object.

## Agent mode

An LLM call with `agent` set calls tools from the organisation's connectors (remote MCP servers) in a loop until it answers. `get_reference` topic `agents` has the details.

```json
{ "op": "add_action", "type": "llm", "name": "Triage Agent", "after": "sentry_alert",
  "config": { "provider": "anthropic", "model": "claude-sonnet-5-5", "apiKeyEnv": "ANTHROPIC_API_KEY",
              "system": "You triage Sentry issues. Read only what you need, then answer in two sentences.",
              "prompt": "Find the cause of {{ sentry_alert.body.data.issue.url }} and the matching Linear issue.",
              "agent": { "tools": [ { "connectorId": "con_…", "access": "read" } ], "maxTurns": 10 } } }
```

- Connector IDs come from `list_connectors`. Connectors are added by a person in the app (they sign in with OAuth or set headers), so you can't create one. Send the `addConnector` link.
- `access`: `read` allows tools the server marks read-only; `read_write` allows all of them. Unlisted connectors give no tools.
- Tools reach the model as `<connector slug>__<tool>`, so mention them by that name in the prompt if you want a specific one used.
- `maxTurns` is optional (1–100; unset stops at 100). The last turn runs without tools, so there's always an answer. Each turn is one billable action.
- No retries (`settings.retry` is ignored). The timeout covers the whole run, 5 minutes by default.
- Problems such as a connector that needs reconnecting show as warnings in `edit_graph` results and `review_merge`, and fail the run until fixed.

## Linked listeners

For human-in-the-loop choices. A linked listener has no webhook URL; links the workflow sends start runs there.

```json
[
  { "op": "add_action", "type": "listener", "name": "Approve" },
  { "op": "add_action", "type": "listener", "name": "Reject" },
  { "op": "connect", "from": "post_approval", "to": "approve" },
  { "op": "connect", "from": "post_approval", "to": "reject" }
]
```

- `connect` into a listener links it (stored as `config.link: { from, confirm, expiryDays }`); `disconnect` unlinks it. No data edge is added.
- The linking action reads `{{ approve.url }}` and `{{ reject.url }}` in any Liquid field, such as a Slack block's button `url`. Validation warns when it links but never uses the url.
- Each choice gets its own path downstream; no Condition needed.
- A click shows Continue / Cancel (`confirm: true`, the default) so link previews can't start runs, then a plain thanks page. Links can be used again, and one choice doesn't switch off the other: guard with a Distinct if repeats matter.
- The listener's output is `{ origin, clicked_at }`. `origin` holds the asking run's data by slug: `{{ approve.origin.post_approval.body.ts }}`, `{{ approve.origin.github_pr.body.pull_request.number }}`.
- That data is also inherited as if the link were an edge, so downstream actions can write `{{ post_approval.body.ts }}` or `{{ github_pr.body.pull_request.number }}` directly. The new run's own actions win a slug clash, and chained links pass inherited data on. With several linking actions, a slug only some of them have warns as `partial_lineage`.
- `expiryDays` 1–30, default 7. Links from a branch run on its preview. Test with `send_test_request` and a body shaped like the output.

## Templates

Check `list_templates` before configuring a listener or HTTP action for a named app. It lists the organisation's own templates and every official one (`official: true`). Pin a published version when there is one. Pinning copies the template into the action's config: signature, dedupe and event type checks on a listener; method, URL, auth and body field defaults on an HTTP action.

```json
{ "op": "add_action", "type": "listener", "name": "Linear Issue",
  "template": { "id": "tpl_…", "event_types": ["issue_created", "issue_updated"] } },
{ "op": "add_action", "type": "http", "name": "Comment On Issue", "after": "linear_issue",
  "template": { "id": "tpl_…", "operation": "createComment" },
  "config": { "body": { "mode": "json", "template": {
    "issueId": "{{ linear_issue.body.data.id }}", "body": "Triaged." } } } }
```

- `version` defaults to the latest published one. `event_types` defaults to every event type, and on re-pin to the ones already pinned. `operation` is required for a new HTTP pin.
- `config` applies after the template. Use it for body values.
- A template only suggests env var keys. A new pin pre-fills the listener's `signature.secretEnv` and the HTTP action's auth header (`Authorization: Bearer {{ env.SLACK_BOT_TOKEN }}`). The action owns them after that: point one at another variable with `config`, such as `"signature": { "secretEnv": "LINEAR_TRIAGE_WEBHOOK_SECRET" }` or a header reading `{{ env.SLACK_ALERTS_BOT_TOKEN }}` for a second bot. Re-pins and updates keep them. Switching to another template drops the old credential headers.
- A template listener takes no `conditions` of its own. The app doesn't show them and `edit_graph` refuses them. Filter further with a Condition action right after it:

  ```json
  { "op": "add_action", "type": "condition", "name": "Web Repo Only", "after": "receive_pr_event",
    "config": { "group": { "kind": "group", "combinator": "and", "items": [
      { "kind": "check", "left": "{{ receive_pr_event.body.repository.name }}", "operator": "eq", "right": "web" } ] } } }
  ```

  Connect the next action from it with `handle: "true"`.
- If `get_graph`'s `templates` shows `ownConditions` on a listener, move those checks into a Condition action, then clear them with `update_action` and `config: { conditions: null }`. That keeps the event type checks.
- `get_template` with `event_type` returns the sample payload and schema. With `operation` it returns the full body schema. Missing env var values show in `get_graph` problems, as for any `env.` reference.
- `update_action` with `template: { id, version }` adopts a newer version and keeps the pinned event types or operation. `template: { id, event_types: [...] }` switches event types. `template: null` detaches and keeps everything filled in.
- Only published versions can be pinned.

### Generating and editing

- `generate_template` with `docs_urls` (webhook docs first, plus API pages if you'll call the API). It takes a few minutes; poll `get_template` with `wait_seconds: 60`. A failed generation's `error` and `steps` say what the docs lacked, and it doesn't count towards the daily limit.
- `edit_template` changes the draft with ops: `set_signature`, `set_delivery_id`, `set_event_type`, `remove_event_type`, `set_outgoing`, `remove_outgoing`, `set_operation` and `remove_operation`. The set ops merge by key or add a new item. Field names match what `get_template` returns (`discriminator`, `samplePayload`, `schema`, `baseUrl`, `bodySchema`, `secretEnv`, `tokenEnv`).
- Never change or remove a key that workflows pin. `get_template`'s `versions` lists the workflows on each version.
- A discriminator in the simple form `field == "value" && other == "value"` becomes listener checks. Anything else adds none, so the listener accepts every request.
- `manage_template` with `publish`, `discard_draft` or `delete` needs `confirm: true` after the person agrees. `cancel_generation` doesn't.
- An official template the organisation doesn't own has `readOnly: true`. You can pin it, read it and test with its samples, but not edit, regenerate, publish or delete it. `manage_template` `duplicate` (no confirm) copies its latest version into a new template of the organisation's own, published as v1. Its env var keys are shared; each organisation sets its own values.
- In an official organisation, owners and admins share a template with `make_official` and stop with `stop_official`, both with `confirm: true`. `stop_official` and `delete` are blocked while other organisations' workflows pin it. Publishing an official template needs owner or admin.
