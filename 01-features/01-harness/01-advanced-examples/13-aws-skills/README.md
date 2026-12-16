# AWS Skills

| Information         | Details                                                                  |
|:--------------------|:-------------------------------------------------------------------------|
| Tutorial type       | Advanced Example                                                         |
| Agent type          | AWS engineering assistant                                                |
| Agentic Framework   | None (direct boto3)                                                      |
| LLM model           | Anthropic Claude Haiku 4.5                                               |
| Tutorial components | AgentCore harness — `skills` parameter, native `awsSkills` source        |
| Example complexity  | Intermediate                                                             |

## Architecture at a glance

![Architecture: aws_skills.py on your computer selects AWS Skills; the harness resource stores the selection; the AWS Skills baked into the harness runtime image are enabled in the microVM, where the agent reads them with its built-in tools](images/architecture.svg)

**Where skills live.** AWS Skills are curated bundles from the
[AWS Agent Toolkit](https://github.com/aws/agent-toolkit-for-aws), baked into the **harness runtime image** by AWS.
They are not on your computer, and the script never uploads or installs anything. The on-VM file path is managed by
the service and is not documented in this sample.

**How they load.**

1. `aws_skills.py` calls `create_harness(skills=[...])`. The `skills` value is only a **selection**: a list of paths
   such as `core-skills/*`. Nothing is copied.
2. The harness resource stores that selection. Set on the resource, it applies to every invocation. Passed to
   `invoke_harness`, it applies to that one call.
3. When the harness starts, the runtime **enables just the skills you selected** from the image. This is why a
   harness with AWS Skills takes about 2–3 minutes to reach `READY`.
4. On `invoke_harness`, the managed agent loop reads the enabled skill files with its built-in tools (fs, shell),
   calls the model on Amazon Bedrock (Claude Haiku 4.5), and uses what the skill teaches. The answer streams back to
   the script.

**Other sources.** Each entry in the `skills` list uses exactly one source: `awsSkills` (this sample, zero install),
or `path`, `s3` or `git` for your own custom skills. Custom skills are installed or pointed to by you; see
[05-agent-skills](../05-agent-skills).

## Set up your environment (Python venv, profile, region, account)

This sample is a Python script (`aws_skills.py`, using boto3), so it needs the repo's Python virtual environment. It
does **not** use the `agentcore` CLI. Do these steps in **every new terminal**.

**1. Go to this folder and start the virtual environment.** The venv lives at the repo root (`.venv`, Python 3.13),
four folders up from here:

```bash
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/13-aws-skills
source ../../../../.venv/bin/activate
python --version                                         # Python 3.13.x
python -c "import boto3; print(boto3.__version__)"       # must be 1.43.32 or newer
```

Your prompt should now start with `(agentcore-samples)` or `(.venv)`. Leave the venv later with `deactivate`.

If `.venv` does not exist, create it from the repo root and install the requirements:

```bash
cd ~/agentcore-samples
python3 -m venv .venv && source .venv/bin/activate
pip install -r 01-features/01-harness/requirements.txt
cd 01-features/01-harness/01-advanced-examples/13-aws-skills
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
`aws sso login --profile "$AWS_PROFILE"` if you use SSO). The script reads `AWS_DEFAULT_REGION` first, then
`AWS_REGION`, and uses `AWS_PROFILE` through boto3.

## Overview

Give a harness agent native **AWS Skills** — curated capability bundles from the
[AWS Agent Toolkit](https://github.com/aws/agent-toolkit-for-aws) that are baked
into the harness runtime image. You enable them declaratively in the `skills`
parameter; there is nothing to install on the VM.

This is the zero-install counterpart to [05-agent-skills](../05-agent-skills),
which hand-installs custom skills onto the VM with `npx`.

## What are AWS Skills?

Skills bundle instructions, reference docs, and code templates for a specific AWS
domain (serverless, CloudFormation, observability, cost management, ...). They are
especially valuable with smaller/cheaper models that don't carry deep AWS
knowledge — the skill supplies the patterns the model needs.

Each entry in the `skills` array is a union; the `awsSkills` member selects skills
from the toolkit:

```python
# Enable every AWS Skill
skills=[{"awsSkills": {}}]

# Enable a whole category by glob
skills=[{"awsSkills": {"paths": ["core-skills/*"]}}]

# Enable one specific skill
skills=[{"awsSkills": {"paths": [
    "specialized-skills/operations-skills/troubleshooting-application-failures"]}}]

# Mix multiple AWS Skill selections (and other skill sources)
skills=[
    {"awsSkills": {"paths": ["core-skills/aws-serverless"]}},
    {"awsSkills": {"paths": ["core-skills/aws-cdk"]}},
]
```

`core-skills/*` includes domains like `amazon-bedrock`, `aws-cdk`,
`aws-serverless` (Lambda, API Gateway, Step Functions, SAM), `aws-observability`,
`aws-billing-and-cost-management`, and the language SDK usage skills. Skills can be
set on the harness resource (so they apply to every invocation) or passed per
`invoke_harness` call.

Each `skills` entry is a *tagged union*, so set exactly one of `path`, `s3`, `git`
or `awsSkills` per entry — combining two in one entry is rejected before the call
is sent. To use several sources, add one entry each, as `--mode mixed` does.

`paths` accepts `*` as a wildcard; `?` and character classes such as `[abc]` are
not part of the accepted pattern.

## Prerequisites

- **AWS credentials** for a region where AgentCore Harness is available, and
  **model access** to `global.anthropic.claude-haiku-4-5-20251001-v1:0` (or pass
  another model with `--model`).
- **boto3 ≥ 1.43.32** — the first release whose `bedrock-agentcore` model knows
  the `awsSkills` skill source. On anything older this sample fails with
  `ParamValidationError: Unknown parameter in skills[0]: "awsSkills"`.
  `../../requirements.txt` already pins this floor.
- The script creates the shared `HarnessExecutionRole` and deletes it again on
  exit, unless you pass `--role-arn` (a role you supply is never deleted).

## Sample Prompts

**Prompt** (`--mode glob`, default): "What AWS skills do you have available? Give a short bulleted summary by category."
**Expected Behavior**: Agent lists the `core-skills/*` it loaded, grouped by category.

**Prompt** (`--mode mixed`): "Design a Step Functions state machine for order processing and outline the CDK stack."
**Expected Behavior**: Agent draws on the `aws-serverless` and `aws-cdk` skills to propose a design.

## Key Concepts

**Zero install**: Unlike custom skills, AWS Skills require no `npx`/VM step — set them on the harness and they're ready on first invocation.

**Selection modes**: `--mode all | glob | specific | mixed` map to the four `awsSkills` shapes above.

**Resource vs. per-call**: This sample sets skills at create time. You can also pass `skills=` on `invoke_harness` to apply them to a single call.

## Clean Up

```python
control.delete_harness(harnessId=harness_id)
from utils.iam import delete_harness_role
delete_harness_role()
```

The script deletes the harness automatically on exit (pass `--skip-cleanup` to keep it).

## Running the Python Scripts

First [set up your environment](#set-up-your-environment-python-venv-profile-region-account) (venv active, profile and
region set). Then, from this folder:

```bash
# Default — enable core-skills/* and summarize
python aws_skills.py

# Enable every AWS Skill
python aws_skills.py --mode all

# One named skill
python aws_skills.py --mode specific \
    --skill-path specialized-skills/operations-skills/troubleshooting-application-failures

# Combine serverless + CDK skills with a build task
python aws_skills.py --mode mixed \
    -m "Design a Step Functions state machine for order processing and outline the CDK stack."

# Reuse an existing execution role (it is then left in place on cleanup)
python aws_skills.py --role-arn arn:aws:iam::111122223333:role/MyHarnessRole

# Print the raw streaming events instead of just the assistant text
python aws_skills.py --raw-events

# Keep the harness after the demo
python aws_skills.py --skip-cleanup
```

A harness that enables AWS Skills takes roughly **2–3 minutes** to reach `READY`
while the runtime loads them, so expect a wait on `Step 1` before the agent
replies. `python aws_skills.py --help` lists every option.
