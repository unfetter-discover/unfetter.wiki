# Ansible Basics
Ansible is an IT Automation framework, written in Python, that is designed to make it easier to build and configure infrastructure to match a desired configuration.

For Unfetter, we use Ansible Playbooks to make it easier to customize YOUR deployment of Unfetter without breaking the core script functions.

# Our Playbooks
The Ansible directory under the unfetter GitHub repository hosts the Ansible playbooks and roles.  We assume at this point, you are familiar enough with Ansible to know how playbooks, variables and ansible roles work.  

There are currently 3 types of playbooks that can be called directly from the command line with ```ansible-playbook```
## deploy
These playbooks are designed to deploy Unfetter through already created Docker Images.  In the case of Development hosts, it will automatically build, from local source code, the Unfetter Discover stack from scratch.

We are relying on the hosts listed under the [deployed] group in the hosts.ini file to tell ansible WHICH hosts to deploy.  You could deploy all versions of Unfetter on separate virtual machines all at once. deploy.yml takes whatever hosts are in this group and will deploy them.  

```ansible-playbook deploy.yml``` will deploy the production version of Unfetter, with UAC turned on, based on the local variables

```ansible-playbook deploy-dev.yml``` will always build docker images and deploy the docker containers in the develop mode.  This playbook is for developers specifically and should never be used in production.


# Deployments


# Variables


# 