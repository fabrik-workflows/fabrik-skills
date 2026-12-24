# Testing and debugging

## Where tests run

- On the branch you name, with Preview env vars and the branch's action switches.
- On `main` with Production env vars, only with `confirm_production: true` after the person agrees. These runs record as `mode: live`, not `test`.
- Test runs skip signature checks and dedupe. Listener conditions still apply. Distinct, Meter and Gather count test runs against the branch's state. A Delay waits in test runs too; Release in the app sends it on.
- HTTP and LLM calls are real. Switch off side effects first with `set_action_enabled`.
- Runs follow the live graph: deleting an edge, editing or switching off an action reaches running executions from their next step. To stop a runaway loop, switch off an action in it or delete its back edge.
- Test runs are billed like live runs. Every action that runs counts once, however many retries it took; disabled actions are free. An agent-mode LLM call counts once per turn.
- Agent runs: `get_event` (or `get_execution` with payloads) returns `agent.turns[]`, each with the model's text, tool calls with input and output or error, and tokens. Read them to see why an agent answered as it did. `stop_reason: "max_turns"` means the limit forced the answer.
- While billing has paused the organisation, test runs are refused with the reason. Tell the person; only an owner or admin can pay, on the Billing page.

## Ways to start a run

| Tool | Use when |
| - | - |
| `send_test_request` | No real traffic yet. Build the body from the sender's documented example payload, with lower-case header names. |
| `send_test_request` with no `body` on a template listener | No real traffic yet, and the listener pins a template. Sends the sample payload of `event_type`, or of its first pinned event type. |
| `dispatch_event` `dispatch` on the listener | Resend a real request. `list_events` on the listener with `source: production` lists live ones, and a branch can dispatch them. |
| `dispatch_event` on a pulse | Fire a pulse once now. Pulses don't fire on their own on branches, the initial branch included. Any kind works; `dispatch` keeps that event's `scheduled_at`. |
| `dispatch_event` `rerun` | You changed an action's config and want to run it again on the same upstream data. |
| `dispatch_event` `rerun` with no `event_id` | Nothing upstream has run yet, and the action doesn't read upstream values (or empty is fine). Runs it as if it were the root: references to actions above it render empty, `env.*` resolves, and everything below it runs. Works on an action with nothing above it too. |
| `dispatch_event` `custom` | Test one downstream action with a hand-written output. Pass `lineage_event_id` so upstream references resolve. |

All of them wait up to `wait_seconds` (default 30) and return the execution.

## Reading an execution

- `status`: `succeeded`, `partial` (some path failed), `failed`, `filtered` (listener conditions didn't match; see `conditionsTrace`), `running` (call `get_execution` with `wait_seconds`), `unpaid` (the organisation was paused for billing, the listener answered `402` and nothing ran; an owner or admin can replay it from Billing after paying).
- Each event: `action`, `status` (`succeeded`, `failed`, `disabled`), `handle` on conditions, `input` (fields after Liquid), `output`, `error`, `warnings`.
- `disabled` means the action's switch is off on that deployment; the path stopped there on purpose.
- `stops`: paths that ended with nothing to pass on, so they have no event: a Scatter with an empty list, a Meter that dropped the event, or a Distinct repeat with `allowRepeats` off. Each has `action`, `parent` (the event whose path ended) and `reason`. That is success, not failure.
- A condition that took `false`, or a case, with nothing on that edge ends the path quietly. That is success, not failure. A case condition's `handle` is the case `id` or `else`.
- Large payloads are truncated; `get_event` returns one in full.

## Common failures

| Symptom | Cause | Fix |
| - | - | - |
| `No action is called x` | Typo in a slug, or the action was renamed | `get_graph`, fix the reference |
| `Env var X isn't set in preview` | Missing Preview value | `set_env_var` with `preview`, or `fabrik env set KEY preview` for a secret |
| Field rendered empty, warning "isn't upstream" | Reads an action on another path | Reconnect, or move the field |
| Field rendered empty, warning "doesn't exist" | Wrong payload path | `get_event` on the listener event and check the real shape |
| Run `filtered` | Listener conditions didn't match | Read `conditionsTrace`; compare with the real payload |
| HTTP 401/403 from the target | Wrong token or header | Check `input.headers` on the event (secrets show as `***`) |
| HTTP 4xx about the body | Wrong JSON shape | Check `input.body`; remember single-expression values keep their type |
| Live requests `rejected` | Signature secret or header wrong | Check the listener's `signature` and the secret in the right environment |
| Test run refused: "Paused…", live requests `unpaid` | Billing paused the organisation | Ask an owner or admin to pay, or raise the spend cap, on the Billing page; then replay from there |

## Live traffic

- Before the first merge, live requests to the initial branch's URL run that branch with Preview env vars.
- `list_executions` with `source: production` and `mode: live` shows real runs after merging, along with any tests run on `main`.

## Review before merging

- `review_merge` returns a `review` block. `status` is `ready` (you can merge), `needs_owner_approval` or `changes_requested` (the owner's), with each reviewer's `status` (`asked`, `approved`, `changes_requested` or `dismissed`, plus what a dismissed decision was) and any note.
- `merge_branch` on an owned workflow without the owner's current approval merges nothing: it returns `status: "blocked"`, the review and a `review_url` for the person.
- `ask` takes emails of organisation members and emails them to review. Asking never locks the branch. The merger's own approval never counts.
- After the owner's `changes_requested`, fix the branch, then `ask` them again. The edit dismisses their decision.
- `review.comments` lists comment threads from the review canvas: `anchor` is `{ actions: [slugs] }` or `{ from, to }`, with `author`, `body`, `replies` and `resolved` (`null`, `{ by: name }`, or `{ by: "auto", reason }` when an edit changed or removed what it pointed at). When asked to address review feedback, work through the open threads, then ask the reviewers again with `merge_branch`'s `ask`.
