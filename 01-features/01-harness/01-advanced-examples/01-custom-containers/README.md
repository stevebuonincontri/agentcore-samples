# Custom Containers

| Information         | Details                                                          |
|:--------------------|:-----------------------------------------------------------------|
| Tutorial type       | Advanced Example                                                 |
| Agent type          | Coding assistant                                                 |
| Agentic Framework   | None (direct boto3)                                              |
| LLM model           | Anthropic Claude Haiku 4.5                                       |
| Tutorial components | AgentCore harness — Custom Container, ExecuteCommand             |
| Example complexity  | Intermediate                                                     |

## Overview

Attach any custom container image to a harness so the agent runs in your own environment.
Demonstrates Node.js, Go, and Python container presets, plus cross-compilation on Go.

![Custom container architecture](architecture.png)

## Quick Start: what to do for a demo

**Recommended: run the Python script.** It builds the whole demo for you: IAM role, harness, container, a
prompt, a check of the VM, and cleanup. Use the CLI only if you want to see how a harness project is configured
with a container.

| Question | Answer |
|:--|:--|
| Which route for a demo? | **The Python script** (`custom_container.py`). |
| Do I need the Python virtual environment? | **Yes**, for the script: the repo's `.venv` has `boto3`. |
| Do I need the AgentCore CLI? | **No**, not for the script. If you do use the CLI, `deactivate` the venv first. |
| Do I need to build or push a container image? | **No.** It uses a public image from `public.ecr.aws` (Node.js by default). |
| Which AWS settings? | A profile with access, and a region (`AWS_PROFILE`, `AWS_DEFAULT_REGION`). |
| Cleanup? | Automatic, unless you pass `--skip-cleanup`. |

### Python script vs. AgentCore CLI

Both can give you a harness running a custom container, but they are not the same experience:

| | Python script (`custom_container.py`) | AgentCore CLI (`agentcore create/deploy/invoke`) |
|---|---|---|
| Creates a harness | Yes (`create_harness`) | Yes (`agentcore deploy`) |
| Attaches the container | Yes, with `update_harness` after the harness is `READY` | Yes, if you pick **Custom Environment** in the wizard and give a container URI |
| Prompt sent to the agent | Built in, one per language (Node, Go, Python) | You type your own with `agentcore invoke` |
| Verifies the VM directly (`ExecuteCommand`) | Yes, Step 4 | No |
| Follow-up demos | npm `chalk` install, or Go cross-compile | None |
| Switch language or image | One flag: `--language go` or `--container <uri>` | Edit the config and redeploy |
| Cleanup | Automatic | Manual: `agentcore remove harness`, then `agentcore deploy` |
| Leaves anything behind | No, unless `--skip-cleanup` | Yes: the deployed harness stays until you remove it |
| Runs from | Python venv | npm CLI (Node 20, v0.30.0, **no venv active**) |

**Takeaway:** the script is the guided demo and removes everything itself. The CLI route is the way you would keep
a container-based harness as a project, but it gives you no guided steps and needs manual cleanup.

### What the script does

The step numbers match the ones the script prints:

```
Step 0. IAM role          → creates one (or uses --role-arn)
Step 1. Create harness    → plain harness, wait for READY
Step 2. Attach container  → update_harness with the container image URI, wait for READY
Step 3. Invoke agent      → the agent writes and runs code in the container
Step 4. ExecuteCommand    → checks the VM directly (bypasses the agent)
Step 5. Follow-up         → npm chalk (Node) or Go cross-compile
Then    Cleanup           → delete harness and IAM role (unless --skip-cleanup)
```

## What is a Custom Container?

By default, harness runs on Amazon Linux 2023 with Python. Custom containers let you bring any Linux ARM64 image:

- Specific language runtimes (Node.js, Go, Rust, Java, Ruby)
- System libraries (Chromium, FFmpeg, ImageMagick)
- Pre-installed dependencies and source code
- A locked-down environment that matches production

## Architecture

```
[harness resource]
    │
    └── update_harness(environmentArtifact.containerConfiguration.containerUri)
                │
                ▼
        [Custom container image]
        e.g. public.ecr.aws/docker/library/node:slim
                │
                ▼
        [Firecracker microVM]
        - Whatever the image ships (e.g. node + npm, or the Go toolchain)
        - Agent can install packages and run servers
        - Same session ID = same VM state persists
```

> **Only what the image ships is available.** Minimal base images omit tools you
> may take for granted: `python:3.12-slim` has neither `curl` nor `wget`, and
> `golang:1.24` has no `file`. Prefer language built-ins (Node's `http`, Python's
> `urllib`) over shelling out, or install the tool first.

## Sample Prompts

**Prompt (node)**: "Write a Node.js HTTP server on port 3000 that returns JSON with the current time. Test it, then kill the server."
**Expected Behavior**: Agent creates `server.js`, starts it in background, makes an HTTP request, shows JSON output, kills server.

**Prompt (go)**: "Write a Go HTTP server, build it, run it, and curl it."
**Expected Behavior**: Agent initializes a Go module, writes `main.go`, runs `go build`, starts binary, curls it, shows response.

**Prompt (node/npm)**: "Install chalk and write a colorful banner script."
**Expected Behavior**: Agent runs `npm install chalk`, writes `colors.js`, executes it showing colored output.

**Prompt (python)**: "Write a Python HTTP server on port 3000 that returns JSON with the current time. Test it, then kill the server."
**Expected Behavior**: Agent creates `/tmp/server.py` using `http.server`, starts it in background, makes a request with `urllib` (the `python:3.12-slim` image has no `curl` or `wget`), shows JSON output, kills server.

**Prompt (go/cross-compile)**: "Cross-compile for linux/amd64 and show the file info."
**Expected Behavior**: Agent sets `GOOS=linux GOARCH=amd64`, runs `go build -o goserver_linux_amd64`, shows the size with `ls -lh` and the architecture with `readelf -h` (the `golang:1.24` image has no `file` binary).

## Key Concepts

**Container update timing**: After `update_harness`, wait for the harness to return to `READY` status before invoking (the update is async).

**Session isolation**: Each `runtimeSessionId` gets a fresh VM. After updating the container, use a new session ID to get a VM with the updated image.

**ARM64 requirement**: Container images must support `linux/arm64`. All `public.ecr.aws/docker/library/` official images include ARM64 variants.

## Troubleshooting

### Issue: Agent can't find `node` command
**Solution**: The container update may not be complete yet. Ensure `get_harness` returns `READY` before invoking. Also use a new session ID after the container update.

### Issue: `npm install` fails with network errors
**Solution**: Outbound internet access from the microVM depends on your account's network configuration. If using VPC, ensure appropriate routes exist.

### Issue: Go compilation fails with "module not found"
**Solution**: Ensure the agent initializes a Go module (`go mod init`) before writing source files. The script prompt explicitly asks for this.

## AgentCore CLI

Custom container configuration is supported via the AgentCore CLI. This route does **not** run
`custom_container.py`, so you get none of its guided steps, and you clean up yourself. Run it in a terminal where
the Python venv is **not** active (`deactivate`), on Node 20:

```bash
npm install -g @aws/agentcore@0.30.0
node -e 'process.exit(+process.versions.node.split(".")[0] >= 20 ? 0 : 1)' \
  || { echo "ERROR: Node.js 20+ required by the AgentCore CLI (found $(node -v))"; exit 1; }
agentcore --version | grep -q '^0\.' \
  || { echo "ERROR: these samples need AgentCore CLI v0. Run: npm install -g @aws/agentcore@0.30.0"; exit 1; }
agentcore create --name mycontaineragent --model-provider bedrock
```

The interactive wizard lets you choose **Custom Environment** and specify a container URI. After configuring:

```bash
agentcore deploy
agentcore invoke --harness MyHarness \
  --session-id "$(uuidgen)" \
  "Write a Node.js HTTP server and test it."
```

`--harness` takes the harness name, which `agentcore create` sets to `MyHarness` by default (not the project name
`mycontaineragent`). If you see `Harness '...' not found. Available: ...`, use the name it lists.

## Clean Up

**Python script:** `custom_container.py` deletes the harness and the IAM role for you when it finishes, even if a
step fails. The calls it makes are:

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

**Already in this folder?** You do not need to install the requirements again. They are installed once into the
repo's `.venv`. Each new terminal needs only these steps (run from this folder):

```bash
# 1. Load your AWS profile and region (edit that .env for your account)
set -a; source ../../../../00-getting-started/.env; set +a

# 2. Start the Python virtual environment (the .venv lives at the repo root, 4 folders up)
source ../../../../.venv/bin/activate

# 3. Check it works (prints the boto3 version and your account id)
python -c "import boto3; print(boto3.__version__, boto3.client('sts').get_caller_identity()['Account'])"

# 4. Run the demo (examples below)
python custom_container.py
```

Your prompt shows `(.venv)` once the venv is active. Type `deactivate` to leave it.

**Only if step 3 says `No module named 'boto3'`** (a brand-new or recreated venv), install the requirements once.
Use `uv pip`, not `pip`: the repo's `.venv` is created by `uv` and has no `pip` command.

```bash
uv pip install -r ../../requirements.txt
```

Options for step 4:

```bash
# Node.js preset (default)
python custom_container.py

# Go preset
python custom_container.py --language go

# Python preset
python custom_container.py --language python

# Any container image
python custom_container.py --container public.ecr.aws/docker/library/rust:slim

# Keep resources for inspection
python custom_container.py --skip-cleanup
```
