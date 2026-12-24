# GitHub event → Slack message

"Can we post to Slack when a PR is merged?" Yes, with a GitHub webhook and a Slack incoming webhook.

```
github (listener) → message (liquid, json) → post_to_slack (http)
```

## Setup

- **Slack:** create an app with Incoming Webhooks and add one to the channel. The URL is the secret.
- **GitHub:** repo Settings › Webhooks › Add. Payload URL: the listener URL. Content type `application/json`. Secret: a random string. Events: Pull requests.

## Env vars

| Key | Secret |
| - | - |
| `GITHUB_MERGES_WEBHOOK_SECRET` | yes |
| `GITHUB_MERGES_SLACK_URL` | yes |

Set the secrets as SKILL.md › Secret values describes: pipe them into `fabrik env set` if you can, or send the `set_env_var` link.

## edit_graph ops

```json
[
  { "op": "add_action", "type": "listener", "name": "GitHub",
    "config": {
      "signature": { "header": "x-hub-signature-256", "algorithm": "sha256", "encoding": "hex", "prefix": "sha256=", "secretEnv": "GITHUB_MERGES_WEBHOOK_SECRET" },
      "dedupe": { "header": "x-github-delivery" },
      "conditions": { "kind": "group", "combinator": "and", "items": [
        { "kind": "check", "left": "{{ github.headers.x_github_event }}", "operator": "eq", "right": "pull_request" },
        { "kind": "check", "left": "{{ github.body.action }}", "operator": "eq", "right": "closed" },
        { "kind": "check", "left": "{{ github.body.pull_request.merged }}", "operator": "eq", "right": "true" } ] } } },
  { "op": "add_action", "type": "http", "name": "Post to Slack", "after": "github",
    "config": {
      "method": "POST",
      "url": "{{ env.GITHUB_MERGES_SLACK_URL }}",
      "body": { "mode": "json", "template": {
        "text": ":rocket: {{ github.body.sender.login }} merged <{{ github.body.pull_request.html_url }}|#{{ github.body.pull_request.number }} {{ github.body.pull_request.title }}> into {{ github.body.repository.full_name }}" } } } }
]
```

## Variations

- **Summarise the PR first:** add an LLM action between them with `{{ github.body.pull_request.body }}` and post `{{ <its slug> }}`.
- **Different channels per repo:** a Condition on `github.body.repository.name`, with a Slack action on each handle.
- **Issues instead:** event `issues`, actions `opened`, `labeled`; fields under `github.body.issue`.
