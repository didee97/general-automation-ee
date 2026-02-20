# General Automation Execution Environment

This is an Ansible Execution Environment for general automation tasks.

## Overview

This execution environment includes:
- **Base Image**: Oracle Linux Automation Manager (OLAM)
- **Ansible Core**: 2.15.5
- **Ansible Runner**: Latest version
- **Python Packages**: pymysql, cryptography, jmespath, netaddr
- **Ansible Collections**: community.mysql, community.general, ansible.posix, ansible.utils
- **System Tools**: ssh clients, gcc, tar, unzip

## Prerequisites

Install ansible-builder before building:
```bash
pip install ansible-builder
```

## Build

To build the execution environment:
```bash
ansible-builder build -t general-automation-ee:latest
```

## Key Files

- `execution-environment.yml` - Main configuration
- `requirements.txt` - Python dependencies
- `requirements.yml` - Ansible collections
- `bindep.txt` - System dependencies

## Usage

After building, use the image in your Ansible Automation Controller jobs by referencing `general-automation-ee:latest` as the execution environment.