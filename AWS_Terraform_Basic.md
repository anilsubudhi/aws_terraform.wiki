**Setting up the key & executing the the terraform command.**

>     $ export AWS_ACCESS_KEY_ID='key_id'
>     $ export AWS_SECRET_ACCESS_KEY='access_key'

Sample terraform file **sample.tf**

>     provider "aws" {
>       region = "ap-south-1"
>     }
>     resource "aws_instance" "example" {
>        ami           = "ami-0cb0e70f44e1a4bb5"
>        instance_type = "t2.micro"
>     }

> $ **terraform init**

Initializing the backend...

Initializing provider plugins...
- Checking for available provider plugins...
- Downloading plugin for provider "aws" (hashicorp/aws) 2.31.0...

The following providers do not have any version constraints in configuration,
so the latest version was installed.

To prevent automatic upgrades to new major versions that may contain breaking
changes, it is recommended to add version = "..." constraints to the
corresponding provider blocks in configuration, with the constraint strings
suggested below.

* provider.aws: version = "~> 2.31"

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.


**`$ terraform plan`**

Refreshing Terraform state in-memory prior to plan...
The refreshed state will be used to calculate this plan, but will not be
persisted to local or remote state storage.


------------------------------------------------------------------------

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  #### aws_instance.example will be created
      + resource "aws_instance" "example" {
      + ami                          = "ami-0cb0e70f44e1a4bb5"
      + arn                          = (known after apply)
      + associate_public_ip_address  = (known after apply)
      + availability_zone            = (known after apply)
      + cpu_core_count               = (known after apply)
      + cpu_threads_per_core         = (known after apply)
      + get_password_data            = false
      + host_id                      = (known after apply)
      + id                           = (known after apply)
      + instance_state               = (known after apply)
      + instance_type                = "t2.micro"
      + ipv6_address_count           = (known after apply)
      + ipv6_addresses               = (known after apply)
      + key_name                     = (known after apply)
      + network_interface_id         = (known after apply)
      + password_data                = (known after apply)
      + placement_group              = (known after apply)
      + primary_network_interface_id = (known after apply)
      + private_dns                  = (known after apply)
      + private_ip                   = (known after apply)
      + public_dns                   = (known after apply)
      + public_ip                    = (known after apply)
      + security_groups              = (known after apply)
      + source_dest_check            = true
      + subnet_id                    = (known after apply)
      + tenancy                      = (known after apply)
      + volume_tags                  = (known after apply)
      + vpc_security_group_ids       = (known after apply)

      + ebs_block_device {
          + delete_on_termination = (known after apply)
          + device_name           = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + snapshot_id           = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }

      + ephemeral_block_device {
          + device_name  = (known after apply)
          + no_device    = (known after apply)
          + virtual_name = (known after apply)
        }

      + network_interface {
          + delete_on_termination = (known after apply)
          + device_index          = (known after apply)
          + network_interface_id  = (known after apply)
        }

      + root_block_device {
          + delete_on_termination = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }
    }

Plan: 1 to add, 0 to change, 0 to destroy.

------------------------------------------------------------------------

Note: You didn't specify an "-out" parameter to save this plan, so Terraform
can't guarantee that exactly these actions will be performed if
"terraform apply" is subsequently run.

`$ terraform apply`

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  #### aws_instance.example will be created
      + resource "aws_instance" "example" {
      + ami                          = "ami-0cb0e70f44e1a4bb5"
      + arn                          = (known after apply)
      + associate_public_ip_address  = (known after apply)
      + availability_zone            = (known after apply)
      + cpu_core_count               = (known after apply)
      + cpu_threads_per_core         = (known after apply)
      + get_password_data            = false
      + host_id                      = (known after apply)
      + id                           = (known after apply)
      + instance_state               = (known after apply)
      + instance_type                = "t2.micro"
      + ipv6_address_count           = (known after apply)
      + ipv6_addresses               = (known after apply)
      + key_name                     = (known after apply)
      + network_interface_id         = (known after apply)
      + password_data                = (known after apply)
      + placement_group              = (known after apply)
      + primary_network_interface_id = (known after apply)
      + private_dns                  = (known after apply)
      + private_ip                   = (known after apply)
      + public_dns                   = (known after apply)
      + public_ip                    = (known after apply)
      + security_groups              = (known after apply)
      + source_dest_check            = true
      + subnet_id                    = (known after apply)
      + tenancy                      = (known after apply)
      + volume_tags                  = (known after apply)
      + vpc_security_group_ids       = (known after apply)

      + ebs_block_device {
          + delete_on_termination = (known after apply)
          + device_name           = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + snapshot_id           = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }

      + ephemeral_block_device {
          + device_name  = (known after apply)
          + no_device    = (known after apply)
          + virtual_name = (known after apply)
        }

      + network_interface {
          + delete_on_termination = (known after apply)
          + device_index          = (known after apply)
          + network_interface_id  = (known after apply)
        }

      + root_block_device {
          + delete_on_termination = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

aws_instance.example: Creating...
aws_instance.example: Still creating... [10s elapsed]
aws_instance.example: Still creating... [20s elapsed]
aws_instance.example: Creation complete after 23s [**id=i-07c2a5b2f287aefa1**]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

**Updating the script to add security group**

>     resource "aws_instance" "example" {
>       ami                    = "ami-0cb0e70f44e1a4bb5"
>       instance_type          = "t2.micro"
>       vpc_security_group_ids = [aws_security_group.instance.id]
>       user_data = <<-EOF
>                   #!/bin/bash
>                   yum update -y
>                   yum install httpd.x86_64
>                   systemctl start httpd.service
>                   systemctl enable httpd.service
>                   echo "Hello World from $(hostname -f)" > /var/www/html/index.html
>                   EOF
>       tags = {
>         Name = "terraform-example"
>       }
>     }

>     resource "aws_security_group" "instance" {
>       name = "terraform-example-instance"
>       ingress {
>         from_port   = 8080
>         to_port     = 8080
>         protocol    = "tcp"
>         cidr_blocks = ["0.0.0.0/0"]
>       }
>     }

> **$ terraform plan**

Refreshing Terraform state in-memory prior to plan...
The refreshed state will be used to calculate this plan, but will not be
persisted to local or remote state storage.

aws_instance.example: Refreshing state... [id=i-07c2a5b2f287aefa1]

------------------------------------------------------------------------

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create
-/+ destroy and then create replacement

Terraform will perform the following actions:

  #### aws_instance.example must be replaced
      -/+ resource "aws_instance" "example" {
        ami                          = "ami-0cb0e70f44e1a4bb5"

      ~ arn                          = "arn:aws:ec2:ap-south-1:872636186548:instance/i-07c2a5b2f287aefa1" -> (known after apply)
      ~ associate_public_ip_address  = true -> (known after apply)
      ~ availability_zone            = "ap-south-1b" -> (known after apply)
      ~ cpu_core_count               = 1 -> (known after apply)
      ~ cpu_threads_per_core         = 1 -> (known after apply)
      - disable_api_termination      = false -> null
      - ebs_optimized                = false -> null
        get_password_data            = false
      + host_id                      = (known after apply)
      ~ id                           = "i-07c2a5b2f287aefa1" -> (known after apply)
      ~ instance_state               = "running" -> (known after apply)
        instance_type                = "t2.micro"
      ~ ipv6_address_count           = 0 -> (known after apply)
      ~ ipv6_addresses               = [] -> (known after apply)
      + key_name                     = (known after apply)
      - monitoring                   = false -> null
      + network_interface_id         = (known after apply)
      + password_data                = (known after apply)
      + placement_group              = (known after apply)
      ~ primary_network_interface_id = "eni-0a70c76706a7d3823" -> (known after apply)
      ~ private_dns                  = "ip-172-31-11-58.ap-south-1.compute.internal" -> (known after apply)
      ~ private_ip                   = "172.31.11.58" -> (known after apply)
      ~ public_dns                   = "ec2-13-233-150-157.ap-south-1.compute.amazonaws.com" -> (known after apply)
      ~ public_ip                    = "13.233.150.157" -> (known after apply)
      ~ security_groups              = [
          - "default",
        ] -> (known after apply)
        source_dest_check            = true
      ~ subnet_id                    = "subnet-45d04009" -> (known after apply)
      ~ tags                         = {
          + "Name" = "terraform-example"
        }
      ~ tenancy                      = "default" -> (known after apply)
      + user_data                    = "34169740064a677fba9f8df45052e7194da2846d" # forces replacement
      ~ volume_tags                  = {} -> (known after apply)
      ~ vpc_security_group_ids       = [
          - "sg-b9db23d7",
        ] -> (known after apply)

      - credit_specification {
          - cpu_credits = "standard" -> null
        }

      + ebs_block_device {
          + delete_on_termination = (known after apply)
          + device_name           = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + snapshot_id           = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }

      + ephemeral_block_device {
          + device_name  = (known after apply)
          + no_device    = (known after apply)
          + virtual_name = (known after apply)
        }

      + network_interface {
          + delete_on_termination = (known after apply)
          + device_index          = (known after apply)
          + network_interface_id  = (known after apply)
        }

      ~ root_block_device {
          ~ delete_on_termination = true -> (known after apply)
          ~ encrypted             = false -> (known after apply)
          ~ iops                  = 100 -> (known after apply)
          + kms_key_id            = (known after apply)
          ~ volume_id             = "vol-00e6283ecf8297de5" -> (known after apply)
          ~ volume_size           = 8 -> (known after apply)
          ~ volume_type           = "gp2" -> (known after apply)
        }
    }

  #### aws_security_group.instance will be created
      + resource "aws_security_group" "instance" {
      + arn                    = (known after apply)
      + description            = "Managed by Terraform"
      + egress                 = (known after apply)
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = ""
              + from_port        = 8080
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 8080
            },
        ]
      + name                   = "terraform-example-instance"
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + vpc_id                 = (known after apply)
    }

Plan: 2 to add, 0 to change, 1 to destroy.

------------------------------------------------------------------------

Note: You didn't specify an "-out" parameter to save this plan, so Terraform
can't guarantee that exactly these actions will be performed if
"terraform apply" is subsequently run.

> **$ terraform apply**

aws_instance.example: Refreshing state... [id=i-07c2a5b2f287aefa1]

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create
-/+ destroy and then create replacement

Terraform will perform the following actions:

  #### aws_instance.example must be replaced
      -/+ resource "aws_instance" "example" {
        ami                          = "ami-0cb0e70f44e1a4bb5"
      ~ arn                          = "arn:aws:ec2:ap-south-1:872636186548:instance/i-07c2a5b2f287aefa1" -> (known after apply)
      ~ associate_public_ip_address  = true -> (known after apply)
      ~ availability_zone            = "ap-south-1b" -> (known after apply)
      ~ cpu_core_count               = 1 -> (known after apply)
      ~ cpu_threads_per_core         = 1 -> (known after apply)
      - disable_api_termination      = false -> null
      - ebs_optimized                = false -> null
        get_password_data            = false
      + host_id                      = (known after apply)
      ~ id                           = "i-07c2a5b2f287aefa1" -> (known after apply)
      ~ instance_state               = "running" -> (known after apply)
        instance_type                = "t2.micro"
      ~ ipv6_address_count           = 0 -> (known after apply)
      ~ ipv6_addresses               = [] -> (known after apply)
      + key_name                     = (known after apply)
      - monitoring                   = false -> null
      + network_interface_id         = (known after apply)
      + password_data                = (known after apply)
      + placement_group              = (known after apply)
      ~ primary_network_interface_id = "eni-0a70c76706a7d3823" -> (known after apply)
      ~ private_dns                  = "ip-172-31-11-58.ap-south-1.compute.internal" -> (known after apply)
      ~ private_ip                   = "172.31.11.58" -> (known after apply)
      ~ public_dns                   = "ec2-13-233-150-157.ap-south-1.compute.amazonaws.com" -> (known after apply)
      ~ public_ip                    = "13.233.150.157" -> (known after apply)
      ~ security_groups              = [
          - "default",
        ] -> (known after apply)
        source_dest_check            = true
      ~ subnet_id                    = "subnet-45d04009" -> (known after apply)
      ~ tags                         = {
          + "Name" = "terraform-example"
        }
      ~ tenancy                      = "default" -> (known after apply)
      + user_data                    = "34169740064a677fba9f8df45052e7194da2846d" # forces replacement
      ~ volume_tags                  = {} -> (known after apply)
      ~ vpc_security_group_ids       = [
          - "sg-b9db23d7",
        ] -> (known after apply)

      - credit_specification {
          - cpu_credits = "standard" -> null
        }

      + ebs_block_device {
          + delete_on_termination = (known after apply)
          + device_name           = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + snapshot_id           = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }

      + ephemeral_block_device {
          + device_name  = (known after apply)
          + no_device    = (known after apply)
          + virtual_name = (known after apply)
        }

      + network_interface {
          + delete_on_termination = (known after apply)
          + device_index          = (known after apply)
          + network_interface_id  = (known after apply)
        }

      ~ root_block_device {
          ~ delete_on_termination = true -> (known after apply)
          ~ encrypted             = false -> (known after apply)
          ~ iops                  = 100 -> (known after apply)
          + kms_key_id            = (known after apply)
          ~ volume_id             = "vol-00e6283ecf8297de5" -> (known after apply)
          ~ volume_size           = 8 -> (known after apply)
          ~ volume_type           = "gp2" -> (known after apply)
        }
    }

  #### aws_security_group.instance will be created
      + resource "aws_security_group" "instance" {
      + arn                    = (known after apply)
      + description            = "Managed by Terraform"
      + egress                 = (known after apply)
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = ""
              + from_port        = 8080
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 8080
            },
        ]
      + name                   = "terraform-example-instance"
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + vpc_id                 = (known after apply)
    }

Plan: 2 to add, 0 to change, 1 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

* aws_instance.example: **Destroying... [id=i-07c2a5b2f287aefa1]**
* aws_security_group.instance: Creating...
* aws_security_group.instance: **Creation complete after 2s [id=sg-0a8badbc619bb5200]**
* aws_instance.example: Still destroying... [id=i-07c2a5b2f287aefa1, 10s elapsed]
* aws_instance.example: Destruction complete after 20s
* aws_instance.example: Creating...
* aws_instance.example: Still creating... [10s elapsed]
* aws_instance.example: Still creating... [20s elapsed]
* aws_instance.example: Still creating... [30s elapsed]
* aws_instance.example: **Creation complete after 33s [id=i-0e32654fe2ac4523b**]

Apply complete! **Resources: 2 added, 0 changed, 1 destroyed.**

**Code updated to use variables:**

>     provider "aws" {
>       region = "ap-south-1"
>     }
>     resource "aws_instance" "example" {
>       ami                    = "ami-0cb0e70f44e1a4bb5"
>       instance_type          = "t2.micro"
>       vpc_security_group_ids = [aws_security_group.instance.id]
>       user_data = <<-EOF
>                   #!/bin/bash
>                   echo "Hello, World" > index.html
>                   nohup busybox httpd -f -p ${var.server_port} &
>                   EOF
>       tags = {
>         Name = "terraform-example"
>       }
>     }
>     resource "aws_security_group" "instance" {
>       name = "terraform-example-instance"
>       ingress {
>         from_port   = var.server_port
>         to_port     = var.server_port
>         protocol    = "tcp"
>         cidr_blocks = ["0.0.0.0/0"]
>       }
>     }
>     variable "server_port" {
>       description = "The port the server will use for HTTP requests"
>       type        = number
>     }

> **$ terraform apply**

var.server_port
  The port the server will use for HTTP requests

  Enter a value: 8080


An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  #### aws_instance.example will be created
      + resource "aws_instance" "example" {
      + ami                          = "ami-0cb0e70f44e1a4bb5"
      + arn                          = (known after apply)
      + associate_public_ip_address  = (known after apply)
      + availability_zone            = (known after apply)
      + cpu_core_count               = (known after apply)
      + cpu_threads_per_core         = (known after apply)
      + get_password_data            = false
      + host_id                      = (known after apply)
      + id                           = (known after apply)
      + instance_state               = (known after apply)
      + instance_type                = "t2.micro"
      + ipv6_address_count           = (known after apply)
      + ipv6_addresses               = (known after apply)
      + key_name                     = (known after apply)
      + network_interface_id         = (known after apply)
      + password_data                = (known after apply)
      + placement_group              = (known after apply)
      + primary_network_interface_id = (known after apply)
      + private_dns                  = (known after apply)
      + private_ip                   = (known after apply)
      + public_dns                   = (known after apply)
      + public_ip                    = (known after apply)
      + security_groups              = (known after apply)
      + source_dest_check            = true
      + subnet_id                    = (known after apply)
      + tags                         = {
          + "Name" = "terraform-example"
        }
      + tenancy                      = (known after apply)
      + user_data                    = "925b2a51ef0721d3d7474984f1fc2d37988485f0"
      + volume_tags                  = (known after apply)
      + vpc_security_group_ids       = (known after apply)

      + ebs_block_device {
          + delete_on_termination = (known after apply)
          + device_name           = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + snapshot_id           = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }

      + ephemeral_block_device {
          + device_name  = (known after apply)
          + no_device    = (known after apply)
          + virtual_name = (known after apply)
        }

      + network_interface {
          + delete_on_termination = (known after apply)
          + device_index          = (known after apply)
          + network_interface_id  = (known after apply)
        }

      + root_block_device {
          + delete_on_termination = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + kms_key_id            = (known after apply)
          + volume_id             = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }
    }

  #### aws_security_group.instance will be created
      + resource "aws_security_group" "instance" {
      + arn                    = (known after apply)
      + description            = "Managed by Terraform"
      + egress                 = (known after apply)
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = ""
              + from_port        = 8080
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 8080
            },
        ]
      + name                   = "terraform-example-instance"
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + vpc_id                 = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

* aws_security_group.instance: Creating...
* aws_security_group.instance: **Creation complete after 2s [id=sg-0c295c6a572db2703]**
* aws_instance.example: Creating...
* aws_instance.example: Still creating... [10s elapsed]
* aws_instance.example: Still creating... [20s elapsed]
* aws_instance.example: Still creating... [30s elapsed]
* aws_instance.example: **Creation complete after 33s [id=i-077c2d33195e4f7fa]**

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

**Cluster setup:**

>     rovider "aws" {
>       region = "ap-south-1"
>     }
>     resource "aws_instance" "example" {
>       ami                    = "ami-0cb0e70f44e1a4bb5"
>       instance_type          = "t2.micro"
>       vpc_security_group_ids = [aws_security_group.instance.id]
>       user_data = <<-EOF
>                   #!/bin/bash
>                   echo "Hello, World" > index.html
>                   nohup busybox httpd -f -p ${var.server_port} &
>                   EOF
>       tags = {
>         Name = "terraform-example"
>       }
>     }

>     resource "aws_launch_configuration" "example" {
>       image_id        = "ami-0cb0e70f44e1a4bb5"
>       instance_type   = "t2.micro"
>       security_groups = [aws_security_group.instance.id]
>       user_data = <<-EOF
>                   #!/bin/bash
>                   echo "Hello, World" > index.html
>                   nohup busybox httpd -f -p ${var.server_port} &
>                   EOF
>       # Required when using a launch configuration with an auto scaling group.
>       # https://www.terraform.io/docs/providers/aws/r/launch_configuration.html
>       lifecycle {
>         create_before_destroy = true
>       }
>     }
>     resource "aws_security_group" "instance" {
>       name = "terraform-example-instance"
>       ingress {
>         from_port   = var.server_port
>         to_port     = var.server_port
>         protocol    = "tcp"
>         cidr_blocks = ["0.0.0.0/0"]
>       }
>     }
>     variable "server_port" {
>       description = "The port the server will use for HTTP requests"
>       type        = number
>     }

>     data "aws_vpc" "default" {
>       default = true
>     }

>     data "aws_subnet_ids" "default" {
>       vpc_id = data.aws_vpc.default.id
>     }

>     resource "aws_autoscaling_group" "example" {
>       launch_configuration = aws_launch_configuration.example.name
>       vpc_zone_identifier  = data.aws_subnet_ids.default.ids
>       target_group_arns = [aws_lb_target_group.asg.arn]
>       health_check_type = "ELB"
>       min_size = 2
>       max_size = 4
>       tag {
>         key                 = "Name"
>         value               = "terraform-asg-example"
>         propagate_at_launch = true
>       }
>     }

>     resource "aws_lb" "example" {
>       name               = "terraform-asg-example"
>       load_balancer_type = "application"
>       subnets            = data.aws_subnet_ids.default.ids
>       security_groups    = [aws_security_group.alb.id]
>     }

>     resource "aws_lb_listener" "http" {
>       load_balancer_arn = aws_lb.example.arn
>       port              = 80
>       protocol          = "HTTP"
>       # By default, return a simple 404 page
>       default_action {
>         type = "fixed-response"
>         fixed_response {
>           content_type = "text/plain"
>           message_body = "404: page not found"
>           status_code  = 404
>         }
>       }
>     }

>     resource "aws_security_group" "alb" {
>       name = "terraform-example-alb"
>       # Allow inbound HTTP requests
>       ingress {
>         from_port   = 80
>         to_port     = 80
>         protocol    = "tcp"
>         cidr_blocks = ["0.0.0.0/0"]
>       }
>       # Allow all outbound requests
>       egress {
>         from_port   = 0
>         to_port     = 0
>         protocol    = "-1"
>         cidr_blocks = ["0.0.0.0/0"]
>       }
>     }

>     resource "aws_lb_target_group" "asg" {
>       name     = "terraform-asg-example"
>       port     = var.server_port
>       protocol = "HTTP"
>       vpc_id   = data.aws_vpc.default.id
>       health_check {
>         path                = "/"
>         protocol            = "HTTP"
>         matcher             = "200"
>         interval            = 15
>         timeout             = 3
>         healthy_threshold   = 2
>         unhealthy_threshold = 2
>       }
>     }

>     resource "aws_lb_listener_rule" "asg" {
>       listener_arn = aws_lb_listener.http.arn
>       priority     = 100
>       condition {
>         field  = "path-pattern"
>         values = ["*"]
>       }
>       action {
>         type             = "forward"
>         target_group_arn = aws_lb_target_group.asg.arn
>       }
>     }

>     output "alb_dns_name" {
>       value       = aws_lb.example.dns_name
>       description = "The domain name of the load balancer"
>     }

> **$ terraform apply**

>     aws_launch_configuration.example: Creating...
>     aws_security_group.alb: Creating...
>     aws_lb_target_group.asg: Creating...
>     aws_security_group.alb: Creation complete after 4s [id=sg-010c78a9f98993718]
>     aws_lb.example: Creating...
>     aws_lb_target_group.asg: Creation complete after 8s [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:targetgroup/terraform-asg-example/3203f6c8a64de658]
>     aws_lb.example: Still creating... [10s elapsed]
>     aws_lb.example: Still creating... [20s elapsed]
>     aws_lb.example: Still creating... [30s elapsed]
>     aws_lb.example: Still creating... [40s elapsed]
>     aws_lb.example: Still creating... [50s elapsed]
>     aws_lb.example: Still creating... [1m0s elapsed]
>     aws_lb.example: Still creating... [1m10s elapsed]
>     aws_lb.example: Still creating... [1m20s elapsed]
>     aws_lb.example: Still creating... [1m30s elapsed]
>     aws_lb.example: Still creating... [1m40s elapsed]
>     aws_lb.example: Still creating... [1m50s elapsed]
>     aws_lb.example: Still creating... [2m0s elapsed]
>     aws_lb.example: Still creating... [2m10s elapsed]
>     aws_lb.example: Still creating... [2m20s elapsed]
>     aws_lb.example: Creation complete after 2m29s [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:loadbalancer/app/terraform-asg-example/dc9b622d2ee89a0a]
>     aws_lb_listener.http: Creating...
>     aws_lb_listener.http: Creation complete after 0s [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2]
>     aws_lb_listener_rule.asg: Creating...
>     aws_lb_listener_rule.asg: Creation complete after 1s [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener-rule/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2/1730a9c416d48fb9]
>     aws_launch_configuration.example: Creating...
>     aws_launch_configuration.example: Creation complete after 2s [id=terraform-20191007145630754700000001]
>     aws_autoscaling_group.example: Creating...
>     aws_autoscaling_group.example: Still creating... [10s elapsed]
>     aws_autoscaling_group.example: Still creating... [20s elapsed]
>     aws_autoscaling_group.example: Still creating... [30s elapsed]
>     aws_autoscaling_group.example: Still creating... [40s elapsed]
>     aws_autoscaling_group.example: Still creating... [50s elapsed]
>     aws_autoscaling_group.example: Still creating... [1m0s elapsed]
>     aws_autoscaling_group.example: Still creating... [1m10s elapsed]
>     aws_autoscaling_group.example: Still creating... [1m20s elapsed]
>     aws_autoscaling_group.example: Still creating... [1m30s elapsed]
>     aws_autoscaling_group.example: Still creating... [1m40s elapsed]
>     aws_autoscaling_group.example: Still creating... [1m50s elapsed]
>     aws_autoscaling_group.example: Still creating... [2m0s elapsed]
>     aws_autoscaling_group.example: Still creating... [2m10s elapsed]
>     aws_autoscaling_group.example: Still creating... [2m20s elapsed]
>     aws_autoscaling_group.example: Still creating... [2m30s elapsed]
>     aws_autoscaling_group.example: Still creating... [2m40s elapsed]
>     aws_autoscaling_group.example: Creation complete after 2m48s [id=tf-asg-20191007145631680300000002]
>     Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

>     Outputs:

>     alb_dns_name = terraform-asg-example-1460324921.ap-south-1.elb.amazonaws.com

**Now clean the resources:**

> **$ terraform destory**

>     var.server_port
>       The port the server will use for HTTP requests

>       Enter a value: 8080

>     data.aws_vpc.default: Refreshing state...
>     aws_security_group.alb: Refreshing state... [id=sg-010c78a9f98993718]
>     aws_security_group.instance: Refreshing state... [id=sg-0c295c6a572db2703]
>     aws_launch_configuration.example: Refreshing state... [id=terraform-20191007145630754700000001]
>     aws_instance.example: Refreshing state... [id=i-077c2d33195e4f7fa]
>     aws_lb_target_group.asg: Refreshing state... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:targetgroup/terraform-asg-example/3203f6c8a64de658]
>     data.aws_subnet_ids.default: Refreshing state...
>     aws_lb.example: Refreshing state... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:loadbalancer/app/terraform-asg-example/dc9b622d2ee89a0a]
>     aws_autoscaling_group.example: Refreshing state... [id=tf-asg-20191007145631680300000002]
>     aws_lb_listener.http: Refreshing state... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2]
>     aws_lb_listener_rule.asg: Refreshing state... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener-rule/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2/1730a9c416d48fb9]

>     An execution plan has been generated and is shown below.
>     Resource actions are indicated with the following symbols:
>       - destroy

>     Terraform will perform the following actions:

>       #### aws_autoscaling_group.example will be destroyed
>           - resource "aws_autoscaling_group" "example" {
>           - arn                       = "arn:aws:autoscaling:ap-south-1:872636186548:autoScalingGroup:f759ec71-c7df-44df-b019-236691a8c4a5:autoScalingGroupName/tf-asg-20191007145631680300000002" -> null
>           - availability_zones        = [
>               - "ap-south-1a",
>               - "ap-south-1b",
>               - "ap-south-1c",
>             ] -> null
>           - default_cooldown          = 300 -> null
>           - desired_capacity          = 2 -> null
>           - enabled_metrics           = [] -> null
>           - force_delete              = false -> null
>           - health_check_grace_period = 300 -> null
>           - health_check_type         = "ELB" -> null
>           - id                        = "tf-asg-20191007145631680300000002" -> null
>           - launch_configuration      = "terraform-20191007145630754700000001" -> null
>           - load_balancers            = [] -> null
>           - max_size                  = 4 -> null
>           - metrics_granularity       = "1Minute" -> null
>           - min_size                  = 2 -> null
>           - name                      = "tf-asg-20191007145631680300000002" -> null
>           - protect_from_scale_in     = false -> null
>           - service_linked_role_arn   = "arn:aws:iam::872636186548:role/aws-service-role/autoscaling.amazonaws.com/AWSServiceRoleForAutoScaling" -> null
>           - suspended_processes       = [] -> null
>           - target_group_arns         = [
>               - "arn:aws:elasticloadbalancing:ap-south-1:872636186548:targetgroup/terraform-asg-example/3203f6c8a64de658",
>             ] -> null
>           - termination_policies      = [] -> null
>           - vpc_zone_identifier       = [
>               - "subnet-0533e87e",
>               - "subnet-2d240745",
>               - "subnet-45d04009",
>             ] -> null
>           - wait_for_capacity_timeout = "10m" -> null

>           - tag {
>               - key                 = "Name" -> null
>               - propagate_at_launch = true -> null
>               - value               = "terraform-asg-example" -> null
>             }
>         }

>       #### aws_instance.example will be destroyed
>           - resource "aws_instance" "example" {
>           - ami                          = "ami-0cb0e70f44e1a4bb5" -> null
>           - arn                          = "arn:aws:ec2:ap-south-1:872636186548:instance/i-077c2d33195e4f7fa" -> null
>           - associate_public_ip_address  = true -> null
>           - availability_zone            = "ap-south-1b" -> null
>           - cpu_core_count               = 1 -> null
>           - cpu_threads_per_core         = 1 -> null
>           - disable_api_termination      = false -> null
>           - ebs_optimized                = false -> null
>           - get_password_data            = false -> null
>           - id                           = "i-077c2d33195e4f7fa" -> null
>           - instance_state               = "running" -> null
>           - instance_type                = "t2.micro" -> null
>           - ipv6_address_count           = 0 -> null
>           - ipv6_addresses               = [] -> null
>           - monitoring                   = false -> null
>           - primary_network_interface_id = "eni-07c26791a16f6f78f" -> null
>           - private_dns                  = "ip-172-31-2-195.ap-south-1.compute.internal" -> null
>           - private_ip                   = "172.31.2.195" -> null
>           - public_dns                   = "ec2-13-233-199-191.ap-south-1.compute.amazonaws.com" -> null
>           - public_ip                    = "13.233.199.191" -> null
>           - security_groups              = [
>               - "terraform-example-instance",
>             ] -> null
>           - source_dest_check            = true -> null
>           - subnet_id                    = "subnet-45d04009" -> null
>           - tags                         = {
>               - "Name" = "terraform-example"
>             } -> null
>           - tenancy                      = "default" -> null
>           - user_data                    = "925b2a51ef0721d3d7474984f1fc2d37988485f0" -> null
>           - volume_tags                  = {} -> null
>           - vpc_security_group_ids       = [
>               - "sg-0c295c6a572db2703",
>             ] -> null

>           - credit_specification {
>               - cpu_credits = "standard" -> null
>             }

>           - root_block_device {
>               - delete_on_termination = true -> null
>               - encrypted             = false -> null
>               - iops                  = 100 -> null
>               - volume_id             = "vol-0f5ac5e96bc496d69" -> null
>               - volume_size           = 8 -> null
>               - volume_type           = "gp2" -> null
>             }
>         }

>       #### aws_launch_configuration.example will be destroyed
>           - resource "aws_launch_configuration" "example" {
>           - associate_public_ip_address      = false -> null
>           - ebs_optimized                    = false -> null
>           - enable_monitoring                = true -> null
>           - id                               = "terraform-20191007145630754700000001" -> null
>           - image_id                         = "ami-0cb0e70f44e1a4bb5" -> null
>           - instance_type                    = "t2.micro" -> null
>           - name                             = "terraform-20191007145630754700000001" -> null
>           - security_groups                  = [
>               - "sg-0c295c6a572db2703",
>             ] -> null
>           - user_data                        = "c765373c563b260626d113c4a56a46e8a8c5ca33" -> null
>           - vpc_classic_link_security_groups = [] -> null
>         }

>       #### aws_lb.example will be destroyed
>           - resource "aws_lb" "example" {
>           - arn                        = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:loadbalancer/app/terraform-asg-example/dc9b622d2ee89a0a" -> null
>           - arn_suffix                 = "app/terraform-asg-example/dc9b622d2ee89a0a" -> null
>           - dns_name                   = "terraform-asg-example-1460324921.ap-south-1.elb.amazonaws.com" -> null
>           - enable_deletion_protection = false -> null
>           - enable_http2               = true -> null
>           - id                         = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:loadbalancer/app/terraform-asg-example/dc9b622d2ee89a0a" -> null
>           - idle_timeout               = 60 -> null
>           - internal                   = false -> null
>           - ip_address_type            = "ipv4" -> null
>           - load_balancer_type         = "application" -> null
>           - name                       = "terraform-asg-example" -> null
>           - security_groups            = [
>               - "sg-010c78a9f98993718",
>             ] -> null
>           - subnets                    = [
>               - "subnet-0533e87e",
>               - "subnet-2d240745",
>               - "subnet-45d04009",
>             ] -> null
>           - tags                       = {} -> null
>           - vpc_id                     = "vpc-b80238d0" -> null
>           - zone_id                    = "ZP97RAFLXTNZK" -> null

>           - access_logs {
>               - enabled = false -> null
>             }

>           - subnet_mapping {
>               - subnet_id = "subnet-0533e87e" -> null
>             }
>           - subnet_mapping {
>               - subnet_id = "subnet-2d240745" -> null
>             }
>           - subnet_mapping {
>               - subnet_id = "subnet-45d04009" -> null
>             }
>         }

>       #### aws_lb_listener.http will be destroyed
>           - resource "aws_lb_listener" "http" {
>           - arn               = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2" -> null
>           - id                = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2" -> null
>           - load_balancer_arn = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:loadbalancer/app/terraform-asg-example/dc9b622d2ee89a0a" -> null
>           - port              = 80 -> null
>           - protocol          = "HTTP" -> null

>           - default_action {
>               - order = 1 -> null
>               - type  = "fixed-response" -> null

>               - fixed_response {
>                   - content_type = "text/plain" -> null
>                   - message_body = "404: page not found" -> null
>                   - status_code  = "404" -> null
>                 }
>             }
>         }

>       #### aws_lb_listener_rule.asg will be destroyed
>           - resource "aws_lb_listener_rule" "asg" {
>           - arn          = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener-rule/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2/1730a9c416d48fb9" -> null
>           - id           = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener-rule/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2/1730a9c416d48fb9" -> null
>           - listener_arn = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2" -> null
>           - priority     = 100 -> null

>           - action {
>               - order            = 1 -> null
>               - target_group_arn = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:targetgroup/terraform-asg-example/3203f6c8a64de658" -> null
>               - type             = "forward" -> null
>             }

>           - condition {
>               - field  = "path-pattern" -> null
>               - values = [
>                   - "*",
>                 ] -> null
>             }
>         }

>       #### aws_lb_target_group.asg will be destroyed
>           - resource "aws_lb_target_group" "asg" {
>           - arn                                = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:targetgroup/terraform-asg-example/3203f6c8a64de658" -> null
>           - arn_suffix                         = "targetgroup/terraform-asg-example/3203f6c8a64de658" -> null
>           - deregistration_delay               = 300 -> null
>           - id                                 = "arn:aws:elasticloadbalancing:ap-south-1:872636186548:targetgroup/terraform-asg-example/3203f6c8a64de658" -> null
>           - lambda_multi_value_headers_enabled = false -> null
>           - name                               = "terraform-asg-example" -> null
>           - port                               = 8080 -> null
>           - protocol                           = "HTTP" -> null
>           - proxy_protocol_v2                  = false -> null
>           - slow_start                         = 0 -> null
>           - tags                               = {} -> null
>           - target_type                        = "instance" -> null
>           - vpc_id                             = "vpc-b80238d0" -> null

>           - health_check {
>               - enabled             = true -> null
>               - healthy_threshold   = 2 -> null
>               - interval            = 15 -> null
>               - matcher             = "200" -> null
>               - path                = "/" -> null
>               - port                = "traffic-port" -> null
>               - protocol            = "HTTP" -> null
>               - timeout             = 3 -> null
>               - unhealthy_threshold = 2 -> null
>             }

>           - stickiness {
>               - cookie_duration = 86400 -> null
>               - enabled         = false -> null
>               - type            = "lb_cookie" -> null
>             }
>         }

>       #### aws_security_group.alb will be destroyed
>           - resource "aws_security_group" "alb" {
>           - arn                    = "arn:aws:ec2:ap-south-1:872636186548:security-group/sg-010c78a9f98993718" -> null
>           - description            = "Managed by Terraform" -> null
>           - egress                 = [
>               - {
>                   - cidr_blocks      = [
>                       - "0.0.0.0/0",
>                     ]
>                   - description      = ""
>                   - from_port        = 0
>                   - ipv6_cidr_blocks = []
>                   - prefix_list_ids  = []
>                   - protocol         = "-1"
>                   - security_groups  = []
>                   - self             = false
>                   - to_port          = 0
>                 },
>             ] -> null
>           - id                     = "sg-010c78a9f98993718" -> null
>           - ingress                = [
>               - {
>                   - cidr_blocks      = [
>                       - "0.0.0.0/0",
>                     ]
>                   - description      = ""
>                   - from_port        = 80
>                   - ipv6_cidr_blocks = []
>                   - prefix_list_ids  = []
>                   - protocol         = "tcp"
>                   - security_groups  = []
>                   - self             = false
>                   - to_port          = 80
>                 },
>             ] -> null
>           - name                   = "terraform-example-alb" -> null
>           - owner_id               = "872636186548" -> null
>           - revoke_rules_on_delete = false -> null
>           - tags                   = {} -> null
>           - vpc_id                 = "vpc-b80238d0" -> null
>         }

>       #### aws_security_group.instance will be destroyed
>           - resource "aws_security_group" "instance" {
>           - arn                    = "arn:aws:ec2:ap-south-1:872636186548:security-group/sg-0c295c6a572db2703" -> null
>           - description            = "Managed by Terraform" -> null
>           - egress                 = [] -> null
>           - id                     = "sg-0c295c6a572db2703" -> null
>           - ingress                = [
>               - {
>                   - cidr_blocks      = [
>                       - "0.0.0.0/0",
>                     ]
>                   - description      = ""
>                   - from_port        = 8080
>                   - ipv6_cidr_blocks = []
>                   - prefix_list_ids  = []
>                   - protocol         = "tcp"
>                   - security_groups  = []
>                   - self             = false
>                   - to_port          = 8080
>                 },
>             ] -> null
>           - name                   = "terraform-example-instance" -> null
>           - owner_id               = "872636186548" -> null
>           - revoke_rules_on_delete = false -> null
>           - tags                   = {} -> null
>           - vpc_id                 = "vpc-b80238d0" -> null
>         }

>     Plan: 0 to add, 0 to change, 9 to destroy.

>     Do you really want to destroy all resources?
>       Terraform will destroy all your managed infrastructure, as shown above.
>       There is no undo. Only 'yes' will be accepted to confirm.

>       Enter a value: yes

>     aws_lb_listener_rule.asg: Destroying... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener-rule/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2/1730a9c416d48fb9]
>     aws_instance.example: Destroying... [id=i-077c2d33195e4f7fa]
>     aws_autoscaling_group.example: Destroying... [id=tf-asg-20191007145631680300000002]
>     aws_lb_listener_rule.asg: Destruction complete after 0s
>     aws_lb_listener.http: Destroying... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:listener/app/terraform-asg-example/dc9b622d2ee89a0a/54f31abb757210c2]
>     aws_lb_listener.http: Destruction complete after 0s
>     aws_lb.example: Destroying... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:loadbalancer/app/terraform-asg-example/dc9b622d2ee89a0a]
>     aws_lb.example: Destruction complete after 2s
>     aws_security_group.alb: Destroying... [id=sg-010c78a9f98993718]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 10s elapsed]
>     aws_instance.example: Still destroying... [id=i-077c2d33195e4f7fa, 10s elapsed]
>     aws_security_group.alb: Still destroying... [id=sg-010c78a9f98993718, 10s elapsed]
>     aws_instance.example: Still destroying... [id=i-077c2d33195e4f7fa, 20s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 20s elapsed]
>     aws_security_group.alb: Still destroying... [id=sg-010c78a9f98993718, 20s elapsed]
>     aws_instance.example: Still destroying... [id=i-077c2d33195e4f7fa, 30s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 30s elapsed]
>     aws_instance.example: Destruction complete after 31s
>     aws_security_group.alb: Still destroying... [id=sg-010c78a9f98993718, 30s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 40s elapsed]
>     aws_security_group.alb: Still destroying... [id=sg-010c78a9f98993718, 40s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 50s elapsed]
>     aws_security_group.alb: Destruction complete after 48s
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 1m0s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 1m10s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 1m20s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 1m30s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 1m40s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 1m50s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 2m0s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 2m10s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 2m20s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 2m30s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 2m40s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 2m50s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 3m0s elapsed]
>     aws_autoscaling_group.example: Still destroying... [id=tf-asg-20191007145631680300000002, 3m10s elapsed]
>     aws_autoscaling_group.example: Destruction complete after 3m17s
>     aws_launch_configuration.example: Destroying... [id=terraform-20191007145630754700000001]
>     aws_lb_target_group.asg: Destroying... [id=arn:aws:elasticloadbalancing:ap-south-1:872636186548:targetgroup/terraform-asg-example/3203f6c8a64de658]
>     aws_lb_target_group.asg: Destruction complete after 1s
>     aws_launch_configuration.example: Destruction complete after 1s
>     aws_security_group.instance: Destroying... [id=sg-0c295c6a572db2703]
>     aws_security_group.instance: Destruction complete after 0s

>     Destroy complete! Resources: 9 destroyed.
