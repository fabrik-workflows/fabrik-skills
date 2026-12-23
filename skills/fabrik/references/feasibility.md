# Feasibility

## The shape Fabrik runs

```
(listener | pulse) → [liquid transform | condition | llm call]* → http request(s)
```

- **Triggers:** incoming HTTP requests, or a schedule. Each listener has its own URL, `https://webhooks.fbrk.cloud/<org>/<wh_…>`. A pulse fires every N minutes, hours or days (lined up with UTC), or on a five-field cron expression in a timezone, within about a minute of its time; one minute is the finest. Pulses fire on production only, never on branches. A workflow can have several listeners and pulses.
- **Steps:** Transforms (reshape to text or JSON with Liquid), conditions (deterministic checks or an LLM yes/no), LLM calls (Anthropic or Google, with the org's own key, text or JSON-schema output; in agent mode they call connector tools in a loop) and HTTP requests (any method, JSON, form or raw body, Bearer, Basic or custom-header auth).
- **Flow:** a graph that may loop. Paths fan out and run in parallel. Conditions route on `true` and `false`, or on up to 8 named cases plus Else. Scatter runs each item of a list down its own path; Gather joins them back, or batches events across runs. Delay waits before the next step, up to 24 hours. A loop repeats until something changes: connect back to an earlier action and exit through a Condition. Each pass is billed, Liquid reads each slug's latest pass, and `{{ execution.iteration }}` counts passes from 1. An execution may repeat actions 1,000 times in all.
- **Cost:** $0.40 per 1,000 actions after 2,500 free each month. Every action that runs counts once, whatever its type, so a listener → Liquid → HTTP Request workflow is 3 actions per request, and a pulse counts like a listener. Free: retries, disabled actions, and requests that never run (filtered, duplicate, rejected, rate-limited, unpaid). LLM Calls use the organisation's own key, so the provider bills those tokens directly. An agent-mode LLM call counts once per turn (each model request), up to Max turns (at most 100).

## Yes, with notes

| Want | How |
| - | - |
| "Every morning", "every 5 minutes", "weekdays at 9" | A pulse. Interval for every N minutes, hours or days; cron with a timezone for a local time of day. |
| React only to some events | Listener conditions on the payload or headers. Filtered requests are logged, nothing runs. On a template listener, pick event types, and filter further with a Condition action after it. |
| Only react to a specific change ("when the status changes to Done") | Condition on the new value and on the sender's "previous values" field (Linear `updatedFrom`, GitHub `changes`). |
| Call an API that needs data from another API first | Two HTTP actions in sequence; the second reads `{{ first.body.… }}`. |
| Summarise, classify or extract | LLM call, JSON mode with a schema, then use the fields downstream. |
| Look things up or act across apps with judgement ("find the cause and link the matching issue") | Agent-mode LLM call with connector tools (MCP servers the org has connected), Read or Read & write per connector. Set Max turns to cap cost. |
| Do two things at once | Two edges out of the same action. |
| Ignore duplicate deliveries | Listener dedupe on the sender's delivery ID header. |
| Smooth out bursts, or stay under a downstream API's limit | A **Meter** before the HTTP request: evenly spaced by default, queueing up to 24 hours (the wait doesn't count against the run's 15 minutes, and other runs keep going) or dropping, optionally per key such as per customer. Listeners have no rate limit. |
| Wait before the next step ("check again in 10 minutes", "remind at the due time") | A **Delay**: a fixed amount of seconds, minutes or hours, or Liquid that renders a number or a time to wait until, up to 24 hours. The wait doesn't count against the run's 15 minutes. |
| Run once per thing when the sender fires several updates ("only the first update per issue today") | A **Distinct** keyed on the entity, e.g. `{{ linear.body.data.id }}`: the first N per key in a window (up to 7 days) pass; repeats stop, or go out a `repeat` path with `allowRepeats`. |
| Repeat until something changes ("check X until it's ready", "fetch every page") | A **loop**: connect a Condition back to an earlier action and send its other handle onward. Put a Delay in the loop to space the checks; its wait doesn't use the run's 15 minutes, up to 24 hours. Each pass is billed. See building.md › Loops. |
| Do something for each item in a list ("for each issue the query returns, post a comment") | An **Scatter** on the list (`{{ fetch.body.data.issues.nodes }}`, up to 1,000 items): each item runs down its own path, in parallel. Put a Meter after it for a rate-limited target. |
| Collect per-item results back into one ("summarise all the PRs in one message") | After the per-item steps, an **Gather** with key `{{ split.id }}`, item the per-item result and size `{{ split.total }}`; its window caps the wait for items that fail. |
| Batch events across runs ("one Slack digest every 10 minutes", "group updates per team") | An **Gather** keyed on the group, with a window of how often to send and no size, or a size to send every N. The first run in each batch waits (up to 24 hours) and goes on with all the items. |
| Ask a person and carry on with their answer ("approve before deploying", "pick Accept or Decline") | A **linked listener** per choice. The action that messages them (Slack, email) uses `{{ approve.url }}`; each click opens a confirm page and starts a new run at that listener, with `origin` holding the asking run's data. Nothing waits, so the answer can come days later (links last up to 30 days). |
| Answer a verification challenge | Listener response body with Liquid over the request, e.g. Slack's `{{ listener.body.challenge }}`. |

## No, in v1

| Want | Why not | Suggest |
| - | - | - |
| "Process one issue's events strictly in order" | Every request starts its run at once, and runs aren't ordered once they're going | A Distinct per issue if only the first matters; a Meter per issue (key) spaces them out in arrival order, but their later steps can still finish out of order. A target that tolerates races (upserts, idempotency keys) |
| "Every 10 seconds" | Pulses fire at most once a minute | A webhook from the source |
| "Only the new items since last time", beyond 7 days | Runs keep no state of their own. A pulse can fetch the list, Scatter it and put a Distinct on each item's ID, but Distinct remembers keys for at most 7 days | Within 7 days: pulse → HTTP fetch → Scatter → Distinct on the item ID. Beyond: a webhook from the source, or a target that ignores duplicates (an idempotency key, an upsert) |
| "Wait 2 days, then…" | Runs get 15 minutes of work, and only a Meter, Gather or Delay can wait, for up to 24 hours | Schedule the follow-up in the target app |
| "For each of 5,000 items, call…" | A Scatter splits at most 1,000 items, and all items share the run's 15 minutes of work | Page through the list in several runs (a pulse per page), or a target API that accepts a batch |
| "Reply to the webhook with the result" | Responses are fixed per listener | Have the workflow call back to the sender's API instead |
| A sender with no webhooks | Nothing pushes an event | A pulse that calls its API on a schedule, if acting on the same data again is fine; otherwise that app's own automation |
| An agent with local tools, stdio MCP servers or a sandbox | Connectors are remote MCP servers over Streamable HTTP only | A hosted MCP server, or an HTTP action to the service's API |
| An agent that runs for more than a few minutes | Agent runs time out (5 minutes by default) inside the 15-minute run limit | Split the work, or trigger a Claude scheduled task ([recipe](recipes/linear-to-claude-routine.md)) |

## Senders (webhook sources)

| App | Webhooks | Notes |
| - | - | - |
| Linear | Yes: issues, comments, projects, cycles, labels, reactions | HMAC SHA-256 signature. See [senders.md](senders.md). |
| GitHub | Yes: repo, org and app webhooks | HMAC SHA-256 with `sha256=` prefix. |
| Stripe | Yes | Signature includes a timestamp, which Fabrik's HMAC check can't verify. See [senders.md](senders.md) for the workaround. |
| Slack | Events API, slash commands, interactivity | Same timestamp issue as Stripe. URL verification challenge is supported. |
| Your own app | Anything that can POST | Sign the body with HMAC SHA-256 for easy verification. |
| Google Sheets, Gmail, Notion | Not as plain webhooks | Apps Script, Gmail push via Pub/Sub, or Notion automations can POST to a listener. |

## Targets

Anything reachable over HTTPS with a token: Slack incoming webhooks and Web API, Linear GraphQL, GitHub REST, Notion, Jira, PagerDuty, Discord webhooks, your own API, and Claude scheduled tasks via their fire URL ([recipe](recipes/linear-to-claude-routine.md)). Private networks and localhost are blocked.

Tokens that expire work as minted env vars, which Fabrik fetches and renews:

| Auth | Fits? | How |
| - | - | - |
| Static API key or personal token | Yes | A secret env var. |
| OAuth client credentials (Linear, Microsoft Graph app-only, Zoom Server-to-Server, PayPal, Auth0, Okta) | Yes | `client_credentials` minted variable. |
| GitHub App (act as the app, not a person) | Yes | `github_app` minted variable: App ID, installation ID, private key. Tokens last an hour and renew. |
| Google service account | Yes | `google_service_account` minted variable: the JSON key and scopes. |
| Acting as a person (Google, Microsoft, Slack, Xero, QuickBooks, HubSpot) | Yes, with the customer's own OAuth app | `oauth` minted variable, signed in per environment. Needs offline access for a refresh token. |
| A JWT used directly as the bearer (App Store Connect, APNs) | Not yet | Fabrik signs JWTs only to swap them for a token. |
| Per-request signing (AWS SigV4, OAuth 1.0a, exchange HMAC APIs) | No | Each request needs its own signature over the method, URL and body. |
| Username and password login for a session token | No | |
