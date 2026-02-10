Azure Terraform Single VM Portfolio Project
Project Overview:-

This project demonstrates how to provision a Single Azure Virtual Machine using Terraform and deploy a personal portfolio website on it. The entire infrastructure is created using Infrastructure as Code (IaC), and the VM is configured using Linux command-line tools without any manual Azure Portal interaction.

Aim:-

To automate Azure infrastructure provisioning using Terraform and host a static HTML portfolio website on an NGINX web server running on an Ubuntu Linux VM.

Architecture:-

The project includes the following Azure resources:

Azure Resource Group

Virtual Network & Subnet

Network Interface

Network Security Group (Allow HTTP – Port 80)

Ubuntu Linux Virtual Machine

Tools & Technologies Used

Microsoft Azure

Terraform

Ubuntu Linux

NGINX Web Server

HTML / CSS

Terraform Implementation:-

Terraform is used to provision all Azure resources, including networking components and the virtual machine. No resources are created manually via the Azure Portal.

Terraform commands used:-

terraform init
terraform validate
terraform plan
terraform apply

VM Configuration (Command Line):-

After provisioning the VM, the following steps are performed in the terraform code

Update system packages:

sudo apt update


Install NGINX:

sudo apt install nginx -y


Navigate to NGINX web root:

cd /var/www/html


Replace the default index.html with a custom portfolio HTML file

Output & Verification:-

The portfolio website is successfully hosted and accessible using the public IP address of the Azure Virtual Machine.

This confirms correct Terraform provisioning and successful NGINX installation.

Conclusion:-

This project showcases practical DevOps skills by combining Terraform-based Azure automation with Linux server configuration. It reflects a real-world Infrastructure as Code workflow without relying on manual cloud portal configurations.
