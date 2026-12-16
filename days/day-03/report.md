 
Job A – S3 Bucket Creation
I created an S3 bucket in AWS to store claim documents using Terraform. Terraform created the bucket successfully, and its details were returned as an output.
terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_s3_bucket.documents will be created
  + resource "aws_s3_bucket" "documents" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = (known after apply)
      + bucket_domain_name          = (known after apply)
      + bucket_namespace            = (known after apply)
      + bucket_prefix               = "claimdesk-documents-"
      + bucket_region               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = false
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = "ap-southeast-2"
      + request_payer               = (known after apply)
      + tags                        = {
          + "purpose" = "claim documents"
        }
      + tags_all                    = {
          + "purpose" = "claim documents"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + documents_bucket = (known after apply)

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

aws_s3_bucket.documents: Creating...
aws_s3_bucket.documents: Creation complete after 1s [id=claimdesk-documents-8a9b7ab2b4e15416a56c186b26]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

documents_bucket = "claimdesk-documents-8a9b7ab2b4e15416a56c186b26"
ubuntu@ip-172-31-47-230:~/task3/s3-task$ 



============================================================================================================================================================================

JOB B:
What terraform plan showed me (one or two lines):

Initially, Terraform reported: No changes. Your infrastructure matches the configuration.

Later, Terraform detected an additional manually added tag named test-tag on the EC2 instance. It planned to remove that tag without destroying or recreating the instance.

Plan: 0 to add, 1 to change, 0 to destroy.

What I would ask before closing the door at a real client:

Before making changes, I would ask the team whether the manually added tag was intentional and who added it.

I would also verify the security group rules, approved users, and required network access before changing any access settings. This avoids accidentally blocking legitimate users or applications.

cd task-B/
ubuntu@ip-172-31-47-230:~/task3/task-B$ ls
main.tf  terraform.tfstate
ubuntu@ip-172-31-47-230:~/task3/task-B$ terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_instance.web_server will be created
  + resource "aws_instance" "web_server" {
      + ami                                  = "ami-086edc449e231b99d"
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + force_destroy                        = false
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = (known after apply)
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_group_id                   = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + region                               = "ap-southeast-2"
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = (known after apply)
      + tags                                 = {
          + "Environment" = "Development"
          + "ManagedBy"   = "Terraform"
          + "Name"        = "Terraform-EC2"
        }
      + tags_all                             = {
          + "Environment" = "Development"
          + "ManagedBy"   = "Terraform"
          + "Name"        = "Terraform-EC2"
        }
      + tenancy                              = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + primary_network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)

      + secondary_network_interface (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + instance_id = (known after apply)
  + public_ip   = (known after apply)

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

aws_instance.web_server: Creating...
aws_instance.web_server: Still creating... [00m10s elapsed]
aws_instance.web_server: Creation complete after 12s [id=i-09849b1ab7413687d]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

instance_id = "i-09849b1ab7413687d"
public_ip = "3.25.105.11"
ubuntu@ip-172-31-47-230:~/task3/task-B$ terraform plan
aws_instance.web_server: Refreshing state... [id=i-09849b1ab7413687d]

No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure against your configuration and found no differences, so no changes are needed.
ubuntu@ip-172-31-47-230:~/task3/task-B$ terraform plan
aws_instance.web_server: Refreshing state... [id=i-09849b1ab7413687d]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_instance.web_server will be updated in-place
  ~ resource "aws_instance" "web_server" {
        id                                   = "i-09849b1ab7413687d"
      ~ tags                                 = {
            "Environment" = "Development"
            "ManagedBy"   = "Terraform"
            "Name"        = "Terraform-EC2"
          - "test-tag"    = null
        }
      ~ tags_all                             = {
          - "test-tag"    = null
            # (3 unchanged elements hidden)
        }
        # (39 unchanged attributes hidden)

        # (9 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.
ubuntu@ip-172-31-47-230:~/task3/task-B$ 
==========================================================================================================================================================================================

Job C: the handover test

What I did:

The purpose of this test is to destroy the existing infrastructure and rebuild it using a fresh copy of the Terraform code from GitHub.

Result:

The fresh rebuild must be completed and verified before confirming that another team member can independently recreate the infrastructure.

Why it matters to Meridian:

The infrastructure should not depend on one engineer's laptop or manual work. The team should be able to download the code, initialize Terraform, review the plan, and recreate the required infrastructure independently.

Terminal:
terraform destroy
aws_instance.web_server: Refreshing state... [id=i-09849b1ab7413687d]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # aws_instance.web_server will be destroyed
  - resource "aws_instance" "web_server" {
      - ami                                  = "ami-086edc449e231b99d" -> null
      - arn                                  = "arn:aws:ec2:ap-southeast-2:072768699136:instance/i-09849b1ab7413687d" -> null
      - associate_public_ip_address          = true -> null
      - availability_zone                    = "ap-southeast-2b" -> null
      - disable_api_stop                     = false -> null
      - disable_api_termination              = false -> null
      - ebs_optimized                        = false -> null
      - force_destroy                        = false -> null
      - get_password_data                    = false -> null
      - hibernation                          = false -> null
      - id                                   = "i-09849b1ab7413687d" -> null
      - instance_initiated_shutdown_behavior = "stop" -> null
      - instance_state                       = "running" -> null
      - instance_type                        = "t3.micro" -> null
      - ipv6_address_count                   = 0 -> null
      - ipv6_addresses                       = [] -> null
      - monitoring                           = false -> null
      - placement_partition_number           = 0 -> null
      - primary_network_interface_id         = "eni-0316837bb9e1bffb4" -> null
      - private_dns                          = "ip-172-31-32-220.ap-southeast-2.compute.internal" -> null
      - private_ip                           = "172.31.32.220" -> null
      - public_dns                           = "ec2-3-25-105-11.ap-southeast-2.compute.amazonaws.com" -> null
      - public_ip                            = "3.25.105.11" -> null
      - region                               = "ap-southeast-2" -> null
      - secondary_private_ips                = [] -> null
      - security_groups                      = [
          - "default",
        ] -> null
      - source_dest_check                    = true -> null
      - subnet_id                            = "subnet-0929c621241c156cf" -> null
      - tags                                 = {
          - "Environment" = "Development"
          - "ManagedBy"   = "Terraform"
          - "Name"        = "Terraform-EC2"
          - "test-tag"    = null
        } -> null
      - tags_all                             = {
          - "Environment" = "Development"
          - "ManagedBy"   = "Terraform"
          - "Name"        = "Terraform-EC2"
          - "test-tag"    = null
        } -> null
      - tenancy                              = "default" -> null
      - user_data_replace_on_change          = false -> null
      - vpc_security_group_ids               = [
          - "sg-0589169a71a12beef",
        ] -> null
        # (9 unchanged attributes hidden)

      - capacity_reservation_specification {
          - capacity_reservation_preference = "open" -> null
        }

      - cpu_options {
          - core_count            = 1 -> null
          - threads_per_core      = 2 -> null
            # (2 unchanged attributes hidden)
        }

      - credit_specification {
          - cpu_credits = "unlimited" -> null
        }

      - enclave_options {
          - enabled = false -> null
        }

      - maintenance_options {
          - auto_recovery = "default" -> null
        }

      - metadata_options {
          - http_endpoint               = "enabled" -> null
          - http_protocol_ipv6          = "disabled" -> null
          - http_put_response_hop_limit = 2 -> null
          - http_tokens                 = "required" -> null
          - instance_metadata_tags      = "disabled" -> null
        }

      - primary_network_interface {
          - delete_on_termination = true -> null
          - network_interface_id  = "eni-0316837bb9e1bffb4" -> null
        }

      - private_dns_name_options {
          - enable_resource_name_dns_a_record    = false -> null
          - enable_resource_name_dns_aaaa_record = false -> null
          - hostname_type                        = "ip-name" -> null
        }

      - root_block_device {
          - delete_on_termination = true -> null
          - device_name           = "/dev/sda1" -> null
          - encrypted             = false -> null
          - iops                  = 3000 -> null
          - tags                  = {} -> null
          - tags_all              = {} -> null
          - throughput            = 125 -> null
          - volume_id             = "vol-00ff2f59646804770" -> null
          - volume_size           = 8 -> null
          - volume_type           = "gp3" -> null
            # (1 unchanged attribute hidden)
        }
    }

Plan: 0 to add, 0 to change, 1 to destroy.

Changes to Outputs:
  - instance_id = "i-09849b1ab7413687d" -> null
  - public_ip   = "3.25.105.11" -> null

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

aws_instance.web_server: Destroying... [id=i-09849b1ab7413687d]
aws_instance.web_server: Still destroying... [id=i-09849b1ab7413687d, 00m10s elapsed]
aws_instance.web_server: Still destroying... [id=i-09849b1ab7413687d, 00m20s elapsed]
aws_instance.web_server: Destruction complete after 30s

Destroy complete! Resources: 1 destroyed.

ubuntu@ip-172-31-47-230:~/task3/task-C$ git clone https://github.com/ayushrajsd/k-square-learner-repo.git
Cloning into 'k-square-learner-repo'...
remote: Enumerating objects: 153, done.
remote: Counting objects: 100% (19/19), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 153 (delta 12), reused 11 (delta 11), pack-reused 134 (from 1)
Receiving objects: 100% (153/153), 86.11 KiB | 2.61 MiB/s, done.
Resolving deltas: 100% (32/32), done.
ubuntu@ip-172-31-47-230:~/task3/task-C$ ls
k-square-learner-repo
ubuntu@ip-172-31-47-230:~/task3/task-C$ cd k-square-learner-repo/
ubuntu@ip-172-31-47-230:~/task3/task-C/k-square-learner-repo$ terraform init
Initializing the backend...

Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 6.0"...
- Installing hashicorp/aws v6.75.0...
- Installed hashicorp/aws v6.75.0 (signed by HashiCorp)

Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
ubuntu@ip-172-31-47-230:~/task3/task-C/k-square-learner-repo$ terraform plan


Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_instance.web_server will be created
  + resource "aws_instance" "web_server" {
      + ami                                  = "ami-086edc449e231b99d"
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + force_destroy                        = false
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = (known after apply)
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_group_id                   = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + region                               = "ap-southeast-2"
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = (known after apply)
      + tags                                 = {
          + "Environment" = "Development"
          + "ManagedBy"   = "Terraform"
          + "Name"        = "Terraform-EC2"
        }
      + tags_all                             = {
          + "Environment" = "Development"
          + "ManagedBy"   = "Terraform"
          + "Name"        = "Terraform-EC2"
        }
      + tenancy                              = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + primary_network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)

      + secondary_network_interface (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + instance_id = (known after apply)
  + public_ip   = (known after apply)

───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.
ubuntu@ip-172-31-47-230:~/task3/task-C/k-square-learner-repo$ 
ubuntu@ip-172-31-47-230:~/task3/task-C/k-square-learner-repo$ terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_instance.web_server will be created
  + resource "aws_instance" "web_server" {
      + ami                                  = "ami-086edc449e231b99d"
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + enable_primary_ipv6                  = (known after apply)
      + force_destroy                        = false
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t3.micro"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = (known after apply)
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_group_id                   = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + region                               = "ap-southeast-2"
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = (known after apply)
      + tags                                 = {
          + "Environment" = "Development"
          + "ManagedBy"   = "Terraform"
          + "Name"        = "Terraform-EC2"
        }
      + tags_all                             = {
          + "Environment" = "Development"
          + "ManagedBy"   = "Terraform"
          + "Name"        = "Terraform-EC2"
        }
      + tenancy                              = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)

      + capacity_reservation_specification (known after apply)

      + cpu_options (known after apply)

      + ebs_block_device (known after apply)

      + enclave_options (known after apply)

      + ephemeral_block_device (known after apply)

      + instance_market_options (known after apply)

      + maintenance_options (known after apply)

      + metadata_options (known after apply)

      + network_interface (known after apply)

      + primary_network_interface (known after apply)

      + private_dns_name_options (known after apply)

      + root_block_device (known after apply)

      + secondary_network_interface (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + instance_id = (known after apply)
  + public_ip   = (known after apply)

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

aws_instance.web_server: Creating...
aws_instance.web_server: Still creating... [00m10s elapsed]
aws_instance.web_server: Creation complete after 13s [id=i-00b335863e19264ca]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

instance_id = "i-00b335863e19264ca"
public_ip = "16.176.98.148"
ubuntu@ip-172-31-47-230:~/task3/task-C/k-square-learner-repo$ 
=====================================================================================================================================
## 3. One risk I see

One risk I see is that someone can manually change AWS infrastructure without updating the Terraform code.

For example, during Job B, I observed that an additional `test-tag` was present on my EC2 instance, even though it was not defined in my Terraform configuration.

At a real client like Meridian Mutual, an unauthorized change to infrastructure access rules could expose confidential claim documents or application services.

This could become a serious security issue.

The first thing I would check is the Terraform plan to identify differences between the actual AWS infrastructure and the Terraform configuration. I would also check security group rules, S3 bucket permissions, and confirm with the team before applying any changes.

## 4. How I used AI

- **The most useful question I asked, and what I learned:**

  I asked AI how Terraform identifies changes made manually in AWS and how I can recreate infrastructure using Terraform.

  I learned that Terraform compares the actual infrastructure with the configuration and identifies differences. I also understood the importance of keeping infrastructure in code so another engineer can recreate it.

- **One thing the AI told me that I checked in my own terminal, and what I found:**

  AI explained that Terraform can detect manual changes to AWS resources.

  I verified this by running `terraform plan` for Job B. Initially, Terraform reported no changes. Later, it detected an additional `test-tag` on the EC2 instance and showed:

  `Plan: 0 to add, 1 to change, 0 to destroy.`

  This helped me understand how Terraform detects infrastructure drift (a difference between the actual infrastructure and the code).

## 5. One problem I hit

During Job C, I cloned my fork into a fresh directory and tried to initialize Terraform using:

```bash
terraform init
```

I received the following error:

```text
Error: Failed to install provider

Error while installing hashicorp/aws v6.75.0:
no space left on device
```

This happened because my EC2 Ubuntu instance was running out of disk space.

I checked the available storage using:

```bash
df -h
```

I found that the root filesystem had 6.8 GB of total space, 6.3 GB used, and only 486 MB available.

To investigate further, I ran:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

I found that `/home` was using 3.2 GB, `/usr` was using 2.5 GB, and `/var` was using 595 MB.

I also tried removing an old `terraform-ec2` directory using `rmdir`, but it failed because the directory was not empty.

This taught me that I need to check disk usage and safely clean unnecessary files before running Terraform initialization on a machine with limited storage.

