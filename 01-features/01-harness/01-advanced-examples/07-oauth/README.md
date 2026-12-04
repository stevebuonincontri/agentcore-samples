# OAuth + JWT Auth (Inbound + Outbound)

| Information         | Details                                                                  |
|:--------------------|:-------------------------------------------------------------------------|
| Tutorial type       | Advanced Example                                                         |
| Agent type          | Order management assistant                                               |
| Agentic Framework   | None (direct boto3 + requests)                                           |
| LLM model           | Anthropic Claude Haiku 4.5                                               |
| Tutorial components | AgentCore harness — CUSTOM_JWT inbound auth, OAuth2 outbound auth        |
| Example complexity  | Advanced                                                                 |

## Overview

Production agents need both inbound authentication (who can call your agent) and outbound
authentication (how the agent calls tools). This tutorial provisions two Cognito pools,
an AgentCore gateway, and a Lambda function, then demonstrates the full auth chain:
caller presents JWT → harness validates it → agent calls gateway with M2M token.

## Architecture

![Architecture](images/architecture.jpg)

### The auth chain, step by step (numbers match the table below)

```mermaid
flowchart TD
    U["User<br/>test user in the User Auth Pool"]
    P1[("Cognito User Auth Pool<br/>who may call the agent")]
    H["Harness agent<br/>harness_oauth_demo_harness"]
    P2[("Cognito M2M Pool<br/>who may call the tools")]
    G["AgentCore Gateway<br/>CUSTOM_JWT, M2M Pool"]
    L["Lambda function<br/>get_order, update_order_status"]

    U -->|"① log in with user name and password"| P1
    P1 -->|"② user JWT (bearer token)"| U
    U -->|"③ invoke harness + bearer token"| H
    H -->|"④ validate the JWT (inbound auth)"| P1
    H -->|"⑤ agent decides to use a tool: get M2M token (outbound auth)"| P2
    H -->|"⑥ call gateway + M2M token"| G
    G -->|"⑦ validate the M2M token"| P2
    G -->|"⑧ run the tool"| L
    L -->|"⑨ order data, back up the chain to the user"| U
```

| # | What happens | Who does it | Where in `oauth_gateway.py` |
|:-:|:--|:--|:--|
| ① ② | You log in as the test user and receive a **user JWT** | Your script, via Cognito `initiate_auth` | Step 3 |
| ③ | You call the harness over HTTPS with `Authorization: Bearer <JWT>` | Your script (`requests`) | Step 4 |
| ④ | The harness checks the JWT against the User Auth Pool (**inbound auth**, `CUSTOM_JWT`). A bad or missing token is rejected before the agent runs | AgentCore harness | automatic |
| ⑤ | The agent decides it needs `get_order`. The harness fetches an **M2M token** from the M2M Pool with the `client_credentials` grant (**outbound auth**, `outboundAuth.oauth`) | AgentCore harness, using the credential provider | automatic |
| ⑥ ⑦ | The harness calls the gateway with the M2M token; the gateway validates it | AgentCore harness and gateway | automatic |
| ⑧ ⑨ | The gateway invokes the Lambda, which returns the order; the answer streams back to you | Gateway, Lambda | automatic |

Steps ④ to ⑨ happen inside AWS. Your code only does ① to ③ and prints the answer. Before any of this, the script
builds all the pieces (Steps 1 and 2 in the script), and it deletes them at the end (Step 5).

Three auth mechanisms, zero secrets in the invoke call. The harness handles all token
exchange automatically from the `outboundAuth.oauth` configuration.

## Quick Start: two strategies

There are two ways to work with this folder. **For this demo, use Strategy 1.**

| | **Strategy 1: Python script** (recommended) | **Strategy 2: AgentCore CLI** |
|---|---|---|
| Command | `python oauth_gateway.py` | `agentcore create`, `deploy`, `invoke` |
| What it shows | The full auth chain above, end to end, with a real bearer token | A plain harness. You configure auth yourself in the wizard; **none of the scripted demo runs** |
| Uses a harness? | **Yes, one it creates itself** | **Yes, one the CLI creates for you** |
| Harness name | `harness_oauth_demo_harness` | `MyHarness` (default, set by `agentcore create`) |
| How it is created | `create_harness` via `boto3`, with `CUSTOM_JWT` inbound auth and an OAuth gateway tool | `agentcore create` writes `harness.json`; `agentcore deploy` creates it in AWS |
| Model | Claude Haiku 4.5 (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) | Whatever `harness.json` holds (default `global.anthropic.claude-sonnet-4-6`) |
| Also creates | 2 Cognito pools, OAuth credential provider, Lambda, gateway, IAM roles | Only what you configure in the wizard |
| Python virtual environment | **ON** | **OFF** |
| Needs | Python venv, AWS credentials, `HARNESS_USER_NAME` / `HARNESS_USER_PASS` | Node 20, AgentCore CLI 0.30.0, AWS credentials |
| Cleanup | Automatic (unless `--skip-cleanup`) | Manual |

### Where everything lives

Two folders matter. Every command below says which one to be in.

| Name | Path | Used for |
|:--|:--|:--|
| **Repo root** | `~/agentcore-samples` | The `.venv`, the `.env` loader folder (`00-getting-started`) |
| **This sample folder** | `~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth` | Running `oauth_gateway.py` and the CLI route |

If you do not have the repo yet: `git clone https://github.com/awslabs/agentcore-samples.git ~/agentcore-samples`
(or clone your fork). To get back here from anywhere, run:

```bash
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth
```

### Strategy 1: Python script (virtual environment ON)

**A. One-time setup: create the Python virtual environment (from the repo root).** Skip this if
`~/agentcore-samples/.venv` already exists.

```bash
cd ~/agentcore-samples                                      # go to the repo root
uv venv --python 3.13                                       # creates .venv (uv is the repo's Python tool)
source .venv/bin/activate                                   # start the environment
uv pip install -r 01-features/01-harness/requirements.txt   # installs boto3 and requests
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth   # go back to this sample folder
```

Use `uv pip`, not `pip`: the `.venv` is created by `uv` and has no `pip` command.

**B. Every new terminal**, run these in order:

```bash
# 1. Make sure no AgentCore CLI session is mixed in, then go to this sample folder
deactivate 2>/dev/null
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth

# 2. Load your AWS profile and region (edit that .env for your account)
set -a; source ../../../../00-getting-started/.env; set +a

# 3. Start the virtual environment (the .venv lives at the repo root, 4 folders up)
source ../../../../.venv/bin/activate

# 4. Show which AWS profile and region are set
echo "Profile: $AWS_PROFILE   Region: $AWS_DEFAULT_REGION"

# 5. Check it works (prints the boto3 version and your account id)
python -c "import boto3; print(boto3.__version__, boto3.client('sts').get_caller_identity()['Account'])"

# 6. Choose a test user for the demo (any name; the password needs at least 8 characters)
export HARNESS_USER_NAME="testuser"
export HARNESS_USER_PASS="TestPassword123!"

# 7. Run the demo
python oauth_gateway.py
```

Step 4 should print your profile name and your region (for example `Profile: PROD   Region: us-west-2`). If either is
blank, redo step 2 before going on. Step 5 should print a boto3 version (1.43.32 or
newer) and the same account id. Your prompt shows `(.venv)` once the environment is active. When you are done, type `deactivate` to leave it.

What you should see: `Region: ... Account: ...`, then `Step 1a` to `1f` (build the pools, provider, Lambda, gateway
and role), `Step 2` (harness created, waits for `READY`), `Step 3` (a bearer token), `Step 4` (the agent's answer about
`ORD-001` streams in), a "What just happened?" summary, and `Step 5: Cleanup`. Expect several minutes.

The script asks the agent one question, "Look up order ORD-001 and tell me its status." The other prompts under
**Sample Prompts** are for you to try by editing the prompt in the script.

To keep everything so you can explore, add `--skip-cleanup`: `python oauth_gateway.py --skip-cleanup`. The resources
then keep running (and billing) until you delete them with the **Clean Up** command below.

### Strategy 2: AgentCore CLI (virtual environment OFF)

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

## Required IAM Permissions

Unlike the other samples in this folder, this one provisions Cognito, Lambda and IAM
resources as well as AgentCore ones, so the identity you run it as needs a broader set of
permissions. Running under a restricted role (an EC2 instance profile, a CI role) commonly
fails at Step 1a with `AccessDeniedException` on `cognito-idp:ListUserPools` — the first
call the script makes, used to detect an already-existing pool so re-runs are idempotent.

| Service | Actions |
|:--------|:--------|
| `cognito-idp` | `ListUserPools`, `CreateUserPool`, `DeleteUserPool`, `DescribeUserPool`, `ListUserPoolClients`, `CreateUserPoolClient`, `DescribeUserPoolClient`, `CreateResourceServer`, `CreateUserPoolDomain`, `DeleteUserPoolDomain`, `AdminCreateUser`, `AdminSetUserPassword`, `InitiateAuth` |
| `lambda` | `CreateFunction`, `GetFunction`, `DeleteFunction` |
| `iam` | `CreateRole`, `GetRole`, `DeleteRole`, `CreatePolicy`, `DeletePolicy`, `AttachRolePolicy`, `DetachRolePolicy`, `ListAttachedRolePolicies`, `ListPolicyVersions`, `CreatePolicyVersion`, `DeletePolicyVersion` |
| `bedrock-agentcore-control` | `CreateHarness`, `GetHarness`, `ListHarnesses`, `DeleteHarness`, `CreateGateway`, `GetGateway`, `ListGateways`, `DeleteGateway`, `CreateGatewayTarget`, `GetGatewayTarget`, `ListGatewayTargets`, `DeleteGatewayTarget`, `CreateOauth2CredentialProvider`, `GetOauth2CredentialProvider`, `DeleteOauth2CredentialProvider` |
| `sts` | `GetCallerIdentity` |

## Infrastructure Setup

The script provisions resources via helper functions in `utils/setup_helpers.py`. All helpers
are idempotent — safe to re-run:

| Helper | What it creates |
|:-------|:----------------|
| `create_user_auth_pool` | Cognito User Auth Pool — user pool, app client (`USER_PASSWORD_AUTH`), test user |
| `create_m2m_pool` | Cognito M2M Pool — user pool, resource server + scope, domain, app client (`client_credentials`) |
| `create_credential_provider` | OAuth2 credential provider in AgentCore identity pointing to M2M Pool |
| `deploy_lambda` | IAM role + Lambda function from `utils/lambda_function_code.py` |
| `create_gateway_with_lambda_target` | gateway (`CUSTOM_JWT` → M2M Pool) + Lambda target (`GATEWAY_IAM_ROLE`) |
| `create_harness_execution_role` | IAM role with Bedrock, gateway, Token Vault, CloudWatch, X-Ray permissions |

## Sample Prompts

**Prompt**: "Look up order ORD-001 and tell me its status."
**Expected Behavior**: Agent calls `get_order` tool via gateway with M2M token, returns order details.

**Prompt**: "Update order ORD-002 status to 'shipped'."
**Expected Behavior**: Agent calls `update_order_status` tool, confirms the update.

**Prompt**: "Check all three orders (ORD-001, ORD-002, ORD-003) and summarize their statuses."
**Expected Behavior**: Agent makes three tool calls, provides a summary table.

**Prompt**: "What orders are currently processing?"
**Expected Behavior**: Agent calls `get_order` for all known orders, filters and reports processing ones.

## Key Concepts

**CUSTOM_JWT inbound auth**: The harness validates every caller's bearer token against the configured OIDC discovery URL. Unauthorized callers receive a 401 before reaching the agent.

**outboundAuth.oauth**: The harness fetches an M2M token from the credential provider on every tool call. Your code never handles M2M credentials directly.

**Credential providers**: Registered once with `create_oauth2_credential_provider`. The harness references the provider ARN — no secrets in the harness config or invoke call.

**Event stream parsing**: This script calls the HTTPS endpoint directly (boto3 doesn't support bearer-token invocation for harness). The response is a binary event-stream that requires JSON extraction.

## Troubleshooting

### Issue: `HARNESS_USER_NAME` or `HARNESS_USER_PASS` not set
**Solution**: Export both environment variables before running:
```bash
export HARNESS_USER_NAME="testuser"
export HARNESS_USER_PASS="TestPassword123!"
```

### Issue: Cognito `USER_PASSWORD_AUTH` returns `NotAuthorizedException`
**Solution**: Verify the user was created successfully (`admin_create_user`) and password was set permanently (`admin_set_user_password`). Re-run `create_user_auth_pool` — it's idempotent.

### Issue: HTTP 403 when invoking harness
**Solution**: The bearer token may be expired. Re-authenticate with `cognito.initiate_auth` to get a fresh token.

### Issue: `AccessDeniedException` on `cognito-idp:ListUserPools` at Step 1a
**Solution**: The identity running the script cannot list Cognito pools. This is the very
first API call, so the script fails before creating anything. Add the permissions in
[Required IAM Permissions](#required-iam-permissions) — a restricted EC2 instance role or CI
role usually will not have them by default.

### Issue: `AccessDeniedException` on `bedrock-agentcore:ListEvents` during invoke
**Solution**: Creating a harness auto-provisions a managed memory (`harness_<name>_*`), and
the first invoke reads it. The execution role therefore needs the memory and event actions —
see the `Memory` and `MemoryAccountScoped` statements in `create_harness_execution_role`.
Note that `CreateMemory` and `ListMemories` are account-scoped and must be granted on `"*"`;
granting them on `memory/*` evaluates to an implicit deny.

### Issue: The run prints the "What just happened?" summary but no order details
**Solution**: You are on a version of this sample from before the stream errors were
surfaced. `InvokeHarness` returns HTTP 200 and then reports agent-side failures as error
frames *inside* the event stream, so a run that failed could still print the success summary.
The script now raises on those frames instead.

## AgentCore CLI

**Strategy 2.** This route does **not** run `oauth_gateway.py` and does not build the Cognito pools, gateway or Lambda
for you. It gives you a plain harness, and you configure auth in the wizard. To see the full OAuth and JWT chain work,
use Strategy 1. The CLI route needs the Python venv **off** and Node 20 **on**.

**Step 1: get a clean terminal on Node 20 and load your AWS profile.**

```bash
deactivate 2>/dev/null                        # turn the Python venv off
nvm use 20                                    # the CLI needs Node 20 or newer (it fails on older Node)
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth
set -a; source ../../../../00-getting-started/.env; set +a
echo "Profile: $AWS_PROFILE   Region: $AWS_DEFAULT_REGION"   # shows which profile and region are set
```

**Step 2: install and check the CLI** (one time).

```bash
npm install -g @aws/agentcore@0.30.0
node -e 'process.exit(+process.versions.node.split(".")[0] >= 20 ? 0 : 1)' \
  || { echo "ERROR: Node.js 20+ required by the AgentCore CLI (found $(node -v))"; exit 1; }
agentcore --version | grep -q '^0\.' \
  || { echo "ERROR: these samples need AgentCore CLI v0. Run: npm install -g @aws/agentcore@0.30.0"; exit 1; }
```

**Step 3: create the project.** This makes a new folder, `myauthagent`, inside the folder you are in.

```bash
agentcore create --name myauthagent --model-provider bedrock
```

In the interactive wizard, configure **Advanced Settings → Auth** to set up inbound JWT (`CUSTOM_JWT`) and outbound
OAuth2 credential providers.

**Step 4: go into the project and deploy.** Every `agentcore` command after `create` runs inside the project folder.

```bash
cd myauthagent
agentcore deploy
```

**Step 5: invoke it.** The harness is named `MyHarness` by default (not the project name `myauthagent`):

```bash
agentcore invoke --harness MyHarness --session-id "$(uuidgen)" "Look up order ORD-001 and tell me its status."
```

A harness protected by `CUSTOM_JWT` rejects callers that have no bearer token. To send a bearer token and watch the
whole chain, use Strategy 1, which gets the token from Cognito and calls the harness over HTTPS.

**Step 6: come back to the sample folder** when you are done (or before switching to Strategy 1):

```bash
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth
```

## Clean Up

**Python script:** `oauth_gateway.py` deletes everything for you when it finishes, even if a step fails. If you used
`--skip-cleanup`, delete the resources yourself. From this folder, with the venv active and your AWS profile loaded:

```bash
python -c 'import boto3; from utils.setup_helpers import cleanup_all; cleanup_all(boto3.session.Session().region_name, "harness-oauth-demo")'
```

`cleanup_all` deletes in reverse order: harness, gateway, Lambda, IAM roles, credential provider, both Cognito pools.

**AgentCore CLI project:** go into the project folder first (CLI 0.30.0, Node 20, no Python venv active):

```bash
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth/myauthagent
agentcore remove harness --name MyHarness   # use your harness name; add -y to skip the prompt
agentcore deploy                            # applies the deletion in AWS
agentcore status                            # confirm it is gone
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth   # go back to this sample folder
```

## Running the Python Scripts

Open a new terminal and run these commands in order. They work from any starting folder.

```bash
# 1. Make sure no AgentCore CLI session or old venv is active
deactivate 2>/dev/null

# 2. Go to the repo's getting-started folder and load your AWS profile and region
cd ~/agentcore-samples/00-getting-started
set -a; source .env; set +a            # sets AWS_PROFILE and AWS_DEFAULT_REGION

# 3. Go to this example's folder
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/07-oauth

# 4. Activate the Python virtual environment (it stays ON for this demo)
source ~/agentcore-samples/.venv/bin/activate

# 5. Show which AWS profile and region are set
echo "Profile: $AWS_PROFILE   Region: $AWS_DEFAULT_REGION"

# 6. Check it works (prints the boto3 version and your AWS account id)
python -c "import boto3; print(boto3.__version__, boto3.client('sts').get_caller_identity()['Account'])"

# 7. Choose the Cognito test user (any name; password at least 8 characters)
export HARNESS_USER_NAME="testuser"
export HARNESS_USER_PASS="TestPassword123!"

# 8. Run the demo (add --skip-cleanup to keep the resources)
python oauth_gateway.py
```

`requests` is installed by the one-time `uv pip install -r 01-features/01-harness/requirements.txt` step. This sample
calls the harness invoke endpoint over HTTPS directly, because boto3 does not support bearer-token invocation.

**If something fails:**

| Message | Fix |
|:--|:--|
| `No module named 'boto3'` or `'requests'` | Install the requirements once: `uv pip install -r ~/agentcore-samples/01-features/01-harness/requirements.txt` |
| `command not found: python` | The venv is not active. Repeat step 4 of this list. |
| `.env: No such file` | Create it: `cp ~/agentcore-samples/00-getting-started/.env.example ~/agentcore-samples/00-getting-started/.env` |
| `Set HARNESS_USER_NAME and HARNESS_USER_PASS` | Run step 7 in the same terminal. |
| `InvalidClientTokenId` or credentials error | The AWS profile is not loaded. Repeat step 2, then run the profile and region step (step 5) and check what it prints. |
| `AccessDeniedException` on `cognito-idp:ListUserPools` | Your identity lacks permissions. See Required IAM Permissions above. |
| Wrong region used | The script uses `AWS_DEFAULT_REGION` and falls back to `us-east-1`. Repeat step 2 and check `echo $AWS_DEFAULT_REGION`. |
