# Legacy WordPress Lift-and-Shift: Migrating a Dockerized Site to AWS EC2 with Terraform and CloudFront HTTPS

A rehost (lift-and-shift) portfolio project: a legacy containerized WordPress site is moved from a local laptop to a single Amazon EC2 host using infrastructure as code (Terraform), then secured with Amazon CloudFront HTTPS at the edge, AWS Systems Manager Session Manager instead of SSH, and automated, tested backups to Amazon S3.

> **Related project:** This is stage 1 of a two-stage migration story. Stage 2, [aws-wordpress-ha-migration](https://github.com/<your-username>/aws-wordpress-ha-migration), replatforms WordPress onto a highly available multi-AZ architecture (Auto Scaling Group, Application Load Balancer, RDS Multi-AZ, EFS, and an AWS DMS migration with change data capture). See [Phase 9](#phase-9-architectural-trade-offs--future-evolution).

---

## Target Architecture

![Target Architecture Diagram](docs/architecture-diagram.png)

*The diagram shows the final state after Phase 8.*

- **Build Path:** A local laptop running VS Code and Terraform provisions AWS resources (`terraform apply`), with remote state in Amazon S3 and native S3 state locking. Repository commits are pushed to GitHub.
- **Data Path (one-time):** The local MySQL container's database was migrated to the EC2 host with `mysqldump` -> `scp` -> MySQL import. This was an offline migration that required a short content freeze.
- **Traffic Path:** The visitor's browser connects over HTTPS on port 443 to Amazon CloudFront, which forwards origin traffic over HTTP on port 8000 to the WordPress container (Apache + WordPress) on an Ubuntu EC2 instance in the default VPC. WordPress talks to the MySQL container on the same host.
- **Operations Path:** The administrator connects through AWS Systems Manager Session Manager (no SSH, port 22 closed). A daily cron job backs up the database and `wp-content` to an encrypted S3 bucket, using the EC2 instance's IAM role.

---

## Unified Naming & Tagging Convention

All resources, components, and local configurations adhere strictly to the following project naming pattern:

`legacy-wp-[environment]-[component]`

- **AWS IAM Admin User:** `legacy-wp-dev-admin`
- **AWS EC2 Instance:** `legacy-wp-dev-ec2`
- **Security Group:** `legacy-wp-dev-sg` (final state: port 8000 from the CloudFront managed prefix list only; no SSH)
- **SSH Key Pair:** `legacy-wp-dev-keypair` (`~/.ssh/legacy-wp-dev-key`; used until Phase 8, then replaced by Session Manager)
- **CloudFront Distribution:** `legacy-wp-dev-cdn`
- **S3 State Bucket:** `legacy-wp-dev-tfstate-[account-id]`
- **S3 Backup Bucket:** `legacy-wp-dev-backups-[account-id]`
- **Docker Containers (local and on EC2):** `legacy-wp-local-wordpress`, `legacy-wp-local-mysql`
- **Standard Resource Tags:** `Project=legacy-wp`, `Environment=dev`, `ManagedBy=terraform`

> **Naming note:** The stage 2 project uses a different prefix (`wp-[environment]-[component]`). Its `wp-legacy-*` resources belong to that project's own simulated on-premises server, not to this project's `legacy-wp-*` resources.

---

## Implementation Log

### Phase 1: VS Code, Git & GitHub Setup
- Initialized public repository `aws-legacy-wordpress-ec2-cloudfront-migration`.
- Configured local WSL2 (Ubuntu) development environment on Windows 11 with VS Code and Git.
- Created directory hierarchy separating Terraform bootstrap code (`terraform/bootstrap`), main application infrastructure (`terraform/legacy-wp`), application files (`legacy-wordpress`), migration scripts (`scripts`), and documentation assets (`docs/screenshots`).
- Implemented a strict `.gitignore` policy to prevent tracking sensitive state artifacts (`.tfstate`), environment variables (`.env`), private key files (`*.pem`, `*.key`), database dumps (`*.sql`), and local media uploads (`wp-content/uploads/`).

![Phase 1 Directory Structure](docs/screenshots/01-repo-directory-structure.png)

---

### Phase 2: Linux & AWS Foundations
- Configured AWS CLI with an administrative IAM user (`legacy-wp-dev-admin`) in region `us-east-1` (strictly adhering to root account isolation guidelines).
- Established an active AWS Budget ($5.00/month threshold) with email alerts to enforce financial governance and catch potential resource drift.
- Generated a 4096-bit RSA SSH key pair (`~/.ssh/legacy-wp-dev-key`) within the native WSL2 Linux filesystem, applying strict POSIX permissions (`chmod 400`) required for SSH access.

![Phase 2 AWS Identity & Budget](docs/screenshots/02-aws-identity-and-budget.png)
![Phase 2 SSH Key Permissions](docs/screenshots/02-ssh-key-permissions.png)

---

### Phase 3: Docker & Local Legacy WordPress Stack
- Built a multi-container local stack in `legacy-wordpress/` using Docker Compose, pinning exact container image tags (`wordpress:6.4-apache` and `mysql:8.0`) to avoid environment drift and ensure reproducible local builds.
- Enforced credential isolation by parameterizing container environment variables inside a `.env` file (excluded from version control) while committing a sanitized `.env.example` template for collaboration.
- Launched the local stack (`legacy-wp-local-wordpress` and `legacy-wp-local-mysql`) on port 8000 (`http://localhost:8000`), completed initial site installation, and populated real blog content and image uploads to prepare for migration.

![Phase 3 Docker Compose Specification](docs/screenshots/03-docker-compose-file.png)
![Phase 3 Secret Isolation Verification](docs/screenshots/03-env-files-verification.png)
![Phase 3 Local WordPress Running](docs/screenshots/03-local-wordpress-running.png)

---

### Phase 4: Terraform Foundations & Cloud Infrastructure

#### Step 1: State Bootstrap
- Provisioned a dedicated Amazon S3 remote state bucket (`legacy-wp-dev-tfstate-[account-id]`) to decouple state storage from local developer machines.
- Enabled S3 bucket versioning for state recovery and strict public access blocks for security compliance.

![Phase 4 Terraform Bootstrap Success](docs/screenshots/04-terraform-bootstrap-success.png)

#### Step 2: Remote Backend
- Configured the main Terraform module (`terraform/legacy-wp/`) with an S3 remote backend (`legacy-wp-dev-tfstate-[account-id]`) and native state locking (`use_lockfile = true`).
- Verified remote backend state initialization and provider constraints.

![Phase 4 Terraform Backend Initialization](docs/screenshots/04-terraform-backend-init.png)

#### Step 3: Security Group & Key Pair
- Defined Terraform security group (`legacy-wp-dev-sg`) allowing SSH (port 22, administrative IP) and HTTP alongside unrestricted egress. This was the initial state; Phase 8 locks it down.
- Configured AWS key pair resource (`legacy-wp-dev-keypair`) leveraging the local WSL2 public key (`~/.ssh/legacy-wp-dev-key.pub`).

![Phase 4 Terraform Security & Keypair Code](docs/screenshots/04-terraform-security-code.png)

#### Step 4: EC2 Provisioning
- Provisioned infrastructure resources via Terraform: `aws_key_pair`, `aws_security_group` (`legacy-wp-dev-sg`), and an `aws_instance` (`legacy-wp-dev-ec2`) running Ubuntu 22.04 LTS on an encrypted 8 GB gp3 root volume.
- Verified successful cloud provisioning and captured the public IP output.

![Phase 4 Terraform Apply Success](docs/screenshots/04-terraform-apply-success.png)

---

### Phase 5: Remote Server Configuration

#### Step 1: SSH Connectivity
- Enforced strict private key permissions (`chmod 400`) on the local WSL2 filesystem (`~/.ssh/legacy-wp-dev-key`).
- Established remote administrative access over SSH to the Ubuntu 22.04 LTS EC2 instance (`<ec2-public-ip>`).

![Phase 5 SSH Connection Success](docs/screenshots/05-ssh-connection-success.png)

#### Step 2: Docker Runtime Setup
- Configured official Docker GPG keys and stable repositories on the Ubuntu 22.04 LTS remote host.
- Installed Docker Engine, containerd, and the Docker Compose plugin, and granted user privileges to run container commands.
- Verified runtime installation (`docker --version` and `docker compose version`).

![Phase 5 Docker Installation Success](docs/screenshots/05-docker-install-success.png)

---

### Phase 6: Data Migration & Cloud Deployment

#### Step 1: Local Database Export
- Extracted a full database snapshot (`db_backup.sql`) from the local `legacy-wp-local-mysql` container using `mysqldump` with `--no-tablespaces`.
- Verified export integrity, non-zero file size, and schema structure prior to cloud transfer.

![Phase 6 Local Database Export](docs/screenshots/06-local-db-export.png)

#### Step 2: Secure Data Transfer
- Transferred the local database backup (`db_backup.sql`) to the remote EC2 host using `scp` (over SSH).
- Verified file presence and integrity inside the remote `~/legacy-wordpress/` directory.

![Phase 6 Secure Data Transfer](docs/screenshots/06-scp-db-transfer.png)

#### Step 3: Remote Stack Launch & DB Import
- Launched the containerized WordPress and MySQL stack on the remote EC2 host using `docker compose up -d`.
- Imported the migrated SQL database snapshot (`db_backup.sql`) into the remote MySQL container.
- Verified database table creation and container runtime health.

![Phase 6 Remote Stack Launch and DB Import](docs/screenshots/06-remote-stack-launch-db-import.png)

#### Step 4: On-Host Application Verification
- Verified from inside the EC2 instance that the migrated WordPress application responds on `http://localhost:8000`. This proves the containers, database connection, and migrated content work on the host; public access is verified through CloudFront in Phase 7.
- Confirmed database connectivity, asset loading, and a successful container rehost.

![Phase 6 On-Host Application Verification](docs/screenshots/06-live-app-verification.png)

---

### Phase 7: Amazon CloudFront CDN & HTTPS Termination

#### Step 1: Provision CloudFront Distribution
- Provisioned Amazon CloudFront distribution (`legacy-wp-dev-cdn`) via Terraform with the EC2 public DNS name as the origin (`ec2-<ec2-public-ip>.compute-1.amazonaws.com`, HTTP only, origin port 8000).
- Configured the viewer protocol policy to redirect HTTP to HTTPS, with full header and cookie forwarding to the origin.

![Phase 7 CloudFront Provisioning Success](docs/screenshots/07-cloudfront-provision-success.png)

#### Step 2: Configure Cache Behaviors
- Configured ordered cache behaviors in Terraform to bypass edge caching for `/wp-admin/*` and `/wp-login.php`, ensuring authenticated session and backend form integrity.
- Kept the default caching rules for static site assets while forcing HTTPS viewer protocol policies.

![Phase 7 CloudFront Cache Behaviors](docs/screenshots/07-cloudfront-cache-behaviors.png)

#### Step 3: Update `wp-config.php`
- Added an `X-Forwarded-Proto` proxy header check to `wp-config.php` so WordPress detects HTTPS terminated at CloudFront and avoids infinite redirect loops.
- Explicitly defined `WP_HOME` and `WP_SITEURL` as `https://<distribution-id>.cloudfront.net` so all core application links resolve through the CDN domain rather than the raw EC2 origin.

![Phase 7 wp-config HTTPS Update](docs/screenshots/07-wp-config-https.png)

#### Step 4: End-to-End Verification
- Verified edge-to-origin connectivity and HTTPS redirection through CloudFront (`https://<distribution-id>.cloudfront.net`), with no mixed-content errors or redirect loops.

![Phase 7 CloudFront Verification](docs/screenshots/07-cloudfront-verification.png)

---

### Phase 8: Security Hardening, Automated Backups & Disaster Recovery

#### Step 1: Lock Down EC2 Security Group to CloudFront
- Updated Terraform security group rules (`legacy-wp-dev-sg`) to remove open internet HTTP access (`0.0.0.0/0`), restricting inbound traffic on origin port `8000` exclusively to the AWS CloudFront managed prefix list (`com.amazonaws.global.cloudfront.origin-facing`, `pl-58a01131` in `us-east-1`).
- Enforced that all incoming web traffic must pass through the CloudFront edge rather than hitting the origin directly.

![Phase 8 Security Group Lockdown](docs/screenshots/08-security-group-lockdown.png)

#### Step 2: Transition from SSH to AWS SSM Session Manager
- Removed port 22 (`SSH from Admin IP`) entirely from the EC2 security group, eliminating a public attack vector and static private key management.
- Validated secure, audited remote management via AWS Systems Manager (SSM) Session Manager, using the EC2 instance's IAM role instead of SSH keys.

![AWS SSM Session Manager Connection](docs/screenshots/08-ssm-session-connection.png)

#### Step 3: Container-Aware Backup Script & Encrypted S3 Integration
- Developed an automated backup script (`/usr/local/bin/legacy-wp-backup.sh`) that runs container-aware database dumps (`mysqldump`) against the MySQL container (`legacy-wp-local-mysql`) and compresses WordPress user content (`wp-content`) into tarballs.
- Configured synchronization to an encrypted Amazon S3 backup bucket (`legacy-wp-dev-backups-[account-id]`), authorized by the EC2 instance's IAM role.

![Database Backup Success S3 Upload](docs/screenshots/08-database-backup-success.png)

#### Step 4: Cron Automation & Log Verification
- Configured automated daily backup execution via root cron at 03:02 (`2 3 * * * /usr/local/bin/legacy-wp-backup.sh`), so backups run without manual effort.
- Inspected scheduled task logs (`/var/log/legacy-wp-backup.log`) to verify execution success and error handling.

![Cron Automation Success Verification](docs/screenshots/08-backup-cron-success.png)

#### Step 5: Disaster Recovery Restore Test & Resource Verification
- Downloaded the latest encrypted backup archive from S3 into an isolated test environment and provisioned a low-memory MySQL recovery container (`legacy-wp-restore-test`) tuned with `performance-schema=OFF` and a `64M` buffer pool.
- Verified complete WordPress schema integrity (12 tables, 9 posts/revisions, and the `admin` user account preserved).
- **Cleanup & Resource Hygiene:** Removed temporary test containers, cleared staging files from `/tmp`, verified via `docker ps` that only the primary containers remain active, and confirmed memory recovery via `free -h` (about 496 MiB available, with normal swap utilization).

![Disaster Recovery Backup Restore Test Success](docs/screenshots/08-backup-restore-test-success.png)
![Post-Test Cleanup and Resource Verification](docs/screenshots/08-resource-recovery-and-cleanup.png)

---

### Phase 9: Architectural Trade-offs & Future Evolution

#### Step 1: Where This Project Sits (Rehost vs. Replatform vs. Refactor)
The AWS migration strategies describe how much an application changes when it moves to the cloud. This project is the first stage of a three-stage path:

| Stage | Strategy | What changes | Project |
|---|---|---|---|
| 1 | **Rehost** (lift-and-shift) | Nothing in the application. The same containers move from a laptop to one EC2 instance. | This project |
| 2 | **Replatform** | Little application code. The database moves to Amazon RDS Multi-AZ, files move to Amazon EFS, and servers become a multi-AZ Auto Scaling Group behind an Application Load Balancer. | [aws-wordpress-ha-migration](https://github.com/<your-username>/aws-wordpress-ha-migration) |
| 3 | **Refactor / modernize** (future) | Container orchestration and application changes: ECS/Fargate or EKS, an object cache, and DNS on a custom domain. | Future work |

- **This project (rehost):**
  - *Pros:* Fast to deliver, identical runtime to the original thanks to Docker, and a low baseline cost for a single-server workload.
  - *Cons:* The single EC2 instance is a single point of failure, scaling is manual and vertical, the database shares the web server, backups are self-managed, and the database migration (`mysqldump` -> `scp` -> import) required downtime.
- **Stage 2 (replatform)** addresses each of those cons: multi-AZ servers with self-healing, a managed RDS database with a standby and automated backups, shared EFS storage, and an online database migration with AWS DMS change data capture for a short cutover.

#### Step 2: Stage 3 Blueprint (Future Modernization)
Building on the stage 2 platform, a future modernization would replace EC2 instances with containers on a managed orchestrator and add caching and DNS:

```text
[ Route 53 (DNS, requires a registered domain) ]
       │
       ▼
[ Amazon CloudFront (CDN & Edge Caching) ]
       │
       ▼
[ Application Load Balancer (Multi-AZ Public Subnets) ]
       │
       ▼
[ Amazon ECS / Fargate Service (Private Subnets, Auto Scaling) ]
       │   ├──► WordPress task 1
       │   └──► WordPress task 2
       │
       ├──► [ Amazon EFS ] (Shared wp-content)
       ├──► [ Amazon RDS MySQL Multi-AZ ] (Primary + Standby)
       └──► [ Amazon ElastiCache (Redis) ] (Object Cache & Sessions)
```