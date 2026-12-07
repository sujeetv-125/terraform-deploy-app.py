# Terraform Flask Deployment on AWS

A small infrastructure-as-code project that provisions an AWS VPC, public subnet, internet gateway, route table, security group, SSH key pair, and Ubuntu EC2 instance, then deploys a minimal Flask app.

This is a learning/demo project. It exposes Flask over plain HTTP and uses Terraform provisioners; do not treat it as a production deployment template.

## Architecture

```text
AWS account
└── VPC
    ├── Public subnet
    ├── Internet gateway + route table
    ├── Security group
    │   ├── SSH (restricted CIDR)
    │   └── Flask port (restricted CIDR)
    └── Ubuntu 24.04 EC2 instance
        └── Flask app + /health endpoint
```

## Prerequisites

- Terraform 1.5+
- AWS CLI configured with credentials that can create the required VPC, EC2, route, and security-group resources
- An SSH key pair on your machine

The default key paths are:

- Public key: `~/.ssh/id_ed25519.pub`
- Private key: `~/.ssh/id_ed25519`

The private key stays on your local machine and is never uploaded by this configuration.

## Configure

Copy the example variables file:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` and replace the example CIDR with your actual public IP in CIDR notation, usually `YOUR_PUBLIC_IP/32`.

The defaults restrict both SSH and the Flask port to `127.0.0.1/32`. This is intentionally safe-by-default; remote access will not work until you configure the allowed CIDRs.

## Deploy

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Terraform prints:

- `instance_public_ip`
- `application_url`

The Flask app provides:

- `/` — JSON greeting
- `/health` — health status

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `aws_region` | `us-east-1` | AWS deployment region |
| `vpc_cidr` | `10.0.0.0/16` | VPC address range |
| `app_port` | `5000` | Flask application port |
| `app_allowed_cidr` | `127.0.0.1/32` | CIDR allowed to reach Flask |
| `ssh_allowed_cidr` | `127.0.0.1/32` | CIDR allowed to SSH |
| `key_name` | `flask-demo-key` | EC2 key-pair name |
| `public_key_path` | `~/.ssh/id_ed25519.pub` | Local public-key path |
| `private_key_path` | `~/.ssh/id_ed25519` | Local private-key path |

## Security

- SSH is not open to the world; configure a trusted administrator CIDR.
- The Flask port is also restricted by default.
- The AMI is discovered from Canonical's Ubuntu 24.04 images rather than hardcoding an old AMI ID.
- Flask debug mode is explicitly disabled.
- No AWS access keys or SSH private keys are stored in the repository.
- Terraform state and local variable files are excluded from Git. Treat Terraform state as sensitive and use a protected remote backend for shared environments.
- The app uses plain HTTP and has no authentication or TLS. Do not expose it publicly without adding a reverse proxy, HTTPS, authentication, logging, and monitoring.

## Clean up

Remove the resources created by this project:

```bash
terraform destroy
```

## Production improvements

For a real deployment, replace provisioners with cloud-init or a baked AMI, run the app behind a TLS reverse proxy, add monitoring and backups, use a remote encrypted Terraform state backend with locking, and introduce separate networking and application modules.
