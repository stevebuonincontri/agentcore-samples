# Async Step Functions with AgentCore Harness

| Information         | Details                                                         |
|:--------------------|:----------------------------------------------------------------|
| Tutorial type       | Advanced Example                                                |
| Agent type          | Weather search assistant with async orchestration               |
| Agentic Framework   | AWS Step Functions + AgentCore Harness                          |
| LLM model           | Anthropic Claude Haiku 4.5                                      |
| Tutorial components | Step Functions, DynamoDB, Harness with MCP tools, CloudFormation|
| Example complexity  | Advanced                                                        |

## Overview

Build serverless, event-driven AI workflows using AWS Step Functions to orchestrate AgentCore harness invocations.

This example demonstrates:
- **Step Functions** orchestration (no Lambda needed for JSON parsing)
- **AgentCore Harness** with MCP tools for real-time web search
- **JSON extraction** from agent markdown responses
- **DynamoDB** storage with city-based queries

## Architecture

The whole workflow is one **AWS Step Functions state machine** named `WeatherWorkflow`. Step Functions is a
service that runs a series of steps (called *states*) in order, passes data from one step to the next, retries
failures, and records every run. There is **no Lambda function and no Python**: every step below is configured in
`cloudformation.yaml`.

**Why "async"?** Starting an execution returns immediately with an Execution ARN. The agent then works in the
background (a web search can take a minute or more), and `test_workflow.sh` polls until the execution finishes.

### The diagram (numbers match the table below)

```mermaid
flowchart TD
    START(["You start an execution<br/>input: city and date"]) --> S1

    S1["① InvokeHarness<br/>ask the agent for the weather"]
    S1 <-->|"agent searches the web"| EXA["Exa MCP server<br/>mcp.exa.ai/mcp"]
    S1 -->|"agent replied"| S2
    S1 -->|"call failed after retries"| F1

    S2["② ExtractJson<br/>cut the JSON out of the reply"] --> S3
    S3{"③ CheckJsonFound<br/>is there any JSON?"}
    S3 -->|"yes"| S4
    S3 -->|"no"| F2

    S4["④ ParseJson<br/>turn the text into real JSON"] --> S5
    S5[("⑤ StoreToDynamoDB<br/>table weather-data")] --> DONE(["Execution SUCCEEDED"])

    F1["✗ HandleError<br/>FAILED: HarnessInvocationFailed"]
    F2["✗ HandleUnparseableResponse<br/>FAILED: AgentResponseNotJson"]
```

Read it top to bottom: the happy path is ① → ② → ③ → ④ → ⑤. The two boxes marked ✗ are the only other ways out.

### What each step does

| # | Step (state name) | Type | What it does | Data after this step |
|:-:|:--|:--|:--|:--|
| ① | **InvokeHarness** | Task (calls AgentCore directly) | Sends the prompt "Get weather forecast for {city} on {date}…" to the harness `WeatherHarness` (Claude Haiku 4.5). The harness uses its Exa MCP search tool and replies with text that contains a JSON object. Each attempt may take up to **300 s**. | The original `city` and `date`, plus `harnessOutput` (the agent's full reply) |
| ② | **ExtractJson** | Pass (JSONata) | The reply may be bare JSON, a sentence followed by JSON, or JSON inside a code fence. A regex takes everything from the first `{` to the last `}`. If there is none, it produces an empty string. | `city`, `date`, `jsonText` (the extracted text, or empty) |
| ③ | **CheckJsonFound** | Choice | Looks at `jsonText`. Not empty: continue to ④. Empty: go to the `AgentResponseNotJson` failure. | unchanged |
| ④ | **ParseJson** | Pass (JSONata) | Runs `$parse()` to turn the text into a real JSON object (`id`, `timestamp`, `temperature_c`, …). | `city`, `date`, `parsed` (the weather object) |
| ⑤ | **StoreToDynamoDB** | Task (calls DynamoDB directly) | Writes one item to `weather-data` using the fields in `parsed`, plus your original input as `input_city` and `input_date`. This is the last step. | Execution ends as `SUCCEEDED` |
| ✗ | **HandleError** | Fail | Reached only if ① still fails after its retries. Ends the execution as `FAILED` (`HarnessInvocationFailed`). Nothing is written. | n/a |
| ✗ | **HandleUnparseableResponse** | Fail | Reached only if ③ found no JSON. Ends the execution as `FAILED` (`AgentResponseNotJson`). Nothing is written. | n/a |

### How step ① handles errors

| Kind of error | What happens |
|:--|:--|
| Your fault: access denied, validation, resource not found, runtime client error | **No retry.** Fails straight away, because trying again cannot fix it (and would be billed again) |
| Temporary: timeout or other task failure | **Retried up to 3 times**, waiting 2 s, then 4 s, then 8 s |
| Still failing after the retries | Goes to **HandleError**, and the execution shows as `FAILED` (never as a false success) |

To watch a run step by step, open the **Step Functions console → WeatherWorkflow → your execution**. It draws this
same graph and shows the input and output of each numbered step.

## Environment: what must be on or off

| | This sample |
|:--|:--|
| **Python virtual environment** | **OFF.** Run `deactivate` first. Nothing here uses Python or `boto3` |
| AgentCore CLI (`agentcore`) / Node | Not used |
| What it uses | Bash scripts, **AWS CLI v2**, **jq**, and CloudFormation |
| AWS credentials | Loaded from `00-getting-started/.env` (`AWS_PROFILE`, region) |

This differs from the other harness samples, which run a Python script inside the `.venv` (or use the AgentCore CLI).
Here the scripts talk to AWS only through the `aws` command, so the virtual environment is not needed and keeping it off
avoids mixing it up with the CLI tools.

## Load your AWS profile

The scripts use whatever AWS profile and region are active in your terminal, so load them **before** you run
anything. You can do this from this folder (`06-async-step-function`) without changing directory:

```bash
# Load AWS_PROFILE and the region from the repo's .env file (4 folders up)
set -a; source ../../../../00-getting-started/.env; set +a

# Confirm it worked: should print your profile, region and AWS account id
echo "Profile: $AWS_PROFILE  Region: $AWS_DEFAULT_REGION"
aws sts get-caller-identity --query Account --output text
```

- First time only: create the file with
  `cp ../../../../00-getting-started/.env.example ../../../../00-getting-started/.env`, then edit `AWS_PROFILE` and the
  region to match your account. It holds no secrets; your keys stay in `~/.aws/credentials` under that profile name.
- Do this in **every new terminal**. The setting only lasts for that terminal window.
- `deploy.sh` reads the region from `AWS_DEFAULT_REGION`, then `AWS_REGION`, so loading the file also picks where the
  stack is deployed.

## Prerequisites

- **AWS credentials** with permission to create CloudFormation stacks, IAM roles,
  DynamoDB tables, Step Functions state machines and AgentCore harnesses. The
  deploy uses `--capabilities CAPABILITY_NAMED_IAM` because the roles are named.
- **[jq](https://jqlang.github.io/jq/)** — all three scripts use it to read
  `deployment_info.json` and the sample inputs.
- **AWS CLI v2**, configured for a region where AgentCore Harness is available.
  `deploy.sh` honours `AWS_DEFAULT_REGION`, then `AWS_REGION`, then your
  configured default, falling back to `us-west-2`.
- **Model access** to `global.anthropic.claude-haiku-4-5-20251001-v1:0` in that
  region.

## Quick Start

### 0. Set up your terminal (every new terminal)

Run these in order. They work from any starting folder.

```bash
# 1. Turn the Python virtual environment OFF (this sample does not use it)
deactivate 2>/dev/null

# 2. Load your AWS profile and region
cd ~/agentcore-samples/00-getting-started
set -a; source .env; set +a            # sets AWS_PROFILE and AWS_DEFAULT_REGION

# 3. Go to this sample's folder
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/06-async-step-function

# 4. Check your credentials and tools (prints your account id and the jq version)
aws sts get-caller-identity --query Account --output text
jq --version
```

If `00-getting-started/.env` does not exist yet, create it:
`cp ~/agentcore-samples/00-getting-started/.env.example ~/agentcore-samples/00-getting-started/.env`, then edit the
profile and region. Your prompt should **not** show `(.venv)`.

### 1. Deploy
```bash
./deploy.sh
```

This takes a few minutes. It deploys one CloudFormation stack, `weather-workflow-stack`, and writes
`deployment_info.json` (used by the other two scripts; it is gitignored). The stack creates:

| Resource | Name |
|:--|:--|
| AgentCore harness (Haiku 4.5, Exa MCP tool `exa_search`) | `WeatherHarness` |
| Step Functions state machine | `WeatherWorkflow` |
| DynamoDB table (PK: id, SK: timestamp, GSI: city-index) | `weather-data` |
| IAM roles | `WeatherHarness-ExecutionRole`, `WeatherWorkflow-ExecutionRole` |
| CloudWatch log group (7-day retention) | `/aws/stepfunctions/WeatherWorkflow` |

You should see `✓ Deployment Complete!` with the harness id, table and state machine. **These resources stay in your
AWS account, and cost money, until you run `./cleanup.sh` (step 4).**

### 2. Test

**Interactive mode** (prompts for city/date):
```bash
./test_workflow.sh
```

**Use sample data** (runs the first three entries of `example_inputs.json`: New York, Tokyo, London):
```bash
./test_workflow.sh --use-samples
```

Each run prints its Execution ARN, waits, then prints `✓ Success` (or the error and cause if it fails), and finally
shows up to five rows from DynamoDB. A run usually takes under a few minutes; the script waits up to about 20 minutes
before giving up, because a slow run can retry up to 3 times.

**Manual execution**:
```bash
aws stepfunctions start-execution \
  --state-machine-arn $(jq -r '.stateMachineArn' deployment_info.json) \
  --input '{"city":"Tokyo","date":"2024-12-25"}'
```

### 3. Query Results

```bash
# All results
aws dynamodb scan --table-name weather-data

# Specific city
aws dynamodb query --table-name weather-data \
  --index-name city-index \
  --key-condition-expression "city = :city" \
  --expression-attribute-values '{":city":{"S":"Tokyo"}}'
```

### 4. Clean Up
```bash
./cleanup.sh
```

It asks `Delete all resources? [y/N]`; type `y`. If the table has items it also offers to delete them first (faster).
Then it deletes the whole stack (harness, state machine, table, roles, log group) and removes `deployment_info.json`.
You should see `✓ Stack deleted` and `✓ Cleanup Complete!`.

## Troubleshooting

| Message or symptom | Fix |
|:--|:--|
| `deployment_info.json not found` | Run `./deploy.sh` first, from this folder. |
| `jq: command not found` | Install jq (`brew install jq` on macOS). |
| `permission denied: ./deploy.sh` | `chmod +x deploy.sh test_workflow.sh cleanup.sh` |
| `Unable to locate credentials` or `InvalidClientTokenId` | The AWS profile is not loaded. Repeat step 0.2, then check `echo $AWS_PROFILE`. |
| `AccessDenied` creating the stack | Your credentials need permission for CloudFormation, IAM (named roles), DynamoDB, Step Functions and AgentCore. |
| Deploy fails on the harness | Use a region where AgentCore Harness is available, and enable Claude Haiku 4.5 in Bedrock model access. |
| Execution `FAILED` with `HarnessInvocationFailed` | The harness call failed. Open the execution in the Step Functions console and read the `InvokeHarness` error. |
| Execution `FAILED` with `AgentResponseNotJson` | The model answered without a JSON object. Run the test again. |
| DynamoDB scan returns nothing | The execution has not finished or it failed. Check its status first. |
| `Stack deletion did not complete` | Open CloudFormation in the AWS Console, find `weather-workflow-stack` and read the failed resource. |

## Key Features

✅ **No Lambda required** - JSON parsing with JSONata inside Step Functions  
✅ **MCP integration** - Exa search for real-time data  
✅ **Error handling** - 3x retry with exponential backoff on transient errors;
caller-fault errors (access denied, validation) fail fast, and a failed
invocation ends the execution as `FAILED` rather than reporting success  
✅ **Structured storage** - DynamoDB with city GSI  
✅ **Cost effective** - ~$0.27 per 1000 executions  

## How JSON Extraction Works

Step Functions extracts the JSON object from the agent's reply without Lambda,
using a JSONata regex match in a `Pass` state:

```json
{
  "Type": "Pass",
  "QueryLanguage": "JSONata",
  "Output": {
    "jsonText": "{% $match($states.input....Text, /\\{[\\s\\S]*\\}/).match %}"
  }
}
```

The pattern is greedy from the first `{` to the last `}`, so all three shapes a
model realistically returns work:

| Agent reply                                  | Extracted            |
|:---------------------------------------------|:---------------------|
| `{"city":"Tokyo",...}`                       | the whole object     |
| `Here's the weather: {"city":"Tokyo",...}`    | the whole object     |
| ` ```json\n{"city":"Tokyo",...}\n``` `       | the whole object     |

Nested objects survive too — `{"city":"Tokyo","detail":{"wind_kph":5}}` is
matched intact.

A `Choice` state then checks whether anything was matched at all. If the reply
contained no JSON object, the execution ends in the `AgentResponseNotJson`
`Fail` state rather than continuing with empty data.

`ParseJson` turns the matched text into real JSON with `$parse()`, and
`StoreToDynamoDB` writes the fields.

## DynamoDB Schema

```
Table: weather-data
├─ id (String, PK) - UUID
├─ timestamp (String, SK) - Unix timestamp
├─ city (String) - City name
├─ date (String) - Query date
├─ temperature_c (Number)
├─ temperature_f (Number)
├─ conditions (String)
├─ input_city (String) - Original input
└─ input_date (String) - Original input

GSI: city-index
├─ city (String, PK)
└─ timestamp (String, SK)
```

## Use Cases

- **Scheduled updates** - EventBridge cron triggers
- **Multi-city monitoring** - Parallel execution with Map state
- **Historical analysis** - Query trends by city/date
- **Alert system** - SNS notifications on conditions
- **Data pipeline** - Feed to QuickSight/S3
