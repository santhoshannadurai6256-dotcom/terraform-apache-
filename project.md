Here is a ready-to-use Terraform project that:

✅ Uses your existing VPC
✅ Uses your existing Subnet
✅ Creates EC2
✅ Installs Apache using provisioner (SSH)
✅ Works directly with terraform apply

You can copy–paste these files and run.

📁 Project Folder

Create a folder:

terraform-apache-existing-vpc


Inside create these files:

terraform-apache-existing-vpc/
 ├── provider.tf
 ├── variables.tf
 ├── terraform.tfvars
 ├── main.tf
 └── outputs.tf

📄 provider.tf
provider "aws" {
  region = var.aws_region
}

📄 variables.tf
variable "aws_region" {
  description = "AWS region"
  type        = string
}

variable "vpc_id" {
  description = "Existing VPC ID"
  type        = string
}

variable "subnet_id" {
  description = "Existing Subnet ID"
  type        = string
}

variable "ami_id" {
  description = "AMI ID for EC2"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
}

variable "key_name" {
  description = "AWS key pair name"
  type        = string
}

variable "private_key_path" {
  description = "Path to private key file"
  type        = string
}

📄 terraform.tfvars

(⚠️ Replace VPC ID, Subnet ID and key path)

aws_region       = "ap-south-1"
vpc_id           = "vpc-xxxxxxxxxxxxxxxxx"
subnet_id        = "subnet-xxxxxxxxxxxxxxxxx"
ami_id           = "ami-02b8269d5e85954ef"
instance_type    = "t2.micro"
key_name         = "demo3"
private_key_path = "/home/ubuntu/demo3.pem"

📄 main.tf
# Security Group in existing VPC
resource "aws_security_group" "apache_sg" {
  name   = "apache-sg-existing"
  vpc_id = var.vpc_id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "Apache-SG"
  }
}

# EC2 Instance
resource "aws_instance" "apache_server" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  key_name               = var.key_name
  vpc_security_group_ids = [aws_security_group.apache_sg.id]

  tags = {
    Name = "Terraform-Apache"
  }

  # SSH connection
  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file(var.private_key_path)
    host        = self.public_ip
  }

  # Install Apache
  provisioner "remote-exec" {
    inline = [
      "sudo apt update -y",
      "sudo apt install apache2 -y",
      "sudo systemctl start apache2",
      "sudo systemctl enable apache2",
      "echo '<h1>Apache Installed using Terraform Provisioner</h1>' | sudo tee /var/www/html/index.html"
    ]
  }
}

📄 outputs.tf
output "apache_server_public_ip" {
  description = "Public IP of Apache EC2"
  value       = aws_instance.apache_server.public_ip
}

▶️ How to Run

From inside the folder:

terraform init
terraform validate
terraform plan
terraform apply


After apply, Terraform will show:

apache_server_public_ip = 13.xxx.xxx.xxx


Open browser:

http://13.xxx.xxx.xxx


You will see:

Apache Installed using Terraform Provisioner

✅ What you built

✔ Used existing VPC
✔ Used existing subnet
✔ Created EC2
✔ Installed Apache automatically
✔ Deployed web page

This is real-world Terraform usage.
