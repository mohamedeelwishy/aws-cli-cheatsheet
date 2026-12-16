ن# AWS CLI v2 — The Complete DevOps & Exam Cheatsheet

> **The unofficial, production-ready AWS CLI v2 reference.** Covers the entire 6-module AWS Skill Builder curriculum alongside real-world DevOps, Kubernetes (EKS), Networking (VPC/ALB), Observability (CloudWatch), and CI/CD workflows.

| Domains: `11` | Workflows: `100+` | Core Stack: `IAM, EC2, S3, VPC, ELBv2, ECR, EKS, ECS, RDS, Logs, SSM, STS` | Global Flags: `--profile` \| `--region` \| `--output` \| `--query` \| `--debug` |
| :--- | :--- | :--- | :--- |

---

## Table of Contents
1. [Core Mental Models (Precedence, Exit Codes & Synopsis)](#1-core-mental-models)
2. [Configuration, Identity & Precedence](#2-configuration-identity--precedence)
3. [Syntax, Parameters, Output Formats & Help System](#3-syntax-parameters-output-formats--help-system)
4. [Filtering, JMESPath, `jq` & Pagination](#4-filtering-jmespath-jq--pagination)
5. [Compute — Amazon EC2 & EBS](#5-compute--amazon-ec2--ebs)
6. [Identity & Security — AWS IAM & Access Analyzer](#6-identity--security--aws-iam--access-analyzer)
7. [Storage — Amazon S3 (`s3` & `s3api`)](#7-storage--amazon-s3-s3--s3api)
8. [Networking & Load Balancing — VPC & ELBv2](#8-networking--load-balancing--vpc--elbv2)
9. [Containers & Kubernetes — ECR, EKS & ECS](#9-containers--kubernetes--ecr-eks--ecs)
10. [Observability & Databases — CloudWatch Logs & RDS](#10-observability--databases--cloudwatch-logs--rds)
11. [Shell Scripting, Automation & Error Handling](#11-shell-scripting-automation--error-handling)
12. [CI/CD Pipelines, Multi-Account & Security Best Practices](#12-cicd-pipelines-multi-account--security-best-practices)

---

## 1. Core Mental Models

### Configuration Precedence (Highest → Lowest)
AWS CLI resolves **each setting independently** (per-setting basis, not as a single profile block):
1. **Command-line options** (Highest): `--region`, `--profile`, `--output`, `--endpoint-url`
2. **Environment variables**: `AWS_PROFILE`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_ENDPOINT_URL`
3. **CLI configuration & credentials files** (Lowest): `~/.aws/credentials` and `~/.aws/config`

> **Production Trap:** Passing `--profile prod` selects the credentials block from `~/.aws/config`, but if `AWS_REGION=eu-west-1` is exported in your shell, it **still overrides** `region = us-east-1` inside `[profile prod]`.

### AWS CLI Exit Codes (`$?`)
| Exit Code | Meaning | Common Cause |
| :--- | :--- | :--- |
| **`0`** | Success | Command succeeded with no errors. |
| **`1`** | Generic error | Limited to specific S3 transfer failures or local script exits. |
| **`2`** | Parse / Syntax error | Invalid flag name, missing required parameter, or bad CLI syntax. |
| **`130`** | Interrupted | Process terminated manually via `Ctrl+C` (`SIGINT`). |
| **`255`** | General / AWS API error | Service error (`AccessDenied`, `InvalidInstanceID.NotFound`, throttling, expired token, clock skew). |

### Help Synopsis Notation
* `[ --param <value> ]` → **Optional** parameter
* `<value>` → **Required** value you must supply
* `--dry-run | --no-dry-run` → **Mutually exclusive** choices (pick one)
* `<value>...` → Accepts **multiple** space-separated values

---

## 2. Configuration, Identity & Precedence

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **Config & Identity** | Configure default profile interactively | `aws configure` | Prompts for Access Key, Secret Key, Region, and default Output format |
| **Config & Identity** | Create a named profile (e.g., `prod`) | `aws configure --profile prod` | Isolates dev/staging/prod credentials in `~/.aws/credentials` and `~/.aws/config` |
| **Config & Identity** | Switch active profile for shell session | `export AWS_PROFILE=prod` | Avoids passing `--profile` on every command |
| **Config & Identity** | Override region for shell session | `export AWS_REGION=eu-west-1` | Overrides `region` defined in `~/.aws/config` (Env > Config file) |
| **Config & Identity** | Disable interactive output pager | `export AWS_PAGER=""` | Prevents CLI v2 from opening `less` in scripts and pipelines |
| **Config & Identity** | Point CLI to local mock server (Moto/LocalStack) | `export AWS_ENDPOINT_URL=http://localhost:5000` | Redirects all API calls to a local emulator for offline testing |
| **Config & Identity** | Inspect active config & exact sources | `aws configure list` | Displays `cli`, `env`, or `config-file` under the `Location` column |
| **Config & Identity** | List all configured profile names | `aws configure list-profiles` | Quickly verify profiles defined across `~/.aws/config` and `credentials` |
| **Config & Identity** | Verify active IAM identity & account | `aws sts get-caller-identity` | Always run before destructive changes to confirm Account ID and ARN |
| **Config & Identity** | Log in via AWS IAM Identity Center (SSO) | `aws sso login --profile prod` | Modern standard for short-lived developer credentials without static keys |
| **Config & Identity** | Enable local CLI command history auditing | `aws configure set cli_history enabled` | Writes `cli_history = enabled` in `~/.aws/config` for auditing/debugging |
| **Config & Identity** | Inspect recorded CLI command history | `aws history list` / `aws history show` | Reviews past CLI calls, HTTP requests, and responses when `cli_history` is enabled |

---

## 3. Syntax, Parameters, Output Formats & Help System

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **Syntax & Output** | Standard command structure | `aws <service> <operation> [--parameters]` | Maps 1:1 to AWS public service APIs (e.g., `ec2 describe-instances` → `DescribeInstances`) |
| **Syntax & Output** | Use short parameter aliases | `aws ec2 describe-instances -o table` | `-o` (`--output`), `-r` (`--region`), `-q` (`--query`) where supported |
| **Syntax & Output** | Output as JSON (Default) | `aws ec2 describe-instances --output json` | Hierarchical structured output; best for `jq` and programmatic automation |
| **Syntax & Output** | Output as human-readable Table | `aws ec2 describe-instances --output table` | Clean ASCII rows/columns for quick visual inspection and debugging |
| **Syntax & Output** | Output as tab-delimited Text | `aws ec2 describe-instances --output text` | Flattened, alphabetically sorted by key; built for `grep`, `awk`, `sed`, and Bash loops |
| **Syntax & Output** | Output as YAML / YAML stream | `aws ec2 describe-instances --output yaml` | Easier to read than JSON; `yaml-stream` streams large paginated responses |
| **Syntax & Output** | Pass list parameters (space-separated) | `aws ec2 describe-instances --instance-ids i-11111111 i-22222222` | Lists accept space-separated values or inline JSON arrays |
| **Syntax & Output** | Pass complex JSON payload from file | `aws ec2 run-instances --cli-input-json file://instance-config.json` | Use `file://` prefix for text/JSON files; avoids shell quoting nightmares |
| **Syntax & Output** | Generate a JSON input template | `aws ec2 run-instances --generate-cli-skeleton > template.json` | Outputs the exact valid JSON schema expected by `--cli-input-json` |
| **Syntax & Output** | Pass binary file (e.g., Zip / Image) | `aws lambda update-function-code --function-name fn --zip-file fileb://app.zip` | **Always** use `fileb://` for binary payloads so CLI skips UTF-8 encoding |
| **Syntax & Output** | Test permissions & syntax safely | `aws ec2 terminate-instances --instance-ids i-1234567890abcdef0 --dry-run` | Returns `DryRunOperation` (if allowed) or `UnauthorizedOperation` (if denied) without mutating state |
| **Help System** | Open global CLI help | `aws help` | Lists all top-level AWS services and global CLI options |
| **Help System** | Open service-level help | `aws ec2 help` | Lists all available subcommands/operations for that service |
| **Help System** | Open operation-level help | `aws ec2 describe-instances help` | 6 sections: Name, Description, Synopsis, Options, Examples, Output |
| **Help System** | Unified AWS CLI vs. legacy service CLIs | `aws ecs list-clusters` vs. `ecs-cli` | Legacy CLIs (`ecs-cli`) are separate tools with separate syntax/docs; prefer unified `aws` CLI |

---

## 4. Filtering, JMESPath, `jq` & Pagination

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **Filtering & Query** | Server-side filtering (Recommended first) | `aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"` | Evaluated by AWS **before** network transfer; reduces payload size and latency |
| **Filtering & Query** | Multiple server-side filters (AND logic) | `aws ec2 describe-instances --filters "Name=tag:Env,Values=Prod" "Name=instance-type,Values=t3.large,t3.small"` | Space-separated filters = **AND**; comma-separated values = **OR** |
| **Filtering & Query** | Client-side JMESPath field extraction | `aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId'` | `[]` flattens nested lists; `[*]` preserves nested list structure |
| **Filtering & Query** | Client-side JMESPath conditional filter | ``aws ec2 describe-instances --query 'Reservations[].Instances[?State.Name==`running`].InstanceId'`` | **Always wrap `--query` in single quotes `'...'`** in Bash so backticks `` `...` `` aren't executed as shell commands |
| **Filtering & Query** | Custom JSON object projection (Multiselect Hash) | `aws ec2 describe-instances --query 'Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,State:State.Name}'` | Creates clean custom key names; renders as labeled columns with `--output table` |
| **Filtering & Query** | Extract a specific nested Tag value | ``aws ec2 describe-instances --query 'Reservations[].Instances[].{ID:InstanceId,Name:Tags[?Key==`Name`].Value\|[0]}' --output table`` | `\|[0]` unwraps the single-element array returned by the tag filter into a plain string |
| **Filtering & Query** | Count matching resources with `length()` | `aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'length(Reservations[].Instances[])'` | Returns an exact integer—ideal for Bash `if` checks and idempotency |
| **Filtering & Query** | Optimal combined pattern (Server + Client) | `aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'Reservations[].Instances[].[InstanceId,InstanceType]' --output text` | Filter on AWS first, then extract only the fields your script needs |
| **Filtering & Query** | Advanced post-processing with `jq` | `aws ec2 describe-instances \| jq -r '.Reservations[].Instances[] \| select(.State.Name=="running") \| "\(.InstanceId)\t\(.PrivateIpAddress)"'` | Use `jq` when JMESPath becomes complex or you need string interpolation/math |
| **Pagination** | Manual pagination control | `aws s3api list-objects-v2 --bucket my-bucket --max-items 10 --starting-token <TOKEN>` | Prevents memory spikes and API timeouts on huge datasets |
| **Pagination** | Disable automatic pagination | `aws s3api list-objects-v2 --bucket my-bucket --no-paginate` | Returns only the first raw API page (up to 1,000 items for S3) |
| **Pagination** | **CRITICAL:** JSON vs. Text `--query` behavior | ``aws s3api list-objects-v2 --bucket my-bucket --output json --query 'Contents[?Size>`1000`].Key'`` | `json` runs `--query` **once** on the full aggregated response; `text` runs `--query` **independently per page** (can produce empty lines/omit `NextToken`) |

---

## 5. Compute — Amazon EC2 & EBS

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **EC2 & EBS** | List all AWS regions | `aws ec2 describe-regions --output table` | Quick verification of credentials and region availability |
| **EC2 & EBS** | Launch EC2 instance with tags | `aws ec2 run-instances --image-id ami-0abcdef1234567890 --count 1 --instance-type t3.small --key-name prod-key --security-group-ids sg-12345678 --subnet-id subnet-12345678 --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Web-01},{Key=Environment,Value=Production}]'` | Always quote `--tag-specifications` when values contain spaces or special characters |
| **EC2 & EBS** | Launch EC2 with custom EBS block mapping | `aws ec2 run-instances --image-id ami-12345678 --count 1 --instance-type t3.medium --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":20,"VolumeType":"gp3","DeleteOnTermination":true}}]'` | `DeleteOnTermination: true` prevents orphaned EBS volumes after teardown |
| **EC2 & EBS** | Inspect specific instance state & IP | `aws ec2 describe-instances --instance-ids i-1234567890abcdef0 --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]' --output table` | Always pass `InstanceId` (`i-...`), never `ReservationId` (`r-...`) |
| **EC2 & EBS** | Stop / Start / Reboot / Terminate EC2 | `aws ec2 stop-instances --instance-ids i-1234567890abcdef0` | Replace subcommand with `start-instances`, `reboot-instances`, or `terminate-instances` |
| **EC2 & EBS** | Create an AMI backup of an instance | `aws ec2 create-image --instance-id i-1234567890abcdef0 --name "prod-web-2026-12" --no-reboot` | Note singular `--instance-id`; `--no-reboot` avoids downtime (risks FS inconsistency) |
| **EC2 & EBS** | Audit orphaned (unattached) EBS volumes | `aws ec2 describe-volumes --filters "Name=status,Values=available" --query 'Volumes[].[VolumeId,Size,VolumeType,AvailabilityZone]' --output table` | Essential cost-cleanup command after `terraform destroy` or EKS teardown |
| **EC2 & EBS** | Delete an unused EBS volume | `aws ec2 delete-volume --volume-id vol-0123456789abcdef0` | Volume must be in `available` (detached) state before deletion |

---

## 6. Identity & Security — AWS IAM & Access Analyzer

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **IAM & Security** | Create a new IAM user | `aws iam create-user --user-name devops-junior` | IAM is a **global** service (no region required) |
| **IAM & Security** | List all IAM users | `aws iam list-users --query 'Users[].[UserName,CreateDate]' --output table` | Audits existing human and service users in the account |
| **IAM & Security** | Create an Access Key for a user | `aws iam create-access-key --user-name ci-deployer` | Outputs `SecretAccessKey` **only once**; prefer IAM Roles/OIDC over static keys |
| **IAM & Security** | Create an IAM group | `aws iam create-group --group-name EKS-Admins` | Best practice: attach policies to groups, not individual users |
| **IAM & Security** | Add user to group & verify membership | `aws iam add-user-to-group --user-name ci-deployer --group-name EKS-Admins && aws iam get-group --group-name EKS-Admins` | `get-group` confirms users currently inside the group |
| **IAM & Security** | Lookup an AWS Managed Policy ARN | ``aws iam list-policies --query 'Policies[?PolicyName==`PowerUserAccess`].Arn' --output text`` | Use `--scope AWS` or `--scope Local` to speed up policy lookups |
| **IAM & Security** | Create a Customer Managed Policy | `aws iam create-policy --policy-name MicroservicesTfStatePolicy --policy-document file://s3-tfstate-policy.json` | Reusable policy across multiple users, groups, and roles |
| **IAM & Security** | Attach managed policy to user or group | `aws iam attach-group-policy --group-name EKS-Admins --policy-arn arn:aws:iam::123456789012:policy/MicroservicesTfStatePolicy` | Use `attach-user-policy` for users; verify with `list-attached-user-policies` / `list-attached-group-policies` |
| **IAM & Security** | Embed an Inline Policy on a user | `aws iam put-user-policy --user-name devops-junior --policy-name InlineReadOnlyS3 --policy-document file://inline-policy.json` | Tied strictly to that single user; deleted automatically if the user is deleted |
| **IAM & Security** | Validate IAM policy before production | `aws accessanalyzer validate-policy --policy-document file://s3-tfstate-policy.json --policy-type IDENTITY_BASED` | Catches JSON errors, invalid actions, and overly permissive rules pre-deploy |

---

## 7. Storage — Amazon S3 (`s3` & `s3api`)

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **S3 High-Level** | Create a new S3 bucket | `aws s3 mb s3://microservices-tfstate-2026 --region eu-west-1` | Bucket names must be **globally unique**, lowercase, DNS-compliant (no underscores/spaces) |
| **S3 High-Level** | List buckets or nested objects | `aws s3 ls` / `aws s3 ls s3://microservices-tfstate-2026/manifests/ --recursive` | Leverage prefixes (`manifests/`, `helm/`) to narrow large bucket listings |
| **S3 High-Level** | Copy vs. Move objects | `aws s3 cp file.txt s3://my-bucket/` / `aws s3 mv old.txt s3://my-bucket/archive/` | `cp` preserves source; `mv` deletes source after successful transfer; add `--recursive` for folders |
| **S3 High-Level** | Sync local directory to S3 | `aws s3 sync ./dist/ s3://my-bucket/ --delete` | Uploads only new/changed files (ideal for CI/CD); `--delete` removes files absent locally |
| **S3 High-Level** | Delete object or non-empty bucket | `aws s3 rm s3://my-bucket/file.txt` / `aws s3 rb s3://my-bucket --force` | Buckets must be empty before deletion; `--force` empties all objects first |
| **S3 High-Level** | Generate temporary shareable URL | `aws s3 presign s3://my-bucket/report.pdf --expires-in 3600` | Grants time-limited access (3600s = 1h) to private objects without making bucket public |
| **S3 API-Level** | Check if bucket exists (Idempotency) | `aws s3api head-bucket --bucket microservices-tfstate-2026` | Returns exit code `0` if exists & accessible, `255` otherwise |
| **S3 API-Level** | List objects with full metadata | `aws s3api list-objects-v2 --bucket microservices-tfstate-2026 --prefix helm/` | Direct API access for pagination (`--max-items`), ETags, sizes, and JMESPath queries |
| **S3 API-Level** | Upload object with custom metadata/encryption | `aws s3api put-object --bucket my-bucket --key cfg.json --body cfg.json --server-side-encryption AES256` | Low-level 1:1 API control over headers, ACLs, and encryption |
| **S3 API-Level** | Enable bucket versioning | `aws s3api put-bucket-versioning --bucket microservices-tfstate-2026 --versioning-configuration Status=Enabled` | Essential for protecting Terraform state files (`terraform.tfstate`) |
| **S3 API-Level** | Block all public access on a bucket | `aws s3api put-public-access-block --bucket my-bucket --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"` | Security baseline for all internal/state buckets |
| **S3 API-Level** | Apply CORS or Bucket Policy | `aws s3api put-bucket-cors --bucket my-bucket --cors-configuration file://cors.json` | Use `put-bucket-policy --policy file://policy.json` for resource-based policies |

---

## 8. Networking & Load Balancing — VPC & ELBv2

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **VPC & Networking** | List VPCs with CIDR blocks & Names | ``aws ec2 describe-vpcs --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock,Name:Tags[?Key==`Name`].Value\|[0]}' --output table`` | Quick network topology overview |
| **VPC & Networking** | List Subnets in a specific VPC | ``aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-12345678" --query 'Subnets[].{ID:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock,Public:MapPublicIpOnLaunch}' --output table`` | Verifies Public vs. Private subnet placement and Multi-AZ distribution |
| **VPC & Networking** | Inspect Route Tables & NAT Gateways | `aws ec2 describe-route-tables --filters "Name=vpc-id,Values=vpc-12345678"` / `aws ec2 describe-nat-gateways --filter "Name=state,Values=available"` | Essential for debugging why Private Subnet pods/nodes cannot reach the internet |
| **VPC & Networking** | Audit Security Group inbound rules | `aws ec2 describe-security-groups --group-ids sg-12345678 --query 'SecurityGroups[].IpPermissions'` | Checks open ports and source CIDRs/SGs |
| **VPC & Networking** | Open a port on a Security Group | `aws ec2 authorize-security-group-ingress --group-id sg-12345678 --protocol tcp --port 443 --cidr 0.0.0.0/0` | Use `revoke-security-group-ingress` to remove a rule |
| **Load Balancing** | List ALBs / NLBs and DNS endpoints | `aws elbv2 describe-load-balancers --query 'LoadBalancers[].[LoadBalancerName,Type,DNSName,State.Code]' --output table` | Quickly grab Ingress/NLB public DNS names |
| **Load Balancing** | Check Target Group health (502/503 debug) | `aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:eu-west-1:123456789012:targetgroup/eks-ingress/abc123 --output table` | First command to run when external traffic fails to reach EKS/EC2 backends |

---

## 9. Containers & Kubernetes — ECR, EKS & ECS

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **Containers (ECR)** | Authenticate Docker to Amazon ECR | `aws ecr get-login-password --region eu-west-1 \| docker login --username AWS --password-stdin 123456789012.dkr.ecr.eu-west-1.amazonaws.com` | Generates a temporary 12-hour auth token; required before `docker push` / `pull` |
| **Containers (ECR)** | Create an immutable ECR repository | `aws ecr create-repository --repository-name online-boutique/frontend --image-tag-mutability IMMUTABLE --image-scanning-configuration scanOnPush=true` | Prevents overwriting SHA tags in GitOps/CI pipelines |
| **Containers (ECR)** | List pushed image tags in ECR | `aws ecr describe-images --repository-name online-boutique/frontend --query 'imageDetails[].imageTags[]' --output table` | Confirms CI image pushes before Kargo/ArgoCD sync |
| **Kubernetes (EKS)** | Configure `kubectl` context for EKS | `aws eks update-kubeconfig --name online-boutique-lab --region eu-west-1` | Writes cluster endpoint and IAM token authenticator into `~/.kube/config` |
| **Kubernetes (EKS)** | Inspect EKS cluster version & status | `aws eks describe-cluster --name online-boutique-lab --query 'cluster.{Status:status,Version:version,Endpoint:endpoint}' --output table` | Checks control plane status and Kubernetes API endpoint |
| **Kubernetes (EKS)** | List managed node groups | `aws eks list-nodegroups --cluster-name online-boutique-lab` | Follow with `describe-nodegroup` to inspect scaling/AMI health |
| **Containers (ECS)** | Force rolling deployment on ECS | `aws ecs update-service --cluster prod-cluster --service api-svc --force-new-deployment` | Pulls latest container image and performs rolling task replacement |
| **Containers (ECS)** | Inspect running ECS service status | `aws ecs describe-services --cluster prod-cluster --services api-svc --query 'services[].{Status:status,Desired:desiredCount,Running:runningCount}' --output table` | Verifies deployment rollout health |

---

## 10. Observability & Databases — CloudWatch Logs & RDS

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **CloudWatch Logs** | List log groups by prefix | `aws logs describe-log-groups --log-group-name-prefix /aws/eks/ --query 'logGroups[].logGroupName' --output table` | Finds Lambda, ECS, and EKS control plane log groups quickly |
| **CloudWatch Logs** | Tail live logs in real time | `aws logs tail /aws/lambda/order-processor --follow --since 10m` | Live log streaming directly in your terminal (`--format short` for cleaner output) |
| **CloudWatch Logs** | Search logs for specific errors | `aws logs filter-log-events --log-group-name /aws/ecs/frontend --filter-pattern "ERROR" --start-time $(($(date +%s)*1000 - 3600000))` | Searches last 1 hour of logs for `ERROR` strings |
| **Databases (RDS)** | List RDS instances & endpoints | `aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,Engine,DBInstanceStatus,Endpoint.Address]' --output table` | Quickly retrieve database hostnames and status |
| **Databases (RDS)** | Trigger manual pre-migration snapshot | `aws rds create-db-snapshot --db-instance-identifier prod-postgres --db-snapshot-identifier prod-pre-migration-20261216` | Always snapshot before schema migrations or major upgrades |

---

## 11. Shell Scripting, Automation & Error Handling

| Category | Task / Scenario | AWS CLI Command / Pattern | Quick Notes |
| :--- | :--- | :--- | :--- |
| **Scripting** | Script header & strict mode | `#!/usr/bin/env bash` + `set -euo pipefail` | Stops script immediately on unhandled errors, unset variables, or failed pipes |
| **Scripting** | Externalize config variables | `source ./aws-config.conf` | Keeps `REGION`, `BUCKET_NAME`, `INSTANCE_TYPE` separate from script logic for multi-env reuse |
| **Scripting** | Pre-flight credential check function | `aws sts get-caller-identity >/dev/null 2>&1 \|\| { echo "Error: No valid AWS credentials"; exit 1; }` | Fails fast before running any AWS mutations |
| **Scripting** | Validate input & AWS region | `[ -z "$1" ] && exit 1; aws ec2 describe-regions --region-names "$1" >/dev/null 2>&1` | Prevents passing empty or invalid region names to downstream commands |
| **Scripting** | Loop cleanly over CLI output | `for id in $(aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'Reservations[].Instances[].InstanceId' --output text); do echo "$id"; done` | Pair `--output text` with a single-field `--query` for safe shell iteration |
| **Scripting** | Enforce Idempotency (Check before create) | `aws s3api head-bucket --bucket "$BUCKET" 2>/dev/null \|\| aws s3 mb "s3://$BUCKET"` | Ensures scripts can be re-run safely without duplicating resources or crashing |
| **Scripting** | Dynamic resource discovery via tags | `aws ec2 describe-instances --filters "Name=tag:AutoStop,Values=true" --query 'Reservations[].Instances[].InstanceId' --output text` | Never hardcode `i-...` IDs in automation; target resources dynamically by tags |
| **Error Handling** | Capture `stderr` & branch on AWS error | `out=$(aws ec2 describe-instances --instance-ids i-bad 2>&1); rc=$?; if [ $rc -ne 0 ]; then echo "$out" \| grep -q "InvalidInstanceID.NotFound" && echo "Missing!"; fi` | `2>&1` merges `stderr` into the variable so `grep -q` can match AWS error codes (`UnauthorizedOperation`, `InvalidInstanceID.NotFound`) |
| **Debugging** | Capture full HTTP debug trace | `aws s3 ls --debug > debug_output.log 2>&1` | Reveals credential chain lookup, parameter parsing, and raw HTTP requests/responses |
| **Logging** | Structured timestamped logging | `echo "$(date '+%Y-%m-%d %H:%M:%S') [INFO] Backup started" \| tee -a /var/log/aws-automation.log` | Writes simultaneously to console and log file; use `[INFO]`, `[ERROR]`, `[DEBUG]` levels |
| **Troubleshooting** | Prevent Signature v4 timestamp errors | `timedatectl status` (ensure NTP synced) | System clock drift causes `RequestTimeTooSkewed` API rejections |

---

## 12. CI/CD Pipelines, Multi-Account & Security Best Practices

| Category | Task / Scenario | AWS CLI Command / Pattern | Quick Notes |
| :--- | :--- | :--- | :--- |
| **CI/CD Deploy** | Deploy static build artifacts to S3 | `aws s3 cp ./build/ s3://my-deployment-bucket/ --recursive` | Or use `aws s3 sync ./dist/ s3://my-bucket/` to transfer only changed files |
| **CI/CD Deploy** | Deploy CloudFormation stack | `aws cloudformation deploy --template-file template.yaml --stack-name my-stack --capabilities CAPABILITY_IAM` | Idempotent create-or-update command designed for CI/CD |
| **CI/CD Deploy** | Update AWS Lambda function code | `aws lambda update-function-code --function-name my-function --zip-file fileb://function.zip` | Must use `fileb://` binary prefix for `.zip` packages |
| **Secrets** | Retrieve encrypted SSM parameter | `aws ssm get-parameter --name "/myapp/prod/database-url" --with-decryption --query 'Parameter.Value' --output text` | `--with-decryption` is required for `SecureString` parameters |
| **Secrets** | Retrieve secret & hide from CI logs | `SECRET=$(aws secretsmanager get-secret-value --secret-id prod/db/pass --query SecretString --output text); mysql -u admin -p"$SECRET" < init.sql 2>/dev/null` | Redirect sensitive command `stderr` (`2>/dev/null`) so passwords never leak in CI build logs |
| **Multi-Account** | Assume cross-account IAM Role (STS) & export | `CREDS=$(aws sts assume-role --role-arn arn:aws:iam::222233334444:role/DeploymentRole --role-session-name ci-deploy --output json); export AWS_ACCESS_KEY_ID=$(echo "$CREDS" \| jq -r .Credentials.AccessKeyId); export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" \| jq -r .Credentials.SecretAccessKey); export AWS_SESSION_TOKEN=$(echo "$CREDS" \| jq -r .Credentials.SessionToken)` | `sts assume-role` **only prints** temp credentials to `stdout`; you must `export` all 3 env vars for subsequent commands to use the assumed role |
| **Reliability** | Fail CI stage cleanly on CLI error | `if ! aws s3 cp myfile.txt s3://my-bucket/ 2>/dev/null; then echo "Error: Upload failed"; exit 1; fi` | Immediately halts the pipeline with non-zero exit code without leaking sensitive output |
| **Reliability** | Prevent hanging CI jobs with timeouts | `aws s3 sync ./dist/ s3://prod-bucket/ --cli-connect-timeout 10 --cli-read-timeout 60` | Combine with retry logic and `--output json` for resilient pipelines |
| **Security** | Golden Security Rules | Use **IAM Roles / OIDC** (never hardcoded `AWS_ACCESS_KEY_ID`) | Enforce **Least Privilege**, rotate temporary credentials automatically, and audit CI logs regularly |
