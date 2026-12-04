# MCP Integration

| Information         | Details                                                         |
|:--------------------|:----------------------------------------------------------------|
| Tutorial type       | Advanced Example                                                |
| Agent type          | Research and web search assistant                               |
| Agentic Framework   | None (direct boto3)                                             |
| LLM model           | Anthropic Claude Haiku 4.5                                      |
| Tutorial components | AgentCore harness — remote_mcp tools, authentication, error handling |
| Example complexity  | Intermediate                                                    |

## Overview

Connect harness agents to external MCP servers for web search, APIs, and custom tools.
Covers single MCP tool, multiple tools, authenticated servers, error handling, and a
full research assistant use case.

![MCP integration architecture: a client calls the harness running in an AgentCore microVM; the harness discovers tools from remote MCP servers (Exa, Brave or custom) with tools/list, alongside its built-in code interpreter, browser, file operations and shell tools](architecture.png)

## Quick Start: two strategies

There are two ways to work with this folder. **For this tutorial, use Strategy 1.**

| | **Strategy 1: Python script** (recommended) | **Strategy 2: AgentCore CLI** |
|---|---|---|
| Command | `python mcp_integration.py` | `agentcore create`, `deploy`, `invoke` |
| What it shows | All five parts: single MCP tool, multiple tools, authentication, error handling, research assistant with a saved report | A plain harness. You add the remote MCP server yourself in the wizard; none of the scripted demos run |
| Needs | Python virtual environment, AWS credentials | Node 20, AgentCore CLI 0.30.0, AWS credentials |
| Uses a harness? | **Yes, one it creates itself.** | **Yes, one the CLI creates for you.** |
| Harness name | `MCPIntegration_<8 random hex>` (new every run) | `MyHarness` (default, set by `agentcore create`) |
| How it is created | `create_harness` via `boto3`, with a name and an IAM role only | `agentcore create` writes `app/MyHarness/harness.json`; `agentcore deploy` creates it in AWS |
| Model | Claude Haiku 4.5 (`global.anthropic.claude-haiku-4-5-20251001-v1:0`), set on every `invoke_harness` call | Whatever `agentcore create` wrote to `harness.json` (default `global.anthropic.claude-sonnet-4-6` with `--model-provider bedrock`), not Haiku 4.5 |
| MCP tools | Passed per invocation in the `tools` list (`remote_mcp`: Exa, plus an optional authenticated server) | Stored in `harness.json`; `tools` starts empty and you add the MCP server in the wizard |
| IAM execution role | `HarnessExecutionRole`, created and deleted by the script | Created and managed by the CLI's CloudFormation stack |
| Lifetime | Created at the start, deleted at the end of the run | Stays in your AWS account until you remove it |
| Optional | `MCP_API_KEY` for Part 3 (skipped without it) | n/a |
| Cleanup | Automatic | Manual |

### Strategy 1: Python script

**Set up the Python virtual environment (one time, from the repo root).** Skip this if `~/agentcore-samples/.venv`
already exists.

```bash
cd ~/agentcore-samples
uv venv --python 3.13                                       # creates .venv (uv is the repo's Python tool)
source .venv/bin/activate                                   # start the environment
uv pip install -r 01-features/01-harness/requirements.txt   # installs boto3 and requests
```

Use `uv pip`, not `pip`: the `.venv` is created by `uv` and has no `pip` command.

**Each new terminal**, from this folder (`04-mcp-integration`):

```bash
# 1. Load your AWS profile and region (edit that .env for your account)
set -a; source ../../../../00-getting-started/.env; set +a

# 2. Start the virtual environment (the .venv lives at the repo root, 4 folders up)
source ../../../../.venv/bin/activate

# 3. Check it works (prints the boto3 version and your account id)
python -c "import boto3; print(boto3.__version__, boto3.client('sts').get_caller_identity()['Account'])"

# 4. (Optional) API key for the authenticated example in Part 3
export MCP_API_KEY="your-api-key"

# 5. Run the demo
python mcp_integration.py
```

Your prompt shows `(.venv)` once the environment is active. Type `deactivate` to leave it. The script prints
`Account: <id>` first, creates a harness and an IAM role, runs Parts 1 to 5, and deletes both when it finishes.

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
| Credentials | `AWS_PROFILE` and region, from `00-getting-started/.env` | Same |
| Talks to AWS through | `boto3` API calls | CloudFormation (`agentcore deploy`) |
| Can they be on together? | **No.** The venv can contain a Python `agentcore` that shadows the npm one. Run `deactivate` before using the CLI. | |

## What is MCP?

The Model Context Protocol (MCP) is an open standard for AI agents to securely connect
to external data sources and tools. With MCP in harness, your agent can:

- Search the web (Exa, Brave)
- Access databases and APIs
- Interact with custom tools via a standardized protocol

```python
tools=[{
    "type": "remote_mcp",
    "name": "exa",                  # tool name the agent sees
    "config": {
        "remoteMcp": {
            "url": "https://mcp.exa.ai/mcp"   # MCP server endpoint
        }
    }
}]
```

The agent automatically discovers available tools from the MCP server and uses them as needed.

## Sample Prompts

**Prompt**: "Search for the latest developments in quantum computing in 2024."
**Expected Behavior**: Agent calls Exa MCP tool, retrieves articles, summarizes key breakthroughs.

**Prompt**: "Research 'Generative AI trends in enterprise 2024' and save a JSON report."
**Expected Behavior**: Agent searches, structures data into JSON, writes `/tmp/ai_trends_report.json`.
The sample then reads that file back off the VM. Writing it is up to the model, so a run
that answers in prose instead reports the file as missing rather than claiming success.

**Prompt**: "Compare search results about 'AWS re:Invent 2024' from different sources."
**Expected Behavior**: Agent uses multiple MCP tools (if configured), compares results.

**Prompt (error handling)**: "Search using an invalid MCP URL."
**Expected Behavior**: The harness rejects the tool before the agent runs, and the failure
arrives as a raised `EventStreamError` wrapping `runtimeClientError` — not as an event in the
stream. The sample catches it, records it, and carries on to the next part.

## Key Concepts

**MCP tool discovery**: When the agent invokes an MCP tool, it first calls `tools/list` on the MCP server to discover available sub-tools. This happens automatically.

**Authentication**: Pass API keys via environment variables, never hardcode. For servers requiring headers, use the `headers` field in `remoteMcp` — a map of string to string sent when connecting to the MCP server:

```python
"config": {"remoteMcp": {
    "url": "https://your-server.example.com/mcp",
    "headers": {"Authorization": f"Bearer {api_key}"},   # or {"x-api-key": api_key}
}}
```

Which header name to use is the MCP server's choice, not AgentCore's — check your server's docs. Whatever you pick, redact the value before printing the config; secrets in sample output end up in scrollback, CI logs and screenshots.

**Multiple MCP tools**: Pass multiple tools in the same `invoke_harness` call. The agent decides which to use based on the task.

**timeoutSeconds**: Always set for MCP calls — web searches can take 10-30 seconds. Use `timeoutSeconds=300` for complex research tasks.

## Best Practices

**1. Always set timeouts** — MCP calls can take time, especially for web searches:
```python
timeoutSeconds=300  # 5 minutes for complex research tasks
```

**2. Handle authentication securely** — never hardcode API keys:
```python
# Use environment variables
api_key = os.getenv("MCP_API_KEY")

# Or AWS Secrets Manager
import boto3
secrets = boto3.client('secretsmanager')
api_key = secrets.get_secret_value(SecretId='mcp-api-key')['SecretString']
```

**3. Provide descriptive tool names** — the agent uses the name to reason about which tool to call:
```python
# Descriptive name
"name": "exa_web_search"
```

**4. Monitor and log MCP usage** — track which tools are used and their success rates:
```python
for event in response["stream"]:
    if "contentBlockStart" in event:
        tool_name = event["contentBlockStart"].get("start", {}).get("toolUse", {}).get("name")
        if tool_name:
            print(f"Tool used: {tool_name}")
```

**5. Test MCP servers independently** before integrating with harness. Streamable-HTTP MCP
servers require an `Accept` header covering both content types, and the body has to be a
complete JSON-RPC request — `jsonrpc` and `id` included, or the server answers `-32700 Parse
error`:
```bash
curl -X POST https://mcp.exa.ai/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```
The reply comes back as an SSE frame (`event: message` / `data: {...}`) listing the tools the
agent will discover.

**6. Combine MCP with other harness tools** — MCP tools work alongside built-in capabilities:
```python
tools=[
    {"type": "remote_mcp", "name": "exa", "config": {...}},
    {"type": "agentcore_code_interpreter", "name": "code_interpreter"},
    {"type": "agentcore_browser", "name": "browser"},
]
```

## Troubleshooting

### Issue: MCP tool call produces no results
**Solution**: The MCP server may be unavailable or require authentication. Check the server URL and any required API keys, then test the server directly with the `curl` command in Best Practice 5 above.

### Issue: The run stops with `EventStreamError` partway through
**Solution**: This is how the stream reports a failure. `internalServerException`, `validationException` and `runtimeClientError` are modelled as exceptions, so botocore raises them out of the event iterator instead of yielding them as events — a handler that only matches event keys will never see them. The message names the underlying code: `runtimeClientError` for a tool the harness could not load (a bad MCP URL), `internalServerException` for a server-side failure. Wrap the iteration, as `stream_invoke` does here, so one failed tool call does not end the whole script.

### Issue: Part 5 reports the report file was not retrieved
**Solution**: Not a failure of the sample. Whether `/tmp/ai_trends_report.json` gets written is the model's decision, and it sometimes answers in prose instead. Re-run, or make the instruction more explicit. The exit code and stderr from the `cat` are printed so you can tell "the agent skipped the file" from "the file is there but unreadable."

### Issue: Research task times out
**Solution**: Increase `timeoutSeconds` to 300-600 for complex research tasks involving multiple searches and file generation.

## AgentCore CLI

**Strategy 2.** This route does **not** run `mcp_integration.py`. Run it in a terminal where the Python venv is
**not** active (`deactivate`), on Node 20 (`nvm use 20`):

```bash
npm install -g @aws/agentcore@0.30.0
node -e 'process.exit(+process.versions.node.split(".")[0] >= 20 ? 0 : 1)' \
  || { echo "ERROR: Node.js 20+ required by the AgentCore CLI (found $(node -v))"; exit 1; }
agentcore --version | grep -q '^0\.' \
  || { echo "ERROR: these samples need AgentCore CLI v0. Run: npm install -g @aws/agentcore@0.30.0"; exit 1; }
agentcore create --name myresearchagent --model-provider bedrock
```

The interactive wizard lets you add remote MCP servers under **Advanced Settings → Tools**. After configuring, `cd`
into the project folder and deploy. Invoke the harness by its harness name, which `agentcore create` sets to
`MyHarness` by default (not the project name `myresearchagent`):

```bash
cd myresearchagent
agentcore deploy
agentcore invoke --harness MyHarness \
  --session-id "$(uuidgen)" \
  "Search for the latest developments in quantum computing in 2024."
```

## Clean Up

**Python script:** `mcp_integration.py` deletes the harness and IAM role for you when it finishes, even if a step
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
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/04-mcp-integration

# 4. Activate the Python virtual environment
source ~/agentcore-samples/.venv/bin/activate

# 5. Check it works (prints the boto3 version and your AWS account id)
python -c "import boto3; print(boto3.__version__, boto3.client('sts').get_caller_identity()['Account'])"

# 6. (Optional) Set an API key for the authenticated MCP example (Part 3)
export MCP_API_KEY="your-api-key"

# 7. Run the script
python mcp_integration.py
```

What you should see:
- Your prompt starts with `(.venv)` after step 4.
- Step 5 prints a boto3 version (1.43.32 or newer) and your account id.
- Step 7 prints `Account: <id>`, then runs Parts 1 to 5 in order. Without `MCP_API_KEY`, Part 3 prints a warning and
  is skipped. Then it deletes the harness and IAM role it created.

When you are done, type `deactivate` to leave the virtual environment.

**If something fails:**

| Message | Fix |
|:--|:--|
| `No module named 'boto3'` | Install the requirements once: `uv pip install -r ~/agentcore-samples/01-features/01-harness/requirements.txt` |
| `command not found: python` | The venv is not active. Repeat step 4. |
| `.env: No such file` | Create it: `cp ~/agentcore-samples/00-getting-started/.env.example ~/agentcore-samples/00-getting-started/.env` |
| `InvalidClientTokenId` or credentials error | The AWS profile is not loaded. Repeat step 2, then check `echo $AWS_PROFILE`. |
| `AccessDeniedException` for a Claude model | Enable Claude Haiku 4.5 in Amazon Bedrock model access for your region. |
| Part 5 says the report file was not retrieved | The model answered in prose instead of writing the file. Re-run (see Troubleshooting above). |
