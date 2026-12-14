# Run GPT-5.4 on a harness via the Mantle (OpenAI Responses) endpoint

## Architecture at a glance

![Architecture: terminal and Agent Inspector on your computer; harness, bedrock-mantle endpoint running GPT-5.4, memory, CloudWatch and the AWS Console in AWS](images/architecture.svg)

1. **Deploy.** `agentcore deploy` (or `./demo.sh`) makes CDK / CloudFormation create the IAM role and the harness.
2. **Invoke.** `agentcore invoke` sends a prompt to the harness, which runs the agent loop in an isolated microVM.
3. **Mantle.** Because the harness was added with `--api-format responses`, it sends inference to the `bedrock-mantle`
   endpoint (OpenAI-compatible) and not to `bedrock-runtime`. Auth is the execution role, with no API key.
4. **Spans.** The harness writes OpenTelemetry spans to the CloudWatch `aws/spans` log group by itself.
5. **Agent Inspector.** `agentcore dev --skip-deploy` opens a local web UI that reads those spans.
6. **AWS Console.** The GenAI Observability page shows the same spans.
7. **Chat.** The Inspector's chat panel invokes the deployed harness.

![Agent Inspector showing the GPT-5.4 harness span tree](images/02-agent-inspector.gif)

| Information         | Details                                                          |
|:--------------------|:-----------------------------------------------------------------|
| Tutorial type       | Advanced example                                                 |
| Agent type          | General-purpose assistant                                        |
| Agentic framework   | None (AgentCore CLI)                                             |
| LLM model           | OpenAI **GPT-5.4**, served through Amazon Bedrock                |
| Tutorial components | AgentCore harness, Bedrock Mantle endpoint, Observability, CloudWatch |
| Example complexity  | Beginner                                                         |
| Tooling             | `agentcore` CLI (no application code)                            |

This example runs OpenAI's **GPT-5.4** on an AgentCore harness by routing inference through the
OpenAI-compatible **Mantle** endpoint. It builds on
[the endpoint example](../endpoint) (which uses the open-weight `gpt-oss-120b`); the
difference here is the model and one important constraint that comes with it.

## What you learn

- Run a hosted **GPT-5.4** model on a harness with a single CLI command
- Why GPT-5.4 requires `--api-format responses` specifically (it does not support Converse or Chat Completions)
- Confirm the harness is observable in CloudWatch (the GenAI span tree, with token usage)
- Read the telemetry in the Agent Inspector and the GenAI Observability console

## GPT-5.4 is a Responses-API model

A Bedrock harness chooses how it calls its model with `--api-format`:

| `--api-format` | Endpoint | API |
|---|---|---|
| `converse_stream` (default) | `bedrock-runtime` | Bedrock Converse |
| `responses` | `bedrock-mantle` | OpenAI Responses |
| `chat_completions` | `bedrock-mantle` | OpenAI Chat Completions |

Per the Amazon Bedrock
[model/API compatibility table](https://docs.aws.amazon.com/bedrock/latest/userguide/models-api-compatibility.html),
**GPT-5.4 supports the Responses API only** — not Converse, not Chat Completions. So this example
**must** use `--api-format responses`. With any other format the model is rejected at invoke time.

That is the one rule to remember: **GPT-5.4 on a harness = `--api-format responses`.**

## Architecture

```
agentcore CLI  → create --no-agent → add harness --api-format responses → deploy
                                                   │
                                                   ▼
[Harness] READY ──invoke──▶ [Firecracker microVM]
                               ├── agent loop (GPT-5.4)
                               └── service-side ADOT instrumentation
                                          │  OpenTelemetry spans
                                          ▼   (inference → bedrock-mantle Responses API)
                          CloudWatch  ──  aws/spans  (Transaction Search)
```

The harness is auto-instrumented exactly like any other — no ADOT setup, no `OTEL_*` variables.

## Set up your environment (profile, region, account)

Do this in **every new terminal**, before `./demo.sh`. Environment variables do not carry over from one terminal to
the next, and the AgentCore CLI and `aws` read them to decide which account and region to use.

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

`demo.sh` reads `AWS_REGION` and defaults to `us-east-1` if it is not set. It finds your account id by itself.

## Prerequisites

- **AgentCore CLI:** `npm install -g @aws/agentcore@0.30.0`
- **AWS CLI v2** with credentials for a harness preview region
  (`us-east-1`, `us-west-2`, `ap-southeast-2`, `eu-central-1`).
- Amazon Bedrock access to `openai.gpt-5.4` in that region (enable it under Bedrock model access). The
  first invoke can still fail with `aws-marketplace:Subscribe` access denied, which `demo.sh` handles; see
  [Troubleshooting](#troubleshooting).
- **CloudWatch Transaction Search enabled once per account** (the script checks and prints the
  enable commands if missing). See
  [AgentCore Observability — getting started](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-get-started.html).

## Run

First [set up your environment](#set-up-your-environment-profile-region-account), then run from this folder:

```bash
# default region us-east-1; override with AWS_REGION
./demo.sh

# offline self-test (no AWS calls)
./demo.sh --self-test
```

`demo.sh` runs these steps, printing each command:

1. Pre-flight checks (CLI, credentials, Transaction Search).
2. Scaffold an empty project and add a harness with `openai.gpt-5.4` + `--api-format responses`.
3. Deploy — CDK creates the IAM execution role and the harness is created.
4. Invoke GPT-5.4 across one session.
5. Query `aws/spans` to confirm OpenTelemetry spans were emitted.
6. Launch the **Agent Inspector** (`agentcore dev --skip-deploy`) to watch the telemetry live.

The scaffold + deploy steps, showing `--api-format responses` and the `harness.json` it writes:

![demo.sh deploying the GPT-5.4 Mantle harness](images/01-deploy.gif)

> **Where is the project?** `demo.sh` creates it in this folder, in a hidden, git-ignored directory named
> `.demo-workspace-<project>`. Show it with `ls -a`. It also writes `.demo-state`, so `./cleanup.sh` knows exactly what
> to remove.

> **Account safety:** the account ID is detected at runtime (used only for a git-ignored
> `aws-targets.json`) and masked as `<ACCOUNT>`; your username/home path is masked as `<USER>`. A
> terminal recording of `demo.sh` is safe to share.

## The single config difference

After `add harness`, the model block in `harness.json` reads:

```json
"model": {
  "provider": "bedrock",
  "modelId": "openai.gpt-5.4",
  "apiFormat": "responses"
}
```

The equivalent CLI call:

```bash
agentcore add harness --name my-gpt5-agent \
  --model-provider bedrock \
  --model-id openai.gpt-5.4 \
  --api-format responses \
  --system-prompt "You are a helpful assistant."
```

## View the results

In the Agent Inspector (or the CloudWatch GenAI Observability console), open a trace to see the span
tree — the model call appears with its token usage:

```
POST /invocations
  └─ invoke_agent Strands Agents          ... in / ... out
       └─ execute_event_loop_cycle
            └─ chat                         gen_ai.request.model = openai.gpt-5.4
```

```
https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#gen-ai-observability
```

> Spans take **3-10 minutes** to appear (infrastructure spans land first; the `chat` /
> `invoke_agent` spans follow). Don't conclude "no telemetry" early — leave the Inspector open.

## Best practices

- **Use `--api-format responses` for GPT-5.4.** It is the only API the model supports; `converse_stream`
  and `chat_completions` will be rejected.
- **No API key needed** for a `bedrock`-provider Mantle harness — it uses the execution role's Bedrock
  permissions.
- **Enable Transaction Search once per account, early**, so spans are visible when you need them.
- **Clean up.** Run `./cleanup.sh` when you are done so no billable resources are left.

## Troubleshooting

### Issue: `401 access_denied` — "not authorized to perform: aws-marketplace:Subscribe"

```
Error: Error code: 401 - {'error': {'code': 'access_denied', 'message': 'Your subscription to the model could not be
established. Reason: ... User: arn:aws:sts::<ACCOUNT>:assumed-role/<harness-role>/AgentCore-MicroVM-... is not
authorized to perform: aws-marketplace:Subscribe on resource: * ...
```

The harness deployed and is running. The failure is on the model call: GPT-5.4 is a Marketplace-subscribed model,
and the harness execution role (created by the CLI's CDK stack) is not allowed to create that subscription on first
use. This is an AWS permissions problem, not a problem with `demo.sh` or file permissions.

Enabling GPT-5.4 under Bedrock **Model access** with your own admin login does not fix it: the account can already
report the model as authorized and available, and the role still fails.

**`demo.sh` handles this for you.** Step 2b attaches an inline policy, `AllowMarketplaceSubscribeForModel`
(`aws-marketplace:Subscribe` and `aws-marketplace:ViewSubscriptions`), to the harness role right after the deploy,
and `cleanup.sh` removes it before teardown.

If you run the steps by hand, or the role was not found, attach it yourself. The role name is the project name, an
underscore, then the harness name (for example project `gpt54abc123`, harness `gpt54_abc123`):

```bash
aws iam put-role-policy --role-name <project>_<harness> \
  --policy-name AllowMarketplaceSubscribeForModel \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["aws-marketplace:Subscribe","aws-marketplace:ViewSubscriptions"],"Resource":"*"}]}'
```

Wait about 15 seconds, then invoke again with a **new** `--session-id`. The role is managed by the CLI's CDK stack, so
a later `agentcore deploy` can remove the policy; attach it again if the error returns. Also check that the model is
available in the region you deploy to (`echo "$AWS_REGION"`; see
[Set up your environment](#set-up-your-environment-profile-region-account)).

You may also see `NodeVersionSupportWarning` (the AWS SDK will need Node 22 after January 2027). It is only a warning;
Node 20 still works for this sample.

## Clean up

```bash
./cleanup.sh
```

Removes the harness and memory, deletes the CDK stack, and removes the local workspace.

## Where to next

- **[endpoint](../endpoint)** — the same Mantle path with the open-weight `gpt-oss-120b`.
- **[10-getting-started-with-agent-inspector](../../10-getting-started-with-agent-inspector)** — the default (Converse) harness + Agent Inspector walkthrough.
- **[Endpoints supported by Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/endpoints.html)** — `bedrock-runtime` vs `bedrock-mantle`.
