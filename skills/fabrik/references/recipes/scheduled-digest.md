# Weekday digest → Slack

"Can we post a summary of yesterday's merged PRs to Slack every weekday morning?" Yes, with a pulse, GitHub's search API, an LLM summary and a Slack incoming webhook.

```
every_morning (pulse) → merged_prs (http) → summarise (llm) → post_to_slack (http)
```

## Setup

- **GitHub:** a fine-grained token with read access to the repo's pull requests.
- **Slack:** create an app with Incoming Webhooks and add one to the channel. The URL is the secret.
- **Anthropic:** an API key. Skip this env var if the organisation already shares `ANTHROPIC_API_KEY`.

## Env vars

| Key | Secret |
| - | - |
| `PR_DIGEST_GITHUB_TOKEN` | yes |
| `PR_DIGEST_SLACK_URL` | yes |
| `ANTHROPIC_API_KEY` | yes (shared) |

Set the secrets as SKILL.md › Secret values describes: pipe them into `fabrik env set` if you can, or send the `set_env_var` link.

## edit_graph ops

```json
[
  { "op": "add_action", "type": "pulse", "name": "Every Morning",
    "config": { "mode": "cron", "expression": "0 9 * * 1-5", "timezone": "Australia/Sydney" } },
  { "op": "add_action", "type": "http", "name": "Merged PRs", "after": "every_morning",
    "config": {
      "method": "GET",
      "url": "https://api.github.com/search/issues",
      "query": [
        { "key": "q", "value": "repo:kestrel-labs/app is:pr is:merged merged:>={{ every_morning.scheduled_at | date: '%s' | minus: 86400 | date: '%Y-%m-%dT%H:%M:%S%:z' }}" },
        { "key": "per_page", "value": "50" } ],
      "headers": [
        { "key": "Authorization", "value": "Bearer {{ env.PR_DIGEST_GITHUB_TOKEN }}" },
        { "key": "Accept", "value": "application/vnd.github+json" } ] } },
  { "op": "add_action", "type": "llm", "name": "Summarise", "after": "merged_prs",
    "config": {
      "provider": "anthropic", "model": "claude-sonnet-5-5", "apiKeyEnv": "ANTHROPIC_API_KEY",
      "system": "Write a short Slack digest of merged pull requests: one line each, grouped by theme. If there are none, say so in one line.",
      "prompt": "{% for pr in merged_prs.body.items %}- #{{ pr.number }} {{ pr.title }} by {{ pr.user.login }}: {{ pr.html_url }}\n{% endfor %}" } },
  { "op": "add_action", "type": "http", "name": "Post to Slack", "after": "summarise",
    "config": {
      "method": "POST",
      "url": "{{ env.PR_DIGEST_SLACK_URL }}",
      "body": { "mode": "json", "template": { "text": "{{ summarise }}" } } } }
]
```

The search covers the 24 hours before the tick. `%:z` writes the offset, so the time is right whatever the worker's timezone.

## Testing

- Switch off **Post to Slack** with `set_action_enabled` first.
- Pulses don't fire on branches. Fire it once with `dispatch_event` on `every_morning` (kind `custom`), then read the run with `get_execution`.
- After merging, it fires at 9:00 Sydney time on weekdays, within about a minute.

## Variations

- **Every hour instead:** `{ "mode": "interval", "every": 1, "unit": "hours" }`, and search `merged:>=` the hour before.
- **Skip empty days:** a Condition on `{{ merged_prs.body.total_count }}` `gt` `0` before **Summarise**.
