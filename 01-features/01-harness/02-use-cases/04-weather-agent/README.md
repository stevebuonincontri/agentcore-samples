# Weather Agent — Harness + Evaluations + Gateway + Observability

![The Weather Agent web app: chat on the left; Weather, Traces, Skills, Optimization and Evaluations tabs on the right, with the Optimization tab showing Optimize and Apply and test](images/ui.svg)

*A mock-up of the current UI (the Optimization tab is open). The older screenshot, with only three tabs, is still in [images/app_example.png](images/app_example.png).*

## Overview

A full-stack weather agent web app that integrates **six AgentCore capabilities** in a single demo:

1. **AgentCore Gateway** — Creates a Gateway resource with an Exa MCP target, routing all tool calls through the managed proxy for centralized observability
2. **Guardrails** — The code creates a Bedrock guardrail for PII (email, phone, address), but does **not** attach it to the harness or to any invoke call, so it does not change answers today (see [the guardrail note](#bedrock-guardrail-created-but-not-attached))
3. **Observability** — CloudWatch traces with full agent loop visibility
4. **Skills** — Generate weather forecast Excel spreadsheets using the xlsx skill (fetched from Git at invocation time)
5. **Evaluations** — Batch evaluation scoring with built-in evaluators (Helpfulness, Correctness, Coherence, etc.)
6. **Optimization** — AI-generated system prompt recommendations based on agent traces

The web app features:
- A **chat interface** where users ask weather questions
- **Weather data cards** that update in real time (temperature, wind, UV, sunrise/sunset)
- A **Traces panel** showing live trace IDs from CloudWatch (searchable in GenAI Observability)
- A **Skills panel** to generate weather forecast XLSX reports
- An **Evaluations panel** that triggers batch evaluations and displays scores
- An **Optimization panel** that generates AI-improved system prompts from your traces. **Apply and test** makes the recommended prompt active and shows the same question answered under the old and the new prompt

## Architecture at a glance

**Where everything runs.** The React UI and the FastAPI backend run on your computer (`./start.sh` starts both). The
agent, its microVM, the Gateway, CloudWatch and the evaluation and optimization services are in AWS. The only thing
outside AWS is the Exa MCP server the Gateway calls:

![Architecture: the React UI and FastAPI backend on your computer; in AWS the AgentCore Gateway to the Exa MCP server, one harness microVM calling Amazon Bedrock, CloudWatch, batch evaluation, optimization and a guardrail that is created but not attached](images/architecture.svg)

**What each button does.** Chat and Generate Report run in the agent's microVM and share one session. Traces, Run Eval
and Optimize only read what CloudWatch already holds. Apply and test asks one question in two fresh sessions:

![Flow: the six UI actions, the backend call each makes, whether it uses the chat session and what comes back](images/flow.svg)

- **The agent** is the harness's managed agent loop. It runs inside the session's microVM in AWS, not on your computer.
  Each chat message carries the weather-only instructions and gets the Gateway as a tool.
- **The Gateway** sits between the agent and the Exa MCP server. Every tool call goes through it, so the calls are traced.
- **The backend** (`backend/`) creates or reuses the AWS resources, streams chat answers to the UI and calls the
  evaluation and optimization APIs. The frontend never talks to AWS directly.

The original text diagram, with the guardrail line corrected:

```
┌──────────────────────────────────────────────────────────────────┐
│  Frontend (React + Vite) — http://localhost:5173                 │
│                                                                  │
│  ┌─────────────────────┐    ┌─────────────────────────────────┐  │
│  │     Chat Panel       │   │ Tabs: Weather · Traces · Skills │  │
│  │   (send queries)     │   │  · Optimization · Evaluations   │  │
│  │                      │   │ (cards, trace IDs, XLSX, scores,│  │
│  │                      │   │  Optimize + Apply and test)     │  │
│  └──────────┬───────────┘   └────────────────┬────────────────┘  │
└─────────────┼─────────────────────────────────┼──────────────────┘
              │                                 │
              │  POST /api/chat (SSE)           │  GET  /api/traces
              │  (the chat also uses the        │  POST /api/generate-report
              │   active prompt)                │  POST /api/evaluate
              │                                 │  POST /api/optimize
              │                                 │  POST /api/optimize/apply
              │                                 │  POST /api/optimize/reset
              ▼                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│  Backend (FastAPI) — http://localhost:8000                       │
│                                                                  │
│  ┌────────────┐  ┌────────┐  ┌──────────────┐  ┌─────────────┐   │
│  │ resources  │  │ agent  │  │observability │  │ evaluation  │   │
│  │    .py     │  │  .py   │  │     .py      │  │    .py      │   │
│  └─────┬──────┘  └───┬────┘  └──────┬───────┘  └──────┬──────┘   │
└────────┼──────────────┼──────────────┼─────────────────┼─────────┘
         │              │              │                  │
         ▼              ▼              ▼                  ▼
┌──────────────────────────────────────────────────────────────────┐
│  AWS (AgentCore + Bedrock + CloudWatch)                          │
│                                                                  │
│  AC Gateway ──► Exa MCP ──► Web Search (live weather data)       │
│  Harness ─────► Claude Haiku 4.5 (agent orchestration)           │
│  Guardrail ───► created, not attached (no PII masking today)     │
│  Skills ──────► xlsx skill (Git-fetched, weather report gen)     │
│  CloudWatch ──► Trace observability (GenAI Observability)        │
│  Batch Eval ──► Built-in evaluators (Helpfulness, Correctness…)  │
│  Optimization ► System prompt recommendations from traces        │
└──────────────────────────────────────────────────────────────────┘
```

## How many harnesses and sessions does the demo use?

| | Web app (`./start.sh`) | Python script (`weather_agent.py` / `./run.sh`) |
|---|---|---|
| Harnesses | **1**, created on the first run and **reused** on later runs (IDs are saved in `resource_info.json`) | **1** per run, deleted at the end |
| Gateways | 1 (with one Exa target), also reused | 1 per run |
| Sessions | **One per chat.** The first message creates a session ID, and every later message, plus Generate Report, uses it. Reloading the page starts a new session. | **One** for the whole run: all 4 turns and the evaluation use it |
| Where the session ID is shared | Chat and Generate Report (same VM, same `/tmp`) | Turns 1 to 4 (so later turns remember the earlier ones) |
| Where it is not used | Traces, Run Eval and Optimize read CloudWatch for the whole harness, not one session | — |

A new session ID is a new, empty microVM. Reusing the ID is what lets the agent remember the earlier turns, and what
lets Generate Report find the same VM the chat used.

## Quick Start

First do [Set up your environment](#set-up-your-environment-profile-region-account), then:

```bash
./start.sh
```

One command: installs dependencies, provisions AWS resources (Gateway, Harness, Guardrail), starts the backend and frontend. Open **http://localhost:5173**.

To stop servers: `Ctrl+C`. To delete AWS resources: `./cleanup.sh`.

## Steps the demo runs

### Web app (`./start.sh`)

| Step | Who | What happens | You should see |
|---|---|---|---|
| 1 | `start.sh` | Checks Python, Node.js, the AWS CLI and your credentials, then prints the account, identity and region | `AWS Account: ...`, `Region: ...` |
| 2 | `start.sh` | Creates a virtual environment named `venv` **in this folder** (if missing) and installs `backend/requirements.txt` | `Python dependencies ready` |
| 3 | `start.sh` | `npm install` in `frontend/` (first run only) | `Frontend ready` |
| 4 | Backend | Starts FastAPI. On the first run it creates the IAM role, the Gateway and its Exa target, the harness and the guardrail. The script waits up to 6 minutes and says provisioning may take 3 to 5 minutes. | `Backend ready` |
| 5 | `start.sh` | Starts the Vite frontend | `App is running!` and `http://localhost:5173` |
| 6 | You | Ask weather questions in the chat | Streamed answers and weather cards |
| 7 | You | Open the Traces tab | Trace IDs for the last 10 minutes |
| 8 | You | Click **Generate Report** | An XLSX forecast to download |
| 9 | You | Click **Run Eval** | Scores from 8 built-in evaluators |
| 10 | You | Click **Optimize** | A suggested system prompt and why |
| 11 | You | Click **Apply and test** under the recommendation | The same test question answered under the old and the new prompt; the chat now uses the new prompt (**Reset to original** undoes it) |
| 12 | You | `Ctrl+C` stops the servers; `./cleanup.sh` deletes the AWS resources | `Cleanup complete.` |

Traces, evaluation and optimization need [CloudWatch Transaction Search](#prerequisites) switched on, and only traces
from chats **after** you enable it are indexed. Chat first, then use those buttons.

### Python script (`weather_agent.py`)

The same capabilities as one terminal run, with no web app. It creates its own harness and cleans up when it finishes.

| Part | What happens |
|---|---|
| 1 | Create the IAM role, a Gateway with the Exa target and a harness |
| 2 | Create the Bedrock guardrail (skipped with `--skip-guardrail`) |
| 3 | One session, four turns: current weather, wind, UV and sun times, then moon phase plus a message containing fake contact details |
| 4 | Query CloudWatch for the traces |
| 5 | Batch evaluation of that session (skipped with `--skip-evals`; adds about 90 seconds for span ingestion) |
| 6 | Delete everything it created (skipped with `--skip-cleanup`) |

The script does **not** run the Skills or Optimization steps; those are only in the web app.

## Set up your environment (profile, region, account)

Do these steps in **every new terminal**. This sample has two routes and they set up Python differently.

**1. Go to this folder.**

```bash
cd ~/agentcore-samples/01-features/01-harness/02-use-cases/04-weather-agent
```

**2. Set the AWS profile and region.** Option A loads them from the project's `.env` file (`AWS_PROFILE`, `AWS_REGION`,
`AWS_DEFAULT_REGION`; no secrets, since credentials stay in `~/.aws/credentials`). If you don't have it, copy
`00-getting-started/.env.example` to `00-getting-started/.env` and fill it in.

```bash
set -a; source ~/agentcore-samples/00-getting-started/.env; set +a
```

Option B sets them by hand (use your own profile name):

```bash
export AWS_PROFILE=<your-profile>
export AWS_DEFAULT_REGION=us-east-1      # recommended below; use the region where you enabled Transaction Search
```

**3. Show what is set, and your account.** This also confirms your credentials work:

```bash
echo "Profile: $AWS_PROFILE"
echo "Region:  $AWS_DEFAULT_REGION"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
echo "Account: $AWS_ACCOUNT_ID"
```

You should see your profile name, a region and a 12-digit account id. If the account line prints an error, your
credentials or SSO session are not valid (run `aws sso login --profile "$AWS_PROFILE"` if you use SSO). `start.sh` reads
`AWS_DEFAULT_REGION`, then `aws configure get region`, then falls back to `us-east-1`, so set it explicitly. The backend
and the scripts use the **same** region for every call, and CloudWatch Transaction Search must be on in that region.

**4. Python, depending on the route.**

- **Web app (`./start.sh`) and `./run.sh`:** you do **not** activate the repo venv. These scripts create and use their
  **own** `venv` folder inside this sample, built with whatever `python3` is first on your `PATH`. To use the same Python
  3.13 as the other samples, create it once yourself before the first run (the scripts only create it if it is missing):

  ```bash
  python3.13 -m venv venv
  ```

- **`weather_agent.py` run by hand:** use the repo's virtual environment, four folders up, like the other samples:

  ```bash
  source ../../../../.venv/bin/activate
  python --version                                      # Python 3.13.x
  python -m pip install -r ../../requirements.txt       # python -m pip, not bare pip
  ```

  If `.venv` does not exist, create it from the repo root with `python3.13 -m venv .venv`, activate it, and run the
  same `python -m pip install` line.

## Python script vs. web app vs. AgentCore CLI

This sample has **no AgentCore CLI route**: everything is created with boto3 (`create_harness`, `create_gateway`, ...).
The real choice is between the web app and the script:

| | Web app (`./start.sh`) | Python script (`weather_agent.py` or `./run.sh`) |
|---|---|---|
| What it is | React UI + FastAPI backend | One terminal run |
| Python environment | Its own `venv` in this folder, made by `start.sh` | Repo `.venv` (by hand) or this folder's `venv` (via `run.sh`) |
| Needs Node.js | Yes (18+) | No |
| Chat | Yes, in the browser | 4 fixed turns |
| Skills (xlsx report) | Yes | No |
| Evaluations | Yes, scores the whole harness | Yes, scores the run's one session |
| Optimization | Yes | No |
| AWS resources | Created on the first run, **kept** and reused | Created and **deleted** each run (unless `--skip-cleanup`) |
| Cleanup | `./cleanup.sh` | Automatic |
| Best for | Trying every feature and showing the UI | A quick, repeatable end-to-end check |

For an AgentCore CLI walkthrough of a harness, see the [custom containers](../../01-advanced-examples/01-custom-containers/README.md)
sample; this one has no CLI steps.

## How It Works

### Web App Flow

1. **Start** — `./start.sh` provisions Gateway + Harness + Guardrail (or reuses existing ones)
2. **Chat** — User asks weather questions; agent searches via Gateway's Exa MCP target
3. **Weather Cards** — Parsed metrics (temperature, wind, UV, etc.) appear as visual cards
4. **Traces** — Each invocation generates traces visible in the Traces tab and in CloudWatch > GenAI Observability > Bedrock AgentCore > Traces
5. **Skills** — Click "Generate Report" to create an XLSX weather forecast using the xlsx skill
6. **Evaluations** — Click "Run Eval" to trigger a batch evaluation; results show scores for Helpfulness, Correctness, Coherence, and more (also visible in Bedrock AgentCore > Evaluations > Batch evaluation)
7. **Optimization** — Click "Optimize" to generate an AI-improved system prompt from your traces (also visible in Bedrock AgentCore > Optimizations > Recommendations), then "Apply and test" to try it
8. **Cleanup** — `./cleanup.sh` deletes all AWS resources including batch evaluations

## Key Features

### AgentCore Gateway
The demo creates an AgentCore Gateway resource (`create_gateway` + `create_gateway_target`) and passes it to the harness as `type: "agentcore_gateway"`. The Gateway acts as a managed proxy between the agent and external tool servers:
- Centralized routing for MCP tool traffic
- Automatic observability (every tool call through the Gateway is traced)
- Configurable auth (NONE in this demo, supports IAM/OAuth)

### Bedrock guardrail: created but not attached
The backend (and `weather_agent.py`) creates a guardrail that anonymizes email, phone, address and US Social Security
numbers, and the script's Turn 4 sends fake contact details "to test the guardrail". But the guardrail ID is never
passed to the harness or to an `invoke_harness` call, and the harness APIs in the boto3 version used here have no
guardrail parameter. So **nothing masks PII in this demo today**: the guardrail only exists in your account and is
deleted at cleanup. Treat the guardrail as a placeholder until the harness supports attaching one.

### Observability
Every `invoke_harness` call automatically generates traces in CloudWatch. The Traces tab shows trace IDs that you can search in:
- **CloudWatch > GenAI Observability > Bedrock AgentCore > Traces**

### Skills (xlsx)
The "Generate Report" button creates a 7-day weather forecast Excel spreadsheet using the AgentCore xlsx skill. The skill is fetched from Git (`https://github.com/anthropics/skills`) at invocation time — no container setup or pre-installation required. The report uses the last city you asked about.

If the Git-based skill call fails, the backend falls back to installing the skill inside the VM. That fallback attaches a Node.js container (`node:slim`) to your harness with `update_harness`, so the harness changes permanently.

### Batch Evaluations
The "Run Eval" button triggers a batch evaluation that scores the harness's traces using built-in evaluators:
- InstructionFollowing, Helpfulness, Correctness, Faithfulness, ResponseRelevance, Coherence, Conciseness, Refusal

The web app scores the harness's whole CloudWatch log group (every session in it), not only the current chat. Results appear in the web app and are also visible in:
- **Bedrock AgentCore > Evaluations > Batch evaluation**

### Optimization
The "Optimize" button analyzes your agent's traces and generates an AI-improved system prompt optimized for goal success. It uses the `start_recommendation` API with your harness traces (last 7 days) as input. The recommended prompt and explanation are displayed in the web app.

**Apply and test.** Under the recommendation, **Apply and test** makes that prompt the one the chat sends (held in the backend's memory only, so restarting the backend restores the original), then asks one test question twice in fresh sessions, once under the old prompt and once under the new one, and shows both answers with the tools each used. **Reset to original** switches back. It does not change the harness itself, and the next Optimize starts from the active prompt.

Results are also visible in:
- **Bedrock AgentCore > Optimizations > Recommendations**

## Prerequisites

- Python 3.10+
- Node.js 18+ (web app only)
- AWS CLI configured with credentials (`aws sts get-caller-identity` should work). Recommended region: **us-east-1** (`export AWS_DEFAULT_REGION=us-east-1`)
- Model access enabled for Claude Haiku 4.5 in Amazon Bedrock
- [CloudWatch Transaction Search](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html) enabled — **required** for Traces, Evaluations, and Optimization to work. After enabling, wait 10-15 minutes before using these feature so the Bedrock AgentCore dashboard in CloudWatch can become available. Only traces from invocations *after* enabling will be indexed.

## AWS Permissions Required

> **Note:** The policies below use broad access for simplicity in this demo. In production environments, follow the principle of least privilege and create custom IAM policies scoped to only the specific resources and actions your agent needs.

| Policy | Purpose |
|--------|---------|
| `BedrockAgentCoreFullAccess` | Harness, Gateway, Batch Evaluations |
| `AmazonBedrockFullAccess` | Model invocation, Guardrails |
| `IAMFullAccess` | Create the harness execution role (first run only) |
| `CloudWatchFullAccessV2` | Query traces + batch evaluation output logs |

## Running

### Web App (recommended)

```bash
./start.sh
```

One command: creates a virtual environment, installs Python and Node.js packages, provisions AWS resources, starts the FastAPI backend and React frontend.

Open **http://localhost:5173** once the script prints "App is running!".

```bash
# Stop servers without deleting AWS resources:
# Press Ctrl+C (resources persist for next ./start.sh)

# Stop servers AND delete all AWS resources:
./cleanup.sh
```

Logs are in `backend.log` and `frontend.log` in this folder (`tail -f backend.log`).

### Python script (headless, cleans up after itself)

Run this separately, **not while the web app is running**, and not on a machine where the web app's resources are in
use: both create a harness with the shared `HarnessExecutionRole`, and the script's cleanup deletes that role.

```bash
# In the repo venv (see the environment section above)
python weather_agent.py

# Skip the evaluation step (saves ~90 seconds)
python weather_agent.py --skip-evals

# Skip guardrail creation
python weather_agent.py --skip-guardrail

# Keep the resources afterwards
python weather_agent.py --skip-cleanup
```

Or use the wrapper, which builds this folder's `venv`, checks Bedrock model access and runs the same script:

```bash
./run.sh            # full demo
./run.sh --fast     # skip evaluations
./run.sh --keep     # keep AWS resources
```

## Sample Prompts

- "What's the weather in Tokyo?"
- "What's the wind speed in Vancouver right now?"
- "What's the UV index in Miami today?"
- "When is sunrise and sunset in London?"

## Troubleshooting

### Issue: another sample fails after I ran cleanup
**Solution**: Every harness sample shares `HarnessExecutionRole`, and `./cleanup.sh` and the script's cleanup delete it.
Run those only when you are finished with the other samples; the samples recreate the role when they run.

### Issue: Traces, Run Eval or Optimize return nothing
**Solution**: Turn on CloudWatch Transaction Search in the same region, wait 10 to 15 minutes, then chat again. Only
chats after it is enabled are indexed.

### Issue: `./run.sh --cleanup` fails
**Solution**: `run.sh` passes `--cleanup-only` to `weather_agent.py`, which has no such option. After a `--keep` run,
delete the resources by hand using the IDs the script printed. `./cleanup.sh` only knows about the web app's
`resource_info.json`, not the script's resources.

### Issue: wrong Python or `ModuleNotFoundError`
**Solution**: For `start.sh` and `run.sh`, delete this folder's `venv` and rerun, or recreate it with
`python3.13 -m venv venv`. For `weather_agent.py`, activate the repo `.venv` and install with `python -m pip`.

## Clean Up

```bash
# Web app: delete all AWS resources (gateway, harness, guardrail, batch evaluations, IAM role):
./cleanup.sh

# To also remove the virtual environment and node_modules:
rm -rf venv frontend/node_modules
```

The Python script deletes what it created when it finishes. With `--skip-cleanup` (or `./run.sh --keep`) it leaves the
gateway, harness and guardrail in your account, so delete them yourself when done.
