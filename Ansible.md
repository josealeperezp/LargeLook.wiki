# The Ansible folder structure

Inside the ansible folder, you will find the following: 

* **host_vars**: contains variables that are used for the playbooks

* **roles**: contains the playbooks

* ***.yml**: represent the playbooks that are defined inside roles. Another way to see it: represents the modules that will be installed. For example, one of the modules is API, then there is a .yml file called api and a playbook inside the roles folder

* **local, remote, etc**: represents the environment in where the playbooks can be installed.

# Inside host vars

You will find several files which name is an IP. Its name means the host in where the variables defined in the files applies. For example, the IP for API is 52.39.224.145 then the file name is this IP, all variable inside the file 52.39.224.145 will be available in the playbooks that you install in the host 52.39.224.145.

# Inside roles

There are several folder. Each folder represents a playbook. A playbook is a module or a program or an application that we want to install in some virtual machine. Each of this folder has a structure similar, with a few differences. For more details about the complete structure, refer to this [link](http://docs.ansible.com/). 

For example, lets take a look at the API folder. This folder contains the following folders:

* **meta**: the main.yml inside has the name of the dependencies (other roles that need to be installed before the installation of the current playbook)

* **tasks**: the main.yml inside has the instructions (like bash commands) that need to be executed for the playbook to be installed. This file actually represents the installation scripts of our module. 

* **templates**: contains the configuration files that will be send to the virtual machine in where we are installing our module. Normally this folder contains the .ini, .properties, .conf, etc...

* **files**: most of the case this file is a symbolic link to a real folder in where are the files that we want to seen to the virtual machine. In some case those files represents the application that we want to install.

# Configuration of the remote host

If you are creating a playbook that will be installed in some remote virtual machine (VM), you need to do some stuff in that virtual machine. 

* **SSH server**: makes sure that the VM has installed the SSH server, otherwise ansible will file to connect and send the files.

* **Public key**: you need to configure you public key in the VM. To do so (assuming that you are in a UNIX environment, I don't know how it works in Windows or Mac) create a key pair and put the content of the public key in the file ~/.ssh/authorized_keys. Just put the content there!. 

* **Avoid password prompt**: edit the file /etc/sudoers using root privileges and at the bottom of the file, change this line:

`%sudo   ALL=(ALL:ALL) ALL`

for this one:

`%sudo   ALL=(ALL:ALL) NOPASSWD: ALL`

This step is needed because some of the steps in the playbook require sudo and if the password is prompted, the ansible execution will fail. 

# Install ansible

Of course, for use ansible you will need to install it first. Install it with apt-get:

`sudo apt-get update`

`sudo apt-get install ansible`

# Execute ansible

The basic syntax for execute a playbook is this one:

`ansible-playbook`

 