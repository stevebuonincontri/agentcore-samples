# S3 Filesystem Mount

| Information         | Details                                                                  |
|:--------------------|:-------------------------------------------------------------------------|
| Tutorial type       | Advanced Example                                                         |
| Agent type          | Assistant with persistent storage                                        |
| Agentic Framework   | None (direct boto3)                                                      |
| LLM model           | Anthropic Claude Haiku 4.5                                               |
| Tutorial components | AgentCore harness — `filesystemConfigurations`, S3 Files access point    |
| Example complexity  | Intermediate                                                             |

## Architecture at a glance

![Architecture: s3_filesystem.py on your computer creates a VPC-mode harness with a filesystemConfiguration; each invoke gets a fresh microVM in the VPC that mounts the S3 Files access point at /mnt/data via NFS through a mount target; Session A writes a file to /mnt/data and the session ends, but Session B — a brand-new microVM — mounts the same access point and reads the file back, proving the data lives in S3, not on the ephemeral VM disk](images/architecture.svg)

**The persistence boundary.** Each session gets a fresh microVM with an ephemeral disk — anything written there is gone when the session ends. The S3-backed `/mnt/data` path crosses that boundary: Session A writes a file; Session B (a completely new VM) reads it back unchanged.

**How the mount works.** The harness runs in VPC network mode so the microVM can reach the access point's **mount target** over NFS (port 2049). The harness configuration carries both a `networkConfiguration` (which subnets/security groups) and a `filesystemConfigurations` entry (which access point ARN, which mount path).

**IAM scope.** The two permissions the runtime validates at create time (`GetAccessPoint`, `ListMountTargets`) must stay unscoped — `ListMountTargets` is authorized against the file system ID, so scoping it to the access point ARN denies it. The mount-time permissions (`ClientMount`, `ClientWrite`) are scoped to the single access point with an `AccessPointArn` condition.

## Quick start: do these steps in order

Run everything from this folder, in this order. Do not skip step 2: the scripts need a **real** S3 Files access point,
subnet and security group, and the example IDs shown later in this README (`fs-abc`, `subnet-0abc1234`, ...) are
placeholders that the API rejects.

**Step 1. Set up your terminal** (every new terminal). Details:
[Set up your environment](#set-up-your-environment-python-venv-profile-region-account).

```bash
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/14-s3-filesystem
source ../../../../.venv/bin/activate
set -a; source ~/agentcore-samples/00-getting-started/.env; set +a
echo "Profile: $AWS_PROFILE"; echo "Region: $AWS_REGION"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"; echo "Account: $AWS_ACCOUNT_ID"
```

**Step 2. Create the prerequisites, only if you don't already have them.** Do you already have an S3 Files access point
(on a versioned bucket) **and** a private subnet with NAT egress and a security group that allows NFS port 2049?

- **No (most people): let the script build everything for you.** It creates the VPC, subnets, NAT gateway, versioned
  bucket, S3 Files file system, access point, mount targets and security group. You create nothing by hand.

  ```bash
  python provision_s3_filesystem.py --dry-run --create-vpc    # optional: preview, creates nothing
  python provision_s3_filesystem.py --create-vpc              # takes a few minutes
  ```

  At the end it prints a ready-to-paste `python s3_filesystem.py ...` command containing your real access point ARN,
  subnet IDs and security group IDs. **Copy that command for step 3.** It also writes `provision_state.json`, which is
  how teardown knows what to delete. The NAT gateway bills hourly until you tear it down (step 4).

  If you already have a suitable VPC with private subnets but no access point, leave out `--create-vpc`; the script
  then discovers your private subnets with NAT egress by itself. If it reports that it found none, use `--create-vpc`.

- **Yes:** skip this step and use your own access point ARN, subnet IDs and security group IDs in step 3.

**Step 3. Run the demo.** Paste the command the provisioner printed (or use your own IDs):

```bash
python s3_filesystem.py \
    --access-point-arn <real access point ARN> \
    --subnet-ids <real subnet id> \
    --security-group-ids <real security group id>
```

Creating the VPC-mode harness with the S3 mount can take **15-20 minutes** (about 16 in testing) before it is `READY`; the script waits up to 30 minutes, so don't interrupt it. Session A writes a file under `/mnt/data`,
session B (a new microVM) reads it back. Optionally run the wiki use case with the same three flags:
`python s3_llm_wiki.py ...` (see [Running the Python Scripts](#running-the-python-scripts)).

**Step 4. Clean up when you are done.** The demo script deletes its own harness and role on exit. To remove what step 2
created, run the teardown (skip this if you used your own resources):

```bash
python provision_s3_filesystem.py --teardown
```

Run it a **second time about an hour later** to remove the security group, which AgentCore holds until it releases the
harness's network interfaces (the first run deletes everything that bills and tells you if anything is left).

## Overview

A harness session runs in an isolated microVM with an **ephemeral** disk — when
the session ends, anything written to the VM is gone. Mount an **S3 Files access
point** into the VM and the agent gets a normal POSIX path (e.g. `/mnt/data`)
backed by S3, so artifacts persist past the session and are shared across
sessions.

## What's in this folder

| File | What it shows |
|---|---|
| [`s3_filesystem.py`](s3_filesystem.py) | **The mechanism.** Session A writes a file under the mount; Session B (a brand-new microVM) reads it back — only possible because the file lives in S3, not on the VM disk. |
| [`s3_llm_wiki.py`](s3_llm_wiki.py) | **The use case: a persistent LLM wiki.** The agent builds and maintains a compounding markdown wiki on the S3 mount across sessions (ingest → query → lint). |
| [`provision_s3_filesystem.py`](provision_s3_filesystem.py) | **Optional setup.** Creates the prerequisites below (bucket, file system, access point, mount targets) and prints the command line to paste into either script. `--teardown` removes exactly what it created. |

The first script proves the persistence boundary; the second shows *why you'd
want it*. Both mount an **existing** access point — if you don't have one yet,
[`provision_s3_filesystem.py`](provision_s3_filesystem.py) will make one.

## Configuration

An S3 Files mount requires the harness to run in **VPC network mode** — the
microVM reaches the access point's mount target over your VPC. So the
environment carries both a `networkConfiguration` and the `filesystemConfigurations`:

```python
environment={
    "agentCoreRuntimeEnvironment": {
        "networkConfiguration": {
            "networkMode": "VPC",
            "networkModeConfig": {
                "subnets": ["subnet-0abc1234"],
                "securityGroups": ["sg-0def5678"],
            },
        },
        "filesystemConfigurations": [
            {
                "s3FilesAccessPoint": {
                    "accessPointArn": "arn:aws:s3files:us-west-2:111122223333:file-system/fs-abc/access-point/fsap-def",
                    "mountPath": "/mnt/data",
                }
            }
        ],
    }
}
```

`mountPath` must look like `/mnt/<name>`. The execution role must be allowed to
mount the access point — when this script creates the role, it attaches the
required `s3files` permissions for you: `s3files:GetAccessPoint` **and
`s3files:ListMountTargets`** (the runtime validates both at create time, so they
stay unscoped — omitting `ListMountTargets` puts the harness straight into
`CREATE_FAILED`) plus `s3files:ClientMount` and `s3files:ClientWrite` (scoped to
the file system with an `AccessPointArn` condition, used when the microVM mounts
the access point).

## Prerequisites

- An **S3 Files access point** backed by a **versioned** bucket, with a **mount
  target** in the subnet you pass. Its ARN looks like:
  `arn:aws:s3files:<region>:<account>:file-system/fs-xxxx/access-point/fsap-xxxx`
  Bucket **versioning is required** — `CreateFileSystem` rejects an unversioned
  bucket with `Your bucket must have versioning enabled to create a file system.`
- The **subnet(s) and security group(s)** that reach the mount target. The Harness
  must be in the **same VPC** as the mount target, the subnet(s) you pass must be
  in an **Availability Zone that has a mount target**, and the security group(s)
  must allow **NFS (port 2049)** between the Harness and the mount target (a
  self-referencing security group is the simplest setup).
- **Use private subnets with egress** (a route to a NAT gateway). VPC-mode
  Harnesses run in private networking; public subnets do not give the microVM the
  connectivity it needs and the invoke will fail. See
  [Configure AgentCore for VPC](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-vpc.html).
- **AWS credentials** for a region where AgentCore Harness is available, and
  **model access** to `global.anthropic.claude-haiku-4-5-20251001-v1:0` (or pass
  another model with `--model`).
- If you bring your own execution role (`--role-arn`), it must already have the
  `s3files` mount permissions above. A role you supply is never deleted on
  cleanup; the shared `HarnessExecutionRole` this script creates itself is.

Creating the harness in VPC mode takes noticeably longer than the default network
mode — expect **15-20 minutes** of `CREATING` (about 16 in testing) before it reports `READY`, so
the wait doesn't read as a hang.

## Sample Prompts

**Prompt (Session A)**: "Write a short markdown travel note about Amsterdam to /mnt/data/harness-note.md."
**Expected Behavior**: Agent writes the file under the mounted path and confirms the absolute path.

**Prompt (Session B, fresh VM)**: "Read the file /mnt/data/harness-note.md and show me its contents verbatim."
**Expected Behavior**: Agent reads back the note written in Session A — the S3-backed mount persisted it.

## Key Concepts

**Persistence boundary**: A different `session_id` means a different VM disk. Surviving that boundary is what proves the mount is S3-backed.

**Mount path format**: `mountPath` must match `/mnt/<name>` (validated by the script before the call).

**IAM scope**: The mount permissions (`ClientMount`/`ClientWrite`) are scoped to the single access point with an `AccessPointArn` condition. The two the runtime checks at create time (`GetAccessPoint`, `ListMountTargets`) have to stay on `"*"`: `ListMountTargets` is authorized against the *file system* ID rather than the access point, so scoping it to the access point ARN denies it.

## Alternatives: other ways to persist files across sessions

The mount is not the only way to get data past the end of a session. The other common approach is to give the agent
**tools** that read and write S3 for it: for example `read_file` / `write_file` tools backed by a Lambda function that
calls `get_object` / `put_object` on a bucket. Both approaches keep the data in S3, outside the ephemeral VM disk.

| | S3 mount (this sample) | Lambda read/write tools |
|---|---|---|
| How the agent sees files | A normal folder; its built-in file and shell tools work unchanged | Only through the tools you define |
| Partial edits, append, rename, `grep` across many files | Natural | You build each one as a tool; plain S3 only does whole-object get and put |
| Code the agent runs (`open("/mnt/data/x.csv")`) | Works directly | The agent must fetch the file first |
| Cost per file operation | None beyond the file call itself | One model tool call plus a Lambda invoke each time |
| Network setup | VPC mode, private subnets with NAT egress, NFS port 2049, S3 Files file system and mount targets, versioned bucket | Default network mode; no VPC |
| Control | The agent can touch anything under the mount | Your code can validate paths, enforce size and schema, and log every access |
| Portability | Harness only | Works with any agent framework |
| Size limits | None that matter at this scale | Lambda payload limits (6 MB on a synchronous invoke); larger files need presigned URLs |

**Choose the mount** when the agent works with files like a developer: many linked files, partial edits, `grep`, or
scripts that read the data. The [LLM wiki](#use-case-a-persistent-llm-wiki) below is that case. With tools you would
rebuild each of those operations by hand, and every file access would cost a model round trip.

**Choose Lambda tools** when the agent only needs to save or load a few well-defined things (a report, a state blob),
when you don't want to pay for VPC and NAT plumbing, or when you want a hard gate and audit trail on what the agent
writes.

**A third option:** the harness has a shell tool and an IAM execution role. If you grant the role access to a bucket,
the agent can call S3 directly from the VM with no Lambda. Check that the SDK or CLI you need is in the runtime image
before relying on it.

## Optional: provisioning the prerequisites

Both sample scripts mount an **existing** access point — they don't create
infrastructure, so on a fresh account there is nothing for `--access-point-arn`
to point at. [`provision_s3_filesystem.py`](provision_s3_filesystem.py) closes
that gap:

```bash
# Create the S3 Files layer and print the command line to run the sample with
python provision_s3_filesystem.py

# See what it would do first, without creating anything
python provision_s3_filesystem.py --dry-run

# Delete everything it created
python provision_s3_filesystem.py --teardown
```

It creates a bucket (versioning enabled), the IAM service role S3 Files assumes,
a file system and access point over that bucket, a mount target per subnet, and a
security group allowing NFS 2049. Each resource is written to
`provision_state.json` as it is created, and `--teardown` deletes **only** what is
recorded there — a bucket or VPC you brought yourself is never touched.

**Networking: bring your own by default.** The script does *not* create a VPC. It
looks for private subnets that already have NAT-gateway egress and uses those,
because a NAT gateway bills hourly whether or not you're using it and is the
resource people forget to delete. Pass `--create-vpc` only if the account has no
suitable subnets; it then builds the VPC, subnets, internet gateway and NAT
gateway too, and `--teardown` removes them.

| Flag | What it does |
|---|---|
| `--bucket NAME` | Reuse a bucket you already have. It must have versioning enabled, and it is **never** deleted on teardown. |
| `--prefix PREFIX` | Key prefix the file system is scoped to (default: `harness-sample/`). |
| `--subnet-ids` | Use these subnets instead of discovering private ones with NAT egress. |
| `--security-group-ids` | Use these security groups instead of creating one that allows NFS 2049. |
| `--create-vpc` | Also create a VPC, subnets and a **NAT gateway** (bills hourly). |
| `--dry-run` | Report what would be created, and what was discovered, without creating it. Combine with `--teardown` to preview a deletion. |
| `--teardown` | Delete everything in `provision_state.json`, then remove the file. |

Two things worth knowing about teardown:

- **Expect to run it twice.** AgentCore reclaims the harness microVM's network
  interfaces on its own schedule *after* the harness is deleted — well over an
  hour in testing — and the security group can't be deleted until they're
  released. Rather than make you wait, the first run deletes everything that
  bills, reports the security group as still held, and exits 0. Re-run it later
  and it removes just what's left.
- It is **safe to re-run** as often as you like. Anything already gone is skipped,
  and the state file shrinks as each resource is deleted.

`--teardown --dry-run` lists what would be deleted, and what it would leave alone,
without touching anything.

## Use case: a persistent LLM wiki

[`s3_llm_wiki.py`](s3_llm_wiki.py) turns the S3 mount into a
**persistent, compounding LLM wiki**, following the pattern Andrej Karpathy
describes in [this gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
rather than re-deriving answers from raw documents on every query (classic RAG),
the agent **builds and maintains a markdown wiki once and keeps it current**, so
knowledge becomes a compounding artifact.

> This is a self-maintained markdown wiki on the agent's filesystem — it is
> unrelated to the **Amazon Bedrock Knowledge Bases** feature.

The S3 mount is what makes this possible — the wiki must outlive any single
session and be shared across invocations. Three layers live under the mount:

```
/mnt/wiki/
  sources/   raw, immutable inputs (the agent reads, never edits)
  pages/     LLM-owned markdown: summaries, entity pages, concept pages ([[cross-linked]])
  AGENTS.md  the schema (how the wiki is organized)
  index.md   catalog of pages
  log.md     append-only history
```

Three operations, **each run in its own session** to prove the wiki persists
across the microVM boundary:

- **ingest** — read a raw source and integrate it across the wiki (create/update pages)
- **query** — answer from the wiki, then file the answer back as a new page so explorations compound
- **lint** — health-check: contradictions, stale claims, orphan pages, broken links

Re-run with `--op query` later and the wiki is still there in S3 — the agent
picks up exactly where it left off.

### How it works, step by step

![Sequence diagram: s3_llm_wiki.py runs four sessions (seed, ingest, query, lint). Each one gets a brand-new harness microVM that reads and writes the same /mnt/wiki S3 mount and calls Amazon Bedrock; the microVM is discarded after each session but the wiki stays in S3](images/wiki-sequence.svg)

**How this relates to the read/write example.** [`s3_filesystem.py`](s3_filesystem.py) proves the mechanism with two
sessions: Session A writes one file under `/mnt/data`, and Session B (a new microVM) reads it back. The wiki is that same
mechanism repeated four times with a real task. Every session is a new microVM with an empty local disk, so the only
memory the agent has between sessions is what the earlier sessions wrote to `/mnt/wiki`:

| Session | Reads from the mount | Writes to the mount |
|---|---|---|
| 1. Seed | nothing | `sources/*.md`, `AGENTS.md`, `index.md`, `log.md` |
| 2. Ingest | `AGENTS.md`, `index.md`, `sources/*` | `pages/*.md`, updated `index.md`, appended `log.md` |
| 3. Query | `index.md`, the relevant `pages/*` | a new page holding the answer, appended `log.md` |
| 4. Lint | `pages/*`, `index.md` | nothing (it reports issues) |

The model call goes to Amazon Bedrock in every session; only the files on the mount carry knowledge forward. That is why
a later `--op query` can answer from pages that an earlier run created.

## Clean Up

```python
control.delete_harness(harnessId=harness_id)
from utils.iam import delete_harness_role
delete_harness_role()
```

The script deletes the harness on exit (pass `--skip-cleanup` to keep it). It
**leaves your S3 bucket and access point intact**.

## Set up your environment (Python venv, profile, region, account)

These samples are Python scripts (boto3), so they need the repo's Python virtual environment. They do **not** use the
`agentcore` CLI. Do these steps in **every new terminal**.

**1. Go to this folder and start the virtual environment.** The venv lives at the repo root (`.venv`, Python 3.13),
four folders up from here:

```bash
cd ~/agentcore-samples/01-features/01-harness/01-advanced-examples/14-s3-filesystem
source ../../../../.venv/bin/activate
python --version                                         # Python 3.13.x
python -c "import boto3; print(boto3.__version__)"       # boto3 must import without error
```

Your prompt should now start with `(agentcore-samples)` or `(.venv)`. Leave the venv later with `deactivate`.

If `.venv` does not exist, create it from the repo root and install the requirements:

```bash
cd ~/agentcore-samples
python3 -m venv .venv && source .venv/bin/activate
pip install -r 01-features/01-harness/requirements.txt
cd 01-features/01-harness/01-advanced-examples/14-s3-filesystem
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
echo "Region:  $AWS_REGION"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
echo "Account: $AWS_ACCOUNT_ID"
```

You should see your profile name, a region where AgentCore Harness is available (for example `us-west-2`) and a
12-digit account id. If the account line prints an error, your credentials or SSO session are not valid (run
`aws sso login --profile "$AWS_PROFILE"` if you use SSO).

**The region must match your S3 Files access point.** The access point ARN contains its region
(`arn:aws:s3files:us-west-2:...`), and the harness, subnets and security groups must be in that same region and VPC.
Check them against the account and region printed above.

## Running the Python Scripts

First [set up your environment](#set-up-your-environment-python-venv-profile-region-account) (venv active, profile and
region set), and stay in this folder.

### Step 1 (optional): create the prerequisites with `--create-vpc`

Skip this step only if you already have an S3 Files access point (on a versioned bucket) **and** a private subnet with
NAT egress and a security group that allows NFS port 2049. Otherwise run it first; it builds the VPC, subnets, NAT
gateway, versioned bucket, S3 Files file system, access point, mount targets and security group for you:

```bash
python provision_s3_filesystem.py --dry-run --create-vpc    # optional: preview, creates nothing
python provision_s3_filesystem.py --create-vpc              # creates everything; the NAT gateway bills hourly
```

When it finishes it prints a ready-to-paste `python s3_filesystem.py ...` command with your real access point ARN, subnet
IDs and security group IDs. Use those values in the commands below. If you already have a suitable VPC with private
subnets but no access point, leave out `--create-vpc` and the script finds your private subnets itself. Remove
everything it created later with `python provision_s3_filesystem.py --teardown` (see
[Quick start, step 4](#quick-start-do-these-steps-in-order)).

> **The `<...>` values in the commands below are markers, not real IDs.** Replace them with the values printed above,
> or with your own. Both scripts check this before creating anything: a malformed ARN or the old example IDs (`fs-abc`,
> `subnet-0abc1234`, `sg-0def5678`) stops the script immediately and points you back to the provisioner.

### Step 2: run the scripts

```bash
pip install -r ../../requirements.txt     # only if the venv was just created
```

```bash
# 1) The mechanism — prove persistence across sessions
python s3_filesystem.py \
    --access-point-arn <ACCESS_POINT_ARN> \
    --subnet-ids <SUBNET_ID> \
    --security-group-ids <SECURITY_GROUP_ID>

# Custom mount path + filename
python s3_filesystem.py \
    --access-point-arn arn:aws:s3files:... \
    --subnet-ids <SUBNET_ID> --security-group-ids <SECURITY_GROUP_ID> \
    --mount-path /mnt/shared \
    --filename trip-notes.md
```

```bash
# 2) The LLM wiki — full demo (bootstrap, ingest, query, lint)
python s3_llm_wiki.py \
    --access-point-arn <ACCESS_POINT_ARN> \
    --subnet-ids <SUBNET_ID> --security-group-ids <SECURITY_GROUP_ID>

# Query the existing wiki (it compounds — answers get filed back)
python s3_llm_wiki.py --access-point-arn arn:aws:s3files:... \
    --subnet-ids <SUBNET_ID> --security-group-ids <SECURITY_GROUP_ID> \
    --op query -m "How does the LLM wiki pattern differ from RAG?"
```

Other options (shared unless marked otherwise):

| Flag | What it does |
|---|---|
| `--model MODEL_ID` | Use a different Bedrock model (default: Claude Haiku 4.5). |
| `--message`/`-m` (wiki only) | The question for the `query` operation. |
| `--op` (wiki only) | Run a single stage — `ingest`, `query` or `lint` — instead of `all`. |
| `--filename` (mechanism only) | Name of the file written under the mount. |
| `--role-arn ARN` | Reuse an existing execution role instead of creating one. It must already carry the `s3files` permissions, and it is **not** deleted on cleanup. |
| `--skip-cleanup` | Keep the harness (and the role, if this run created it) after the demo. |
| `--raw-events` | Print the raw JSON streaming events instead of formatted output — useful when debugging the stream. |

`--help` lists every option for either script.
