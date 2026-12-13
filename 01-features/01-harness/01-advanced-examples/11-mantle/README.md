# Run a harness on the Bedrock Mantle (OpenAI-compatible) endpoint

## Architecture at a glance

![Architecture: one harness, two Bedrock endpoints. --api-format picks bedrock-runtime (Converse) or bedrock-mantle (OpenAI-compatible)](images/architecture.svg)

The same harness can reach its model by two routes, and one flag, `--api-format`, chooses between them. Both routes
use the harness execution role (IAM), and both produce the same automatic CloudWatch spans.

## What is Mantle?

**Mantle** is the OpenAI-compatible endpoint of Amazon Bedrock: `bedrock-mantle.<region>.api.aws`. A normal Bedrock
harness calls `bedrock-runtime` with the Bedrock **Converse** API. Mantle is a different door into the same Bedrock, in
your same AWS account: it speaks the OpenAI **Responses** API and the OpenAI **Chat Completions** API instead.

It is not a different provider. The harness provider stays `bedrock`; only `model.apiFormat` in `harness.json` changes.

## Why would I use it, or why do I have to?

- **You have to, for some models.** OpenAI's **GPT-5.4** supports the Responses API only, not Converse. On a harness
  it only works through Mantle with `--api-format responses` (see [gpt5](gpt5)).
- **You want the OpenAI-style API.** `responses` is OpenAI's stateful API with server-side tools, and
  `chat_completions` lets code written for the OpenAI SDK run against Bedrock.
- **You want OpenAI models without a separate OpenAI account.** `gpt-oss-120b` runs through Mantle on Bedrock with no
  API key (see [endpoint](endpoint)).

If your model works fine on Converse and you don't need the OpenAI-style API, the default route is simpler.

## What are the advantages?

- **No API key.** Auth is the harness execution role's Bedrock permissions, like any Bedrock harness. The native
  `open_ai` provider, by contrast, needs a key.
- **One flag.** `--api-format responses` is the only change to `agentcore add harness`.
- **Same observability.** The harness is auto-instrumented either way: spans reach `aws/spans`, and the Agent
  Inspector and the GenAI Observability console work unchanged.
- **Same account, same billing and IAM.** The model is served through Amazon Bedrock.

## Things to watch

- **The model id drops the version suffix** on Mantle: `openai.gpt-oss-120b`, not `openai.gpt-oss-120b-1:0`. The
  `-1:0` form returns a 404 (see [endpoint](endpoint)).
- **`--api-format` is fixed when you add the harness.** `agentcore invoke` can override the model but not the API format.
- **Spans take 3-10 minutes** to appear, so don't conclude there is no telemetry too early.

## The two examples

These examples run an AgentCore harness against the **Mantle** endpoint
(`bedrock-mantle.<region>.api.aws`), the OpenAI-compatible face of Amazon Bedrock. You select it on
the harness with `--api-format responses` (or `chat_completions`) instead of the default
`converse_stream`, which routes inference through `bedrock-mantle` rather than `bedrock-runtime`.

Two walkthroughs, smallest first:

- **[endpoint](endpoint)** — the open-weight **`gpt-oss-120b`** model with `--api-format responses`.
  The minimal "harness on Mantle" example: deploy, invoke, confirm spans in CloudWatch.
- **[gpt5](gpt5)** — the hosted **GPT-5.4** model on the same path. GPT-5.4 supports the Responses API
  only, so it must use `--api-format responses`. Builds on the endpoint example.

For the LiteLLM routing variant of the same Mantle path (a credential provider plus
`--model-provider lite_llm`), see **[../12-litellm-mantle](../12-litellm-mantle)**.

Both subfolders are self-contained: each has its own `demo.sh`, `cleanup.sh`, `README.md`, and
recording. Start with whichever model you have access to.

## Set up your environment (profile, region, account)

Do this in **every new terminal**, before running either example. Environment variables do not carry over from one terminal to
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
