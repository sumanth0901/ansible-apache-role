# Ansible Apache Role

## Overview

This project demonstrates how to automate Apache web server deployment using **Ansible Roles** and **Jinja2 Templates**.

Unlike a traditional playbook where all tasks are written in a single YAML file, this project organizes the automation into reusable components following the standard Ansible Role structure.

The role installs Apache, deploys a dynamic HTML page using a Jinja2 template, and restarts Apache only when changes are detected.

---

## Technologies Used

* Ansible
* AlmaLinux 9
* Docker
* OpenSSH
* Apache HTTP Server
* Jinja2 Templates

---

## Project Architecture

```text
Ansible Control Node
        │
        ├──────────────┐
        │              │
      SSH            SSH
        │              │
     node1         node2         node3
        │              │             │
        └──────────────┴─────────────┘
                  Apache Role
```

---

# Project Structure

![Project Structure](screenshots/01-project-structure.png)

---

# Inventory Configuration

Configured all managed nodes inside the Ansible inventory.

![Inventory](screenshots/02-inventory-file.png)

---

# Apache Role Structure

Created a reusable Apache role using **Ansible Galaxy**.

![Role Structure](screenshots/03-role-directory-structure.png)

---

# Tasks

Implemented Apache installation, template deployment, and service startup.

![Tasks](screenshots/04-role-tasks.png)

---

# Handler

Configured a handler to restart Apache only when the template changes.

![Handler](screenshots/05-role-handler.png)

---

# Default Variables

Used role defaults to make the project configurable and reusable.

![Defaults](screenshots/06-default-variables.png)

---

# Jinja2 Template

Created a dynamic HTML page that displays the managed node name and IP address automatically.

![Template](screenshots/07-jinja-template.png)

---

# Syntax Validation

Validated the playbook before execution.

![Syntax Check](screenshots/08-syntax-check.png)

---

# Playbook Execution

Successfully deployed Apache on all managed nodes.

![Playbook](screenshots/09-playbook-success.png)

---

# Final Verification

Verified that every node received its own dynamically generated web page.

![Verification](screenshots/10-final-webpage-verification.png)

---

## Concepts Learned

* Ansible Roles
* Playbooks
* Inventory
* Tasks
* Handlers
* Default Variables
* Jinja2 Templates
* Role Reusability
* Idempotency
* Infrastructure Automation

---

## Repository Structure

```text
ansible-apache-role/
│
├── apache/
│   ├── defaults/
│   ├── files/
│   ├── handlers/
│   ├── meta/
│   ├── tasks/
│   ├── templates/
│   ├── tests/
│   └── vars/
│
├── documents/
│   └── installation-guide.md
│
├── screenshots/
│
├── inventory
├── site.yml
└── README.md
```

---

## Author

**Sumanth**

Linux System Administrator | DevOps Learner

