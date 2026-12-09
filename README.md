# GitBrief

![CI](https://github.com/betancourt-ncs/gitbrief/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Railway](https://img.shields.io/badge/Deployed%20on-Railway-0B0D0E?logo=railway&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**GitBrief** is an event-driven AI automation tool for developers to seamlessly share their work with others. It turns GitHub activity into AI-written Slack briefs. Every push, merged pull request, and published release can be briefed in two formats, each delivered to its own Slack channel:

- **Social:** a first-person draft written for a real public audience, ready to post on LinkedIn, X, or any community forum.
- **Direct:** a concise third-person update for a team channel. It explains what changed and why, instead of simply listing commit metadata.

**🥜 In a nutshell:** a developer makes changes or improvements to their project, and GitBrief automatically produces a professional, human-readable summary of what was built, what changed, and why it matters. The output is generated based on the event received and format expected (details below).

**🧑‍💻 Who it's for:** this tool is best suited for developers, vibe-coders, or just about anyone that wishes to share what they're working on with others.

- The **social brief** is tailored for devs who like to build in public, to make the project or feature sharing process more efficient. It tells the story of the work that was done in a way that is readable by both technical and non-technical audiences. The output is a finished social media post that the developer can edit and publish themselves on LinkedIn, X, Reddit, or similar social platforms.

- The **direct brief** works best for devs working in teams. It assumes readers already have project context, so it notifies teammates and collaborators through a concise and technical update: what logic actually changed, where it happened (files, branches, etc.), and how it changes the project's behavior. The output is a short, substantive update for the other people in a Slack channel to quickly understand what actually changed and why it matters.

**🔎 Based on real evidence:** both formats are written based on real GitHub event data. The model only writes about what can be evidenced in the input, and uses **accuracy over completeness** as a governing rule. For a full view of the instructions, guidelines, and success criteria defined for each format + event pair, check out the **prompts/** folder for SOCIAL_CORE.TXT, DIRECT_CORE.TXT, and the event-specific system prompts used. They include a detailed breakdown of the identity, audience, voice, structure, length, content rules, and examples that are expected from the model.

🚀 GitBrief is a multi-tenant service deployed on Railway. Each user has their own signing secret and their own Slack destinations, and every incoming webhook is verified and routed to the right user.

---

## Table of Contents

- [Demo](#demo)
- [Supported Events](#supported-events)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Design Decisions](#design-decisions)
- [Resilience](#resilience)
- [Testing and CI](#testing-and-ci)
- [Deployment](#deployment)
- [Tech Stack](#tech-stack)
- [Known Limitations](#known-limitations)
- [Running Locally](#running-locally)
- [License](#license)

---

## Demo

GitBrief briefing its own v2.0 release, in both formats:

<table>
  <tr>
    <td width="50%"><img src="docs/images/social-release.png" alt="Social brief for the GitBrief v2.0 release in the #gitbrief-social Slack channel"></td>
    <td width="50%"><img src="docs/images/direct-release.png" alt="Direct brief for the GitBrief v2.0 release in the #gitbrief-direct Slack channel"></td>
  </tr>
  <tr>
    <td><sub><b>Social:</b> the v2.0 release, written as a post for a public audience.</sub></td>
    <td><sub><b>Direct:</b> the same release, written as a team update.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/gitbrief-notification.png" alt="Slack notifications from GitBrief in both channels" width="420"><br>
  <sub>Real Slack notifications: one push and one release, each briefed in both formats.</sub>
</p>

### Where the briefs end up

<table>
  <tr>
    <td width="50%"><img src="docs/images/social-push2.jpeg" alt="Mockup of a social brief as a LinkedIn post"></td>
    <td width="50%"><img src="docs/images/social-X-push.jpeg" alt="Mockup of a social brief as a post on X"></td>
  </tr>
  <tr>
    <td><sub><b>Mockup:</b> a social brief posted to LinkedIn. Not a real post.</sub></td>
    <td><sub><b>Mockup:</b> the same brief posted to X. Not a real post.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/direct-pr-pushes.jpeg" alt="Mockup of a team Slack channel with direct briefs for a merged pull request and several pushes"></td>
    <td width="50%"><img src="docs/images/direct-notifications.jpeg" alt="Mockup of Slack notifications for direct briefs"></td>
  </tr>
  <tr>
    <td><sub><b>Mockup:</b> a team channel receiving direct briefs for a merged PR and several pushes.</sub></td>
    <td><sub><b>Mockup:</b> the same briefs arriving as notifications.</sub></td>
  </tr>
</table>

---

## Supported Events

| Event        | Trigger                      | Social              | Direct     |
| ------------ | ---------------------------- | ------------------- | ---------- |
| Push         | Any push                     | Default branch only | Any branch |
| Pull request | `closed` with `merged: true` | ✅                  | ✅         |
| Release      | `published`                  | ✅                  | ✅         |

A format is generated only if the user has a Slack webhook configured for it. A user can have social only, direct only, or both. Every other event type is acknowledged with a `200` status code and ignored.

Social briefs skip feature-branch pushes because work in progress isn't something to post publicly yet. Pushing to the default branch means the work tells a finished story. Direct briefs don't skip them, because a teammate seeing feature-branch work and updates is useful.

---

## How It Works

```mermaid
flowchart TD
    A["GitHub event<br>(push, PR merged, release published)"] --> B["POST /webhook<br>FastAPI on Railway"]
    B --> C{"Tenant lookup<br>by sender.id"}
    C -- unknown sender --> X1["404"]
    C -- found --> D{"HMAC-SHA256 signature<br>with the tenant's secret"}
    D -- missing or invalid --> X2["401"]
    D -- valid --> E["Parse payload<br>+ per-format eligibility"]
    E -- nothing eligible --> X3["200 skipped"]
    E -- at least one format --> F["202 Accepted<br>(response sent here)"]
    F --> G["Background task: social"]
    F --> H["Background task: direct"]
    G --> I["Compose prompt → OpenAI<br>gpt-4o-mini"]
    H --> J["Compose prompt → OpenAI<br>gpt-4o-mini"]
    I --> K["Slack: social channel"]
    J --> L["Slack: direct channel"]
```

**The request path** (everything before the `202`) only decides whether a delivery is valid and what to do with it: identify the tenant, verify the signature, parse the payload, and check which formats are eligible. The response body reports each format as `queued` or `skipped`, with a reason.

**The background path** (everything after the `202`) does the slow work. It builds the prompt, calls OpenAI, and posts to Slack, once per eligible format. GitHub never waits on it. Each format runs in its own background task, and a failure in one never stops the other.

GitHub and Slack never talk to each other directly. GitBrief sits between them: it receives GitHub's outbound webhook and calls Slack's incoming webhook.

---

## Project Structure

<details>
<summary>Click to expand</summary>

```
gitbrief/
├── server.py                 # FastAPI app: /webhook endpoint, tenant lookup, verification, routing, 202 + background tasks
├── auth.py                   # HMAC-SHA256 signature verification over the raw request body
├── payload_parser.py         # Extracts structured data from push, pull_request, and release payloads
├── filters.py                # Per-format eligibility rules
├── briefing.py               # Background tasks: generate and deliver one format, log the outcome
├── slack.py                  # Posts a brief to a Slack incoming webhook
├── formatters/
│   ├── slack_social.py       # Assembles the social prompt and calls OpenAI
│   └── slack_direct.py       # Assembles the direct prompt and calls OpenAI
├── prompts/
│   ├── SOCIAL_CORE.TXT       # Shared rules for every social brief
│   ├── DIRECT_CORE.TXT       # Shared rules for every direct brief
│   └── {format}_{event}.txt  # Event-specific instructions and examples (push, pr, release)
├── db/
│   ├── base.py               # Engine, session factory, get_db() dependency
│   ├── models.py             # Tenant model
│   └── crud.py               # get_tenant() lookup by sender ID
├── scripts/                  # Manual smoke scripts against real Slack, OpenAI, and the live server
├── tests/
│   ├── payloads/             # Real captured GitHub payloads used as fixtures
│   └── test_*.py             # Unit and integration tests
├── .github/workflows/ci.yml  # Runs the test suite on every push and PR
├── railway.toml              # Start command for Railway
├── .python-version           # Python version for CI and Railway
├── requirements.txt          # Runtime dependencies
├── requirements-dev.txt      # Test dependencies
└── .env.example              # Environment variables for local development
```

</details>

---

## Design Decisions

### Acknowledge first, brief in the background

GitHub expects a webhook response within 10 seconds. Two LLM calls and two Slack posts can take longer than that, and when they did, GitHub marked the delivery as failed. GitBrief now responds with `202 Accepted` as soon as a delivery is verified, and generates the briefs with FastAPI `BackgroundTasks` after the response is sent.

|                                   | Before                                | After                                           |
| --------------------------------- | ------------------------------------- | ----------------------------------------------- |
| Time until GitHub gets a response | ~6.1s (whole pipeline, synchronous)   | **0.43s** (in production)                       |
| Large deliveries                  | Could exceed 10s and be marked failed | Unaffected: the work happens after the response |

The endpoint is a plain `def` so FastAPI runs it in a threadpool. That keeps the blocking OpenAI and Slack calls off the event loop, so simultaneous deliveries don't block each other.

### Multi-tenancy: route by sender, verify per tenant

Each tenant is a database row holding a GitHub user ID, a signing secret, and up to two Slack webhook URLs. An incoming delivery's `sender.id` is treated as an untrusted claim: it is used only to find the tenant, then verified against that tenant's own secret. The HMAC is computed over the raw request bytes before any parsing and compared with `hmac.compare_digest`, which avoids timing leaks. Slack destinations come from the tenant row, not from environment variables.

### Two formats, fully independent

Social and direct have separate eligibility rules, separate prompts, separate model settings (temperature 1.0 for social, 0.7 for direct), and separate background tasks. A missing webhook, a failed OpenAI call, or a Slack error in one format never affects the other.

### Composed prompts instead of conditionals

Each brief's instructions are assembled at runtime from two files. A **core** for the format (SOCIAL*CORE.TXT or DIRECT_CORE.TXT) handles voice, tone, audience, Slack formatting rules, etc. The event files ({format}*{event}.txt) act as the **pair** that complement that format with event-specific rules and specifications (how to handle that event, what to emphasize, expected inputs, examples, etc.). The system prompt for any brief then becomes the combination of the core (social vs direct) + the event pair (push vs pull request vs release).

The alternative, one prompt per format with "if this is a release, do X" conditionals, was tested and rejected: `gpt-4o-mini` followed a single explicit conditional about 2 times in 10.
With composed prompts, the model never sees instructions for an event it isn't handling. As a result, the model gets no context bloating, contradictory expectations, or unused instructions. Additionally, the core files always come first, so the stable part of the prompt is a shared prefix that benefits from prompt caching.

### No duplicate briefs on PR merges

Merging a pull request fires two webhooks: `pull_request` and a `push` to the default branch. GitBrief briefs the PR, which carries the author's own title and description, and skips the push that the merge created. Other event-specific 'quirks' are also filtered out (check server.py to see what makes an event eligible for briefing).

---

## Resilience

After a `202`, GitHub has no way to learn what happened next, so failures are handled and logged inside GitBrief. Every log line for a delivery carries the `X-GitHub-Delivery` ID, so one delivery can be traced from receipt to Slack.

| Situation                                                                                      | Behavior                                                                             |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Unknown sender                                                                                 | `404`, not processed                                                                 |
| Missing or invalid signature                                                                   | `401`, not processed                                                                 |
| Event type GitBrief doesn't handle                                                             | `200` with `ignored` and a reason                                                    |
| No eligible formats (no webhook configured, or a feature-branch push for a social-only tenant) | `200` with `skipped` and a reason, no LLM call                                       |
| OpenAI timeout or API error                                                                    | 30s timeout, 2 retries; then that format is dropped and logged                       |
| Slack returns non-2xx                                                                          | Logged with tenant, format, and status; no retry                                     |
| Any other exception in a format's task                                                         | Caught at the task boundary and logged with a traceback; the other format still runs |

---

## Testing and CI

**69 tests** with pytest, split into unit and integration tests:

- **Unit:** signature verification (valid, tampered, missing), tenant lookup, every parser against real captured payloads, prompt assembly for each format and event pair, duplicate-merge detection, and eligibility as a parametrized table covering every tenant shape and branch case.
- **Integration:** FastAPI `TestClient` against the full endpoint: signed requests get `202`, unknown senders `404`, bad signatures `401`, skipped formats are reported correctly, and one format failing still delivers the other.

OpenAI and Slack are always mocked, so tests are deterministic and cost nothing. GitHub Actions runs the suite on every push and on every pull request targeting `main`.

```bash
pip install -r requirements.txt -r requirements-dev.txt
pytest
```

The scripts in `scripts/` cover what the tests deliberately mock: real Slack, real OpenAI, and a running server.

| Script                               | What it checks                                           |
| ------------------------------------ | -------------------------------------------------------- |
| `python -m scripts.ping_slack`       | A Slack webhook accepts a test message                   |
| `python -m scripts.run_social_brief` | A real social brief is generated and delivered           |
| `python -m scripts.send_webhook`     | A signed webhook to a running server comes back `queued` |

---

## Deployment

GitBrief runs on Railway, with the app and a Railway Postgres database in the same project. The app reaches the database over Railway's private network. My endpoint runs on `https://gitbrief.up.railway.app/webhook`. That URL is a webhook receiver, not a website: opening it in a browser returns `405 Method Not Allowed`. Users are added manually for now. Self-serve onboarding through a GitHub App is planned for the next milestone.

- **CI gates deploys.** Railway deploys from `main` automatically, but only after the GitHub Actions checks pass on that commit.
- **Config lives in the repo.** `railway.toml` defines the start command, and `.python-version` is the one source for the Python version in both CI and Railway.
- **Secrets stay out of the repo.** `OPENAI_API_KEY` and `DATABASE_URL` are Railway variables. Per-tenant signing secrets and Slack URLs live in the database.
- **SQLite in development, Postgres in production.** SQLAlchemy keeps the app code the same for both; only `DATABASE_URL` changes.

---

## Tech Stack

| Layer                 | Technology                                                          |
| --------------------- | ------------------------------------------------------------------- |
| Server                | FastAPI + uvicorn                                                   |
| LLM                   | OpenAI Responses API (`gpt-4o-mini`)                                |
| Database              | SQLAlchemy 2.0 ORM; PostgreSQL in production, SQLite in development |
| Integrations          | GitHub webhooks (HMAC-SHA256), Slack incoming webhooks              |
| Testing               | pytest, pytest-mock, FastAPI TestClient                             |
| CI                    | GitHub Actions                                                      |
| Hosting               | Railway                                                             |
| Local webhook testing | ngrok                                                               |

---

## Known Limitations

**Onboarding**

- Users are added manually for now. There is no signup flow yet; self-serve onboarding through a GitHub App is planned for the next milestone.
- Routing assumes the user who triggered the event is the one who should receive the brief. An event triggered by someone without a tenant row (for example, a collaborator pushing to your repo) is rejected with `404`.

**Event handling**

- There is no size filter yet: every eligible event gets a brief, including trivial pushes such as readme typo fixes. Push payloads carry no line counts, so a meaningful threshold needs the diff data a GitHub App would provide.
- Editing a published release fires `edited`, which doesn't produce a brief.
- On borderline inputs, release briefs can treat a minor release as a major one.
- Duplicate suppression only covers merges done in GitHub's interface. A merge made locally and then pushed can still produce both a PR brief and a push brief.

**Operations**

- Background tasks live in the app's memory. Briefs still in progress when the app restarts or redeploys are lost.
- GitHub doesn't redeliver failed webhooks automatically, so a lost delivery has to be redelivered manually.
- If the database is unreachable, the tenant lookup fails and GitHub receives a `500`.
- There are no database backups yet.
- A brief cut off at the output token cap isn't detected automatically yet. The caps sit well above the longest briefs seen so far.

---

## Running Locally

<details>
<summary>Setup instructions</summary>

**Prerequisites:** Python 3.14, an OpenAI API key, and a Slack workspace where you can add incoming webhooks. [ngrok](https://ngrok.com) is needed only to receive real GitHub webhooks.

**1. Install**

```bash
git clone https://github.com/betancourt-ncs/gitbrief.git
cd gitbrief
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
```

**2. Configure**

```bash
cp .env.example .env
```

Fill in `OPENAI_API_KEY`. The default `DATABASE_URL` creates a local SQLite file, `gitbrief.db`. The other variables are only used by the smoke scripts; see the comments in `.env.example`.

**3. Start the server**

```bash
uvicorn server:app --reload
```

The `tenants` table is created on startup.

**4. Add yourself as a tenant**

You'll need your GitHub user ID (the `id` field at `https://api.github.com/users/<your-username>`), a signing secret, and at least one Slack webhook URL. Generate a secret with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Then insert the row:

```bash
sqlite3 gitbrief.db "INSERT INTO tenants (sender_id, signing_secret, social_webhook_url, direct_webhook_url) VALUES (<your-github-id>, '<secret>', '<social-slack-url>', '<direct-slack-url>');"
```

Either webhook URL can be `NULL` if you only want one format. Put the same secret in `.env` as `LOCAL_SIGNING_SECRET` to use the smoke scripts.

**5. Send it events**

- **Without GitHub:** `python -m scripts.send_webhook` sends a signed push payload to the local server.
- **With real GitHub events:** start a tunnel with `ngrok http 8000`, then in your repo go to Settings → Webhooks → Add webhook:

| Field        | Value                                 |
| ------------ | ------------------------------------- |
| Payload URL  | `https://<your-ngrok-domain>/webhook` |
| Content type | `application/json`                    |
| Secret       | Your tenant's signing secret          |
| Events       | Pushes, Pull requests, Releases       |

<details>
<summary>Where to get the Slack and OpenAI values</summary>

**OpenAI API key**

1. Go to [platform.openai.com](https://platform.openai.com)
2. Open API keys → Create new secret key
3. Copy it right away; it's shown only once

**Slack incoming webhook URL**

1. Go to [api.slack.com/apps](https://api.slack.com/apps) → Create New App → From scratch
2. Turn on **Incoming Webhooks** under Features
3. Add a new webhook to your workspace and choose a channel (one per format if you use both)
4. Copy the webhook URL

</details>

</details>

---

## License

MIT
