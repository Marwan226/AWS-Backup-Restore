![AWS Backup & Restore](images/banner.png)

# AWS Backup and Restore: EC2, EBS, EFS and S3

A hands-on project that uses **AWS Backup** as one central place to protect four different resource types (EC2, EBS, EFS and S3) and then restore each of them into a new, separate resource. A job that shows *Completed* is not treated as proof on its own: the project also checks that the restored data is readable and correct.

![Architecture](images/architecture.png)

*Architecture: AWS Backup protects the four resource types and restores each one into a separate new resource.*

## Documentation

The full written report for this project, with the same steps, screenshots, results and troubleshooting, is in the [docs](docs/) folder:

- [AWS-Backup-Restore-Report.pdf](docs/AWS-Backup-Restore-Report.pdf): 37 pages, clickable contents on page 2.
- [AWS-Backup-Restore-Report.docx](docs/AWS-Backup-Restore-Report.docx): editable Word version.

## Table of contents

1. [Documentation](#documentation)
2. [Overview](#overview)
3. [Architecture and flow](#architecture-and-flow)
4. [Environment](#environment)
5. [Prerequisites and cost control](#prerequisites-and-cost-control)
6. [Step by step guide](#step-by-step-guide)
   - [Phase A. Prepare the test resources](#phase-a-prepare-the-test-resources) (steps 1 to 12)
   - [Phase B. Configure AWS Backup and take backups](#phase-b-configure-aws-backup-and-take-backups) (steps 13 to 21)
   - [Phase C. Restore and validate](#phase-c-restore-and-validate) (steps 22 to 31)
7. [Verification and results](#verification-and-results)
8. [Problems observed in our run](#problems-observed-in-our-run)
9. [Troubleshooting reference](#troubleshooting-reference)
10. [Security, availability and cost notes](#security-availability-and-cost-notes)
11. [Cleanup](#cleanup)
12. [Evidence coverage](#evidence-coverage)

## Overview

| Resource | Role in the project | Restore validation |
|---|---|---|
| Amazon EC2 | Linux server running an Apache web server with a test page and a test file | The restored instance serves the page and contains the test file |
| Amazon EBS | Separate 3 GiB data volume holding a test file | The restored volume is attached, mounted without formatting, and the file is read |
| Amazon EFS | Shared network file system holding a test file | The restored file system is mounted and the file is read |
| Amazon S3 | Private bucket holding test objects | Objects restored into a different bucket match in name and content |

### Key concepts

| Term | Meaning |
|---|---|
| Backup | A copy of data taken at a specific point in time |
| Recovery point | The stored copy that a restore can start from |
| Backup vault | The logical container that stores and organizes recovery points |
| Backup plan | Rules that set when backups run and how long they are kept |
| Restore job | The operation that creates a new resource from a recovery point |

> **Scope rule.** Originals are never replaced during a restore. Every restore creates a new, independent resource, and the originals are kept until all checks are finished.

## Architecture and flow

1. Create the four resources and place a distinct test file or object in each.
2. Prepare AWS Backup: confirm the resource types and create the backup vault.
3. Create a backup plan with a daily schedule and 7-day retention.
4. Assign the four resources to the plan.
5. Run one on-demand backup per resource instead of waiting for the daily schedule.
6. Check that every backup job completed and a recovery point exists.
7. Restore each recovery point into a new, separate resource and validate its content.

| Service | Purpose | Why it is needed |
|---|---|---|
| AWS Backup | Plans, on-demand backups and restores | One central place for all four resource types |
| Amazon EC2 | Runs Linux and Apache | Tests restore of a server and its application |
| Amazon EBS | Block storage | Tests restore of an independent data volume |
| Amazon EFS | Network file system | Tests restore of shared files |
| Amazon S3 | Object storage | Tests restore of objects into a separate bucket |
| Amazon VPC | Network and subnets | Connects EC2 and EFS and controls access |
| Security groups | Traffic control | Allow HTTP, NFS and SSH only where needed |
| IAM | Backup role | The provided role was used; no IAM policies were created or edited |

## Environment

| Item | Value |
|---|---|
| Region / AZ | us-east-1 (N. Virginia) / us-east-1a |
| VPC | marwan&eslam |
| Subnet | project-subnet-public1-us-east-1a |
| EC2 security group | marwan-backup-ec2-sg |
| EFS security group | marwan-backup-efs-sg |
| Original EC2 | marwan-backup-ec2 (t3.micro) |
| Original EBS | marwan-backup-ebs (gp3, 3 GiB, us-east-1a) |
| Original EFS | marwan-backup-efs |
| Original S3 bucket | marwan-backup-test |
| Backup vault | marwan-academy-backup-vault |
| Backup plan | marwan-academy-backup-plan |
| IAM role in backup jobs | Default role |

> **Naming note.** The test strings written to files keep the `GROUP-A1` prefix, for example `GROUP-A1-EC2-BACKUP-TEST-2026`. Resource names use the `marwan-` prefix. Resource IDs and the account ID are left out of this README.

## Prerequisites and cost control

- **Account:** an AWS account with permission to create EC2, EBS, EFS and S3 resources and to use AWS Backup (plans, on-demand backups, restore jobs).
- **IAM:** the backup role provided for the project. No IAM policies were created or changed.
- **Tools:** a browser for the AWS Management Console and a terminal (SSH client).
- **Region:** everything is created in us-east-1.
- **Cost:** smallest practical sizes (t3.micro, a 3 GiB volume, small text files, 7-day retention). Clean up when the evidence is saved.

## Step by step guide

The project has three phases. Each step shows the goal, the procedure, the real screenshots from the run, and any problem seen while running it. Steps tagged *Screenshot to be added* have no screenshot yet; nothing is assumed for them beyond the expected outcome.


---

## Phase A. Prepare the test resources

<a id="step-1"></a>
### 1. Confirm the Region

*Screenshot to be added*

**Goal.** Use one Region for every resource so backups and restores are easy to find.

**Where.** AWS Console > Region selector (top right).

**Procedure**

1. Select US East (N. Virginia), us-east-1.
2. Open EC2 and check that the Region shown is correct.

> **Result.** The Region shown in the console in every screenshot is United States (N. Virginia).

> *Screenshot to be added: AWS Console showing the Region selector set to US East (N. Virginia).*


<a id="step-2"></a>
### 2. Prepare the security groups

*Partial evidence*

**Goal.** Allow HTTP for the web page test and SSH for administration, and allow NFS from the instance to EFS.

**Where.** EC2 > Network & Security > Security Groups.

**Procedure**

1. EC2 group marwan-backup-ec2-sg: HTTP (TCP 80) and SSH (TCP 22).
2. EFS group marwan-backup-efs-sg: NFS (TCP 2049) with the EC2 security group as the source, not the whole internet.

> **Result.** The EFS group and its NFS rule are shown in Step 08. The EC2 group creation screen is pending.

> *Screenshot to be added: Security group marwan-backup-ec2-sg with inbound rules HTTP 80 and SSH 22.*


<a id="step-3"></a>
### 3. Create the original EC2 instance

*Partial evidence*

**Goal.** Create a Linux server to host Apache and a test file.

**Where.** EC2 > Instances > Launch instances.

**Procedure**

1. Name marwan-backup-ec2, Amazon Linux 2023, t3.micro.
2. Subnet project-subnet-public1-us-east-1a, security group marwan-backup-ec2-sg, key pair Marwan.
3. Wait for Running and passed status checks.

![Figure 1](images/step-03-2596ff8d.jpg)

*Figure 1. EC2 instances list: the original instance (3/3 checks passed) and, later, the restored instance (Initializing).*

> **Result.** The original instance the original instance is Running, type t3.micro, in us-east-1a, with 3/3 status checks passed.

> *Screenshot to be added: EC2 Launch instance summary for marwan-backup-ec2.*


<a id="step-4"></a>
### 4. Connect and install Apache

*Evidence captured*

**Goal.** Run a simple web server that can be tested again after the restore.

**Where.** EC2 > Instances > Connect (SSH client).

**Procedure**

1. Update packages and install httpd, then enable and start it.
2. Create a simple index.html page titled "Group A1 - AWS Backup Lab".
3. Create the EC2 test file and check the service, the file and the page.

```bash
sudo dnf update -y
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo mkdir -p /opt/group-a1-test
echo "GROUP-A1-EC2-BACKUP-TEST-2026" | sudo tee /opt/group-a1-test/ec2-test.txt
sudo systemctl status httpd --no-pager
cat /opt/group-a1-test/ec2-test.txt
curl http://localhost/
```

![Figure 2](images/step-04-d3c40044.jpg)

*Figure 2. Installing Apache (httpd 2.4.68) with dnf on Amazon Linux 2023.*

![Figure 3](images/step-04-a36e5ae3.jpg)

*Figure 3. httpd is active (running), listening on port 80, and the EC2 test file shows GROUP-A1-EC2-BACKUP-TEST-2026.*

![Figure 4](images/step-04-b7f72611.jpg)

*Figure 4. The test page is served in the browser from the original instance.*

> **Result.** Apache is active (running) since 2026-10-11 21:39:01 UTC and listens on port 80. The test file returns GROUP-A1-EC2-BACKUP-TEST-2026. The page "Group A1 - AWS Backup Lab" shows "Original EC2 web server is working."


<a id="step-5"></a>
### 5. Create a separate EBS data volume

*Evidence captured*

**Goal.** Create a disk separate from the system disk to hold backup test data.

**Where.** EC2 > Elastic Block Store > Volumes > Create volume, then Actions > Attach volume.

**Procedure**

1. Create the volume in the same Availability Zone as the instance (us-east-1a).
2. Attach it to marwan-backup-ec2.

| Setting | Value |
|---|---|
| Name | marwan-backup-ebs |
| Volume ID | <volume-id> |
| Type / size | gp3 / 3 GiB |
| IOPS / throughput | 3000 / 125 |
| Availability Zone | us-east-1a (use1-az4) |
| State | Available (before attach) |

![Figure 5](images/step-05-176979db.jpg)

*Figure 5. Volume <volume-id> (marwan-backup-ebs): 3 GiB gp3, state Available, created Oct 12, 2026.*

![Figure 6](images/step-05-cae3f665.jpg)

*Figure 6. lsblk after attaching: the new 3G disk nvme1n1 appears next to the 8G system disk nvme0n1.*

> **Result.** The new 3G device nvme1n1 has no file system and no mount point yet, as expected for a new empty volume.


<a id="step-6"></a>
### 6. Format the EBS volume and create the data file

*Evidence captured*

**Goal.** Create a file system on the empty disk once, mount it, and place a test file on it.

**Where.** Terminal on marwan-backup-ec2.

**Procedure**

1. Identify the new disk with lsblk by its size and the missing file system.
2. Run mkfs only on the new empty disk, never on the system disk.
3. Mount it and write the EBS test file.

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
sudo mkfs -t ext4 /dev/sdb
sudo mkdir -p /mnt/group-a1-ebs
sudo mount /dev/sdb /mnt/group-a1-ebs
echo "GROUP-A1-EBS-BACKUP-TEST-2026" | sudo tee /mnt/group-a1-ebs/ebs-test.txt
cat /mnt/group-a1-ebs/ebs-test.txt
df -h /mnt/group-a1-ebs
```

![Figure 7](images/step-06-8d740c57.jpg)

*Figure 7. EBS attached as /dev/sdb; the first mkfs attempt fails, the second attempt with /dev/sdb creates the ext4 file system.*

![Figure 8](images/step-06-528e6bda.jpg)

*Figure 8. Mount, test file written and read back, and df shows /dev/nvme1n1 (2.9G) mounted on /mnt/group-a1-ebs.*

> **Observed in our run**
> - **mkfs failed first:** the command used "nvme1n1" without the /dev/ prefix and returned "The file nvme1n1 does not exist and no size was specified."
> - **Fix:** the volume is attached as /dev/sdb (the console shows this), so mkfs was run on /dev/sdb and succeeded.
> - **Typo:** "udo mount DEVICE ..." returned "udo: command not found".
> - **Placeholder left in the command:** the next command still contained the word DEVICE and returned "special device DEVICE does not exist". The final mount used /dev/sdb and worked.

> **Result.** The file contains GROUP-A1-EBS-BACKUP-TEST-2026, and df shows the volume mounted with 2.9G size and 1% used.


<a id="step-7"></a>
### 7. Create the EFS file system

*Evidence captured*

**Goal.** Create a network file system to test backup and restore of shared files.

**Where.** EFS > File systems > Create file system (Customize).

**Procedure**

1. Name marwan-backup-efs and keep encryption at rest enabled.
2. Automatic backups were left enabled in the creation form.
3. Throughput mode: Enhanced / Elastic.

| Setting | Value |
|---|---|
| Name | marwan-backup-efs |
| File system ID | <efs-id> |
| VPC | marwan&eslam (<vpc-id>) |
| Availability | One Zone, us-east-1a |
| Encryption at rest | Enabled |
| Throughput | Enhanced, Elastic |

![Figure 9](images/step-07-78ab7b4c.jpg)

*Figure 9. Create file system dialog with the name marwan-backup-efs and the VPC selected.*

![Figure 10](images/step-07-c6a01562.jpg)

*Figure 10. File system settings: name marwan-backup-efs, One Zone in us-east-1a, automatic backups enabled.*

![Figure 11](images/step-07-a24fc9be.jpg)

*Figure 11. Encryption at rest enabled and throughput mode set to Enhanced / Elastic.*

> **Observed in our run**
> - **Different from the steps file:** the steps file suggests a Regional file system. The real run chose One Zone in us-east-1a, which keeps the file system in the same Availability Zone as the instance.


<a id="step-8"></a>
### 8. Set up the EFS mount target and security group

*Evidence captured*

**Goal.** Let the instance reach EFS over NFS (TCP 2049).

**Where.** EFS > Create > Network access, then EC2 > Security Groups > Edit inbound rules.

**Procedure**

1. Create a mount target in us-east-1a.
2. Attach the security group marwan-backup-efs-sg to the mount target, not to the instance.
3. Allow NFS (TCP 2049) from the EC2 security group only.

| Setting | Value |
|---|---|
| Mount target AZ | us-east-1a (IPv4 only) |
| Mount target security group | marwan-backup-efs-sg (<sg-id>) |
| Inbound rule | NFS, TCP 2049 |
| Rule source | <sg-id> (marwan-backup-ec2-sg) |

![Figure 12](images/step-08-4b623457.jpg)

*Figure 12. EFS network access: mount target in us-east-1a with marwan-backup-efs-sg selected from the security group list.*

![Figure 13](images/step-08-6b0f2a25.jpg)

*Figure 13. Inbound rule on marwan-backup-efs-sg: NFS, TCP 2049, source is the EC2 security group.*

> **Result.** NFS is open only from the instance security group, not to 0.0.0.0/0.


<a id="step-9"></a>
### 9. Mount EFS and create the test file

*Evidence captured*

**Goal.** Confirm that EFS works and holds data that can be backed up.

**Where.** Terminal on marwan-backup-ec2.

**Procedure**

1. Install amazon-efs-utils.
2. Create the mount point and mount the file system with TLS.
3. Write the EFS test file and check it with df.

```bash
sudo dnf install -y amazon-efs-utils
sudo mkdir -p /mnt/marwan-efs
sudo mount -t efs -o tls <efs-id>:/ /mnt/marwan-efs
echo "GROUP-A1-EFS-BACKUP-TEST-2026" | sudo tee /mnt/marwan-efs/efs-test.txt
df -h /mnt/marwan-efs
```

![Figure 14](images/step-09-58d7714e.jpg)

*Figure 14. amazon-efs-utils installed, EFS mounted on /mnt/marwan-efs, test file written. The EFS Attach dialog is open behind the terminal.*

> **Observed in our run**
> - **First mount failed:** the command was typed as "... <efs-id>:/mnt/marwan-efs" (the :/ was joined to the path) and returned "can't find in /etc/fstab".
> - **Fix:** the command was re-run with "<efs-id>:/ /mnt/marwan-efs" and mounted correctly.
> - **Different path:** the mount point used is /mnt/marwan-efs instead of /mnt/group-a1-efs from the steps file.

> **Result.** The file contains GROUP-A1-EFS-BACKUP-TEST-2026 and df shows the file system mounted on /mnt/marwan-efs.


<a id="step-10"></a>
### 10. Create the original S3 bucket

*Screenshot to be added*

**Goal.** Create a private bucket with versioning to hold test objects.

**Where.** S3 > Buckets > Create bucket.

**Procedure**

1. Bucket name marwan-backup-test, Region us-east-1.
2. Block Public Access: all options on.
3. Bucket Versioning: Enabled (AWS Backup for S3 requires it).
4. Default encryption: SSE-S3.

> **Result.** The bucket marwan-backup-test is selected for the backup plan in Step 16.

> *Screenshot to be added: S3 bucket marwan-backup-test: Properties showing Versioning enabled and Block Public Access on.*


<a id="step-11"></a>
### 11. Upload the S3 test objects

*Screenshot to be added*

**Goal.** Add objects whose names and contents can be checked after the restore.

**Where.** S3 > marwan-backup-test > Objects.

**Procedure**

1. Create a folder named reports.
2. Upload s3-test.txt to the root of the bucket.
3. Upload report.txt into reports/.

| Setting | Value |
|---|---|
| s3-test.txt content | GROUP-A1-S3-BACKUP-TEST-2026 / This object is used to validate AWS Backup restore. |
| reports/report.txt content | GROUP-A1-REPORT-TEST-2026 / Original report for restore validation. |

> *Screenshot to be added: S3 bucket listing showing s3-test.txt and the reports/ folder with report.txt.*


<a id="step-12"></a>
### 12. Verify the original resources

*Evidence captured*

**Goal.** Make sure every resource holds its test data before the first backup. This is the reference for the restore comparison.

**Where.** Terminal on marwan-backup-ec2 and the S3 console.

**Procedure**

1. Read the three test files on the instance.
2. Record the resource IDs listed in the Environment section.

```bash
cat /opt/group-a1-test/ec2-test.txt
cat /mnt/group-a1-ebs/ebs-test.txt
cat /mnt/marwan-efs/efs-test.txt
```

![Figure 15](images/step-12-3d8de848.jpg)

*Figure 15. All three original test files read back correctly from the instance terminal.*

> **Result.** Output shows GROUP-A1-EC2-BACKUP-TEST-2026, GROUP-A1-EBS-BACKUP-TEST-2026 and GROUP-A1-EFS-BACKUP-TEST-2026.

> *Screenshot to be added: S3 console: contents of s3-test.txt and reports/report.txt.*

> **Checkpoint | Phase A.** EC2 with Apache, a mounted EBS data volume, a mounted EFS file system, and a private S3 bucket, each with its own test file. Backups start only after these are confirmed.


---

## Phase B. Configure AWS Backup and take backups

<a id="step-13"></a>
### 13. Open AWS Backup and check service settings

*Screenshot to be added*

**Goal.** Make sure AWS Backup manages all four resource types.

**Where.** AWS Console > AWS Backup > Settings.

**Procedure**

1. Open AWS Backup in us-east-1.
2. In Settings, check that EC2, EBS, EFS and S3 are enabled for management, and save if the console asks.

> *Screenshot to be added: AWS Backup > Settings showing EC2, EBS, EFS and S3 enabled.*


<a id="step-14"></a>
### 14. Create the backup vault

*Evidence captured*

**Goal.** Create the container that stores the recovery points.

**Where.** AWS Backup > Vaults > Create backup vault.

**Procedure**

1. Enter the vault name and use the default AWS Backup encryption key.

| Setting | Value |
|---|---|
| Backup vault name | marwan-academy-backup-vault |
| Encryption key | Default AWS Backup key |

![Figure 16](images/step-14-0687ea5d.jpg)

*Figure 16. Vault marwan-academy-backup-vault created successfully; it has 0 recovery points so far.*

> **Result.** The console confirms the vault was created. The recovery points list is empty, as expected for a new vault.


<a id="step-15"></a>
### 15. Create the backup plan

*Partial evidence*

**Goal.** Make backups repeat automatically on a daily schedule with 7-day retention.

**Where.** AWS Backup > Backup plans > Create backup plan.

**Procedure**

1. Build a new plan named marwan-academy-backup-plan with a daily rule.
2. Retention: delete after 7 days. Destination vault: marwan-academy-backup-vault.

| Setting | Value |
|---|---|
| Backup plan | marwan-academy-backup-plan |
| Frequency | Daily |
| Retention | 7 days |
| Destination vault | marwan-academy-backup-vault |

> **Result.** The success banner for plan marwan-academy-backup-plan is visible in the screenshot of the next step.

> *Screenshot to be added: Backup plan marwan-academy-backup-plan: rule with Daily frequency, 7-day retention and the destination vault.*


<a id="step-16"></a>
### 16. Assign the resources to the plan

*Evidence captured*

**Goal.** Attach EC2, EBS, EFS and S3 to the daily plan.

**Where.** AWS Backup > Backup plans > marwan-academy-backup-plan > Assign resources.

**Procedure**

1. Select the resources by type and ID so only the four test resources are covered.
2. Use the provided backup role (shown as Default role in the jobs).

| Setting | Value |
|---|---|
| EBS volume | <volume-id> |
| EC2 instance | the original instance |
| EFS file system | <efs-id> |
| S3 bucket | marwan-backup-test |

![Figure 17](images/step-16-6f7021dd.jpg)

*Figure 17. Backup plan created; the resource assignment lists the EBS volume, EC2 instance, EFS file system and S3 bucket.*

> **Result.** All four resource types are selected under the plan. The console notes that S3 buckets must have versioning enabled.


<a id="step-17"></a>
### 17. On-demand backup of EC2

*Evidence captured*

**Goal.** Take an immediate backup of the server instead of waiting for the daily schedule.

**Where.** AWS Backup > Protected resources > Create on-demand backup.

**Procedure**

1. Choose the vault marwan-academy-backup-vault and an IAM role, then create the backup and wait for Completed.

| Setting | Value |
|---|---|
| Resource | marwan-backup-ec2  |
| Vault | marwan-academy-backup-vault |
| Retention | 35 days (see note) |

![Figure 18](images/step-17-5ed04e7b.jpg)

*Figure 18. Create on-demand backup form: vault marwan-academy-backup-vault and the IAM role option.*

![Figure 19](images/step-17-b038034e.jpg)

*Figure 19. Backup job: EC2, Completed, 11 GiB, Oct 12, 2026 17:13:23 to 17:15:27 (UTC+03:00).*

> **Observed in our run**
> - **IAM role:** the form offered "Create default role", and the jobs show the IAM role as Default role.
> - **Retention:** this EC2 recovery point shows a retention period of 35 days, while the EBS and EFS recovery points show 7 days. The plan rule is set to 7 days; this on-demand backup shows a different value.

> **Result.** Status Completed. Backup size 11 GiB, duration about 2 minutes.


<a id="step-18"></a>
### 18. On-demand backup of EBS

*Evidence captured*

**Goal.** Take a separate recovery point of the data volume.

**Where.** AWS Backup > Protected resources.

**Procedure**

1. Select the data volume <volume-id> (not the root volume) and start the backup.

![Figure 20](images/step-18-a5b49e18.jpg)

*Figure 20. Backup job: EBS, Completed, 3 GiB, 7 days retention.*

> **Result.** Status Completed. Created 17:19:27, completed 17:20:28 (UTC+03:00) on Oct 12, 2026.


<a id="step-19"></a>
### 19. On-demand backup of EFS

*Evidence captured*

**Goal.** Protect the shared file system.

**Where.** AWS Backup > Protected resources.

**Procedure**

1. Select <efs-id> and start the backup.

![Figure 21](images/step-19-6dee609d.jpg)

*Figure 21. Backup job: EFS, Completed, 141 B, 7 days retention.*

> **Result.** Status Completed. Created 17:18:00, completed 17:18:06 (UTC+03:00). Backup size 141 B.


<a id="step-20"></a>
### 20. On-demand backup of S3

*Screenshot to be added*

**Goal.** Protect the objects in the original bucket.

**Where.** AWS Backup > Protected resources.

**Procedure**

1. Confirm versioning is enabled, then start an on-demand backup of the bucket marwan-backup-test and wait for Completed.

> *Screenshot to be added: Backup job details for the S3 bucket marwan-backup-test with status Completed.*


<a id="step-21"></a>
### 21. Review backup jobs and recovery points

*Screenshot to be added*

**Goal.** Confirm all four backups completed before any restore starts.

**Where.** AWS Backup > Jobs > Backup jobs, and Vaults > marwan-academy-backup-vault > Recovery points.

**Procedure**

1. Check each job status and match resource type and ID with the IDs recorded in Step 12.
2. Open the vault and confirm a recovery point exists for each type.

> **Result.** Completed jobs captured so far: EC2, EBS and EFS (see the three job screenshots above). The S3 job and the combined lists are pending.

> *Screenshot to be added: AWS Backup > Jobs > Backup jobs list showing all four jobs Completed.*

> *Screenshot to be added: Vault marwan-academy-backup-vault > Recovery points list with one recovery point per resource type.*

> **Checkpoint | Phase B.** A valid recovery point must exist for EC2, EBS, EFS and S3 in marwan-academy-backup-vault before Phase C.


---

## Phase C. Restore and validate

<a id="step-22"></a>
### 22. Restore EC2 to a new instance

*Evidence captured*

**Goal.** Create a new server from the recovery point without touching the original.

**Where.** AWS Backup > Vaults > marwan-academy-backup-vault > Recovery points > Restore.

**Procedure**

1. Select the EC2 recovery point and choose Restore.
2. Set instance type, VPC, subnet and security group.
3. Start the restore and wait for the restore job to complete.

| Setting | Value |
|---|---|
| Instance type | t3.micro (2 vCPU, 1 GiB RAM) |
| VPC | marwan&eslam (<vpc-id>) |
| Subnet | <subnet-id> | project-subnet-public1-us-east-1a |
| Security group | marwan-backup-ec2-sg |

![Figure 22](images/step-22-7f1ec4be.jpg)

*Figure 22. Restore backup form for EC2: instance type, VPC, subnet and security group.*

![Figure 23](images/step-22-e67aa06f.jpg)

*Figure 23. Restore job: EC2, Completed, restored resource the restored instance.*

> **Result.** Restore job Completed, 11 GiB. Created 17:48:58, completed 17:50:15 (UTC+03:00) on Oct 12, 2026. The new instance ID the restored instance is different from the original the original instance. The EC2 list screenshot in Step 03 shows it as Running with status checks still Initializing at that moment.


<a id="step-23"></a>
### 23. Validate the restored EC2

*Screenshot to be added*

**Goal.** Show that the restored instance really works: the page loads, Apache runs, and the test file exists.

**Where.** EC2 > Instances > restored instance.

**Procedure**

1. Open http://RESTORED_PUBLIC_IP/ and check the page title "Group A1 - AWS Backup Lab".
2. Connect to the instance and run the checks below.

```bash
sudo systemctl status httpd --no-pager
curl http://localhost/
cat /opt/group-a1-test/ec2-test.txt
```

> **Result.** Expected: httpd active (running) and the file shows GROUP-A1-EC2-BACKUP-TEST-2026. This result is not yet shown in a screenshot.

> *Screenshot to be added: Restored instance the restored instance: web page opened in the browser.*

> *Screenshot to be added: Restored instance terminal: httpd status, curl output and ec2-test.txt content.*


<a id="step-24"></a>
### 24. Restore EBS as a new volume

*Screenshot to be added*

**Goal.** Restore the data disk as an independent volume.

**Where.** AWS Backup > Vaults > marwan-academy-backup-vault > Recovery points > Restore.

**Procedure**

1. Select the EBS recovery point and restore it to a new volume in the same Availability Zone as the restored instance (us-east-1a).
2. Wait for the restore job to complete and find the new volume in EC2 > Volumes.

> *Screenshot to be added: Restore job details for the EBS volume with status Completed.*

> *Screenshot to be added: EC2 > Volumes showing the new restored volume in Available state.*


<a id="step-25"></a>
### 25. Attach and mount the restored EBS without formatting

*Screenshot to be added*

**Goal.** Read the original file from the restored volume.

**Where.** EC2 > Volumes > Actions > Attach volume, then the terminal on the restored instance.

**Procedure**

1. Attach the restored volume to the restored instance.
2. Find the new device with lsblk -f and mount it read-only.
3. Never run mkfs on the restored volume; it would erase the data.

```bash
lsblk -f
sudo mkdir -p /mnt/group-a1-ebs-restored
sudo mount -o ro /dev/DEVICE /mnt/group-a1-ebs-restored
cat /mnt/group-a1-ebs-restored/ebs-test.txt
```

> **Result.** Expected: GROUP-A1-EBS-BACKUP-TEST-2026. This result is not yet shown in a screenshot. Replace DEVICE with the real device name shown by lsblk -f.

> *Screenshot to be added: Terminal: lsblk -f, read-only mount of the restored volume and the content of ebs-test.txt.*


<a id="step-26"></a>
### 26. Restore EFS to a new file system

*Screenshot to be added*

**Goal.** Create an independent EFS from the recovery point.

**Where.** AWS Backup > Vaults > marwan-academy-backup-vault > Recovery points > Restore.

**Procedure**

1. Select the EFS recovery point and choose to restore to a new file system.
2. Wait for the restore job to complete and note the new file system ID.

> *Screenshot to be added: Restore job details for EFS with status Completed, and the new file system in the EFS console.*


<a id="step-27"></a>
### 27. Create mount targets for the restored EFS

*Screenshot to be added*

**Goal.** Allow the restored instance to reach the restored file system.

**Where.** EFS > File systems > restored file system > Network.

**Procedure**

1. Create a mount target in the Availability Zone of the restored instance.
2. Use a security group that allows NFS (TCP 2049) from the restored instance.

> *Screenshot to be added: Restored EFS > Network tab with the mount target in Available state.*


<a id="step-28"></a>
### 28. Mount the restored EFS and verify the data

*Screenshot to be added*

**Goal.** Prove the original file came back in the new file system.

**Where.** Terminal on the restored instance.

**Procedure**

1. Mount the restored file system with its new ID and read the file.

```bash
sudo mkdir -p /mnt/group-a1-efs-restored
sudo mount -t efs -o tls RESTORED_EFS_ID:/ /mnt/group-a1-efs-restored
cat /mnt/group-a1-efs-restored/efs-test.txt
```

> **Result.** Expected: GROUP-A1-EFS-BACKUP-TEST-2026. This result is not yet shown in a screenshot.

> *Screenshot to be added: Terminal: restored EFS mounted and efs-test.txt content.*


<a id="step-29"></a>
### 29. Create the S3 destination bucket

*Screenshot to be added*

**Goal.** Create a separate private bucket to receive the restored objects.

**Where.** S3 > Buckets > Create bucket.

**Procedure**

1. Use a new unique name, Region us-east-1, Block Public Access on, Versioning enabled, SSE-S3.

> *Screenshot to be added: New destination bucket with Block Public Access on and Versioning enabled.*


<a id="step-30"></a>
### 30. Restore S3 data to the new bucket

*Screenshot to be added*

**Goal.** Restore the objects into a different bucket, leaving the original unchanged.

**Where.** AWS Backup > Vaults > marwan-academy-backup-vault > Recovery points > Restore.

**Procedure**

1. Select the S3 recovery point, choose the destination bucket and start the restore. Wait for Completed.

> *Screenshot to be added: S3 restore job with status Completed and the destination bucket.*


<a id="step-31"></a>
### 31. Verify the restored S3 bucket

*Screenshot to be added*

**Goal.** Prove object names and contents match the originals.

**Where.** S3 > restored bucket.

**Procedure**

1. Check that s3-test.txt and reports/report.txt exist and that their content matches.
2. Check that Block Public Access is still fully enabled.

> *Screenshot to be added: Restored bucket listing s3-test.txt and reports/report.txt, with their contents.*

> **Checkpoint | Phase C.** Four independent restore targets, with a working web page, a readable EBS file, a readable EFS file and matching S3 objects. If any check fails, record the cause and fix it before calling the project complete.

---

## Verification and results

All times are Oct 12, 2026, UTC+03:00 (console timestamps).

| Resource | Backup job | Backup time | Retention | Restore | Functional validation |
|---|---|---|---|---|---|
| EC2 | Completed, 11 GiB | 17:13:23 to 17:15:27 | 35 days | Completed, 17:48:58 to 17:50:15 | Pending |
| EBS | Completed, 3 GiB | 17:19:27 to 17:20:28 | 7 days | Pending | Pending |
| EFS | Completed, 141 B | 17:18:00 to 17:18:06 | 7 days | Pending | Pending |
| S3 | Pending | Pending | Pending | Pending | Pending |

"Pending" means the evidence has not been captured yet. It does not mean the step failed.

| Test | Expected result | Status from evidence |
|---|---|---|
| 1. Backup jobs | Successful jobs for EC2, EBS, EFS and S3 | EC2, EBS, EFS captured; S3 pending |
| 2. Recovery points | A valid recovery point per resource type | Jobs show recovery points for EC2, EBS, EFS; vault list pending |
| 3. EC2 functional restore | Page loads, Apache active, test file present | Restore job Completed; page and terminal checks pending |
| 4. EBS file restore | `ebs-test.txt` matches the original | Pending |
| 5. EFS file restore | `efs-test.txt` matches the original | Pending |
| 6. S3 object restore | Both objects match by name, path and content | Pending |
| 7. Originals untouched | Original resources still exist and are unchanged | Original instance still Running next to the restored one |
| 8. Restore jobs | Completed restore job for each type | EC2 captured; EBS, EFS, S3 pending |

## Problems observed in our run

These were visible in the terminal and console screenshots. The terminal problems were fixed during the project.

| Where | Problem seen | Cause | Fix |
|---|---|---|---|
| Step 6 (EBS) | `mkfs`: "The file nvme1n1 does not exist and no size was specified." | Device typed without the `/dev/` prefix | Used `/dev/sdb`, the device name shown in the console |
| Step 6 (EBS) | `-bash: udo: command not found` | Typo in `sudo` | Retyped the command |
| Step 6 (EBS) | `mount: special device DEVICE does not exist` | The placeholder word DEVICE was not replaced | Mounted `/dev/sdb` on `/mnt/group-a1-ebs` |
| Step 9 (EFS) | `mount:` could not find the target in `/etc/fstab` | Target path joined to the file system ID in the command | Re-ran the command with the file system ID, then `:/`, then the mount path |
| Step 17 (EC2 backup) | Recovery point retention shows 35 days instead of 7 | The on-demand backup used a different retention than the plan rule | Noted; the plan rule is set to 7 days |

## Troubleshooting reference

| Problem | Likely cause | What to check |
|---|---|---|
| Resource not found in AWS Backup | Wrong Region or type not enabled | Use us-east-1 and the AWS Backup settings |
| Backup job Failed | Missing permissions or a resource issue | Open the job details and read the error |
| No recovery point | Backup not completed, or a different vault | Check the backup jobs and the vault |
| Restored EC2 does not answer over HTTP | Apache stopped or port 80 blocked | `systemctl status httpd` and the security group |
| EBS cannot be attached | Different Availability Zone | Restore into the instance's Availability Zone |
| Risk of erasing restored EBS data | `mkfs` run on the restored volume | Never run `mkfs` on it; check `lsblk -f` first |
| EFS mount fails | Mount target not ready or NFS blocked | TCP 2049, mount target state, security groups |
| S3 object missing after restore | Different prefix or path | List the objects in the restored bucket |
| Restore Completed but the test fails | A completed job does not guarantee the app works | Test the service and the files directly |

## Security, availability and cost notes

- **Security:** S3 Block Public Access stays on, SSH is limited to the administrator, and NFS is allowed only from the instance security group. The provided backup role was used; no IAM policies were created.
- **Scalability:** one backup plan can protect many resources instead of a separate process for each one.
- **Availability:** a successful backup does not prove the application works, which is why restored resources are tested directly.
- **Cost:** small resources, small test data and 7-day retention.

## Cleanup

Do this after the evidence is saved.

1. Save screenshots of the vault, plan, backup jobs, recovery points, restore jobs and restored application.
2. Delete the restored and original EC2 instances, then the restored and original EBS volumes.
3. Delete the restored and original EFS file systems, including their mount targets.
4. Empty and delete both S3 buckets, including object versions and delete markers.
5. Clean up the backup plan and the recovery points in the vault only as the project rules allow.
6. Delete the unused security groups and review Billing and Cost Explorer.

## Evidence coverage

| Status | Steps |
|---|---|
| Evidence captured | 4, 5, 6, 7, 8, 9, 12, 14, 16, 17, 18, 19, 22 |
| Partial evidence | 2, 3, 15 |
| Screenshot to be added | 1, 10, 11, 13, 20, 21, 23 to 31 |

Screenshots have the AWS account ID, owner ID and browser tabs removed.
