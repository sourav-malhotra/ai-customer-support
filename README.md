# AI Customer Support Automation

An AI-powered email support agent. It reads incoming customer emails from a Gmail inbox, classifies them, looks up answers in a knowledge base, and either sends a reply or escalates to a human. Every decision is made by deterministic Python guardrails, and every action is logged to PostgreSQL.


## Highlights

- **Two-stage LLM pipeline:** a small, fast model classifies each email; a stronger model drafts the reply using tools that read knowledge-base sections.
- **Structured output:** all model responses are validated against Pydantic schemas, so code can branch on typed fields instead of parsing free text.
- **The model proposes, the code decides:** a decision layer in plain Python escalates attachments, angry customers, refund requests, missing information, and replies that promise actions the bot cannot perform.
- **Loop protection:** guards skip mail sent by the system itself, from its own address, and auto-replies or bulk mail.
- **Audit trail:** every email, ticket, message, and processing event is stored in PostgreSQL (Supabase).
- **Evals:** a golden-email test set checks that the pipeline picks the right category and action.
- **Admin dashboard:** a React app to monitor events and tickets and to edit the knowledge base without redeploying.

## Architecture

```mermaid
flowchart TD
    A[Gmail inbox] --> B[Poller]
    B --> C{Guards}
    C -- skip --> L[(Events log)]
    C -- pass --> D[Classifier LLM]
    D -- needs human / attachment --> E[Escalate]
    D -- can handle --> F[Support agent + knowledge-base tools]
    F --> G{Decision rules in Python}
    G -- reply --> H[Send reply via Gmail]
    G -- escalate --> E
    E --> I[Acknowledgement + flag for a human]
    H --> L
    I --> L
```

## Tech stack

| Area | Tools |
|---|---|
| Language and tooling | Python 3.13, uv |
| Backend | FastAPI |
| Email | Gmail API with OAuth 2.0 |
| AI | Pydantic AI, Pydantic, LLM provider of your choice (set by a `provider:model` string) |
| Database | PostgreSQL on Supabase, psycopg, Supabase CLI migrations |
| Evals | Pydantic Evals |
| Dashboard | React, Vite, TypeScript, Tailwind CSS, shadcn/ui |
| Containers (optional) | Docker, Docker Compose |

## How it works

1. **Poll:** every N seconds the poller lists inbox emails that do not yet have the `ai-processed` label.
2. **Claim:** the pipeline records an event for the message so it is never processed twice.
3. **Guard:** emails sent by us, from our own address, or auto-submitted, bulk, or list mail are skipped with a logged reason.
4. **Classify:** the classifier returns a support section (paddle boards, shelving, returns and warranty, shipping, other), whether a human is needed, a reason, and an acknowledgement.
5. **Answer:** if no escalation is needed, the support agent reads the relevant knowledge-base sections through tools and returns a structured reply.
6. **Decide:** Python rules escalate if there is an attachment, the classifier asked for a human, the agent chose to escalate, information is missing, the issue type is on the escalation list, or the reply promises an action.
7. **Respond and log:** the reply (or an acknowledgement for escalations) is sent through Gmail, and tickets, messages, and events are saved to Postgres.

## Project structure

```
.
├── app/
│   ├── ai/                 # schemas, classifier, agent, rules, decide
│   ├── config.py           # settings loaded from .env (Pydantic Settings)
│   ├── db.py               # Postgres client (psycopg)
│   ├── gmail.py            # Gmail API client
│   ├── guards.py           # skip rules (loop protection)
│   ├── main.py             # FastAPI app and dashboard API routes
│   ├── pipeline.py         # end-to-end message handling
│   └── poller.py           # polling loop
├── dashboard/              # React admin dashboard
├── evals/                  # golden emails and eval runner
├── knowledge_base/         # markdown source files for the knowledge base
├── playground/             # run the AI pipeline without sending email
├── scripts/                # one-off dev scripts (refresh token, seeding, checks)
├── supabase/migrations/    # SQL schema migrations
├── Dockerfile
├── docker-compose.yaml
└── .env.example
```

## Getting started

### Prerequisites

- Python 3.13 and [uv](https://docs.astral.sh/uv/)
- Node.js 22 or later
- A **dedicated test Gmail account** (do not use your personal inbox)
- A Google Cloud project with the Gmail API enabled
- A [Supabase](https://supabase.com) project and the Supabase CLI
- An API key for your chosen LLM provider

### 1. Clone and install

```bash
git clone https://github.com/sourav-malhotra/ai-customer-support.git
cd ai-customer-support
uv sync
cp .env.example .env
```

### 2. Set up Gmail access

1. In Google Cloud, enable the **Gmail API** and configure the OAuth consent screen as **External**, adding your test account as a test user.
2. Add the `gmail.modify` scope and create a **Desktop app** OAuth client.
3. Download the client file as `credentials.json` into the project root (it is git-ignored).
4. Generate your refresh token and add the printed values to `.env`:

```bash
uv run python scripts/get_refresh_token.py
```

> In test mode the refresh token expires after about 7 days. Re-run the script when it stops working.

### 3. Set up the database

```bash
supabase login
supabase link --project-ref <your-project-ref>
supabase db push
```

Add the Supabase **session pooler** connection string to `.env` as the database URL, then load the knowledge base:

```bash
uv run python scripts/seed_knowledge_base.py
```

### 4. Choose your models

Set the classifier and agent models in `.env` (or `app/config.py`) using Pydantic AI's `provider:model` format, and add the matching API key. Any provider supported by Pydantic AI works. Use a small, fast model for the classifier and a stronger one for the agent.

### 5. Run it

Use three terminals:

```bash
# API
uv run fastapi dev app/main.py

# Poller
uv run python -m app.poller

# Dashboard
cd dashboard && npm install && npm run dev
```

Send an email to the test inbox and watch it appear in the dashboard. The dashboard login is `admin` plus the dashboard password set in `.env`.

## Testing and evals

Try the pipeline without sending any email:

```bash
# open the playground script and run it with a question
```

Run the golden-email evals:

```bash
uv run python evals/run_evals.py
```

Each golden case holds an email, the expected section, and the expected action (reply or escalate). LLM output varies between runs, so scores can change; the runner retries transient API errors. When a case fails, fix the underlying rule in the prompt or knowledge base rather than pasting the test example into the prompt.

## Run with Docker (optional)

```bash
docker compose up -d --build
```

This starts the API and the poller as containers. Make sure `.env` is present and only one copy of the poller is running at a time.

## Security notes

- Never commit `.env` or `credentials.json`. Both are listed in `.gitignore`.
- Use a throwaway Gmail account and fictional data only.
- The dashboard uses basic authentication, which is only a first layer and not meant for the public internet.

## Limitations and next steps

- Emails with attachments are always escalated, because attachments are not analyzed.
- Polling adds delay; Gmail Pub/Sub webhooks would make it instant but need a public HTTPS endpoint.
- Knowledge-base lookup is section-based, not vector search; large knowledge bases would need embeddings and hybrid search.
- Evals check category and action, not reply quality; LLM-as-judge scoring would be a useful addition.
- Untrusted email content could try prompt injection; stricter input handling is a good next step.
- The dashboard needs a proper login (SSO or two-factor), a domain, and HTTPS before real use.

