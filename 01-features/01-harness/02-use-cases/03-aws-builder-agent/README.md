# AWS Builder Agent — Harness + AWS Skills

| Information         | Details                                                                  |
|:--------------------|:-------------------------------------------------------------------------|
| Tutorial type       | Use Case                                                                 |
| Agent type          | AWS engineering / coding agent                                           |
| Agentic Framework   | None (direct boto3)                                                      |
| LLM model           | Anthropic Claude Haiku 4.5                                               |
| Tutorial components | harness — **AWS Skills** (`awsSkills`), filesystem + shell tools, multi-turn |
| Example complexity  | Intermediate                                                             |

## Overview

**This is the "how do you build an agent with the harness?" example — and the
answer is harness + AWS Skills.** The harness *is* the agent: you declare the
model, the tools, and the skills in one `create_harness` call, then invoke. No
orchestration code, no framework.

Here we build an **AWS engineering assistant** by loading the
[AWS Agent Toolkit](https://github.com/aws/agent-toolkit-for-aws) skills via the
`awsSkills` parameter. Those skills give the agent curated AWS expertise
(serverless, CDK, CloudFormation, observability), and the harness's built-in
filesystem + shell tools let it actually **scaffold a runnable project**, not
just describe one.

> **Why this matters:** AWS Skills are the fastest way to see the benefit of the
> harness. A small, cheap model + the right skills = an AWS-aware coding agent in
> ~3 API calls. Change the skill paths or the prompt and you have a different
> agent — that is the whole harness model.

## What is a URL shortener?

A **URL shortener** turns a long web address into a short one, and sends anyone who opens the short address to the long
one. For example, `https://example.com/products/2026/summer-sale?utm_source=newsletter` becomes
`https://sho.rt/Ab3xYz`, which is easier to share, print or fit in a message.

It only needs two operations, which are the "two endpoints" the agent designs:

- **Create:** receive a long URL, make a short code (`Ab3xYz`), store `code -> long URL`, and return the short URL.
- **Resolve:** receive a short code, look up the long URL, and reply with a redirect (HTTP 301 or 302) so the browser
  goes there.

On AWS the agent designs it as three serverless parts: **API Gateway** (the two web endpoints), **Lambda** (the code
behind each endpoint) and **DynamoDB** (the table that maps each code to its long URL).

**Why this is the demo app:** it is small, has just two endpoints and needs no servers, so the agent can design it and
write real CDK code without a long prompt. It stands in for any small AWS app; the point of the sample is the harness
plus AWS Skills, not the shortener. Step 2 of [What it does, end to end](#what-it-does-end-to-end) designs it, and
step 3 writes the CDK project.

## Architecture at a glance

**Where everything runs.** Your computer only runs the script, sends calls and prints the answer. The agent, its tools
and the files it writes all live inside one microVM in AWS, created for your session:

![Architecture: aws_builder_agent.py on your computer; in AWS the IAM role, the AgentCore control plane, the AWS Agent Toolkit skills, Amazon Bedrock and one microVM holding the agent, its filesystem and shell tools and the generated project](images/architecture.svg)

**Who does each step.** Some steps are plain calls your script makes (IAM, control plane, `ExecuteCommand`; no model
involved). Two steps are done by the agent (`invoke_harness`):

![Flow: script steps on the left, the two agent turns (design and scaffold) on the right, with one session ID covering steps 2 to 4](images/flow.svg)

- **Your script** (`aws_builder_agent.py`) creates the role and the harness, sends the two prompts, lists the files and
  cleans up. It contains no agent logic.
- **The harness** is the agent. It runs inside the session's microVM and calls Claude Haiku 4.5 on Amazon Bedrock.
- **AWS Skills** (`awsSkills`) are AWS Agent Toolkit bundles, selected by path, that give the agent AWS expertise.
- **The built-in filesystem and shell tools** let the agent write the project to `/tmp/url-shortener`.
- **The IAM role** (`HarnessExecutionRole`) is what the harness runs as. The script creates it unless you pass `--role-arn`.

## How AWS Skills power this agent

```python
control.create_harness(
    harnessName=name,
    executionRoleArn=role_arn,
    # ── This one parameter is what makes it an AWS expert ──
    skills=[{"awsSkills": {"paths": ["core-skills/aws-serverless", "core-skills/aws-cdk"]}}],
    systemPrompt=[{"text": "You are a senior AWS solutions engineer..."}],
)
```

`awsSkills` selects bundles from the AWS Agent Toolkit. See
[13-aws-skills](../../01-advanced-examples/13-aws-skills) for every selection
mode (all / glob / specific / mixed).

## What it does, end to end

Nothing here needs your input once the script starts. I have not timed this sample end to end.

| Step | Who | What happens | You should see |
|---|---|---|---|
| 0 | Script (IAM) | Create `HarnessExecutionRole`, wait 10 seconds for IAM to propagate (skipped with `--role-arn`) | `Step 0: IAM execution role` |
| 1 | Script (control plane) | `create_harness` named `AwsBuilder_<8 hex>` with `awsSkills` and a builder system prompt, poll until `READY`, then make one session ID | `Harness ID`, `Harness status: READY`, `Session ID` |
| 2 | **Agent** (`invoke_harness`) | Turn 1: designs a serverless URL shortener (API Gateway + Lambda + DynamoDB) | Streamed design text |
| 3 | **Agent** (`invoke_harness`) | Turn 2, same session: writes a TypeScript CDK project to `/tmp/url-shortener` | `[Tool: ...]` lines, then the list of files it created |
| 4 | Script (`ExecuteCommand`) | `find /tmp/url-shortener -type f \| head -40` on the microVM | A list of the project files |
| — | Script | Delete the harness, and the IAM role if this run created it (skipped with `--skip-cleanup`) | `Deleted harness: ...` |

## Sample Prompts

**Brief (default)**: "Design a minimal serverless URL shortener on AWS: API Gateway + Lambda + DynamoDB..."
**Expected Behavior**: The agent designs the architecture, then scaffolds a TypeScript CDK app with handler files, README, and package.json under `/tmp/url-shortener`.

**Brief (`-m`)**: "Design and scaffold a CDK app for an S3 + Lambda thumbnail pipeline."
**Expected Behavior**: Same design → scaffold flow for a different serverless use case, drawing on the loaded AWS Skills.

## Key Concepts

**The skill is the difference**: Without `awsSkills`, a small model gives generic answers. With it, the agent applies real AWS best practices and current patterns.

**Multi-turn, one VM**: Design and scaffold run in the same `session_id`, so files from the scaffold step persist and can be inspected.

**Agent acts, not just talks**: The harness's default filesystem + shell tools let the agent write runnable code, not placeholders.

## Clean Up

```python
control.delete_harness(harnessId=harness_id)
from utils.iam import delete_harness_role
delete_harness_role()
```

The script deletes the harness on exit (pass `--skip-cleanup` to keep it).

## Set up your environment (Python venv, profile, region, account)

Do these steps in **every new terminal**.

**1. Go to this folder and start the virtual environment.** The venv lives at the repo root (`.venv`, Python 3.13),
four folders up from here:

```bash
cd ~/agentcore-samples/01-features/01-harness/02-use-cases/03-aws-builder-agent
source ../../../../.venv/bin/activate
python --version                                         # Python 3.13.x
python -c "import boto3; print(boto3.__version__)"       # must be 1.43.32 or newer
```

Your prompt should now start with `(.venv)`. Leave the venv later with `deactivate`.

boto3 **1.43.32** is the first release that knows the `awsSkills` skill source. On an older version the script stops
before creating anything with `ParamValidationError: Unknown parameter in skills[0]: "awsSkills"`. If `.venv` does not
exist, or boto3 is too old, install the requirements from the repo root. Use `python -m pip`, not bare `pip`, so the
packages go into the same Python that runs the script:

```bash
cd ~/agentcore-samples
python3.13 -m venv .venv && source .venv/bin/activate
python -m pip install -r 01-features/01-harness/requirements.txt
cd 01-features/01-harness/02-use-cases/03-aws-builder-agent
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
`aws sso login --profile "$AWS_PROFILE"` if you use SSO). Your identity needs permission to create IAM roles and
AgentCore harnesses, because the script creates both.

## Running the Python Scripts

First do [Set up your environment](#set-up-your-environment-python-venv-profile-region-account), then run these from
this folder with the venv active:

```bash
python -m pip install -r ../../requirements.txt
```

```bash
# Build the default serverless URL-shortener agent
python aws_builder_agent.py

# Give it your own brief
python aws_builder_agent.py \
    -m "Design and scaffold a CDK app for an S3 + Lambda thumbnail pipeline."

# Narrow the AWS Skills the agent loads
python aws_builder_agent.py --skill-paths core-skills/aws-cdk core-skills/aws-serverless
```

The script has six flags:

| Flag | What it does |
|---|---|
| `-m`, `--message` | Replace the design brief. The scaffold step still follows automatically. |
| `--skill-paths PATH ...` | AWS skill paths to load (default: `core-skills/aws-serverless core-skills/aws-cdk`). |
| `--model MODEL_ID` | Bedrock model ID (default: `global.anthropic.claude-haiku-4-5-20251001-v1:0`). |
| `--role-arn ARN` | Use an existing IAM execution role instead of creating one. The script then never deletes it. |
| `--skip-cleanup` | Keep the harness (and the role, if the script created it) after the demo. |
| `--raw-events` | Print the raw JSON streaming events instead of formatted text. |

The generated project lives on the agent's microVM, not on your computer. Step 4 prints its file list; nothing is
downloaded. With `--skip-cleanup` the harness and IAM role stay in your account until you delete them (see
[Clean Up](#clean-up)).
