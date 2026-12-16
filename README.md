# aws-cli-cheatsheet

A practical, production-focused **AWS CLI v2** cheatsheet covering configuration precedence, JMESPath filtering, core services (EC2, IAM, S3), shell scripting, error handling, and CI/CD best practices.

---

## Complete AWS CLI v2 Reference Table

| Module | Topic | Command / Syntax | Purpose & Key Notes |
| :--- | :--- | :--- | :--- |
| **1. Foundations** | Configuration Precedence | `CLI flags` > `Env vars` > `~/.aws/config` & `credentials` | Evaluated **per setting** (e.g., `AWS_REGION` overrides `region` in `~/.aws/config` even when `--profile` is passed). |
| **1. Foundations** | Inspect Active Config | `aws configure list` | Shows active profile, credentials, region, and the exact source (`cli`, `env`, `config-file`). |
| **1. Foundations** | Verify Identity | `aws sts get-caller-identity` | Confirms active IAM user/role, Account ID, and ARN before running operations. |
| **2. Syntax & Output** | Command Structure | `aws <service> <operation> [--parameters]` | Direct 1:1 mapping to AWS public service APIs. |
| **2. Syntax & Output** | Parameter Types & Shortcuts | `--dry-run`, `--count 3`, `-o` (`--output`), `--cli-input-json file://cfg.json` | Quote strings with spaces/JSON; booleans need no value; use `file://` for JSON payloads and `fileb://` for binary files. |
| **2. Syntax & Output** | Output Formats | `--output json \| text \| table \| yaml \| yaml-stream` | `json` (default, `jq`/scripts), `text` (tab-delimited, Bash/`grep`/`awk`), `table` (human visual debugging), `yaml` (configs). |
| **2. Syntax & Output** | Server-Side Filtering | `aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"` | Executed by AWS **before** transfer; reduces bandwidth, payload size, and latency. |
| **2. Syntax & Output** | Client-Side Filtering (JMESPath) | `--query 'Reservations[].Instances[?State.Name==`running`].{ID:InstanceId,Type:InstanceType}'` | Always wrap `--query` in **single quotes `'...'`** in Bash so backticks `` `...` `` aren't executed as shell commands. |
| **2. Syntax & Output** | Pagination | `--max-items 10 --starting-token <TOKEN>` / `--no-paginate` | Auto-pagination is on by default; use manual pagination for large datasets to save memory. |
| **2. Syntax & Output** | JSON vs. Text `--query` Trap | `--output json --query ...` vs. `--output text --query ...` | `json` runs `--query` **once** on the full aggregated result; `text` runs `--query` **separately on each page**. |
| **3. Help & Docs** | Built-in Help Levels | `aws help` / `aws <service> help` / `aws <service> <op> help` | 6 sections: Name, Description, Synopsis (`[]` optional, `<>` required, `\|` choice), Options, Examples, Output. |
| **3. Help & Docs** | Service CLIs vs. Unified CLI | `aws ecs` vs. legacy `ecs-cli` | Legacy service-specific CLIs are separate tools with different syntax/docs; unified `aws` CLI covers all services. |
| **4. EC2** | Region Quick Check | `aws ec2 describe-regions --output table` | Verifies credentials and lists available AWS regions. |
| **4. EC2** | Launch Instances | `aws ec2 run-instances --image-id ami-... --count 1 --instance-type t3.small --tag-specifications 'ResourceType=instance,Tags=[{Key=Env,Value=Prod}]'` | Supports `--key-name`, `--security-group-ids`, `--subnet-id`, and `--block-device-mappings` (`VolumeType: gp3`, `DeleteOnTermination: true`). |
| **4. EC2** | List & Inspect | `aws ec2 describe-instances --instance-ids i-... --output table` | Use `InstanceId` (`i-...`), not `ReservationId` (`r-...`). Combine `--filters` + `--query` for best performance. |
| **4. EC2** | Lifecycle & Dry Run | `aws ec2 stop-instances \| start-instances \| reboot-instances \| terminate-instances --instance-ids i-... --dry-run` | `--dry-run` validates IAM permissions and syntax without making real changes. |
| **4. IAM** | Users & Groups | `aws iam create-user --user-name U` / `create-group` / `add-user-to-group` / `get-group` | Manage permissions via groups rather than individual users for consistency. |
| **4. IAM** | Managed Policies | `aws iam create-policy --policy-name P --policy-document file://policy.json` / `attach-user-policy --policy-arn <ARN>` | Reusable AWS/Customer managed policies identified by ARN; verify with `list-attached-user-policies`. |
| **4. IAM** | Inline Policies | `aws iam put-user-policy --user-name U --policy-name P --policy-document file://inline.json` | Embedded directly on a single identity (user/group/role). |
| **4. IAM** | Policy Validation | `aws accessanalyzer validate-policy --policy-document file://policy.json --policy-type IDENTITY_BASED` | Validates syntax and flags security/permission issues before applying in production. |
| **4. S3** | High-Level Tier (`s3`) | `aws s3 mb \| ls \| cp \| mv \| sync \| rb s3://bucket --force` | Simplified daily/bulk operations; `cp` keeps source, `mv` deletes source, `sync` transfers only new/changed files. |
| **4. S3** | API-Level Tier (`s3api`) | `aws s3api list-objects-v2 \| put-object \| put-bucket-policy` | Direct 1:1 S3 API access for fine-grained metadata, versioning, encryption, CORS, and lifecycle rules. |
| **4. S3** | Naming & Deletion Rules | `s3://lowercase-dns-compliant-name` | Globally unique across all AWS accounts, lowercase, no spaces/underscores; buckets must be empty before deletion. |
| **5. Scripting** | Structure & External Config | `#!/bin/bash` + `source ./aws-config.conf` | Keep regions, bucket names, and tags in external config files for multi-environment reuse. |
| **5. Scripting** | Loop Over CLI Output | `for id in $(aws ec2 describe-instances --query '...' --output text); do ...; done` | Use `--output text` for simple shell loops; use `--output json` + `jq` for complex nested structures. |
| **5. Scripting** | Idempotency & Tag Discovery | Check before creating (e.g., `head-bucket` before `mb`) | Scripts must be safe to re-run without side effects; discover resources dynamically by tags instead of hardcoded IDs. |
| **5. Scripting** | Exit Codes (`$?`) \vert{} `0` (Success), `1` (Generic), `2` (Syntax/Parse), `130` (Ctrl+C), `255` (General/AWS API) \vert{} Always check `$?` or use `if ! aws ...; then exit 1; fi` to prevent silent failures. |
| **5. Scripting** | Capture & Parse `stderr` | `output=$(aws ... 2>&1); echo "$output" \| grep -q "UnauthorizedOperation"` | Merge `stderr` into `stdout` (`2>&1`) to branch on specific AWS error codes (e.g., `InvalidInstanceID.NotFound`). |
| **5. Scripting** | Debugging, History & Logging | `--debug > debug.log 2>&1` / `cli_history = enabled` in `~/.aws/config` | Log with timestamps (`date` + `tee -a script.log`); keep system clock synced (NTP) to avoid `RequestTimeTooSkewed`. |
| **6. CI/CD** | Artifact & Container Deploy | `aws s3 sync ./dist/ s3://bucket/` & `aws ecr get-login-password --region eu-west-1 \| docker login --username AWS --password-stdin <ACCOUNT>.dkr.ecr.eu-west-1.amazonaws.com` | Standard CI commands for static artifacts and pushing Docker images to Amazon ECR. |
| **6. CI/CD** | Service & Infra Updates | `aws ecs update-service --force-new-deployment` / `aws cloudformation deploy` / `aws lambda update-function-code --zip-file fileb://fn.zip` | Use `fileb://` for binary zip archives; use `aws eks update-kubeconfig` to authenticate `kubectl` to EKS. |
| **6. CI/CD** | Secrets Retrieval | `aws ssm get-parameter --name "/app/prod/db" --with-decryption` / `aws secretsmanager get-secret-value --secret-id prod/api --query SecretString --output text` | Never hardcode secrets; suppress sensitive output from CI logs using `2>/dev/null`. |
| **6. CI/CD** | Multi-Account Deploy | `aws sts assume-role --role-arn arn:aws:iam::<PROD_ACCT>:role/DeploymentRole --role-session-name ci` | Prints temporary `AccessKeyId`, `SecretAccessKey`, and `SessionToken` to `stdout`—must be exported to env vars for subsequent commands. |
| **6. CI/CD** | Security & Reliability | IAM Roles / OIDC + `--cli-read-timeout` / `--cli-connect-timeout` | Prefer temporary IAM Roles/OIDC over long-term access keys; apply least privilege, retries, and timeouts. |
