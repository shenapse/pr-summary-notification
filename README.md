# pr-summary-notification

A reusable GitHub Actions workflow that summarizes pull requests with AI and posts the summary to a Discord channel.

```text
pull_request event ─▶ reusable workflow ─▶ PR-Agent /describe (read-only) ─▶ JSON ─▶ jq ─▶ tsickert/discord-webhook ─▶ Discord
```

- **[PR-Agent](https://github.com/The-PR-Agent/pr-agent)** (`/describe`, pinned Docker image) fetches the PR metadata and diff, handles large PRs and token limits, and calls the LLM. It is used only as a summarizer: publishing is turned off and the token is read-only, so the PR is never modified.
- **jq** inside the workflow turns PR-Agent's JSON output into one Discord embed.
- **[tsickert/discord-webhook](https://github.com/tsickert/discord-webhook)** delivers the embed.

You don't need a server, database or Discord bot.

## What gets posted

| PR event | Default | Posts |
|---|---|---|
| `opened`, `reopened` (non-draft) | on | AI summary |
| `ready_for_review` (draft → ready) | on | AI summary |
| `synchronize` (new commits) | off | AI summary of the updated PR |
| merged | on | Short notice, no AI call |
| `closed` without merging | off | Short notice, no AI call |

These events are always skipped, with a notice in the run log:

- draft PRs (configurable)
- PRs from forks
- PRs triggered by Dependabot

Fork and Dependabot runs can't read the repository's Actions secrets.

The AI summary has five sections: **Overview**, **Key changes**, **Purpose**, **User impact** and **Breaking changes**. It aims to be readable by non-developers, and it is not a code review.

The embed shows:

- repository
- PR number, title and link
- author
- event
- PR type
- `+additions / -deletions` and the number of changed files
- timestamp

Mentions are disabled (`allowed_mentions: {parse: []}`).

If the summary is too long for an embed, it is cut at a line boundary. A link to the workflow run follows, and the full summary is in that run's job summary. If PR-Agent could not analyze every changed file, the embed says so.

## Setup

### 1. Create a Discord webhook

In Discord, go to *Channel settings → Integrations → Webhooks → New Webhook* and copy the webhook URL.

### 2. Add secrets to the repository that will use it

*Settings → Secrets and variables → Actions → New repository secret*:

| Secret | Required | Purpose |
|---|---|---|
| `DISCORD_WEBHOOK_URL` | yes | Where notifications are posted |
| `OPENAI_API_KEY` | for AI-summary events | LLM access for PR-Agent |

The workflow authenticates to GitHub with the built-in `GITHUB_TOKEN`, so no extra GitHub credential is needed.

> **Data sharing:** each AI summary sends the PR's title, description, commit messages, linked issues, `AGENTS.md` (from the default branch) and diff to OpenAI. Make sure this is allowed for your repository.

### 3. Add the caller workflow

Create `.github/workflows/pr-summary.yml` in the target repository:

```yaml
name: PR summary

on:
  pull_request:
    types: [opened, reopened, ready_for_review, closed]

permissions:
  contents: read
  pull-requests: read
  issues: read

jobs:
  pr-summary:
    # Pin to a full commit SHA of this repository.
    uses: shenapse/pr-summary-notification/.github/workflows/pr-summary-discord.yml@<commit-sha>
    with:
      language: en-US # optional, see "Configuration"
    secrets:
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
```

`on.pull_request.types` decides which GitHub events start the workflow, and the `events` input decides which of them post. Both need to cover the events you want: add `synchronize` to the types when you enable it, and keep `closed` for merge and close notices.

This repository uses its own workflow the same way; see [`.github/workflows/pr-summary.yml`](.github/workflows/pr-summary.yml).

## Configuration

Everything is configured through workflow inputs (`with:`). A `.pr_agent.toml` in the target repository is deliberately **ignored**.

Every string input treats an empty value as "use the default". That means you can pass repository variables straight through and change settings without editing the workflow, for example `model: ${{ vars.PR_SUMMARY_MODEL }}`.

| Input | Default | Description |
|---|---|---|
| `events` | `opened,reopened,ready_for_review,merged` | Comma-separated events from `opened`, `reopened`, `ready_for_review`, `synchronize`, `merged` and `closed`. |
| `include-drafts` | `false` | Also summarize draft PRs. |
| `model` | `gpt-6-luna` | [LiteLLM model ID](https://docs.pr-agent.ai/usage-guide/changing_a_model/) used by PR-Agent. |
| `fallback-models` | `gpt-6.1-terra` | Comma-separated models to try if the main model fails, or `none`. |
| `reasoning-effort` | `low` | `none`, `minimal`, `low`, `medium` or `high`. |
| `language` | `en-US` | Summary language as a locale, e.g. `ja-JP`. |
| `summary-length` | `standard` | `short` (≤3 key changes, ~700 chars), `standard` (≤6, ~1500), `detailed` (≤10, ~3000). |
| `extra-instructions` | — | Appended to the built-in summary instructions, e.g. `Mention the Jira ticket if one is referenced.` |
| `discord-username` | `PR Summary` | Display name of the webhook post. |
| `discord-avatar-url` | webhook default | Avatar of the webhook post (https URL). |
| `discord-thread-id` | — | Post into a thread of the webhook's channel. |
| `pr-agent-image` | pinned 0.51.0 | PR-Agent CLI image. It must be pinned by digest. |

The built-in summary instructions are in the *Generate summary with PR-Agent* step of [`pr-summary-discord.yml`](.github/workflows/pr-summary-discord.yml).

### Other LLM providers

PR-Agent supports many providers through LiteLLM. To switch away from OpenAI:

1. Set `model` (and `fallback-models`) to that provider's LiteLLM model ID.
2. Add the provider's key as a secret of the reusable workflow, and pass it to the `docker run` call using PR-Agent's variable name, e.g. `ANTHROPIC__KEY`. See [Changing a model](https://docs.pr-agent.ai/usage-guide/changing_a_model/).

## Security

- **Least privilege:** the job's token has only `contents: read`, `pull-requests: read` and `issues: read`. PR-Agent also runs with `publish_output=false`, which turns off its comments, labels and description edits, so it is blocked from writing twice over.
- **No untrusted code runs:** the workflow never checks out the PR. PR-Agent reads the diff through the GitHub API inside a pinned container.
- **Triggers:** only `pull_request` is accepted; other triggers make the job fail, and forks are skipped. `pull_request_target` is never used.
- **Injection:** PR titles, descriptions, code and AI output are handled as data:
  - they reach shell steps only through files and environment variables, never `${{ }}` interpolation into scripts
  - jq builds the JSON
  - Discord mentions are disabled
  - the model is told to treat PR content as data
- **Pinned dependencies:** PR-Agent is pinned by image digest and the Discord action by commit SHA.
- **Secrets** are passed only as masked secrets. They are never printed, and the webhook URL is only checked against the expected format.

## Error handling

| Failure | Behavior |
|---|---|
| Missing or invalid secret or input | The job fails before any work, with an error saying what to fix. |
| LLM error or rate limit | PR-Agent retries (up to 4 times with backoff, honoring `Retry-After`) and then tries the fallback models. If everything fails, the job fails. |
| PR-Agent failure, or missing, invalid or empty JSON | The job fails. **Nothing is posted to Discord.** |
| Large PR | PR-Agent splits or clips the diff. The embed notes any files that were not analyzed. |
| Summary too long for Discord | It is truncated at a line boundary, with a link to the full summary. |
| Discord delivery failure | Delivery is retried once after 20 s, then the job fails. |

Errors appear as annotations on the workflow run.

## Updating dependencies

- **tsickert/discord-webhook:** Dependabot (`.github/dependabot.yml`) opens PRs for new versions. When reviewing one, check that the SHA matches the release tag.
- **PR-Agent:** update `DEFAULT_PR_AGENT_IMAGE` in `pr-summary-discord.yml` by hand.
  1. Pick a release from <https://github.com/The-PR-Agent/pr-agent/releases>.
  2. Get the digest: `docker buildx imagetools inspect pragent/pr-agent:<version>` (or Docker Hub's tag page).
  3. Read the release notes for changes to `--json-output`, `[pr_description]` settings or the `/describe` output fields (`description`, `type`, `pr_files`).
  4. Open a PR in this repository. The self-test workflow posts a summary of that PR, which exercises the new version.
- **Callers** pin this workflow by commit SHA and bump it when they want the changes.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Run is green but nothing was posted | Look for a "Skipped:" notice in the run: the event isn't enabled, the PR is a draft, it comes from a fork, or Dependabot triggered it. |
| No run at all | The caller's `on.pull_request.types` doesn't include the event. |
| "Secret … is missing or empty" | The secret isn't set, or the caller doesn't pass it under `secrets:`. |
| "PR-Agent failed to generate a summary" | Check the PR-Agent log lines above the error. Common causes are an invalid or over-quota API key (`AuthenticationError`, `RateLimitError`) or a model ID that doesn't exist. |
| "Discord delivery failed" | The webhook was deleted or the channel is gone, or Discord rate-limited the post. Check the `Webhook returned …` log line. |
| `Resource not accessible by integration` | The caller workflow's `permissions:` is missing `contents`, `pull-requests` or `issues: read`. |

## Known limitations

- tsickert/discord-webhook treats HTTP 404 from Discord (for example, a deleted webhook) as success: it logs `Webhook returned 404` but doesn't fail the step. Check the log when a run is green but nothing appeared.
- The Discord action v7.0.0 declares the `node20` runtime, and GitHub runs it on its current Node version.
- "Analysis incomplete" is detected from PR-Agent's placeholder for files the model didn't describe. Recheck this after upgrading PR-Agent.
