# Ansible Nginx Virtual Hosts

Automating nginx installation with virtual hosts on a remote managed node.

The script deploys nginx and configures multiple vhosts using Jinja2 templates.

Ultimately launched by the following command:

```bash
$ ansible-playbook playbook.yml -i inventory.ini
```

Project structur
e
inventory.ini — specifies the groups of hosts for Ansible execution

playbook.yml — main playbook that calls the nginx-vhosts role with sites variable

roles/nginx-vhosts/tasks/main.yml — tasks to install nginx, create dirs, deploy configs and index pages

roles/nginx-vhosts/handlers/main.yml — nginx restart handler

roles/nginx-vhosts/templates/site.conf.j2 — nginx vhost config template

roles/nginx-vhosts/templates/index.html.j2 — index page template

run_playbook.sh — helper script to run the playbook

[Ansible.log](./ansible.log)
