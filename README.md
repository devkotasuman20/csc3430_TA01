# CSC3430 T3 Tech Artefact 01

## Rationale and Learning Objectives

This tech artefact is designed as a hands-on exercise to test your skills in using automation tools,
and in choosing appropriate methods to install and configure software on virtual resources.  You will 
apply the knowledge gained in classes to deploy two virtual machines, use Ansible software to install
and configure software and to validate the correctness of the machine state.

You are encouraged to use external resources linked below; in particular the ansible documentation 
to choose apprpriate modules.  Use of AI to write/draft the playbooks is not allowed.  This assessment is 
intended for you apply your knowledge and research skill to develop these yourself.

This assessment covers Course Learning Outcomes 1 and 2
1. Confidently select, apply, and manage a variety of systems, environments, tools, services, and virtual resources on different computing platforms
1. Administer diverse operating systems on personal computers, installing and maintaining applications, tools and services, and automating recurrent tasks using shell scripting 

## General instructions

- Read this document thoroughly
  - it contains resources, specific task instructions and also indications of the marks allocated to each task
  - The submission instructions particularly must be read carefully
- This document should be read in conjunction with the UniSQ Task Sheet linked on the Study Desk Assessment tab for this assessment for indications about academic integrity, etc.
- Please place questions regarding the assessment on the course forum in the first instance
- For extensions, a reminder that you must apply using your Student Centre or by following links provided on the Study Desk Assessment tab

## Resources

- Virtual Machine (Azure Labs)
  - Registration Link: [Click here](https://labs.azure.com/register/6xg37lr3f)
- `asciinema` software (already installed on the Azure Lab host)
- This git repository with:
  - `Vagrantfile` to create two VMs and Ansible Inventory file
  - `initansible.yml` playbook used by `Vagrantfile` to initialise inventory
  - `ansible.cfg` which allows pointing to inventory file as per prac classes
  - `Caddyfile` - configuration file for the Caddy webserver that is to be installed
  - `index.j2` - Jinja template for the index.html that will be served by Caddy
- Make use of the Ansible documentation, especially the [Ansible collections documentation](https://docs.ansible.com/collections.html) to find modules to do the things you need to do!
  - Where possible, use Ansible `builtin` modules. You may use other modules if needed.

## Setup Instructions

- On your Azure Labs host, clone this repository:

```bash
$ cd ~
$ git clone https://gitea.usq.edu.au/mengelm/csc3430TA01.git
```

- Important: If you do not have access to the USQ Gitea Server ([link here](https://gitea.usq.edu.au)) contat the course coordinator IMMEDIATELY

- You can bring up two VMs using the command:

```bash
vagrant up
```

- This will create two VMs:
  - `web01` which will be a web server in the Ansible group `webservers`
  - `db01` which will be our database server, in the Ansible group `dbservers`
  - You can examine the Ansible inventory file which will be in the relative location `.vagrant/provisioners/ansible/inventory/vagrant_ansible_inventory` (same as in the labs)
  - These VMs are Alpine Linux as we have been using in the practical classes
- You can connect to the VMs using the appropriate Vagrant SSH commands:
  - `vagrant ssh web01` or `vagrant ssh db01`
  - Remember you can halt, destroy, and recreate the VMs if they are not working and you want to start from scratch!

## Tasks

### Task 1 - Set up database server (4 marks)

- Create an Ansible playbook called `dbsetup.yml`
- This playbook will configure the servers in the `dbservers` inventory group
- The playbook will need to:
  - Install the Postgres database server (version 16)
    - Documentation for how to install on Alpine Linux is [located here](https://wiki.alpinelinux.org/wiki/Postgresql_16)
    - Note **that you only need to install the package**; none of the other configuration noted in the documentation is required 
  - Ensure the `postgresql` service is running and set to start at boot
    - Note that Alpine Linux uses `open-rc` not `systemd` for controlling services, but you should be able to find a generic package for managing Linux *services*

### Task 2 - Set up web server (10 marks)

- Create an Ansible playbook called `websetup.yml`
- This playbook will configure the servers in the `webservers` inventory group
- The playbook will need to:
  - Install the Caddy web server
    - Alpine linux documentation for installing the package is [located here](https://wiki.alpinelinux.org/wiki/Caddy)
    - Note **at this stage you only need to install the package**; configuration is provided for you in the included `Caddyfile`
  - Ensure the `caddy` service is running and set to start at boot
  - Replace the default configuration file `/etc/caddy/Caddyfile` with the provided `Caddyfile`
    - The `caddy` service will need to be restarted to apply the new `Caddyfile` configuration
    - Use a handler to ensure this is happens!
  - In the playbook, define a variable which contains your student ID (e.g.: `u1234567`) that will be used with the `index.j2` template
    - i.e. examine the template for the variable name
  - Using this variable, and the provided template, generate the file `index.html` which will be placed in the HTML root directory of the Caddy web server (`/var/lib/html/`)
 
### Task 3 - Combine the playbooks into a single playbook (4 marks)

- Combine the two playbooks into a single playbook called `deploy.yml`
- This playbook will configure all of the servers
- The playbook will:
  - Install the packages `nano`, `tree`, `ncdu`, `git` and `tig` to **all** servers
  - Perform all of the tasks from `dbsetup.yml` on the `dbservers` hosts only
  - Perform all of the tasks from `websetup.yml` on the `webservers` hosts only
- This need to be done in a single playbook and single play
  - Hint:  Use conditional checking to only run tasks on appropriate hosts

### Task 4 - Demonstrate the success/failure of your playbooks (2 marks)

- After running your playbook(s) - (note you can do this step after either sets of playbooks)
  - Using the `asciinema` software on the Azure Lab host, with the VMs running, record an `asciinema` cast file with the name `<studentnumber>.cast` where `<studentnumber>` is your student ID, e.g: 
    - `$ asciinema rec u1234567.cast`
  - Use the command:  `curl http://192.168.56.101/index.html` to retrieve the `index.html` files
  - SSH to the web server (using `vagrant ssh web01`) and run the following commands:
    - `$ ps`
    - `$ rc-update`
    - `$ cat /etc/caddy/Caddyfile`
    - `$ ls /var/lib/html/`
  - Exit from the web server, and then
  - SSH to the database server (using `vagrant ssh db01`) and run the following commands:
    - `$ ps`
    - `$ rc-update`
  - Exit from the database server
  - Stop the `asciinema` recording

## Submission

- Create a single `tar.gz` file with the name:
  - `<studentnumber>_TA01.tar.gz` (e.g. `u1234567_TA01.tar.gz`)
- containing the following files:
  - `dbsetup.yml`
  - `websetup.yml`
  - `deploy.yml`
  - `<studentnumber>.cast`
- Submit this file using the provided link on the StudyDesk in the Assessment tab
- NOTE:
  - This MUST be a `.tar.gz` archive
  - I will NOT accept `.rar`, `.zip` or any other format  There are numerous resources available to you online to guide you on how to create a gzipped `tar` archive
  - The files MUST be provided using the names specified. 1 mark will be deducted if they are not, or the names need to be changed for any automatic marking

# END OF DOCUMENT
