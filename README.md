# ContentSphere Infrastructure Automation Using Ansible
## Detailed Project Documentation

## 1. Introduction

Infrastructure automation is an important part of DevOps. It helps teams configure servers, deploy applications, and maintain consistent environments.

This project uses Ansible to automate the configuration of Ubuntu servers and selected AWS infrastructure resources.

The main application used for deployment is ContentSphere, a sample web application hosted using Nginx.

## 2. Problem Statement

Manual server configuration requires repetitive commands and can introduce configuration errors.

The objective of this project is to automate these operations using Ansible playbooks, variables, templates, handlers, and roles.

The project also demonstrates AWS automation for cloud infrastructure and object storage.

## 3. Architecture

The project follows a Control Node and Managed Node architecture.

### Control Node
Responsibilities:
- Execute Ansible commands and playbooks.
- Maintain inventory and configuration files.
- Connect to managed servers using SSH.
- Execute AWS automation playbooks.

### Managed Node
Responsibilities:
- Run Ubuntu Linux.
- Host the Nginx web server.
- Serve the ContentSphere website.
- Receive configuration changes through Ansible.

### AWS Services
- EC2: Virtual machine provisioning.
- S3: Object storage for project files.

## 4. Environment Setup

The Control Node and Managed Node run Ubuntu Linux.

Ansible is installed on the Control Node.

SSH connectivity is configured between both servers.

Inventory example:

```ini
[webserver]
MANAGED_NODE_IP
```

Connectivity verification:

```bash
ansible -i inventory webserver -m ping
```

Expected result:

```text
SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## 5. Ad-Hoc Command Automation

Ansible Ad-Hoc commands are used to execute individual tasks without creating a playbook.

Examples:

```bash
ansible -i inventory webserver -m setup
ansible -i inventory webserver -m command -a "uptime"
ansible -i inventory webserver -m command -a "df -h"
ansible -i inventory webserver -m command -a "free -h"
```

Nginx installation:

```bash
ansible -i inventory webserver -b -m apt -a "name=nginx state=present update_cache=yes"
```

Service management:

```bash
ansible -i inventory webserver -b -m service -a "name=nginx state=started enabled=yes"
```

## 6. Playbook-Based Server Configuration

Ansible playbooks define multiple automation tasks using YAML.

The server configuration playbook performs:
- Package installation.
- Nginx configuration.
- Application directory creation.
- Website deployment.
- Service management.

Example execution:

```bash
ansible-playbook -i inventory playbooks/server-setup.yml
```

## 7. Variables and Jinja2 Templates

Variables are maintained in:

`group_vars/webserver.yml`

Example:

```yaml
---
app_name: "ContentSphere"
app_directory: "/var/www/contentsphere"
web_port: 80
nginx_service: "nginx"
web_owner: "www-data"
web_group: "www-data"
```

Jinja2 templates allow dynamic configuration.

Example:

```html
<h1>Welcome to {{ app_name }}</h1>
<p>Server: {{ ansible_hostname }}</p>
<p>Port: {{ web_port }}</p>
```

The template module deploys these files to the managed server.

## 8. Ansible Handlers

Handlers execute only when notified by a task.

Example:

```yaml
- name: Configure Nginx
  template:
    src: nginx-default.j2
    dest: /etc/nginx/sites-available/default
  notify: Restart Nginx
```

Handler:

```yaml
- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

This avoids unnecessary service restarts when no configuration changes occur.

## 9. Ansible Roles

Roles organize automation into reusable components.

The project contains a `webserver` role.

Role structure:

```text
roles/webserver/
├── tasks/
│   └── main.yml
├── handlers/
│   └── main.yml
├── templates/
├── files/
└── vars/
    └── main.yml
```

The role installs Nginx, creates the application directory, deploys templates, validates configuration, and manages the service.

Execution:

```bash
ansible-playbook -i inventory playbooks/role-setup.yml
```

## 10. AWS Integration

AWS CLI is configured on the Control Node.

Region:

`ap-south-1`

Verify AWS identity:

```bash
aws sts get-caller-identity
```

Install Ansible AWS collection:

```bash
ansible-galaxy collection install amazon.aws
```

Install Python dependencies:

```bash
sudo apt install -y python3-boto3 python3-botocore
```

AWS credentials must be stored securely and must never be committed to source control.

## 11. Amazon EC2 Automation

An EC2 automation playbook is prepared at:

`playbooks/create-ec2.yml`

It uses the `amazon.aws.ec2_instance` module.

The playbook requires:
- A valid Ubuntu AMI ID.
- An existing subnet ID.
- A valid security group ID.
- An existing EC2 key pair.
- An appropriate EC2 instance type.

Syntax validation:

```bash
ansible-playbook playbooks/create-ec2.yml --syntax-check
```

EC2 provisioning should only be marked completed after successful execution and AWS Console verification.

## 12. Amazon S3 Automation

An S3 bucket is created using the Ansible `amazon.aws.s3_bucket` module.

Bucket:

`contentsphere-ansible-423517870728`

Region:

`ap-south-1`

The bucket is used to store a project information file.

Playbook execution:

```bash
ansible-playbook playbooks/create-s3.yml
```

The project information file is:

`files/contentsphere-info.txt`

The upload playbook uses the `amazon.aws.s3_object` module.

Execution:

```bash
ansible-playbook playbooks/upload-s3.yml
```

## 13. S3 Verification

List buckets:

```bash
aws s3 ls
```

List bucket objects:

```bash
aws s3 ls s3://contentsphere-ansible-423517870728/
```

Download the object:

```bash
aws s3 cp \
s3://contentsphere-ansible-423517870728/contentsphere-info.txt \
/tmp/contentsphere-test.txt
```

Read downloaded content:

```bash
cat /tmp/contentsphere-test.txt
```

Successful download and content verification demonstrate that the file is available in S3.

## 14. Security Considerations

- Use least-privilege IAM permissions.
- Never store AWS credentials in GitHub.
- Do not share secret access keys.
- Secure SSH private keys.
- Restrict SSH access to trusted IP addresses.
- Avoid public access to S3 buckets.
- Clean up unused cloud resources after project evaluation.

## 15. Cost Management and Cleanup

AWS resources can generate charges.

After project evaluation:
- Terminate only the EC2 instance created for this project.
- Remove unnecessary EBS volumes and Elastic IPs.
- Empty the project S3 bucket.
- Delete the project bucket if no longer needed.
- Do not delete unrelated Terraform or CloudFormation buckets.

For a versioned S3 bucket, delete object versions and delete markers before removing the bucket.

## 16. Conclusion

This project demonstrates how Ansible can automate server configuration, web server deployment, and AWS resource management.

It covers Ad-Hoc commands, YAML playbooks, variables, Jinja2 templates, handlers, reusable roles, and AWS integration.

The project provides practical experience with infrastructure automation and important DevOps concepts.

## 17. Evidence and Screenshots

The following screenshots should be included in the project submission:

1. Ansible installation and version.
2. Inventory configuration.
3. Ansible ping connectivity.
4. Ad-Hoc command execution.
5. Nginx installation and status.
6. ContentSphere website deployment.
7. Variables and Jinja2 templates.
8. Handler execution.
9. Role folder structure.
10. Role execution.
11. AWS identity verification.
12. AWS collection installation.
13. EC2 playbook and successful provisioning, once verified.
14. S3 bucket creation.
15. S3 upload execution.
16. S3 object verification.
17. Downloaded file content.

## Project Information

**Project Name:** ContentSphere – Infrastructure Automation Using Ansible

**Course:** IT Vedant – DevOps

**Primary Tools:** Ansible, Ubuntu Linux, AWS, Nginx, YAML, Jinja2
