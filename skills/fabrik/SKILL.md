---
name: fabrik
description: Decide whether one service's event can trigger an action in another, and build it with Fabrik, a webhook workflow tool. Use when someone asks "when X happens, can we do Y?", "can we start a Claude scheduled task when a Linear issue is created or updated?", "is there a way to post to Slack whenever a Stripe payment fails?", "can GitHub stars call our API?", "can we post a digest to Slack every weekday morning?", or any question about connecting one app's events to another app, API, LLM step or AI agent that uses tools in other apps through MCP, even if Fabrik isn't named. Also use to build, test, debug, merge or roll back a Fabrik workflow, set Fabrik environment variables, generate, edit or publish a Fabrik template, or read why a Fabrik run failed.
---

# Fabrik

Fabrik connects services: an incoming webhook starts a run, optional transforms, conditions and LLM steps shape the data, and HTTP requests call out. An LLM step in agent mode can also call tools in other apps through the organisation's connectors (MCP servers). Workflows are edited on branches, tested against real or hand-written events, and merged to production.

The `fabrik` MCP server (`https://app.fbrk.cloud/api/mcp`) does everything below. If its tools aren't available, answer feasibility questions from this skill and tell the person how to connect: `claude mcp add --transport http fabrik https://app.fbrk.cloud/api/mcp`.

## Answering "when X happens, can we do Y?"

Work through these before saying yes. Read [references/feasibility.md](references/feasibility.md) for the details and the common senders.

1. **What starts it?** Fabrik starts from an incoming webhook (a listener) or a schedule (a pulse: every N minutes, hours or days, or a cron expression in a timezone). If X has no webhooks, a pulse can call X's API on a schedule, but runs keep no state of their own, so it can't tell new items in a list from ones it has seen (a Scatter on the list plus a Distinct on each item's ID can skip items seen in the last 7 days). Say so, and suggest a webhook from X or X's own automation when only new items matter.
2. **Can the event be told apart?** Most senders post many event types to one URL. Name the field that identifies the event (Linear: `type` and `action`; GitHub: the `x-github-event` header and `action`). Fabrik filters with listener conditions, or, on a listener pinned to a template, with the template's event types plus a Condition action after the listener for anything else.
3. **Can Y be done with HTTP calls or an LLM step?** Any REST or GraphQL API with a token works. Note the auth (Bearer, Basic, a custom header) and that the key goes in an env var. Short-lived tokens work too, as a minted env var that Fabrik fetches and renews: OAuth client credentials, a GitHub App installation token (acting as the app, not a person), a Google service account, or a person's OAuth sign-in (see [Minted variables](#minted-variables)). If Y needs judgement across several lookups or actions in other apps ("find the matching issue and link it"), an agent-mode LLM call can do it with connector tools. Check `list_connectors` for the MCP servers the organisation has, or say which one they'd need to add.
4. **Does a person need to decide?** Approvals and choices fit: a linked listener per choice, reached by links the workflow sends (see building.md).
5. **Anything that doesn't fit?** A run doing more than 15 minutes of work, waits longer than 24 hours (a Meter, Gather or Delay), lists over 1,000 items, or returning Y's result in the webhook response. Say what changes.
6. **Answer plainly**, then offer to build it. Give the shape in one line, for example: Linear webhook → filter to issues created or updated → build the prompt → POST to the scheduled task's fire URL.

## Building it

Read [references/building.md](references/building.md) before the first `edit_graph`. The loop:

1. `get_reference` with topic `overview` if you haven't used Fabrik in this session.
2. `create_workflow` (new) or `create_branch` (existing). Never edit `main`.
3. `list_templates`. For each app the workflow listens to or calls, use its published template if it has one ([Templates](#templates)).
4. `list_env_vars`, then `set_env_var` for each key the workflow needs, named as [Naming](#naming) describes. For agent-mode LLM calls, `list_connectors` for connector IDs; if one is missing, give the person the `addConnector` link, since connectors need a person to sign in. Set secret values the way [Secret values](#secret-values) describes, so they never pass through the chat.
5. `edit_graph` to add the listener and actions in one call, with Title Case names ([Naming](#naming)). Pin templates with the `template` field on `add_action`. Use `get_reference` topic `actions` for config fields.
6. `set_action_enabled` off for actions with side effects (posting, creating, triggering) unless the person wants them to fire during tests.
7. Test: `send_test_request` with a realistic payload from the sender's docs (on a template listener, leave out `body` to send the template's sample), or, once real traffic exists, `list_events` on the listener with `source: production` and `replay_event` one onto the branch.
8. Read the execution that comes back. Every event shows its input, output, error and warnings. Fix with `edit_graph` and run again. Use `render_liquid` to try a template against real data before saving it.
9. Switch side effects back on and run once end to end if the person agrees.
10. `review_merge`, show the person what changes and any blocking checks, and merge with `merge_branch` and `confirm: true` only after they say yes. If `review_merge`'s `review.status` is `needs_owner_approval` or `changes_requested`, the workflow has an owner who isn't the person and merging needs the owner's approval: `merge_branch` merges nothing and answers `status: "blocked"` with the reason. Pass `ask` (emails) to ask the owner or others to review (no `confirm` needed). Tell the person who was asked, and call `merge_branch` again once `review.status` is `ready`.
11. Give the person the listener URL to paste into the sender (from `get_workflow`), with the signing secret steps from [references/senders.md](references/senders.md).

## Templates

A template is reviewed configuration for one app: webhook signing, delivery ID header, event types with sample payloads, and API operations with auth. `list_templates` returns the organisation's own templates and Fabrik's official ones for popular apps. Details are in [references/building.md](references/building.md#templates) and `get_reference` topic `templates`.

- **Use one when it exists.** Pin a published template instead of writing signature, dedupe, event checks, URLs and auth by hand. A listener takes `template: { id, event_types }`, and an HTTP action takes `template: { id, operation }` plus body values in `config`. `get_template` with `event_type` gives the sample payload to write Liquid against.
- **A template listener filters by event type only.** Never give it `conditions` of its own: the app doesn't show them and `edit_graph` refuses them. Put other filtering (a repository, a label, a sender) in a Condition action right after the listener, and connect the rest of the workflow to its `true` handle.
- **Official templates are read-only.** Pin them like your own. One from another organisation has `readOnly: true`. To change it, `manage_template` `duplicate` copies it into a template of the organisation's own.
- **Generate one only when it's worth it.** Never when an official template covers the app. Do it when the app will be used by more workflows than this one (or the person asks for a template), it signs webhooks or has several event types or API calls, and its docs are public and cover payloads, headers and signing. Skip it for a one-off workflow, the person's own app, a simple target like a Slack incoming webhook, or docs behind a login. Build those by hand.
- **Ask before generating.** Each generation counts towards the organisation's 10 a day. Say why a template is worth it, then call `generate_template` and poll `get_template` with `wait_seconds`.
- **A person reviews before publishing.** Go through the draft with the person, fix it with `edit_template`, and publish with `manage_template` and `confirm: true` once they agree. Only published versions can be pinned.
- **Updates are adopted on a branch.** `get_graph` shows `updateAvailable` on a pinned action. Check what changes with `get_template` `compare_from`, then re-pin with `update_action` `template: { id, version }`, test and merge.

## Naming

- **Actions** get short Title Case names with spaces: `Linear Issue`, `Build Prompt`, `Fire Routine`. The editor shows the name, and Fabrik derives the slug that Liquid reads from it (`Build Prompt` → `{{ build_prompt.text }}`). Never pass a snake_case slug as the name.
- **Env var keys are shared by every workflow in the organisation.** When a value belongs to one workflow, put that workflow in the key: `<WORKFLOW>_<THING>`, such as `LINEAR_ROUTINE_FIRE_URL`, `LINEAR_ROUTINE_TOKEN` and `LINEAR_ROUTINE_WEBHOOK_SECRET`. That covers signing secrets, fire URLs and their tokens, Slack incoming webhook URLs, and channel, label or team IDs. A generic key like `CLAUDE_ROUTINE_URL` clashes with the next workflow that fires a routine.
- Keep a plain key only for a credential several workflows share on purpose, such as `ANTHROPIC_API_KEY` or the org's own `STRIPE_API_KEY`.
- Check `list_env_vars` before adding a key. If it exists and `usedBy` names other workflows, reuse it only when it's the same credential. Otherwise pick a more specific key; never overwrite someone else's value.

## Secret values

Keep a secret's value out of the conversation. Pick the first way that works:

1. **You have a shell, and the value is somewhere you can pipe from** (an environment variable, a password manager CLI, a file the person names): use the Fabrik CLI. The value goes from the pipe to Fabrik, and you only see the command.

   ```bash
   printenv STRIPE_API_KEY | fabrik env set STRIPE_API_KEY all --secret --yes
   op read "op://Vault/Stripe/key" | fabrik env set STRIPE_API_KEY preview --secret
   ```

   The environment is `production`, `preview` or `all`. Pass `--yes` only after the person agrees to set a Production value; without it, a piped Production value is refused. The value never goes in an argument. Run it with `npx @fbrk/cli` if `fabrik` isn't installed (`npm install -g @fbrk/cli`). If `fabrik whoami` says you're not signed in, ask the person to run `fabrik login` themselves: it needs their browser.
2. **Otherwise**, call `set_env_var` with the key and `secret: true` but no values, and send the person the returned link to paste the values in the app.
3. Only take a value the person pastes into the chat if they choose to. Never ask them to.

`set_env_var` with values is for plain values such as URLs.

## Minted variables

When the API needs a token that expires, use a minted env var instead of a stored one. Fabrik fetches the token, caches it until 5 minutes before it expires, and the workflow reads it as `{{ env.KEY }}` like any other.

| Type | Use it for |
| - | - |
| `client_credentials` | APIs with an OAuth client credentials grant (token URL, client ID and secret, scopes). |
| `github_app` | Calling GitHub as an app: App ID, installation ID and private key give an installation token. |
| `google_service_account` | Google APIs as a service account: the JSON key file and scopes, optionally acting as a user. |
| `oauth` | Acting as a person: the customer's own OAuth app, signed in per environment. Needs offline access so Fabrik gets a refresh token. |

Setups hold private keys and client secrets, so a person sets them up in the app. Call `set_env_var` with the key and `minted` set to the type, and send the person the returned link: it opens the setup with the key filled in. `list_env_vars` shows each token's state, such as `ready`, `fetch failed: …` or `not signed in`. A run that reads one with no token fails and says why. Listener conditions can't read minted keys.

## Rules

- Production changes need the person's explicit yes: `merge_branch`, `rollback`, tests on `main`, Production env values, switches on `main`, `rotate_webhook_url` and `archive_workflow`. So do publishing, discarding, deleting, `make_official` and `stop_official` on a template (`manage_template`). These tools refuse without `confirm: true`.
- Test runs are real. HTTP and LLM actions fire unless switched off.
- Never guess payload fields. Check the sender's docs or a real event (`get_event`) before writing Liquid against it.
- Keep secrets in env vars and reference them as `{{ env.KEY }}`. Never paste a secret into a config field.
- Give agents the least access that works: `read` unless the task must change things. Agent tool calls are real, and agents never retry.
- Owners and review: a workflow has one owner or none, and its creator owns it. Review lives on the branch, and nothing locks a branch: `edit_graph` always works. On an owned workflow, anyone but the owner (and their agents) needs the owner's approval of the branch as it is now. The owner's change request blocks merging; anyone else's is advice. `review_merge`'s `review.outstanding` lists asked people who haven't approved and standing change requests: they don't block, but name them to the person before merging. An edit to config or edges dismisses every approval and change request; moving tiles doesn't. Without an owner nothing gates merging. Rollback never needs review. People set owners in the app; agents can't.
- A branch has an optional markdown description anyone can edit: `manage_branch` with `action: describe` and `description`. It becomes the version message on merge unless `merge_branch` passes `message`. Describe a branch you build so reviewers know what it does.
- When the person wants to review (anyone but the branch's author can, at any time, asked or not), decide with `approve_merge` (`decision: approve | request_changes`, optional `note`) after they say which. It never merges.
- A new workflow's initial branch URL becomes the production URL on the first merge, so the sender can be pointed at it before the first merge.

## References

- [references/feasibility.md](references/feasibility.md): what fits, what doesn't, and common senders and targets.
- [references/building.md](references/building.md): actions, Liquid, conditions, agent mode and `edit_graph` patterns.
- [references/testing.md](references/testing.md): testing and debugging runs.
- [references/senders.md](references/senders.md): signatures, delivery IDs and event fields per sender.
- Recipes: [Weekday digest → Slack](references/recipes/scheduled-digest.md), [Linear → Claude scheduled task](references/recipes/linear-to-claude-routine.md), [GitHub → Slack](references/recipes/github-to-slack.md), [Stripe → HTTP](references/recipes/stripe-to-http.md), [Sentry → triage agent](references/recipes/sentry-triage-agent.md).
