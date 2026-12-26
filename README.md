# seif-ansible-project

## About
This is a small Ansible project that I made to practice server configuration.

The main idea is to prepare an Ubuntu server for a MERN application.

## What I used
- Ubuntu 24.04
- Ansible
- MongoDB
- Node.js
- npm
- PM2

## Project Structu
 seif-ansible-project/
├── ansible.cfg
├── playbook.yml
├── inventory/
│   └── hosts
├── group_vars/
│   └── all.yml
└── roles/
    ├── common/
    ├── dbserver/
    └── webserver/
## Roles

### 1. Common
- Update system packages.
- Install some basic tools.
- Create an application user.

### 2. DBserver
- Add MongoDB repository.
- Install MongoDB.
- Start MongoDB service.

### 3. Webserver
- Install Node.js and npm.
- Install PM2.
- Create the application directory.

## How to Run

First, check the playbook:

ansible-playbook playbook.yml --syntax-check
Then run it:

sudo ansible-playbook playbook.yml
## Check Installation

node --version
npm --version
pm2 --version
sudo systemctl status mongod
## Note
This project is for learning Ansible and practicing basic server automation.

