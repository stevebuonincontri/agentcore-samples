# OpenAI Harness (AgentCore CLI)

Run an [AgentCore Harness](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness.html)
on an **OpenAI model hosted in Amazon Bedrock** (GPT-OSS), built entirely with
the AgentCore CLI.

![OpenAI GPT-OSS harness demo](images/openai-harness.gif)

| Item              | Detail                                                       |
|:------------------|:-------------------------------------------------------------|
| Type              | Feature sample                                               |
| Agent             | General-purpose assistant (Harness — no orchestration code)  |
| Model provider    | `bedrock` (OpenAI GPT-OSS — `openai.gpt-oss-20b-1:0`)        |
| CLI               | `@aws/agentcore@0.30.0`      |
| Complexity        | Beginner                                                     |

OpenAI's GPT-OSS models are served **through Amazon Bedrock**, so the harness
uses `--model-provider bedrock` — auth is handled by the harness execution role
(IAM). No OpenAI API key and no credential resource are needed.

> This is the Bedrock-hosted path. The CLI also has a native `open_ai` provider
> (OpenAI's own API, key-based), but for the NY Summit samples all non-Gemini
> models run through Bedrock.

## Quick Start: what to do for a demo

**This folder has one route: the AgentCore CLI.** There is no Python script here, so you do **not** use the Python
virtual environment. The simplest way to run it is `./demo.sh`, which does the whole flow for you.

| Question | Answer |
|:--|:--|
| Do I need an OpenAI API key? | **No.** The `bedrock` provider uses the harness execution role (IAM). You only need Bedrock model access for GPT-OSS in your account. |
| Do I need the Python virtual environment? | **No.** Run `deactivate` first if it is active: its legacy `agentcore` command would shadow the npm CLI. |
| Which Node and CLI? | Node 20 (`nvm use 20`) and AgentCore CLI **0.30.0**. |
| Which AWS settings? | A profile with access and a harness preview region (`us-west-2` works): `AWS_PROFILE`, `AWS_DEFAULT_REGION`. |
| Cleanup? | **Manual.** Resources are left running until you remove them (see Clean up). |

**Commands, in order** (they work from any starting folder):

```bash
# 1. Leave the Python venv if it is active, and use Node 20
deactivate 2>/dev/null
nvm use 20

# 2. Load your AWS profile and region
cd ~/agentcore-samples/00-getting-started
set -a; source .env; set +a            # sets AWS_PROFILE and AWS_DEFAULT_REGION
echo "AWS profile: $AWS_PROFILE   Region: $AWS_DEFAULT_REGION"   # should print your profile and us-west-2
aws sts get-caller-identity --query Account --output text       # confirms the credentials work (prints your account id)

# 3. Check the CLI version (must print 0.30.0)
agentcore --version

# 4. Go to this folder and run the guided demo
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/09-openai-model-provider
./demo.sh
```

Or skip step 4's `./demo.sh` and type the manual **Steps** below yourself.

### What is happening

Everything runs on **AWS**. Unlike the Gemini sample, no external cloud is involved:

1. **You** run `./demo.sh` (or `agentcore deploy` and `agentcore invoke`). The CLI creates the harness in your AWS account and sends it your prompt.
2. The harness runs in an isolated microVM and calls the GPT-OSS model through **Amazon Bedrock**, authenticated by its **execution role** (`bedrock:InvokeModel*`). There is no API key and no credential resource.
3. The model replies, the harness may run tools (shell, files) in its microVM and ask the model again, then returns the final answer to you.

One bill results: **AWS** charges for the harness, its VM and the Bedrock tokens.

### `demo.sh` vs. the manual steps

| | `./demo.sh` | Manual steps (below) |
|---|---|---|
| Runs the whole flow | Yes, in one command | You type each command |
| Names | Unique, timestamp-suffixed, so you can re-run | The names you choose |
| Account id | Masked as `<ACCOUNT>` in the output | Shown as is |
| Pauses between steps | `STEP_PAUSE=2 ./demo.sh` | n/a |
| Cleanup | Resources are left running; it prints the cleanup commands | You run the cleanup commands |

## Set up your environment (profile, region, account)

Do this in **every new terminal**, before `./demo.sh` or the manual steps. Environment variables do not carry over
from one terminal to the next, and the AgentCore CLI and `aws` read them to decide which account and region to use.

**Option A: load them from the project's `.env` file** (recommended). It holds `AWS_PROFILE`, `AWS_REGION` and
`AWS_DEFAULT_REGION`, no secrets (credentials stay in `~/.aws/credentials`). The file is gitignored; if you don't have
it, copy `00-getting-started/.env.example` to `00-getting-started/.env` and fill it in.

```bash
set -a; source ~/agentcore-samples/00-getting-started/.env; set +a
```

**Option B: set them by hand** (use your own profile name):

```bash
export AWS_PROFILE=<your-profile>
export AWS_REGION=us-west-2
export AWS_DEFAULT_REGION=us-west-2
```

**Then show what is set** and confirm the credentials work:

```bash
echo "Profile: $AWS_PROFILE"
echo "Region:  $AWS_DEFAULT_REGION"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
echo "Account: $AWS_ACCOUNT_ID"
```

You should see your profile name, `us-west-2` (or another harness preview region: `us-east-1`, `ap-southeast-2`,
`eu-central-1`) and a 12-digit account id. If the account line prints an error, your credentials or SSO session are not
valid (run `aws sso login --profile "$AWS_PROFILE"` if you use SSO) and the CLI will fail the same way.

`AWS_ACCOUNT_ID` is handy for step 3 below, where `agentcore/aws-targets.json` needs your account id.

## Prerequisites

- **Node.js 20+** and the CLI:
  ```bash
  npm install -g @aws/agentcore@0.30.0
  node -e 'process.exit(+process.versions.node.split(".")[0] >= 20 ? 0 : 1)' \
    || { echo "ERROR: Node.js 20+ required by the AgentCore CLI (found $(node -v))"; exit 1; }
  agentcore --version | grep -q '^0\.' \
    || { echo "ERROR: these samples need AgentCore CLI v0. Run: npm install -g @aws/agentcore@0.30.0"; exit 1; }
  agentcore --version          # 0.30.0
  ```
- **AWS credentials** for a harness preview region: `us-east-1`, `us-west-2`,
  `ap-southeast-2`, or `eu-central-1`.
  Set and check them as shown in [Set up your environment](#set-up-your-environment-profile-region-account) above.
- **Bedrock model access** enabled for the OpenAI GPT-OSS models in your account.
  Check what's available:
  ```bash
  aws bedrock list-foundation-models --by-provider openai --region us-west-2
  # e.g. openai.gpt-oss-20b-1:0, openai.gpt-oss-120b-1:0
  ```

## Steps

### 1. Create an empty project

```bash
agentcore create --project-name openaiharness --no-agent
cd openaiharness
```

`--no-agent` gives you a project with no code-based agent — just the structure a
harness needs. (Don't pass `--skip-install`: the CDK toolchain must be installed
or `deploy` fails its TypeScript build.)

### 2. Add the harness

No credential step — the bedrock provider uses your execution role:

```bash
agentcore add harness \
  --name openai_gptoss \
  --model-provider bedrock \
  --model-id openai.gpt-oss-20b-1:0 \
  --no-memory
```

### 3. Set the deployment target

If `agentcore/aws-targets.json` is empty (`[]`), add a `default` target:

```json
[
  { "name": "default", "account": "<account-id>", "region": "us-west-2" }
]
```

### 4. Deploy and invoke

```bash
agentcore deploy --yes

agentcore invoke \
  --harness openai_gptoss \
  --session-id "$(uuidgen)" \
  "What model are you?"
```

Verified reply: *"I'm ChatGPT, a large language model … OpenAI's GPT-4
architecture."* — confirming the harness routes to the OpenAI model. Reuse the
same `--session-id` to continue in the same microVM.

`--harness` takes the harness name you gave `add harness` (`openai_gptoss` here), not the project name
(`openaiharness`). If you see `Harness '...' not found. Available: ...`, use the name it lists.

Check resources any time:

```bash
agentcore status
```

## Troubleshooting

- **Access denied / model not found on invoke**: Bedrock model access for GPT-OSS is not enabled in your account
  or region. Check with `aws bedrock list-foundation-models --by-provider openai --region us-west-2`
  and enable access in the Bedrock console.
- **`Harness '...' not found`**: pass the harness name (`openai_gptoss`), not the project name.
- **Wrong `agentcore` runs**: if `agentcore --version` doesn't print `0.30.0`, run `deactivate` (the Python venv's
  legacy CLI shadows the npm one) and `nvm use 20`.

## Clean up

```bash
agentcore remove harness --name openai_gptoss --yes
agentcore deploy --yes
```

> Deleting a harness reserves its name for a while (minutes–hours). To redeploy
> sooner, use a new harness name.

## Demo

The GIF above (`images/openai-harness.gif`) shows `demo.sh` running the full flow
end to end. To run it yourself:

```bash
./demo.sh                                     # no API key needed (bedrock provider)
STEP_PAUSE=2 ./demo.sh                        # slower, for recording
MODEL_ID=openai.gpt-oss-120b-1:0 ./demo.sh    # larger model
```

## Notes

- Last verified end-to-end on `1.0.0-preview.12`; not yet re-verified on `0.30.0` (deploy + live invoke,
  `openai.gpt-oss-20b-1:0`, us-west-2).
- Bedrock-hosted models need no API key — the execution role's
  `bedrock:InvokeModel*` permission covers it.
- Step 3 (writing the `default` target) is manual because no non-interactive
  flag sets it; interactive `agentcore create` prompts for it.
- Swap `--model-id` to `openai.gpt-oss-120b-1:0` for the larger model.

## References

- [Harness — dev guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness.html)
- [Configure agents and models](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-config-and-models.html)
- [AgentCore CLI](https://github.com/aws/agentcore-cli)
