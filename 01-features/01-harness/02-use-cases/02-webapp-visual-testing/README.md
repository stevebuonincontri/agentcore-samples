# Automated Visual QA with harness

| Information         | Details                                                               |
|:--------------------|:----------------------------------------------------------------------|
| Tutorial type       | Use Case                                                              |
| Agent type          | QA / visual testing agent                                             |
| Agentic Framework   | None (direct boto3)                                                   |
| LLM model           | Anthropic Claude Haiku 4.5                                            |
| Tutorial components | harness — Node.js container, ExecuteCommand, Puppeteer, screenshots   |
| Example complexity  | Advanced                                                              |

## Architecture at a glance

![Architecture: the four parts of webapp_visual_testing.py, the harness microVM with a Node.js container, npx serve, Chromium and Puppeteer, and the screenshots pulled back to your machine](architecture.png)

The picture above is the original overview. The next two diagrams show the same demo in a simpler way.

**Where everything runs.** Your computer only sends commands and saves the screenshots. The agent, the web server,
Chromium and Puppeteer all run inside one microVM in AWS, in a `node:20-slim` container:

![Architecture: webapp_visual_testing.py on your computer; the AgentCore control plane, Amazon Bedrock and one microVM with the agent, npx serve, Chromium, Puppeteer and the screenshots in AWS](images/architecture.svg)

**Who does each step.** Some steps are exact shell commands your script runs (`ExecuteCommand`, no model involved). Two
steps are done by the agent (`invoke_harness`). This is the part that is easy to mix up:

![Flow: ExecuteCommand steps run by your script on the left, invoke_harness steps done by the agent on the right, with one session ID covering parts 2 to 4](images/flow.svg)

- **The agent** is the harness's managed agent loop. It runs inside the session's microVM, not on your computer. It
  writes the TodoMVC app (Part 2) and writes and runs the Puppeteer test (Part 3).
- **The container** (`node:20-slim`) is the environment it runs in: Node, a shell and `/tmp`. The harness starts with its
  default image, then the script swaps in this one with `update_harness` so Node and `npx` exist.
- **Your script** does the setup the agent should not have to guess: installing Chromium, starting the server,
  installing Puppeteer and downloading the PNGs.

### What do `npx serve`, Chromium and Puppeteer each do?

All three run in the same microVM, which is why Puppeteer can reach the app at `localhost:3000`.

| Tool | Role | Set up in |
|---|---|---|
| `npx serve -l 3000` | Hosts the TodoMVC files on `localhost:3000`. **This is what starts the web app.** | Step 4 (run with `npx`) |
| Chromium | A headless browser. It loads the page, renders it, performs the clicks and typing, and produces the PNG. It does **not** host the app. | Step 2 (`apt-get`) |
| `puppeteer-core` | A Node library that drives Chromium and asks it for each screenshot (`page.screenshot`). It ships no browser, which is why Chromium is installed separately. | Step 5 (`npm install`) |

**Who takes the screenshot?** Puppeteer asks and Chromium renders and captures. The agent only writes and runs
`/tmp/test.mjs`, the Puppeteer script. Your computer takes no screenshots: in Part 4 it only downloads the PNGs from the
VM (`base64`, decode, save).

## How many harnesses and sessions does the demo use?

**One harness and one session.**

| What | Count | Details |
|---|---|---|
| Harness | 1 | `create_harness` in Part 1 (named `WebAppTester_<8 hex>`), then `update_harness` on that same harness to attach the container. No second harness is created. |
| Session | 1 | One session ID is created at the start of Part 2 and reused for **every** call in Parts 2, 3 and 4. Part 1 uses no session. |

The session ID is shared on purpose. A new session ID is a new, empty microVM, so Chromium, the app in
`/tmp/todomvc`, `/tmp/test.mjs` and the screenshots would not be there. Because Parts 2, 3 and 4 all use the same ID,
the server started in Part 2 is still running in Part 3, and the screenshots written in Part 3 can be read in Part 4.

## Overview

Use the harness microVM as a complete CI/CD test environment. The agent builds a TodoMVC
web app, serves it on `localhost:3000`, writes Puppeteer test scripts in natural language,
runs headless browser tests, and the screenshots are pulled back to your local machine.

## Use Cases

The harness microVM is a full Linux environment with its own filesystem and network stack —
making it a natural fit for automated visual QA:

- **CI/CD pipelines** — After every commit, an agent spins up the app, runs visual tests, and flags UI regressions before code review.
- **Cross-version comparison** — Build two versions of the app side by side, screenshot both, and diff them.
- **Exploratory QA** — Give the agent a URL and say *"find anything that looks broken"* — it navigates, interacts, and reports.
- **Onboarding docs** — Agent walks through the app and generates an annotated screenshot walkthrough automatically.

## Steps the demo runs

Nothing here needs your input once the script starts. I have not timed this sample end to end; expect several minutes,
mostly waiting for the harness to reach `READY` twice, the Chromium install and the Puppeteer install.

| Step | Part | Who | What happens | You should see |
|---|---|---|---|---|
| 1 | 1 | Script (control plane) | `create_harness`, wait for `READY`, then `update_harness` to attach `public.ecr.aws/docker/library/node:20-slim`, wait for `READY` again | `Harness ready with Node.js container` |
| 2 | 2 | Script (`ExecuteCommand`) | Create the one session ID, then `apt-get install git curl chromium` | `done` |
| 3 | 2 | **Agent** (`invoke_harness`) | Writes a single-file TodoMVC app to `/tmp/todomvc/index.html` | Streamed text, then the file listing |
| 4 | 2 | Script (`ExecuteCommand`) | Starts `npx serve -l 3000` in the background, checks it with `curl` | `Server status code: 200` |
| 5 | 2 | Script (`ExecuteCommand`) | `npm install puppeteer-core` (about a minute) | `Environment ready` |
| 6 | 3 | **Agent** (`invoke_harness`) | Writes `/tmp/test.mjs`, runs it: opens the app, adds three todos, completes one, takes three screenshots | `[Tool: ...]` lines, then `ls` of the PNGs |
| 7 | 4 | Script (`ExecuteCommand`) | `base64` each `/tmp/screenshot_N.png` on the VM, decodes it locally | `Screenshot 1: ... bytes -> /tmp/screenshot_1.png` (and 2, 3) |
| 8 | — | Script | Deletes the harness and the IAM role (skipped with `--skip-cleanup`) | `Deleted harness: ...` and `Done.` |

The screenshots are written to `/tmp` **on your computer**: `/tmp/screenshot_1.png` (empty app),
`/tmp/screenshot_2.png` (three todos), `/tmp/screenshot_3.png` (one completed).

```
webapp_visual_testing.py
│
├── Part 1: Create harness with node:20-slim container
│              └─ update_harness(containerConfiguration)
│
├── Part 2: ExecuteCommand to prepare the VM          (session starts here)
│              ├─ apt-get install chromium
│              ├─ invoke_harness → agent generates index.html (TodoMVC)
│              ├─ npx serve -l 3000 (background)
│              └─ npm install puppeteer-core
│
├── Part 3: invoke_harness → agent writes /tmp/test.mjs     (same session)
│              └─ Puppeteer: launch chromium, screenshots, todos, checkboxes
│
└── Part 4: ExecuteCommand → base64 screenshots → decode → save locally   (same session)
               └─ /tmp/screenshot_1.png, _2.png, _3.png
```

## Set up your environment (Python venv, profile, region, account)

The Python script needs the repo's Python virtual environment. The AgentCore CLI route does **not**; see
[the comparison](#python-script-vs-agentcore-cli). Do these steps in **every new terminal**.

**1. Go to this folder and start the virtual environment.** The venv lives at the repo root (`.venv`, Python 3.13),
four folders up from here:

```bash
cd ~/agentcore-samples/01-features/01-harness/02-use-cases/02-webapp-visual-testing
source ../../../../.venv/bin/activate
python --version                                         # Python 3.13.x
python -c "import boto3; print(boto3.__version__)"       # boto3 must import without error
```

Your prompt should now start with `(.venv)`. Leave the venv later with `deactivate`.

If `.venv` does not exist, create it from the repo root and install the requirements. Use `python -m pip`, not bare
`pip`, so the packages go into the same Python that runs the script:

```bash
cd ~/agentcore-samples
python3.13 -m venv .venv && source .venv/bin/activate
python -m pip install -r 01-features/01-harness/requirements.txt
cd 01-features/01-harness/02-use-cases/02-webapp-visual-testing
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
`aws sso login --profile "$AWS_PROFILE"` if you use SSO).

## Python script vs. AgentCore CLI

This README has two ways to get a Node.js harness. They are **not** equivalent: the Python script is the whole guided
demo; the CLI route gives you the harness as a deployable project and nothing else.

| | Python script (`webapp_visual_testing.py`) | AgentCore CLI (`agentcore create/deploy/invoke`) |
|---|---|---|
| Runs from | Python venv (boto3) | npm CLI: Node 20+, v0.30.0, **no venv active** |
| Creates the harness and IAM role | Yes: `create_harness`, then `update_harness` for the container | Yes: `agentcore deploy` (CDK / CloudFormation project) |
| Attaches `node:20-slim` | Automatically | You pick **Custom Environment** in the wizard and type the container URI |
| Installs Chromium and Puppeteer | Yes, scripted with `ExecuteCommand` | No. You do it yourself (ask the agent, or `agentcore invoke --exec "<command>"`; `--exec` was not tried here) |
| Starts the web server on port 3000 | Yes, scripted | No, you or the agent start it |
| Agent writes the TodoMVC app and the Puppeteer test | Yes, built-in prompts (Parts 2 and 3) | Only if you type those prompts with `agentcore invoke` |
| Session ID | One, created by the script and reused for Parts 2-4 | You pass `--session-id` and reuse it yourself, or every call is a new, empty VM |
| Screenshots saved to your computer | Yes, to `/tmp/screenshot_N.png` | No automatic download. You would run `base64` on the VM with `--exec` and decode it locally (not tried) |
| Cleanup | Automatic, unless `--skip-cleanup` | Manual: `agentcore remove harness`, then `agentcore deploy` |
| Best for | Seeing the whole visual-QA flow end to end | Keeping a Node.js harness as a project and talking to it |

**Takeaway:** use the **Python script** to run the demo. Use the **CLI** only if you want a Node.js harness you can
keep and prompt yourself; you give up the scripted setup and the screenshot download.

## Running the Python Script

This is the recommended route. First do [Set up your environment](#set-up-your-environment-python-venv-profile-region-account),
then:

```bash
# 1. In the venv, in this folder (see the setup section above)
python -m pip install -r ../../requirements.txt

# 2. Run the demo. It cleans up after itself.
python webapp_visual_testing.py

# Or keep the harness running for manual inspection via ExecuteCommand
python webapp_visual_testing.py --skip-cleanup
```

Screenshots are saved to `/tmp/screenshot_1.png`, `/tmp/screenshot_2.png`, `/tmp/screenshot_3.png`. Open them with:

```bash
open /tmp/screenshot_1.png /tmp/screenshot_2.png /tmp/screenshot_3.png   # macOS
```

With `--skip-cleanup` the script prints the harness ID and leaves the harness and IAM role in your account. See
[Clean Up](#clean-up).

## AgentCore CLI

Create a harness with a Node.js container via the CLI. This route does **not** run `webapp_visual_testing.py`, so you
get none of its scripted steps, and you clean up yourself. Run it in a terminal where **no Python venv is active**:

```bash
deactivate 2>/dev/null                 # leave the Python venv, if one is active
nvm use 20                             # the CLI needs Node.js 20 or newer
set -a; source ~/agentcore-samples/00-getting-started/.env; set +a
npm install -g @aws/agentcore@0.30.0
node -e 'process.exit(+process.versions.node.split(".")[0] >= 20 ? 0 : 1)' \
  || { echo "ERROR: Node.js 20+ required by the AgentCore CLI (found $(node -v))"; exit 1; }
agentcore --version | grep -q '^0\.' \
  || { echo "ERROR: these samples need AgentCore CLI v0. Run: npm install -g @aws/agentcore@0.30.0"; exit 1; }
agentcore create --name myqaagent --model-provider bedrock
```

In the interactive wizard, choose a **Custom Environment** and specify `public.ecr.aws/docker/library/node:20-slim` as the
container URI. After setup:

```bash
agentcore deploy
agentcore invoke --harness myqaagent \
  --session-id "$(uuidgen)" \
  "Create a self-contained TodoMVC HTML app and write Puppeteer tests for it."
```

Use the same `--session-id` on later calls to keep working in the same VM. A new one starts an empty VM. If you see
`Harness '...' not found. Available: ...`, use the name it lists. To run a shell command on the VM yourself, the CLI has
`agentcore invoke --exec "<command>"`; that flag was not tried in this sample.

To remove it:

```bash
agentcore remove harness
agentcore deploy
```

## Sample Prompts

**Prompt (TodoMVC generation)**: "Create a self-contained TodoMVC HTML with inline CSS/JS."
**Expected Behavior**: Agent writes a complete todo app to `/tmp/todomvc/index.html`.

**Prompt (Puppeteer test)**: "Write and run a Puppeteer test that adds 3 todos, marks one complete, and takes screenshots at each step."
**Expected Behavior**: Agent writes `/tmp/test.mjs`, runs it, produces `screenshot_1.png`, `_2.png`, `_3.png`.

**Prompt (exploratory QA)**: "Navigate the todo app and identify any UX issues. Save a report."
**Expected Behavior**: Agent browses the app, interacts with features, writes a markdown QA report.

**Prompt (regression test)**: "Compare the current app with the expected layout. Flag any differences."
**Expected Behavior**: Agent takes reference and current screenshots, describes visual differences.

## Key Concepts

**Puppeteer inside the VM**: Puppeteer runs inside the same VM as the web server, so `localhost` just works — no port forwarding or network isolation issues.

**Agent-written tests**: Instead of writing test scripts yourself, you describe the test steps in natural language. The agent generates the Puppeteer script, runs it, and handles errors.

**Screenshot transfer**: Screenshots are binary files on the agent's VM. Use `base64` + `invoke_agent_runtime_command` to transfer them to your local machine.

**One session, one VM**: every call that should see the same files must use the same session ID (see
[How many harnesses and sessions](#how-many-harnesses-and-sessions-does-the-demo-use)).

**Production pipeline pattern**:
```
git clone → npm install → npm start      (via ExecuteCommand)
npm install puppeteer-core               (via ExecuteCommand)
invoke_harness → "Test the app at localhost:3000"  (agent writes + runs tests)
Pull screenshots → upload to S3 or attach to PR
```

## Troubleshooting

### Issue: Chromium not found at `/usr/bin/chromium`
**Solution**: The install command uses `apt-get install chromium`. On some Node.js base images, the path may differ. Run `which chromium || which chromium-browser` via ExecuteCommand to find it, then update the Puppeteer launch path.

### Issue: Screenshots are all blank or black
**Solution**: Chromium in headless mode may need `--no-sandbox --disable-setuid-sandbox` flags. Ensure the Puppeteer launch options include these. The test prompt explicitly requests them.

### Issue: Server not responding on port 3000
**Solution**: Check `/tmp/server.log` for errors via `run_command(harness_arn, session_id, "cat /tmp/server.log")`. The `npx serve` command requires network access to download on first run.

### Issue: `ModuleNotFoundError` or the wrong Python version
**Solution**: Run the script from the venv and install with `python -m pip install -r ../../requirements.txt`, not bare
`pip`. Check with `which python` that it points into `.venv`.

## Clean Up

**Python script:** a normal run deletes the harness and then the shared `HarnessExecutionRole` for you, even if a part
fails. Run with `--skip-cleanup` and nothing is deleted: the script only prints the harness ID. Delete it yourself
when you are done:

```python
from utils.client import get_agentcore_control_client
from utils.iam import delete_harness_role   # run from 01-features/01-harness

control = get_agentcore_control_client()
control.delete_harness(harnessId="<the harness ID the script printed>")
delete_harness_role()
```

The role is shared by every harness sample in this folder, so only delete it when you are finished with all of them.

**AgentCore CLI:** `agentcore remove harness`, then `agentcore deploy` (add `--name <harness name> --yes` to skip the prompt).
