# tolper

A GitHub App that reads an issue thread and replies with an LLM-generated
comment. It listens to GitHub webhooks, so it reacts to the conversation instead
of polling the API.

## How it works

1. GitHub sends an `issue_comment` webhook to `/api/webhook`.
2. The app verifies the payload signature with the webhook secret and
   authenticates as a GitHub App (App ID + private key) through Octokit.
3. It fetches the comments of the issue and builds a prompt from them.
4. The OpenAI API generates the reply, and the app posts it back as a comment.

```
src/
  server/   webhook receiver and GitHub App handlers
  openai/   prompt building and the OpenAI client
```

## Running locally

```bash
npm install
npm run dev
# forward GitHub webhooks to your machine
npx smee -u <your-smee-url> -t http://localhost:3000/api/webhook
```

Environment variables (`.env`):

| Variable | What it is |
| --- | --- |
| `APP_ID` | GitHub App ID |
| `WEBHOOK_SECRET` | secret used to verify webhook payloads |
| `PRIVATE_KEY_PATH` | path to the GitHub App private key |
| `API_KEY` | OpenAI API key |
| `ORGANIZATION` | OpenAI organization |

## Stack

Node.js, Octokit (GitHub Apps and webhooks), OpenAI API, smee.io for local
webhook delivery.
