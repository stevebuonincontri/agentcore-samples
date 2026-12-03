# Execution Limits

| Information         | Details                                                         |
|:--------------------|:----------------------------------------------------------------|
| Tutorial type       | Advanced Example                                                |
| Agent type          | General-purpose task agent                                      |
| Agentic Framework   | None (direct boto3)                                             |
| LLM model           | Anthropic Claude Haiku 4.5                                      |
| Tutorial components | AgentCore harness — maxIterations, timeoutSeconds, maxTokens    |
| Example complexity  | Beginner                                                        |

## Overview

Control how much work a harness agent can do per invocation using three limit parameters.
Each limit is demonstrated with before/after comparisons showing the difference.

![Execution limits architecture](architecture.png)

## Quick Start: two strategies

There are two ways to work with this folder. **For this tutorial, use Strategy 1.**

| | **Strategy 1: Python script** (recommended) | **Strategy 2: AgentCore CLI** |
|---|---|---|
| Command | `python execution_limits.py` | `agentcore create`, `deploy`, `invoke` |
| What it shows | All four demos: `maxIterations`, `timeoutSeconds`, `maxTokens` and all three together | A plain harness. **It cannot set these limits** (no per-invoke limit flags) |
| Needs | Python virtual environment, AWS credentials | Node 20, AgentCore CLI 0.30.0, AWS credentials |
| Cleanup | Automatic | Manual |

### Strategy 1: Python script

**Set up the Python virtual environment (one time, from the repo root).** Skip this if `~/agentcore-samples/.venv`
already exists; it does on this machine.

```bash
cd ~/agentcore-samples
uv venv --python 3.13                                  # creates .venv (uv is the repo's Python tool)
source .venv/bin/activate                              # start the environment
uv pip install -r 01-features/01-harness/requirements.txt   # installs boto3 and requests
```

Use `uv pip`, not `pip`: the `.venv` is created by `uv` and has no `pip` command.

**Each new terminal**, from this folder (`03-execution-limits`):

```bash
# 1. Load your AWS profile and region (edit that .env for your account)
set -a; source ../../../../00-getting-started/.env; set +a

# 2. Start the virtual environment (the .venv lives at the repo root, 4 folders up)
source ../../../../.venv/bin/activate

# 3. Check it works (prints the boto3 version and your account id)
python -c "import boto3; print(boto3.__version__, boto3.client('sts').get_caller_identity()['Account'])"

# 4. Run the demo
python execution_limits.py
```

Your prompt shows `(.venv)` once the environment is active. Type `deactivate` to leave it. The script prints
`Account: <id>` first, creates a harness and an IAM role, runs the demos below, and deletes both when it finishes.

### Strategy 2: AgentCore CLI

See the **AgentCore CLI** section below. It runs outside the Python virtual environment.

### Virtual environment vs. AgentCore CLI: what is different?

| | Python virtual environment (Strategy 1) | AgentCore CLI (Strategy 2) |
|---|---|---|
| Installed with | `uv` (`uv venv`, `uv pip install`) | `npm install -g @aws/agentcore@0.30.0` |
| Language / runtime | Python 3.13 | Node.js 20 or newer |
| Where it lives | `~/agentcore-samples/.venv` | A global npm install |
| Activate it | `source .venv/bin/activate` | Nothing to activate; use `nvm use 20` |
| Leave it | `deactivate` | n/a |
| Credentials | Same: `AWS_PROFILE` and region, from `00-getting-started/.env` | Same |
| Talks to AWS through | `boto3` API calls | CloudFormation (`agentcore deploy`) |
| Can they be on together? | **No.** The venv can contain a Python `agentcore` that shadows the npm one. Run `deactivate` before using the CLI. | |

## What are Execution Limits?

| Parameter | What it controls |
|:----------|:-----------------|
| `maxIterations` | Maximum think → act → observe loop cycles |
| `timeoutSeconds` | Wall-clock deadline for the entire invocation |
| `maxTokens` | Maximum tokens the model can generate **per iteration** |

Pass any combination to `invoke_harness`. `maxIterations` and `timeoutSeconds` stop
the agent as soon as they are hit. `maxTokens` is scoped to a single iteration, so it
bounds individual model calls rather than ending the invocation.
Useful for keeping latency predictable, controlling cost, or preventing runaway tasks.

## Sample Prompts

**Prompt with maxIterations=1**: "Create 3 files: hello.txt, world.txt, readme.md"
**Expected Behavior**: Agent creates at most 1 file (one tool call per iteration), then stops.

**Prompt with timeoutSeconds=5**: "Write a Python prime number script, run it, show output."
**Expected Behavior**: Complex task cut short by the deadline — agent may not finish.

**Prompt with maxTokens=256**: "Explain the history of Python in detail."
**Expected Behavior**: A complete answer, *not* a truncated one — the limit applies per
iteration, so the agent can continue across iterations. Compare the `outputTokens` in the
usage metadata between this run and the `maxTokens=2048` run.

**Prompt with all limits**: "List files, create summary.txt"
**Expected Behavior**: Agent completes within whichever limit is hit first.

## Key Concepts

**stopReason**: The stream includes a `messageStop` event with a `stopReason` field indicating why the agent stopped: `end_turn` (finished naturally), `max_tokens`, `stop_sequence`, or a limit-based stop.

**Usage metadata**: The stream includes a `metadata` event with token counts: `inputTokens` and `outputTokens`.

**No default limits**: If you omit all limit parameters, the agent runs until it naturally completes or hits a server-side maximum.

## Troubleshooting

### Issue: Agent completes even with maxIterations=1
**Solution**: Simple prompts may require 0 tool calls (pure text response), so `maxIterations=1` still allows a full response. Try a multi-step task like creating multiple files.

### Issue: timeoutSeconds=5 doesn't produce a truncated response
**Solution**: The agent may respond quickly for simple tasks. Use a complex multi-step task (write + build + run + verify) to reliably trigger the timeout.

### Issue: a low maxTokens doesn't truncate the response
**Solution**: Expected — on `InvokeHarness`, `maxTokens` caps generation *per iteration*,
not for the whole invocation, so the agent can keep producing output across iterations
and still finish with `stopReason: end_turn`. To bound the total work of an invocation,
use `maxIterations` or `timeoutSeconds`.

## AgentCore CLI

**Strategy 2.** This route does **not** run `execution_limits.py` and cannot demonstrate the limits (see below).
Run it in a terminal where the Python venv is **not** active (`deactivate`), on Node 20 (`nvm use 20`):

```bash
npm install -g @aws/agentcore@0.30.0
node -e 'process.exit(+process.versions.node.split(".")[0] >= 20 ? 0 : 1)' \
  || { echo "ERROR: Node.js 20+ required by the AgentCore CLI (found $(node -v))"; exit 1; }
agentcore --version | grep -q '^0\.' \
  || { echo "ERROR: these samples need AgentCore CLI v0. Run: npm install -g @aws/agentcore@0.30.0"; exit 1; }
agentcore create --name mylimitedagent --model-provider bedrock
agentcore deploy
```

The CLI does not expose per-invocation `maxIterations`/`timeoutSeconds`/`maxTokens` flags directly — use the boto3 SDK (this tutorial) to experiment with those limits. The CLI is best for create/deploy/invoke workflows.

To invoke the deployed harness, use its harness name, which `agentcore create` sets to `MyHarness` by default (not
the project name `mylimitedagent`):

```bash
agentcore invoke --harness MyHarness --session-id "$(uuidgen)" "Create 3 files: hello.txt, world.txt, readme.md"
```

## Clean Up

**Python script:** `execution_limits.py` deletes the harness and IAM role for you when it finishes, even if a step
fails. The calls it makes are:

```python
control.delete_harness(harnessId=harness_id)
from utils.iam import delete_harness_role
delete_harness_role()
```

**AgentCore CLI project:** run these from inside the project folder (CLI 0.30.0, Node 20, no Python venv active):

```bash
agentcore remove harness --name MyHarness   # use your harness name; add -y to skip the prompt
agentcore deploy                            # applies the deletion in AWS
agentcore status                            # confirm it is gone
```

`agentcore remove` only edits the local config. The harness is deleted from AWS when `agentcore deploy` runs.

## Running the Python Scripts

Open a new terminal and run these commands in order. They work from any starting folder.

```bash
# 1. Make sure no AgentCore CLI session or old venv is active
deactivate 2>/dev/null

# 2. Go to the repo's getting-started folder and load your AWS profile and region
cd ~/agentcore-samples/00-getting-started
set -a; source .env; set +a            # sets AWS_PROFILE and AWS_DEFAULT_REGION

# 3. Go to this example's folder
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/03-execution-limits

# 4. Activate the Python virtual environment
source ~/agentcore-samples/.venv/bin/activate

# 5. Check it works (prints the boto3 version and your AWS account id)
python -c "import boto3; print(boto3.__version__, boto3.client('sts').get_caller_identity()['Account'])"

# 6. Run the script
python execution_limits.py
```

What you should see:
- Your prompt starts with `(.venv)` after step 4.
- Step 5 prints a boto3 version (1.43.32 or newer) and your account id.
- Step 6 prints `Account: <id>`, then runs four demos in order: `maxIterations`, `timeoutSeconds`, `maxTokens`, and
  all three limits together. Then it deletes the harness and IAM role it created.

When you are done, type `deactivate` to leave the virtual environment.

**If something fails:**

| Message | Fix |
|:--|:--|
| `No module named 'boto3'` | Install the requirements once: `uv pip install -r ~/agentcore-samples/01-features/01-harness/requirements.txt` |
| `command not found: python` | The venv is not active. Repeat step 4. |
| `.env: No such file` | Create it: `cp ~/agentcore-samples/00-getting-started/.env.example ~/agentcore-samples/00-getting-started/.env` |
| `InvalidClientTokenId` or credentials error | The AWS profile is not loaded. Repeat step 2, then check `echo $AWS_PROFILE`. |
| `AccessDeniedException` for a Claude model | Enable Claude Haiku 4.5 in Amazon Bedrock model access for your region. |
