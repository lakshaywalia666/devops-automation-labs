# DevOps Automation Toolkit

A collection of 168 shell scripts plus Docker Compose, Ansible, Terraform, Kubernetes and CI templates for hands-on infrastructure learning.

## Status and scope

Reference labs and automation examples. Bash syntax and the static source walkthrough are verified; provisioning, restore operations and cloud deployments are not verified. Review each script and test in a disposable environment before use. Some scripts change firewalls, disks, users or deployed resources. Cloud examples can create billable resources.

## Explore

- [Script manifest](MANIFEST.md)
- [Detailed guide](MAIN_README.md)
- `scripts/`: Linux, containers, databases, security, backup and homelab operations
- `docker-compose/`, `terraform/`, `ansible/` and `k8s/`: learning templates

Password fields use environment variables and require locally generated values. Homelab addresses use reserved documentation examples. Terraform CIDRs are generic private network definitions, not existing infrastructure. Never commit real secrets, backups or Terraform state.

## Source walkthrough

`docker build -f Dockerfile.demo -t devops-toolkit-demo .`

`docker run --rm -p 127.0.0.1:8080:80 devops-toolkit-demo`

This serves a read-only source browser. It does not execute the infrastructure scripts.

![Source walkthrough](docs/source-walkthrough.jpg)

By [Lakshay Walia](https://lakshaywalia.com).
