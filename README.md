# AWS CLI DevOps & Skill Builder Cheatsheet

> **Essential AWS CLI v2 commands, syntax, precedence rules, scripting patterns, and CI/CD workflows for Cloud & DevOps Engineers.**

| Service Domains: `10` | Total Workflows: `65+` | Core Services: `IAM, EC2, S3, ECR, EKS, ECS, SSM, STS` | Global Syntax: `--profile` \| `--region` \| `--output` \| `--query` |
| :--- | :--- | :--- | :--- |

---

## Master Reference Table

| Category | Task / Scenario | AWS CLI Command | Quick Notes |
| :--- | :--- | :--- | :--- |
| **Config & Precedence** | Configure AWS CLI initially | `aws configure` | Prompts for Access Key, Secret Key, Region, and default Output format |
| **Config & Precedence** | Add a named profile (e.g., `prod`) | `aws configure --profile prod` | Stores credentials in `~/.aws/credentials` and config in `~/.aws/config` |
| **Config & Precedence** | Switch profile for current shell session | `export AWS_PROFILE=prod` | Avoids typing `--profile` on every command in your terminal |
| **Config & Precedence** | Point CLI to local emulator (e.g., Moto) | `export AWS_ENDPOINT_URL=http://localhost:5000` | Overrides default AWS public endpoints for local testing |
| **Config & Precedence** | Inspect active settings & their exact source | `aws configure list` | Shows `cli`, `env`, or `config-file` under Location; precedence is **CLI flags > Env vars > Config files** per setting |
| **Config & Precedence** | Verify active IAM identity & account | `aws sts get-caller-identity` | Most important command to confirm active account, ARN, and credentials |
| **Config & Precedence** | Enable CLI command history auditing | `aws configure set cli_history enabled` | Writes `cli_history = enabled` in `~/.aws/config` to log executed commands |
| **Syntax & Output** | Use short parameter aliases | `aws ec2 describe-instances -o table` | `-o` (`--output`), `-r` (`--region`), `-q` (`--query`) speed up interactive usage |
| **Syntax & Output** | Output as JSON (default) | `aws ec2 describe-instances --output json` | Structured hierarchical output; best for `jq` and programmatic parsing |
| **Syntax & Output** | Output as human-readable Table | `aws ec2 describe-instances --output table` | Formats columns and rows cleanly for visual debugging in terminal |
| **Syntax & Output** | Output as tab-delimited Text | `aws ec2 describe-instances --output text` | Flattened, alphabetically sorted by key; ideal for Bash `for` loops, `grep`, `awk` |
| **Syntax & Output** | Output as YAML / YAML stream | `aws ec2 describe-instances --output yaml` | Clean structured format for config generation and documentation |
| **Syntax & Output** | Pass JSON payload from a local file | `aws ec2 run-instances --cli-input-json file://config.json` | Use `file://` prefix for text/JSON files; generates skeleton via `--generate-cli-skeleton` |
| **Syntax & Output** | Pass binary file (e.g., Lambda zip) | `aws lambda update-function-code --function-name fn --zip-file fileb://app.zip` | Always use `fileb://` (binary) so CLI does not attempt UTF-8 encoding |
| **Syntax & Output** | Validate permissions & syntax safely | `aws ec2 terminate-instances --instance-ids i-1234567890abcdef0 --dry-run` | `--dry-run` tests IAM authorization and syntax without executing the action |
| **Filtering & Pagination** | Filter resources server-side on AWS | `aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"` | Executed by AWS **before** transfer; saves bandwidth, memory, and latency |
| **Filtering & Pagination** | Filter & reshape client-side (JMESPath) | `aws ec2 describe-instances --query 'Reservations[*].Instances[?State.Name==`running`].{ID:InstanceId,Type:InstanceType}'` | Always wrap `--query` in **single quotes `'...'`** in Bash so backticks `` `...` `` aren't executed as shell commands |
| **Filtering & Pagination** | Combine server-side + client-side filters | `aws ec2 describe-instances --filters "Name=tag:Env,Values=Prod" --query 'Reservations[].Instances[].InstanceId' --output text` | Best-practice pattern: narrow dataset on server first, then extract fields locally |
| **Filtering & Pagination** | Control pagination manually | `aws s3api list-objects-v2 --bucket my-bucket --max-items 10 --starting-token <TOKEN>` | Prevents memory spikes on huge buckets; use `--no-paginate` to fetch all at once |
| **Filtering & Pagination** | Avoid `--query` pagination trap | `aws s3api list-objects-v2 --bucket my-bucket --output json --query 'Contents[].Key'` | `json` runs `--query` **once** on aggregated data; `text` runs `--query` **per page** independently |
| **Help & Docs** | Discover all AWS services | `aws help` | Global help showing top-level services and global flags |
| **Help & Docs** | Discover operations for a service | `aws ec2 help` | Lists all available subcommands for EC2 |
| **Help & Docs** | Inspect command synopsis & examples | `aws ec2 run-instances help` | 6 sections: Name, Description, Synopsis (`[]` optional, `<>` required, `\|` exclusive choice), Options, Examples, Output |
| **Help & Docs** | Distinguish unified CLI vs. legacy CLIs | `aws ecs list-clusters` vs. `ecs-cli` | Legacy service CLIs (like `ecs-cli`) have separate installs/syntax; unified `aws` CLI covers all services |
| **Compute (EC2)** | List available regions | `aws ec2 describe-regions --output table` | Quick connectivity & credential check across regions |
| **Compute (EC2)** | Launch EC2 instance with tags | `aws ec2 run-instances --image-id ami-12345678 --count 1 --instance-type t3.small --key-name prod-key --security-group-ids sg-12345678 --subnet-id subnet-12345678 --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Web-01},{Key=Env,Value=Prod}]'` | Tagging at launch ensures cost tracking and dynamic tag-based automation |
| **Compute (EC2)** | Launch EC2 with custom EBS volume | `aws ec2 run-instances --image-id ami-12345678 --instance-type t3.medium --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":20,"VolumeType":"gp3","DeleteOnTermination":true}}]'` | Ensures root/data volumes clean up automatically on termination |
| **Compute (EC2)** | Monitor specific instance state & IP | `aws ec2 describe-instances --instance-ids i-1234567890abcdef0 --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]' --output table` | Always pass `InstanceId` (`i-...`), never `ReservationId` (`r-...`) |
| **Compute (EC2)** | Stop / Start / Reboot / Terminate EC2 | `aws ec2 stop-instances --instance-ids i-1234567890abcdef0` | Replace `stop-instances` with `start-instances`, `reboot-instances`, or `terminate-instances` |
| **IAM & Security** | Create IAM user & group | `aws iam create-user --user-name devops-user && aws iam create-group --group-name Developers` | Organize permissions via groups instead of individual user policies |
| **IAM & Security** | Add user to group & verify | `aws iam add-user-to-group --user-name devops-user --group-name Developers && aws iam get-group --group-name Developers` | `get-group` confirms exact group membership |
| **IAM & Security** | Find AWS Managed Policy ARN | `aws iam list-policies --query 'Policies[?PolicyName==`PowerUserAccess`].Arn' --output text` | Extracts policy ARN cleanly for attachment commands |
| **IAM & Security** | Create & attach Customer Managed Policy | `aws iam create-policy --policy-name CustomS3Policy --policy-document file://policy.json` | Reusable policy across users/groups/roles; attach with `attach-user-policy` or `attach-group-policy` |
| **IAM & Security** | Verify attached user policies | `aws iam list-attached-user-policies --user-name devops-user` | Audits managed policies directly attached to a user |
| **IAM & Security** | Embed an Inline Policy on a user | `aws iam put-user-policy --user-name devops-user --policy-name InlineS3 --policy-document file://inline.json` | Inline policy is tied strictly to that single IAM user |
| **IAM & Security** | Validate IAM policy before production | `aws accessanalyzer validate-policy --policy-document file://policy.json --policy-type IDENTITY_BASED` | Catches syntax errors, overly broad permissions, and security warnings pre-deploy |
| **Storage (S3)** | Create a new S3 bucket | `aws s3 mb s3://my-unique-bucket-2026 --region eu-west-1` | Bucket names must be globally unique, lowercase, DNS-compliant (no underscores/spaces) |
| **Storage (S3)** | List buckets or objects with prefixes | `aws s3 ls s3://my-bucket/manifests/ --recursive` | High-level `aws s3` simplifies daily browsing across nested prefixes |
| **Storage (S3)** | Copy vs. Move objects | `aws s3 cp file.txt s3://my-bucket/ && aws s3 mv old.txt s3://my-bucket/archive/` | `cp` preserves the source file; `mv` deletes the source after transfer |
| **Storage (S3)** | Sync local folder to S3 (CI/CD deploys) | `aws s3 sync ./build/ s3://my-deployment-bucket/ --delete` | Transfers only new or modified files; `--delete` removes stale destination files |
| **Storage (S3)** | Delete non-empty S3 bucket | `aws s3 rb s3://my-bucket --force` | Buckets must be empty before deletion; `--force` deletes all objects first |
| **Storage (S3)** | Low-level S3 API object & policy ops | `aws s3api put-object --bucket my-bucket --key app/cfg.json --body cfg.json` | `aws s3api` provides 1:1 API access for bucket policies, CORS, versioning, lifecycle, and metadata |
| **Scripting & Errors** | Load external environment config | `source ./aws-config.conf` | Keeps `REGION`, `BUCKET_NAME`, and `INSTANCE_TYPE` decoupled from script logic |
| **Scripting & Errors** | Loop over CLI output safely | `for id in $(aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'Reservations[].Instances[].InstanceId' --output text); do echo "$id"; done` | Always use `--output text` with a single-field `--query` for clean Bash iteration |
| **Scripting & Errors** | Enforce Idempotency (check before create) | `aws s3api head-bucket --bucket my-bucket 2>/dev/null \|\| aws s3 mb s3://my-bucket` | Ensures scripts can run multiple times safely without failing or duplicating resources |
| **Scripting & Errors** | Check AWS CLI exit codes (`$?`) | `aws s3 ls s3://my-bucket/; echo "Exit code: $?"` | `0` = Success, `1` = Generic error, `2` = Syntax/Parse error, `130` = `Ctrl+C`, `255` = General/AWS API error |
| **Scripting & Errors** | Capture `stderr` & branch on AWS error | `out=$(aws ec2 describe-instances --instance-ids i-bad 2>&1); echo "$out" \| grep -q "InvalidInstanceID.NotFound"` | Redirects `stderr` (`2>&1`) into variable to handle specific AWS API errors gracefully |
| **Scripting & Errors** | Capture full HTTP debug trace | `aws s3 ls --debug > debug_output.log 2>&1` | Logs credential lookup, parameter parsing, and raw HTTP requests/responses |
| **Scripting & Errors** | Structured timestamp logging | `echo "$(date '+%Y-%m-%d %H:%M:%S') [INFO] Deploy started" \| tee -a deploy.log` | Writes simultaneously to console and audit log file; keep system clock synced (NTP) to avoid `RequestTimeTooSkewed` |
| **CI/CD & DevOps** | Authenticate Docker to Amazon ECR | `aws ecr get-login-password --region eu-west-1 \| docker login --username AWS --password-stdin 123456789012.dkr.ecr.eu-west-1.amazonaws.com` | Generates temporary 12-hour registry token without hardcoding passwords |
| **CI/CD & DevOps** | Update kubeconfig for Amazon EKS | `aws eks update-kubeconfig --name my-cluster --region eu-west-1` | Configures `kubectl` context with IAM authentication for EKS cluster |
| **CI/CD & DevOps** | Force new deployment on Amazon ECS | `aws ecs update-service --cluster prod-cluster --service api-svc --force-new-deployment` | Triggers rolling replacement of tasks with latest container image |
| **CI/CD & DevOps** | Deploy CloudFormation stack | `aws cloudformation deploy --template-file template.yaml --stack-name my-stack --capabilities CAPABILITY_IAM` | Idempotent create-or-update of IaC stacks in CI/CD |
| **CI/CD & DevOps** | Fetch decrypted parameter from SSM | `aws ssm get-parameter --name "/myapp/prod/database-url" --with-decryption --query 'Parameter.Value' --output text` | Retrieves SecureString parameters dynamically at runtime |
| **CI/CD & DevOps** | Fetch secret from Secrets Manager | `SECRET=$(aws secretsmanager get-secret-value --secret-id prod/db/pass --query SecretString --output text)` | Never hardcode secrets in repo; suppress command errors with `2>/dev/null` to avoid log leaks |
| **CI/CD & DevOps** | Assume cross-account IAM Role (STS) | `aws sts assume-role --role-arn arn:aws:iam::222233334444:role/DeploymentRole --role-session-name ci-deploy` | Outputs temporary `AccessKeyId`, `SecretAccessKey`, `SessionToken`—must be exported to env vars for subsequent commands |
| **CI/CD & DevOps** | Fail CI pipeline cleanly on CLI error | `if ! aws s3 cp artifact.zip s3://prod-bucket/ 2>/dev/null; then echo "Upload failed"; exit 1; fi` | Halts pipeline immediately on non-zero exit code without leaking sensitive output |
| **CI/CD & DevOps** | Configure timeouts & IAM Roles in CI | `aws s3 sync ./dist/ s3://prod-bucket/ --cli-connect-timeout 10 --cli-read-timeout 60` | Always use IAM Roles / OIDC instead of long-term access keys; set timeouts to prevent hung jobs |
