# Getting started with the Agent Inspector

## Architecture at a glance

![Architecture: your terminal and the Agent Inspector on your computer, the AgentCore harness, Bedrock, memory, CloudWatch and the AWS Console in AWS](images/architecture.svg)

1. **Deploy.** You run `agentcore deploy` (or `./demo.sh`). CDK / CloudFormation creates the IAM role and the harness in your AWS account.
2. **Invoke.** `agentcore invoke` sends a prompt to the harness, which runs the agent loop in an isolated microVM.
3. **Model and memory.** The harness calls Claude Sonnet 4.6 on Amazon Bedrock and uses AgentCore Memory.
4. **Spans.** The harness emits OpenTelemetry spans to the CloudWatch `aws/spans` log group by itself. You add no code.
5. **Agent Inspector.** `agentcore dev --skip-deploy` starts a local web UI on your computer. Its Traces pane reads the spans from CloudWatch.
6. **AWS Console.** The GenAI Observability page shows the same spans as Sessions, Traces and Spans.
7. **Chat.** The Inspector's chat panel invokes the deployed harness, so new conversations create new traces.

The Agent Inspector runs only on your computer. Everything it shows comes from AWS, and it shows nothing until the
harness has been deployed and invoked at least once.

![Agent Inspector showing the harness sessions, traces, and span tree](images/02-agent-inspector.gif)

| Information         | Details                                                          |
|:--------------------|:-----------------------------------------------------------------|
| Tutorial type       | Advanced example                                                 |
| Agent type          | General-purpose assistant                                        |
| Agentic framework   | None (AgentCore CLI)                                             |
| LLM model           | Anthropic Claude Sonnet 4.6                                      |
| Tutorial components | AgentCore harness, Agent Inspector (`agentcore dev`), AgentCore Observability, CloudWatch |
| Example complexity  | Beginner                                                         |
| Tooling             | `agentcore` CLI + `aws` CLI (no application code)                |

Deploy a harness from scratch with the AgentCore CLI, then open the **Agent Inspector** —
the local web UI launched by `agentcore dev` — to chat with the agent and watch its
**sessions, traces, and spans** appear live, with no instrumentation code.

## What you learn

- Scaffold and deploy a harness with the AgentCore CLI (`create --no-agent` → `add harness` → `deploy`)
- Why harness telemetry is **automatic** — no ADOT, no `OTEL_*` variables, no code
- Enable **CloudWatch Transaction Search** (the one account-level prerequisite for traces)
- Confirm OpenTelemetry spans landed in the `aws/spans` log group
- Open the **Agent Inspector** to view the session, the trace, and the span tree
- Read the same data two ways: the Agent Inspector and the CloudWatch GenAI Observability console

## Deploy first, then inspect

The order matters, and it is the whole point of this sample. The Agent Inspector reads the
harness's telemetry **from CloudWatch**, so there is nothing to inspect until the harness is
deployed and has handled at least one invocation. If you open the Inspector against a harness
that was never invoked, the Traces pane is empty — not broken, just empty.

So `demo.sh` deploys, invokes the agent a few times, confirms the spans landed in `aws/spans`,
and **only then** launches the Inspector — so the data is already there when the UI opens.

## How harness observability works

A harness runs on AgentCore Runtime in an isolated microVM. The managed agent loop is
instrumented **service-side** with the AWS Distro for OpenTelemetry (ADOT). That is the key
difference from a code-based agent:

| | Code-based agent (you write the loop) | Harness (managed loop) |
|---|---|---|
| Instrumentation | You add ADOT + set `OTEL_*` env vars | Automatic, service-side |
| First trace | After you wire it up | From the first invocation |
| Account prerequisite | CloudWatch Transaction Search | CloudWatch Transaction Search |

The telemetry forms a three-level hierarchy:

| Level | What it is | Keyed by |
|---|---|---|
| **Session** | a full conversation | `runtimeSessionId` |
| **Trace** | one invocation (request/response cycle) | `traceId` |
| **Span** | one unit of work in a trace (model call, tool call, memory op) | `spanId` |

Spans carry GenAI semantic-convention attributes such as `gen_ai.request.model`,
`gen_ai.usage.input_tokens`, and `gen_ai.usage.output_tokens`.

## Architecture

```
agentcore CLI
    │  create --no-agent → add harness → deploy
    ▼
[Control Plane]  the harness + IAM execution role are created
    │
    ▼
[Harness] READY ──invoke──▶ [Firecracker microVM]
                               ├── agent loop (Claude Sonnet 4.6 + tools + memory)
                               └── service-side ADOT instrumentation
                                          │  OpenTelemetry spans
                                          ▼
                          CloudWatch  ──  aws/spans  (Transaction Search)
                                          │
              ┌───────────────────────────┴───────────────────────────┐
              ▼                                                         ▼
   Agent Inspector (agentcore dev)                    GenAI Observability console
   local web UI: chat + Traces pane                   Sessions / Traces / Spans
```

Both views read the same CloudWatch spans. The Agent Inspector is the local one this sample
opens; the GenAI Observability console is the same data in the AWS console.

## Set up your environment (profile, region, account)

Do this in **every new terminal**, before `./demo.sh` or the manual walkthrough. Environment variables do not carry
over from one terminal to the next, and the AgentCore CLI and `aws` read them to decide which account and region to use.

**Option A: load them from the project's `.env` file** (recommended). It holds `AWS_PROFILE`, `AWS_REGION` and
`AWS_DEFAULT_REGION`, no secrets (credentials stay in `~/.aws/credentials`). The file is gitignored; if you don't have
it, copy `00-getting-started/.env.example` to `00-getting-started/.env` and fill it in.

```bash
deactivate 2>/dev/null       # leave the Python venv if active: its legacy `agentcore` would shadow the npm CLI
nvm use 20                   # the AgentCore CLI needs Node 20+
set -a; source ~/agentcore-samples/00-getting-started/.env; set +a
```

**Option B: set them by hand** (use your own profile name):

```bash
export AWS_PROFILE=<your-profile>
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION=us-east-1
```

**Then show what is set** and confirm the credentials work:

```bash
echo "Profile: $AWS_PROFILE"
echo "Region:  $AWS_REGION"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
echo "Account: $AWS_ACCOUNT_ID"
agentcore --version          # should print 0.30.0
```

You should see your profile name, a harness preview region (`us-east-1`, `us-west-2`, `ap-southeast-2` or
`eu-central-1`) and a 12-digit account id. If the account line prints an error, your credentials or SSO session are not
valid (run `aws sso login --profile "$AWS_PROFILE"` if you use SSO).

`demo.sh` reads `AWS_REGION` and defaults to `us-east-1` if it is not set. It finds your account id by itself, so
`AWS_ACCOUNT_ID` is only needed for the manual walkthrough below.

## Prerequisites

- **AgentCore CLI:** `npm install -g @aws/agentcore@0.30.0`
- **AWS CLI v2** with credentials for a harness preview region
  (`us-east-1`, `us-west-2`, `ap-southeast-2`, `eu-central-1`).
- Amazon Bedrock model access to Claude Sonnet 4.6 in that region.
- **CloudWatch Transaction Search enabled once per account.** `demo.sh` checks this and prints
  the enable commands if it is missing. See
  [AgentCore Observability — getting started](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-get-started.html).

## Run

First [set up your environment](#set-up-your-environment-profile-region-account), then run from this folder:

```bash
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/10-getting-started-with-agent-inspector

# default region us-east-1; override with AWS_REGION
./demo.sh

# offline self-test (no AWS calls) — validates account masking + files
./demo.sh --self-test
```

`demo.sh` runs these steps and prints each command before it runs:

1. Pre-flight checks (CLI, credentials, Transaction Search).
2. Scaffold an empty project and add a harness (Claude Sonnet 4.6, long-term memory on).
3. Deploy — CDK creates the IAM execution role and the harness is created.
4. Invoke the harness across one session (multiple turns).
5. Query `aws/spans` to confirm OpenTelemetry spans were emitted.
6. Launch the **Agent Inspector** (`agentcore dev --skip-deploy`) — the local web UI, wired to
   the deployed harness. It runs until you stop it with `Ctrl-C`.

Steps 1-5, the scripted deploy (account ID masked as `<ACCOUNT>`):

![demo.sh deploying the harness from scratch](images/01-deploy.gif)

> Step 6 is interactive: it opens the Agent Inspector and stays running. That is expected — it
> is the UI you explore. `--skip-deploy` is used because step 3 already deployed (otherwise
> `agentcore dev` would deploy again).

> **Where is the project?** `demo.sh` creates it in this folder, in a hidden, git-ignored directory named
> `.demo-workspace-<project>` (for example `.demo-workspace-acdemo1a2b3c`). Show it with `ls -a`. The script also
> writes `.demo-state`, so `./cleanup.sh` knows exactly what to remove.

> **Account safety:** your AWS account ID is detected at runtime and used only to generate a
> git-ignored `aws-targets.json`. All printed output is masked — the account ID becomes
> `<ACCOUNT>` and your username/home path becomes `<USER>` — so a terminal recording of
> `demo.sh` is safe to share.

## View the results

### In the Agent Inspector (what this sample opens)

When `agentcore dev` launches, the Agent Inspector opens in your browser with:

- a **chat panel** to invoke the agent,
- a **Traces** pane that reads the harness's CloudWatch spans (the same data from step 5),
- a **Memory / Resources** view.

Open a trace to see the span tree, each row showing token usage and latency:

```
POST /invocations
  └─ invoke_agent Strands Agents          4.3k in / 617 out   12.08s
       └─ execute_event_loop_cycle        4.3k in / 617 out   11.28s
            └─ chat                        4.3k in / 617 out   10.39s
                 └─ chat global.anthropic.claude-sonnet-4-6
```

### In the GenAI Observability console (the same data, in AWS)

```
https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#gen-ai-observability
```

Under the **Bedrock AgentCore** tab: **Sessions** (keyed by `runtimeSessionId`), **Traces**
(per invocation), and **Spans** (token usage, latency, GenAI attributes).

You can also query the raw spans directly:

```bash
aws logs filter-log-events --log-group-name aws/spans \
  --filter-pattern "<your-session-id>" --region us-east-1
```

## Best practices

- **Deploy and invoke before you inspect.** The Inspector shows what is in CloudWatch; an
  uninvoked harness has nothing to show.
- **Enable Transaction Search once per account, early.** Spans take a few minutes to appear
  after it is first enabled — turn it on before you need to debug, not during an incident.
- **Reuse the same `runtimeSessionId`** across turns you want grouped into one session. A new
  id starts a new session in the Inspector and the console.
- **Do not add ADOT to a harness.** It is already instrumented service-side; `OTEL_*` variables
  are the path for *code-based* agents only.
- **Scope the execution role tightly in production.** The CLI generates a working role; for real
  workloads, narrow the Bedrock model and resource ARNs to what the harness actually uses.
- **Clean up.** A running harness keeps its session VM warm. Run `./cleanup.sh` when you are done.

## Manual CLI walkthrough

The same flow without `demo.sh`, one command at a time. Run it from a scratch folder outside the repo (the project is
created in the current folder), after [setting up your environment](#set-up-your-environment-profile-region-account) so
`AWS_REGION` and `AWS_ACCOUNT_ID` are set.

```bash
echo "Profile: $AWS_PROFILE  Region: $AWS_REGION  Account: $AWS_ACCOUNT_ID"

# 1. Empty project (no code-based agent), then add a harness
agentcore create --project-name acdemo --no-agent
cd acdemo

# 2. Tell the CLI where to deploy (account detected from your credentials)
cat > agentcore/aws-targets.json <<JSON
[ { "name": "default", "account": "$AWS_ACCOUNT_ID", "region": "$AWS_REGION" } ]
JSON

# 3. Add the harness (Claude Sonnet 4.6, long-term memory auto-created)
agentcore add harness --name acdemo_assistant \
  --model-provider bedrock --model-id global.anthropic.claude-sonnet-4-6 \
  --system-prompt "You are a helpful assistant running on Amazon Bedrock AgentCore Harness."

# 4. Deploy (CDK creates the IAM execution role; the harness is created)
agentcore deploy --target default

# 5. Invoke — this is what generates the telemetry
SID="acdemo-$(uuidgen)"
agentcore invoke --harness acdemo_assistant --session-id "$SID" \
  "List three signals AgentCore Observability captures for an agent invocation."

# 6. Confirm the spans landed (give it 1-3 minutes)
aws logs filter-log-events --log-group-name aws/spans \
  --filter-pattern "$SID" --region "$AWS_REGION" --query 'length(events)'

# 7. Open the Agent Inspector against the deployed harness
agentcore dev --skip-deploy
```

## Clean up

```bash
./cleanup.sh
```

This removes the harness and memory, deletes the CDK stack (IAM role + memory), and removes the
local workspace, so no billable resources are left behind.

> The harness name is soft-deleted and reserved for a short time after deletion. The next
> `./demo.sh` run auto-generates a fresh unique name, so you can run it again right away.

## Where to next

- **[01-custom-containers](../01-custom-containers)** — bring your own container image for the harness.
- **[03-execution-limits](../03-execution-limits)** — cap iterations, tokens, and timeouts.
- **[AgentCore Observability dev guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)** — metrics, log groups, and trace details.
- **[AgentCore harness dev guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness.html)** — the full harness reference.
