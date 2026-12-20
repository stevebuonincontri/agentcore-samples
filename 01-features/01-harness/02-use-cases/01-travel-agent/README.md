# Travel Guide Agent

| Information         | Details                                                                    |
|:--------------------|:---------------------------------------------------------------------------|
| Tutorial type       | Use Case                                                                   |
| Agent type          | Travel guide / multi-tool assistant                                        |
| Agentic Framework   | None (direct boto3)                                                        |
| LLM model           | Anthropic Claude Haiku 4.5                                                 |
| Tutorial components | harness, memory, Browser tool, MCP (Exa), Code Interpreter, local chat UI  |
| Example complexity  | Advanced                                                                   |

## Architecture at a glance

### Where the Strands agent lives, and what the container is for

![Inside one session: the Strands agent loop, its file and shell tools and the container environment all run in one microVM; the model, Browser, Exa, Code Interpreter and Memory are separate services the loop calls](images/inside-the-microvm.svg)

- **The agent runs in AWS, inside the session's microVM.** The microVM runs on AgentCore Runtime. The agent is the
  harness's managed [Strands Agents](https://strandsagents.com/) loop: you never write, package or deploy it. Its spans
  appear in traces as `invoke_agent Strands Agents`.
- **The container image is the environment that loop runs in** (OS, Python, shell, `/tmp`). This demo uses the default
  Amazon Linux 2023 image. A custom container swaps the image only (see
  [Custom Containers](../../01-advanced-examples/01-custom-containers/README.md)).
- **Not the same as AgentCore Runtime.** With Runtime you write the agent, package it in your own container and that
  container serves the `/invocations` endpoint. With a harness, AgentCore supplies the agent and the endpoint.
  See [AgentCore harness vs. Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html).
- **Browser, Exa, Code Interpreter, Memory and the model are separate services** that the loop calls.

> Sources: the [getting-started architecture](../../00-getting-started/README.md) (agent loop, `file_operations` and
> shell tools inside the microVM) and the AWS docs above. The exact internal split between the loop process and the
> container image is not documented in detail; the diagram shows them as one environment.

![Architecture: the six parts of travel_agent.py around one harness microVM, with the browser, Exa MCP and code interpreter tools, memory, the local chat UI and CloudWatch traces](architecture.png)

The picture above is the original overview: each **Part** of the script on the left, the harness in the middle, the tools
it can use on the right. The diagram below shows the same demo with the pieces split between your computer and AWS, and
adds the chat UI:

![Architecture: travel_agent.py and the chat UI on your computer; one harness with a managed agent loop and Amazon Bedrock, the AgentCore Browser, Exa MCP and Code Interpreter tools, AgentCore Memory, the control plane and CloudWatch in AWS](images/architecture.svg)

1. **Create.** The script creates an IAM role and **one** harness through the AgentCore control plane (Part 1).
2. **Invoke.** The script sends prompts with `invoke_harness` and reads files back from the VM with `ExecuteCommand`
   (Parts 2, 3, 5 and 6). The harness runs the agent loop and calls Claude Haiku 4.5 on Amazon Bedrock.
3. **Tools.** Browser, Exa search and Code Interpreter are passed **on each invoke** (Parts 5 and 6); they are not part of
   the harness itself.
4. **Memory.** Part 4 creates an AgentCore Memory, waits for it to be `ACTIVE`, then calls `update_harness` to attach it.
5. **Chat UI.** `travel_chat/server.py` serves a small web page at `localhost:8000` that invokes a harness that already
   exists (see [Chat UI](#chat-ui)).
6. **Traces.** Every invoke writes spans to CloudWatch and X-Ray automatically.

## How many harnesses and sessions does the demo use?

**One harness and four sessions.** The script creates a single harness in Part 1. Part 4 updates that same harness to
attach memory; it does not create another. What changes between tasks is the **session ID**, and every new session ID
starts a **new microVM** with its own empty `/tmp`.

![One harness with four session cards: session 1 (Parts 2 and 3), session 2 (Part 4, memory), session 3 (Part 5, browser) and session 4 (Part 6, Exa then code interpreter). Each card shows which calls share the same session ID. A footer explains the chat UI uses one more session](images/sessions.svg)

| Session (variable in `travel_agent.py`) | Part | Calls that use **the same ID** | Why it matters |
|---|---|---|---|
| 1 `session_id` | 2, 3 | the HTML invoke, then fetching `/tmp/travel.html` | the file only exists in that session's VM, so it must be fetched with the same ID |
| 2 `memory_session_id` | 4 | memory turn 1 and turn 2 | turn 2 follows turn 1 in the same conversation, with memory attached to the harness |
| 3 `browser_session` | 5 | the browser invoke, then fetching `/tmp/weather.html` | same reason as session 1 |
| 4 `research_session` | 6 | Exa search, then code interpreter, then fetching the chart and report | the second call reads `/tmp/tourism_data.json` written by the first |

If the second call in session 4 used a **different** session ID, it would land on a fresh VM, the JSON file would not be
there, and the chart step would fail. The chat UI is separate: see [Chat UI](#chat-ui).

## Overview

A complete travel guide agent that showcases all core harness features working together:
HTML generation, AgentCore memory for multi-turn conversations, the browser tool for live
web data, and combining Exa search with Code Interpreter for data visualization.

## What the script does, part by part

```
travel_agent.py
│
├── Part 1: create_harness (control plane)                       -> the ONE harness
│
├── Part 2: invoke_harness → HTML travel guide                   -> session 1
│              └─ file_operations + shell tools (built-in)
│
├── Part 3: fetch HTML from microVM → save to local file         -> session 1 (same ID)
│
├── Part 4: create_memory → update_harness (attach memory)       -> session 2
│              └─ multi-turn: agent remembers user name + preferences
│
├── Part 5: invoke_harness (browser tool)                        -> session 3
│              └─ agentcore_browser → live Amsterdam weather
│
└── Part 6: invoke_harness (MCP search) → invoke_harness (code_interpreter)   -> session 4
               ├─ remote_mcp (Exa) → tourism JSON data
               └─ agentcore_code_interpreter → matplotlib chart
```

## Set up your environment (Python venv, profile, region, account)

The Python script (`travel_agent.py`) and the chat server need the repo's Python virtual environment. The AgentCore CLI
route does **not**; see [the comparison](#python-script-vs-agentcore-cli). Do these steps in **every new terminal**.

**1. Go to this folder and start the virtual environment.** The venv lives at the repo root (`.venv`, Python 3.13),
four folders up from here:

```bash
cd ~/agentcore-samples/01-features/01-harness/02-use-cases/01-travel-agent
source ../../../../.venv/bin/activate
python --version                                         # Python 3.13.x
python -c "import boto3; print(boto3.__version__)"       # boto3 must import without error
```

Your prompt should now start with `(agentcore-samples)` or `(.venv)`. Leave the venv later with `deactivate`.

If `.venv` does not exist, create it from the repo root and install the requirements:

```bash
cd ~/agentcore-samples
python3 -m venv .venv && source .venv/bin/activate
pip install -r 01-features/01-harness/requirements.txt
cd 01-features/01-harness/02-use-cases/01-travel-agent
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
export AWS_REGION=us-west-2
export AWS_DEFAULT_REGION=us-west-2
```

**3. Show what is set, and your account.** This also confirms your credentials work:

```bash
echo "Profile: $AWS_PROFILE"
echo "Region:  $AWS_DEFAULT_REGION"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
echo "Account: $AWS_ACCOUNT_ID"
```

You should see your profile name, a region where AgentCore Harness is available (for example `us-west-2`) and a
12-digit account id. If the account line prints an error, your credentials or SSO session are not valid (run
`aws sso login --profile "$AWS_PROFILE"` if you use SSO). Set **both** region variables: the script accepts either, but
the chat server reads only `AWS_DEFAULT_REGION`.

## Python script vs. AgentCore CLI

This README has two ways to get a travel agent harness. They are **not** equivalent: the Python script is the full
guided demo; the CLI route gives you the harness as a deployable project and nothing else.

| | Python script (`travel_agent.py`) | AgentCore CLI (`agentcore create/deploy/invoke`) |
|---|---|---|
| Runs from | Python venv (boto3) | npm CLI: Node 20+, v0.30.0, **no venv active** |
| Creates a harness | Yes, `create_harness` (one, named `TravelGuideAgent_xxxxxxxx`) | Yes, `agentcore deploy` (CDK / CloudFormation project) |
| Prompts | Built in, one per Part | You type your own with `agentcore invoke` |
| Session IDs | The script makes a new one per task (4 in total) | You pass `--session-id` yourself; reuse it to continue a conversation |
| Memory | `create_memory` plus `update_harness`, waits 3-5 min, runs a 2-turn recall test | Configured on the harness (`agentcore add harness --memory-mode managed`, or `--memory-name` for an existing one); no built-in recall test |
| Browser, Exa search, Code Interpreter | Yes, passed per invoke in Parts 5 and 6 | No `invoke` flag for per-call tools (`agentcore invoke --help` lists none); whether `harness.json` can declare them was not tested |
| Saves the HTML, weather page and chart to your computer | Yes, to `/tmp` on your machine | No; use `agentcore invoke --exec "<command>"` to run a command on the VM (not tried here) |
| Chat UI | Works if you keep the harness (`--skip-cleanup`) | Works with the harness you deployed |
| Cleanup | Automatic, unless `--skip-cleanup` | Manual: `agentcore remove harness`, then `agentcore deploy` |
| Leaves anything behind | No, unless `--skip-cleanup` | Yes, the deployed harness stays until you remove it |

**Takeaway:** use the **Python script** to see everything this sample demonstrates (memory, browser, Exa, code
interpreter, saved files). Use the **CLI** when you want to keep a plain travel-guide harness as a project and talk to it
with `agentcore invoke`; you give up the multi-tool Parts.

For the CLI route, first leave the venv and use Node 20 (the Python `agentcore` in the venv shadows the npm one):

```bash
deactivate 2>/dev/null
nvm use 20
set -a; source ~/agentcore-samples/00-getting-started/.env; set +a
agentcore --version          # should print 0.30.0
```

## Sample Prompts

**Prompt (Part 2)**: "Recommend three fun things to do in NYC on a rainy day. Save as self-contained HTML with swipeable cards."
**Expected Behavior**: Agent creates `/tmp/travel.html` with dark theme, three activity cards, CSS/JS inline.

**Prompt (memory Turn 1)**: "My name is John Doe and I love electronic music — deep house, nu-disco."
**Expected Behavior**: Agent acknowledges and stores the preferences in memory.

**Prompt (memory Turn 2)**: "What's my name and what music do I like? Recommend a venue in Amsterdam."
**Expected Behavior**: Agent recalls name and music preference from memory, suggests a specific venue.

**Prompt (Browser)**: "Check the weather forecast for Amsterdam this week and save as an HTML weather card."
**Expected Behavior**: Agent browses a weather site, creates `/tmp/weather.html` with day cards showing temperature and conditions.

## observability

Every harness invocation automatically generates traces in CloudWatch via AgentCore observability.
The traces show each step of the agent loop: model calls, tool invocations, and timing details.

**Setup**: Enable [Transaction Search](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Transaction-Search-getting-started.html)
in CloudWatch (one-time, per account) to view agent traces in X-Ray.

```python
import boto3
xray = boto3.client("xray", region_name="us-west-2")
rules = xray.get_indexing_rules()
sampling = rules["IndexingRules"][0]["Rule"]["Probabilistic"]["DesiredSamplingPercentage"]
print(f"Transaction Search sampling: {sampling}%")
```

Navigate to **CloudWatch → X-Ray → Traces** to see the full agent loop breakdown for each invocation.

## Key Concepts

**memory provisioning**: memory takes 3-5 minutes to become `ACTIVE`. The script polls with a 10-second interval. Use `--skip-memory` to bypass this during quick testing.

**Same session, different tools**: Parts 6 uses two consecutive `invoke_harness` calls with the same `session_id`. The VM state (files) persists between calls, so the chart generator can read the JSON file from the search step.

**HTML output handling**: Instead of rendering in a notebook iframe, the script saves HTML files to `/tmp/` on your local machine. Open with `open /tmp/travel_guide.html` (macOS) or `xdg-open` (Linux).

**Browser tool limitations**: The browser tool browses real websites. Results depend on network accessibility and site availability at invocation time.

## Troubleshooting

### Issue: memory creation fails with `ConflictException`
**Solution**: A memory named `TravelGuideMemory` already exists — usually left behind by an earlier run that did not finish cleaning up. The script only deletes memories it created itself, so it will not silently reuse and then delete one it does not own; it prints a warning and skips the memory demo. Delete the leftover memory (`aws bedrock-agentcore-control delete-memory --memory-id <id>`), or re-run with `--skip-memory`.

### Issue: Part 4 takes too long
**Solution**: memory provisioning takes 3-5 minutes. Use `--skip-memory` to skip the memory demo entirely.

### Issue: Browser tool returns no data
**Solution**: The `agentcore_browser` tool requires internet access from the microVM. If your AWS account uses restricted VPC configurations, outbound browsing may be blocked.

## AgentCore CLI

Create and deploy a travel agent harness via the CLI (see [the comparison above](#python-script-vs-agentcore-cli) for what
this route does and does not include):

```bash
npm install -g @aws/agentcore@0.30.0
node -e 'process.exit(+process.versions.node.split(".")[0] >= 20 ? 0 : 1)' \
  || { echo "ERROR: Node.js 20+ required by the AgentCore CLI (found $(node -v))"; exit 1; }
agentcore --version | grep -q '^0\.' \
  || { echo "ERROR: these samples need AgentCore CLI v0. Run: npm install -g @aws/agentcore@0.30.0"; exit 1; }
agentcore create --name travelguideagent --model-provider bedrock
agentcore deploy
```

Add memory to your harness project (`add memory` creates the memory resource; the harness must also be set to use it,
for example with `agentcore add harness --memory-name <name>` or `--memory-mode managed`):

```bash
agentcore add memory
agentcore deploy
```

Invoke with the CLI:

```bash
agentcore invoke --harness travelguideagent \
  --session-id "$(uuidgen)" \
  "Recommend three fun things to do in NYC on a rainy day."
```

Reuse the same `--session-id` to continue conversations with memory context. A new `--session-id` starts a new microVM,
exactly like a new session in the Python script.

## Running the Python Script

First [set up your environment](#set-up-your-environment-python-venv-profile-region-account) (venv active, profile and
region set), and stay in this folder. Install the requirements only if the venv was just created:

```bash
python -m pip install -r ../../requirements.txt
```

```bash
# Full demo (includes 3-5 min memory wait)
python travel_agent.py

# Skip memory provisioning (faster)
python travel_agent.py --skip-memory

# Keep resources after demo (needed if you want the chat UI afterwards)
python travel_agent.py --skip-cleanup
```

What to expect: the script prints `=== Part N ... ===` headings and the session IDs it uses, saves
`/tmp/travel_guide.html`, `/tmp/amsterdam_weather.html` and `/tmp/amsterdam_tourism.png` on your computer, and (unless
`--skip-cleanup`) deletes the harness, memory and IAM role at the end. Open a page with `open /tmp/travel_guide.html`.

## Chat UI

`travel_chat/server.py` is a small FastAPI server plus a web page. It talks to a harness that **already exists**, so:

1. **Keep a harness.** Either run the script with `--skip-cleanup` and copy the `Harness ARN:` it prints in Part 1, or use
   the harness you deployed with the CLI. (Without `--skip-cleanup` the script deletes the harness when it finishes and
   there is nothing to chat with.)
2. **Install the extra packages and set the ARN** (same terminal, venv active, region set as above):

   ```bash
   python -m pip install fastapi uvicorn sse-starlette
   export HARNESS_ARN="arn:aws:bedrock-agentcore:<region>:<account>:harness/<harness-id>"
   ```

3. **Start it and open the page:**

   ```bash
   python travel_chat/server.py
   # then open http://localhost:8000
   ```

How it uses sessions: when the page loads it asks the server for **one** new session ID, and every message you send uses
that ID, so a whole chat is a single session (one microVM). Reloading the page gives a new session. The chat sends plain
messages with no browser, Exa or code-interpreter tools; those are only attached by `travel_agent.py` Parts 5 and 6.
The server listens on all network interfaces (`0.0.0.0:8000`) and has no login, so run it only on a network you trust.

## Clean Up

The script cleans up after itself unless you passed `--skip-cleanup`. If you did (or want to remove things by hand):

```python
# harness
control.delete_harness(harnessId=harness_id)

# memory (if created)
control.delete_memory(memoryId=memory_id)

# IAM role
from utils.iam import delete_harness_role
delete_harness_role()
```

For a CLI-deployed harness: `agentcore remove harness --name travelguideagent --yes`, then `agentcore deploy`.
